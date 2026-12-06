Environment

Setting				Value
Company (fictional)	Windrush Traders, windrushtraders.onmicrosoft.com
Subscription			Microsoft 365 Business Premium trial (25 licences)
Users				8 staff + amaan.admin + emergency.admin (unlicensed)
Host				MacBook Pro 14" (M3 Max), UTM, QEMU 10.0 ARM virtual machine
Edition				Windows 11 Pro (ARM64)
Version				26H2
OS build			        10.0.26300.9974
CPU cores			4
Memory				8 GB
Disk				        64 GB
Computer name	        WRT-LT-001 (convention: COMPANY-TYPE-NUMBER)
Local admin account	localadmin (break-glass only; day-to-day user is a standard Entra account)
Activation			Not activated (lab only)


Step 1 - Tenant:
Business Premium trial for Windrush Traders → recurring billing turned off straight away (trial expires 16/12/2026) → admin account amaan.admin protected with Microsoft Authenticator under security defaults → emergency.admin created: Global Admin, unlicensed, long random password, excluded from Conditional Access in step 5 → service health and message center reviewed.
Pending: Secure Score baseline on Fri 20 Nov (score still calculating), before step 5.

Step 2 - Users:
8 users: 2 by hand (Priya Shah, Daniel Okafor), 6 by CSV upload → each with job title, department and UK location → created unlicensed so licensing could be done by group.

Step 3 - Groups and licences:
SG-Sales, SG-Finance, SG-IT security groups → Business Premium assigned by group, 9/25 used (8 via groups + admin direct) → converted all three to dynamic groups by department → mover test: changed Ben’s department Finance → Sales, he moved groups automatically and kept his licence, then changed back.

Before troubleshooting a fault that several users report, check service health. If Microsoft has an incident open, tell users and stop troubleshooting locally. (See 01-SERVICE-HEALTH.png)

Leaver test: changed Luca’s department Finance → Contractor → he dropped out of SG-Finance and lost his Business Premium licence automatically → set it back to Finance → group membership and licence returned. One field on the user record drives access and licensing.

Step 4 - Account tickets
“Capture evidence” section:
- Request
- What you checked
- What you changed
- How you verified it
- Minutes taken

Ticket A (WIT-1):
Forgotten password -> Identity verification through calling back on number in company directory (Lab: simulated) -> M365 admin centre, Active users, Mei, Reset password. Automatic "Require change at next sign-in" checked -> Signed in as Mei in a private window, temp password worked once and forced a new password -> Time: 10 mins

Checked: Verified identity by calling Mei back on the mobile number held in the company directory, not the number she called from, before resetting. If a callback wasn’t possible, I’d confirm with her line manager over Teams.

Ticket B (WIT-2):
Lost laptop -> Blocked sign-in+revoked sessions in Entra -> Confirmed account-disabled message in private window -> Unblocked -> 23 mins

After unblocking (09:50), Outlook returned error 401 (09:52) until the old session was cleared and Exchange caught up. Tom signed in normally at 09:59, about 9 minutes after the unblock. Microsoft’s message says to allow up to 15. Lesson: tell users an unblock can take a few minutes, and to close and reopen the browser.

Ticket C (WIT-3):
Luca can't sign in, his account was deleted by mistake when processing a different leaver -> Luca wasn't in active users but was in deleted users, so the account was still within the 30 day recovery window -> M365 admin centre, Users, Deleted Users, Luca, Restore user, with new temp password and change at next sign-in required -> Luca was back in Active users, back in SG-Finance automatically because because his department was unchanged, license returned, and mailbox and old mail opened -> Time: 5 mins

Note: After 30 days a deleted user is permanently gone, along with their mailbox, so restores are time sensitive.

Ticket D (WIT-4, cancelled, then WIT-6) (GOOD FOR INTERVIEW TALK THROUGH):
Ben is helping the Sales team on a project for a few weeks and needs access to their resources -> SG-Sales is a dynamic group (Membership comes from department), so Ben can't be added manually, and changing his department would wrongly move his license and Finance access -> Created an assigned security group SG-Sales-Project, and added Ben as a member -> Ben is listed is SG-Sales-Project's members and is still in SG-Finance -> Time: 5 minutes

