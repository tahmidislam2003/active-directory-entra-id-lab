# Hybrid Identity Lab: Active Directory + Microsoft Entra ID

An on-prem Active Directory domain on my Proxmox homelab, synced to a Microsoft Entra ID tenant with Entra Cloud Sync. On the cloud side, users get licensed automatically through a dynamic group, Conditional Access enforces MFA and blocks legacy and foreign sign-ins, and PIM makes admins request their roles instead of holding them all the time. To finish, I ran a joiner/leaver test: create a user in AD and they get cloud access on their own, disable them in AD and the cloud locks them out.

---

## Architecture

```mermaid
graph LR
    subgraph lab["Proxmox lab network 10.10.10.0/24 (behind OPNsense)"]
        DC["DC01 · 10.10.10.10<br/>AD DS + DNS<br/>corp.tahmidislam.tech<br/>Cloud Sync agent"]
        WS["test-computer1<br/>Windows 11, domain-joined"]
        WS -->|DNS, Kerberos logon| DC
    end

    subgraph cloud["Microsoft Entra ID tenant"]
        U["Synced users @tahmidislam.tech<br/>+ SG-IT / SG-HR / SG-Finance"]
        DG["DG-All-Lab-Users<br/>dynamic group → Entra ID P2 license"]
        CA["Conditional Access<br/>CA01 MFA · CA02 legacy auth · CA03 outside US"]
        PIM["PIM<br/>eligible roles, MFA + justification"]
        U --> DG
        U --> CA
        U --> PIM
    end

    DC -->|"outbound HTTPS 443<br/>Lab\Users + Lab\Groups only"| U
```

How it fits together:

1. AD on DC01 is the source of truth. Users, groups, and the Department attribute all live there.
2. The Cloud Sync agent on DC01 sends changes from two OUs (`Lab\Users` and `Lab\Groups`) to Entra over outbound HTTPS. No inbound firewall port is opened.
3. In Entra, a dynamic group picks up anyone whose Department is IT, HR, or Finance and gives them an Entra ID P2 license.
4. Every sign-in goes through three Conditional Access policies.
5. Admin roles sit behind PIM. You have to activate them, give a reason, and sometimes get approval.

---

## Overview

I built this because IAM job postings keep asking for Active Directory and Entra ID together, and most companies run both. Their employees still live in an on-prem AD, but the apps they sign into are in Microsoft's cloud. Hybrid identity lets IT manage a person in one place, and the cloud copy follows.

Everything is free. Windows Server and Windows 11 are evaluation copies, and Entra ID P2 is a 30-day trial with recurring billing turned off.

---

## Lab environment

| Component | Details |
|---|---|
| Hypervisor | Proxmox VE 9.3.1 on a Ryzen 5 5500U mini PC |
| Network | Isolated lab subnet `10.10.10.0/24` behind an OPNsense firewall |
| Domain controller | DC01 (Proxmox VM 103), Windows Server 2022 evaluation, static IP `10.10.10.10` |
| AD domain | `corp.tahmidislam.tech`, NetBIOS name `CORP` |
| Workstation | test-computer1 (Proxmox VM 102), Windows 11 Enterprise evaluation |
| Cloud tenant | Microsoft Entra ID, custom domain `tahmidislam.tech` verified through Cloudflare DNS |
| Sync | Microsoft Entra Cloud Sync, password hash sync on |
| Licensing | Entra ID P2 trial, assigned to a dynamic group |
| Users | 18 lab users (6 each in IT, HR, Finance), plus it7 for the joiner/leaver test |

---

## Repo contents

| Path | What it is |
|---|---|
| `README.md` | This write-up |
| `screenshots/` | Every screenshot referenced below, numbered in build order |

---

## How I built it

### 1. Domain controller

I installed Windows Server 2022 on a new Proxmox VM, gave it the static IP `10.10.10.10`, and pointed its DNS at itself. With only one DC in the domain, it has to host DNS too, because computers find AD services through DNS records (SRV records) that the DC publishes.

