# SEC350 - Project 3 - Threat Hunting
## Project Description
In this last project, you are going to investigate a threat actor and dive deeply into their typical [TTPs](https://csrc.nist.gov/glossary/term/Tactics_Techniques_and_Procedures).  [Mitre ATT&CK](https://attack.mitre.org/groups/) is a good place to start but not all groups are represented there.  Here's an example of a threat actor ([Vice Society - DEV0832](https://www.microsoft.com/en-us/security/blog/2022/10/25/dev-0832-vice-society-opportunistic-ransomware-campaigns-impacting-us-education-sector/)) who is of particular concern to the education sector that is tracked by Microsoft but not yet by Mitre:  

Your job is to develop the telemetry, searches, queries that will allow you to confirm or deny the presence of this threat actor and find those indicators of compromise (IoC) associated with your threat actor.  In this exercise you will wear two hats.  The first should be the analyst that models attacker behavior such as the use of VHDs or ISO files in the course of phishing attacks and the other hat is the cyber security engineer who is developing the detection controls necessary to flag this activity.

This project is open ended in that you can choose to augment your existing wazuh based infrastructure with new tools and feeds such as Sysmon, Snort, Zeek or you can deploy entirely new services such as fleetdm/osquery, Velociraptor and many others.  You are also free to develop this project in your current virtual environment, on VMWare workstation or in the cloud.  You can use Wazuh or any other SIEM related technology.

Investigate a threat actor's TTPs.  For instance, Vice Society uses powershell living off the land techniques, creates hidden shares, and uses a particular file extension when encrypting files.  Mimic this behavior using bening executables and see if you can flag this activity.


## Deliverable 1 - A video demonstration where you 
- Create the conditions that generate the telemetry that are associated with at least three of your TTPs.  This could be logs, active processes, strange use of powershell, files, callouts to specific IPs or DNS ,hashes etc…(5 points)
- Use your chosen detection tools to identify the host, process, file or activity that flags activity by your chosen threat actor.  Dashboards in wazuh or your selected SIEM are encouraged, alternatively, canned queries with your conditions are fine too.
- Your demonstration should briefly cover the documentation you've written that documents any client modifications (example, enabling powershell logging), agent deployment and configuration, server monitoring configuration. (4 points)

# Introduction
APT43, also known as Kimsuky, is a well-known and large threat actor group that is state-backed by North Korea. The group's technical capabilities are sophisticated using very aggressive social engineering tactics. APT43 has had a large focus on South Korean and U.S. government organizations, academics, and think tanks that focus on geopolitical issues within Korea as well as foreign policy and nuclear security issues. 

The group specializes in espionage and cybercrime with the goal of collecting strategic intelligence. The group uses credential harvesting, social engineering, the use of spoofed domains and email addresses, and Domains masquerading as legitimate sites, as well as deploying malware. In 2018 APT43 used compromised sites as part of network infrastructure to deliver both PASSMARK and LATEOP malware, in 2021 APT43 conducted a credential harvesting campaign against religious groups, universities, and non-governmental organizations. 

In 2022 the threat actor has observed harvesting credentials targeting academics, journalists, politicians, bloggers, and other private sector individuals. APT43, in the height of COVID-19, employed malware that had been used by Lazarus. The group also uses tools that are publicly available including Invoke-Mimikatz, METASPLOIT, and QUASARRAT which are the main focus of the simulated attack.

# Required Infrastructure: 
- kali and attack network

![image](https://user-images.githubusercontent.com/70959569/233458056-cf4fc6d1-6f33-40de-a95e-cfa47d259e42.png)

# Threat Actor: APT43 
## TTPs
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

# Prep
## Yara Rule Integration
### Wazuh Manager
1. In the `/var/ossec/etc/decoders/local_decoder.xml` file add the following custom decoders:

       # This extracts information from the YARA scan results
       <decoder name="yara_decoder">
         <prematch>wazuh-yara:</prematch>
       </decoder>

       <decoder name="yara_decoder1">
         <parent>yara_decoder</parent>
         <regex>wazuh-yara: (\S+) - Scan result: (\S+) (\S+)</regex>
         <order>log_type, yara_rule, yara_scanned_file</order>
       </decoder>
1. In the `/var/ossec/etc/rules/local_rules.xml` add the following custom rules:
       
       # FOR LINUX
       <group name="syscheck,">
         <rule id="100300" level="7">
           <if_sid>550</if_sid>
           <field name="file">/root/</field>
           <description>File modified in /root directory.</description>
         </rule>
         <rule id="100301" level="7">
           <if_sid>554</if_sid>
          <field name="file">/root/</field>
           <description>File added to /root directory.</description>
         </rule>
       </group>

       <group name="yara,">
         <rule id="108000" level="0">
           <decoded_as>yara_decoder</decoded_as>
           <description>Yara grouping rule</description>
         </rule>
         <rule id="108001" level="12">
           <if_sid>108000</if_sid>
           <match>wazuh-yara: INFO - Scan result: </match>
           <description>File "$(yara_scanned_file)" is a positive match. Yara rule: $(yara_rule)</description>
         </rule>

       # FOR WINDOWS Replace <USER_NAME> with the username of the endpoint. 
         <group name="syscheck,">
           <rule id="100303" level="7">
             <if_sid>550</if_sid>
             <field name="file">C:\\Users\\<USER_NAME>\\Downloads</field>
             <description>File modified in C:\Users\<USER_NAME>\Downloads directory.</description>
           </rule>
           <rule id="100304" level="7">
             <if_sid>554</if_sid>
             <field name="file">C:\\Users\\<USER_NAME>\\Downloads</field>
             <description>File added to C:\Users\<USER_NAME>\Downloads  directory.</description>
           </rule>
         </group>

         <group name="yara,">
           <rule id="108000" level="0">
             <decoded_as>yara_decoder</decoded_as>
             <description>Yara grouping rule</description>
           </rule>

           <rule id="108001" level="12">
             <if_sid>108000</if_sid>
             <match>wazuh-yara: INFO - Scan result: </match>
             <description>File "$(yara_scanned_file)" is a positive match. Yara rule: $(yara_rule)</description>
           </rule>
         </group>

1. Edit the `/var/ossec/etc/ossec.conf` and Configure the execution of the YARA script when files are added or modified to a monitored directory by adding the following:
 
       # FOR LINUX
       <ossec_config>
         <command>
           <name>yara_linux</name>
           <executable>yara.sh</executable>
           <extra_args>-yara_path /usr/local/bin -yara_rules /tmp/yara/rules/yara_rules.yar</extra_args>
           <timeout_allowed>no</timeout_allowed>
         </command>

         <active-response>
           <command>yara_linux</command>
           <location>local</location>
           <rules_id>100300,100301</rules_id>
         </active-response>
       </ossec_config>
       
       # FOR WINDOWS
       <ossec_config>
         <command>
           <name>yara_windows</name>
           <executable>yara.bat</executable>
           <timeout_allowed>no</timeout_allowed>
         </command>

         <active-response>
           <command>yara_windows</command>
           <location>local</location>
           <rules_id>100303,100304</rules_id>
         </active-response>
       </ossec_config>

1. Restart the Wazuh manager to apply the configuration changes:

       sudo systemctl restart wazuh-manager

1. Download the malware samples to the /root/ directory of the monitored endpoint to test the rules:

       sudo curl https://wazuh-demo.s3-us-west-1.amazonaws.com/mirai --output /root/mirai
       sudo curl https://wazuh-demo.s3-us-west-1.amazonaws.com/xbash --output /root/Xbash

### Wazuh Agents
1. Download, compile, and install YARA:

       sudo apt update
       sudo apt install -y make gcc autoconf libtool libssl-dev pkg-config
       sudo curl -LO https://github.com/VirusTotal/yara/archive/v4.2.3.tar.gz
       sudo tar -xvzf v4.2.3.tar.gz -C /usr/local/bin/ && rm -f v4.2.3.tar.gz
       cd /usr/local/bin/yara-4.2.3/
       sudo ./bootstrap.sh && sudo ./configure && sudo make && sudo make install && sudo make check

1. Download YARA detection rules:

       sudo mkdir -p /tmp/yara/rules
       sudo curl 'https://valhalla.nextron-systems.com/api/v1/get' \
       -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8' \
       -H 'Accept-Language: en-US,en;q=0.5' \
       --compressed \
       -H 'Referer: https://valhalla.nextron-systems.com/' \
       -H 'Content-Type: application/x-www-form-urlencoded' \
       -H 'DNT: 1' -H 'Connection: keep-alive' -H 'Upgrade-Insecure-Requests: 1' \
       --data 'demo=demo&apikey=1111111111111111111111111111111111111111111111 111111111111111111&format=text' \
       -o /tmp/yara/rules/yara_rules.yar

1. Create a /var/ossec/active-response/bin/yara.sh file and add the content below. This is the active response script that executes YARA scans when FIM detects changes in the monitored directory:

       #!/bin/bash
       # Wazuh - Yara active response
       # Copyright (C) 2015-2022, Wazuh Inc.
       #
       # This program is free software; you can redistribute it
       # and/or modify it under the terms of the GNU General Public
       # License (version 2) as published by the FSF - Free Software
       # Foundation.


       #------------------------- Gather parameters -------------------------#

       # Extra arguments
       read INPUT_JSON
       YARA_PATH=$(echo $INPUT_JSON | jq -r .parameters.extra_args[1])
       YARA_RULES=$(echo $INPUT_JSON | jq -r .parameters.extra_args[3])
       FILENAME=$(echo $INPUT_JSON | jq -r .parameters.alert.syscheck.path)

       # Set LOG_FILE path
       LOG_FILE="logs/active-responses.log"

       size=0
       actual_size=$(stat -c %s ${FILENAME})
       while [ ${size} -ne ${actual_size} ]; do
           sleep 1
           size=${actual_size}
           actual_size=$(stat -c %s ${FILENAME})
       done

       #----------------------- Analyze parameters -----------------------#

       if [[ ! $YARA_PATH ]] || [[ ! $YARA_RULES ]]
       then
           echo "wazuh-yara: ERROR - Yara active response error. Yara path and rules parameters are mandatory." >>               ${LOG_FILE}
           exit 1
       fi

       #------------------------- Main workflow --------------------------#

       # Execute Yara scan on the specified filename
       yara_output="$("${YARA_PATH}"/yara -w -r "$YARA_RULES" "$FILENAME")"

       if [[ $yara_output != "" ]]
       then
           # Iterate every detected rule and append it to the LOG_FILE
           while read -r line; do
               echo "wazuh-yara: INFO - Scan result: $line" >> ${LOG_FILE}
           done <<< "$yara_output"
       fi

       exit 0;

1. Change the script ownership and permissions with the following commands:

       sudo chmod 750 /var/ossec/active-response/bin/yara.sh
       sudo chown root:wazuh /var/ossec/active-response/bin/yara.sh

1. Install the jq utility to process the JSON data from the FIM alerts:

       sudo apt install -y jq

1. Add the following within the `<syscheck>` block of the Wazuh agent `/var/ossec/etc/ossec.conf` configuration file to monitor the `/root/` directory:

      <directories realtime="yes">/root/</directories>

1. Restart the Wazuh agent to apply the configuration changes:

      sudo systemctl restart wazuh-agent

### Windows Agent
1. Download Python executable installer the [official Python website](https://www.python.org/downloads/windows/).
1. Run the Python installer once downloaded and make sure to check the following boxes:

       `Install launcher for all users`
       `Add Python 3.X to PATH.` This places the interpreter in the execution path.

1. Download and install the latest [Visual C++ Redistributable package](https://aka.ms/vs/17/release/vc_redist.x64.exe).
1. Open PowerShell with administrator privileges to download and extract YARA:

       Invoke-WebRequest -Uri https://github.com/VirusTotal/yara/releases/download/v4.2.3/yara-4.2.3-2029-win64.zip - OutFile v4.2.3-2029-win64.zip
       Expand-Archive v4.2.3-2029-win64.zip; Remove-Item v4.2.3-2029-win64.zip

1. Create a directory called C:\Program Files (x86)\ossec-agent\active-response\bin\yara\ and copy the YARA executable into it:

       mkdir 'C:\Program Files (x86)\ossec-agent\active-response\bin\yara\'
       cp .\v4.2.3-2029-win64\yara64.exe 'C:\Program Files (x86)\ossec-agent\active-response\bin\yara\'

1. Install the valhallaAPI module:

       pip install valhallaAPI

1. Copy the following script and save it as download_yara_rules.py:

       from valhallaAPI.valhalla import ValhallaAPI

       v = ValhallaAPI(api_key="1111111111111111111111111111111111111111111111111111111111111111")
       response = v.get_rules_text()

       with open('yara_rules.yar', 'w') as fh:
           fh.write(response)

1. Run the following commands to download the rules and place them in the `C:\Program Files (x86)\ossec-agent\active-response\bin\yara\rules\ directory`:

       python.exe download_yara_rules.py
       mkdir 'C:\Program Files (x86)\ossec-agent\active-response\bin\yara\rules\'
       cp yara_rules.yar 'C:\Program Files (x86)\ossec-agent\active-response\bin\yara\rules\'

1. Create the yara.bat script in the `C:\Program Files (x86)\ossec-agent\active-response\bin\` directory. This is necessary for the Wazuh-YARA active response scans:

       @echo off

       setlocal enableDelayedExpansion

       reg Query "HKLM\Hardware\Description\System\CentralProcessor\0" | find /i "x86" > NUL && SET OS=32BIT || SET OS=64BIT


       if %OS%==32BIT (
           SET log_file_path="%programfiles%\ossec-agent\active-response\active-responses.log"
       )

       if %OS%==64BIT (
           SET log_file_path="%programfiles(x86)%\ossec-agent\active-response\active-responses.log"
       )

       set input=
       for /f "delims=" %%a in ('PowerShell -command "$logInput = Read-Host; Write-Output $logInput"') do (
          set input=%%a
       )

 
       set json_file_path="C:\Program Files (x86)\ossec-agent\active-response\stdin.txt"
       set syscheck_file_path=
       echo %input% > %json_file_path%

       for /F "tokens=* USEBACKQ" %%F in (`Powershell -Nop -C "(Get-Content 'C:\Program Files (x86)\ossec-agent\active-response\stdin.txt'|ConvertFrom-Json).parameters.alert.syscheck.path"`) do (set syscheck_file_path=%%F)

       del /f %json_file_path%
       set yara_exe_path="C:\Program Files (x86)\ossec-agent\active-response\bin\yara\yara64.exe"
       set yara_rules_path="C:\Program Files (x86)\ossec-agent\active-response\bin\yara\rules\yara_rules.yar"
       echo %syscheck_file_path% >> %log_file_path%
       for /f "delims=" %%a in ('powershell -command "& \"%yara_exe_path%\" \"%yara_rules_path%\" \"%syscheck_file_path%\""') do (echo wazuh-yara: INFO - Scan result: %%a >> %log_file_path%)
       exit /b

1. Add the `C:\Users\<USER_NAME>\Downloads` directory for monitoring within the `<syscheck>` block in the Wazuh agent configuration file `C:\Program Files (x86)\ossec-agent\ossec.conf`. Replace `<USER_NAME>` with the username of the endpoint:

       <directories realtime="yes">C:\Users\<USER_NAME>\Downloads</directories>

1. Restart the Wazuh agent to apply the configuration changes:

       Restart-Service -Name wazuh

## Collect Windows Logs
1. In `C:\Program Files (x86)\ossec-agent\ossec.conf` add the following:

       <localfile>
           <location>Security</location>
           <log_format>eventlog</log_format>
       </localfile>

       <localfile>
           <location>Microsoft-Windows-PrintService/Operational</location>
           <log_format>eventchannel</log_format>
       </localfile>

       <localfile>
         <location>Powershell</location>
         <log_format>eventchannel</log_format>
       </localfile>

       <localfile>
         <location>Terminal Services</location>
         <log_format>eventchannel</log_format>
       </localfile>

       <localfile>
         <location>Remote Access</location>
         <log_format>eventchannel</log_format>
       </localfile>

## File integrity monitoring
### Wazuh Manager
1. in `/var/ossec/etc/rules/local_rules.xml` add the following

       # Configuring the alert severity for the monitored files
       <rule id="100345" level="12">
         <if_group>syscheck</if_group>
         <match>/var/www/html/index.nginx-debian.html</match>
         <description>Changes to /var/www/html/index.nginx-debian.html - Critical file!</description>
       </rule>

### Linux Agent
1. in `/var/ossec/etc/ossec.conf` add the following:

       # Configuring syscheck 
       <syscheck>
         <directories check_all="yes">/etc,/usr/bin,/usr/sbin</directories>
         <directories check_all="yes">/root/users.txt,/bsd,/root/db.html</directories>
       </syscheck>
       <syscheck>
         <directories check_all="yes">/home/*/Downloads</directories>
       </syscheck>
       # Configuring reporting new files
       <syscheck>
         <alert_new_files>yes</alert_new_files>
       </syscheck>

### Windows Agnet
1. In `C:\Program Files (x86)\ossec-agent\ossec.conf` add the following:
  
       # Configuring Windows registry
       <syscheck>
         <windows_registry arch="both" check_all="yes">HKEY_LOCAL_MACHINE\SOFTWARE</windows_registry>
         <windows_registry arch="32bit" check_all="no" check_mtime="yes">HKEY_LOCAL_MACHINE\SYSTEM\Setup</windows_registry>
       </syscheck>
       # Configuring reporting file and registry value changes
       <syscheck>
         <directories check_all="yes" realtime="yes" report_changes="yes">/test</directories>
         <windows_registry arch="64bit" report_changes="yes">HKEY_LOCAL_MACHINE\SYSTEM\Setup</windows_registry>
       </syscheck>

## Malware detection 
### Wazuh Manager
1. in `/var/ossec/etc/rules/local_rules.xml` add the following

         # File integrity monitoring and threat detection rules
         <group name="linux, webshell, windows,">
           <!-- This rule detects file creation. -->
           <rule id="100500" level="12">
             <if_sid>554</if_sid>
             <field name="file" type="pcre2">         ( i).php$|.phtml$|.php3$|.php4$|.php5$|.phps$|.phar$|.asp$|.aspx$|.jsp$|.cshtml$|.vbhtml$</field>
             <description>[File creation]: Possible web shell scripting file ($(file)) created</description>
             <mitre>
               <id>T1105</id>
               <id>T1505</id>
             </mitre>
           </rule>

           <!-- This rule detects file modification. -->
           <rule id="100501" level="12">
             <if_sid>550</if_sid>
             <field name="file" type="pcre2">(?i).php$|.phtml$|.php3$|.php4$|.php5$|.phps$|.phar$|.asp$|.aspx$|.jsp$|.cshtml$|.vbhtml$</field>
             <description>[File modification]: Possible web shell content added in $(file)</description>
             <mitre>
               <id>T1105</id>
               <id>T1505</id>
             </mitre>
           </rule>

           <!-- This rule detects files modified with PHP web shell signatures. -->
           <rule id="100502" level="15">
             <if_sid>100501</if_sid>
             <field name="changed_content" type="pcre2">(?i)passthru|exec|eval|shell_exec|assert|str_rot13|system|phpinfo|base64_decode|chmod|mkdir|fopen|fclose|readfile|show_source|proc_open|pcntl_exec|execute|WScript.Shell|WScript.Network|FileSystemObject|Adodb.stream</field>
             <description>[File Modification]: File $(file) contains a web shell</description>
             <mitre>
               <id>T1105</id>
               <id>T1505.003</id>
             </mitre>
           </rule>
         </group>


### Linux Agent
1. in `/var/ossec/etc/ossec.conf` add the following:

         # Rootkits behavior detection
         <rootcheck>
           <rootkit_files>etc/shared/rootkit_files.txt</rootkit_files>
           <rootkit_trojans>etc/shared/rootkit_trojans.txt</rootkit_trojans>
         </rootcheck>
## Monitoring system calls
### Linux Agent
1. Install auditd

       apt-get install auditd

1. in `/var/ossec/etc/ossec.conf` add the following:

       <localfile>
         <log_format>audit</log_format>
         <location>/var/log/audit/audit.log</location>
       </localfile>

1. Restart the agent

       systemctl restart wazuh-agent

## Command monitoring
### Wazuh Managment
1. in `/var/ossec/etc/rules/local_rules.xml` add the following

       # Monitor running Windows processes
       <rule id="100010" level="6">
         <if_sid>530</if_sid>
         <match>^ossec: output: 'tasklist'</match>
         <description>Important process not running.</description>
         <group>process_monitor,</group>
       </rule>

       <rule id="100011" level="0">
         <if_sid>100010</if_sid>
         <match>notepad.exe</match>
         <description>Processes running as expected</description>
         <group>process_monitor,</group>
       </rule>

       # Disk space utilization
       <rule id="531" level="7" ignore="7200">
         <if_sid>530</if_sid>
         <match>ossec: output: 'df -P': /dev/</match>
         <regex>100%</regex>
         <description>Partition usage reached 100% (disk space monitor).</description>
         <group>low_diskspace,pci_dss_10.6.1,</group>
       </rule>

       # Check if the output changed
       <rule id="533" level="7">
         <if_sid>530</if_sid>
        <match>ossec: output: 'netstat listening ports</match>
         <check_diff />
         <description>Listened ports status (netstat) changed (new port opened or closed).</description>
         <group>pci_dss_10.2.7,pci_dss_10.6.1,gpg13_10.1,gdpr_IV_35.7.d,</group>
       </rule>

       # Load average
       <rule id="100101" level="7" ignore="7200">
         <if_sid>530</if_sid>
         <match>ossec: output: 'uptime': </match>
         <regex>load average: 2.</regex>
         <description>Load average reached 2..</description>
       </rule>

### Linux Agent
1. in `/var/ossec/etc/ossec.conf` add the following:

       # Disk space utilization
       <localfile>
           <log_format>command</log_format>
           <command>df -P</command>
       </localfile>

       # Check if the output changed
       <localfile>
         <log_format>full_command</log_format>
         <command>netstat -tulpn | sed 's/\([[:alnum:]]\+\)\ \+[[:digit:]]\+\ \+[[:digit:]]\+\ \+\(.*\):\([[:digit:]]*\)\ \+\([0-9\.\:\*]\+\).\+\ \([[:digit:]]*\/[[:alnum:]\-]*\).*/\1 \2 == \3 == \4 \5/' | sort -k 4 -g | sed 's/ == \(.*\) ==/:\1/' | sed 1,2d</command>
         <alias>netstat listening ports</alias>
         <frequency>360</frequency>
       </localfile>

       # Load average
       <localfile>
           <log_format>command</log_format>
           <command>uptime</command>
       </localfile>

### Windows Agnet
1. In `C:\Program Files (x86)\ossec-agent\ossec.conf` add the following:
       
       # monitor windows commands
       <localfile>
         <log_format>full_command</log_format>
         <command>tasklist</command>
         <frequency>120</frequency>
       </localfile>



## DHCP Server
### DHCP server netplan config
![image](https://user-images.githubusercontent.com/70959569/234961908-b71cf42c-b43d-4861-8ccd-107e82cc8d96.png)
### DHCP server config
![image](https://user-images.githubusercontent.com/70959569/234962017-c3d61815-24f3-4c6a-b195-c46f3531bae9.png)
### DHCP server network adapters
![image](https://user-images.githubusercontent.com/70959569/234962314-3a67258f-d1b1-4f4f-9e30-c85569b33a81.png)
![image](https://user-images.githubusercontent.com/70959569/234962367-0947ddfb-eeea-43e0-8382-90f3f6b76726.png)
![image](https://user-images.githubusercontent.com/70959569/234962409-ba20d9ec-eed3-4b1e-9517-58ecab4b1e20.png)
![image](https://user-images.githubusercontent.com/70959569/234962470-234c8e7b-a054-41fb-9bce-a5fb6afa2d7d.png)
![image](https://user-images.githubusercontent.com/70959569/234962501-69f86f30-1234-44b5-a88c-59955a9482a4.png)
![image](https://user-images.githubusercontent.com/70959569/234962616-9c2c520a-3eda-4bf6-8d30-c1addddc8397.png)

## Kali Attack Box
### Villain
- To download run the following:

       git clone https://github.com/t3l3machus/Villain
       cd ./Villain
       pip3 install -r requirements.txt

![image](https://user-images.githubusercontent.com/70959569/234121786-1cea600f-d1c7-4246-95e1-e51ab492780e.png)
![image](https://user-images.githubusercontent.com/70959569/234121828-ea21b66c-53e9-430b-acf4-48dc67988d8b.png)

### payload.sh
![image](https://user-images.githubusercontent.com/70959569/235371650-9e8c7778-a8d3-40cd-b5f6-1fea91e5cc29.png)

### nginx.sh
![image](https://user-images.githubusercontent.com/70959569/235371348-e3ca3196-379d-4a8c-b2f1-3cf40d63b038.png)

### windowsdownload.ps1
![image](https://user-images.githubusercontent.com/70959569/235371319-4fb125a1-3540-4e7f-815e-f059afd6d7f2.png)

***

# Attack simulation
## Target 1: Nginx
### Enumeration
#### Nmap scan results
![image](https://user-images.githubusercontent.com/70959569/234084702-147402af-f1ca-44fd-80f3-120c40018ca5.png)

![image](https://user-images.githubusercontent.com/70959569/234084735-d35f356a-273c-41dc-847e-72dba5c01dc0.png)
#### Target User password cracking
![image](https://user-images.githubusercontent.com/70959569/235318599-b99a9e32-e10e-470e-bbe0-f7a5a9ea8886.png)

![image](https://user-images.githubusercontent.com/70959569/235318654-d970057a-a4bf-42be-9d6f-2ebfa83d324d.png)

### Backdoor
- Note there is use of both Villain and Metasploit as a backdoor throught the attack this will be indicated.
#### Villian backdoor creating
![image](https://user-images.githubusercontent.com/70959569/235366109-f0f7052c-4a7a-4cf2-8d4b-1707d36d13f9.png)
#### ssh to target to deploy backdoor
![image](https://user-images.githubusercontent.com/70959569/235366124-08490c81-38d0-4b41-b44b-94ddc34f71bf.png)
![image](https://user-images.githubusercontent.com/70959569/235366136-8272a15c-7492-4392-9b29-70bee0defec7.png)

### Payload upload
![image](https://user-images.githubusercontent.com/70959569/235366283-344a4db0-3d60-4de6-9bce-d4ffab13ef79.png)

![image](https://user-images.githubusercontent.com/70959569/235368843-9208c41c-6f41-4f8c-9d4d-587cb3410eb2.png)

### Shell 
#### verification of payload delivery and changing execution permissions
![image](https://user-images.githubusercontent.com/70959569/235366355-5762fcad-93f5-4f6e-a7bd-664f334d3154.png)
#### execution of linuxdownload.sh
![image](https://user-images.githubusercontent.com/70959569/235366379-bce79fec-769f-4bde-953b-dd23fe8053c4.png)
#### execution of payload2.py
![image](https://user-images.githubusercontent.com/70959569/235366453-1c719478-af5f-4c34-a1ed-63877446e507.png)
![image](https://user-images.githubusercontent.com/70959569/235366838-a1d0d252-68f7-449f-a21e-0855e9e1d421.png)
#### creation of metasploit backdoor
![image](https://user-images.githubusercontent.com/70959569/235368827-7aeed8c1-8351-40a8-85b1-81e99f863f2e.png)
#### execution privilege change and execution of metasploit backdoor on target
![image](https://user-images.githubusercontent.com/70959569/235368880-efaa6b0f-6bf3-4bb4-a6bd-93447a86d81e.png)
#### Access through metasploit backdoor
![2023-04-30 20_25_04-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391813-d5e87928-6b37-40cf-8830-34593f1a6ea3.png)
![2023-04-30 20_25_16-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391814-82e54eac-3b89-4095-9a08-5c2d94bc451a.png)
![image](https://user-images.githubusercontent.com/70959569/235368890-68b0861a-942b-47b0-8992-0f2be8313da5.png)
![image](https://user-images.githubusercontent.com/70959569/235369468-66c47850-9dbf-4b87-9202-fa1073dc97dd.png)
#### tarnsfer nginx.sh
![image](https://user-images.githubusercontent.com/70959569/235369507-c63b989d-6283-4597-aa7d-ddd718fd21b8.png)
#### change nginx.sh execution privilage and execution
![image](https://user-images.githubusercontent.com/70959569/235370301-54f56f0c-402c-4417-8924-7c4a1e7f40d9.png)
![image](https://user-images.githubusercontent.com/70959569/235370306-a9fc28a4-8321-40f5-8c4b-fe0171f7976f.png)

### Privilage escalation
#### looking for root user
![image](https://user-images.githubusercontent.com/70959569/235373461-22d598a5-dab1-41dd-ab51-cae96c7765ee.png)
#### password cracking root user
![image](https://user-images.githubusercontent.com/70959569/235373652-dc9b5032-0516-4515-bbcc-11c3ceb2d3b5.png)
#### escalating privilage to root user
![image](https://user-images.githubusercontent.com/70959569/235373668-b2af85dd-6c2f-4c99-9141-fc0a9b787f82.png)
#### looking for target to laterally move to wsk01
![image](https://user-images.githubusercontent.com/70959569/235373734-c30b860d-2659-4c94-8681-ad71c003dc72.png)
![image](https://user-images.githubusercontent.com/70959569/235373836-c21bd0f7-755e-40f6-a123-235ddb2814d2.png)

### Lateral Movement
- Edg01 through metasploit backdoor via nginx01
#### login to firewall
![image](https://user-images.githubusercontent.com/70959569/235376009-8d5708df-7634-4b5f-9fc5-1d50611d9b75.png)
#### looking at firewall rules to see if changes need to be made continue attack
![image](https://user-images.githubusercontent.com/70959569/235375787-f2888191-07ac-4569-bd03-a9ebaf92a201.png)
![image](https://user-images.githubusercontent.com/70959569/235375919-e122c787-2ce8-4ede-9801-b6c5c70a0fff.png)
#### creation and editing of rules to allow ssh and rdp from DMZ to LAN
![image](https://user-images.githubusercontent.com/70959569/235375908-61668462-d8f8-4980-a4c3-6d993ae35661.png)
![image](https://user-images.githubusercontent.com/70959569/235376742-8278ae8a-7026-4976-9f3b-1b7ae35199b6.png)

## Target 2: Wsk01
### shell
#### Using scp to transfer file to enable backdoor to wsk01
![image](https://user-images.githubusercontent.com/70959569/235376353-41792f5d-6707-4b26-84a4-3e385e8ce49a.png)
#### running powershell as admin and executing backdoor
![image](https://user-images.githubusercontent.com/70959569/235376791-620187f4-a220-4e9f-91ca-9a646a6059e4.png)
#### checking anti-virus 
![image](https://user-images.githubusercontent.com/70959569/235375298-1aba4a08-dff7-46bf-a210-1c74d81d9ff9.png)
#### disabling anti-virus to allow malicious code execution
![image](https://user-images.githubusercontent.com/70959569/235375436-3d8bc838-c355-4d96-a211-3e2970c7ab63.png)

### Paylaod
#### uploading payload through backdoor to wsk01
![image](https://user-images.githubusercontent.com/70959569/235376939-c9f553e5-6efb-4bf6-bca4-04ab6f7dcf56.png)
#### changing of execution policy and execution of payload
![image](https://user-images.githubusercontent.com/70959569/235377440-6f44a614-be18-4e96-87b8-d3ab2c475c21.png)
![image](https://user-images.githubusercontent.com/70959569/235377446-db23f4a6-8e40-4610-8f05-b8968dc5b86c.png)
![image](https://user-images.githubusercontent.com/70959569/235377478-330cffcc-96d1-4162-8379-95813e2437a2.png)

### RDP in to execute Quasar
![image](https://user-images.githubusercontent.com/70959569/235377911-2ef369b6-75fc-4abb-a8b8-c91840753d2e.png)

### RAT
#### execution and setup of Quasar
![image](https://user-images.githubusercontent.com/70959569/235377965-3c31a03b-5063-400e-b20c-75d2cbe764f9.png)
![image](https://user-images.githubusercontent.com/70959569/235378015-751f584b-bd29-47aa-a72b-4f2972758ebf.png)
![image](https://user-images.githubusercontent.com/70959569/235378101-a5d8b9b4-dd7f-4460-a134-8a52a3e013a0.png)
![image](https://user-images.githubusercontent.com/70959569/235378180-55c35f00-71f4-46f7-ae2a-04cf1132a7a8.png)

### Metasploit and Mimikatz collection and exfil
#### Metasploit
#### Mimikatz
##### loading of mimicatz and beginning of credential harvesting
![2023-04-30 21_34_49-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391815-31a9ddca-c0c8-4cf1-9dfd-80b6940788f7.png)
##### system collection
![2023-04-30 21_38_04-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391816-2367ff88-7a94-4af9-bb97-741e3ac21421.png)
##### network discovery 
![2023-04-30 21_38_49-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391817-e006fe6e-425c-4a1e-acd5-3be93cd26330.png)
![2023-04-30 21_39_17-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391818-78a21c88-791f-42f8-9fd1-e2634345b066.png)
![2023-04-30 21_39_42-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391821-51922231-d1cf-495a-8d33-f20fc4fda944.png)
![2023-04-30 21_41_43-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391822-60a704b1-d195-42ec-931f-859b45484286.png)
##### getting NT Authority
![2023-04-30 21_43_30-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391823-11a428a9-7edb-41c0-9704-7ba65e6a73b9.png)
##### domain information collection
![2023-04-30 22_09_20-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391825-7c62e80a-cd04-4b83-9c1b-732d645755e3.png)
##### Hive collection
![2023-04-30 22_10_40-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391826-452ea002-3c33-45fc-a5c3-506291607e3b.png)
![2023-04-30 22_11_05-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391827-5c80c84e-82e3-460d-b830-b6a74bf73ee3.png)
![2023-04-30 22_11_31-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391828-56b1cf73-afd7-42d5-a583-3e5d323a210e.png)
![2023-04-30 22_11_44-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391829-95396441-2d06-4d81-b2aa-d1477e3768ff.png)
##### log clearing
![2023-04-30 22_12_37-kali01-SEC350-01-jude lindale](https://user-images.githubusercontent.com/70959569/235391830-8b8576eb-272e-4ca5-8fe7-0827d5e37ff4.png)

## Simulated Threat Hunt
### Nginx Logs
#### NMAP scan log results
![image](https://user-images.githubusercontent.com/70959569/235396612-4722d2af-34c2-45d4-bb45-43d07d93e445.png)
![image](https://user-images.githubusercontent.com/70959569/235396697-caa9e8e2-070a-4158-ab70-66f63c204a6c.png)
![image](https://user-images.githubusercontent.com/70959569/235396728-b8cf315b-c666-4fa7-ac37-f2ddefc3ccc7.png)
![image](https://user-images.githubusercontent.com/70959569/235396793-0dbf9ab9-f859-4a3a-8ae5-621f1c6ad72a.png)
![image](https://user-images.githubusercontent.com/70959569/235396892-94bc509f-97ac-415e-b73a-67fc1b7416ca.png)
![image](https://user-images.githubusercontent.com/70959569/235396997-29463881-aeaf-4c05-a556-77c42c2a29e1.png)
![image](https://user-images.githubusercontent.com/70959569/235398594-c089d64a-1bbc-474d-ba1a-cd5a0f97442c.png)
#### SSH root login
![image](https://user-images.githubusercontent.com/70959569/235399065-d8e46dde-f208-408c-aa85-d7618b87482c.png)
![image](https://user-images.githubusercontent.com/70959569/235399168-4f37a30c-1207-4256-a4d7-7dc06e8e8992.png)
#### password cracking of jude acount
![image](https://user-images.githubusercontent.com/70959569/235399870-583f66fb-8501-48fc-85d5-7e75feb29ffb.png)
![image](https://user-images.githubusercontent.com/70959569/235400677-e95f947b-e552-4c89-9bb2-49d6e0a91826.png)
#### wget log that downloaded the payloads
![image](https://user-images.githubusercontent.com/70959569/235399987-9af47185-8dea-4939-90ec-e25538d52b5a.png)
#### Transfer and execution of payloads
![image](https://user-images.githubusercontent.com/70959569/235399274-ecdbc6f9-a5bf-4d8f-8f1a-04b226bd0977.png)
![image](https://user-images.githubusercontent.com/70959569/235401081-fdec2b36-8be7-4876-8cf3-e6a37dd43257.png)
![image](https://user-images.githubusercontent.com/70959569/235399536-681c717a-9795-43d5-b221-d26a71fb3892.png)
![image](https://user-images.githubusercontent.com/70959569/235400899-47d485c5-4d1b-4e10-bdd3-718045d856f1.png)
![image](https://user-images.githubusercontent.com/70959569/235401261-dee4df65-387c-486e-8efb-f73b054369ea.png)
![image](https://user-images.githubusercontent.com/70959569/235403411-e5e58615-ad7d-42b3-afb6-cb905d24bfc2.png)
![image](https://user-images.githubusercontent.com/70959569/235403656-00c00b11-1403-4f10-8eb2-aba664554930.png)
![image](https://user-images.githubusercontent.com/70959569/235403907-ba45787a-082d-4138-8cfd-a305884951fc.png)

### WSK01 Logs
![image](https://user-images.githubusercontent.com/70959569/235404594-9937532b-f77b-411a-a9b2-e40d1f007a2d.png)
![image](https://user-images.githubusercontent.com/70959569/235404705-4c862fb1-93b7-408c-a3ee-6815b7f7454c.png)
![image](https://user-images.githubusercontent.com/70959569/235404901-11c82d38-711d-4d73-a649-0e8c282a4bb0.png)
![image](https://user-images.githubusercontent.com/70959569/235405042-879897e9-c9fc-4bb3-93a4-098fa3b11e1f.png)
![image](https://user-images.githubusercontent.com/70959569/235405067-0b36faa0-a169-4864-a79d-9e72dcb622fd.png)
![image](https://user-images.githubusercontent.com/70959569/235405099-5dc6b2c0-eee5-4208-b960-a4cc14987651.png)
![image](https://user-images.githubusercontent.com/70959569/235405173-c83598a2-a25a-4006-90c8-d3524d19a58a.png)
![image](https://user-images.githubusercontent.com/70959569/235405188-bd43f0e1-c877-458e-b6f3-7bd1b3647162.png)





***

# Sources
## Threat Actor: APT43 
1. https://mandiant.widen.net/s/zvmfw5fnjs/apt43-report 
1. https://attack.mitre.org/groups/G0094/ 
1. https://blog.alyac.co.kr/2234 
1. https://www.cybereason.com/blog/research/back-to-the-future-inside-the-kimsuky-kgh-spyware-suite
1. https://www.malwarebytes.com/blog/threat-intelligence/2021/06/kimsuky-apt-continues-to-target-south-korean-government-using-appleseed-backdoor
1. https://www.cisa.gov/news-events/cybersecurity-advisories/aa20-301a
1. https://www.netscout.com/blog/asert/stolen-pencil-campaign-targets-academia
1. https://global.ahnlab.com/global/upload/download/techreport/[Analysis_Report]Operation%20Kabar%20Cobra.pdf 
1. https://blog.talosintelligence.com/kimsuky-abuses-blogs-delivers-malware/
1. https://www.virusbulletin.com/virusbulletin/2020/03/vb2019-paper-kimsuky-group-tracking-king-spearphishing/
1. https://securelist.com/the-kimsuky-operation-a-north-korean-apt/57915/
1. https://www.kali.org/tools/mimikatz/
1. https://www.liquidweb.com/kb/how-to-install-and-use-mimikatz/

## Wazuh info source:
1. https://documentation.wazuh.com/current/user-manual/index.html 
1. https://wazuh.com/blog/how-to-integrate-yara-with-wazuh/
1. https://documentation.wazuh.com/current/user-manual/capabilities/malware-detection/fim-yara.html
1. https://documentation.wazuh.com/current/proof-of-concept-guide/detect-malware-yara-integration.html
1. https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/how-to-collect-wlogs.html
1. https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/fim-configuration.html
1. https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/fim-configuration.html#configuring-reporting-new-files
1. https://documentation.wazuh.com/current/user-manual/capabilities/malware-detection/index.html
1. https://documentation.wazuh.com/current/user-manual/capabilities/system-calls-monitoring/audit-configuration.html
1. https://documentation.wazuh.com/current/user-manual/capabilities/command-monitoring/command-configuration.html
1. https://documentation.wazuh.com/current/proof-of-concept-guide/audit-commands-run-by-user.html
1. https://documentation.wazuh.com/current/proof-of-concept-guide/poc-detect-trojan.html
1. https://documentation.wazuh.com/current/proof-of-concept-guide/poc-detect-trojan.html
1. https://documentation.wazuh.com/current/proof-of-concept-guide/integrate-network-ids-suricata.html
1. https://documentation.wazuh.com/current/proof-of-concept-guide/detect-unauthorized-processes-netcat.html
1. https://documentation.wazuh.com/current/proof-of-concept-guide/poc-file-integrity-monitoring.html
1. https://documentation.wazuh.com/current/user-manual/ruleset/index.html


## payloads
1. https://github.com/gentilkiwi/mimikatz/releases
1. https://book.hacktricks.xyz/windows-hardening/stealing-credentials
1. https://cheats.philkeeble.com/active-directory/mimikatz
1. https://github.com/t3l3machus/Villain
1. https://github.com/quasar/Quasar 


## DHCP server changes
1. https://phoenixnap.com/kb/how-to-install-a-gui-on-ubuntu
1. https://itsfoss.com/install-xfce-desktop-xubuntu/
1. https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/networking_guide/sec-configuring_a_multihomed_dhcp_server
1. https://ubuntu.com/server/docs/network-dhcp
1. https://help.ubuntu.com/community/isc-dhcp-server?_ga=2.44141857.406777474.1682005490-1166046634.1677778999
1. https://ubuntu.com/server/docs/network-dhcp
1. https://askubuntu.com/questions/601882/how-to-setup-multi-dhcp-server
1. https://askubuntu.com/questions/601882/how-to-setup-multi-dhcp-server
1. https://unix.stackexchange.com/questions/33376/debian-dhcpd-no-subnet-declaration-for-eth0

## Metasploit
1. https://www.offsec.com/metasploit-unleashed/meterpreter-basics/
1. https://docs.rapid7.com/metasploit/meterpreter-getsystem/
1. https://www.offsec.com/metasploit-unleashed/mimikatz/
1. https://pentesthacker.wordpress.com/2020/12/27/meterpreter-hash-dump-with-windows-10/
1. https://docs.metasploit.com/docs/using-metasploit/basics/how-to-use-a-reverse-shell-in-metasploit.html
1. https://infinitelogins.com/2020/01/25/msfvenom-reverse-shell-payload-cheatsheet/
1. https://docs.metasploit.com/docs/using-metasploit/basics/how-to-use-a-reverse-shell-in-metasploit.html
1. https://www.offsec.com/metasploit-unleashed/generating-payloads/
1. https://www.geeksforgeeks.org/working-with-payload-metasploit-in-kali-linux/
1. https://www.offsec.com/metasploit-unleashed/modules-and-locations/

## Eth-hack
1. https://github.com/jude-lindale/SEC-335-01/wiki/Password-Cracking
1. https://github.com/jude-lindale/SEC-335-01/wiki/Password-Guessing
