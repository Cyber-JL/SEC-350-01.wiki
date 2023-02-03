# Lab 1.1 Routing and DMZ
1. First is to make sure that fw01 is set to the right network adapter in this case there should be three adapters:

![2023-01-16 14_26_37-VMware Horizon](https://user-images.githubusercontent.com/70959569/212753042-b699fbf2-b294-4701-b12a-09b3856cc09a.png)

2. Using the default credentials to login, the next step is to set the hostname:

       configure
       set system host-name fw1-jude
       commit 
       save
       exit

3. Next logout and log back in so the hostname can take effect 
4. Check the interface assignment using the following command:
       
        show interfaces

5. If any of the interfaces have an dhcp assignment delete it using:

      configure
      delete interfaces ethernet eth# address dhcp

6. Next is to give each interface a description using the following commands: 

       configure
       set interfaces ethernet eth0 description SEC350-WAN
       set interfaces ethernet eth1 description JUDE-DMZ
       set interfaces ethernet eth2 description JUDE-LAN
       commit 
       save
       exit

7. Then give each interface its assinged IP address usign the following command

       configure
       set interfaces ethernet eth0 address 10.0.17.119/24
       set interfaces ethernet eth1 address 172.16.50.2/29
       set interfaces ethernet eth1 address 172.16.150.2/24
       commit 
       save
       exit

8. Next is to inform the SEC350-WAN interface how to get to the internet using the following commands:

       configure
       set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
       set system name-server 10.0.17.2
       commit 
       save
       exit

9. lastly make sure that fw1 can ping google.com

### Configuring fw01 for NAT and DNS Forwarding on fw01
1. To configure fw01 for NAT and DNS Forwarding on fw01 run the following commands:

       configure
       set nat source rule 10 description "NAT FROM DMZ to WAN"
       set nat source rule 10 outbound-interface eth0
       set nat source rule 10 source address 172.16.50.0/29
       set nat source rule 10 translation address masquerade
       commit
       save
       exit

### Configuring fw01 for DNS forwarding
1. to configure fw01 for DNS forwarding run the following commands: 

       configure
       set service dns forwarding listen-address 172.16.50.2
       set service dns forwarding allow-from 172.16.50.0/29
       set service dns forwarding system
       commit
       save
       exit

# Lab 2.2 - Syslog Organization on log01 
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

# Lab 3.1 Segmentation 1

       configure
       set service dns forwarding allow-from 172.16.200.0/28
       set nat source rule 30 description "NAT FROM MGMT to WAN"
       set nat source rule 30 outbound-interface eth0
       set nat source rule 30 source address 172.16.200.0/28
       set nat source rule 30 translation address masquerade
       commit
       save

## RIP on FW1
       set protocols rip interface eth2
       set protocols rip network 172.16.50.0/29

## Update client logging configurations
       configure
       delete system syslog host 172.16.50.5
       commit
       save
       exit

