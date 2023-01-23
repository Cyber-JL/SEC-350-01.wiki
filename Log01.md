# Lab 1.1 Routing and DMZ
1. First is to make sure that web01 is set to the right network adapter in this case it should be SEC350-01-DMZ-jude.lindale
2. like the other machines web01 will need it IP address and hostname changed which can be done via `nmtui`, as well as a new sudo user and to change the passwords for root:

![2023-01-16 14_47_40-VMware Horizon](https://user-images.githubusercontent.com/70959569/212755748-70f0c802-5666-49c9-a877-36b0b24d0405.png)

![2023-01-16 14_48_01-VMware Horizon](https://user-images.githubusercontent.com/70959569/212755755-723ac4e2-71ce-4a30-8e81-f7f3666874d4.png)

## RSYSLog
1. Install rsyslog by running the following command:

       sudo yum install rsyslog -y

2. Allow port 514/UDP and 514/TCP throught the firewall: 

       firewall-cmd --permanent --add-port 514/tcp
       firewall-cmd --permanent --add-port 514/tcp
       firewall-cmd --reload

3. Then edit rsyslog.conf to receive syslog messages via the specifed ports:

        vi /etc/rsyslog.conf

![2023-01-16 15_06_39-VMware Horizon](https://user-images.githubusercontent.com/70959569/212758176-c723a5c0-7aae-438b-9977-b8511402ac51.png)

4. Then check if rsyslog is listening:

       netstat -tupan | grep 514

![2023-01-16 15_08_03-VMware Horizon](https://user-images.githubusercontent.com/70959569/212758329-906ff216-d1df-46b7-8e51-d820c564f0ad.png)