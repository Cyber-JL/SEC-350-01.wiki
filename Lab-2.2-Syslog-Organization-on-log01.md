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