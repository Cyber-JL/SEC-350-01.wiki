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

# IP TABLE

| Machine | Interface | IP |
| ----------- | ----------- | ----------- |
| edge01      | WAN/24      | 10.0.17.119  |
|             | DMZ/29      | 172.16.50.2  |
|             | LAN/24      | 172.16.150.2 |
| nginx       | DMZ/29      | 172.16.50.3  |
| traveler    | WAN/24      | 10.0.17.19   |
| wsk01/dhcp  | LAN/24      | 172.16.150.50|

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
       set firewall name DMZ-to-WAN rule 99 source address 172.16.50.3

-install nginx:

        sudo apt update
        sudo apt install nginx -y 

- config  html file

        nano /var/www/html/index.nginx-debian.html

       <html>
           <head>
               <title>Welcome to your_domain!</title>
           </head>
           <body>
               <h1>Success!  The your_domain server block is working!</h1>
           </body>
       </html>

- Start Nginx:

      systemctl enable nginx
      systemctl start nginx
- Allow internal connection through firewall (fw-mgmt)
- Allow port 80 from LAN to DMZ
  
       set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
       commit

- Access webserver from mgmt01 
- Type in browser: 172.16.50.3

## Ubuntu DHCP Server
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

NOTE: To switch to passwordless user: `sudo -u sshtest -i`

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