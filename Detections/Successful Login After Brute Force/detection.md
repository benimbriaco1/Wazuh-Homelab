## Attack Description
If an attacker conducts a successful brute force attack, they are rewarded with a set of credentials which can subsequently be used as a means of initial access. This detection scenario is a continuation of [SSH Brute Force](https://github.com/benimbriaco1/Wazuh-Homelab/blob/main/Detections/SSH%20Brute%20Force/Detection.md).

## Attack Scenario
An attacker has prepared a wordlist to use for an SSH brute force attack against a linux host. They conduct the attack using hydra:  
<img width="860" height="70" alt="image" src="https://github.com/user-attachments/assets/7bd465cb-9806-45da-8c60-ba03bd78635a" />

And the attack is successful, returning a valid password:  
<img width="1066" height="66" alt="image" src="https://github.com/user-attachments/assets/1ea3e32d-e41c-4fa8-a725-a91358d2437a" />  

With this set of credentials, the attacker can attempt to directly login to the host via ssh or can attempt to use the same credentials to login elsewhere (credential stuffing).

## Detection

To detect an SSH brute force attack followed by a successful authentication/login, add this detection rule to /var/ossec/etc/rules/local_rules.xml:

```
<group name="local,sshd,brute_force authentication_success">
  <rule id="100008" level="13" timeframe="300">
    <if_sid>5715</if_sid>
    <if_matched_sid>5763</if_matched_sid>
    <same_srcip />
    <description>Ben - SSH brute force attack followed by success from IP: $(srcip)</description>
    <mitre>
      <id>T1110.001</id>
    </mitre>
  </rule>
</group>
```
This rule is built around rule id = 5715, which is Wazuh's built in rule for "sshd: authentication success" and rule id = 5763, which is my version of the SSH brute force detection (See [SSH Brute Force](https://github.com/benimbriaco1/Wazuh-Homelab/blob/main/Detections/SSH%20Brute%20Force/Detection.md)). It looks for a successful ssh login (5715) within 300 seconds of a potential brute force attack (5763), indicating that an attacker was successful at obtaining a user's password and managed to login with it, where the attack and login came from the same source IP. It is mapped to Mitre's sub-technique of [password guessing](https://attack.mitre.org/techniques/T1110/001/). 

Now when an attacker attempts the same attack, the detection rule fires:  
<img width="3436" height="162" alt="image" src="https://github.com/user-attachments/assets/c30762e5-4fc8-4063-a677-3438de4bcbd1" />  
<img width="1690" height="120" alt="image" src="https://github.com/user-attachments/assets/7eece140-f211-4106-bde7-d4757263cb30" />

## Analyst Investigation
If an analyst receives this alert, they should instruct/aid the affected user to revoke any active sessions, reset their password, and ensure MFA is enabled. The analyst should also investigate what activity the attacker may have accomplished after successfully logging in. For the future - enforcing MFA, rate-limiting login attempts, and implementing conditional access policies are steps that can be taken to prevent this attack in the future. 

## False Positives
False positives for this detection could include legitimate users repeatedly typing incorrect passwords and eventually succeeding, or shared infrastructure such as a jump box where multiple people can attempt logins from the same source IP address. 

## Limitations
Attackers could bypass this detection by conducting the brute force attack from one ip address, and attempting a login from a different IP address. This can be done by using a separate device or different VPN servers. 
