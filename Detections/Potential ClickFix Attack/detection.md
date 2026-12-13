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



## Analyst Investigation

## False Positives

## Limitations