Then I installed the AD DS role and promoted the server to the first DC of a new forest:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName "corp.tahmidislam.tech" -DomainNetbiosName "CORP" -InstallDns
```

I named the domain `corp.tahmidislam.tech`, a subdomain of a domain I actually own, instead of something like `corp.local`. Microsoft recommends this. A `.local` name can't be verified in Entra, and putting AD on its own subdomain avoids split-brain DNS, where the same zone name has to be run separately inside and outside the network. I also set a DNS forwarder to OPNsense so the DC can look up internet names.

### 2. Structuring AD

The AD domain is `corp.tahmidislam.tech`, but I wanted people to sign in as `it1@tahmidislam.tech`. That shorter address is the UPN (user principal name). So I added `tahmidislam.tech` as an extra UPN suffix:

```powershell
Get-ADForest | Set-ADForest -UPNSuffixes @{Add="tahmidislam.tech"}
```

The UPN matters because it becomes the user's cloud username. If the suffix doesn't match a domain verified in Entra, the user syncs as `something@tenant.onmicrosoft.com` instead.

Next I built an OU structure. An OU (organizational unit) is a folder in AD that you can attach policies to and hand off control of:

```
corp.tahmidislam.tech
└── Lab
    ├── Users       18 department users (synced to the cloud)
    ├── Groups      SG-IT, SG-HR, SG-Finance (synced)
    ├── Computers   test-computer1
    └── Admins      tislam-adm (never synced)
