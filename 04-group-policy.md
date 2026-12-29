# 04 Group Policy

One setting, applied from one place, to every user and computer in scope. This is the difference between configuring a machine and administering a network.

Two things were set up here: the password and lockout policy for the domain, and a Group Policy Object that puts a warning banner in front of the login screen.

## The policy tools

Server Core does not ship with them:

```
Install-WindowsFeature GPMC
```

The Group Policy Management Console, plus the PowerShell cmdlets (`New-GPO`, `New-GPLink`, `Set-GPRegistryValue`) that the console would otherwise do by hand.

## Password and lockout policy

Password policy in Active Directory is **domain level**. It is not a Group Policy Object and it cannot be pointed at an OU. This was one of the corrections of the month: the plan had it aimed at the Staff OU, and that is not how AD works. Fine-grained password policies exist, but they need a Password Settings Object, not a GPO link.

```
Set-ADDefaultDomainPasswordPolicy -Identity corp.local -MinPasswordLength 10
Get-ADDefaultDomainPasswordPolicy
```

`Set-ADDefaultDomainPasswordPolicy` changes the policy every account in the domain inherits. `Get-ADDefaultDomainPasswordPolicy` reads it back, which is the point: a setting you applied and never read back is a hope.

The read-back showed what was already on and what was not:

| Setting | Value | What it does |
|---|---|---|
| MinPasswordLength | 10 | Longer passwords cost a guessing attack time, and length buys more than complexity does |
| ComplexityEnabled | True | Refuses passwords made of one character class |
| PasswordHistoryCount | 24 | Stops a user cycling back to an old password |
| MaxPasswordAge | 42 days | Limits how long a stolen password stays useful |
| LockoutThreshold | 0 | **Off.** Unlimited password guesses, forever |

The zero was the hole. It was set to 5:

```
Set-ADDefaultDomainPasswordPolicy -Identity corp.local -LockoutThreshold 5
```

Five wrong passwords and the account locks. This is the setting that stops an online guessing attack, and it is also the reason a helpdesk exists at 9am: every locked account becomes a ticket. The two facts are the same fact.

Lockout duration was left at its default, which keeps the unlock a task someone has to do rather than a wait.

## The GPO

```
New-GPO -Name "Corp Policy"
New-GPLink -Name "Corp Policy" -Target "DC=corp,DC=local"
```

- `New-GPO` creates the policy object. On its own it does nothing: an unlinked GPO is a document nobody has signed.
- `New-GPLink -Target "DC=corp,DC=local"` links it to the root of the domain, so it applies to every user and computer underneath, including ones created later.

The read-back shows `Enabled: True` on the domain link, which is the proof it is in force.

## The logon banner

The banner appears before anyone signs in: a caption and a block of text. It is set through two registry values in the policy:

```
$k="HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System"
Set-GPRegistryValue -Name "Corp Policy" -Key $k -ValueName LegalNoticeCaption -Value "Authorised users only" -Type String
Set-GPRegistryValue -Name "Corp Policy" -Key $k -ValueName LegalNoticeText -Value "This computer is for CORP staff." -Type String
gpupdate /force
```

- `$k` holds the registry path so the two long lines stay short. The VM's console drops characters out of long pastes, and a short line is a line that arrives intact.
- `Set-GPRegistryValue` writes a registry value **into the policy**, not onto this machine. That is the difference between setting something once for everyone and setting it once on the box in front of you.
- `-Type String` is `REG_SZ`, a plain string.
- `gpupdate /force` applies policy immediately instead of waiting for the background refresh. It does not create the setting, it only makes the machine read it now.

**Why a banner.** It states that access is for authorised users and that activity is logged. That turns unauthorised access from a mistake into a policy breach, which is what makes it actionable. It costs nothing, it is one of the first things an auditor asks about, and it is visible proof that policy reaches the login screen and not just the desktop.

**Why the second value matters.** The banner first went in with only the caption. The caption is the title bar of the message; the text is the message. A caption with no text shows nothing useful, and the failure was found the same way everything else was found: by logging off and looking at the screen. See [09](09-what-broke.md).

## Verify on the machine

```
gpupdate /force
gpresult /r
```

`gpresult /r` lists the policies that actually applied to the user and the computer, with their names. It is the answer to "is the policy in force", as opposed to "does the policy exist".

The banner itself is verified the only way it can be: log off and look at the screen before signing in.

## What this stage proves

Policy was written once, linked once, and then seen working on the machine that receives it. That loop, set centrally, check locally, is the whole job.
