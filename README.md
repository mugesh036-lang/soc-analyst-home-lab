"# SOC Analyst Home Lab" 
"# SOC Analyst Home Lab" 
# 🔐 SOC Analyst Home Lab

**A complete Security Operations Center (SOC) lab environment built from scratch to simulate real-world cyber attacks and detection.**

![Lab Status](https://img.shields.io/badge/lab-active-success)
![Splunk Version](https://img.shields.io/badge/Splunk-9.3.0-blue)
![OS](https://img.shields.io/badge/Ubuntu-22.04-orange)

---

## 🎯 Project Objective

Build a fully functional SOC lab to:
- Collect and analyze security telemetry from Windows endpoints
- Create detection rules for brute force attacks
- Simulate real attacker behavior using Kali Linux
- Develop incident response documentation

---

## 🏗️ Lab Architecture

| Component | Role | IP Address |
|-----------|------|-------------|
| **Ubuntu 22.04** | SIEM Server (Splunk Enterprise) | 192.168.56.10 |
| **Windows 10** | Endpoint / Log Source | 192.168.56.20 |
| **Kali Linux** | Attack Simulation Machine | 192.168.56.30 |

### Network Design

┌─────────────────┐
│ VirtualBox │
│ Host-Only Net │
│ 192.168.56.0/24 │
└────────┬────────┘
│
┌────────────────────┼────────────────────┐
│ │ │
▼ ▼ ▼
┌───────────────┐ ┌───────────────┐ ┌───────────────┐
│ Ubuntu │ │ Windows 10 │ │ Kali │
│ Splunk │◄───│ Universal │ │ Hydra/Nmap │
│ SIEM │ │ Forwarder │ │ Attacker │
│ 192.168.56.10 │ │ 192.168.56.20 │ │ 192.168.56.30 │
└───────────────┘ └───────────────┘ └───────────────┘
▲ ▲
└────────────────────┘
Log Forwarding
(Port 9997)


---

## 🛠️ Tools & Technologies

| Category | Tools |
|----------|-------|
| **SIEM** | Splunk Enterprise 9.3.0 |
| **Log Forwarding** | Splunk Universal Forwarder |
| **Endpoint Logging** | Sysmon (SwiftOnSecurity config) |
| **Attack Simulation** | Kali Linux (Hydra, Nmap, Metasploit) |
| **Virtualization** | VirtualBox 7.2.8 |
| **Operating Systems** | Ubuntu 22.04 LTS, Windows 10 |

---

## 📊 Detection Capabilities Implemented

| Attack Type | Detection Method | Windows Event ID | MITRE ATT&CK |
|-------------|------------------|------------------|--------------|
| Brute Force | Failed login threshold alert | 4625 | T1110.001 |
| RDP Attacks | Failed remote logon monitoring | 4625 | T1021.001 |
| SMB Attacks | Network logon failure detection | 4625 | T1110.002 |
| Process Anomalies | Sysmon process tracking | 4688 | T1059 |

---

## 🔍 Sample Detection Rule

### Brute Force Alert (Splunk SPL)

```spl
index=main EventCode=4625
| stats count by src_ip, dest_ip, user
| where count > 5
| table src_ip, dest_ip, user, count

🚨 Attack Simulation & Results
Simulated Attack: SMB Brute Force
Command executed from Kali:

bash
hydra -l administrator -p wrongpassword smb://192.168.56.20
Resulting Windows Events:

4625 (Failed logon) × 10 attempts

Source IP: 192.168.56.30

Logon Type: 3 (Network)

Splunch Search Results
spl
index=main EventCode=4625
| stats count by src_ip, dest_ip
Output:

text
src_ip          dest_ip        count
192.168.56.30   192.168.56.20   10
