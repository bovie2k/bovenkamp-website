---
title: "Remote Desktop fix when using Microsoft Account Sign-In"
date: 2025-03-15 20:19:11
slug: remote-desktop-fix-when-using-microsoft-account-sign-in
wp_status: publish
wp_link: https://bovenkamp.us/2025/03/remote-desktop-fix-when-using-microsoft-account-sign-in/
categories: ["Uncategorized"]
layout: post
---

When setting up a new windows computer if RDP wont work you can use this command to fix it.

```
runas /u:MicrosoftAccount\username@example.com winver
```
https://cmdrkeene.com/remote-desktop-with-microsoft-account-sign-in/
<https://learn.microsoft.com/en-us/answers/questions/2198366/remote-desktop-not-working-with-microsoft-account?forum=windowserver-all&referrer=answers>
