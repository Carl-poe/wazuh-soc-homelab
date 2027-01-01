# Wazuh SIEM SOC Homelab

A hands-on blue-team homelab documenting detection engineering, alert triage, MITRE ATT&CK mapping, compliance alignment, and sanitized forensic evidence using Wazuh SIEM.

## Lab Architecture

| Component | Hostname / Role | IP Address | Notes |
| :--- | :--- | :--- | :--- |
| **SIEM Manager** | Wazuh OVA | `192.168.56.101` | Host-Only network |
| **Monitored Endpoint** | `Kali-Target` (Agent `001`) | `192.168.56.102` | `sshd` logs via `journald` |

## Completed & Planned Labs

| Lab | Scenario | MITRE ATT&CK | Key Wazuh Rules | Status |
| :--- | :--- | :--- | :--- | :--- |
| [Lab 01: SSH Brute-Force Detection & Triage](labs/01-ssh-brute-force/README.md) | Simulated repeated failed SSH logins against a non-existent user (`hacker`) | `T1110` (Brute Force) | `5710`, `5712`, `2502` | Complete |
| [Lab 02: File Integrity Monitoring (FIM)](labs/02-fim/) | Real-time FIM (`syscheck`) on `/opt/soc-fim-test` (`api_keys.env`, `config.conf`) + `sudo` correlation | `T1548.003` (Abuse Elevation Control Mechanism: Sudo) | `554`, `550`, `553`, `5402` | Complete | | File Integrity Monitoring (FIM) or SSH Compromise Correlation | *(TBD)* | *(TBD)* | Planned |

## Repository Structure

```text
wazuh-soc-homelab/
├── README.md
└── labs/
    ├── 01-ssh-brute-force/
    │   ├── README.md
    │   └── evidence/
    │       ├── rule-5712-alert.json
    │       └── ssh-brute-force-events.csv
    └── 02-fim/
        ├── README.md
        ├── alerts/
        │   ├── rule-550-alert.json
        │   ├── rule-553-alerts.json
        │   └── rule-554-alerts.json
        ├── exports/
        │   └── events-2026-12-27T14_27_55.680Z.csv
        └── screenshots/
            ├── alerts1.png
            ├── alerts2.png
            └── alerts3.png
