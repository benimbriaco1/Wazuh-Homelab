## Attack Description
Scheduled tasks on Windows systems are automated jobs which are configured to run a program, command, or script at set time intervals or after a specific event occurs. Attacker's can use built in scheduled task functionality to establish persistence by creating a scheduled task(s) to repeatedly run malicious code. This could be C2 beaconing, redeploying scripts, and more.

## Attack Scenario
A user on a Windows machine downloads a trojan horse which drops a C2 executable into the hidden AppData directory. The trojan creates a scheduled task to run that malicious executable every 5 minutes by running this command:  
<img width="2168" height="186" alt="image" src="https://github.com/user-attachments/assets/522e5ee3-7313-4f3e-bc1b-ee235ad90a20" />  
Now the attacker's executable will phone home every hour to receive further instructions.

## Detection
To detect this activity, you first need to enable logging for scheduled task operations via:  
<img width="2206" height="108" alt="image" src="https://github.com/user-attachments/assets/0623959e-d411-41b5-aa8a-1778be4b5db8" />  

Then add these 2 detections to Wazuh's /var/ossec/etc/rules/local_rules.xml:  

```
<group name="windows_security, schtask">
  <rule id="100006" level="13">
    <if_sid>60228</if_sid>
    <field name="win.system.eventID">^4698$</field>
    <field name="win.eventdata.taskContent" type="pcre2">(?i)Command\x26gt;[^\x26]*\\+(?:AppData|ProgramData|Temp)\\+[^\x26]*\.exe[^\x26]*\x26lt;/Command</field>
    <description>Ben - Suspicious scheduled task created by $(win.eventdata.subjectUserName)</description>
    <mitre>
      <id>T1053.005</id>
    </mitre>
 </rule>
</group>

<group name="windows_security, schtask">
  <rule id="100007" level="13">
    <if_sid>60103</if_sid>
    <field name="win.system.eventID">^4702$</field>
    <field name="win.eventdata.taskContentNew" type="pcre2">(?i)Command\x26gt;[^\x26]*\\+(?:AppData|ProgramData|Temp)\\+[^\x26]*\.exe[^\x26]*\x26lt;/Command</field>
    <description>Ben - Suspicious scheduled task modification by $(win.eventdata.subjectUserName)</description>
    <mitre>
      <id>T1053.005</id>
    </mitre>
  </rule>
</group>
```

The first detection is attempting to catch the creation of a new scheduled task( Windows Event Id 4698: A scheduled task was created) which runs an .exe file from a user writable directory such as AppData, ProgramData, or Temp. The second detection is the same, except it focuses on scheduled task modifications (4702: A scheduled task was updated), where the updated content runs an executable meeting the same criteria. Both detections are mapped to Mitre's [scheduled task](https://attack.mitre.org/techniques/T1053/005/) sub technique.   

Now when an attacker creates of modifies a scheduled task which fits the detection criteria:  
<img width="1482" height="188" alt="image" src="https://github.com/user-attachments/assets/8353fbb7-bc58-4f00-ba4c-fa92fc5278a5" />

The detection rules catch the activity:  
<img width="2630" height="134" alt="image" src="https://github.com/user-attachments/assets/f9240073-2644-4486-ad5b-6991e3633160" />


## Analyst Investigation

## False Positives

## Limitations
