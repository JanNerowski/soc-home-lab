# SOC Home Lab - Wazuh, Active Response & Shuffle Cloud

[English](README.md) | [Polski](README.pl.md)

Praktyczny lab domowy symulujący środowisko Active Directory (`soclab.local`) monitorowane za pomocą **Wazuha** i **Sysmona**, z automatycznym blokowaniem IP przez **Active Response** oraz wysyłką alertów na **Discorda** przez **Shuffle Cloud**.

## Środowisko labowe
* **Sieć** - **NAT Network** w VirtualBox (`10.10.10.0/24`), oddzielająca maszyny labowe od sieci domowej przy zachowaniu wyjścia do internetu na potrzeby aktualizacji i webhooków Shuffle Cloud.
* **Kontroler domeny (`DC01`)** - `10.10.10.20` (`soclab.local`), Windows Server 2022 Build 20348 x64 (`SMBv1:None`), agent Wazuh + Sysmon
* **SIEM (`wazuh-server`)** - Wazuh Manager & Dashboard
* **Maszyna atakująca** - Kali Linux (`nxc`/NetExec, `evil-winrm`, `hydra`)
* **SOAR** - Shuffle Cloud (trigger webhook -> HTTP POST do Discorda)

## Struktura repozytorium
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

## Co zostało zbudowane i przetestowane

### 1. Konfiguracja Active Directory, telemetria i Sysmon
* Skonfigurowałem domenę `soclab.local` na `DC01`: utworzyłem grupy dla administratorów i użytkowników, ustawiłem politykę (GPO) oraz dodałem konta administratora i standardowego użytkownika (m.in. `j.kowalski`, używane w testach brute-force).
* Zainstalowałem agenta Wazuh na `DC01` oraz Sysmona, żeby zbierać zdarzenia uruchamiania procesów obok standardowych logów Security Windows.
* Potwierdziłem napływ zdarzeń w Wazuh Dashboardzie (`Threat Hunting -> Events`).

### 2. Reguła brute-force / password spraying (`100002`) i Active Response
* Dopisałem własną regułę `100002` w `/var/ossec/etc/local_rules.xml` (`level="12"`, `frequency="5"`, `timeframe="60"`, na bazie `60122` z tego samego `win.eventdata.ipAddress`, MITRE ATT&CK `T1110`).
* **Problem z Hydrą:** Pierwsza próba przez `hydra -l j.kowalski -P /usr/share/wordlists/rockyou.txt smb://10.10.10.20` zwróciła błąd `[ERROR] invalid reply from target smb://10.10.10.20:445/`, ponieważ `DC01` to Windows Server 2022 z wyłączonym SMBv1 (`SMBv1:None`).
* **Działający test z NetExec (`nxc`):** Przeszedłem na `nxc`, który natywnie obsługuje SMBv2/SMBv3, i puściłem pierwsze 10 haseł z `rockyou.txt`:
  ```bash
  head -n 10 /usr/share/wordlists/rockyou.txt > /tmp/test_pass.txt
  nxc smb 10.10.10.20 -u j.kowalski -p /tmp/test_pass.txt --continue-on-success
  ```
* Skonfigurowałem **Wazuh Active Response** w `/var/ossec/etc/ossec.conf` (`win-firewall-drop` przez `netsh.exe`, `timeout_allowed=yes`, `location=local`, `rules_id=100002`, `timeout=300` sekund).
* **Weryfikacja:**
  * W Wazuh Dashboardzie (`DC01`): seria błędnych logowań (`60122`, level `5`) wyzwoliła regułę `100002` (level `12`), a zaraz potem zadziałały reguły `657` (`active-response/bin/netsh.exe - add`) oraz `92043` (`Netsh used to add firewall rule`).
  * Z Kali Linuxa: druga próba `nxc` nie dostała odpowiedzi, a `ping 10.10.10.20` pokazał `100% packet loss` (88 wysłanych pakietów, 0 odebranych) podczas trwania 5-minutowej blokady.

### 3. Reguła WinRM / lateral movement (`100003`)
* Dopisałem własną regułę `100003` w `/var/ossec/etc/local_rules.xml` (`level="8"`, `if_sid` `61603`, dopasowanie `win.eventdata.image` do `(?i)wsmprovhost\.exe$`, MITRE ATT&CK `T1021.006`).
* Przetestowałem ją z Kali przy użyciu `evil-winrm` i potwierdziłem, że reguła `100003` odpala się po starcie `wsmprovhost.exe`.

### 4. Integracja z Shuffle Cloud i Discordem
* Dodałem blok `<integration>` w `/var/ossec/etc/ossec.conf` kierujący alerty z reguły `100003` do Shuffle Cloud (`alert_format=json`). Prawdziwe linki webhooków w `wazuh/ossec_integration.xml` zastąpiłem placeholderami.
* Zbudowałem workflow `Wazuh - WinRM (100003)` w Shuffle Cloud: `Trigger 100003` -> `Http 1`.
* Skonfigurowałem `Http 1` jako żądanie `POST` na webhook Discorda z nagłówkiem `Content-Type: application/json` i body zapisanym w `shuffle/discord_payload.json`.
* Potwierdziłem wykonanie w Shuffle Cloud (status `204` z Discorda) oraz pojawienie się wiadomości na kanale Discord.

## Zrzuty ekranu

### nxc brute-force i blokada Active Response
![nxc brute-force i blokada Active Response](screenshots/nxc_bruteforce_active_response.png)

### Alert Wazuh 100002 i Active Response
![Alert Wazuh 100002 i Active Response](screenshots/wazuh_alert_100002_and_active_response.png)

### Alert Wazuh 100003 (WinRM)
![Alert Wazuh 100003](screenshots/wazuh_alert_100003.png)

### Shuffle Cloud Workflow (Build)
![Shuffle Cloud Workflow](screenshots/shuffle_workflow_build.png)

### Shuffle Cloud Run
![Shuffle Cloud Run](screenshots/shuffle_webhook_exec.png)

### Powiadomienie na Discordzie
![Alert na Discordzie](screenshots/discord_notification.png)

## Roadmap
- [ ] **Segmentacja sieci z OPNsense (`FW01`)** - podział płaskiej sieci labowej na osobne sieci Internal Network: `CORP` (`10.10.10.0/24`), `SOC` (`10.10.20.0/24`) i `ATTACK` (`10.10.30.0/24`) oraz karta **Host-Only** do wygodnego dostępu do Wazuh Dashboardu.
- [ ] **IDS/IPS (Suricata)** - uruchomienie Suricaty na OPNsense i przesyłanie logów firewalla/IDS przez syslog do Wazuha w celu korelacji zdarzeń sieciowych z hostowymi.
- [ ] **Active Response na poziomie firewalla** - blokowanie IP atakującego bezpośrednio na OPNsense przez API/Shuffle (obok obecnej blokady lokalnej `netsh.exe`).