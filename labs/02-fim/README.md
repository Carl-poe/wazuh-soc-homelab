# Lab 02: File Integrity Monitoring (Wazuh Syscheck)

Real-time File Integrity Monitoring (FIM) validation on `Kali-Target` using Wazuh Syscheck, covering file creation, checksum modification, and file deletion alongside correlated `sudo` activity.

## Environment
- **Wazuh SIEM / Manager:** `wazuh-server` (`192.168.56.101`)
- **Monitored Host:** `Kali-Target` (Agent `001`, `192.168.56.102`)
- **Index:** `wazuh-alerts-4.x-2026.12.27`
- **Monitored Path:** `/opt/soc-fim-test` (`realtime` mode)

## Evidence Bundle
| File | Rule | Event | Target Path | Alert ID |
| :--- | :--- | :--- | :--- | :--- |
| `exports/events-2026-12-27T14_27_55.680Z.csv` | Bulk export | 1,847 rows (90 `Kali-Target`, 5 FIM hits) | Lab window (`Dec 26–27, 2026`) | — |
| `alerts/rule-554-alerts.json` | `554` (Level 5) | File added (`syscheck_new_entry`) | `/opt/soc-fim-test/api_keys.env` | `1798377578.730863` |
| `alerts/rule-550-alert.json` | `550` (Level 7) | Integrity checksum changed (`syscheck_integrity_changed`) | `/opt/soc-fim-test/config.conf` | `1798377963.740235` |
| `alerts/rule-553-alerts.json` | `553` (Level 7) | File deleted (`syscheck_deleted`) | `/opt/soc-fim-test/api_keys.env` | `1798378204.746979` |

## Key Findings & Triage Notes
- **End-to-end FIM coverage:** Confirmed real-time detection across file addition (`554`), modification (`550`), and deletion (`553`).
- **Checksum & size delta (`config.conf`):** Grew from `16` to `31` bytes (`mtime` `09:11:01` → `13:26:03`), changing MD5 (`4840a8...22f3` → `ebc8f0...6dba`), SHA-1 (`138e6b...d76a` → `e10dc9...5f872`), and SHA-256 (`c1105a...aa83` → `d7f902...5d72`).
- **Hash continuity (`api_keys.env`):** Creation (`554` at `13:19:38`) and deletion (`553` at `13:30:04`) both record `11` bytes and SHA-256 `63b6be6bb64dc04ae2665482477d4320f9bf82385fca5244c2f36464d2e211e5` (with an intermediate `mtime` update to `13:20:58` noted during triage).
- **Privilege correlation:** Correlated FIM changes with `sudo` rule `5402` (`T1548.003`, `/usr/bin/tee -a /opt/soc-fim-test/config.conf`, `kali` → `root`) to establish command attribution.
- **Repository hygiene:** Kept the initial `14_27_55` CSV export and removed duplicate downloads (`_2`, `_3`, `14_33_37`).
