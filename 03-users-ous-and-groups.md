# 03 Users, OUs and groups

A domain with no users cannot demonstrate anything. This stage creates the container the users live in, two accounts, and the group that will later be given helpdesk rights.

All of it runs on DC01 in PowerShell.

## The OU

```
New-ADOrganizationalUnit -Name "Staff"
```

An organizational unit is a folder in the directory, and it is the smallest thing you can link a Group Policy to or delegate control over. `New-ADOrganizationalUnit` creates it at the root of the domain, so the new object is `OU=Staff,DC=corp,DC=local`.

**Why not leave users where they are.** A new user lands in `CN=Users`, which is a container, not an organizational unit. You cannot link a GPO to it, and it is the wrong place to grant anything. Everything that follows in this lab (policy, delegation) attaches to `OU=Staff`, and that is the only reason it exists.

## The users

An account, created the short way first, then given a password and enabled:

```
New-ADUser ahmed
Set-ADAccountPassword -Identity ahmed -Reset
Enable-ADAccount ahmed
```

- `New-ADUser ahmed` creates the account, disabled and with no password. It prints nothing when it works.
- `Set-ADAccountPassword -Identity ahmed -Reset` sets a new password. `-Reset` means "I am an administrator setting this, I do not need the old one". It asks twice, and nothing shows on screen while you type.
- `Enable-ADAccount ahmed` makes the account able to log on. A new account is disabled by design: accounts get created, then reviewed, then enabled.

The one line version, used for a second user later:

```
$p = ConvertTo-SecureString "<password>" -AsPlainText -Force
New-ADUser -Name omar -SamAccountName omar -Path "OU=Staff,DC=corp,DC=local" -AccountPassword $p -Enabled $true
```

`ConvertTo-SecureString` turns a plain string into the protected form PowerShell accepts for a password. `-Path` creates the account directly in the Staff OU instead of `CN=Users`, which saves the move afterwards.

Passwords are not in this repo. In the lab they were typed by hand and changed when they leaked into a screenshot.

## Move a user into the OU

```
Get-ADUser ahmed | Move-ADObject -TargetPath "OU=Staff,DC=corp,DC=local"
```

`Get-ADUser ahmed` fetches the account object; the pipe hands it to `Move-ADObject`, which moves it to the target path. Silent when it works.

Verify by looking at where the account now lives:

```
Get-ADUser ahmed
```

The `DistinguishedName` line should start `CN=ahmed,OU=Staff,DC=corp,DC=local`. If it still says `CN=Users`, the move did not happen, and any policy or permission aimed at the OU will miss this account.

```
Get-ADUser ahmed | Select Name,Enabled
```

Two columns, and `Enabled` must be `True`.

## The group

```
New-ADGroup -Name "Helpdesk" -GroupScope Global -GroupCategory Security
Add-ADGroupMember -Identity "Helpdesk" -Members ahmed
Get-ADGroupMember Helpdesk
```

- `-GroupScope Global` means the group can hold users from this domain and be used anywhere in the forest. That is the normal choice for a team.
- `-GroupCategory Security` means it can be used in a permission entry. A distribution group cannot.
- `Add-ADGroupMember` puts `ahmed` in it.
- `Get-ADGroupMember` proves it. The screenshot of that output is the evidence, not the fact that the command did not error.

**Why a group instead of granting rights to `ahmed`.** Permissions should be attached to a role, not a person. When someone leaves the helpdesk, they come out of the group and lose every right in one step. When someone joins, they go in and gain all of them. Granting rights to an individual means every permission has to be found and edited by hand later, and one will be missed.

## What this stage proves

The directory has structure: a container that can carry policy, accounts that can log on, and a role that can be given rights.
