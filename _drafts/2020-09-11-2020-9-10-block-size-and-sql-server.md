---
title: "Block Size and SQL Server"
date: 2020-09-11 02:51:57
slug: 2020-9-10-block-size-and-sql-server
wp_status: draft
wp_link: https://bovenkamp.us/?p=68
categories: ["Uncategorized"]
layout: post
---

# Overview

The following article was previously created as a blog post on [http://felipelauffer.wordpress.com/2016/03/31/sql-server-storage-como-visualizar-o-tamanho-dos-blocos-de-todos-os-volumes/  ](http://felipelauffer.wordpress.com/2016/03/31/sql-server-storage-como-visualizar-o-tamanho-dos-blocos-de-todos-os-volumes/) and some parts were modified to best view in Wiki. 

Sometimes when installing a new instance of SQL Server or even just to review an environment we may have to check all the volumes of our servers to get the block sizes of each one for SQL Server performance reasons or just to review the storage infrastructure and configurations for SQL Server.  
  
**IMPORTANT: Always remember to format your volumes with block size of 64K for better performance of SQL Server.**  
  
This article presents an simple alternative to get the formatted block size of all the volumes in the server.  
  
Instead running the command *FSUTIL FSINFO NTFSINFO C:* for each volume and looking at the *Bytes per cluster* line, you just have to run one script presented in this article.

# Checking Block Sizes

To check the volumes block sizes just open a new PowerShell window running as administrator and type the following script:  

`$wmiQuery = "SELECT Name, Label, Blocksize FROM Win32_Volume WHERE FileSystem='NTFS'"`

`Get-WmiObject -Query $wmiQuery -ComputerName '.'` `| Sort-Object Name` `| Select-Object Name, Label, Blocksize`

  
  
  
  
You can download this script at the TechNet gallery in the link below:  
[https://gallery.technet.microsoft.com/PowerShell-Get-Volumes-ac89376b ](https://gallery.technet.microsoft.com/PowerShell-Get-Volumes-ac89376b)

# Results

After running the script of the session above you will get the list of all volumes and their block sizes.  
  

# **Verify Allocation Unit Size for SQL Server**

[June 19, 2018](https://www.ryanjadams.com/2018/06/)

## **Why Do I Care?**

Everything in SQL Server is stored on disk in 8K pages.  The Microsoft recommended best practice is to format using a 64K allocation unit size.  Processes such as the checkpoint and Lazy Writer try to write in extents when possible.  Extents are a collection of 8 pages and since each page is 8K we get 64K.  That is where the best practice recommendation originated.  Please note that not everything in SQL Server uses this IO pattern.  Best practices are a great place to start, but are by no means a one size fits all.  This article is about how to find what allocation unit size you are currently using and not about all the possible IO patterns of SQL Server.

For those interested in the details of SQL IO patterns you should check out [<span style="text-decoration:underline">Bob Ward’s presentation</span>](http://www.sqlpass.org/summit/2014/Sessions/Details.aspx?sid=7057) on the subject.

## **Find Allocation Unit Size**

To identify the allocation unit size for a volume, we can use the fsutil.exe utility.  In the output you are looking for “Bytes Per Cluster” which is your allocation unit size. Here is an example to retrieve the information for the G:\\ volume.

1

`fsutil fsinfo ntfsInfo G:`

## [<span style="text-decoration:underline">**How To Format**</span>](https://i1.wp.com/www.ryanjadams.com/wp-content/uploads/2017/06/Drive_AllocationUnitSize_Default.jpg?ssl=1)

[<span style="text-decoration:underline">We can see above that my volume is not formatted at 64K.  There are three different methods we can use to format this volume.  The first is to use Disk Management in the OS, right click the desired volume, and select format.  We will need to select 64K in the “allocation unit size” drop down menu.</span>](https://i1.wp.com/www.ryanjadams.com/wp-content/uploads/2017/06/Drive_AllocationUnitSize_Default.jpg?ssl=1)

[<span style="text-decoration:underline">The second method is Powershell. Here is an example.</span>](https://i0.wp.com/www.ryanjadams.com/wp-content/uploads/2017/06/Drive_Format_Dialog.jpg?ssl=1)

1

`Format-Volume` `-DriveLetter` `G` `-FileSystem` `NTFS` `-AllocationUnitSize` `65536` `-Confirm:$false` `-Force`

[<span style="text-decoration:underline">The third method is format.exe. Here is an example.</span>](https://i0.wp.com/www.ryanjadams.com/wp-content/uploads/2017/06/Drive_Format_Dialog.jpg?ssl=1)

1

`Format G: /FS:NTFS /V:DATA /Q` `/A:64K`

## [<span style="text-decoration:underline">**Resultant Allocation Unit Size**</span>](https://i0.wp.com/www.ryanjadams.com/wp-content/uploads/2017/06/Drive_Format_Dialog.jpg?ssl=1)

[<span style="text-decoration:underline">If we go back and use fsutil.exe to verify, we can see we are now formatted at 64K.  This is a great starting point and don’t forget that you can define the size of your backups to match and speed them up.  Blocksize is the backup parameter you will be looking for.</span>](https://i0.wp.com/www.ryanjadams.com/wp-content/uploads/2017/06/Drive_Format_Dialog.jpg?ssl=1)

1

`fsutil fsinfo ntfsInfo G:`

