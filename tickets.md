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

Interview Prep:
How to confirm the caller really was Mei:
1. Call back on the number already on record: Hang up and ring the user's number from the company directory or HR system, not a number the caller gives you. If they answer, it's probably them.
2. MFA Challenge: Send a sign-in approval or one-time code to the phone they already registered, and ask them to read it back. This proves they hold their own device.
3. Manager confirmation: Contact the user's line manager through ha known channel (Teams/known phone number) to confirm the request.
4. In person with ID: At an office Helpdesk, check their staff badge or photo ID.
5. Verification requests from HR Records: Such as employee number or start date. This is weaker because the answers can be found or guessed.


[ ] Secure Score baseline screenshot: Fri 20 Nov, before starting step 5
[ ] SSPR test as a normal user: step 5 (Ticket E)
[ ] Remove Ben from SG-Sales-Project when his “project” ends: step 10 or later
[ ] Chase Microsoft support ticket 2611170050002986 if no written “no charge” confirmation by 10 Dec
