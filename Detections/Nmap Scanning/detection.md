## Attack Description
Many attacks begin with reconnaissance, where an attacker gathers information about a target to plan their next steps. One way to gather information about a target device or network is through port scanning. A port scan can reveal open ports, running services, and active hosts, providing insight into the target's environment and potential attack surfaces. Nmap is one of the most popular network/port scanning tools used because it is open source and has a wide range of capabilities.

## Attack Scenario
An attacker on a kali linux machine runs the following command:    
`nmap -sS --top-ports 1000 192.168.1.176`  
which does a stealth (SYN) scan of the top 1000 ports on my Linux Client VM. The output:  
<img width="1138" height="402" alt="image" src="https://github.com/user-attachments/assets/c4751008-4d88-4751-8a61-8eec95f7472f" />
reveals the target is up and running both ssh and http (web) services. Although it generates more noise, the attacker also tries an aggressive scan with -A:  
<img width="1732" height="1192" alt="image" src="https://github.com/user-attachments/assets/23b8904e-b53f-4946-9036-acc02c76a142" />  
which reveals the precise versions of services running and the network distance the target is from the attacker. This information gathered helps the attacker plan out their next steps.

## Detection
To detect this reconnaissance activity, you can use /var/log/ufw.log which is the log file for Linux's built-in uncomplicated firewall (ufw) tool. If logging is enabled (`sudo ufw logging on
`), the ufw service will write network traffic events to ufw.log. An example entry:

`2026-12-16T14:23:07.798282-05:00 LinuxClient kernel: [UFW BLOCK] IN=ens18 OUT= MAC=33:33:00:00:00:0c:04:a2:22:b6:60:c6:86:dd SRC=fe80:0000:0000:0000:06a2:22ff:feb6:60c6 DST=ff02:0000:0000:0000:0000:0000:0000:000c LEN=473 TC=0 HOPLIMIT=10 FLOWLBL=618140 PROTO=UDP SPT=47672 DPT=1900 LEN=433 `  

Contains the date, action (block), the interface the traffic came in on, relevant MAC addresses, protocol (UDP), source port, destination port, and more. 

## Analyst Investigation

## False Positives

## Limitations
