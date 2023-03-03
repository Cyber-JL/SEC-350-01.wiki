# Systems:
- traveler-jude -  A WAN based road warrior user running Windows 10. (this replaces the linux rw01)
- edge01-jude - A vyOS Firewall with three interfaces (WAN, DMZ, LAN).  You will need to add an interface using vCenter. (this replaces fw01)
- nginx01-jude - A DMZ based nginx web server running Ubuntu (this replaces web01 and apache)
- dhcp01-jude - A LAN based dhcp server running Ubuntu

# Requirements:
- All systems should have an accurate hostname.
- All Linux systems should have a named sudo or administrator user.
- The two new ubuntu systems do not have a firewall enabled, this is ok (for now)
- wks1, mgmt01 should be able to surf the internet.
- wks1, mgmt1 should be able to navigate to nginx01
- mgmt01 should be able to ssh to nginx01
- nginx01 should be able to ping log01
- nginx01 and dhcp01 should have wazuh agents installed
- nginx01 should have a custom web page (practice this on jump)
- traveler should be able to get to nginx01's custom test page by navigating to edge01's WAN IP address.
- traveler should be able to perform ssh keybased authentication with jump.  Traveler is a Windows box, but ssh on powershell is nearly exactly the same as linux to include key generation.  You will need to add a new public key to authorized_keys.
- dhcp01 should serve a pool of dhcp addresses to the LAN from .100 to .150.
- WKS1 should use dhcp addressing

# Hints
- You do not need to work serially through this assessment, it is the end result that matters. If you are waiting for a reboot on traveler, then start configuring your other servers.
- **Get all communications working BEFORE creating zones and locking down the firewalls.  It's terribly difficult to debug both services and network firewalls at the same time.**
- Make sure to link your firewalls to the appropriate From and To zones.
- Make sure you have the correct netmask on all Linux systems.
- --permanent flag on centos firewall configurations, reload after change.
- Restart any service if you touch a configuration file (network, nginx, rsyslog, etc…).
- Make sure you include the appropriate vsphere label on all deliverables where your name is not obvious in the console.
- Check every VM's network settings to make sure they are on the correct segment.
- Don't forget to look at /var/log/messages to debug firewall issues.
- Do not try to use the default gateway address 10.0.17.2 as your WAN interface IP address as this will cause problems for other students and might be embarrassing.


# IP TABLE

| Machine | Interface | IP |
| ----------- | ----------- | ----------- |
| edge01      | WAN/24      | 10.0.17.119  |
|             | DMZ/29      | 172.16.50.2  |
|             | LAN/24      | 172.16.150.2 |
| nginx       | DMZ/29      | 172.16.50.3  |
| traveler    | WAN/24      | 10.0.17.19   |
| wsk01/dhcp  | LAN/24      | 172.16.150.50|

# FIREWALL
## Interfaces

       set interfaces ethernet eth0 address '10.0.17.119/24'
       set interfaces ethernet eth0 description 'SEC350-WAN'
       set interfaces ethernet eth1 address '172.16.50.2/29'
       set interfaces ethernet eth1 description 'JUDE-DMZ'
       set interfaces ethernet eth2 address '172.16.150.2/24'
       set interfaces ethernet eth2 description 'JUDE-LAN'

## System

       set system host-name 'fw1-jude'
       set system name-server '10.0.17.2'

## Protocol

       set protocols rip interface eth2
       set protocols rip network '172.16.50.0/29'
       set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

## Service

       set service dns forwarding allow-from '172.16.50.0/29'
       set service dns forwarding allow-from '172.16.150.0/24'
       set service dns forwarding allow-from '172.16.200.0/28'
       set service dns forwarding listen-address '172.16.50.2'
       set service dns forwarding listen-address '172.16.150.2'
       set service dns forwarding system
       set service ssh listen-address '172.16.150.2'

## Zone make sure everything can communicate before preceding 

       set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'
       set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'
       set zone-policy zone DMZ interface 'eth1'
       set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'
       set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'
       set zone-policy zone LAN interface 'eth2'
       set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'
       set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'
       set zone-policy zone WAN interface 'eth0'

## Firewall

DMZ-to-LAN

       set firewall name DMZ-to-LAN default-action 'drop'
       set firewall name DMZ-to-LAN enable-default-log
       set firewall name DMZ-to-LAN rule 1 action 'accept'
       set firewall name DMZ-to-LAN rule 1 state established 'enable'
       set firewall name DMZ-to-LAN rule 10 action 'accept'
       set firewall name DMZ-to-LAN rule 10 description 'wazuh agent communications with wazuh server'
       set firewall name DMZ-to-LAN rule 10 destination address '172.16.200.10'
       set firewall name DMZ-to-LAN rule 10 destination port '1514,1515'
       set firewall name DMZ-to-LAN rule 10 protocol 'tcp'

