# Lab notes

Full notes for the [Microsoft 365 Helpdesk Lab](README.md). Each part matches a screenshot prefix: screenshots starting `04-` belong to part 04, for example.

- [00. Ticketing system](#00-ticketing-system)
- [01. Tenant set-up](#01-tenant-set-up)
- [02. Users](#02-users)
- [03. Groups and licensing](#03-groups-and-licensing)
- [04. Account support tickets](#04-account-support-tickets)
- [05. MFA and Conditional Access](#05-mfa-and-conditional-access)
- [06. Email requests](#06-email-requests)
- [07. Windows device build](#07-windows-device-build)
- [08. Joining the PC to Entra and Intune](#08-joining-the-pc-to-entra-and-intune)
- [09. Managing the PC with Intune](#09-managing-the-pc-with-intune)
- [10. Break and fix](#10-break-and-fix)

---

## 00. Ticketing system

I set up Jira Service Management (free plan) so every request in the lab goes through a real helpdesk tool rather than living only in my notes.

- Created a service space called **Windrush IT Helpdesk** with the key **WIT**, so tickets are numbered WIT-1, WIT-2 and so on.
- Cut the template's request types down to the ones this lab uses: Reset password, Request access, Email or mailbox request, Report lost or stolen device, Report a problem and Get IT help. I hid the rest rather than deleting them.
- Grouped them on the portal under Accounts and access, Email, Devices and General help, so staff can find the right form quickly.
- Logged the part 04 tickets retrospectively, on behalf of each user. Each internal note starts with "Logged retrospectively", so the record is honest about when the work was done.
- **WIT-4** was raised by mistake with no requester. I cancelled it with a note explaining why and raised it again as WIT-6. On a real helpdesk you don't delete tickets, you close them with a reason.

**Incident or service request?** An incident is something that used to work and is now broken, like a lost laptop or a locked account. A service request is someone asking for something new, like access to a group.

**Time taken** on each ticket means hands-on time. Jira records the time from raising to resolving separately.

**Evidence:** [00-JIRA-SETUP-01](screenshots/00-JIRA-SETUP-01.png), [00-JIRA-SETUP-02](screenshots/00-JIRA-SETUP-02.png), [00-JIRA-SETUP-03](screenshots/00-JIRA-SETUP-03.png), [11-JIRA-QUEUE](screenshots/11-JIRA-QUEUE.png)

---

## 01. Tenant set-up

- Started a Microsoft 365 Business Premium trial for Windrush Traders and turned off recurring billing straight away. The trial ends on 16/12/2026.
- Protected my admin account, `amaan.admin`, with Microsoft Authenticator under security defaults.
- Created a break-glass account, `emergency.admin`: Global Admin, unlicensed, with a long random password. A break-glass account is an emergency admin account for getting back in when normal sign-in or security controls fail. It's excluded from Conditional Access in part 05, so it can't be locked out by the same policies.
- Reviewed **Service health** and the **Message center**.

**Why service health matters:** before troubleshooting a fault that several users report, check service health. If Microsoft already has an incident open, tell users and stop troubleshooting locally.

**Secure Score baseline:** 48.69% (130/267 points), taken on 24/11/2026, before part 05 changed anything. See [part 09](#secure-score-before-and-after) for the after figure.

**Evidence:** [01-BILLING-OFF](screenshots/01-BILLING-OFF.png), [01-ADMIN-MFA](screenshots/01-ADMIN-MFA.png), [01-SERVICE-HEALTH](screenshots/01-SERVICE-HEALTH.png), [01-SECURE-SCORE-BEFORE](screenshots/01-SECURE-SCORE-BEFORE.png)

---

## 02. Users

- Created 8 users: 2 by hand (Priya Shah and Daniel Okafor) and 6 from a CSV upload.
- Gave each a job title, department and UK office location.
- Created them **unlicensed**, so licences could be assigned by group in part 03.

**Evidence:** [02-USER-HAND](screenshots/02-USER-HAND.png), [02-CSV-FILE](screenshots/02-CSV-FILE.png), [02-CSV-RESULT](screenshots/02-CSV-RESULT.png), [02-ACTIVE-USERS](screenshots/02-ACTIVE-USERS.png)

---

## 03. Groups and licensing

- Created three security groups: **SG-Sales**, **SG-Finance** and **SG-IT**.
- Assigned Business Premium **by group**: 9 of 25 licences used (8 through groups, plus my admin account directly).
- Converted all three into **dynamic groups**, so people are added automatically by department.

**Mover test:** changed Ben's department from Finance to Sales. He moved groups automatically and kept his licence. Then I changed it back.

**Leaver test:** changed Luca's department from Finance to Contractor. He dropped out of SG-Finance and lost his licence automatically. Setting it back to Finance restored both.

**Takeaway:** one field on the user record drives both access and licensing. That makes joiners, movers and leavers quick, but it also means a typo in that field can cut someone off (see Break 2 in part 10).

**Evidence:** [03-GROUP-MEMBERS](screenshots/03-GROUP-MEMBERS.png), [03-GROUP-LICENSES](screenshots/03-GROUP-LICENSES.png), [03-INHERITED-LICENSE](screenshots/03-INHERITED-LICENSE.png), [03-FIRST-SIGNIN-01](screenshots/03-FIRST-SIGNIN-01.png), [03-FIRST-SIGNIN-02](screenshots/03-FIRST-SIGNIN-02.png), [03-DYNAMIC-RULE-01](screenshots/03-DYNAMIC-RULE-01.png), [03-DYNAMIC-RULE-02](screenshots/03-DYNAMIC-RULE-02.png), [03-MOVER](screenshots/03-MOVER.png), [03-LEAVER](screenshots/03-LEAVER.png)

---

## 04. Account support tickets

Five routine account requests, each done as the admin and then checked from the user's side in a private window.

### Ticket A (WIT-1): forgotten password

- **Checked:** confirmed it was Mei by calling her back on the mobile number in the company directory, not the number she called from (simulated in the lab). If a callback wasn't possible, I'd confirm with her line manager over Teams.
- **Action:** Microsoft 365 admin centre > Active users > Mei Tanaka > Reset password, with "require a password change at next sign-in" ticked.
- **Verified:** signed in as Mei in a private window. The temporary password worked once and forced a new one.
- **Time taken:** 10 mins
- **Evidence:** [04-RESET-01](screenshots/04-RESET-01.png), [04-RESET-02](screenshots/04-RESET-02.png)

### Ticket B (WIT-2): lost laptop

- **Action:** blocked Tom's sign-in (09:36) and signed him out of all sessions (09:42).
- **Verified:** a private window showed an account-disabled message.
- **Resolution:** the laptop was found, so I unblocked him at 09:50.
- **Snag:** Outlook returned error 401 at 09:52 until the old session cleared. Tom signed in normally at 09:59, about 9 minutes after the unblock. Microsoft says to allow up to 15.
- **Lesson:** tell users an unblock can take a few minutes, and to close and reopen their browser.
- **Time taken:** 23 mins
- **Evidence:** [04-BLOCK-01](screenshots/04-BLOCK-01.png), [04-BLOCK-02](screenshots/04-BLOCK-02.png), [04-BLOCK-03](screenshots/04-BLOCK-03.png), [04-BLOCK-04](screenshots/04-BLOCK-04.png), [04-BLOCK-05](screenshots/04-BLOCK-05.png), [04-BLOCK-06](screenshots/04-BLOCK-06.png)

### Ticket C (WIT-3): account deleted by mistake

- **Request:** Luca couldn't sign in. His account had been deleted by mistake while processing a different leaver.
- **Checked:** he wasn't in Active users but was in Deleted users, so still within the 30-day recovery window.
- **Action:** Deleted users > Luca > Restore user, with a new temporary password and a change required at next sign-in (deleted 10:01, restored 10:04).
- **Verified:** Luca was back in Active users and in SG-Finance automatically, because his department hadn't changed. His licence returned and his mailbox opened with his old email.
- **Note:** after 30 days a deleted user is gone for good, along with their mailbox, so restores are time-sensitive.
- **Time taken:** 5 mins
- **Evidence:** [04-RESTORE-01](screenshots/04-RESTORE-01.png), [04-RESTORE-02](screenshots/04-RESTORE-02.png), [04-RESTORE-03](screenshots/04-RESTORE-03.png)

### Ticket D (WIT-6): temporary access for a project

- **Request:** Ben is helping the Sales team on a project for a few weeks and needs access to their resources.
- **Checked:** SG-Sales is dynamic, so its members come from their department. Ben can't be added by hand, and changing his department would wrongly move his licence and Finance access.
- **Action:** created an assigned security group, **SG-Sales-Project**, and added Ben.
- **Verified:** Ben is listed in SG-Sales-Project and is still in SG-Finance.
- **Snag:** I first tried adding Ben to SG-Sales directly, and it was refused because it's dynamic.
- **Why a separate group?** Dynamic groups suit permanent membership by role. Temporary or project access is cleaner in its own assigned group: when the project ends, I remove Ben from one group and nothing else changes.
- **Time taken:** 5 mins
- **Evidence:** [04-GROUP-ADD-01](screenshots/04-GROUP-ADD-01.png), [04-GROUP-ADD-02](screenshots/04-GROUP-ADD-02.png), [04-JIRA-WIT-6](screenshots/04-JIRA-WIT-6.png)

*This ticket was first raised as WIT-4 by mistake, with no requester (see part 00).*

### Ticket E (WIT-5): let staff reset their own passwords

- **Request:** staff keep calling the helpdesk for password resets. Could they reset their own?
- **Checked:** self-service password reset (SSPR) was off for all users.
- **Action:** Entra > Password reset > Properties > Self service password reset enabled: **All**. Method settings left at their defaults.
- **Verified:** the audit log shows "Update SSPR Settings: Success" at 10:29 on 18/11/2026. After part 05, I tested it as Priya, a standard user, at `aka.ms/sspr`, and it worked (see [part 05](#ticket-wit-5-closed-sspr-tested)).
- **Note:** admins always have SSPR enabled and must use two methods, so the test has to use a normal user, not Daniel.
- **Time taken:** 10 mins
- **Evidence:** [04-SSPR-01](screenshots/04-SSPR-01.png)

### Helpdesk Administrator role test

Real helpdesks don't work from a Global Admin account, so I gave Daniel Okafor the **Helpdesk Administrator** role and tried each task as him.

| Task | Result as Daniel | Least-privileged role that can do it |
| --- | --- | --- |
| Reset a normal user's password (Grace) | Available, worked | Helpdesk Administrator |
| Sign out of all sessions | Available | Helpdesk Administrator |
| Block sign-in | Option not shown | User Administrator |
| Delete a user | Option not shown | User Administrator |
| Manage groups or username | Option not shown | User Administrator |
| Assign a licence | Tab visible but read-only: "You don't have permissions to edit licenses" | License Administrator |
| Reset a Global Admin's password (`amaan.admin`) | Button shown, refused on submit: "We could not reset the password for this user" | Privileged Authentication Administrator |

**Evidence:** the audit log recorded "Reset user password" at 12:05 on 18/11/2026, initiated by `daniel.okafor`, target `grace.adeyemi`.

**Takeaway:** restricted actions were hidden, read-only, or refused on submit, and every reset was traceable in the audit log.

**Evidence:** [04-HELPDESK-RESET](screenshots/04-HELPDESK-RESET.png), [04-HELPDESK-DENIED](screenshots/04-HELPDESK-DENIED.png), [04-HELPDESK-LICENSE](screenshots/04-HELPDESK-LICENSE.png), [04-HELPDESK-COMPARISON](screenshots/04-HELPDESK-COMPARISON.png), [04-AUDIT-LOG-01](screenshots/04-AUDIT-LOG-01.png), [04-AUDIT-LOG-02](screenshots/04-AUDIT-LOG-02.png)

---

## 05. MFA and Conditional Access

### Replacing security defaults with Conditional Access (WIT-8)

**Request (Grace):** "Can we make everyone use two-step sign-in?"

- Turned off **security defaults** (Entra > Overview > Properties). You have to turn them off before Conditional Access can be used.
- Straight away, created a Conditional Access policy from Microsoft's template, **"Require multifactor authentication for all users"**, and switched it on, so the tenant wasn't left without MFA.
- **Excluded `emergency.admin`**, so the break-glass account still works if MFA ever breaks.
- The template also excludes whoever creates the policy, which was my own Global Admin account. I removed that exclusion after confirming my admin account already had Authenticator set up, so only the break-glass account is exempt.

**Tested:** signed in as Priya in a private window. She had to set up Microsoft Authenticator before getting in. The screen went straight to "Install Microsoft Authenticator" instead of the older "More information required" page most guides show. Signing in again in a fresh window gave an MFA prompt, and the sign-in log's Conditional Access tab showed the policy applied with **Success**.

*Logged retrospectively, because I did the work before raising the ticket.*

**Time taken:** 7 mins

**Evidence:** [05-SECURITY-DEFAULTS](screenshots/05-SECURITY-DEFAULTS.png), [05-CA-POLICY](screenshots/05-CA-POLICY.png), [05-CA-EXCLUDE](screenshots/05-CA-EXCLUDE.png), [05-REGISTER-01](screenshots/05-REGISTER-01.png), [05-REGISTER-02](screenshots/05-REGISTER-02.png), [05-CA-SIGNIN-LOG](screenshots/05-CA-SIGNIN-LOG.png)

### New phone, can't approve sign-ins (WIT-7)

**Request (Priya):** "I got a new phone and can't approve sign-ins."

- **Checking it's her:** "I've got a new phone" is a common line in account takeover attempts. Before changing anything I'd confirm the caller, for example by calling back on the number on file.
- Simulated the wiped phone by deleting Priya's account from my Authenticator app.
- Entra > Users > Priya Shah > Authentication methods > **Require re-register MFA**. Her list then showed "No usable authentication methods".
- Clicked **Revoke sessions**, so any existing sign-ins had to start again.
- Priya signed in with her password and was walked through Authenticator set-up from scratch.

**Note:** after the reset, "Default sign-in method" still said Microsoft Authenticator. That's only a leftover preference for which method to offer first. With nothing registered it does nothing, so the reset hadn't failed.

**Time taken:** 20 mins

**Evidence:** [05-NEW-PHONE-01](screenshots/05-NEW-PHONE-01.png), [05-NEW-PHONE-02](screenshots/05-NEW-PHONE-02.png)

### Ticket WIT-5 closed: SSPR tested

As Priya, I went to `aka.ms/sspr`, chose "I forgot my password", verified with Authenticator and set a new password. The Entra audit log shows the reset under Self-service Password Management, with Priya as the person who did it.

Microsoft's documentation says SSPR may not work on trial tenants. It worked on this one.

**Evidence:** [05-SSPR-02](screenshots/05-SSPR-02.png), [05-SSPR-03](screenshots/05-SSPR-03.png), [04-SSPR-AUDIT](screenshots/04-SSPR-AUDIT.png)

### Going further: Temporary Access Pass

A Temporary Access Pass (TAP) is a short-lived code IT gives a user after checking who they are, so they can sign in and set up a new phone.

**Why it's better than re-register alone:** with re-register, anyone who knows Priya's password can set up "her" new phone. With a TAP, they need a code that IT only hands over after confirming her identity.

1. Enabled Temporary Access Pass in Entra > Authentication methods > Policies.
2. Created a one-hour pass for Priya (08:56–09:56).
3. Priya signed in with the pass instead of her password and could set up her security info at `aka.ms/mysecurityinfo`.
4. Deleted the pass once it had been used.

**What I'd do differently in a real case:**
- I left Priya's old Authenticator registration in place for this test. For a genuinely lost phone I'd delete it first, so the lost phone can't approve sign-ins.
- The code must never go in a ticket, an email or a screenshot. It's given over the phone after the caller's identity is confirmed. I blacked it out of the screenshot.

**Time taken:** 15 mins

**Evidence:** [05-TAP-01](screenshots/05-TAP-01.png), [05-TAP-02](screenshots/05-TAP-02.png), [05-TAP-03](screenshots/05-TAP-03.png)

---

## 06. Email requests

Five email requests, done in the Exchange admin centre and tested by sending real emails between users.

**Where to find things:** Recipients > Mailboxes isn't in the Microsoft 365 admin centre. It's in the separate Exchange admin centre (`admin.exchange.microsoft.com`), and most of this part happens there.

**Lesson:** mailbox permissions can take up to an hour to apply. I tested each change straight after making it, which is why Ticket A looked broken when it wasn't. Next time I'd make all the changes first and test them together.

### Ticket A (WIT-9): shared mailbox for Sales

- **Request:** a single email address the sales team can all use.
- **Action:** created a shared mailbox, **Sales Enquiries** (`sales@`), with Mei and Tom as members. A shared mailbox has no password or licence of its own. Members open it from their own account.
- **Test:** Priya emailed `sales@` and it appeared in Mei's Outlook under her own mailbox. Mei replied from the shared address, and Priya received it from "Sales Enquiries".
- **Snags:**
  1. **The first reply came from Mei's own address.** Opening the shared inbox doesn't make replies come from it. I had to choose `sales@` in the From field.
  2. **Then sending as `sales@` was refused.** The admin centre showed Send as granted to Mei and Tom, so the set-up was right. When I retested that evening (18:48) it worked. I didn't retest in between, so I don't know exactly how long it took.
- **Time taken:** 10 mins
- **Evidence:** [06-SHARED-01](screenshots/06-SHARED-01.png), [06-SHARED-02](screenshots/06-SHARED-02.png)

**Read and manage vs Send as vs Send on behalf:**
- **Read and manage (Full Access):** open and read the mailbox.
- **Send as:** the email looks like it came from the mailbox itself.
- **Send on behalf:** the email shows "Mei Tanaka on behalf of Sales Enquiries".

If someone can see a mailbox but can't send from it, they're usually missing Send as.

### Ticket B (WIT-10): distribution list for Finance

- **Request:** one address that emails the whole Finance team.
- **Action:** created a distribution list, **All Finance** (`finance@`), with Aisha as owner and Luca and Ben as members. Joining is closed. External senders are blocked, because an internal Finance list that anyone online can email is an easy target for spam and fake invoices.
- **Test:** Priya emailed `finance@` and Ben received it, with the To line showing All Finance.
- **Snag:** I nearly picked "Add a Microsoft 365 group", which is the wrong type. A Microsoft 365 group comes with its own inbox, calendar and SharePoint site. A distribution list just passes the email on to everyone in it.
- **Time taken:** 10 mins
- **Evidence:** [06-DL-01](screenshots/06-DL-01.png), [06-DL-02](screenshots/06-DL-02.png)

**Distribution list vs shared mailbox:** a distribution list sends a copy to each person's own inbox. A shared mailbox is one inbox that several people open.

### Ticket C (WIT-11): Mei to manage Priya's mailbox while she's away

- **Action:** on Priya's mailbox, under Delegation, gave Mei **Read and manage** and **Send as**.
- **Test:** added Priya's mailbox to Mei's folder list, then sent an email from it with Priya in the From field. It arrived showing "From: Priya Shah", and the sent copy is in Priya's Sent Items, viewed from Mei's session.
- **Snags:**
  1. "Open another mailbox" opens Priya's mailbox in a new tab, which made it look as if I'd signed in as Priya. I hadn't: the profile picture still showed Mei. Adding the mailbox to Mei's folder list was clearer.
  2. My first screenshot only showed an email from Priya, which doesn't prove Mei sent it. I retook it from Mei's session so both are visible.
- **Note:** this access should be removed when Priya is back. Delegated access that nobody removes is a common security gap.
- **Time taken:** 20 mins
- **Evidence:** [06-DELEGATE-01](screenshots/06-DELEGATE-01.png), [06-DELEGATE-02](screenshots/06-DELEGATE-02.png), [06-DELEGATE-03](screenshots/06-DELEGATE-03.png)

### Ticket D (WIT-12): out-of-office for Aisha (off sick)

- **Request:** Aisha's manager asked IT to set her out-of-office, because Aisha couldn't do it herself.
- **Action:** turned on automatic replies for Aisha from the Exchange admin centre, without signing in as her.
- **Decisions:**
  - **No reason given in either message.** Her health is private.
  - **Separate internal and external messages.** Internal points to `finance@` and Luca. External only points to `finance@`, so outsiders aren't given a staff name to target.
  - **External replies to contacts only,** so spammers don't get confirmation the address is real.
  - **No end date,** because her return date is unknown.
- **Test:** Priya emailed Aisha and got the automatic reply. Automatic replies only go once per sender, so a second test from Priya wouldn't trigger another.
- **Time taken:** 10 mins
- **Evidence:** [06-OOO-01](screenshots/06-OOO-01.png), [06-OOO-02](screenshots/06-OOO-02.png)

### Ticket E (WIT-13): "missing" email from Priya to Tom

- **Request:** Tom says Priya sent him an email that never arrived.
- **Checked:** the email was in Priya's Sent Items.
- **Action:** ran a message trace (Exchange admin centre > Mail flow > Message trace), sender Priya, recipient Tom, last 2 days.
- **Snag:** the trace was empty at first. Message trace isn't real-time, and new emails can take up to 30 minutes to appear. It showed up when I checked the next day.
- **Result:** delivered to Tom's inbox at 23:03 on 29/11/2026, in the Focused tab. Nothing went wrong in sending or delivery, so I showed Tom how to search all his folders at once.
- **Why it matters:** a message trace settles "I sent it" against "I never got it" with evidence, and shows whether the problem is in sending, delivery or the recipient's mailbox.
- **Time taken:** 15 mins
- **Evidence:** [06-TRACE-01](screenshots/06-TRACE-01.png), [06-TRACE-02](screenshots/06-TRACE-02.png)

---

## 07. Windows device build

Built the company laptop as a Windows 11 Pro (ARM64) virtual machine in UTM on my MacBook. Full specs are in the [README environment table](README.md#environment).

- Named it **WRT-LT-001** (company-type-number), so it looks like a real managed device in Entra and Intune.
- Set it up with a local account, `localadmin`, rather than a Microsoft account, so it was a clean machine ready to join the company.
- **Before picture:** `dsregcmd /status` showed **AzureAdJoined : NO**.

**Evidence:** [07-BUILD](screenshots/07-BUILD.png), [07-DSREGCMD-BEFORE](screenshots/07-DSREGCMD-BEFORE.png)

---

## 08. Joining the PC to Entra and Intune

Joined WRT-LT-001 to Microsoft Entra ID as Priya, so it became a company-managed device enrolled in Intune.

### What I did

1. On the PC: Settings > Accounts > Access work or school > Connect.
2. Left the email box empty and clicked **Join this device to Microsoft Entra ID** underneath. Typing an email into the box only *registers* the device, which is a weaker connection.
3. Signed in as Priya, approved MFA and confirmed the organisation was Windrush Traders.
4. The device enrolled in Intune automatically as part of the join, because Intune's **MDM user scope** is set to **All**: any user who joins a Windows device to Entra enrols it at the same time.

### Proof it worked

`dsregcmd /status`: **AzureAdJoined** changed from NO to **YES**, and Priya could sign in to the PC with her work account.

**Evidence:** [08-AUTO-ENROL](screenshots/08-AUTO-ENROL.png), [08-JOIN-01](screenshots/08-JOIN-01.png), [08-DSREGCMD-AFTER](screenshots/08-DSREGCMD-AFTER.png), [08-PRIYA-SIGNED-IN](screenshots/08-PRIYA-SIGNED-IN.png)

### Snags

1. **Wrong settings page.** I started in Accounts > Your accounts, which only adds an account for apps like Outlook. The join option is under Accounts > Access work or school.
2. **The first sign-in hung on Windows Hello set-up.** Windows tries to set up a Windows Hello PIN on every Entra-joined PC. That needs a TPM security chip, and the VM doesn't have a working one, so set-up waited forever, even after restarts.
   - **Fix:** turned off Windows Hello for Business in Intune in two places: the tenant-wide enrolment setting, which only affects devices enrolling from then on, and a settings catalog profile, which reaches devices already enrolled, like this one. Once the policy reached the PC, Priya could sign in.
   - On real laptops with a TPM I'd leave Hello on, because it's more secure than a password.
3. **Forgot the local admin password.** The account had no security questions, so the only reset option needed a USB reset disk. It wasn't needed in the end, because the Hello fix let Priya sign in. Since Priya is a local admin, the password can be reset with `net user localadmin *` if needed.
   - In a real company, **Windows LAPS** prevents this: it changes each device's local admin password automatically and stores it in Entra, where IT can look it up.

### Finding: Priya is a local admin

`net localgroup administrators` showed Priya in the local Administrators group. The Entra setting "registering user is added as local administrator" only applies at the moment of joining, and I hadn't set it to None in time.

Normal users shouldn't be local admins, because admin rights let malware install itself and let users turn off security settings. In a real company I'd remove her from the group. I left it for this lab, and Break 4 in part 10 shows the risk.

### Entra registered vs joined vs hybrid joined

- **Entra registered:** a personal device. The user adds their work account to their own phone or laptop to reach work apps. The company only manages the work side.
- **Entra joined:** a company-owned device. Users sign in with their work account, and it's managed from the cloud through Intune. **WRT-LT-001 is Entra joined.**
- **Hybrid joined:** joined to an on-premises Active Directory domain and also registered in Entra. Common in older companies moving to the cloud.

**Time taken:** about 2.5 hours hands-on, plus waiting for policies to reach the device.

---

## 09. Managing the PC with Intune

Sent three things to WRT-LT-001 from Intune, then proved each one arrived on the PC.

| Item | Name | What it does |
| --- | --- | --- |
| Compliance policy | WIN-Compliance-Baseline | The PC must be on Windows build 10.0.26300.0 or newer, have a password, and have the firewall on. If not, it's marked non-compliant straight away. |
| Configuration profile | WIN-ScreenLock-5min | Locks the PC after 5 minutes (300 seconds) of inactivity. |
| App | Company Portal | Installed automatically. Staff use it to check their device's status and get company apps. |

All three are assigned to **All devices**. I created all three first and then synced the PC once, because most of this part is waiting for Intune.

**Compliance vs configuration:** a compliance policy *checks* the device and reports whether it meets the rules. A configuration profile *changes* the device's settings. Compliance doesn't fix anything on its own. It flags the device, and that flag can then be used to block access.

### Proof it worked

- **In Intune:** WRT-LT-001 shows **Compliant**, the configuration profile **Succeeded**, and Company Portal **Installed**.
- **On the PC:** `secpol.msc` > Local Policies > Security Options shows "Interactive logon: Machine inactivity limit" set to **300 seconds**, so the setting really reached the device.
- **Company Portal** on the PC shows WRT-LT-001 as "Can access company resources".

**Evidence:** [09-COMPLIANCE-POLICY](screenshots/09-COMPLIANCE-POLICY.png), [09-CONFIG-PROFILE](screenshots/09-CONFIG-PROFILE.png), [09-APP](screenshots/09-APP.png), [09-INTUNE-STATUS-01](screenshots/09-INTUNE-STATUS-01.png), [09-INTUNE-STATUS-02](screenshots/09-INTUNE-STATUS-02.png), [09-INTUNE-STATUS-03](screenshots/09-INTUNE-STATUS-03.png), [09-SECPOL](screenshots/09-SECPOL.png), [09-COMPANY-PORTAL](screenshots/09-COMPANY-PORTAL.png)

### Snags and notes

- **Company Portal installed despite the ARM64 warning.** Microsoft's documentation says Store apps with ARM64 installers aren't supported, and the PC is ARM64. Choosing the UWP version worked.
- **"Your IT administrator did not make any apps available to you"** in Company Portal is expected. I assigned Company Portal as **Required**, which installs it automatically, not **Available**, which offers it for users to install themselves.
- **"Compliant" before any policy existed.** Intune marks devices with no compliance policy as Compliant by default, which is why the device showed Compliant straight after enrolment. In a real company I'd change that tenant setting to Not compliant, so a device can't pass just because nobody assigned it a policy.
- **Most of this part is waiting.** The profile arrived within minutes, compliance took longer, and the app took longest.

**Time taken:** 90 mins hands-on, plus waiting for policies and the app to reach the PC.

### Going further (WIT-14): email only from a compliant device

**Request (Grace):** "Can we stop staff opening work email on personal devices?"

Created a Conditional Access policy, **CA002-Require-Compliant-Device-Pilot**:
- **Who:** Priya only. It's a pilot, so a mistake affects one person, not the whole company.
- **What:** Office 365 (email, Teams, files).
- **Rule:** only allow access if Intune has marked the device as **compliant**.

**Tested:**
- **On my Mac (not managed by Intune):** blocked, with "Set up your device to get access: Windrush Traders requires you to secure this device…".
- **On WRT-LT-001 (compliant):** Outlook opened normally.

**Why this matters:** it's where identity, device and access connect. The *user* passes MFA, the *device* passes the compliance check, and only then does Conditional Access allow email. If the device stops being compliant, access stops too, which Break 4 in part 10 tests.

**Extra hardening:** added a **Block legacy authentication** policy from Microsoft's template. Security defaults blocked legacy authentication (old sign-in methods that can't do MFA), and my MFA policy didn't, so this closes the gap. Templates don't let you change exclusions during set-up, so I created it switched **Off**, excluded the break-glass account, then switched it **On**.

**Time taken:** 20 mins

**Evidence:** [09-CA-POLICIES](screenshots/09-CA-POLICIES.png), [09-CA-BLOCKED](screenshots/09-CA-BLOCKED.png), [09-CA-ALLOWED](screenshots/09-CA-ALLOWED.png)

### Secure Score: before and after

- **Before (24/11):** 48.69% (130/267 points)
- **After (04/12):** 41.76% (111.5/267)

**Why it went down:** the History tab shows the drop on **2 December**, on "Ensure multifactor authentication is enabled for all users", now 4.5/9. That recommendation counts users who have actually **registered** for MFA, and only 5 of the 10 accounts had. MFA is required for everyone, but users only register the next time they sign in, and in this lab only the accounts I used had signed in. In a real company the rest would register within a day or two.

The other big gaps are two **Identity Protection** recommendations (sign-in risk and user risk policies, 0/7 each). They need an **Entra ID P2** licence, which Business Premium doesn't include.

**Lesson:** Secure Score measures what's actually in place, including users who haven't finished setting up, not just which policies are switched on. A lower number I can explain is more useful than a higher one I can't.

**Evidence:** [01-SECURE-SCORE-BEFORE](screenshots/01-SECURE-SCORE-BEFORE.png), [09-SECURE-SCORE-AFTER](screenshots/09-SECURE-SCORE-AFTER.png)

---

## 10. Break and fix

I broke four things on purpose, then worked each one as a helpdesk ticket: raised it in Jira in the user's words, saw the symptom as the user, found the evidence as an admin, fixed it, and checked the fix as the user.

I made the breaks first and then worked each ticket from the **logs**, not from memory of what I'd changed, to practise finding the cause the way I'd have to on a real helpdesk.

### Break 1 (WIT-15): "It says my account is locked and I can't sign in" (Mei)

- **Symptom:** after about 10 different wrong passwords, Mei's sign-in page said the account was temporarily locked.
- **Evidence:** the Entra sign-in logs show the failed attempts, then error **50053**: "The account is locked, you've tried to sign in too many times with an incorrect user ID or password."
- **Snag:** the failed sign-ins didn't appear in the logs at first. Sign-in logs aren't live and took several minutes to show up.
- **Important detail:** Microsoft uses 50053 for two situations: too many wrong passwords, *or* a sign-in from a known malicious IP address, so an attacker can't tell which happened. Before fixing it I checked the **Location** tab. It matched Mei's normal location, so it was a forgotten password, not someone guessing it.
- **Fix:** reset Mei's password, and she signed in. Cloud accounts have no "unlock" button: the lockout clears on its own after a short time, or a password reset gets the user back in straight away.
- **Time taken:** 5 mins
- **Evidence:** [10-LOCKOUT-01](screenshots/10-LOCKOUT-01.png), [10-LOCKOUT-02](screenshots/10-LOCKOUT-02.png), [10-LOCKOUT-03](screenshots/10-LOCKOUT-03.png)

### Break 2 (WIT-16): "Outlook won't open my mailbox, it just shows an error" (Luca)

- **Symptom:** Outlook on the web showed an error instead of Luca's mailbox, and his Licenses and apps page was empty.
- **How I broke it:** I tried to remove Luca from SG-Finance, but got an **"insufficient privileges"** error, even as a Global Admin. SG-Finance is a dynamic group, so nobody can add or remove members by hand, and the error message doesn't say that. Instead, I changed Luca's department from Finance to Contractor.
- **Evidence:** the audit log shows **Update user** on Luca by `amaan.admin` at 09:55 on 04/12, and its Modified Properties tab shows **Department: Finance → Contractor**. There's no "removed from group" entry by me, because the group rule removed him. With dynamic groups, the evidence is the change to the user's details, not a group change.
- **Snag:** the dynamic group took a while to process and remove him.
- **Fix:** set his department back to Finance. The rule added him back to SG-Finance, his licence returned, and his mailbox opened with all his old email.
- **Lessons:**
  - A wrong value in a user's details, often entered by HR, can silently remove someone's access. It's a classic helpdesk call.
  - Because dynamic groups take time to update, for an urgent leaver I'd **block sign-in first** rather than rely on a group change.
- **Time taken:** 10 mins hands-on, plus waiting for the group to update
- **Evidence:** [10-LICENSE-01](screenshots/10-LICENSE-01.png), [10-LICENSE-02](screenshots/10-LICENSE-02.png), [10-LICENSE-02b](screenshots/10-LICENSE-02b.png), [10-LICENSE-03](screenshots/10-LICENSE-03.png)

### Break 3 (WIT-17): "I can't get into the sales inbox any more" (Tom)

- **Symptom:** Sales Enquiries still showed in Tom's Outlook folder list, but opening it gave "Can't complete your request: you might not have permission to perform this action."
- **Evidence:** the Sales Enquiries Delegation tab showed **Read and manage: 1** (only Mei) and **Send as: 2** (Mei and Tom). Tom had lost the right to *open* the mailbox but kept the right to *send as* it. That half-state is why it still showed in his Outlook but wouldn't open, which is confusing for a user.
- **Snag:** the Delegation tab only shows how many people have each permission, not their names, so I needed two screenshots: one for the mailbox and counts, and one for the member list.
- **Fix:** added Tom back under Read and manage. It took about 60 minutes to apply. After signing in again in a fresh window, he could open Sales Enquiries.
- **Time taken:** 10 mins hands-on, plus waiting for the permission to apply
- **Evidence:** [10-PERMISSION-01](screenshots/10-PERMISSION-01.png), [10-PERMISSION-02](screenshots/10-PERMISSION-02.png), [10-PERMISSION-02b](screenshots/10-PERMISSION-02b.png), [10-PERMISSION-03](screenshots/10-PERMISSION-03.png)

### Break 4 (WIT-18): "My laptop says it needs attention and Outlook won't load" (Priya)

- **How I broke it:** on WRT-LT-001, turned the firewall off with `Set-NetFirewallProfile -All -Enabled False`. Priya could do this herself because she's a local admin on the PC. A standard user couldn't have.
- **Symptom:** Company Portal flagged the device as needing attention, and Priya was blocked from Outlook in Edge on the PC.
- **Evidence:**
  - **Intune:** WRT-LT-001 showed **Not compliant**, and WIN-Compliance-Baseline showed **Firewall: Not compliant**.
  - **Entra sign-in log**, Conditional Access tab: MFA policy **Success**, but **CA002-Require-Compliant-Device-Pilot: Failure**. Priya proved who she was, but the laptop failed the compliance check, so access was refused.
- **Snag:** the Windows devices list in Intune lagged behind the device's own page, so it showed "Compliant" for a while after the device page didn't. The device page is the more up-to-date of the two.
- **Fix:** turned the firewall back on with `Set-NetFirewallProfile -All -Enabled True`, synced the device and waited. WRT-LT-001 went back to **Compliant**, and Priya could open Outlook again.
- **Lesson:** this is why normal users shouldn't be local admins. Without admin rights, Priya couldn't have turned the firewall off.
- **Time taken:** 10 mins hands-on, plus waiting for compliance to update
- **Evidence:** [10-FIREWALL-01](screenshots/10-FIREWALL-01.png), [10-FIREWALL-02](screenshots/10-FIREWALL-02.png), [10-CA-FAILURE](screenshots/10-CA-FAILURE.png), [10-FIREWALL-03](screenshots/10-FIREWALL-03.png)

This break connects parts 08 to 10: the firewall was off, so Intune marked the device non-compliant, so Conditional Access blocked her email.

### What this part taught me

- **Logs first.** Every fix started with evidence: the sign-in logs for the lockout, the audit log for the licence, the Delegation page for the mailbox, and Intune plus Conditional Access for the device.
- **Nothing is instant.** Sign-in logs, dynamic groups, mailbox permissions and compliance all took minutes to update. Knowing to wait, and roughly how long, stops you "fixing" something that's already fixed.
- **Error messages can mislead.** "Insufficient privileges" meant "this is a dynamic group", and "account locked" can also mean a malicious IP address. The cause is in the logs, not the message.
