## Attack Description
On Linux systems, there is a daemon known as cron which is used to run periodic scheduled tasks known as cron jobs. Crontabs, short for cron tables, are the files where cron jobs are stored. Attackers who have write access to a system's crontab files can abuse their functionality by inserting their own cron jobs or modifying existing ones. This attack allows attackers to accomplish a variety of goals, such as persistence/execution (routinely executing an attacker's payload, C2 callbacks, reverse shells etc) and privilege escalation (modifying cron tabs which are executed by high privileged accounts).

**Crontab files (for Ubuntu):**   
`/var/spool/cron/crontabs/<username>`    - contains user-specific crontab file (managed via crontab -e)  
`/etc/crontab`                           - contains system-wide crontabs, running under specific user accounts  
`/etc/cron.d/`                           - similar to /etc/crontab, this is a directory where can you can create separate system-wide config files which run under a certain user  
`/etc/cron.hourly/`                      - system-wide cronjobs executed hourly  
`/etc/cron.daily/`                       - system-wide cronjobs executed daily (there is also weekly and monthly)  

## Attack Scenario
This attack scenario is loosely based off of https://attack.mitre.org/campaigns/C0064/. I configured my Linux host to only accept public key ssh connection attempts by editing /etc/ssh/sshd_config. I get the resulting error when I attempt to ssh from my kali VM to the linux client VM:  
<img width="786" height="180" alt="image" src="https://github.com/user-attachments/assets/872ffcfb-d49b-47bf-8e86-99778454d000" />

For this scenario, an attacker goes after the cronjobs for 'linuxuser' in /var/spool/cron/crontabs/linuxuser. An example of a benign crontab file for the linuxuser would be something like  
<img width="418" height="324" alt="image" src="https://github.com/user-attachments/assets/9b27b6a6-6f4f-451c-b8af-75de5455f5be" />  

Which does:  
<img width="714" height="82" alt="image" src="https://github.com/user-attachments/assets/51d1476f-3416-4e30-b76b-fec7ba70ee76" />

An example malicious script would be:  
<img width="1650" height="136" alt="image" src="https://github.com/user-attachments/assets/7f2aee3f-8e38-4491-9dba-3e3ee14338e1" />  

This script lists all existing cronjobs for the user with -l (and suppresses error output) to standard output, then it prints the new malicious cronjob to standard output as well, and the combination of both is passed as standard input to 'crontab -' to create the new the crontab file for the user. 'crontab -' overwrites the existing crontab file for the current user completely, so using crontab -l before adding the new cronjob allows an attacker to append the new cronjob with less suspicion. The resulting cronjob file looks like:   
<img width="1592" height="314" alt="image" src="https://github.com/user-attachments/assets/01843e0f-215f-4dc8-a210-3123cc2ed87e" />  

As for the actual cronjob itself, it runs every minute (denoted by 5 *) to add the public key of the Kali linux box into the target linux host's authorized_keys file:
<img width="1042" height="376" alt="image" src="https://github.com/user-attachments/assets/9c6688d6-858d-4990-8fb7-111cbbaada08" />  

Now when I try to ssh from the kali linux VM into the target linux VM, it succeeds with no password prompt:
<img width="864" height="428" alt="image" src="https://github.com/user-attachments/assets/60043a02-9a8a-4bbe-9ac2-64aac540cb4e" />

## Detection  
To detect this activity, you need to edit the local Wazuh agent configuration in /var/ossec/etc/ossec.conf to configure file integrity monitoring (FIM) for the /var/spool/cron/crontabs/ directory via:  
<img width="1270" height="228" alt="image" src="https://github.com/user-attachments/assets/35d32c79-0ee7-4434-b87a-45e1a8075914" />  

And after that, alerts start to show in the Wazuh dahsboard
<img width="3444" height="1600" alt="image" src="https://github.com/user-attachments/assets/41f43095-f16b-4f17-8f85-e9360655135e" />  
<img width="1672" height="266" alt="image" src="https://github.com/user-attachments/assets/60bb4f95-a0e5-4be2-966b-9dac2997cf1b" />


From there, you can add a detection based on the addition of suspicious cron jobs to the /var/spool/cron/crontabs/<username> directory:  
```
<group name="syscheck, ossec, syscheck_entry_modified">
  <rule id="100005" level="11">
    <if_sid>550</if_sid>
    <field name="file" type="pcre2">^/var/spool/cron/crontabs/.+</field>
    <field name="changed_content" type="pcre2">(echo|ssh|&gt;&gt;|tmp|\.sh)</field>
    <description>Ben - Crontab file: $(file) altered.</description>
    <mitre>
      <id>T1053.003</id>
    </mitre>
  </rule>
</group>
```
I used: https://documentation.wazuh.com/current/user-manual/capabilities/malware-detection/fim-threat-detection-rules.html as a reference. The rule above matches id 550 (integrity checksum changed) relating to a file in the /var/spool/cron/crontabs/ directory, with changed content containing signals such as "ssh" and "echo". \&gt; is used to display ">" in XML, so two of them together looks for the ">>" string which can be used for appending. This detection rule is mapped to MITRE's sub technique of [Scheduled Task/Job: Cron](https://attack.mitre.org/techniques/T1053/003/) . 

Now when the attack is repeated, the detection rule fires:  
<img width="3438" height="72" alt="image" src="https://github.com/user-attachments/assets/ae695af2-3451-4a44-8c19-68b53f40ab49" />

## Analyst Investigation
If an analyst were to receive an alert from this detection rule, they should investigate by examining which user's crontab was changed, and what content was modified. If the crontab modification is determined to be unauthorized/malicious, the analyst should investigate what the crontab modification tries to accomplish and whether is was successful or not. The compromised host should be disconnected from any networks and the crontab file reverted/wiped.

## False Positives
System administrators commonly use cronjobs to run scripts related to diagnostics, backups, and more. Strings like "echo" and ".sh" have the potential to generate many false positive alerts. Key words/signals used in the detection should be scoped to match what is unusual in a specific environment. 

## Limitations
This detection rule focuses specifically on one crontab file and command line matching. Attackers may achieve persistence/execution using a different crontab file, or they may attempt to evade detection by encoding crontab entries. This rule can be improved by focusing on behavior such as cron/crond spawning suspicious child processes.
