---
title: "SQL Server Max Server Memory Calculator"
date: 2026-12-07 12:00:00
layout: post
categories: ["SQL Server"]
---

My 2019 post, [Max SQL Memory Recommendations]({% post_url 2019-02-25-2019-2-24-max-sql-memory-recommendations %}), has a lookup table that maps installed RAM to a Max Server Memory value. The table is a good starting point, but it's a fixed map. It doesn't account for worker thread stack memory, which matters on servers with many logical processors, and it doesn't check your edition's memory limits.

Randolph West's **Max Server Memory Calculator** does the math for your server. It reads the installed RAM, reserves memory for the OS and worker thread stacks, applies the Standard Edition limits, and outputs an `sp_configure` script you can run.

## Get the script

Download [max_server_memory.sql](/assets/uploads/2026/12/max_server_memory.sql).

Run it in SSMS or `sqlcmd` on the server you're sizing. It is read-only: it doesn't change anything until you run the script it generates.

## What it returns

One result row with:

- SQL Server version and edition
- Physical RAM (MB)
- Configured and running `max server memory` values
- **Recommended value (MB)**
- A ready-to-run `sp_configure` script

Review the recommended value before you apply it. The script calculates it from the server's current state, so check it against your own sizing plan.

## Credit and license

The calculator was written by my friend **Randolph West** of [BornSQL.ca](https://bornsql.ca/memory/). It's based on an original algorithm by Jonathan Kehayias of SQLskills, and its thread stack calculation is based on Microsoft's Tiger Toolbox Maintenance Solution. The header of the attached file keeps the original credits and copyright notices.

The script is released under the MIT License. The full license text is in [bornsql-LICENSE](/assets/uploads/2026/12/bornsql-LICENSE), next to the attached file. Keep it with any copy you share.

For the original post and the table, see [Max SQL Memory Recommendations]({% post_url 2019-02-25-2019-2-24-max-sql-memory-recommendations %}).