Note: First tried adding Ben to SG-Sales directly. Refused because it's a dynamic group. Dynamic groups suit permanent membership by role. Temporary or project access needs a separate assigned group.

“why didn’t you just add him to the existing group?”: When Ben’s project ends, you remove him from one group and nothing else changes.

Ticket E (WIT-5):
Users keep calling the Helpdesk for password resets. Let them reset their own -> Self-service password reset was off for all users -> Entra, password reset, properties, self service password reset enabled: All. Method settings left at defaults -> Audit log shows "Update SSPR Settings - Success" at 10:29am on 18/11/2026 -> (After step 5) Tested as (non admin user) at aka.ms/ssrp via "I forgot my password", verified with Authenticator: __ -> Time: 10 mins

Note: The settings page says admins are always enabled for SSPR and must use two methods, so the test has to use a normal user, not Daniel.

Helpdesk Administrator role test (Daniel Okafor)

Task					                              Result as Daniel	               Least-privileged role that can do it
Reset a normal user’s password (Grace)	      Available, worked	Helpdesk Administrator
Sign out of all sessions		                              Available		Helpdesk Administrator
Block sign-in				                              Option not shown	User Administrator
Delete a user				                              Option not shown	User Administrator
Manage groups / username		                      Option not shown	User Administrator
Assign a licence			                              Tab visible but read-only: “You don’t have permissions to edit licenses”						License Administrator
Reset Global Admin’s password (amaan.admin)	Button shown, refused on submit: “We could not reset the password for this user”				Privileged Authentication Administrator

Evidence: Audit log recorded “Reset user password” at 12:05 on 18/11/2026, initiated by daniel.okafor, target grace.adeyemi.
Takeaway: Day-to-day helpdesk work used a Helpdesk Administrator account, not Global Admin. Restricted actions were either hidden, read-only, or refused on submit, and every reset was traceable in the audit log

Step 5 notes:
Default sign-in method still says "Microsoft Authenticator notification". That's only a leftover preference for which method to offer first. Since no methods are registered, it has nothing to use, and it'll be replaced when she sets up her new phone. The reset didn't fail.

Microsoft's documentation says SSPR may not work on trials, but it did here. Put that in your notes, because it shows you checked the docs and then tested anyway.

A break glass account is a highly privileged emergency account used to regain system or administrative access when normal sign-in methods or identity controls fail

Step 5 Hard Path ticket:
"The old Authenticator registration was left in place for this test. In a real lost-phone case I'd delete it first, so the lost device can't approve sign-ins."


## Step 6: Exchange Online (29/11/2026)

Five email requests, all done in the Exchange admin centre and tested by sending real emails between users.

**General snag:** Recipients > Mailboxes isn't in the Microsoft 365 admin centre. It's in the separate Exchange admin centre (admin.exchange.microsoft.com). Most of this step happens there.

**Lesson:** the walkthrough says to make all the permission changes first and test them together later, because permissions can take up to an hour to apply. I tested each one straight after making it, which is why Ticket A looked broken when it wasn't.

---

### Ticket A ([WIT-9]): shared mailbox for Sales

**Request:** a single email address the sales team can all use.

**What I did:** created a shared mailbox, **Sales Enquiries** (sales@), and added Mei and Tom as members. A shared mailbox has no password or licence of its own. Members open it from their own account.

**Test:** Priya emailed sales@ and it showed up in Mei's Outlook under her own mailbox. Mei then replied from the shared address, and Priya received the reply from "Sales Enquiries".

**Snags:**
1. **The first reply came from Mei's own address.** Opening the shared inbox doesn't automatically make replies come from it. I had to choose sales@ in the From field.
2. **Then sending as sales@ was refused.** The admin centre showed Send as was granted for both Mei and Tom, so the setup was right. When I retested that evening (18:48) it worked. The permission just hadn't finished applying. I didn't retest in between, so I don't know exactly how long it took.

**Read and manage vs Send as vs Send on behalf:**
- **Read and manage (Full Access):** open and read the mailbox.
- **Send as:** the email looks like it came from the mailbox itself.
- **Send on behalf:** the email shows "Mei Tanaka on behalf of Sales Enquiries".
If someone can see a mailbox but can't send from it, they're usually missing Send as.

**Time taken:** 10 mins

---

### Ticket B ([WIT-10]): distribution list for Finance

