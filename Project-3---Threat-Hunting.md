# SEC350 - Project 3 - Threat Hunting
In this last project, you are going to investigate a threat actor and dive deeply into their typical [TTPs](https://csrc.nist.gov/glossary/term/Tactics_Techniques_and_Procedures).  [Mitre ATT&CK](https://attack.mitre.org/groups/) is a good place to start but not all groups are represented there.  Here's an example of a threat actor ([Vice Society - DEV0832](https://www.microsoft.com/en-us/security/blog/2022/10/25/dev-0832-vice-society-opportunistic-ransomware-campaigns-impacting-us-education-sector/)) who is of particular concern to the education sector that is tracked by Microsoft but not yet by Mitre:  

Your job is to develop the telemetry, searches, queries that will allow you to confirm or deny the presence of this threat actor and find those indicators of compromise (IoC) associated with your threat actor.  In this exercise you will wear two hats.  The first should be the analyst that models attacker behavior such as the use of VHDs or ISO files in the course of phishing attacks and the other hat is the cyber security engineer who is developing the detection controls necessary to flag this activity.

This project is open ended in that you can choose to augment your existing wazuh based infrastructure with new tools and feeds such as Sysmon, Snort, Zeek or you can deploy entirely new services such as fleetdm/osquery, Velociraptor and many others.  You are also free to develop this project in your current virtual environment, on VMWare workstation or in the cloud.  You can use Wazuh or any other SIEM related technology.

Investigate a threat actor's TTPs.  For instance, Vice Society uses powershell living off the land techniques, creates hidden shares, and uses a particular file extension when encrypting files.  Mimic this behavior using bening executables and see if you can flag this activity.

You may team with up to one other student on this project and it is expected that project teams will work independently of one another.  A natural division of labor would be for one student to model attacker behavior and the other to develop the means to detect it.

![image](https://user-images.githubusercontent.com/70959569/230926961-cb9eccf3-b39a-401d-acea-cff316322fae.png)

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

## Required Infrastructure: 
- kali and use machines that are already in place

## Wazuh info source:
- https://documentation.wazuh.com/current/user-manual/index.html 
- https://documentation.wazuh.com/current/proof-of-concept-guide/detect-malware-yara-integration.html 
- https://documentation.wazuh.com/current/proof-of-concept-guide/block-malicious-actor-ip-reputation.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/poc-file-integrity-monitoring.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/monitoring-docker.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/detect-unauthorized-processes-netcat.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/integrate-network-ids-suricata.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/detect-web-attack-sql-injection.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/poc-detect-trojan.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/detect-remove-malware-virustotal.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/poc-vulnerability-detection.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/poc-detect-hidden-process.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/audit-commands-run-by-user.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/detect-web-attack-shellshock.html 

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

## Agents
- deploy yara rule integration onto wazuh agents
https://documentation.wazuh.com/current/proof-of-concept-guide/detect-malware-yara-integration.html 