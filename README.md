# SOC Home Lab - Wazuh, Active Response & Shuffle Cloud

[English](README.md) | [Polski](README.pl.md)

A practical home lab simulating an Active Directory environment (`soclab.local`) monitored with **Wazuh** and **Sysmon**, with automated IP blocking via **Active Response** and alert forwarding to **Discord** through **Shuffle Cloud**.

## Lab Environment
* **Network** - VirtualBox **NAT Network** (`10.10.10.0/24`) separating the lab machines from the home network while keeping outbound internet access for updates and Shuffle Cloud webhooks.
* **Domain Controller (`DC01`)** - `10.10.10.20` (`soclab.local`), Windows Server 2022 Build 20348 x64 (`SMBv1:None`), Wazuh agent + Sysmon
* **SIEM (`wazuh-server`)** - Wazuh Manager & Dashboard
* **Attacker** - Kali Linux (`nxc`/NetExec, `evil-winrm`, `hydra`)
* **SOAR** - Shuffle Cloud (webhook trigger -> HTTP POST to Discord)

## Repository Structure
```text
├── README.md
├── README.pl.md
├── wazuh/
│   ├── local_rules.xml
│   └── ossec_integration.xml
├── shuffle/
│   └── discord_payload.json
└── screenshots/
    ├── nxc_bruteforce_active_response.png
    ├── wazuh_alert_100002_and_active_response.png
    ├── wazuh_alert_100003.png
    ├── shuffle_workflow_build.png
    ├── shuffle_webhook_exec.png
    └── discord_notification.png
```

## What Was Built & Tested

### 1. Active Directory setup, telemetry & Sysmon
* Set up the `soclab.local` domain on `DC01`: created administrator and user groups, configured a Group Policy (GPO), and added dedicated admin and standard user accounts (including `j.kowalski` used in the brute-force tests).
* Deployed the Wazuh agent on `DC01` and installed Sysmon to collect process creation events alongside standard Windows Security logs.
* Verified incoming events in the Wazuh Dashboard (`Threat Hunting -> Events`).

### 2. Brute-force / password spraying rule (`100002`) and Active Response
* Added custom rule `100002` in `/var/ossec/etc/local_rules.xml` (`level="12"`, `frequency="5"`, `timeframe="60"`, matching `60122` from the same `win.eventdata.ipAddress`, MITRE ATT&CK `T1110`).
* **Issue encountered with Hydra:** The initial test using `hydra -l j.kowalski -P /usr/share/wordlists/rockyou.txt smb://10.10.10.20` failed with `[ERROR] invalid reply from target smb://10.10.10.20:445/` because `DC01` runs Windows Server 2022 with SMBv1 disabled (`SMBv1:None`).
* **Working test with NetExec (`nxc`):** Switched to `nxc`, which handles SMBv2/SMBv3 natively, and tested the first 10 passwords from `rockyou.txt`:
  ```bash
  head -n 10 /usr/share/wordlists/rockyou.txt > /tmp/test_pass.txt
  nxc smb 10.10.10.20 -u j.kowalski -p /tmp/test_pass.txt --continue-on-success
  ```
* Configured **Wazuh Active Response** in `/var/ossec/etc/ossec.conf` (`win-firewall-drop` using `netsh.exe`, `timeout_allowed=yes`, `location=local`, `rules_id=100002`, `timeout=300` seconds).
* **Verification:**
  * In Wazuh Dashboard (`DC01`): failed logon events (`60122`, level `5`) triggered rule `100002` (level `12`), immediately followed by rule `657` (`active-response/bin/netsh.exe - add`) and `92043` (`Netsh used to add firewall rule`).
  * From Kali Linux: a second `nxc` run got no response, and `ping 10.10.10.20` showed `100% packet loss` (88 packets transmitted, 0 received) while the 5-minute block was active.

### 3. WinRM / lateral movement rule (`100003`)
* Added custom rule `100003` in `/var/ossec/etc/local_rules.xml` (`level="8"`, `if_sid` `61603`, `win.eventdata.image` matching `(?i)wsmprovhost\.exe$`, MITRE ATT&CK `T1021.006`).
* Tested using `evil-winrm` from Kali and confirmed rule `100003` fires when `wsmprovhost.exe` starts.

### 4. Shuffle Cloud & Discord integration
* Added the `<integration>` block in `/var/ossec/etc/ossec.conf` pointing to Shuffle Cloud (`alert_format=json`, `rule_id=100003`). Real webhook URLs are replaced with placeholders in `wazuh/ossec_integration.xml`.
* Built the `Wazuh - WinRM (100003)` workflow in Shuffle Cloud: `Trigger 100003` -> `Http 1`.
* Configured `Http 1` as a `POST` request to the Discord webhook with header `Content-Type: application/json` and body stored in `shuffle/discord_payload.json`.
* Verified the run in Shuffle Cloud (`204` response from Discord) and confirmed the alert message appeared on the Discord channel.

## Screenshots

### nxc brute-force & Active Response block
![nxc brute-force and Active Response block](screenshots/nxc_bruteforce_active_response.png)

### Wazuh Alert 100002 & Active Response
![Wazuh Alert 100002 and Active Response](screenshots/wazuh_alert_100002_and_active_response.png)

### Wazuh Alert 100003 (WinRM)
![Wazuh Alert 100003](screenshots/wazuh_alert_100003.png)

### Shuffle Cloud Workflow (Build)
![Shuffle Cloud Workflow](screenshots/shuffle_workflow_build.png)

### Shuffle Cloud Run
![Shuffle Cloud Run](screenshots/shuffle_webhook_exec.png)

### Discord Notification
![Discord Alert](screenshots/discord_notification.png)

## Roadmap
- [ ] **Network segmentation with OPNsense (`FW01`)** - split the flat lab subnet into dedicated Internal Networks: `CORP` (`10.10.10.0/24`), `SOC` (`10.10.20.0/24`), and `ATTACK` (`10.10.30.0/24`), plus a **Host-Only** interface for out-of-band Wazuh Dashboard access.
- [ ] **IDS/IPS (Suricata)** - enable Suricata on OPNsense and forward firewall/IDS syslog events to Wazuh to correlate network and host telemetry.
- [ ] **Firewall-level Active Response** - block attacker IPs directly on OPNsense via API/Shuffle in addition to host-level `netsh.exe`.