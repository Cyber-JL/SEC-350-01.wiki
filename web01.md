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
## RSYSLog
1. On web01 install rsyslog:

       sudo yum install rsyslog -y

2. Then create the following file: /etc/rsyslog.d/sec350.conf:

       vi /etc/rsyslog.d/sec350.conf

![2023-01-16 15_10_37-VMware Horizon](https://user-images.githubusercontent.com/70959569/212758627-5fcc1ae9-aa83-4c47-9a6e-cc5c65df9334.png)


       NOTE:
       the line in sec350.conf means:
       user=syslog facility
       notice=syslog priority
       @=UDP, @@ means TCP, so we are only going to send UDP
       172.16.50.5=Remote Syslog Server


### Test rsyslog messaging from web01 to log01
1. on log01 run the following command:

       tail -f /var/log/messages

2. From web01, after restarting rsyslog, run the command:

        logger -t test TESTFROMWEB01TOLOG01

### rw01->SSH->web01->SSH->log01
1. lastly on rw01 in a terminal ssh to web01

        ssh jude@172.16.60.3

2. one sshed into web01 ssh into log01 from there

        ssh jude@172.16.60.5    
