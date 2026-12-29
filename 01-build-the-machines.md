# 01 Build the machines

Two virtual machines on one laptop. The point of doing it this way is that the whole network is disposable: if a change breaks something, restore a snapshot and the machine is back in seconds instead of an hour of reinstalling.

## The server

VirtualBox, new machine:

- Name `WinServer2025-Lab`
- 4096 MB memory, 2 CPUs
- 60 GB virtual disk, created new

Those numbers are the smallest that run Server 2025 comfortably. More memory than the host can spare and the host starts swapping, which makes the VM feel broken when it is not.

Then attach the Windows Server 2025 evaluation ISO and install. The evaluation is the full product, free for 180 days, and it is the version a company would actually run, not a cut-down one.

**The ISO mistake.** The Microsoft download page lists several images and two of them look nearly identical: the Server evaluation ISO, and a Language and Optional Features ISO. The wrong one was downloaded first, about 10 GB of metered data, and it cannot install Windows at all. The fix was to read the exact product name on the download page before clicking, not the file size or the order in the list. It is written up in [09](09-what-broke.md) because it is the most expensive mistake of the month and the cheapest to avoid.

**Server Core, not Desktop Experience.** The installer offers both. Server Core is the same operating system with no graphical shell: no Start menu, no Explorer, no Server Manager window. It was chosen here because it is how most production servers are run. There is less installed to be attacked, fewer components to patch, and it uses less memory. The cost is that everything is done from `sconfig` and PowerShell, which is exactly the skill worth practising.

## Snapshots

A snapshot is a saved copy of the whole machine at one moment. Taken before each risky change, it turns a broken lab into a five minute rollback.

| Snapshot | Taken |
|---|---|
| `clean install` | straight after Windows finished installing, before any configuration |
| `domain controller` | after promotion to a DC, before users and policy |
| `after-gpo` | after the policy work |
| `after-delegation` | after the helpdesk permissions |

The rule that came out of this: snapshot before the change, not after. A snapshot taken after something broke is a snapshot of the break.

Shutting a VM down from the host, when the VM window is stuck:

```
VBoxManage list vms          # the real names of the machines, do not guess them
VBoxManage list runningvms   # which ones are running
VBoxManage controlvm "WinServer2025-Lab" acpipowerbutton   # the polite shutdown
```

`acpipowerbutton` is the same as pressing the power button on a real PC: Windows shuts itself down properly. Pulling the plug is `poweroff`, and on a running VM that risks a corrupt disk. Both are host commands, typed in the laptop's terminal, not inside the VM.

If `VBoxManage` is not found, it is not on the PATH. The full path on macOS:

```
/Applications/VirtualBox.app/Contents/MacOS/VBoxManage list vms
```

## The client

Windows 11 Pro, 4096 MB, 2 CPUs. **Pro, not Home**, because Home cannot join a domain and joining the domain is the whole point of the machine.

During setup Windows demands a Microsoft account. There is a way round it (an offline account), and the machine needs one because the only account it should ever use afterwards is a domain account.

## The internal network

By default VirtualBox puts a VM on NAT, which gives it its own private network. Two VMs on NAT cannot see each other at all, which makes a domain impossible. Both machines therefore get one adapter attached to **Internal Network**, and both are named `corpnet`:

```
Machine -> Settings -> Network -> Adapter 1
  Attached to: Internal Network
  Name:        corpnet
```

The name has to match exactly on both machines. One typo and they sit on two different networks that happen to look the same.

`corpnet` is the office switch. It is isolated from the host and from the internet, which is realistic for a small office LAN and useful for a lab: nothing here can be reached from outside, and nothing outside can interfere with a test.

The consequence is that the lab has no internet. That is why DC01 keeps a default gateway of `10.0.2.2` from its first configuration (VirtualBox's own NAT gateway address) but nothing answers there. When something needs downloading, a second adapter set to NAT is added for the length of the download and removed after.

## What this stage proves

The lab is a network, not two computers: both machines are on the same segment, they can reach each other by address, and every later change can be undone with a snapshot.
