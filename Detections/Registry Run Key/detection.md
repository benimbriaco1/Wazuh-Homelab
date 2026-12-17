## Attack Description
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run is a Windows Registry Key that is used to automatically run a program or command when a user logs on. Creating values in the Run key is a common technique that attacker's use for persistence, as it runs programs/commands without any user interaction and survives a reboot. 

## Attack Scenario
John Doe is checking his email and sees a new message regarding an invoice from a client. Not looking carefully at the sending domain, he downloads a zip file and runs a file named "Invoice_20261206.pdf.exe" which uses reg.exe to create a value in the Run key that launches a remote access tool every time the user logs on. 

Example of this functionality with notepad.exe:  
<img width="1592" height="372" alt="image" src="https://github.com/user-attachments/assets/21916e67-0be3-48d9-9fc7-1459e83c3cd0" />
Now when the affected user logs on:  
<img width="2558" height="1574" alt="image" src="https://github.com/user-attachments/assets/f656e374-88e4-4842-a67b-27065589de71" />

## Detection
You can use Sysmon Event ID 13, Registry Value Set, to detect this technique. I added this include statement to the sysmonconfig file to make sure Run key events were logged:  
<img width="1222" height="50" alt="image" src="https://github.com/user-attachments/assets/fb140638-5e6e-44f8-9215-3317d7ca69aa" />  

After configuring the Wazuh agent in C:\Program Files (x86)\ossec-agent\ossec.conf to collect the Sysmon event channel, you can add this detection rule to catch the addition of a suspicious run key:

```
<group name="clickfix,run_dialog,sysmon">
  <rule id="100012" level="12">
    <if_sid>61615</if_sid>
    <field name="win.eventdata.targetObject" type="pcre2">(?i)\\\\CurrentVersion\\\\Run\\\\</field>
    <field name="win.eventdata.details" type="pcre2">(?i)(cmd|powershell)\.exe|(exe|ps1|vbs|bat|js)|(https?://)|(cscript|wscript|mshta|rundll32|regsvr32)</field>
    <EXCLUSIONS HERE>
    <description>Ben - suspicious registry run key added</description>
    <mitre>
      <id>T1547.001</id>
    </mitre>
  </rule>
</group>
```

This detection rule looks at the \CurrentVersion\Run key for suspicious entries such as interpreters like cmd or powershell, file extensions like exe or ps1, remote connection with http/https, and commonly abused LOLBins such as cscript and wscript. Some applications like OneDrive will register legitimate run keys so it is important to exclude any expected additions to this key with negate="yesy" to avoid alert fatigue. The detection is mapped to MITRE's [Registry Run Keys](https://attack.mitre.org/techniques/T1547/001/) sub technique. 

## Analyst Investigation
If an analyst receives an alert from the above detection rule, they should inspect the win.eventdata.details field to determine whether or not the added value was benign or not. If it doesn't match an expected list, they should investigate which user created it and how it was created (parent image/command line). 

## False Positives
Browsers such as Edge and Applications like OneDrive and Microsoft Teams have historically been expected to register run keys to enable them to start when a user logs in. Some environments may also register security tools to run whenever a user logs in to help keep them secure. 

## Limitations
A notable limitation is that if an attacker is able to tamper with Sysmon, then visibility into registry events is gone. In addition, the detection is based on regex matching and an attacker could craft a payload that would bypass the signal matching. In addition, without a proper exclusion list this rule is likely to generate large alert volume.