**Request:** one address that emails the whole Finance team.

**What I did:** created a distribution list, **All Finance** (finance@), with Aisha as owner and [members]. Joining is closed. External senders are blocked, because an internal Finance list that anyone online can email is an easy target for spam and fake invoice scams.

**Test:** Priya emailed finance@ and [user] received it, with the To: line showing All Finance.

**Snag:** I nearly used "Add a Microsoft 365 group", which is the wrong type. A Microsoft 365 group comes with its own inbox, calendar and SharePoint site. A distribution list just passes the email on to everyone on it.

**Distribution list vs shared mailbox:** a distribution list sends a copy to each person's own inbox. A shared mailbox is one inbox that several people open.

**Time taken:** 10 mins

---

### Ticket C ([WIT-11]): Mei to manage Priya's mailbox while she's away

**What I did:** on Priya's mailbox, under Delegation, gave Mei **Read and manage** and **Send as**.

**Test:** added Priya's mailbox to Mei's folder list, then sent an email from it with Priya in the From field. It arrived showing "From: Priya Shah". The sent copy is in Priya's Sent Items, which proves it came from Mei's session.

**Snags:**
1. "Open another mailbox" opens Priya's mailbox in a new tab, which made it look like I'd signed in as Priya. I hadn't: the profile picture still showed Mei. Adding Priya's mailbox to Mei's folder list was clearer.
2. My first screenshot only showed an email from Priya. That doesn't prove Mei sent it, since Priya could have sent it herself. I retook it from Mei's session so both are visible.

**Note:** this access should be removed when Priya is back. Delegated access that nobody removes is a common security gap.

**Time taken:** 20 mins

---

### Ticket D ([WIT-12]): out-of-office for Aisha (off sick)

**Request:** Aisha's manager asked IT to set her out-of-office, because Aisha can't do it herself.

**What I did:** turned on automatic replies for Aisha from the Exchange admin centre, with no need to sign in as her.

**Decisions I made:**
- **No reason given in either message.** Her health is private.
- **Separate internal and external messages.** Internal points to finance@ and Luca. External only points to finance@, so outsiders aren't given a staff name to target.
- **External replies to contacts only,** so spammers don't get confirmation the address is real.
- **No end date,** because her return date is unknown.

**Test:** Priya emailed Aisha and got the automatic reply. Automatic replies are only sent once per sender, so a second test from Priya wouldn't trigger another.

**Time taken:** 10 mins

---

### Ticket E ([WIT-13]): "missing" email from Priya to Tom

**Request:** Tom says Priya sent him an email that never arrived.

**What I did:**
1. Checked Priya's Sent Items: the email had been sent.
2. Ran a message trace in the Exchange admin centre (Mail flow > Message trace), with sender Priya, recipient Tom, over the last 2 days.

**Snag:** the trace showed nothing at first. Message trace isn't real-time, and new emails can take up to 30 minutes to appear. It showed up when I looked for it the next day.

