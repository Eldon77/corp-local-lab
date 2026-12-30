# corp.local: a small Active Directory network, built from scratch

A home lab for practising the job a junior IT support or helpdesk role actually does: accounts, permissions, group policy, and the tickets that record the work.

Two Windows machines run in VirtualBox on one laptop. One is a domain controller for a made-up company called corp.local, the other is a desk PC joined to that domain. A ticketing desk sits on top, where five tickets were worked end to end.

Built in evening sessions over a month, starting from an empty VirtualBox window. Every command in this repo ran in this lab, with what it is for and why it is done that way.

## The lab

```
VirtualBox on the host laptop
+-------------------------------------------------------------+
|  internal network "corpnet"                                 |
|                                                             |
|  +-------------------------+    +-------------------------+ |
|  | DC01                    |    | CLIENT01                | |
|  | Windows Server 2025     |    | Windows 11 Pro          | |
|  | Server Core (no GUI)    |    |                         | |
|  |                         |    |                         | |
|  | 10.0.2.10               |    | 10.0.2.20               | |
|  | DNS 127.0.0.1           |    | DNS 10.0.2.10           | |
|  |                         |    |                         | |
|  | AD DS  (corp.local)     |<---| joined to corp.local    | |
|  | DNS    (corp.local)     |    | signs in as a domain    | |
|  | SMB    (\\DC01\Finance) |    | user, not a local admin | |
|  +-------------------------+    +-------------------------+ |
+-------------------------------------------------------------+
```

| Piece | What it is |
|---|---|
| VirtualBox | The hypervisor. Both machines are VMs, so the whole network can be broken and rolled back. |
| `corpnet` | A VirtualBox internal network. It is the office switch: both VMs are on it, nothing else is. |
| DC01 | Windows Server 2025 Server Core. Holds the domain, answers DNS for it, and hosts the Finance share. |
| CLIENT01 | Windows 11 Pro. A normal user's machine, joined to the domain. |
| corp.local | The Active Directory forest. One domain, one namespace. |
| Jira Service Management | The service desk where the tickets were raised and worked. |

## How the pieces depend on each other

The chain is what makes it a network instead of two computers:

1. **DNS before everything.** Every record that lets a machine find the domain exists only on DC01, so DC01 points at itself (`127.0.0.1`) and the client points at DC01. Get that one field wrong and the client cannot join the domain even with perfect network connectivity.
2. **The domain needs a fixed address.** DC01 has a static IP because every client, every policy and every logon asks it a question. If its address moved, everything breaks at once.
3. **Accounts come before permissions.** Nothing can be delegated or granted to a user who does not exist.
4. **The OU is the unit of control.** Policy links and permission grants both attach to an organizational unit, which is why the users live in `OU=Staff` instead of the default `CN=Users` container.
5. **Groups carry permissions, not people.** `Helpdesk` is the group that gets the rights, so the rights survive staff changes.
6. **Group Policy is applied, not typed.** One setting linked at the domain root reaches every machine and user below it, including ones that do not exist yet.
7. **The client proves it.** A domain nobody has joined is a theory. Joining and signing in as a domain user is the test.

## Docs

| Doc | What it covers |
|---|---|
| [01 Build the machines](01-build-the-machines.md) | VirtualBox, the Server Core install, snapshots, the internal network, the Windows 11 client |
| [02 The domain controller](02-domain-controller.md) | Rename, static IP, DNS, AD DS role, the corp.local forest |
| [03 Users, OUs and groups](03-users-ous-and-groups.md) | The Staff OU, domain users, the Helpdesk security group |
| [04 Group Policy](04-group-policy.md) | The Corp Policy GPO, password and lockout policy, the logon banner |
| [05 The Finance share](05-file-share.md) | SMB share, share permissions against NTFS permissions |
| [06 Delegation to Helpdesk](06-delegation.md) | `dsacls`, three delegated rights, scoped to user objects |
| [07 The client and the domain join](07-domain-join.md) | Static addressing, DNS, joining, signing in as a domain user |
| [08 The service desk](08-service-desk.md) | Jira Service Management, and five tickets worked end to end |
| [09 What broke](09-what-broke.md) | Three real failures, what caused them, how they were fixed |
| [Command reference](commands.md) | Every command in the lab, grouped by what it is for |

## What this proves

- A domain controller built and promoted by hand, with a new forest, and the DNS that makes it findable.
- Least privilege applied twice: a helpdesk group that can reset passwords and unlock accounts on one OU without being a domain administrator, proved by resetting another user's password from the client, and a file share with `Everyone` removed.
- Policy that is set centrally and then checked on the machine that receives it, not just assumed.
- Ticket discipline: assign, prioritise, internal note, customer reply, correct status. The note is the record.
- Troubleshooting with evidence: every failure in [09](09-what-broke.md) has a cause that was proved, not guessed.

## What I would add next

- Prove the Finance share from the client as a non-member of Helpdesk, and record the access-denied result as the baseline.
- Add a second domain controller to see replication and what a single point of failure really means.
- Write a PowerShell script that onboards a new starter from a CSV, instead of the two commands used per user.
- Add a DHCP scope, so the client's addressing comes from the server instead of being typed in.

## Notes

- `corp.local` is a lab-only name. On a real network `.local` collides with mDNS, and you would use a subdomain of a domain the company owns.
- No passwords, secrets or personal data are in this repo. Where a command needs one it shows `<password>`.
- The users (`ahmed`, `Eman`, `Omar`) are lab accounts. The service desk tickets in [08](08-service-desk.md) are realistic scenarios, written and worked the way a real desk would work them.
- Nothing here is copied from a tutorial. Each command was run, and the output was checked before the next step.
