---
title: "VPN Routes on Windows"
date: 2024-01-20 14:55:24
slug: vpn-routes-on-windows
wp_status: draft
wp_link: https://bovenkamp.us/?p=288
categories: ["Uncategorized"]
layout: post
---

route ADD 192.168.35.0 MASK 255.255.255.0 192.168.0.2

Add-VpnConnectionRoute -ConnectionName 'NAME' -DestinationPrefix 192.168.1.45/32

```
route print

https://learn.microsoft.com/en-us/powershell/module/vpnclient/add-vpnconnectionroute?view=windowsserver2022-ps
```
