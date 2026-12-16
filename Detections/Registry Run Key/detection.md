## Attack Description
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run is a Windows Registry Key that is used to automatically run a program or command when a user logs on. Creating values in the Run key is a common technique that attacker's use for persistence, as it runs programs/commands without any user interaction and survives a reboot. 

## Attack Scenario
John Doe is checking his email and sees a new message regarding an invoice from a client. Not looking carefully at the sending domain, he downloads a zip file and runs a file named "Invoice_20261206.pdf.exe" which uses reg.exe to create a value in the Run key that launches a remote access tool every time the user logs on. 

Example with notepad.exe as the remote tool:  
<img width="1592" height="372" alt="image" src="https://github.com/user-attachments/assets/21916e67-0be3-48d9-9fc7-1459e83c3cd0" />
Now when the affected user logs on:  
<img width="2558" height="1574" alt="image" src="https://github.com/user-attachments/assets/f656e374-88e4-4842-a67b-27065589de71" />

## Detection

## Analyst Investigation

## False Positives

## Limitations
