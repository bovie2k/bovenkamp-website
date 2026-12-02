---
title: "Windows VPN Stops working"
date: 2024-01-12 19:51:35
slug: windows-vpn-stops-working
wp_status: publish
wp_link: https://bovenkamp.us/2024/01/windows-vpn-stops-working/
categories: ["VPN"]
layout: post
---

Sometimes this can be caused by the IKE and IPSec services. Try the following,

  - Open Services
  - Make sure both of these services are started and set to Automatic
      - “IKE and AuthIP IPSec Keying Modules”
      - “IPSec Policy Agent” services.
  - If already Started, Restart them.
