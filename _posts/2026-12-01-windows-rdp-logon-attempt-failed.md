---
title: "Remote Desktop “Logon attempt failed” with a Microsoft account"
date: 2026-12-01 09:00:00
layout: post
categories: ["Networking"]
---

If Remote Desktop says the logon attempt failed when you sign in with a Microsoft account, a local account on the target PC is a workaround that has worked for others. The thread I used is on [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/4306172/remote-desktop-connection-logon-attempt-failed?forum=windows-all&referrer=answers). The top answer doesn't explain the cause, so treat this as a workaround.

**1. Find the local account name.** On the PC you're connecting to, open PowerShell or Command Prompt and run:

```
whoami
```

The output looks like `COMPUTERNAME\username`. You need the `username` part.

**2. Run a program as that account.**

```
runas /user:.\username "notepad.exe"
```

Enter that account's password when prompted. Notepad opens under the local account. Close it.

**3. Try RDP again** from the other computer, signing in as `.\username` with the same password.

**GUI version:** Hold Shift, right-click a shortcut such as PowerShell or Notepad (on Windows 11, choose "Show more options" first), and select "Run as different user." If the user name is filled in, choose "Use a different account," then enter `.\username`.

**Other fixes from the same thread**

- If the account uses a PIN or Windows Hello, sign in to the target PC with the full account name (UPN) and password instead of the PIN.
- If RDP works by IP address but not by hostname, run these as administrator, then restart:

```
ipconfig /release
ipconfig /flushdns
ipconfig /renew
netsh int ip reset
netsh winsock reset
```
