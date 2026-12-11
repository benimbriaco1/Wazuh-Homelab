## Attack Description
Scheduled tasks on Windows systems are automated jobs which are configured to run a program, command, or script at set time intervals or after a specific event occurs. Attacker's can use built in scheduled task functionality to establish persistence by creating a scheduled task(s) to repeatedly run malicious code. This could be C2 beaconing, redeploying scripts, and more.

## Attack Scenario
A user on a Windows machine downloads a trojan horse which drops a C2 executable into the hidden AppData directory. The trojan creates a scheduled task to run that malicious executable every 5 minutes by running this command:  
<img width="2168" height="186" alt="image" src="https://github.com/user-attachments/assets/522e5ee3-7313-4f3e-bc1b-ee235ad90a20" />  
Now the attacker's executable will phone home every hour to receive further instructions.

## Detection
To detect this activity, you first need to enable logging for scheduled task operations via:  
<img width="2206" height="108" alt="image" src="https://github.com/user-attachments/assets/0623959e-d411-41b5-aa8a-1778be4b5db8" />  

Then add this detection to Wazuh's /var/ossec/etc/rules/local_rules.xml:

```
```

## Analyst Investigation

## False Positives

## Limitations
