---
title: "Check Block Formatting Size for SQL Server"
date: 2025-03-15 20:30:49
slug: check-block-formatting-size-for-sql-server
wp_status: publish
wp_link: https://bovenkamp.us/2025/03/check-block-formatting-size-for-sql-server/
categories: ["SQL Server"]
layout: post
---

Ever want to quickly check to make sure you formatted that volume correctly for SQL Server with 64K Blocks. Run the following command in Powershell

```
Get-CimInstance -ClassName Win32_Volume | Select-Object Label, BlockSize | Format-Table -AutoSize
```

![]({{ site.baseurl }}/assets/uploads/2025/03/Block-Size-1024x528.jpg)
