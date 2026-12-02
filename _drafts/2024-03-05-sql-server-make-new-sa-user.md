---
title: "SQL Server Make new SA User"
date: 2024-03-05 21:49:32
slug: sql-server-make-new-sa-user
wp_status: draft
wp_link: https://bovenkamp.us/?p=308
categories: ["SQL Server"]
layout: post
---

Start in Single User MODULE

\-M

CREATE LOGIN NewSA WITH PASSWORD = '\!Zb6PJohdBv8wbGYXTXZn'

EXEC master..sp\_addsrvrolemember @loginame = N'NewSA', @rolename = N'sysadmin'
