# 09 What broke

Three failures from the month, with what caused each one and how it was fixed. These are the honest ones, not the ones that make a lab look tidy.

Interviewers ask for a problem you fixed. These are the answers, and each one ends with something that changed in how the work is done.

## 1. The wrong ISO, about 10 GB

**What happened.** The Windows Server evaluation download page offers several images. The first one downloaded was a Language and Optional Features ISO, not the operating system. It cannot install Windows. It cost roughly 10 GB of metered data and most of an evening before the mistake was clear.

**Cause.** The label on the page was read quickly, and the file size and position in the list were used as the guide. Neither tells you what an image is.

**Fix.** Went back to the page and read the exact product name on each download, then downloaded the Server evaluation ISO and installed from that. Nothing was salvageable from the wrong image; the only fix was the right one.

**What changed.** Read the full product name before downloading anything, and check the installed result (`Get-ComputerInfo`) rather than assuming the file was right. On a metered connection, a wrong download is not a small mistake.

## 2. The logon banner that only half applied

**What happened.** The banner policy was set and the machine was told to refresh policy, but the login screen showed only a title bar and no text.

**Cause.** Two registry values make the banner: `LegalNoticeCaption` is the title, `LegalNoticeText` is the message. Only the caption had been written into the policy. A caption with no text has nothing to display, so the screen looked broken rather than half configured.

There was a second cause under the first. The command is long, and the VM's console dropped characters out of the pasted line: `-Name` arrived as `-Na me`, and one call lost `-Key` entirely. Long pastes were the problem, not the command.

**Fix.** Both values written into the policy in short lines, with the registry path held in a variable so each line stayed small, then `gpupdate /force`, then a log off and a look at the screen. The banner appeared before sign-in.

**What changed.** Two things. A policy change is not done until it has been seen on the machine that receives it, which is why `gpresult /r` and a real logoff are part of the routine now. And long commands get broken into short ones, or typed with Tab completion, because the console is not a reliable typist.

## 3. The delegation grant that landed on the wrong objects

**What happened.** The Helpdesk group was granted the right to reset passwords on the Staff OU. `dsacls` reported success, and then complained about a parameter in the same output. The check afterwards showed the entry on the OU itself, not on the user objects inside it, which is not the permission a helpdesk needs.

**Cause.** The permission string was missing its object type. `dsacls` takes `CORP\Helpdesk:CA;Reset Password`, which applies the right to the object the command is aimed at. Adding `;user` scopes it to user objects only. Without it, the grant is technically valid and practically wrong, and it would have leaked onto any computer or group placed in that OU.

**Fix.**

```
dsacls "OU=Staff,DC=corp,DC=local" /I:S /G "CORP\Helpdesk:CA;Reset Password;user"
```

Then the same object type on the other two rights (`WP;pwdLastSet;user` and `WP;lockoutTime;user`), and a read-back to confirm each entry:

```
dsacls "OU=Staff,DC=corp,DC=local" | findstr /i helpdesk
```

**What changed.** "The command completed successfully" is not evidence. Every grant in the lab is now read back and read carefully, including the object type, and `dsacls` output is filtered so the entries are actually looked at instead of skimmed.

## The pattern in all three

None of these was a knowledge problem. Each was a check that was skipped: the label not read, the setting not seen working, the output not read back. The lab got more reliable as the checks became routine, and that is the part worth carrying into a job.

## Still open

The delegation test from the client ([07](07-domain-join.md)) has not yet produced a successful password reset. Two causes were ruled out with evidence: the account was not locked out, and the domain had not been rolled back to an older snapshot. The remaining suspicion is the password being mangled as it was typed in the VM console. It stays listed as open rather than being written up as fixed, because it is not fixed.
