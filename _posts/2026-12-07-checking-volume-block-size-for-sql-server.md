---
title: "Checking Volume Block Size for SQL Server"
date: 2026-12-07 12:00:00
layout: post
categories: ["SQL Server"]
---

Every SQL Server file is stored in 8 KB pages, and SQL Server reads and writes in groups of eight pages (64 KB). Microsoft recommends formatting SQL Server data and log volumes with a 64 KB allocation unit size so that each I/O lines up with the volume's cluster size. That gives you a better starting point for performance. It isn't a rule for every workload, so check your I/O patterns before you assume it's right.

This post covers how to check the block size of every NTFS volume on a server at once, and how to check a single volume.

## Check every volume at once

Open PowerShell as administrator and run:

```powershell
Get-CimInstance -ClassName Win32_Volume -Filter "FileSystem='NTFS'" |
    Sort-Object Name |
    Select-Object Name, Label, BlockSize
```

`BlockSize` is in bytes. A value of `65536` means 64 KB.

## Check one volume

Use `fsutil` to see the details for a single drive:

```powershell
fsutil fsinfo ntfsinfo G:
```

Look for the **Bytes Per Cluster** line. It should read `65536`.

## Format a volume at 64 KB

Only do this on an empty volume or one you've backed up. Formatting erases everything on it.

**Option 1: Disk Management (GUI).** Right-click the volume, choose **Format**, and set **Allocation unit size** to **64 KB**.

**Option 2: PowerShell.**

```powershell
Format-Volume -DriveLetter G -FileSystem NTFS -AllocationUnitSize 65536 -Confirm:$false
```

**Option 3: format.exe.**

```cmd
format G: /FS:NTFS /V:DATA /Q /A:64K
```

After formatting, run `fsutil fsinfo ntfsinfo G:` again to confirm the change.

## Using the block size in backups

If you back up with SQL Server, the `BLOCKSIZE` option in `BACKUP DATABASE` can be set to match the volume's block size. Test the change before you rely on it in production.

For a deeper look at SQL Server I/O patterns, see Bob Ward's session from the 2014 PASS Summit. Microsoft and community guidance on this topic has changed over the years, so verify against current documentation before applying it to a production system.
