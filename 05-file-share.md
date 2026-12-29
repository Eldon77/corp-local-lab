# 05 The Finance share

A folder on DC01, shared over SMB, with `Everyone` removed and one group given the access it needs.

This is where the two layers of Windows file permission meet, and where most access problems actually come from.

## The folder and the share

```
mkdir C:\Shares\Finance
New-SmbShare -Name "Finance" -Path C:\Shares\Finance
```

- `mkdir` creates the folder on the server's own disk.
- `New-SmbShare` publishes it over the network as `\\DC01\Finance`. A folder and a share are different things: the folder is the storage, the share is the door to it.

A new share grants `Everyone` Read by default. That is the wrong default for anything, so:

```
Revoke-SmbShareAccess -Name "Finance" -AccountName "Everyone" -Force
Grant-SmbShareAccess -Name "Finance" -AccountName "corp\Helpdesk" -AccessRight Change -Force
```

- `Revoke-SmbShareAccess` removes the allow entry for `Everyone`.
- `Grant-SmbShareAccess -AccessRight Change` gives the Helpdesk group read, write, modify and delete. `Read` would be too little for a team that has to add files; `FullControl` would let them change the permissions on the share itself, which is an administrator's job.
- `-Force` skips the confirmation prompt, which exists because this changes access for people, not files.

## The NTFS side

The share permissions are only half of it. The folder itself has its own permission list, and it has to allow the same group:

```
icacls C:\Shares\Finance /grant "corp\Helpdesk:(OI)(CI)M"
icacls C:\Shares\Finance
```

- `icacls` is the command-line version of the folder's Security tab.
- `/grant` adds an allow entry.
- `(OI)` means object inherit: files created inside inherit the entry.
- `(CI)` means container inherit: subfolders inherit it.
- `M` is Modify.

Without `(OI)(CI)` the grant applies to the folder only, and everything created inside it afterwards has the old permissions. That is the classic "it works for the files that were already there" bug.

`icacls C:\Shares\Finance` on its own lists the current entries, which is the check that the grant landed.

## Share against NTFS

Both lists are checked, and the stricter one wins. The effective access for a user is the most restrictive combination of the two.

| Layer | Applies to | Set with |
|---|---|---|
| Share permission | Anyone arriving over the network, `\\DC01\Finance` | `Grant-SmbShareAccess` |
| NTFS permission | The folder itself, network or local | `icacls` |

So a user with `Change` on the share and `Read` on the folder can read but not write. The usual convention is to leave the share permissive and do the real work on NTFS, because NTFS is the layer that can be audited and inherited. Here both were set, deliberately, so the interaction could be seen.

## Why `Everyone` comes off first

`Everyone` includes anonymous and unauthenticated access on some configurations, and it always includes people who have no business in the folder. Removing it and naming the group that should have access is least privilege: the smallest set of people who can do the job, and nobody else. It is also the first thing to check when someone reports "I could open it last week", which is exactly ticket IT-2 in [08](08-service-desk.md).

## Verify

```
Get-SmbShare -Name Finance
Get-SmbShareAccess -Name Finance
icacls C:\Shares\Finance
```

Then the only test that counts: sign in on the client as a member of Helpdesk and open `\\DC01\Finance`. A permission you have not used is a permission you have not proved.

## What this stage proves

Two permission layers set on purpose, a default group removed, and a grant that inherits to everything created later. That is the shape of every file access ticket a helpdesk handles.