**Result:** [Delivered at 23:03:51 (UTC) on 11/29/2026. It had gone to Tom's Focused tab.]

**Why this matters:** message trace settles the "I sent it" / "I never got it" argument with evidence, and shows whether the problem is in sending, delivery or the recipient's mailbox.

**Time taken:** 15 mins

Step 8: Join and enrol
Joined the Windows 11 VM (WRT-LT-001) to Microsoft Entra ID as Priya, so it became a company-managed device enrolled in Intune.

### What I did
1. On the VM, went to **Settings > Accounts > Access work or school > Connect**.
2. Left the email box empty and clicked **"Join this device to Microsoft Entra ID"** underneath. Typing an email into the box only *registers* the device, which is a different, weaker connection.
3. Signed in as Priya, approved MFA and confirmed the organisation was Windrush Traders.
4. The device enrolled in Intune automatically as part of the join.

### Proof it worked
- **`dsregcmd /status`:** AzureAdJoined changed from **NO** (step 7) to **YES**. TenantName shows **Windrush Traders**, and AzureAdPrt is **YES**, which means single sign-on to Microsoft 365 works.
- Screenshots: `08-JOIN-01.png` (the join link), `08-DSREGCMD-AFTER.pn`

### Snags
1. **Wrong settings page.** I started in Accounts > Your accounts, which only adds an account for apps like Outlook. The join option is in a separate place: Accounts > Access work or school.
2. **The first sign-in hung on Windows Hello setup.** Windows tries to set up a Windows Hello PIN on every Entra-joined PC. That needs a TPM (a security chip), and the VM doesn't have a working one, so setup waited forever, even after restarts.
   - **Fix:** turned off Windows Hello for Business in Intune in two places: the tenant-wide enrolment setting, which only affects devices enrolling from then on, and a settings catalog profile, which reaches devices already enrolled, like this one. Once the policy reached the VM, Priya could sign in.
   - On real laptops with a TPM I'd leave Hello on, because it's more secure than a password.
3. **Forgot the local admin password.** The account had no security questions, so the only reset option needed a USB reset disk. It wasn't needed in the end, because the Windows Hello fix let Priya sign in. Since Priya is a local admin (see below), the password can be reset with `net user localadmin *` if it's ever needed.
   - In a real company, **Windows LAPS** prevents this: it changes each device's local admin password automatically and stores it in Entra, so IT can look it up.

### Finding: Priya is a local admin
`net localgroup administrators` showed Priya in the local Administrators group (`08-LOCAL-ADMINS.png`). The Entra setting "registering user is added as local administrator" only applies at the moment of joining, and it wasn't set to None before the PC joined.

Normal users shouldn't be local admins, because admin rights let malware install itself and let users turn off security settings. In a real company I'd remove her from the group. I left it for this lab.

### Interview note: Entra registered vs joined vs hybrid joined
- **Entra registered:** a personal device (bring your own device). The user adds their work account to their own phone or laptop to reach work apps. The company only manages the work side.
- **Entra joined:** a company-owned device. Users sign in with their work account, and it's managed from the cloud through Intune. **This is what WRT-LT-001 is.**
- **Hybrid joined:** joined to an on-premises Active Directory domain and also registered in Entra. Common in older companies moving to the cloud.

**Time taken:** about 2.5 hours hands-on, plus waiting for policies to reach the device.

Step 9: Manage the PC with Intune
Sent three things to WRT-LT-001 from Intune (a compliance policy, a configuration profile and an app), then proved each one arrived on the PC.

### What I set up
| Item | Name | What it does |
| --- | --- | --- |
| Compliance policy | WIN-Compliance-Baseline | The PC must be on Windows build 10.0.26300.0 or newer, have a password, and have the firewall on. If not, it's marked non-compliant straight away. |
| Configuration profile | WIN-ScreenLock-5min | Locks the PC after 5 minutes (300 seconds) of inactivity. |
| App | Company Portal | Installed automatically on all devices. Staff use it to check their device's status and get company apps. |

All three are assigned to **All devices**. I created all three first, then synced the PC once, because most of this step is waiting for Intune to deliver.

**Compliance vs configuration:** a compliance policy *checks* the device and reports whether it meets the rules. A configuration profile *changes* the device's settings. Compliance on its own doesn't fix anything. It just flags the device, and that flag can then be used to block access (see the hard path).

### Proof it worked
- **In Intune:** WRT-LT-001 shows compliance **Compliant**, the configuration profile **Succeeded**, and Company Portal **Installed**.
- **On the PC:** `secpol.msc` > Local Policies > Security Options shows "Interactive logon: Machine inactivity limit" set to **300 seconds**, so the setting really reached the device.
- **Company Portal** on the PC shows WRT-LT-001 as "Can access company resources" (compliant).

### Snags and notes
- **Company Portal installed despite the ARM64 warning.** Microsoft's documentation says Store apps with ARM64 installers aren't supported, and my VM is ARM64. Choosing the UWP version worked.
- **"Your IT administrator did not make any apps available to you"** in Company Portal is expected. I assigned Company Portal as **Required**, which installs it automatically, not **Available**, which offers it in the portal for users to install themselves. Nothing was set as Available, so the list is empty.
- **Most of this step is waiting.** The profile arrived within minutes, compliance took longer, and the app took longest, because it needs the Intune Management Extension to install itself first.

**Time taken:** 90 mins hands-on, plus waiting for policies and the app to reach the PC.

---

### Hard path ([WIT-14]): email only from a compliant device

**Request (Grace):** "Can we stop staff opening work email on personal devices?"

**What I did:** created a Conditional Access policy, **CA002-Require-Compliant-Device-Pilot**:
- **Who:** Priya Shah only. It's a pilot, so if it's set up wrong only one person is affected, not the whole company.
- **What:** Office 365 (email, Teams, files).
- **Rule:** only allow access if Intune has marked the device as **compliant**.

**Test:**
- **On my Mac (not managed by Intune):** blocked. Priya got "Set up your device to get access: Windrush Traders requires you to secure this device…".
- **On WRT-LT-001 (compliant):** Outlook opened normally.

**Why this matters:** this is where identity, device and access connect. The *user* (Entra) passes MFA, the *device* (Intune) passes the compliance check, and only then does Conditional Access let her into email. If the device stops being compliant, for example the firewall is turned off, she loses access automatically. That's tested in step 10.

**Extra hardening:** added a **"Block legacy authentication"** Conditional Access policy from Microsoft's template. Security defaults blocked legacy authentication (old sign-in methods that can't do MFA and are used to get around it), and my MFA policy didn't, so this closes that gap. Templates don't let you change exclusions during setup, so I created it **Off**, excluded the emergency account, removed my own admin exclusion, and then switched it **On**.

