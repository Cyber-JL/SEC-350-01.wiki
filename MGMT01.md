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
1. create a NAT source rule for LAN on fw01