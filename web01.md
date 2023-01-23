# Lab 1.1 Routing and DMZ
1. First is to make sure that web01 is set to the right network adapter in this case it should be SEC350-01-DMZ-jude.lindale
2. like the other machines web01 will need it IP address and hostname changed which can be done via `nmtui`, as well as a new sudo user and to change the passwords for champuser and root:

![2023-01-16 14_44_26-VMware Horizon](https://user-images.githubusercontent.com/70959569/212755334-69260b2f-ae45-46a3-b429-8ac5f8682001.png)

![2023-01-16 14_44_50-VMware Horizon](https://user-images.githubusercontent.com/70959569/212755368-35738d4e-8ea7-41d4-9b99-5e63582b8bf7.png)

### Configuring httpd on web01 & Configuring firewall on web01
1. First is to install httpd using the following command:

       sudo yum install httpd -y

2. Once installed enable and start httpd:

        sudo systemctl enable httpd
        sudo systemctl start httpd

3. Then allow port 80/tcp and 443/tcp or services http and https throught the firewall or just do all for good measure:

       firewall-cmd --permanent --add-port 80/tcp
       firewall-cmd --permanent --add-port 445/tcp
       firewall-cmd --permanent --add-service http
       firewall-cmd --permanent --add-service https
       firewall-cmd --reload
