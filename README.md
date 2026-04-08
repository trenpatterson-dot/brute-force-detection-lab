# 🔐 Brute Force Attack Detection Lab

A hands-on cybersecurity home lab simulating an SSH brute force attack and detecting it using a SIEM. This project demonstrates the full attack → detection → response workflow used by SOC analysts daily.

---

## 🧰 Tools & Technologies

| Tool | Role |
|---|---|
| Kali Linux | Attacker machine |
| Ubuntu | Target machine |
| Hydra v9.6 | Brute force attack tool |
| Wazuh SIEM | Alert detection & log analysis |
| Wireshark | Network packet capture |
| VMware Workstation Pro | Virtualization platform |

---

## 🖥️ Lab Environment

```
┌─────────────────────┐        SSH Port 22        ┌─────────────────────┐
│    Kali Linux       │ ─────────────────────────► │      Ubuntu         │
│  192.168.64.133     │                             │  192.168.64.130     │
│  (Attacker)         │                             │  (Target)           │
└─────────────────────┘                             └─────────────────────┘
                                                              │
                                                              ▼
                                                    ┌─────────────────────┐
                                                    │   Wazuh SIEM        │
                                                    │   (Detection)       │
                                                    └─────────────────────┘
```

---

## 📋 Project Objectives

- Simulate a real-world SSH brute force attack in a safe lab environment
- Detect the attack using a SIEM (Wazuh) and analyze generated alerts
- Capture and analyze attack traffic using Wireshark
- Document findings in a professional incident report
- Map attack behavior to the MITRE ATT&CK framework

---

## 🔬 Lab Walkthrough

### Phase 1 — Network Connectivity
Verified Kali and Ubuntu could communicate over the network using ping.
Result: 29 packets transmitted, 0% packet loss.

![Ping Test](screenshots/01_ping_test.png)

---

### Phase 2 — Target Setup
Installed and enabled OpenSSH Server on Ubuntu to create a target service for the attack.

![SSH Install](screenshots/02_ssh_install.png)

---

### Phase 3 — Wireshark Setup
Launched Wireshark on Kali and applied a display filter (`tcp.port == 22`) to isolate SSH traffic during the attack.

![Wireshark Filter Ready](screenshots/03_wireshark_filter_ready.png)

---

### Phase 4 — Brute Force Attack
Used Hydra to launch a brute force attack against Ubuntu's SSH service with a custom password list.

**Command used:**
```bash
hydra -l tren -P ~/passwords.txt ssh://192.168.64.130
```

Wireshark captured the rapid TCP connections on port 22 in real time.

![Wireshark Capturing Attack](screenshots/04_wireshark_attack_capture.png)

![Hydra Attack Output](screenshots/05_hydra_attack.png)

---

### Phase 5 — SIEM Detection
Wazuh detected and alerted on the attack automatically. The SIEM mapped the activity to the MITRE ATT&CK framework under **Password Guessing** and **SSH**.

![Wazuh Dashboard](screenshots/06_wazuh_dashboard.png)

![Wazuh Events](screenshots/07_wazuh_events.png)

---

## 🚨 Detection Results

| Field | Value |
|---|---|
| SIEM Tool | Wazuh |
| Rule ID | 5760 |
| Rule Description | sshd: authentication failed |
| Alert Level | 5 |
| Total Alerts | 10 |
| MITRE ATT&CK Mapping | Password Guessing, SSH |
| Successful Logins | 0 |

---

## 📄 Incident Report

A full incident report documenting the attack timeline, findings, and remediation recommendations is included in this repository.

📎 [View Incident Report](Incident_Report_SSH_BruteForce.docx)

---

## 🛡️ Recommended Remediation

- Install **fail2ban** to auto-block IPs after repeated failed logins
- Disable **password-based SSH** and switch to key-based authentication
- Disable **root SSH login** in `/etc/ssh/sshd_config`
- Configure **Wazuh active response** to automatically block brute force IPs
- Monitor for **Rule ID 5763** — Wazuh brute force threshold alert

---

## 📁 Repository Structure

```
brute-force-detection-lab/
├── README.md
├── Incident_Report_SSH_BruteForce.docx
└── screenshots/
    ├── 01_ping_test.png
    ├── 02_ssh_install.png
    ├── 03_wireshark_filter_ready.png
    ├── 04_wireshark_attack_capture.png
    ├── 05_hydra_attack.png
    ├── 06_wazuh_dashboard.png
    └── 07_wazuh_events.png
```

---

## 👨‍💻 About

**Tren Patterson**  
Cybersecurity Student — Bellevue University (Expected 2026)  
Transitioning into SOC / Security Analyst roles  

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://www.linkedin.com/in/tren-patterson-b7a3b48b)
