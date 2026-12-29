# Command reference

Every command in the lab, grouped by what it is for. All of them run on **DC01** unless the row says otherwise. `sconfig` is the Server Core menu; option 15 from it opens PowerShell.

## VirtualBox (host terminal, not inside a VM)

| Command | What it is for |
|---|---|
| `VBoxManage list vms` | The real names of the machines. Never guess a VM name. |
| `VBoxManage list runningvms` | Which machines are actually running. |
| `VBoxManage controlvm "WinServer2025-Lab" acpipowerbutton` | Ask the VM to shut down properly, like pressing the power button. |
| `VBoxManage controlvm "WinServer2025-Lab" poweroff` | Pull the plug. Risky on a running VM, last resort. |

## Identity and naming

| Command | What it is for |
|---|---|
| `sconfig` | Server Core menu: rename, network, workgroup or domain, remote management. |
| `Get-ComputerInfo \| Select-Object CsName, WindowsProductName` | Confirms the machine's name and edition, which is how a wrong ISO or a failed rename is caught. |

## Network addressing

| Command | What it is for |
|---|---|
| `sconfig`, option 8 | Set IP address, mask, gateway and DNS on an adapter. |
| `ping 10.0.2.10` | Confirms the client can reach the server by address, before blaming the domain. |
| `ipconfig` | Every adapter and its address, used to check whether a machine has a second adapter and whether it has a route out. |
| `nslookup files.corp.local` | Asks DNS to resolve a name. A name that resolves and an address that does not are different faults. |

## Active Directory: the role and the forest

| Command | What it is for |
|---|---|
| `Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools` | Installs the AD DS role and its PowerShell module. |
| `Install-WindowsFeature AD-Domain-Services` | The same, short form, when the console keeps eating hyphens. |
| `Install-ADDSForest -DomainName corp.local` | Promotes the server to the first domain controller of a new forest. Asks for the DSRM password. |
| `Install-WindowsFeature -Name GPMC` | The Group Policy management tools, not installed on Server Core by default. |

## Active Directory: users, OUs, groups

| Command | What it is for |
|---|---|
| `New-ADOrganizationalUnit -Name "Staff"` | Creates the OU that policy and permissions attach to. |
| `New-ADUser ahmed` | Creates an account, disabled and without a password. |
| `Set-ADAccountPassword -Identity ahmed -Reset` | Sets a new password as an administrator, no old password needed. |
| `Enable-ADAccount ahmed` | Makes the account able to log on. |
| `$p = ConvertTo-SecureString "<password>" -AsPlainText -Force` | Turns a plain string into the protected form AD cmdlets accept. |
| `New-ADUser -Name omar -SamAccountName omar -Path "OU=Staff,DC=corp,DC=local" -AccountPassword $p -Enabled $true` | Creates a user directly in the right OU, enabled, with a password, in one line. |
| `Get-ADUser ahmed` | Reads the account back. The `DistinguishedName` line shows where it lives. |
| `Get-ADUser ahmed \| Move-ADObject -TargetPath "OU=Staff,DC=corp,DC=local"` | Moves the account from `CN=Users` into the Staff OU. |
| `Get-ADUser ahmed \| Select Name,Enabled` | Two columns, the quickest check that an account exists and is not disabled. |
| `New-ADGroup -Name "Helpdesk" -GroupScope Global -GroupCategory Security` | Creates a security group that can be used in permissions. |
| `Add-ADGroupMember -Identity "Helpdesk" -Members ahmed` | Puts a user in the group. |
| `Get-ADGroupMember Helpdesk` | Proves the membership rather than assuming it. |
| `Disable-ADAccount ahmed` / `Enable-ADAccount ahmed` | The offboarding and re-hire pair, practised both ways. |

## Password and lockout policy

| Command | What it is for |
|---|---|
| `Set-ADDefaultDomainPasswordPolicy -Identity corp.local -MinPasswordLength 10` | Sets the minimum length for every account in the domain. |
| `Set-ADDefaultDomainPasswordPolicy -Identity corp.local -LockoutThreshold 5` | Five wrong passwords locks the account. This is the setting that stops online guessing. |
| `Get-ADDefaultDomainPasswordPolicy` | Reads the whole policy back: length, complexity, history, max age, lockout. |

## Group Policy

