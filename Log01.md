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

# Lab 2.1 Standardizing on Time
To change the time and date we do the following:
1. check the current time and data formate by running

this will show the time and date formate of syslogs

       logger -t test time10nlog01
       sudo cat /var/log/messages | grep ttime10nlog01

1. To change the formate of the time and date of the syslog edit and comment out the following:

       vi /etc/rsyslog.conf

![2023-01-23 14_14_38-VMware Horizon](https://user-images.githubusercontent.com/70959569/214129128-a5f8f28a-1ec1-468d-a155-47e31d80c979.png)

1. Then restart rsyslog
  
         sudo systemctl restart rsyslog

1. Test to see if it worked

![2023-01-23 14_20_12-Lindale_Lab 2 1 Standardizing on Time - Google Docs](https://user-images.githubusercontent.com/70959569/214130230-d36ea07e-3ebe-4dc2-ab06-9378dc01f0bf.png)

# Lab 2.2 - Syslog Organization on log01
## Log Organization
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



