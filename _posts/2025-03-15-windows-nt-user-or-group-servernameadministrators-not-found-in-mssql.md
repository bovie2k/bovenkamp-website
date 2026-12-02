---
title: "“Windows NT user or group servername\Administrators not found” in MSSQL"
date: 2025-03-15 20:26:31
slug: windows-nt-user-or-group-servernameadministrators-not-found-in-mssql
wp_status: publish
wp_link: https://bovenkamp.us/2025/03/windows-nt-user-or-group-servernameadministrators-not-found-in-mssql/
categories: ["SQL Server"]
layout: post
---

Ran into this problem last night on a new client computer where COMPUTERNAME\\Administrators wouldn't add but changing it to BUILTIN\\Administrators did the trick.
