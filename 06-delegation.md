# 06 Delegation to Helpdesk

The most useful thing in the lab, and the one an interviewer asks about: giving a normal user the few administrative rights a helpdesk needs, without making them a domain administrator.

`dsacls` edits the permission list on an Active Directory object. It is the command-line version of the Security tab on an OU.

## See what is there first

```
dsacls "OU=Staff,DC=corp,DC=local"
```

Always read the current entries before changing them. It shows who can do what on the OU, including the entries inherited from above.

## The three rights

```
dsacls "OU=Staff,DC=corp,DC=local" /I:S /G "CORP\Helpdesk:CA;Reset Password;user"
dsacls "OU=Staff,DC=corp,DC=local" /I:S /G "CORP\Helpdesk:WP;pwdLastSet;user"
dsacls "OU=Staff,DC=corp,DC=local" /I:S /G "CORP\Helpdesk:WP;lockoutTime;user"
```

Reading one of them piece by piece:

| Part | Meaning |
|---|---|
| `"OU=Staff,DC=corp,DC=local"` | The object the permission is on: the Staff OU in the corp.local domain |
| `/I:S` | Inheritance, subtree: applies to this OU and everything under it. The `S` means child objects only |
| `/G` | Grant an allow entry (`/D` would deny, `/R` would remove) |
| `CORP\Helpdesk` | Who gets it: the Helpdesk security group |
| `CA` | Control access, which is how `dsacls` marks an action rather than a property |
| `WP` | Write property, used for the two attributes below |
| `Reset Password` | The extended right that allows a password reset without knowing the old one |
| `pwdLastSet` | The attribute that forces a password change at next logon, or clears the flag |
| `lockoutTime` | The attribute that holds the lockout. Writing zero unlocks the account |
| `;user` | The permission applies to **user objects only**, so it does not leak onto computers or groups in the OU |

Those three are the day one helpdesk tasks: unlock the account, reset the password, force a change at next logon. Nothing else. Not creating accounts, not changing group membership, not touching computers.

**The `;user` failure.** The first grant was sent without it:

```
dsacls "OU=Staff,DC=corp,DC=local" /I:S /G "CORP\Helpdesk:CA;Reset Password"
```

It printed "The command completed successfully" and then complained about a parameter, which is `dsacls` being `dsacls`. The check afterwards showed the entry had landed on the OU object itself rather than on the user objects inside it, which is not the permission anyone wanted. Adding `;user` scoped it correctly. Written up in [09](09-what-broke.md).

## Verify

```
dsacls "OU=Staff,DC=corp,DC=local" | findstr /i helpdesk
```

`findstr` filters the output to the lines that mention the group, so the three entries are visible at a glance instead of buried in a page of inherited permissions.

`dsacls` prints its entries as `CA;Reset Password;user` style strings, so the object type is visible in the output. That is the check that the scope is right, not just that something was granted.

## Why delegation at all

Domain Administrator is all or nothing: it can delete the domain. A helpdesk agent needs three actions, on one OU, on one type of object. Delegation is how a company hands out exactly that and nothing more, and it is the first thing a security review looks at: who has standing administrative rights, and why.

The practical proof is a test on the client, signed in as a normal user, resetting another user's password and succeeding. That test is described in [07](07-domain-join.md), including the part where it refused.

## What this stage proves

Least privilege applied at the directory level: a group, a scope, three rights, and a permission list that can be read back and shown.
