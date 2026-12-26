# Lab 01 Incident Report triage

## Environment
- **SIEM Manager:** Wazuh OVA (`192.168.56.101`, Host-Only)
- **Monitored Endpoint:** `Kali-Target` (Agent `001`, `192.168.56.102`)
- **Log Source:** `sshd` via `journald`

## Summary
Simulated repeated failed SSH login attempts against a non-existent user (`hacker`) to validate detection rules, correlation thresholds, MITRE ATT&CK enrichment, and compliance mappings.

## Triage & Disposition
- **Verdict:** Controlled lab activity / benign test (no compromise).
- **Context Checks:** Source IP (`192.168.56.102`) matched the lab target host, targeted account (`hacker`) does not exist, and no follow-on session-open events (`5501`) were observed in the burst.

## Alert & Correlation Details
- **Primary Rule:** `5712` (Level `10`) — *sshd: brute force trying to get access to the system. Non existent user.*
- **Frequency:** `8` events correlated (`previous_output` showed attempts across ports `60308` and `39146`)
- **Supporting Rules:** `5710` (Level 5), `5503` (Level 5), `2502` (Level 10)
- **Alert ID:** `1798046305.333123` (`wazuh-alerts-4.x-2026.12.23`)
- **Raw Log:** `Dec 23 17:18:23 kali sshd-session[24651]: Failed password for invalid user hacker from 192.168.56.102 port 39146 ssh2`

## Threat & Compliance Mapping
- **MITRE ATT&CK:** `T1110` — Brute Force (*Credential Access*)
- **NIST 800-53:** `SI.4`, `AU.14`, `AC.7`
- **PCI DSS:** `11.4`, `10.2.4`, `10.2.5`
- **GDPR:** `IV_35.7.d`, `IV_32.2`
- **HIPAA:** `164.312.b`
- **TSC (SOC 2):** `CC6.1`, `CC6.8`, `CC7.2`, `CC7.3`

## Artifacts & Screenshots
- Evidence: [rule-5712-alert.json](labs/01-ssh-brute-force/evidence/rule-5712-alert.json), [ssh-brute-force-events.csv](labs/01-ssh-brute-force/evidence/ssh-brute-force-events.csv)
- Screenshots:
  - ![Events Table](labs/01-ssh-brute-force/screenshots/events-table.jpg)
  - ![Document Details](labs/01-ssh-brute-force/screenshots/document-details-top.png)
  - ![MITRE and Compliance Fields](labs/01-ssh-brute-force/screenshots/document-details-mitre.jpg)

## Containment & Remediation Recommendations
1. **Harden authentication first:** Disable SSH password authentication where key-based auth is feasible, and restrict port `22` to approved management IPs or a VPN/bastion.
2. **Tune automated response second:** Only enable Wazuh Active Response (`firewall-drop`) or `fail2ban` after baselining admin source IPs to avoid self-inflicted lockouts.
