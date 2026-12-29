# 02 The domain controller

Turning a fresh Windows Server into the machine that holds the accounts, answers DNS for the domain, and hosts the shared folder.

Everything below runs on DC01, in PowerShell. On Server Core, `sconfig` is the menu, and typing `15` from it opens PowerShell.

## Name it first

`DC01` was set from `sconfig` (option 2), which renames the computer and restarts it.

```
Get-ComputerInfo | Select-Object CsName, WindowsProductName
```

That command prints the computer name and the Windows edition, and it is the first proof the machine is what it should be: `DC01`, `Windows Server 2025 Standard Evaluation`.

**Why before promotion.** The server's name is written into the directory database when it becomes a domain controller, and other machines start referring to it by that name. Renaming a domain controller afterwards is a documented, disruptive operation. Rename it while it is still just a server, and the problem never exists.

## A fixed address

`sconfig`, option 8, then the adapter:

| Field | Value |
|---|---|
| IP address | `10.0.2.10` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.0.2.2` |
| Preferred DNS | `127.0.0.1` |

**Why static.** Every client asks this machine who everyone is. A server whose address can change is a server that breaks every client the moment it does. Servers get static addresses, and clients get theirs automatically, which is the split the DHCP scope in the "next" list would complete.

**Why `127.0.0.1` for DNS.** `127.0.0.1` means "this machine". This server is the DNS server for `corp.local`, so it points at itself and answers its own queries. The records that make the domain work exist nowhere else, so pointing it at an outside DNS server would leave it unable to find its own domain.

**Why the gateway is `10.0.2.2`.** A default gateway is the door out: the address a machine sends to when the destination is not on its own network. `10.0.2.2` is VirtualBox's NAT gateway, set when the VM was on NAT. On the internal network there is nothing outside to reach, so it is a setting with nothing behind it, which is fine in a lab and would be a fault in an office.

## Install the role

```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

`Install-WindowsFeature` adds a Windows Server role. `AD-Domain-Services` is Active Directory: the service that stores accounts and answers authentication. `-IncludeManagementTools` also installs the PowerShell module, so the AD commands exist afterwards.

It ends with `Success`. Anything else, read the message rather than retrying.

The short form `Install-WindowsFeature AD-Domain-Services` also works, and was used here: the VM's keyboard kept swallowing hyphens in long lines, and a shorter command has fewer places to break.

## Promote it to a forest

```
Install-ADDSForest -DomainName corp.local
```

This is the step that stops the machine being a server and makes it a domain controller. It asks for:

- a **SafeMode password**: the Directory Services Restore Mode password, used to start the directory when normal startup fails. It is the break-glass password for the domain and belongs in a password manager, not a text file.
- a confirmation, because the machine reboots itself when it finishes.

**Why a new forest.** There was nothing to join. A forest is the top of the structure: one or more domains that share a schema and a trust boundary. A first domain controller in a new forest creates the whole structure in one command.

**Why `corp.local`.** The domain name is the namespace every account and every machine record lives under (`DC=corp,DC=local`). `.local` is acceptable in a lab and wrong on a real network, where it collides with mDNS and with names clients already use. A company would use a subdomain of a name it owns, like `ad.example.com`.

## Check it

```
Get-ComputerInfo | Select-Object CsName, WindowsProductName
Get-ADUser -Filter *        # returns the built-in accounts, and proves the AD module answers
```

If `Get-ADUser` returns Administrator, Guest and KRBTGT, the directory is running and the module can talk to it.

## What this stage proves

The machine is now the thing the rest of the lab depends on: it holds identities, it answers DNS for `corp.local`, and it can be asked questions from anywhere in the domain.
