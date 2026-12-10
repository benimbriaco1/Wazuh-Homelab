## Attack Description
After attackers compromise an account, one way they may attempt to elevate their privileges is by adding the compromised account, or a different account they own, to a privileged group. In doing such, the account will inherit permissions based on the privileged group it has been added to.

## Attack Scenario. 
This is attack scenario is designed to build off of [New Local User](../New%20Local%20User/Detection.md). In this scenario, there is an Active Directory group named "Helpdesk" which has been misconfigured to be a member of the Domain Admins group:  
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/aeb05290-ede9-4de5-8261-d70401f9e894" />  
There is a user "John Doe" in the group:  
<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/e17ab0d9-414e-4393-ad83-ca586558e247" />  
An attacker manages to compromise the John Doe account and on a domain joined host and runs this command to create a new local user:  

then adds them to the administrators group:



## Detection

## Analyst Investigation

## False Positives 

## Limitations
