## Attack Description
ClickFix is a social engineering attack technique in which fake error messages or CAPTCHAs trick a user into copying a command to their clipboard and running it themselves, typically in Window's run dialog box. This technique has risen in popularity because the victims are the ones that execute the payload, rather than the attacker/malware. The command executed typically aims to install an infostealer, a C2 agent, a remote access trojan, etc.

## Attack Scenario
John Doe is browsing the news at work when he is unknowingly redirected to a malicious site which tells him he needs to verify that he is not a bot before continuing. He presses the "verify" button which secretly copies a command onto John's clipboard. Then he is met with the following popup:  
<img width="300" height="400" alt="image" src="https://github.com/user-attachments/assets/2cce0824-df18-45d2-9af7-740be5474b5f" />  

Trying to fix the problem, John presses Windows Key + R which opens the Run dialog box, which is a built in Windows feature used to open applications, files, and run commands directly without needing to interact with the GUI. John presses Ctrl + V which pastes the previously copied command from his clipboard into the run dialog box, and presses enter. The command opens powershell and uses Invoke-WebRequest to download malware from an attacker-controlled domain. 

## Detection

Executions in the Run dialog box are logged in the Windows Registry under HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU. Example:
<img width="1418" height="234" alt="image" src="https://github.com/user-attachments/assets/ce21d5f6-8f71-4293-b698-719f6d9bf96a" />  

To detect this attack technique, Sysmon Event ID 13 can be used. I installed Sysmon and configured it with the following XML file:  
<img width="1608" height="926" alt="image" src="https://github.com/user-attachments/assets/8abbe76a-7d72-4054-9f16-7bd1e50fe789" />  
This configuration ensures Sysmon logs nothing except for registry events pertaining to the RunMRU key. It was configured this way due to the high volume of logs Sysmon generates. Now commands issued in the Run dialog box are logged in Windows Event Viewer:  
<img width="840" height="210" alt="image" src="https://github.com/user-attachments/assets/4a5757de-b0ba-4f92-90c8-762d256df7f9" />  

The agent configuration file, C:\Program Files (x86)\ossec-agent\ossec.conf, then needs to be updated to gather the Sysmon event channel:  
<img width="1132" height="206" alt="image" src="https://github.com/user-attachments/assets/4177b262-3112-439a-8306-570048bf9c9d" />  

The Wazuh rule to detect this activity is:
```
<group name="clickfix,run_dialog,sysmon">
  <rule id="100009" level="14">
    <if_sid>61615</if_sid>
    <field name="win.eventdata.targetObject" type="pcre2">(?i)\\\\Explorer\\\\RunMRU\\\\</field>
    <field name="win.eventdata.details" type="pcre2">(?i)(cmd|powershell)\.exe</field>
    <description>Ben - Run Dialog - Potential ClickFix Attack</description>
    <mitre>
      <id>T1204.004</id>
    </mitre>
  </rule>
</group>
```

This detection rule uses rule id=61615 as the parent sid, which is Wazuh's built in rule for Sysmon event id 13 events, with a default alert level of 0. This rule looks at the RunmMRU key and matches if the win.eventdata.details field, which contains the data section of registry values, contains either powershell.exe or cmd.exe. This signals the user could have potentially been tricked into passing an attacker-supplied payload into the run dialog box. It is mapped to Mitre's sub technique of [malicious copy and paste](https://attack.mitre.org/techniques/T1204/004/).  

Now when a user runs something like this:  
<img width="400" height="250" alt="image" src="https://github.com/user-attachments/assets/41f64558-5910-446a-8ff3-02fc3701c534" />

The detection rule catches it:  
<img width="3438" height="152" alt="image" src="https://github.com/user-attachments/assets/1c1925c5-bdc6-4ae6-a0c5-ca784ddffe43" />

<img width="1692" height="690" alt="image" src="https://github.com/user-attachments/assets/f7e35a24-9223-445b-9849-f07893ca82f7" />

## Analyst Investigation
If an analyst receives an alert regarding the above detection rule firing, they should investigate what was ran by powershell or command prompt. They should looks for suspicious commands such as reaching out to the internet with Invoke-WebRequest, or obfuscation with -enc (-EncodedCommand). If the command executed by the user is determined to be malicious, isolate the compromised host, gather any evidence of what the payload might have done, and wipe the file system to get rid of any lingering malware.

## False Positives
While a normal user would rarely be expected to use powershell or command prompt within the run dialog box, this rule could generate false positives for developers or IT personnel troubleshooting. 

## Limitations
This rule only detects execution via powershell or cmd, but there are other ways for attacker's can run their payload, such as via mshta.exe. In addition, ClickFix variants have been developed which prompt user's to execute code in areas other than the run dialog box, such as through the file explorer address bar or directly into a terminal.
