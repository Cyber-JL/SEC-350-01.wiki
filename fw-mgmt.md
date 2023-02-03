# 3.1 Segmentation 1
## Configuration

       Network adapter 1: SEC350-01-LAN-jude.lindale
       Network adapter 2: SEC350-01-MGMT-jude.lindale

       configure
       set interfaces ethernet eth0 description SEC350-LAN
       set interfaces ethernet eth1 description SEC350-MGMT
       set interfaces ethernet eth0 address 172.16.150.3/24
       set interfaces ethernet eth1 address 172.16.200.2/28
       set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
       set system name-server 172.16.150.2
       commit 
       save
       exit

## RIP on FW-MGMT
       set protocols rip interface eth0
       set protocols rip network 172.16.200.0/28