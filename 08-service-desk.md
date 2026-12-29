# 08 The service desk

Everything above is infrastructure. This is the job: tickets arriving, someone owning them, work being done, and the work being written down.

The desk is Jira Service Management, free tier, three agents, no card. The site was named `corp-local-lab` and the project used the **Service request management** template, which is the IT helpdesk shape: requests, incidents, queues, SLAs.

Why Jira and not a spreadsheet: the tool changes from company to company (ServiceNow, Jira, Zendesk, Freshdesk), but the shape never does. A ticket comes in, someone owns it, it gets a priority, it gets worked, the work gets written down, and it ends in a status. That shape is what an interview asks about.

## The loop every ticket follows

1. **Create** it with a summary and a description written the way a user would write it, not the way an IT person would.
2. **Assign to me.** Until it is assigned, nobody owns it. This is also what stops the rest of the queue picking it up.
3. **Set priority.** High for something stopping work for more than one person or blocking a deadline, medium for one person inconvenienced.
4. **In Progress**, then do the actual work wherever it lives: PowerShell, Active Directory, the share, or a walk to the floor.
5. **Internal note.** What was checked, what was found, what was changed. Only the team sees this.
6. **Reply to customer.** Same facts in plain language, no jargon, no permission names, and what happens next.
7. **Status.** Pending (waiting on the customer), Escalated (someone else owns it now), or Resolved.

Two of those are the ones people get wrong. An **internal note** and a **reply to customer** are different objects in the ticket, and mixing them up emails a user the note that was written about them. A **status** and a **resolution** are also different: the status says where the ticket is, the resolution says why it ended.

The queue showed an SLA of 12 hours to first response and 48 to resolution. Missing those is what gets a helpdesk agent in trouble, and it is what the status field is protecting you from: a ticket sitting with another team stops looking like you are sitting on it.

## The five tickets

### IT-1 Locked out of my account (incident, High)

> I typed my password wrong five times this morning and now it says the account is locked. I need my email before 10am.

Worked as: called the user back on her extension and confirmed her employee ID before touching the account. Locked, not disabled. Unlocked it and reset the password.

What the ticket teaches: verify who you are talking to before a password or unlock, every time. An account lockout is also the direct consequence of the lockout threshold set in [04](04-group-policy.md): five bad passwords and the user is out until someone unlocks them. The policy and the ticket are the same fact seen from two sides.

Ended in **Pending**, not Resolved. On a real desk you do not close the moment you fix something; you wait for the user to confirm, and the ticket closes itself after a few quiet days.

### IT-2 Cannot open the Finance folder (incident, Medium)

> When I click Finance it says access is denied. I could open it last week. I need the budget file inside it today.

The note named the account and the group rather than "the user", and used the real permission names:

> Checked the Share and NTFS permissions on \\DC01\Finance. The Finance group was missing from the NTFS list, so the folder denied access even though the share allowed it. Added the group with Modify on the folder, inheriting to files and subfolders.

The customer reply was a different voice: access restored, sign out of Windows and back in, reply here if it still will not open.

That sign out is not politeness. Group membership is read at logon, so a permission added to a group does not reach a session that is already open. Half of "the change did not work" tickets are this.

This is the ticket that makes [05](05-file-share.md) worth having built: share against NTFS, and the stricter one wins.

### IT-3 New starter needs an account and Finance access (request, Medium)

> Omar starts in Finance on Monday. He needs a Windows account and access to the Finance folder.

The important part is that it was raised as a **request**, not an incident: nothing broke, someone is asking for something new. Different form, different queue, different clock.

The note:

> Requested approval from the Finance manager before creating any account. On approval: create the domain account in the Staff OU and grant Modify on the Finance folder.

Ended in **Pending** with the reason **Awaiting approval**.

You do not create an account because someone asked. A manager approves the access, and the note is what proves who approved it when someone asks three months later. This is the ticket that shows an understanding of access control rather than just account creation.

### IT-4 The 2nd floor printer is offline for everyone (incident, High)

> Nobody on the 2nd floor can print since this morning. The printer shows as offline on all our machines.

High, not Medium, because a whole floor is stopped, not one person.

First note was wrong and was rewritten: an offline printer is not a toner problem. Offline means the machines cannot reach it at all: the cable, the port, or the power. A printer with an empty cartridge still reports online and prints faintly.

> Went to the 2nd floor. Printer is on but shows offline from every machine, so it is not a driver or a queue issue. Network cable is plugged in and the port light is dead. Handed to the network team to check the switch on that floor.

Ended **Escalated**. A helpdesk agent cannot fix a switch port from a desk, and half the job is handing it to the right team with enough information that they do not have to start again. The customer reply said what happened and what happens next, and nothing about port lights or switches.

### IT-5 Suspicious email asking for my password (incident, High)

> I got an email saying my mailbox is full and I have to click a link to keep my account. It says it is from IT but the address is not ours.

The highest value ticket on the desk: one person asking instead of clicking can save the other fifty.

The note again had to be corrected, and the correction is the thing an interviewer will test:

> Checked the email with the employee. The sender is a lookalike of our domain, not ours, and the link goes to a fake sign-in page that captures the password. Blocked the sender on the mail gateway and reported it to the Security team.

Phishing does not install a virus. The link opens a fake login page and takes the password, and then the attacker signs in as that person, from anywhere, looking exactly like them. Nothing is broken, so nothing looks wrong, which is why it is worse than malware.

The reply thanked the user for reporting it, said the email was fake, said the sender was blocked, and added the line that matters most:

> If you did enter your password anywhere, tell us straight away and we will reset it. Nobody is in trouble.

People hide it when they clicked. A hidden password is the only thing here that can actually hurt the company.

Ended **Escalated** to the security team.

## What the five tickets cover

| Ticket | Type | Skill shown |
|---|---|---|
| IT-1 | Incident | Lockout and reset, identity verification, pending on customer |
| IT-2 | Incident | Share against NTFS permissions, group membership refresh |
| IT-3 | Request | Approval before access, onboarding, pending on approval |
| IT-4 | Incident | Triage, incident against request, escalation with a real handoff |
| IT-5 | Incident | Phishing triage, lookalike domain, escalation to security |

## A Jira limitation worth knowing

The project's Resolution field could not be filled in. In Jira's newer team-managed projects that field is not editable, which is documented by Atlassian and is not a mistake in the setup. The workaround is the right practice anyway: a ticket that is fixed and waiting on the user goes to **Pending** with a pending reason, not to Resolved. The pending reason matters as much as the status, because those reasons are what the monthly reports are built from.