### Secure Score: before and after
- **Before (24/11):** 48.69% (130/267 points)
- **After (04/12):** 41.76% ([x]/[y] points)

**Why it went down:** the History tab shows the drop on **2 December**, on the recommendation **"Ensure multifactor authentication is enabled for all users"**, now 4.5/9. That recommendation counts users who have actually **registered** for MFA, and only 5 of the 10 accounts had. MFA is required for everyone, but users only register the next time they sign in, and in this lab only the accounts I've used have signed in since. In a real company the rest would register within a day or two.

The other big gaps are two **Identity Protection** recommendations (sign-in risk and user risk policies, 0/7 each). They need an **Entra ID P2** licence, which Business Premium doesn't include, so they can't be fixed on this plan.

**Lesson:** Secure Score measures what's actually in place, including users who haven't finished setting up, not just which policies are switched on. A lower number with a clear explanation is more useful than a higher number I can't explain.

**Time taken:** 20 mins

Intune marks devices with no compliance policy as Compliant by default (a tenant setting), so "Compliant" only means something once a policy is assigned. This is why the Compliance picture could be taken before any policies as well. In a real company you'd change that default to Not compliant, so a device can't pass just because nobody assigned it a policy.

Step 10: Break and fix
Broke four things on purpose, then worked each one like a real helpdesk ticket: raised it in Jira in the user's words, saw the symptom as the user, found the evidence as an admin, fixed it, and checked the fix as the user.

**Hard path:** I made the breaks first and then worked each ticket from the **logs**, not from memory of what I'd changed. The goal was to practise finding the cause the way I would on a real helpdesk, where I wouldn't know what had happened.

---

### Break 1 ([WIT-15]): "It says my account is locked and I can't sign in" (Mei)

**Symptom:** after about 10 different wrong passwords, Mei's sign-in page said the account was temporarily locked.

**Evidence:** Entra sign-in logs show the failed attempts, then error **50053**: "The account is locked, you've tried to sign in too many times with an incorrect user ID or password."

**Snag:** the failed sign-ins didn't appear in the logs at first. Sign-in logs aren't live and took several minutes to show up.

**Important detail:** Microsoft uses the same error code, 50053, for two situations: too many wrong passwords, *or* a sign-in attempt from a known malicious IP address. That's so an attacker can't tell which one happened. So before fixing it I checked the **Location** tab: it matched the user's normal location, so it was a forgotten password, not someone guessing it.

**Fix:** reset Mei's password (as in step 4). She signed in successfully. Cloud accounts have no "unlock" button. The lockout clears on its own after a short time, or a password reset (or self-service reset) gets the user back in straight away.

**Time taken:** 5 mins

---

### Break 2 ([WIT-16]): "Outlook won't open my mailbox, it just shows an error" (Luca)

**Symptom:** Outlook on the web showed an error instead of Luca's mailbox, and his Licenses and apps page was empty.

