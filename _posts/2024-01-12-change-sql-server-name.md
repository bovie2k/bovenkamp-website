---
title: "Change SQL Server Name"
date: 2024-01-12 20:11:59
slug: change-sql-server-name
wp_status: publish
wp_link: https://bovenkamp.us/2024/01/change-sql-server-name/
categories: ["SQL Server"]
layout: post
---

[Rename SQL Server](https://learn.microsoft.com/en-us/sql/database-engine/install-windows/rename-a-computer-that-hosts-a-stand-alone-instance-of-sql-server?view=sql-server-ver16)

```
--Show Current Server Name
SELECT @@SERVERNAME AS 'Server Name';  

--Change Name
EXEC sp_dropserver '<old_name>';  
GO  
EXEC sp_addserver '<new_name>', local;  
GO

--Restart Instance
```
