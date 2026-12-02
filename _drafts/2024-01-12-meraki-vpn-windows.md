---
title: "Meraki VPN Windows"
date: 2024-01-12 20:14:08
slug: meraki-vpn-windows
wp_status: draft
wp_link: https://bovenkamp.us/?p=286
categories: ["Uncategorized"]
layout: post
---

Meraki VPN for Windows 10
https://www.reddit.com/r/meraki/comments/e97m58/3rd\_party\_windows\_vpn\_client\_for\_meraki/fah0xtr/?utm\_source=share\&utm\_medium=ios\_app\&utm\_name=iossmf
\# Setup Meraki VPN Windows 10 client

\# Needed info

$ServerAddress = ""

$ConnectionName = ""

$Destination = ""

$PresharedKey = ''

$DNSSuffix = ''

\#Delete any existing connections with the same name if they exist

if ((Get-VpnConnection).Name -eq $ConnectionName)

    {

        Remove-VpnConnection -Name $ConnectionName -Force

    }

if ((Get-VpnConnection -AllUserConnection).Name -eq $ConnectionName)

    {

        Remove-VpnConnection -AllUserConnection -Name $ConnectionName -Force

    }

\# Add the VPN

Add-VpnConnection -AllUserConnection -Name "$ConnectionName" -ServerAddress "$ServerAddress" -TunnelType L2tp -L2tpPsk "$PresharedKey" -DnsSuffix "$DNSSuffix" -AuthenticationMethod Pap -RememberCredential -Force

Start-Sleep -m 100

\# Set SplitTunnel

Set-VpnConnection -AllUserConnection -Name $ConnectionName -SplitTunneling $True

Start-Sleep -m 100

\# Add route for old IP address schema

Add-VpnConnectionRoute -AllUserConnection -ConnectionName $ConnectionName -DestinationPrefix $Destination

Start-Sleep -m 100

\# Set so that it doesn't use VPN cred as domain cred when accessing a DFS share

if (Test-Path C:\\ProgramData\\Microsoft\\Network\\Connections\\Pbk\\rasphone.pbk) 

    { 

        Get-Content "C:\\ProgramData\\Microsoft\\Network\\Connections\\Pbk\\rasphone.pbk" | 

        Foreach-Object {$\_.Replace("UseRasCredentials=1","UseRasCredentials=0")} | 

        Set-Content "C:\\ProgramData\\Microsoft\\Network\\Connections\\Pbk\\rasphone\_NEW.pbk" 

        IF ("C:\\ProgramData\\Microsoft\\Network\\Connections\\Pbk\\rasphone\_NEW.pbk") 

            { 

                Remove-Item "C:\\ProgramData\\Microsoft\\Network\\Connections\\Pbk\\rasphone.pbk" -Force 

                Rename-Item "C:\\ProgramData\\Microsoft\\Network\\Connections\\Pbk\\rasphone\_NEW.pbk" -NewName "C:\\ProgramData\\Microsoft\\Network\\Connections\\Pbk\\rasphone.pbk" 

            } 

    }
