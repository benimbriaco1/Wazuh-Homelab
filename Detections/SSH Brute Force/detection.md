## Attack Description

An SSH brute force attack is an attack where a threat actor attempts to gain unauthorized access to a system by repeatedly attempting to authenticate via SSH using different passwords. A large number of failed SSH attempts from a single source IP or within a short time frame can indicate a brute-force attack. If successful, this attack leaves the threat actor with valid credentials for the victim user.

## Attack Scenario
The attack: an outside attacker attempting an SSH Brute Force attack against a machine.

This attack was simulated by having the Kali Linux VM attack the Ubuntu Desktop VM using [hydra](https://www.kali.org/tools/hydra/), a built in Kali Linux password cracking utility.

To start, I ran: `sudo apt install wordlists` which downloads a compressed rockyou.txt file, containing millions of passwords exposed in the RockYou 2009 Data Breach. 

Usernames are sometimes easy to find. Especially in enterprises, user names commonly follow patterns like first + last name or first initial plus last name, and so on. Usernames can also be found via OSINT, data breaches, and more. For this attack simulation, I will assume the attacker has found a username on their target system to attack. 

For the purposes of my project, I didn't use the millions of passwords in rockyou.txt. Rather I made passwords.txt, and then did `head -n 1000 rockyou.txt > passwords.txt` and then used that file to perform the brute force. Here is the outcome of running the brute force attack on the attacker's side:
<img width="1772" height="266" alt="image" src="https://github.com/user-attachments/assets/6cd84cd7-5a00-43bc-8da0-b08cb53c90c4" />

## Detection 
Looking in Wazuh Dashboard > Threat Intelligence > Threat Hunting, you can see that these SSH failures were logged:
<img width="3436" height="1760" alt="image" src="https://github.com/user-attachments/assets/f860beba-e5bd-461d-b6a0-e76c21ad4fc7" />

And looking in Wazuh Dashboard > Explore > Discover, you can see the event logs:
<img width="3386" height="1666" alt="image" src="https://github.com/user-attachments/assets/aaa13c8f-4668-4b91-a543-f74766b790ef" />

To add a detection rule for SSH brute force attacks, add the following code to /var/ossec/etc/rules/local_rules.xml:

```
<group name="local,sshd, authentication_failed">
  <rule id="5763" level="10" frequency="10" timeframe="60" overwrite="yes">
    <if_matched_sid>5760</if_matched_sid>
    <same_srcip />
    <description>Ben - Possible SSH brute force attack from IP: $(srcip)</description>
    <mitre>
      <id>T1110.001</id>
    </mitre>
  </rule>
</group>
```

This rule is set to fire when 10 SSH authentication failures occur from the same IP address within 60 seconds. It is built off of event's matching rule id 5760 (Wazuh's built in SSH authentication failure rule), and is mapped to MITRE's sub-technique [Brute Force: Password Guessing](https://attack.mitre.org/techniques/T1110/001/). It overwrites the 5763 built in SSH brute force detection, with my own implementation. Without overwriting 5763, only the built in rule was firing and not my custom detection. The overwriting is done via the "overwrite = yes" parameter. 

Now when I launch the same attack from the Kali box, I can see my alert fire:
<img width="2164" height="450" alt="image" src="https://github.com/user-attachments/assets/352715af-3de4-47ce-b829-63dd87e716f4" />
<img width="3448" height="1344" alt="image" src="https://github.com/user-attachments/assets/ce4f9968-7e99-4268-973e-3c07d9ee856d" />



## Analyst Investigation

If an analyst were to receive an alert based on the detection rule above, they should triage by determining if they recognize the source IP the attempts came from. If they don't, they should confirm no attempts were successful and block the source IP from further inbound connections. If any authentication attempts were successful, the victim's device should be immediately isolated from the network, credentials should be reset, and further investigation should be conducted (looking for persistence mechanisms, AV scan, etc)

## False Positives

Authorized pentests, scripts with expired credentials, and different users behind one NAT IP could cause potential false positive alerts

## Limitations

An important limitation of this detection to note is that it will not catch SSH authentication attempts that are spread out over a longer time period, like 24 hours. This could be implemented via a similar rule with adjusted thresholds
