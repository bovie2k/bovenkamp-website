---
title: "Add VPN Routes on Windows"
date: 2026-12-02 12:00:00
layout: post
categories: ["VPN"]
---

If traffic for a remote subnet isn't going through the VPN, add a route on the Windows client. Run these from an elevated PowerShell or Command Prompt.

**Option 1: `route` (system-wide, Command Prompt or PowerShell)**

```
route ADD 192.168.35.0 MASK 255.255.255.0 192.168.0.2
```

This adds a route for 192.168.35.0/24 through the gateway at 192.168.0.2. Add `-p` if the route must survive a reboot.

**Option 2: `Add-VpnConnectionRoute` (tied to a specific VPN connection)**

```
Add-VpnConnectionRoute -ConnectionName 'VPNNAME' -DestinationPrefix 192.168.20.10/32
```

Replace `VPNNAME` with the name of the connection as it appears in Settings or `Get-VpnConnection`. This route is applied to that VPN connection only.

**Check the result:**

```
route print
Get-VpnConnectionRoute -ConnectionName 'VPNNAME'
```

Microsoft's reference for the cmdlet is on [Microsoft Learn](https://learn.microsoft.com/en-us/powershell/module/vpnclient/add-vpnconnectionroute?view=windowsserver2022-ps).
