# Microsoft 365 Helpdesk Lab

A hands-on helpdesk lab I built from scratch for a fictional company, **Windrush Traders**. I set up a Microsoft 365 tenant, users, MFA, email and a company-managed Windows laptop, then worked **17 support tickets** through Jira Service Management, from password resets to a laptop that lost access to email because its firewall was switched off.

Built November–December 2026. The company, its staff and all data are fictional.

**Skills used:** Microsoft 365 admin centre · Entra ID · Conditional Access · Exchange Online · Intune · Windows 11 · Jira Service Management · PowerShell basics

## Contents

- [At a glance](#at-a-glance)
- [Environment](#environment)
- [What I built](#what-i-built)
- [Featured tickets](#featured-tickets)
- [All tickets](#all-tickets)
- [What went wrong and what I learned](#what-went-wrong-and-what-i-learned)
- [Full lab notes](#full-lab-notes)
- [Repository layout](#repository-layout)

## At a glance

```mermaid
flowchart LR
  subgraph M365["Windrush Traders: Microsoft 365 Business Premium"]
    direction TB
    Users["10 accounts<br/>8 staff, admin, break-glass"]
    Groups["Dynamic groups by department<br/>SG-Sales, SG-Finance, SG-IT"]
    Lic["Group-based licensing"]
    CA["Conditional Access<br/>MFA for all users<br/>Block legacy authentication<br/>Compliant device only (pilot)"]
    Mail["Exchange Online<br/>sales@ shared mailbox<br/>finance@ distribution list"]
    Intune["Intune<br/>Compliance, screen lock, Company Portal"]
  end
  PC["WRT-LT-001<br/>Windows 11 Pro VM<br/>Entra joined"]
  Jira["Jira Service Management<br/>17 tickets"]
  Users --> Groups --> Lic
  Users --> CA
  Lic --> Mail
  PC --> Intune
  Intune -- "compliant?" --> CA
  CA -- "allow or block" --> Mail
  Jira -.-> M365
```

## Environment

| Setting | Value |
| --- | --- |
| Company (fictional) | Windrush Traders, `windrushtraders.onmicrosoft.com` |
| Subscription | Microsoft 365 Business Premium trial (25 licences) |
| Accounts | 8 staff, my admin account (`amaan.admin`) and an unlicensed emergency account (`emergency.admin`) |
| Ticketing | Jira Service Management (free plan), service space **WIT** |
| Host | MacBook Pro 14" (M3 Max), UTM with QEMU 10.0 |
| Device | Windows 11 Pro (ARM64), version 26H2, build 10.0.26300.9974 |
| Device specs | 4 CPU cores, 8 GB memory, 64 GB disk |
| Device name | `WRT-LT-001` (naming convention: company-type-number) |
| Local admin account | `localadmin`, kept for emergencies only |
| Activation | Not activated (lab only) |

## What I built

- **Tenant set-up:** a Business Premium trial with billing turned off straight away, MFA on my admin account, and an unlicensed break-glass account for emergencies.
- **Users and licensing:** 8 users with job titles and departments. Dynamic security groups add people by department, and licences are assigned by group, so changing one field on a user handles joiners, movers and leavers.
- **Least privilege:** worked password resets as a **Helpdesk Administrator** rather than a Global Admin, recorded what that role can't do and which role can, and traced every action in the audit log.
- **MFA and Conditional Access:** replaced security defaults with a Conditional Access policy requiring MFA for everyone, excluded the break-glass account, blocked legacy authentication, and turned on self-service password reset.
- **Email:** a shared mailbox, a distribution list, mailbox delegation, an out-of-office set by an admin, and a message trace for a "missing" email.
- **Device management:** joined a Windows 11 PC to Entra ID, enrolled it in Intune, and deployed a compliance policy, a screen-lock profile and an app.
- **Email only on compliant devices:** a pilot Conditional Access policy that blocked email on my unmanaged Mac, allowed it on the managed PC, and blocked it on the PC too once its firewall was switched off.
- **Ticketing:** every request logged in Jira as an incident or service request, with internal notes, customer replies and SLA timers.

## Featured tickets

Ten tickets that show the range of the lab. Each one follows the same pattern: check, fix, verify, write it down. The rest are listed in [All tickets](#all-tickets).

### 1. Forgotten password (WIT-1)

- **Reported by:** Mei Tanaka: "I've forgotten my password and can't sign in."
- **Type:** Service request, medium priority
- **Checked:** confirmed it was really Mei by calling her back on the number in the company directory, not the number she called from.
- **Action:** reset her password in the Microsoft 365 admin centre, with "require a password change at next sign-in" ticked.
- **Verified:** signed in as Mei in a private window. The temporary password worked once and forced her to choose a new one.
- **Time taken:** 10 minutes
- **Lesson:** never reset a password before checking who's asking. If a callback isn't possible, confirm with the user's line manager.

![Mei being forced to set a new password](screenshots/04-RESET-02.png)

### 2. Lost laptop (WIT-2)

- **Reported by:** Tom Whitfield: "I've lost my work laptop."
- **Type:** Incident, high priority
- **Action:** blocked sign-in on Tom's account (09:36), then signed him out of all sessions (09:42). Blocking alone can leave existing sessions working for up to an hour.
- **Verified:** signing in as Tom in a private window showed an account-disabled message.
- **Resolution:** the laptop turned up, so I unblocked him at 09:50. Outlook showed error 401 until the old session cleared, and Tom signed in normally at 09:59.
- **Time taken:** 23 minutes
- **Lesson:** an unblock can take several minutes. Tell the user to close and reopen their browser rather than raising a second ticket.

![Tom's account with sign-in blocked](screenshots/04-BLOCK-01.png)

### 3. User deleted by mistake (WIT-3)

- **Reported by:** Luca Moretti: "I can't sign in. It says my account doesn't exist."
- **Type:** Incident, high priority
- **Checked:** Luca wasn't in Active users but was in **Deleted users**. His account had been deleted by mistake while processing a different leaver.
- **Action:** restored him (10:04) with a new temporary password.
- **Verified:** Luca was back in Active users and in SG-Finance, still licensed, and his mailbox opened with his old email intact.
- **Time taken:** 5 minutes
- **Lesson:** deleted users can only be restored for 30 days. After that the account and mailbox are gone for good, so restores are time-sensitive.

![Luca restored to Active users](screenshots/04-RESTORE-02.png)

### 4. Temporary access for a project (WIT-6)

- **Reported by:** Ben Carter: "I need access to the Sales team's resources for a project."
- **Type:** Service request, low priority
- **Checked:** SG-Sales is a dynamic group, so its members come from their department. Ben can't be added by hand, and changing his department to Sales would wrongly move his Finance access.
- **Action:** created an assigned group, **SG-Sales-Project**, and added Ben.
- **Verified:** Ben is listed in SG-Sales-Project and is still in SG-Finance.
- **Time taken:** 5 minutes
- **Why not just add him to SG-Sales?** Dynamic groups suit permanent membership by role. When Ben's project ends, I remove him from one group and nothing else changes.

![Ben in the SG-Sales-Project group](screenshots/04-GROUP-ADD-02.png)

### 5. New phone, can't approve sign-ins (WIT-7)

- **Reported by:** Priya Shah: "I got a new phone and can't approve sign-ins."
- **Type:** Incident, high priority
- **Checked:** "I've got a new phone" is a common line in account takeover attempts, so I'd confirm the caller's identity with a callback before changing anything.
- **Action:** in Entra, used **Require re-register MFA** to clear her old methods, then **Revoke sessions**.
- **Verified:** Priya signed in and was taken through setting up Microsoft Authenticator from scratch.
- **Going further:** I repeated the fix with a **Temporary Access Pass**, a one-time code valid for an hour. It's safer than re-register alone, where anyone who knows the password could enrol "her" new phone.
- **Time taken:** 20 minutes, including user verification

![Priya's authentication methods cleared](screenshots/05-NEW-PHONE-01.png)

### 6. Shared mailbox for Sales (WIT-9)

- **Reported by:** Grace Adeyemi: "Can the sales team have one shared email address?"
- **Type:** Service request, medium priority
- **Action:** created a shared mailbox, **Sales Enquiries** (`sales@`), and gave Mei and Tom access. Shared mailboxes need no password or licence.
- **Verified:** Priya emailed `sales@`. Mei saw it in her Outlook and replied **as Sales Enquiries**.
- **Snags:** Mei's first reply came from her own address, because replies don't switch to the shared address automatically. When I fixed that, sending was refused, because the Send as permission hadn't finished applying. It worked when I retested later that day.
- **Time taken:** 10 minutes
- **Lesson:** if someone can see a shared mailbox but can't send from it, they're usually missing **Send as**, or it hasn't applied yet.

![The reply from Sales Enquiries](screenshots/06-SHARED-02.png)

### 7. "Missing" email (WIT-13)

- **Reported by:** Tom Whitfield: "Priya says she sent me an email but I haven't got it."
- **Type:** Incident, medium priority
- **Checked:** the email was in Priya's Sent Items, so it had left her mailbox.
- **Action:** ran a **message trace** in the Exchange admin centre for Priya to Tom over the last two days.
- **Result:** delivered to Tom's inbox at 23:03 on 29/11, in the Focused tab. Nothing was wrong with sending or delivery, so I showed Tom how to search all his folders.
- **Snag:** the trace was empty at first. Message trace isn't real-time, and new emails can take up to 30 minutes to appear.
- **Time taken:** 15 minutes

![Message trace showing Delivered](screenshots/06-TRACE-01.png)

### 8. Account locked out (WIT-15)

- **Reported by:** Mei Tanaka: "It says my account is locked and I can't sign in."
- **Type:** Incident, high priority
- **Checked:** the sign-in logs showed failed attempts, then error **50053** (account locked). Microsoft uses that code both for too many wrong passwords and for sign-ins from known malicious IP addresses, so I checked the **Location** tab first. It matched her usual location, so it was a forgotten password, not an attack.
- **Action:** reset her password. Cloud accounts have no "unlock" button.
- **Verified:** Mei signed in to Outlook.
- **Time taken:** 5 minutes

![Sign-in log showing error 50053](screenshots/10-LOCKOUT-02.png)

### 9. Outlook stopped working after a department change (WIT-16)

- **Reported by:** Luca Moretti: "Outlook won't open my mailbox, it just shows an error."
- **Type:** Incident, high priority
- **Checked:** Luca had no licence. The Entra audit log showed his **Department** had been changed from Finance to Contractor. SG-Finance is a dynamic group, so the change removed him from the group, and group-based licensing then removed his licence.
- **Action:** set his department back to Finance and waited for the group to update.
- **Verified:** his licence came back and his mailbox opened with all his email.
- **Time taken:** 10 minutes
- **Lesson:** a wrong value in a user's details can quietly remove their access. And because dynamic groups aren't instant, for an urgent leaver I'd block sign-in first rather than rely on a group change.

![Audit log showing the department change](screenshots/10-LICENSE-02.png)

### 10. Laptop non-compliant, email blocked (WIT-18)

- **Reported by:** Priya Shah: "My laptop says it needs attention and Outlook won't load."
- **Type:** Incident, high priority
- **Checked:** Intune showed WRT-LT-001 as **Not compliant** because the firewall was off. The sign-in log showed MFA **Success** but the compliant-device policy **Failure**: Priya proved who she was, but her laptop failed the check, so email was refused.
- **Action:** turned the firewall back on and synced the device.
- **Verified:** the PC returned to **Compliant** and Outlook opened again.
- **Time taken:** 10 minutes hands-on, plus waiting for compliance to update
- **Lesson:** Priya could turn the firewall off because she's a local admin on the PC. Standard users can't, which is why most companies don't give staff admin rights.

![Conditional Access result: MFA passed, compliant device failed](screenshots/10-CA-FAILURE.png)

## All tickets

| Jira | Request | Area | Outcome |
| --- | --- | --- | --- |
| WIT-1 | Forgotten password | Accounts | Resolved |
| WIT-2 | Lost laptop | Accounts | Resolved |
| WIT-3 | Account deleted by mistake | Accounts | Resolved |
| WIT-4 | Raised in error without a requester | Jira | Cancelled, re-raised as WIT-6 |
| WIT-5 | Let staff reset their own passwords | Accounts | Resolved after testing |
| WIT-6 | Temporary access for a Sales project | Accounts | Resolved |
| WIT-7 | New phone, can't approve sign-ins | MFA | Resolved |
| WIT-8 | Two-step sign-in for all staff | MFA | Resolved |
| WIT-9 | Shared mailbox for Sales | Email | Resolved |
| WIT-10 | One address for the Finance team | Email | Resolved |
| WIT-11 | Manage a colleague's mailbox while she's away | Email | Resolved |
| WIT-12 | Out-of-office for a member of staff off sick | Email | Resolved |
| WIT-13 | "Missing" email | Email | Resolved, delivered normally |
| WIT-14 | Stop work email on personal devices | Devices | Resolved as a pilot |
| WIT-15 | Account locked | Break and fix | Resolved |
| WIT-16 | Mailbox stopped working | Break and fix | Resolved |
| WIT-17 | Can't open the sales inbox | Break and fix | Resolved |
| WIT-18 | Laptop non-compliant, email blocked | Break and fix | Resolved |

Tickets from the first account tasks were logged in Jira after the work was done, and each one's internal note says so.

## What went wrong and what I learned

- **Windows Hello hung on a virtual machine.** After joining Entra, the first sign-in got stuck setting up a Windows Hello PIN, because the VM has no working TPM security chip. I turned Hello off with an Intune policy. On real laptops I'd leave it on.
- **I tested too soon.** Mailbox permissions, dynamic groups, sign-in logs and compliance all took minutes, sometimes an hour, to catch up. More than once a fix looked broken when it simply hadn't applied yet.
- **Error messages can mislead.** "Insufficient privileges" when removing someone from a group actually meant "this is a dynamic group". "Account locked" can also mean a sign-in from a malicious IP address. The real cause was always in the logs.
- **Priya ended up as a local admin on her PC.** The setting that prevents this only applies at the moment a device joins, and I changed it too late. In a real company I'd remove her rights, and Break 4 shows why.
- **Secure Score went down, not up.** It fell from 48.69% to 41.76% because it counts users who have actually registered for MFA, and half my test users hadn't signed in since MFA became mandatory. Two other recommendations need an Entra ID P2 licence, which Business Premium doesn't include.

## Full lab notes

Every task, snag and decision is written up in [LAB-NOTES.md](LAB-NOTES.md), split into parts that match the screenshot numbers:

| Part | Area |
| --- | --- |
| [00](LAB-NOTES.md#00-ticketing-system) | Ticketing system (Jira) |
| [01](LAB-NOTES.md#01-tenant-set-up) | Tenant set-up |
| [02–03](LAB-NOTES.md#02-users) | Users, groups and licensing |
| [04](LAB-NOTES.md#04-account-support-tickets) | Account support tickets |
| [05](LAB-NOTES.md#05-mfa-and-conditional-access) | MFA and Conditional Access |
| [06](LAB-NOTES.md#06-email-requests) | Email requests |
| [07–08](LAB-NOTES.md#07-windows-device-build) | Building the PC and joining it to Entra |
| [09](LAB-NOTES.md#09-managing-the-pc-with-intune) | Managing the PC with Intune |
| [10](LAB-NOTES.md#10-break-and-fix) | Break and fix |

## Repository layout

```
m365-helpdesk-lab/
├── README.md        This page
├── LAB-NOTES.md     Full notes for every part of the lab
└── screenshots/     Evidence, named by part (for example 04-RESET-02.png)
```
