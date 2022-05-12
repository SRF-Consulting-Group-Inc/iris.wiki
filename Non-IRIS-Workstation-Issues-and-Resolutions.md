# Overview
There are several items that are reported as an "IRIS not working" condition but are generally unrelated to IRIS itself.  The sections below detail each of these for future reference.
# IRIS Exits and Reports Disconnect from Server
## Description
On some newer Windows 10 workstations, IRIS would successfully launch and log in.  After a short, but variable amount of time, IRIS would display a notification that the connection to the server was forcefully closed and exit. The server logs would not show any errors and most users were unaffected.
## Diagnosis
Network review did not show any disconnects being forced by routers or firewalls.  The IRIS server did not show any evidence of service interruption and no local services (fwupd, iptables, ufw, etc.) appeared to be involved in disconnecting remote hosts.
Enabling "Native Sandbox" on the workstations Java settings did not resolve the issue.  NDOT tech support also changed and unknown setting on the graphics card, which also did not affect the issue.
## Resolution
NDOT tech support installed an updated driver for the Relatek network interface (Install_USB_Win10_10050.20_03222022.zip).  The updated driver appears to have resolved the issue as of 4/12/2022