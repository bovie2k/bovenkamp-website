---
title: "Turn On All System Tray Icons with One PowerShell Line"
date: 2026-12-07 12:00:00
layout: post
categories: ["Windows", "PowerShell"]
---

Windows 11 hides tray icons by default, and turning them back on is tedious. Every app gets its own toggle under **Settings > Personalization > Taskbar > Other system tray icons**. If you have a dozen apps installed, you end up clicking a dozen switches and scrolling through the list.

There's no "select all" in the GUI. You click each toggle, and the list grows every time you install something new.

## The one-liner

This sets every tray icon to visible for your user account:

```powershell
Get-ChildItem 'HKCU:\Control Panel\NotifyIconSettings' | ForEach-Object { Set-ItemProperty -Path $_.PSPath -Name IsPromoted -Value 1 }
```

Each tray app has a subkey under `HKCU:\Control Panel\NotifyIconSettings`. The `IsPromoted` value controls whether its icon shows on the taskbar. Setting it to `1` turns the icon on. Setting it to `0` hides it again.

## Things to know

- **It affects only your user account.** The setting lives under `HKCU`, so other users on the machine aren't changed.
- **Icons that haven't run yet may not appear.** An app only creates its registry entry after it has run at least once. If an icon is still missing, launch that app once and run the command again.
- **To undo it,** change `-Value 1` to `-Value 0`.

## Why not just use the GUI?

The GUI works, but it's slow when you have many apps, and it doesn't help on a second machine. If you set up several laptops, a single command takes seconds. Keep it in a script or a runbook and it's repeatable.