DMZ-to-WAN

       set firewall name DMZ-to-WAN default-action 'drop'
       set firewall name DMZ-to-WAN enable-default-log
       set firewall name DMZ-to-WAN rule 1 action 'accept'
       set firewall name DMZ-to-WAN rule 1 state established 'enable'
       set firewall name DMZ-to-WAN rule 999 action 'accept'
       set firewall name DMZ-to-WAN rule 999 source address '172.16.50.3'

LAN-to-DMZ

       set firewall name LAN-to-DMZ default-action 'drop'
       set firewall name LAN-to-DMZ enable-default-log
       set firewall name LAN-to-DMZ rule 1 action 'accept'
       set firewall name LAN-to-DMZ rule 1 state established 'enable'
       set firewall name LAN-to-DMZ rule 10 action 'accept'
       set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.0/29'
       set firewall name LAN-to-DMZ rule 10 destination port '80'
       set firewall name LAN-to-DMZ rule 10 protocol 'tcp'
       set firewall name LAN-to-DMZ rule 20 action 'accept'
       set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
       set firewall name LAN-to-DMZ rule 20 destination port '22'
       set firewall name LAN-to-DMZ rule 20 protocol 'tcp'
       set firewall name LAN-to-DMZ rule 20 source address '172.16.150.10'

LAN-to-WAN
       set firewall name LAN-to-WAN default-action 'drop'
       set firewall name LAN-to-WAN enable-default-log
       set firewall name LAN-to-WAN rule 1 action 'accept'

WAN-to-DMZ 

       set firewall name WAN-to-DMZ default-action 'drop'
       set firewall name WAN-to-DMZ enable-default-log
       set firewall name WAN-to-DMZ rule 1 action 'accept'
       set firewall name WAN-to-DMZ rule 1 state established 'enable'
       set firewall name WAN-to-DMZ rule 10 action 'accept'
       set firewall name WAN-to-DMZ rule 10 description 'Allow HTTP from WAN to DMZ'
       set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.3'
       set firewall name WAN-to-DMZ rule 10 destination port '80'
       set firewall name WAN-to-DMZ rule 10 protocol 'tcp'
       set firewall name WAN-to-DMZ rule 20 action 'accept'
       set firewall name WAN-to-DMZ rule 20 description 'allow ssh'
       set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.4'
       set firewall name WAN-to-DMZ rule 20 destination port '22'
       set firewall name WAN-to-DMZ rule 20 protocol 'tcp'
       set firewall name WAN-to-LAN default-action 'drop'
       set firewall name WAN-to-LAN enable-default-log
       set firewall name WAN-to-LAN rule 1 action 'accept'
       set firewall name WAN-to-LAN rule 1 state established 'enable'

## NAT if needed

       set nat destination rule 10 description 'HTTP->WEB01'
       set nat destination rule 10 destination port '80'
       set nat destination rule 10 inbound-interface 'eth0'
       set nat destination rule 10 protocol 'tcp'
       set nat destination rule 10 translation address '172.16.50.3'
       set nat destination rule 10 translation port '80'
       set nat destination rule 20 description 'ssh->jump'
       set nat destination rule 20 destination port '22'
       set nat destination rule 20 inbound-interface 'eth0'
       set nat destination rule 20 protocol 'tcp'
       set nat destination rule 20 translation address '172.16.50.4'
       set nat destination rule 20 translation port '22'
       set nat source rule 10 description 'NAT FROM DMZ to WAM'
       set nat source rule 10 outbound-interface 'eth0'
       set nat source rule 10 source address '172.16.50.0/29'
       set nat source rule 10 translation address 'masquerade'
       set nat source rule 20 outbound-interface 'eth0'
       set nat source rule 20 source address '172.16.150.0/24'
       set nat source rule 20 translation address 'masquerade'
       set nat source rule 30 description 'NAT FROM MGMT to WAN'
       set nat source rule 30 outbound-interface 'eth0'
       set nat source rule 30 source address '172.16.200.0/28'
       set nat source rule 30 translation address 'masquerade'

# First
- Type the hostnamectl command : `sudo hostnamectl set-hostname newNameHere`
- Delete the old name and setup new name.
- Next Edit the /etc/hosts file: `sudo nano /etc/hosts`
- Replace any occurrence of the existing computer name with your new hostname.
- Reboot the system to changes take effect: `sudo reboot`
- create admin user
 
       useradd jude
       passwd jude
       usermod -aG sudo/wheel jude

## Nginx Web Server https://github.com/jude-lindale/SEC-350-01/tree/main/assessment_config_files/nginx
- create a hole in the firewall (fw01) so my jump box can connect to the internet:

       set firewall name DMZ-to-WAN rule 999 action accept
       set firewall name DMZ-to-WAN rule 999 source address 172.16.50.3