| Command | What it is for |
|---|---|
| `New-GPO -Name "Corp Policy"` | Creates the policy object. Useless until it is linked. |
| `New-GPLink -Name "Corp Policy" -Target "DC=corp,DC=local"` | Links it to the domain root, so it reaches every user and computer below. |
| `$k="HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System"` | Holds the long registry path so the next two lines stay short. |
| `Set-GPRegistryValue -Name "Corp Policy" -Key $k -ValueName LegalNoticeCaption -Value "Authorised users only" -Type String` | Sets the banner's title inside the policy. |
| `Set-GPRegistryValue -Name "Corp Policy" -Key $k -ValueName LegalNoticeText -Value "This computer is for CORP staff." -Type String` | Sets the banner's message. Without this one there is nothing on screen. |
| `gpupdate /force` | Applies policy now instead of at the next background refresh. |
| `gpresult /r` | Lists the policies that actually applied to this user and computer. The answer to "is it in force". |

## File sharing

| Command | What it is for |
|---|---|
| `mkdir C:\Shares\Finance` | Creates the folder on the server's disk. |
| `New-SmbShare -Name "Finance" -Path C:\Shares\Finance` | Publishes it as `\\DC01\Finance`. A share is the door, the folder is the room. |
| `Revoke-SmbShareAccess -Name "Finance" -AccountName "Everyone" -Force` | Removes the default allow for everyone. |
| `Grant-SmbShareAccess -Name "Finance" -AccountName "corp\Helpdesk" -AccessRight Change -Force` | Gives the group read and write at the share level. |
| `Get-SmbShare -Name Finance` / `Get-SmbShareAccess -Name Finance` | Reads the share and its permission list back. |
| `icacls C:\Shares\Finance /grant "corp\Helpdesk:(OI)(CI)M"` | Grants Modify on the folder itself, inheriting to files and subfolders. |
| `icacls C:\Shares\Finance` | Lists the folder's permission entries, the check that the grant landed. |

## Delegation

| Command | What it is for |
|---|---|
| `dsacls "OU=Staff,DC=corp,DC=local"` | Reads the permission list on the OU, including inherited entries. Always do this first. |
| `dsacls "OU=Staff,DC=corp,DC=local" /I:S /G "CORP\Helpdesk:CA;Reset Password;user"` | Lets Helpdesk reset passwords on user objects in the OU and below. |
| `dsacls "OU=Staff,DC=corp,DC=local" /I:S /G "CORP\Helpdesk:WP;pwdLastSet;user"` | Lets Helpdesk force a password change at next logon. |
| `dsacls "OU=Staff,DC=corp,DC=local" /I:S /G "CORP\Helpdesk:WP;lockoutTime;user"` | Lets Helpdesk unlock an account by writing zero to `lockoutTime`. |
| `dsacls "OU=Staff,DC=corp,DC=local" \| findstr /i helpdesk` | Filters the permission list to the group's entries, so they are read and not skimmed. |

`/I:S` is inheritance, subtree. `/G` grants. `CA` is control access, `WP` is write property, and the `;user` at the end scopes the entry to user objects only.

## On the client (CLIENT01)

| Command | What it is for |
|---|---|
| `ping 10.0.2.10` | Reachability, before the join. |
| Settings, System, About, Rename this PC (advanced), Change, Domain `corp.local` | Joins the machine to the domain, using `CORP\Administrator`. |
| `net user eman <password> /domain` | Resets a domain user's password from a member machine. `/domain` means "ask a domain controller". |
| `net user eman /domain` | Reads the account without changing it. Reading is allowed to everyone, so a failure here means something different from a failure on the line above. |

## Service desk

| Action | What it is for |
|---|---|
| Create, with a user's own words in the summary and description | A ticket written the way it arrived, not the way IT would describe it. |
| Assign to me | Someone owns it. Also stops the queue picking it up. |
| Priority High / Medium | Orders the queue, and shows a manager what is on fire. |
| In Progress | "I have taken this." |
| Add internal note | What was checked, found and changed. The team only. This is the record. |
| Reply to customer | The same facts in plain language, and what happens next. |
| Pending, with a reason | Fixed and waiting on the customer, or waiting on an approval. |
| Escalated | Handed to another team, with enough detail that they do not start again. |
| Resolved | Done, and the user confirmed it. |
