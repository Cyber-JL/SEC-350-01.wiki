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

## Nginx Web Server
- create a hole in the firewall (fw01) so my jump box can connect to the internet:

       set firewall name DMZ-to-WAN rule 99 action accept
       set firewall name DMZ-to-WAN rule 99 source address 172.16.50.4

-install nginx:

        sudo apt update
        sudo apt install nginx

- config  html file

        nano /var/www/html/index.html

       <html>
           <head>
               <title>Welcome to your_domain!</title>
           </head>
           <body>
               <h1>Success!  The your_domain server block is working!</h1>
           </body>
       </html>


## Ubuntu DHCP Server
https://ubuntu.com/server/docs/network-dhcp
       
- install dhcp

       sudo apt install isc-dhcp-server

- config dhcp at `/etc/dhcp/dhcp.conf`

# minimal sample /etc/dhcp/dhcpd.conf

       default-lease-time 600;
       max-lease-time 7200;
    
       subnet 192.168.1.0 netmask 255.255.255.0 {
        range 192.168.1.150 192.168.1.200;
        option routers 192.168.1.254;
        option domain-name-servers 192.168.1.1, 192.168.1.2;
        option domain-name "mydomain.example";
       }

- may need to edit `/etc/default/isc-dhcp-server`

       INTERFACESv4="eth4"

- then run:

       sudo systemctl restart isc-dhcp-server.service

## Traveler is a Windows System