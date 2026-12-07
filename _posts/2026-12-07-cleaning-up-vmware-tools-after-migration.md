---
title: "Cleaning Up VMware Tools After a Migration"
date: 2026-12-07 12:00:00
layout: post
categories: ["VMware", "Hyper-V", "PowerShell"]
---

Moving a Windows VM off VMware is the easy part. The hard part is the leftovers. VMware Tools leaves behind MSI registrations, services, registry keys, folders, virtual devices, and driver packages. Those leftovers can cause trouble on the new hypervisor, and removing them by hand is slow and easy to get wrong.

A PowerShell script handles most of this in one pass: **Cleanup-VMwareTools.ps1**, by Jason-Clark-FG. It merges two earlier approaches, one that uninstalls through the MSI and one that brute-force removes what's left. It's the most complete cleanup script I've found for this job.

## What it does

1. **Finds VMware Tools** in the registry, even when the VM is no longer on VMware.
2. **Uninstalls through the MSI.** It edits the installer's custom actions so the uninstall doesn't fail on a non-VMware host, then runs `msiexec` silently.
3. **Cleans up what the uninstall leaves behind:**
   - Installer registry entries and run keys
   - `Program Files\VMware`, `Common Files\VMware`, and `ProgramData\VMware`
   - Start menu entries
   - VMware services, including the dependent services it briefly stops to release file locks
   - VMware PnP devices
   - VMware driver packages in the driver store
4. **Shows you what it will delete** before it does anything, unless you pass `-Force`.
5. **Writes a transcript log** next to the script, so you have a record of what happened.

The script supports `-Force` for unattended runs and `-Reboot` to restart when it finishes.

## Read this before you run it

This script removes storage drivers. If your VM's boot disk was on a VMware-specific controller, removing those drivers can stop the VM from booting on the new hypervisor. The script's own header warns about this. Before you run it:

- **Confirm the new hypervisor's storage path works.** On Hyper-V, that means a controller type the guest already supports, such as a Generation 2 VM with a synthetic SCSI controller. Don't assume the guest's built-in drivers cover your OS version.
- **If the boot disk used a VMware paravirtual controller,** switch the VM to IDE or SATA on the new host first, boot it, then clean up and install the right drivers.
- **Take a snapshot or backup** of the VM before you start.
- **Run it from an elevated PowerShell session.** The script requires administrator rights.

## What it doesn't catch

A comment on the gist reports that some files in `System32` and `System32\drivers`, including `vm3*` DLLs and an EXE, weren't removed by the script. If you find leftovers like that, remove them separately. The script covers the main footprint, not every file.

## Credit

This script builds on two earlier gists:

- MSI uninstall method: KGHague
- Brute-force cleanup method: broestls

Full script and comments: [Cleanup-VMwareTools.ps1 on GitHub Gist](https://gist.github.com/Jason-Clark-FG/dfd464eb121d0feb04dd8b9d8921abc7)
