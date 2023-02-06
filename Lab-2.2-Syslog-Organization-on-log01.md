## Log01
1. edit /etc/rsyslog.conf to match the following:

![2023-01-23 15_13_33-VMware Horizon](https://user-images.githubusercontent.com/70959569/214140403-79f8e485-4ac9-4dee-8880-70fec2cf14e2.png)

1. Custom rsyslog drop in file
   1. install wget
         
       sudo yum install wget -y

   1. change directories to /etc/rsyslog.d/ using the link https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf run wget
 
       cd /etc/rsyslog.d/
       wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf

1. restart rsyslog and run the following command
       
        sudo systemctl restart rsyslog
        ls -lR --color /var/log/remote-syslog

1. [on web01 run the following](https://github.com/jude-lindale/SEC-350-01-Enterprise-and-Network-Security-Controls/wiki/web01#lab-22---syslog-organization-on-log01)

# FW01
## Configuring fw01 for NAT and DNS Forwarding on fw01 (LAN)
1. To configure fw01 for NAT and DNS Forwarding on fw01 run the following commands:

       configure
       set nat source rule 20 description "NAT FROM LAN to WAN"
       set nat source rule 20 outbound-interface eth0
       set nat source rule 20 source address 172.16.150.0/24
       set nat source rule 20 translation address masquerade
       commit
       save
       exit

## Configuring fw01 for DNS forwarding(LAN)
1. to configure fw01 for DNS forwarding run the following commands: 

       configure
       set service dns forwarding listen-address 172.16.150.2
       set service dns forwarding allow-from 172.16.150.0/24
       set service dns forwarding system
       commit
       save
       exit

## Logging Authorization Events
1. adjust the vyos configuration to send authentication messages from fw01 to log01

       configure
       set system syslog host 172.15.50.5 facility authpriv level info
       commit
       save

1. Exit out of vyos repeatedly until login

## How to change password:
1. Restart machine
1. when presented with the VyOS GNU GRUB console screen, choose the *Lost password change option
1. from there it will ask if you want to reset the password and you just follow the prompts from there.
# web01
1. test Log01 Organization
 
       logger -t SEC350 Testing web01->log01 custom rsyslog configuration

1. Logging Authorization Events
   1.  In /etc/rsyslog.d/sec350.conf add the following:

   ![2023-01-23 15_59_27-Lindale_ Lab 2 2 - Syslog Organization on log01 - Google Docs](https://user-images.githubusercontent.com/70959569/214148879-1356cdeb-6688-4dfa-b8f8-b4ce8a4000e7.png)

1. restart rsyslog 
1. SSH into web01 from mgmt01
# MGMT01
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

