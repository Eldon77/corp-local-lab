# 07 The client and the domain join

The test of everything above. A domain nobody has joined is a theory.

CLIENT01 is a Windows 11 Pro machine on the same `corpnet` network. Joining it proves three things at once: the client can reach the server, it can resolve the domain's records, and the credentials it presents are accepted.

## Addressing first

Settings, Network, adapter, IPv4 properties:

| Field | Value |
|---|---|
| IP address | `10.0.2.20` |
| Subnet mask | `255.255.255.0` |
| Default gateway | `10.0.2.10` |
| Preferred DNS | `10.0.2.10` |

**Why the DNS field decides everything.** The records that let a machine find a domain controller exist only on the domain controller. If the client had been pointed at an outside DNS server, the internet would have worked perfectly and the join would still have failed, because nothing else knows what `corp.local` is. This is the single most common way people get stuck joining a domain, and the clearest demonstration of why DNS matters: the network was fine, the name lookup was wrong.

**Why the gateway is the server.** There is no router on `corpnet`. Pointing the client's default route at DC01 keeps all traffic on the segment, which is the honest configuration for a network with one segment.

Check the link before joining:

```
ping 10.0.2.10
```

A reply means the cable (in this case the virtual switch) and the address are right. No reply means the join will fail for a reason that has nothing to do with the domain.

## Join

Settings, System, About, "Rename this PC (advanced)", Change. In the bottom half pick **Domain**, type `corp.local`, then OK. It asks for an account with the right to join a computer to the domain: `CORP\Administrator` and the domain administrator password.

The answer is `Welcome to the corp.local domain`, then a restart.

**Why the client is Pro.** Windows 11 Home cannot join a domain at all. The edition is the first thing to check when a join is refused for no visible reason.

## Sign in as a domain user

After the restart, sign in as `CORP\ahmed` rather than the machine's local administrator. That account exists on DC01, not on this machine, so the logon proves the client is asking the domain and the domain is answering.

The Windows 11 first logon for a new domain user builds a profile on the machine, which takes a minute. That is normal and it is the moment the machine stops being a standalone PC.

## The delegation test

The point of the delegation in [06](06-delegation.md) is that `ahmed` is a normal user who is a member of Helpdesk, and should be able to reset another user's password without being a domain administrator. So: signed in as `ahmed`, from PowerShell on the client:

```
net user eman <password> /domain
```

- `net user` is the built-in account tool.
- `eman` is the account being changed.
- `/domain` means "look on the domain controller, not on this laptop".

The expected answer is `The command completed successfully.`

**What actually came back: `Access is denied`.** Not a wrong password, not an unknown user. A permission refusal. That error means the request reached a domain controller (the domain is working) and was rejected on the permission check.

Narrowing it down, cheapest test first, because reading an account is allowed to everyone on a domain:

```
net user eman /domain
```

If reading works and writing does not, the channel is fine and the problem is the permission or the account. If both fail, DC01 is refusing that class of call entirely, which is a different fault.

The permission itself was confirmed on DC01, where the directory can be asked directly:

```
dsacls "OU=Staff,DC=corp,DC=local" | findstr /i helpdesk
Get-ADUser eman | Select Name,DistinguishedName,Enabled
```

The group holds the three rights, and Eman's account is in the Staff OU where those rights inherit. So the grant is in place and the client is not using it, which leaves the account that is presenting the credentials.

**The cause was the typing, not the permission.** Two causes were ruled out with evidence: the account was not locked out (`Get-ADUser ahmed` showed it enabled, with a password last set on 24 December), and the domain had not been rolled back to a snapshot (Eman still existed, which the older snapshot predates). What was left was the password itself arriving mangled from the VM console keyboard, the same fault that dropped hyphens and turned a slash into a backslash in [09](09-what-broke.md). Guest Additions on the client fixed the clipboard, so a password pasted in now arrives exactly as written.

**The reset, done for real.** From CLIENT01, a PowerShell window running as `ahmed` with no admin rights:

```
runas /user:ahmed@corp.local powershell
```

Then, in that window, the directory is asked to set the password on the object directly:

```
$p = ConvertTo-SecureString "<password>" -AsPlainText -Force
$path = "LDAP://CN=Eman,OU=Staff,DC=corp,DC=local"
$de = New-Object System.DirectoryServices.DirectoryEntry($path)
$de.AuthenticationType = [System.DirectoryServices.AuthenticationTypes]::Secure
$de.Invoke("SetPassword","<password>")
```

- `$path` is the object's address in the directory: the user, in the OU the delegation is scoped to.
- `Secure` authentication encrypts the connection, which a password write requires.
- `Invoke("SetPassword", ...)` is the write the delegated right exists for.

It completed, and the account that ran it is an ordinary member of Helpdesk.

**The proof.** Signing out of CLIENT01 and signing in as `eman@corp.local` with the new password worked. A password set by a helpdesk user who is not a domain administrator let that user in, which is what the delegation in [06](06-delegation.md) claims and what a real desk does every day. Snapshot: `after-eman-reset`.

## What this stage proves

A real domain member: the client resolves the domain, joined it, and signs users in against accounts that live on the server. And the delegation holds end to end: a normal Helpdesk user reset another user's password from the client, and that user then signed in with it.
