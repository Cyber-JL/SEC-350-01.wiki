# SEC350 - Project 3 - Threat Hunting
## Project Description
In this last project, you are going to investigate a threat actor and dive deeply into their typical [TTPs](https://csrc.nist.gov/glossary/term/Tactics_Techniques_and_Procedures).  [Mitre ATT&CK](https://attack.mitre.org/groups/) is a good place to start but not all groups are represented there.  Here's an example of a threat actor ([Vice Society - DEV0832](https://www.microsoft.com/en-us/security/blog/2022/10/25/dev-0832-vice-society-opportunistic-ransomware-campaigns-impacting-us-education-sector/)) who is of particular concern to the education sector that is tracked by Microsoft but not yet by Mitre:  

Your job is to develop the telemetry, searches, queries that will allow you to confirm or deny the presence of this threat actor and find those indicators of compromise (IoC) associated with your threat actor.  In this exercise you will wear two hats.  The first should be the analyst that models attacker behavior such as the use of VHDs or ISO files in the course of phishing attacks and the other hat is the cyber security engineer who is developing the detection controls necessary to flag this activity.

This project is open ended in that you can choose to augment your existing wazuh based infrastructure with new tools and feeds such as Sysmon, Snort, Zeek or you can deploy entirely new services such as fleetdm/osquery, Velociraptor and many others.  You are also free to develop this project in your current virtual environment, on VMWare workstation or in the cloud.  You can use Wazuh or any other SIEM related technology.

Investigate a threat actor's TTPs.  For instance, Vice Society uses powershell living off the land techniques, creates hidden shares, and uses a particular file extension when encrypting files.  Mimic this behavior using bening executables and see if you can flag this activity.

You may team with up to one other student on this project and it is expected that project teams will work independently of one another.  A natural division of labor would be for one student to model attacker behavior and the other to develop the means to detect it.

- A note on grading, I drop the worst grade in labs and assignments and will drop the worst of the grades for Project 1 and 2.   This final project is not dropped, so please do apply yourselves.  You will need all three weeks to do it right.

## Deliverable 1 - A video demonstration where you 
- Introduce your threat actor and the specific TTPs you are looking for.  Who are they and what is their attribution and motivation.  Provide an overview of a specific incident attributed to this attacker. (5 Points)
- Create the conditions that generate the telemetry that are associated with at least three of your TTPs.  This could be logs, active processes, strange use of powershell, files, callouts to specific IPs or DNS ,hashes etc…(5 points)
- Use your chosen detection tools to identify the host, process, file or activity that flags activity by your chosen threat actor.  Dashboards in wazuh or your selected SIEM are encouraged, alternatively, canned queries with your conditions are fine too.
- Your demonstration should briefly cover the documentation you've written that documents any client modifications (example, enabling powershell logging), agent deployment and configuration, server monitoring configuration. (4 points)
- Lastly, If you were on a team, discuss who did what and any difficulties encountered in the project.(1 point)

## Notes:
- Rehearse and organize. 
- Record at High resolution
- If teamed up, make sure both team members have a voice

## Required Infrastructure: 
- kali and attack network

![image](https://user-images.githubusercontent.com/70959569/233458056-cf4fc6d1-6f33-40de-a95e-cfa47d259e42.png)

## Threat Actor: APT43 
### TTPs
- Initial Access
   - T1566 Phishing: achieved through manipulation of nginx site

- Resource Development
   - T1584 Compromise Infrastructure: achieved through manipulation of nginx site

- Execution
   - T1059 Command and Scripting Interpreter
   - T1059.001 PowerShell
   - T1059.003 Windows Command Shell
   - T1204.002 Malicious File

- Command and Control
   - T1105 Ingress Tool Transfer: done through kali box
  
## Tools to achieve attack
- metasploit
- mimikatz
- Remote Access Trojan (RAT)

## Prep



## Attack simulation
### Enumeration

![image](https://user-images.githubusercontent.com/70959569/234084702-147402af-f1ca-44fd-80f3-120c40018ca5.png)
![image](https://user-images.githubusercontent.com/70959569/234084735-d35f356a-273c-41dc-847e-72dba5c01dc0.png)

### Backdoor
![image](https://user-images.githubusercontent.com/70959569/234121786-1cea600f-d1c7-4246-95e1-e51ab492780e.png)
![image](https://user-images.githubusercontent.com/70959569/234121828-ea21b66c-53e9-430b-acf4-48dc67988d8b.png)
![image](https://user-images.githubusercontent.com/70959569/234121879-54eb91a7-74cc-46c2-8740-dbf47f2e4972.png)
![image](https://user-images.githubusercontent.com/70959569/234121897-1cf8f19c-3fba-4e1b-8acf-3f041db19af1.png)
![image](https://user-images.githubusercontent.com/70959569/234121939-bf99b1d4-22f5-42fa-bc32-0827e20a7020.png)

# Sources
## Threat Actor: APT43 
- https://mandiant.widen.net/s/zvmfw5fnjs/apt43-report 
- https://attack.mitre.org/groups/G0094/ 
- https://blog.alyac.co.kr/2234 
- https://www.cybereason.com/blog/research/back-to-the-future-inside-the-kimsuky-kgh-spyware-suite
- https://www.malwarebytes.com/blog/threat-intelligence/2021/06/kimsuky-apt-continues-to-target-south-korean-government-using-appleseed-backdoor
- https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-301a
- https://www.netscout.com/blog/asert/stolen-pencil-campaign-targets-academia
- https://global.ahnlab.com/global/upload/download/techreport/[Analysis_Report]Operation%20Kabar%20Cobra.pdf 
- https://blog.talosintelligence.com/kimsuky-abuses-blogs-delivers-malware/
- https://www.virusbulletin.com/virusbulletin/2020/03/vb2019-paper-kimsuky-group-tracking-king-spearphishing/
- https://securelist.com/the-kimsuky-operation-a-north-korean-apt/57915/
- https://www.kali.org/tools/mimikatz/
- https://www.liquidweb.com/kb/how-to-install-and-use-mimikatz/

## Wazuh info source:
- https://documentation.wazuh.com/current/user-manual/index.html 
- https://wazuh.com/blog/how-to-integrate-yara-with-wazuh/
- https://documentation.wazuh.com/current/user-manual/capabilities/malware-detection/fim-yara.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/detect-malware-yara-integration.html
- https://github.com/Yara-Rules/rules
- https://github.com/Yara-Rules/rules/tree/master/exploit_kits
- https://github.com/Yara-Rules/rules/tree/master/malware 
- https://github.com/Yara-Rules/rules/blob/master/malware/MALW_BackdoorSSH.yar
- https://github.com/Yara-Rules/rules/blob/master/malware/MALW_Lateral_Movement.yar
- https://github.com/Yara-Rules/rules/blob/master/malware/RAT_Gh0st.yar
- https://github.com/Yara-Rules/rules/blob/master/malware/MALW_Miscelanea.yar
- https://github.com/Yara-Rules/rules/blob/master/malware/MALW_kirbi_mimikatz.yar
- https://github.com/Neo23x0/yarGen
- https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/how-to-collect-wlogs.html
- https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/fim-configuration.html
- https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/fim-configuration.html#configuring-reporting-new-files
- https://documentation.wazuh.com/current/user-manual/capabilities/malware-detection/index.html
- https://documentation.wazuh.com/current/user-manual/capabilities/system-calls-monitoring/audit-configuration.html
- https://documentation.wazuh.com/current/user-manual/capabilities/command-monitoring/command-configuration.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/audit-commands-run-by-user.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/poc-detect-trojan.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/poc-detect-trojan.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/integrate-network-ids-suricata.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/detect-unauthorized-processes-netcat.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/poc-file-integrity-monitoring.html
- https://documentation.wazuh.com/current/user-manual/ruleset/index.html
- https://github.com/wazuh/wazuh/tree/4.4/ruleset


## payloads
- https://github.com/gentilkiwi/mimikatz/releases
   - https://book.hacktricks.xyz/windows-hardening/stealing-credentials
   - https://cheats.philkeeble.com/active-directory/mimikatz
- https://github.com/g0tmi1k/msfpc/tree/8007ef2142e43dc5e97edf84f40ac012f94a3e8f
- https://github.com/quasar/Quasar 
- https://github.com/GiacomoLaw/Keylogger
- https://github.com/UBoat-Botnet/UBoat

## DHCP server changes
- https://phoenixnap.com/kb/how-to-install-a-gui-on-ubuntu
- https://itsfoss.com/install-xfce-desktop-xubuntu/
- https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/networking_guide/sec-configuring_a_multihomed_dhcp_server
- https://ubuntu.com/server/docs/network-dhcp
- https://help.ubuntu.com/community/isc-dhcp-server?_ga=2.44141857.406777474.1682005490-1166046634.1677778999
- https://ubuntu.com/server/docs/network-dhcp
- https://askubuntu.com/questions/601882/how-to-setup-multi-dhcp-server
- https://askubuntu.com/questions/601882/how-to-setup-multi-dhcp-server
- https://unix.stackexchange.com/questions/33376/debian-dhcpd-no-subnet-declaration-for-eth0