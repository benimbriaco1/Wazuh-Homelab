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

Contains the date, action (block), the interface the traffic came in on, relevant MAC addresses, protocol (UDP), source port, destination port, and more. Editing /var/ossec/etc/ossec.conf on the Linux host to include:
<img width="600" height="150" alt="image" src="https://github.com/user-attachments/assets/79640bd8-c143-42f6-8bc0-1991f55b7139" />  
will start shipping ufw.log logs to the Wazuh Server. 

Then you can add a custom decoder as a parent of the kernel decoder to help manage UFW logs in /var/ossec/etc/decoders/local_decoder.xml:  
```
<decoder name="ufw-custom">
  <parent>kernel</parent>
  <prematch type="pcre2">\[UFW </prematch>
  <regex type="pcre2">\[UFW ([A-Z ]+)\].*SRC=(\S+) DST=(\S+).*PROTO=(\S+)(?: SPT=(\d+) DPT=(\d+))?</regex>
  <order>action, srcip, dstip, protocol, srcport, dstport</order>
</decoder>
```

And then add the following detection rules to /var/ossec/etc/rules/local_rules.xml:  

```
<group name="ufw,network_fail">
  <rule id="100010" level="3">
    <decoded_as>kernel</decoded_as>
    <match>[UFW BLOCK]</match> 
    <description>UFW block: $(srcip):$(srcport) to $(dstip):$(dstport)</description>>
  </rule>
</group>

<group name="ufw,network_fail">
  <rule id="100011" level="12" frequency="6" timeframe="5">
    <if_matched_sid>100010</if_matched_sid>
    <same_srcip />
    <description>Ben - potential Nmap scan from $(srcip)</description>
    <mitre>
      <id>T1595</id>
    </mitre>
  </rule>
</group>
```
A note about the thresholds: ufw rate limits its logging when verbosity is set to low. Meaning, 1000 failed connections could show up as just 10 logs. That is why the threshold is only 6. You can increase verbosity but that can also consequentially dramatically increase log volume from ufw.log.

The first rule is a base rule to log failed network connections. The second rule builds off of that by looking for 10+ failed network connections within 5 seconds from the same source ip address. It is mapped to Mitre's [Active Scanning](https://attack.mitre.org/techniques/T1595/) technique. 

Now when an Nmap scan is ran the detection rule catches it:  
<img width="1656" height="1462" alt="image" src="https://github.com/user-attachments/assets/2dde7b61-9433-4f22-9dff-9b80b07c8ecb" />

## Analyst Investigation
If an analyst were to receive an alert regarding the second detection rule (the possible Nmap scan), they should verify if the scan comes from an expected source, and if it does not then the IP should be blocked. The analyst should also investigate logs to see any other activity arising from the suspicious IP address.

## False Positives
Vulnerability scanners and expected scripts could trigger false positives for this alert. Expected source IP addresses should be tuned out to avoid alert fatigue.

## Limitations
Nmap allows users to scan at slower rates, which takes longer for the scans to complete and potentially bypasses the 5 second threshold. In addition, attacker's can mask their true IP address by using a proxy or VPN, so blocking one IP address may just be a bandaid solution if the attacker can easily switch to a new one.
