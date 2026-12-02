---
title: "Delete Files on SQL Server"
date: 2020-09-15 22:43:40
slug: 2020-9-15-sjgzl0htlhors3kg8tqc2eckjfhbfy
wp_status: draft
wp_link: https://bovenkamp.us/?p=67
categories: ["Uncategorized"]
layout: post
---

PushD "\\\\SERVERHERE\\SQLBACKUP\\SERVERNAME" &&(forfiles -s -m \*.sql -d -7 -c "cmd /c del /q @path" ) & PopD -p – The path to search for the files you want to check the date of and remove. -s – Recourse subdirectories contained within the path specified using /p and check them as well. Remove if you don’t want to delete files in subdirectories. -m – The search mask to be used for the file type you want to check the date on (\*.\* being all files). /d – The date to compare the files. Also can be used (dd/mm/yyyy) a standard date type. /c – The command to be used on a file that matches the /m and /d criteria. /q – Used within /c to instruct the del command to delete files quietly.
``` source-code
PushD "\\SERVERHERE\SQLBACKUP\SERVERNAME" &&(forfiles -s -m *.sql -d -7 -c "cmd /c del /q @path" ) & PopD
```
