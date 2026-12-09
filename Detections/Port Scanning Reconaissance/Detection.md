## Attack Description
Many attacks begin with reconnaissance, where an attacker gathers information about a target to plan their next steps. One way to gather information about a target device or network is through port scanning. A port scan can reveal open ports, running services, and active hosts, providing insight into the target's environment and potential attack surfaces. 

## Attack Scenario
Nmap is one of the most popular network/port scanning tools used because it is open source and has a wide range of capabilities. To simulate an attacker attempting to conduct a port scan against a target, I ran this command on my Kali box:  
`nmap -sS --top-ports 1000 192.168.0.10 192.168.0.251 192.168.0.106`  
which does a stealth (SYN) scan of the top 1000 ports on my Windows Server, Windows Client, and Linux Client VMs. The output for the Windows Server:  
<img width="500" height="240" alt="image" src="https://github.com/user-attachments/assets/a616b937-8925-44dd-b69c-b1c7148faf42" />  
Is sufficient enough for an attacker to deduce that this is a Domain Controller. The output for the client VMs:  
<img width="500" height="240" alt="image" src="https://github.com/user-attachments/assets/9fd4ab9a-d0f3-45fc-b53e-b46b468fae6f" />  
shows msrpc open on the Windows client and SSH open on the Linux client.

## Detection

## Analyst Investigation

## False Positives

## Limitations
