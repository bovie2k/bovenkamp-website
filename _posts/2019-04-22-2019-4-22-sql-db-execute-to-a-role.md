---
title: "SQL DB Execute to a Role"
date: 2019-04-22 16:12:00
slug: 2019-4-22-sql-db-execute-to-a-role
wp_status: publish
wp_link: https://bovenkamp.us/2019/04/2019-4-22-sql-db-execute-to-a-role/
categories: ["SQL Server"]
layout: post
---

Have you ever needed a less privileged user to execute Stored Procedures? Me too. Here is how you do it.

Run this against the database

\-- Create a db\_executor role  
CREATE ROLE db\_executor

\-- Grant execute rights to the new role  
GRANT EXECUTE TO db\_executor

Then add the db\_executor role to the users you want to be able to execute Stored Procedures.

Now you do need to be careful. You can be giving more rights than you want to do depending on what your procedures do but this still can be a good way to get that execute permission added.
```
-- Create a db_executor role
 CREATE ROLE db_executor

-- Grant execute rights to the new role
GRANT EXECUTE TO db_executor
```
