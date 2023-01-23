# RW01 (Ubuntu)
To change the time and date we do the following:
1. check the current time and data formate by running

this will how the time and date formate of the machine
       
       date

this will show the time and date formate of syslogs

       logger -t test whattimeisit 
       sudo cat /var/log/syslog | grep whattimneisit

1. To change the formate of the time and date of the syslog edit and comment out the following:

       vi /etc/rsyslog.conf

![2023-01-23 14_07_11-VMware Horizon](https://user-images.githubusercontent.com/70959569/214127828-ff6f358d-82d3-4615-9cbd-f35815617863.png)

1. Then restart rsyslog
  
         sudo systemctl restart rsyslog

1. Test to see if it worked

![2023-01-23 14_10_57-Lindale_Lab 2 1 Standardizing on Time - Google Docs](https://user-images.githubusercontent.com/70959569/214128434-784bdf9c-d7c0-4450-bae4-6adf8e8d109a.png)

# WEB01 (CentOS 7)
To change the time and date we do the following:
1. check the current time and data formate by running

this will show the time and date formate of syslogs

       logger -t test timel0nweb02
       sudo cat /var/log/messages | grep timel0nweb02

1. To change the formate of the time and date of the syslog edit and comment out the following:

       vi /etc/rsyslog.conf

![2023-01-23 14_22_10-VMware Horizon](https://user-images.githubusercontent.com/70959569/214130626-b493c0ec-37af-42d8-9b3d-cfbccc8c3335.png)


1. Then restart rsyslog
  
         sudo systemctl restart rsyslog

1. Test to see if it worked

![2023-01-23 14_16_56-Lindale_Lab 2 1 Standardizing on Time - Google Docs](https://user-images.githubusercontent.com/70959569/214129695-6d30a479-1446-4112-90ea-54a58b455ba3.png)

# Log01 (CentOS 7)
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