**How I broke it:** I tried to remove Luca from SG-Finance directly, but got an **"insufficient privileges"** error, even as a Global Admin. That's because SG-Finance is a **dynamic group**: its members are set by a rule (department = Finance), so nobody can add or remove people by hand. The error message is misleading. Instead, I changed Luca's **Department** from Finance to Contractor.

**Evidence:** the Entra audit log shows **"Update user"** on Luca by amaan.admin at 09:55 on 04/12, and the Modified Properties tab shows **Department: Finance → Contractor**. There was no "removed from group" entry by me, because the group rule removed him automatically. With dynamic groups, the evidence to look for is the change to the user's details, not a group change.

**Snag:** the dynamic group took a while to process and remove him. Changes to dynamic groups aren't instant.

**Fix:** set his department back to Finance. The rule added him back to SG-Finance, his licence returned through group-based licensing, and his mailbox opened with all his old email still there.

**Lessons:**
- A wrong value in a user's details (often entered by HR) can silently remove someone's access. This is a classic helpdesk call.
- Because dynamic groups take time to update, for an urgent leaver I'd **block sign-in first** (as in step 4) rather than rely on a group change.

**Time taken:** 5 mins hands-on, plus waiting for the group to update.
**Fix:** reset Mei's password (as in step 4). She signed in successfully. Cloud accounts have no "unlock" button. The lockout clears on its own after a short time, or a password reset (or self-service reset) gets the user back in straight away.

**Time taken:**  15 mins hands on

---

### Break 3 ([WIT-17]): "I can't get into the sales inbox any more" (Tom)

**Symptom:** Sales Enquiries still showed in Tom's Outlook folder list, but opening it gave "Can't complete your request: you might not have permission to perform this action."

**Evidence:** in the Exchange admin centre, the Sales Enquiries Delegation tab showed **Read and manage (Full Access): 1** (only Mei) and **Send as: 2** (Mei and Tom). Tom had lost the right to *open* the mailbox but still had the right to *send as* it. That half-state is why it still showed up in his Outlook but wouldn't open, which is confusing for a user.

**Snag:** the Delegation tab only shows how many people have each permission, not their names, so I needed two screenshots: one for the mailbox and counts, and one for the member list.

**Fix:** added Tom back under Read and manage. Mailbox permission changes took about 60 minutes to apply. After signing in again in a fresh window, he could open Sales Enquiries.

**Time taken:** 10 mins hands-on, plus waiting for the permission to apply.

---

### Break 4 ([WIT-18]): "My laptop says it needs attention and Outlook won't load" (Priya)

**How I broke it:** on WRT-LT-001, turned the firewall off with `Set-NetFirewallProfile -All -Enabled False`. Priya could do this herself because she's a local admin on the PC. A standard user couldn't have.

**Symptom:** Company Portal flagged the device as needing attention, and Priya was blocked from Outlook in Edge on the PC.

**Evidence:**
- **Intune:** WRT-LT-001 showed **Not compliant**, and the WIN-Compliance-Baseline policy showed **Firewall: Not compliant**.
- **Entra sign-in log** for her blocked attempt, Conditional Access tab: **CA002-Require-Compliant-Device-Pilot: Failure**.

This connects steps 8–10: the firewall was off → Intune marked the device non-compliant → Conditional Access blocked her email.

**Snag:** the Windows devices list in Intune lagged behind the device's own page, so it still showed "Compliant" for a while after the device page didn't. The device's own page is the more up-to-date one.

**Fix:** turned the firewall back on with `Set-NetFirewallProfile -All -Enabled True`, synced the device, and waited. WRT-LT-001 went back to **Compliant**, and Priya could open Outlook again.

**Lesson:** this is why normal users shouldn't be local admins. Without admin rights, Priya couldn't have turned the firewall off.

**Time taken:** 10 mins hands-on, plus waiting for compliance to update.

---

### What step 10 taught me
- **Logs first.** Every fix started with evidence: the sign-in logs for the lockout, the audit log for the licence, the Delegation page for the mailbox, Intune and Conditional Access for the device.
- **Nothing is instant.** Sign-in logs, dynamic groups, mailbox permissions and compliance all took minutes to update. Knowing to wait (and how long) stops you "fixing" something that's already fixed.
- **Error messages can mislead.** "Insufficient privileges" meant "this is a dynamic group". "Account locked" can also mean a malicious IP. The cause is in the logs, not the message.
