# 💻 Detection Engineering Homelab

![Proxmox VE](https://img.shields.io/badge/Proxmox_VE-E57000?style=flat-square&logo=proxmox&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-005571?style=flat-square)
![Active Directory](https://img.shields.io/badge/Active_Directory-0078D4?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-Mapped-C8102E?style=flat-square)
![Detections](https://img.shields.io/badge/Detection_Rules-10-2ea44f?style=flat-square)

A self-built lab for simulating attacks, writing custom Wazuh detection rules, and documenting how a SOC analyst would respond to them.

## Overview

I repurposed an old HP Envy laptop into a Proxmox VE host and used it to build:

- **5 virtual machines**
- **An Active Directory domain** with domain-joined hosts
- **Centralized logging**, with Wazuh agents forwarding to a central Wazuh server
- **10 custom detection rules**, each mapped to its MITRE ATT&CK technique and backed by proof that it fires

## Repository Guide

| Path | What's inside |
|---|---|
| [`Detections/`](Detections/) | Write-ups for all 10 detection rules |
| [`Setup/`](Setup/) | How the lab was built, including roadblocks and fixes |
| [`Lab-architecture.md`](Lab-architecture.md) | Virtual topology diagram and infrastructure details |

## Anatomy of a Detection

Each rule is mapped to a MITRE ATT&CK technique, and each write-up follows the same structure:

| Section | Covers |
|---|---|
| **Attack Description** | The technique being simulated and detected |
| **Attack Scenario** | Tools used, commands run, and impact |
| **Detection** | Log source setup, the custom Wazuh rule, and proof that it fires |
| **Analyst Investigation** | How a SOC analyst should investigate and remediate the alert |
| **False Positives** | Benign activity that could trigger the rule|
| **Limitations** | Known gaps in the rule and possible improvements |
