# [Pre installation firewall commands](https://github.com/jude-lindale/SEC-350-01-Enterprise-and-Network-Security-Controls/wiki/3.1-Segmentation-1#rip-on-fw1-and-fw-mgmt)

## Installation

       curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a

- Login to wazuh server via mgmt01 https://172.16.200.10

## Wazuh/OSSEC Agent on web01
- Find the groups screen in Wazuh, create a new group called linux
- Find the agents screen in Wazuh, Deploy a new agent with the following configuration.
   - Redhat/CentoS
   - CentOS 6 or higher
   - x86_64
   - 172.16.200.10
   - linux
   - Run this command on your web01 server


          sudo WAZUH_MANAGER='localhost' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum5/x86_64/wazuh-agent-4.3.10-1.el5.x86_64.rpm


   - Start the Wazuh agent on web01

         sudo systemctl daemon-reload
         sudo systemctl enable wazuh-agent
         sudo systemctl start wazuh-agent


## Directory Structure
- Centralized configuration

- server 

       /var/ossec
               ├── /active-response
               ├── /agentless
               ├── /api
               ├── /backup
               ├── /bin
               ├── /etc
               ├── /framework
               ├── /integrations
               ├── /lib
               ├── /logs
               ├── /queue
               ├── /ruleset
               ├── /stats
               ├── /tmp
               ├── /var
               └── /wodles

[[/active-response]]
[[/agentless]]
[[/api]]
[[/backup]]
[[/bin]]
[[/etc]]
[[/framework]]
[[/integrations]]
[[/lib]]
[[/logs]]
[[/queue]]
[[/ruleset]]
[[/stats]]
[[/tmp]]
[[/var]]
[[/wodles]]

       

