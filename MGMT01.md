# Lab 2.2 - Syslog Organization on log01
## Initial setup
1. Networking 
   1. mgmt01 should be on the lan interface

![2023-01-23 15_03_52-VMware Horizon](https://user-images.githubusercontent.com/70959569/214138498-a0afd0a9-5e1f-4455-8a5f-2e9ca5c4d3c8.png)

1. next is to give the machines its assinged ip address and change the hostname to mgmt01-jude

![2023-01-23 15_05_18-VMware Horizon](https://user-images.githubusercontent.com/70959569/214138744-f03c9e8f-cc13-4f0d-b75f-8476dabcfcc8.png)

1. disconnect and reconnect the network
1. create a new user

       adduser jude
       passwd jude
       usermod -aG sudo jude

1. logout and login to newly created account
1. open google and go to remotedesktop.google.come/access
1. install the remote destkop add-on
1. create a new remote desktop called mgmt01
1. [create a NAT source rule for LAN on fw01](https://github.com/jude-lindale/SEC-350-01-Enterprise-and-Network-Security-Controls/wiki/fw01-(vyOS)#lab-22---syslog-organization-on-log01)
1. in a remote desktop session ssh into log01 from mgmt01
![2023-01-23 15_11_13-Lindale_ Lab 2 2 - Syslog Organization on log01 - Google Docs](https://user-images.githubusercontent.com/70959569/214139873-3d112ed0-a29d-4fde-bc0d-d54e7ad20398.png)