```

I created the groups and users with PowerShell loops, because 18 accounts is too many to click through by hand. Each user gets a `Department` and `Country`, and both end up mattering later. Department drives the dynamic group, and Country maps to the user's usage location in Entra, which licensing uses to decide which services are allowed in that country.

```powershell
$pw = Read-Host "Initial password" -AsSecureString
foreach ($d in "IT","HR","Finance") {
    1..6 | ForEach-Object {
        $sam = "$($d.ToLower())$_"
        New-ADUser -Name "$d User $_" -SamAccountName $sam `
            -UserPrincipalName "$sam@tahmidislam.tech" `
            -Department $d -Country "US" `
            -Path "OU=Users,OU=Lab,DC=corp,DC=tahmidislam,DC=tech" `
            -AccountPassword $pw -Enabled $true
    }
}
```

`Read-Host -AsSecureString` asks for the password at runtime, so it never sits in the script.

My admin account, `tislam-adm`, lives in `Lab\Admins` with a UPN of `@corp.tahmidislam.tech` and is in Domain Admins. I made the admin account separate from any daily-use account and never synced it (see Security decisions).

#### Password and lockout policy

I edited the Default Domain Policy GPO (Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies):

| Setting | Value | Why |
|---|---|---|
| Minimum length | 14 | Length does more than complexity rules |
| Maximum age | Never expires | NIST 800-63B: forced rotation pushes people toward weak, predictable passwords |
| Password history | 24 | Stops people from cycling back to an old password |
| Lockout | 5 bad attempts, 15 minute lockout | Slows brute force |

Domain password policy only works from a GPO linked at the domain level. Linking it to an OU does nothing for domain accounts. If one group needs different rules, you use a Fine-Grained Password Policy.

#### Domain join

On the Windows 11 VM I pointed DNS at `10.10.10.10` (OPNsense's DHCP hands out itself as DNS, and it doesn't know `corp` exists), joined the domain with `CORP\tislam-adm`, moved the computer object into `Lab\Computers`, and signed in as `CORP\it1`.

### 3. Entra tenant and Cloud Sync

I created the tenant with an Azure free account. Inside it I made two cloud-only admin accounts:

- `cloudadmin`: the admin account I actually use
- `bg-admin`: a break-glass account with Global Administrator, excluded from every Conditional Access policy, only for when everything else is locked out

Then I added `tahmidislam.tech` as a custom domain. Entra gave me a TXT record, I added it in Cloudflare, and Entra checked for it. That proves I own the domain, which is what allows `@tahmidislam.tech` usernames.

The Cloud Sync agent runs on DC01. It uses a gMSA (group managed service account, a service account whose password AD rotates automatically) to read AD, and it only makes outbound HTTPS connections to Microsoft. I scoped the sync to two OUs:

```
OU=Users,OU=Lab,DC=corp,DC=tahmidislam,DC=tech
OU=Groups,OU=Lab,DC=corp,DC=tahmidislam,DC=tech
```

Admins, computers, and built-in containers stay on-prem. Password hash sync is on, which syncs a hash of the AD password hash (not the password itself), so users sign into the cloud with their AD password. I tested with Provision on demand for `it1` before turning on the full sync.

### 4. Licensing and Conditional Access

Conditional Access needs Entra ID P1 or P2, so I started the P2 trial here and not earlier, because its 30-day clock starts when you activate it.

#### Group-based licensing

I created `DG-All-Lab-Users`, a dynamic group with this rule:

```
(user.department -eq "IT") or (user.department -eq "HR") or (user.department -eq "Finance")
```

Then I assigned the P2 license to the group instead of to individual users. Anyone whose Department matches joins the group and gets licensed. Nobody has to click anything. One catch: a cloud-only account with Department "IT" would match too. Adding `and (user.dirSyncEnabled -eq true)` would limit the group to synced users.

#### Conditional Access

I turned off Security Defaults first, because the two can't run at the same time. Then I created three policies, each in Report-only mode first so I could check them before enforcing:

| Policy | Who | Condition | Result | Why |
|---|---|---|---|---|
| CA01-Require-MFA-All-Users | All users except bg-admin | All resources | Require MFA | A stolen password alone isn't enough |
| CA02-Block-Legacy-Auth | All users except bg-admin | Client apps: Exchange ActiveSync, Other clients | Block | Legacy protocols can't do MFA, so password spray attacks go through them |
| CA03-Block-Outside-US | All users except bg-admin | Any location except the named location "United States" | Block | The lab "company" only works in the US |

Conditional Access has no default deny. If no policy says block, the sign-in goes through. So the policies have to be written to block or challenge what you don't want, and when two policies apply, block wins.

After switching all three to On, I signed in as `it1` and Entra forced MFA registration with no skip button. In the What If tool, a sign-in from a location Entra couldn't place hit both CA01 and CA03, and CA03 blocked it. CA02 is defense in depth, since Exchange Online already turned off basic auth in 2022, but other apps can still accept legacy clients.

### 5. Privileged Identity Management (PIM)

PIM changes admin roles from permanent to eligible. An eligible user can turn the role on when they need it, for a limited time, and every activation is logged.

I configured the User Administrator role like this:

| Setting | Value |
|---|---|
| Max activation | 1 hour |
| On activation | Require Azure MFA |
| Justification | Required |
| Approval | Required, approver: Cloud Admin |

Then I made `it1` eligible and acted out a help desk request. (For a ticket that's only a password reset, Helpdesk Administrator or Password Administrator would be the tighter role. I used User Administrator because it's a common one to put behind PIM.) `it1` asked to activate the role with the reason "Reset password for hr3 - help desk ticket 1042," Cloud Admin approved it, and the role turned on for an hour. The audit log has the whole chain.

I did the same for my own admin account. `cloudadmin` is now eligible for Global Administrator instead of holding it permanently. Only the break-glass account (and the tenant owner account, see Trade-offs) keep a permanent assignment.

### 6. Joiner / leaver test

This tests everything above at once, using one new user.

#### Joiner

I created `it7` in AD Users and Computers, then set Department to `IT` and Country to United States. Cloud Sync created the cloud account on its own, but Department didn't follow until I ran Provision on demand (see Problems I hit). After that, the dynamic group added it7 and the P2 license came from the group. I never assigned a license or edited it7 by hand in Entra.

#### Leaver

I disabled `it7` in AD. On the next sync cycle, Entra flipped the account to disabled. Signing in as it7 failed, and the sign-in log recorded error `50057` ("user account is disabled").

HR only had to tell one person, the AD admin, and the cloud account went with it. If the cloud account had been made by hand, someone would have to remember to disable it separately, and that's how orphaned accounts happen.

---

## Problems I hit

The joiner's Department didn't sync. I created it7 first and set Department afterward. Cloud Sync created the account right away, but 15 minutes later the cloud copy still had a blank Department, so the dynamic group ignored it. The provisioning logs showed the only update after creation was the password. I ran Provision on demand for it7, which pushed Department and Country immediately, and the group picked it7 up about a minute later. The lesson: when someone is missing from a dynamic group, check the attribute in the cloud first. If it's blank there, the problem is sync, not the group rule.

The P2 trial wouldn't start. The Try button was greyed out until I filled in the billing account's address. Then the recurring billing switch was hidden from `cloudadmin`, because the billing account belonged to the Microsoft account that created the tenant, and Entra roles don't automatically give access to that billing account. I had to give `cloudadmin` a billing account role separately before I could turn recurring billing off.

I couldn't remove my own Global Admin. Once `cloudadmin` was eligible for Global Administrator, its old permanent assignment had to go, but not while I was signed in as `cloudadmin`. Entra blocks you from removing your own admin role. I signed in as the tenant owner account to do it.

What If wanted more than a user. The Conditional Access What If tool wouldn't run until I also picked an app and a device platform. Picking only a user isn't enough.

---

## Screenshots

### Active Directory

#### 1. Domain created
![Domain promoted](screenshots/01_domain-controller-promoted.png)

`Get-ADDomain` after promotion. The forest is `corp.tahmidislam.tech`, and DC01 holds all three domain-level FSMO roles (PDC Emulator, RID Master, Infrastructure Master), which makes sense since it's the only DC.

#### 2. OU structure
![OU structure](screenshots/02_ou-structure.png)

`Lab` with Users, Groups, Computers, and Admins under it.

#### 3. Password and lockout policy
![Password policy](screenshots/03_password-lockout-policy.png)

`net accounts` after `gpupdate /force`: minimum length 14, no expiration, 24 remembered passwords, lockout after 5 bad attempts for 15 minutes.

#### 4. Domain user login
![whoami](screenshots/04_it1-domain-login-whoami.png)

Signed into the domain-joined workstation as `corp\it1`. `whoami /groups` shows `CORP\SG-IT` in the user's security token.

### Entra tenant and Cloud Sync

#### 5. Custom domain verified
![Domain verified](screenshots/05_custom-domain-verified.png)

`tahmidislam.tech` verified in Entra through a TXT record in Cloudflare DNS.

#### 6. Scoping filters
![Scoping filters](screenshots/06_cloud-sync-scoping-filters.png)

Sync limited to `Lab\Users` and `Lab\Groups`. Admins and computers stay on-prem.

#### 7. All users synced
![All users](screenshots/07_all-users-synced.png)

21 users: the 18 synced lab users, all with On-premises sync = Yes, plus the three cloud-only accounts. Owner username blacked out.

#### 8. Cloud sign-in with the AD password
![myapps](screenshots/08_it1-myapps-signin.png)

it1 signed into `myapps.microsoft.com` with the same password set in AD. That's password hash sync working.

### Licensing and Conditional Access

#### 9. Dynamic group rule
![Dynamic rule](screenshots/09_dynamic-group-rule.png)

Built with the rule builder: department equals IT, HR, or Finance.

#### 10. Inherited license
![it1 license](screenshots/10_it1-inherited-license.png)

it1's P2 license shows "Inherited (DG-All-Lab-Users)". It came from the group, not a direct assignment.

#### 11. CA01: require MFA
![CA01](screenshots/11_ca01-require-mfa.png)

All users, all resources, require MFA, with bg-admin excluded. Taken in Report-only, before I switched it on.

#### 12. CA02: block legacy authentication
![CA02](screenshots/12_ca02-block-legacy-auth.png)

Blocks Exchange ActiveSync and Other clients, the legacy protocols that can't do MFA.

#### 13. CA03: block outside the US
![CA03](screenshots/13_ca03-block-outside-us.png)

Blocks all locations. The United States named location is excluded in the Locations condition, which this summary view doesn't show.

#### 14. MFA enforced
![MFA forced](screenshots/14_mfa-registration-forced.png)

With the policies on, it1 is forced into MFA registration. There's no skip option anymore.

### Privileged Identity Management

#### 15. Role settings
![PIM settings](screenshots/15_pim-user-admin-role-settings.png)

User Administrator: 1 hour max, MFA on activation, justification required, approval by Cloud Admin.

#### 16. Approval
![Approval](screenshots/16_pim-approval.png)

it1 asked for the role with the reason "Reset password for hr3 - help desk ticket 1042". Signed in as Cloud Admin, I approved it with a justification of my own.

#### 17. Audit trail
![PIM audit](screenshots/17_pim-audit-log.png)

PIM audit history: the role settings change, the eligible assignment, the approval, and the activation, each with who did it and when.

#### 18. Who holds Global Admin
![GA active assignments](screenshots/18_pim-ga-active-assignments.png)

Cloud Admin holds Global Admin only while activated through PIM. Break Glass Admin and the tenant owner account are the permanent ones. Their usernames are blacked out.

### Joiner / leaver

#### 19. Joiner synced
![it7 synced](screenshots/19_joiner-it7-synced.png)

it7 in Entra: Department IT, On-premises sync enabled, UPN `it7@tahmidislam.tech`.

#### 20. Joiner licensed
![it7 licensed](screenshots/20_joiner-it7-licensed.png)

P2 inherited from DG-All-Lab-Users. I never assigned a license or edited it7 by hand in Entra.

#### 21. Leaver disabled
![it7 disabled in Entra](screenshots/21_leaver-it7-disabled-entra.png)

After I disabled it7 in AD, the next sync set Account enabled = No in Entra.

#### 22. Sign-in log
![Sign-in log](screenshots/22_leaver-it7-signin-log.png)

it7's failed sign-ins. `50126` is a mistyped password. `50057` is the one that matters: the account is disabled. Conditional Access shows "Not Applied" because Entra stopped the sign-in before any policy was evaluated. IP addresses blacked out.

---

## Security decisions

Why not sync admin accounts? `tislam-adm` stays in `Lab\Admins`, outside the sync scope, and the cloud admins are cloud-only. If my Entra tenant gets compromised, there's no synced admin account that leads back into the domain, and a compromised domain doesn't hand over the cloud admins either. (it1 is the one exception, see Trade-offs.) Microsoft recommends keeping on-prem and cloud privileged accounts separate.

Why a break-glass account? Conditional Access mistakes can lock out every admin at once. One bad MFA policy with no exclusions and nobody can get in to fix it. `bg-admin` is excluded from every CA policy and keeps a permanent Global Admin assignment. In a real company it would use a FIDO2 security key kept in a safe, and every sign-in to it would trigger an alert.

Why scope the sync to two OUs? Least privilege applies to sync too. The cloud only needs the users and groups that sign into cloud apps. Computers, service accounts, and AD's built-in groups like Domain Admins stay on-prem.

Why Cloud Sync instead of Entra Connect Sync? Cloud Sync is a lightweight agent with its configuration stored in the cloud, and Microsoft is putting new features into it. Connect Sync is the older, heavier option. It's still needed for some setups (device sync, more complex topologies), but this lab doesn't use any of them.

Why PIM? Nobody holds admin rights 24/7. If an eligible account is phished while its role is off, the attacker gets a normal user, unless they can also pass MFA on activation and get approval. Every activation needs MFA and a reason, and the most sensitive roles need someone else to approve. The audit log records all of it.

Why block legacy auth? Protocols like old Exchange ActiveSync and IMAP/POP basic auth can't do MFA. That makes them the easiest way to run a password spray against an account that has MFA turned on everywhere else.

Why no password expiry? NIST 800-63B dropped forced rotation. People who must change passwords every 90 days pick weak ones and increment a number. Long passwords, a lockout policy, and MFA do more.

---

## Trade-offs

The tenant owner account is still a permanent Global Admin. The personal Microsoft account I signed up with owns the tenant and its billing, and it still has a permanent Global Admin assignment. In a real company that account would be made eligible through PIM or removed, leaving only break-glass accounts as permanent admins. I left it because it's my fallback for billing and recovery.

Global Admin kept the default 8-hour activation. I tightened User Administrator to 1 hour with approval, but Global Administrator still uses the default settings (8 hours, no approval). The most powerful role should have the strictest settings, so that's the next thing I'd change.

Disabling a user doesn't end their existing sessions right away. The leaver test blocked new sign-ins, but tokens that were already issued can keep working for a while. Real offboarding would also hit Revoke sessions in Entra, or use Continuous Access Evaluation, so access ends right away.

No password writeback. Synced users can't reset their password in the cloud, because Cloud Sync isn't writing passwords back to AD. Self-service password reset would need writeback turned on.

Devices aren't hybrid joined. Cloud Sync doesn't sync computer objects, so test-computer1 isn't known to Entra. That rules out device-based Conditional Access like "require a compliant device." That would need Entra Connect Sync for hybrid join, or moving the device to Entra join and managing it with Intune.

Country blocking is a blunt tool. CA03 blocks anything not from the US, including a real employee traveling abroad or a VPN exit node in another country. It also treats an unknown location as "not US," so a sign-in Entra can't place gets blocked. A real company would need an exception process.

Sync isn't instant. Cloud Sync runs on a cycle, and as I found with it7, an attribute change can lag. For a leaver who just got fired, a delay of a few minutes is a real gap. That's another reason to revoke sessions in the cloud at the same time.

It's a trial. The P2 license expires after 30 days. After that I lose the P2 features (Conditional Access and PIM management). The AD side and the sync keep running on Entra ID Free.

A synced user holds an eligible admin role. it1 comes from AD and is eligible for User Administrator, which breaks my own rule of keeping admin access cloud-only. Someone who owns AD could reset it1's password and go after that role. I did it to keep the demo simple. In production it would be a separate cloud-only account like `it1-adm`.

All 18 lab users share one starting password, and the script doesn't force a change at first logon. That's fine for test accounts. Real accounts would get unique temporary passwords and `-ChangePasswordAtLogon $true`.

---

## Skills demonstrated

- Active Directory Domain Services: forest and domain setup, DNS, OUs, security groups, user lifecycle
- Group Policy: domain password and account lockout policy
- PowerShell automation for bulk user and group creation
- Domain join and Kerberos logon on Windows 11
- Microsoft Entra ID: tenant setup, custom domain verification, cloud-only admin accounts
- Hybrid identity with Microsoft Entra Cloud Sync and password hash sync, OU-scoped sync
- Dynamic groups and group-based licensing
- Conditional Access: MFA enforcement, legacy authentication block, location-based block, Report-only testing
- Privileged Identity Management: eligible assignments, approval workflow, MFA on activation, audit history
- Break-glass account design
- Identity lifecycle (joiner/leaver) and sign-in log analysis
- Troubleshooting sync with provisioning logs and Provision on demand
- Least privilege: OU-scoped sync, eligible-only admin roles, separate admin accounts
