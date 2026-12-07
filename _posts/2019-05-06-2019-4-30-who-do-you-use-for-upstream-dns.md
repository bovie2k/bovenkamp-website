---
title: "Who do you use for upstream DNS?"
date: 2019-05-06 16:15:00
slug: 2019-4-30-who-do-you-use-for-upstream-dns
wp_status: publish
wp_link: https://bovenkamp.us/2019/05/2019-4-30-who-do-you-use-for-upstream-dns/
categories: ["Networking", "System Administration"]
layout: post
---

There are so many good options for upstream DNS other than your internet provider I figured I would ask everyone, please post a comment below. Here are some of my favorites but its by no means an inclusive list. Wikipedia has a longer list here [Public Recursive Name Server](https://en.wikipedia.org/wiki/Public_recursive_name_server) . My current favorite is 1.1.1.1 followed by Google and OpenDNS and Quad9 I don’t actually use but its not a bad choice for home users.

There is 1.1.1.1 by Cloudflare
No Filtering

IPv4: 1.1.1.1 and 1.0.0.1

IPv6: 2606:4700:4700::1111 and 2606:4700:4700::1001

 

Google Public DNS by Google
No Filtering

IPv4: 8.8.8.8 and 8.8.4.4

IPv6: *2001:4860:4860::8888 and 2001:4860:4860::8844*

 

OpenDNS by Cisco
Filters Basic Security filtering + user defined policies

IPv4: 208.67.222.123 and 208.67.220.123

IPv6: 2620:0:ccc::2 and 2620:0:ccd::2

 

Quad9
Filers Malicious domains (phishing, malware, exploit kit domains)

IPv4: *9.9.9.9 and 149.112.112.112*

IPv6: *2620:fe::fe and 2620:fe::9*

