# Overview
There are several items that are reported as an "IRIS not working" condition but are generally unrelated to IRIS itself.  The sections below detail each of these for future reference.
# IRIS Exits and Reports Disconnect from Server
## Description
On some newer Windows 10 workstations, IRIS would successfully launch and log in.  After a short, but variable amount of time, IRIS would display a notification that the connection to the server was forcefully closed and exit. The server logs would not show any errors and most users were unaffected.
## Diagnosis
Network review did not show any disconnects being forced by routers or firewalls.  The IRIS server did not show any evidence of service interruption and no local services (fwupd, iptables, ufw, etc.) appeared to be involved in disconnecting remote hosts.
Enabling "Native Sandbox" on the workstations Java settings did not resolve the issue.  NDOT tech support also changed and unknown setting on the graphics card, which also did not affect the issue.
## Resolution
NDOT tech support installed an updated driver for the Realtek network interface (Install_USB_Win10_10050.20_03222022.zip).  The updated driver appears to have resolved the issue as of 4/12/2022

# Users Are Able to Launch Client, but Can't Log In to IRIS
## Description
Users are able to launch the client either through the launch page or the desktop icon.  However, attempts to log in time out.  Subsequently, if the user connects to a VPN session **_even while on the local NDOT network_** the login works as expected.
## Diagnosis
No changes are made to IRIS, so user permissions remain the same in all cases.  Attempts to connect using other network connections for the same user succeed - for example using a cellular hotspot and connecting via an Internet connection to IRIS succeed. It appears that firewall policies on the local network are different from those on a VPN connection.  As a result port 80 is accessible, but 1037 is blocked for some users on local machines.
## Resolution
As of 5/12/2022 the only solution is for a user to use a VPN.  A more complete solution would be to synchronize IRIS-access permissions for users across all policies used.