- configure networking `sudo nano /etc/netplan/00-installer-config.yaml`

-install nginx: 

        sudo apt update
        sudo apt install nginx -y 

- config  html file

        nano /var/www/html/index.nginx-debian.html
                                                                       
        <!DOCTYPE html>
        <html>
        <head>
                <title> Hello, welcome to judes page</title>
        </head>
        <body>
                <h1>Welcome to Judes page!</h1>
                <p>We have been expecting you.</p>
        </body>
        </html>

- edit Nginx config

        sudo nano /etc/nginx/sites-enabled/default

        server {
               listen 80 default_server;
               listen [::]:80 default_server;
               root /var/www/tutorial;
               index index.nginx-debian.hmtl;
               server_name 172.16.50.3;
               location / {
               try_files $uri $uri/ =404;
               }
        }


- Start Nginx:

      systemctl enable nginx
      systemctl start nginx

- Allow internal connection through firewall (fw-mgmt)
- Allow port 80 from LAN to DMZ
  
       set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
       commit

- Access webserver from mgmt01 
- Type in browser: 172.16.50.3

## Ubuntu DHCP Server https://github.com/jude-lindale/SEC-350-01/tree/main/assessment_config_files/dhcp 
https://ubuntu.com/server/docs/network-dhcp
       
- install dhcp
       sudo apt update
       sudo apt install isc-dhcp-server -y 

- config dhcp at `/etc/default/isc-dhcp-server`

       INTERFACESv4="eth4"

- enable dhcp

       sudo systemctl enable isc-dhcp-server

- edit the dhcp service `sudo nano /etc/dhcp/dhcpd.conf`
- Comment out the domain-name options:

       # option domain-name "example.org";
       # option domain-name-servers ns1.example.org ns2.example.org;

- uncomment

       authoritative;

- Uncomment and add a DHCP pool

       subnet 172.16.150.0 netmask 255.255.255.0 {
         range 172.16.150.100 172.16.150.150;
         option routers 172.16.150.2
         option domain-name-servers 172.16.150.2;
         }

- Move the DHCP server to LAN interface and Change netplan file: (/etc/netplan/00-installer-config.yaml)

         network:
           version: 2
           ethernets:
             ens160:
               addresses:
                 - 172.16.150.50/24
               nameservers:
                 addresses: [172.16.150.2]
               routes:
                 - to: default
                   via: 172.16.150.2

- Start the DHCP server 

       sudo systemctl start isc-dhcp-server

## Traveler is a Windows System
### Passwordless SSH (Windows to Linux)

- Create passwordless user on both machines

 Linux

        sudo useradd -mk /etc/skel -s /bin/bash -d /home/jude-ssh jude-ssh
        Sudo -i
        Cd /home/jude-ssh
        Mkdir .ssh

Windows

        $User = Read-Host "Enter username for passwordless local account"
        New-LocalUser -Name $User -NoPassword
        Set-Localuser -Name $User -PasswordNeverExpires:$true

NOTE: To switch to passwordless user: `sudo -u jude-ssh -i`

- Install OpenSSH server/OpenSSH client

Ubuntu

       sudo apt install openssh-server
       sudo systemctl enable sshd

Windows

       Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope CurrentUser
       Add-WindowsCapability -Online -Name OpenSSH.Client*
       Add-WindowsCapability -Online -Name OpenSSH.Server*~~~~0.0.1.0
       Set-Service -Name ssh-agent -StartupType Automatic
       Set-Service -Name sshd -StartupType Automatic
       New-NetFirewallRule -DisplayName 'Open22' -LocalPort 22 -Action Allow -Profile 'Public' -Protocol TCP -Direction Inbound

- As jude-ssh on windows

       ssh-keygen

-Add a passphrase to the key

- Public key needs to be copied to remote device `ssh-copy-id -i ~/.ssh/mykey user@host`
- If above does not work manually copy/paste `scp /home/sshtest/.ssh/id_rsa.pub jude@172.16.150.100:C:\Users\jude\authorized_key`s

- Move the file to ~/.ssh/authorized_keys file

Windows

       C:\ProgramData\ssh\sshd_config 

Ubuntu

       /etc/ssh/sshd_config

- Uncomment the line so it reads `PubkeyAuthentication yes`

- As jude-ssh `ssh -i .ssh/id_rsa jude-ssh@172.16.150.100`

- NOTE: if not working try commands below:

       chown -R $USERNAME:$USERNAME /home/$USERNAME/.ssh
       chmod 700 /home/$USERNAME/.ssh
       chmod 600 /home/$USERNAME/.ssh/authorized_keys

- ssh will work but will still ask for the passphrase for the key. Type the following (on linux)

       eval $(ssh-agent)
       ssh-add ~/.ssh/id_rsa
