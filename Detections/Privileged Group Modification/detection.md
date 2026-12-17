## Attack Description
If an attacker manages to gain sufficient permissions inside an environment, they can add an account they control to a privileged group for an elevated backup/fallback option. The account added will inherit associated permissions, and this is a technique for both privilege escalation and persistence.

## Attack Scenario
John Doe belongs to the domain admin group, but his account is compromised in a social engineering scam. The attacker has remote access to his machine and is able to create a local account:
<img width="872" height="162" alt="image" src="https://github.com/user-attachments/assets/90ffff58-7d5d-41bc-a5e3-d7f9c3301608" />  
And then elevate it to a local Administrator:  
<img width="1180" height="76" alt="image" src="https://github.com/user-attachments/assets/88583c44-94b4-4d7f-a047-2316cac7168c" />

## Detection
To detect this activity, you can use Windows Security Event IDs. A rule to detect suspicious privilege group modification is:  
```
<group name="windows,privileged_group,windows_security">
  <rule id="100013" level="12" timeframe="600">
    <if_sid>60113</if_sid>
    <if_matched_sid>60109</if_matched_sid>
    <field name="win.system.eventID">4728|4732|4756</field>
    <field name="win.eventdata.targetSid" negate="yes">S-1-5-32-545</field>
    <description>Ben - User added to $(win.eventdata.targetUserName) within 10 minutes of account creation</description>
     <mitre>
      <id>T1098.007</id>
    </mitre> 
  </rule>
</group>
```
This detection looks for the following privileged group modification event IDs:   
4728: A member was added to a security-enabled global group. 
4732: A member was added to a security-enabled local group.  
4756: A member was added to a security-enabled universal group.  
It matches if any of the above Event IDs fire within 10 minutes of rule id=60109 which is new account created (event ID 4720). It is mapped to MITRE's sub-technique of [Additional Local or Domain Groups](https://attack.mitre.org/techniques/T1098/007/). It does not fire when a user is added to the built-in user group, SID=S-1-5-32-545. Rule id 60113 is a baseline level 0 alert in Wazuh for Windows Security group modifications.

Now when the same attack is performed, the detection rule fires:  
<img width="3434" height="72" alt="image" src="https://github.com/user-attachments/assets/b75be3c2-483d-40df-92b9-a0caac983c5f" />  
<img width="1652" height="254" alt="image" src="https://github.com/user-attachments/assets/25de54fd-47dd-4acf-aa4a-f723478689eb" />  


## Analyst Investigation
If an analyst were to receive an alert resulting from the detection rule above, they should investigate who performed the operation, and what account was elevated. If the account elevated does not appear authorized/expected, the analyst should work to disable and remove the added account, and investigate the user who performed the action for potential compromise.

## False Positives
The setup detection rules store the user created and the user added to a group in different fields, and there is no way to natively compare two different fields with Wazuh rules. Meaning, this rule fires if a user is created and a privileged group modification event occurs within 10 minutes of each other, without it necessarily being the same user involved. User A could be created while User B could be added to a privileged group within the same 10 minute period.

## Limitations
Attackers who have a strong foothold may wait more than 10 minutes before they create a new user and add it to a privileged group. In addition, this rule focuses on the addition of user's to security groups but an attacker may attempt to have an impact by removing users from groups as well, which this rule does not cover. 
