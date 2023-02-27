# Demo Video
https://watch.screencastify.com/v/nAuA1ScBVKWGTzjgTUNq

# Installation
- To install Osquer on CentOS 7 run the following:

       curl -L https://pkg.osquery.io/rpm/GPG | tee /etc/pki/rpm-gpg/RPM-GPG-KEY-osquery
       sudo yum install yum-utils
       yum-config-manager --add-repo https://pkg.osquery.io/rpm/osquery-s3-rpm.repo
       yum-config-manager --enable osquery-s3-rpm-repo
       yum install osquery

# Configuration
- To get a base configuration for OSquery run the following:

       cp /opt/osquery/share/osquery/osquery.example.conf /etc/osquery/osquery.conf

# **NOTE DO NOT DO THIS:** The official documentation then says to run:


       systemctl enable osqueryd
       systemctl start osqueryd
- if you do that is ok run the following to remove OSquery as a service:

       systemctl stop osqueryd.service
       systemctl disable osqueryd.service
       rm /etc/systemd/system/osqueryd.service #most likely will have no files
       rm /usr/lib/systemd/system/osqueryd.service
       systemctl daemon-reload
       systemctl reset-failed

# Intigration
- to integrate OSquery to Wazuh follow these steps:
1. On the Wazuh dashboard Go to Wazuh --> Settings --> Modules and enable OSquery. Tt will appear under Threat Detection and Respone enable Osquery:

![2023-02-27 11_26_40-Window](https://user-images.githubusercontent.com/70959569/221621639-547c1311-6624-447c-b652-f327cb3cc138.png)
![2023-02-27 11_28_10-Window](https://user-images.githubusercontent.com/70959569/221621884-9ba1ccbf-c3c6-4fa9-a144-469da2887263.png)

1. Then still in the dashboard go to wazuh --> Managment --> Groups and select the group containing the Wazuh agent with OSquery installed on it.

![2023-02-27 11_31_05-Window](https://user-images.githubusercontent.com/70959569/221622557-a0525b0e-bf90-4a05-844f-c3e6c0d1c365.png)

1. When in the group choose Files --> agent.conf and click on the pencil on the right

![2023-02-27 11_32_45-Window](https://user-images.githubusercontent.com/70959569/221623050-64a2fc92-330c-4366-9ab5-9d80e8fe24b4.png)

1. add the following to the agent.conf file and hit save

![2023-02-27 11_33_53-Window](https://user-images.githubusercontent.com/70959569/221623285-be187c55-aeab-4486-a52f-b791138e48ab.png)

1. Once the above has been added, go to the wazuh agent and run the following:

       systemctl daemon-reload
       systemctl restart wazuh-agent

# Sources
- https://osquery.readthedocs.io/en/stable/ 
- https://engineering.fb.com/2014/10/29/security/introducing-osquery/
- https://www.redhat.com/sysadmin/osquery-system-data
- https://orbital.amp.cisco.com/help/what-is-osquery/
- https://www.uptycs.com/blog/osquery-what-it-is-how-it-works-and-how-to-use-it 
- https://documentation.wazuh.com/current/user-manual/capabilities/osquery.html#configuration
- https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/wodle-osquery.html
- https://osquery.readthedocs.io/en/stable/deployment/configuration/#events
- https://osquery.readthedocs.io/en/stable/development/pubsub-framework/
- https://github.com/osquery/osquery/tree/master/packs
- https://hackertarget.com/osquery-linux-tutorial/
- https://github.com/palantir/osquery-configuration/tree/master/Classic/Servers/Linux 
