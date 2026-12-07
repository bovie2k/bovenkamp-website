---
title: "Fortigate How to reboot only secondary firewall in HA cluster"
date: 2024-01-12 20:44:57
slug: fortigate-how-to-reboot-only-secondary-firewall-in-ha-cluster
wp_status: publish
wp_link: https://bovenkamp.us/2024/01/fortigate-how-to-reboot-only-secondary-firewall-in-ha-cluster/
categories: ["Networking"]
layout: post
---

Note: your spare may be 1 instead of 0.

```
FIREWALL1NAME # execute ha manage 0 admin
Warning: Permanently added '169.254.0.1' (ED25519) to the list of known hosts.
admin@169.254.0.1's password:
FIREWALL1NAME  # execute reboot
This operation will reboot the system !
Do you want to continue? (y/n)y
```
