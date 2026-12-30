# 🛡️ Mini-SOC & Endpoint Management
> **Zero-Trust Home Lab for RMM, SIEM & Automated Incident Response**

![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-Zero--Trust-000000?style=for-the-badge&logo=tailscale&logoColor=white)
![Wazuh](https://img.shields.io/badge/Wazuh-4.14.11-00A9E0?style=for-the-badge&logo=wazuh&logoColor=white)
![MeshCentral](https://img.shields.io/badge/MeshCentral-RMM-1E3A8A?style=for-the-badge&logo=windows&logoColor=white)

**Mini-SOC & Endpoint Management** is a private, self-hosted security and remote administration platform running on a Synology DS224+ NAS. Exposed exclusively over an encrypted **Tailscale** overlay network, the project simulates a complete IT Operations and SecOps workflow: silent software deployment, real-time threat detection, custom rule correlation, and automated endpoint remediation (*Active Response*).

---

## ✨ Main Features

- 🔒 **Zero-Trust Networking:** All services and agent communications run exclusively over **Tailscale** (`100.x.x.x`) with zero public port forwarding.
- 🖥️ **Remote Monitoring & Management (RMM):** Centralized desktop control, terminal access, file browser, and software inventory via **MeshCentral**.
- 📦 **Silent Software Deployment:** Automated PowerShell package installation running as `SYSTEM` (`Run as agent`) with local audit logging and inventory sync.
- 🚨 **SIEM & Threat Detection:** Windows Defender event ingestion, custom XML rule correlation, and centralized search via **Wazuh 4.14.11**.
- ⚡ **Automated Active Response (XDR):** Custom endpoint script execution triggered by high-severity alerts (`62123`, `100100`) to log incidents and automatically terminate unauthorized processes.

---

## 🧪 Validated Experiments

All three core scenarios were executed and verified end-to-end on the managed Windows 11 Pro endpoint (`laptop` / agent `002`):

| Experiment | Platform | Description & Result |
| :--- | :--- | :--- |
| **1. Silent App Deployment** | MeshCentral & Wazuh | Uploaded `npp.8.9.9.Installer.x64.exe` to `C:\Windows\Temp`, ran silently (`/S`), logged to `deploy.log`, and verified **Notepad++ 8.9.9** in both inventories. |
| **2. Antivirus Detection & Response** | Wazuh (`rule.id: 62123`) | Triggered Windows Defender using an inert EICAR test file; Wazuh fired level `12` alerts and executed the custom script, logging `ACTIUNE AUTOMATA`. |
| **3. Automated Process Termination** | Wazuh (`rule.id: 100100`) | Enabled Windows Event ID `4688`, correlated under rule `67027`, and automatically terminated `charmap.exe` using a safe `$killList` allowlist. |

---

## 🗺️ Upcoming Features (Roadmap)

Planned enhancements for future iterations of the lab:

| Feature | Description / Location |
| :--- | :--- |
| **Firewall IP Blocking** | Extend `win_auto_respond.ps1` to automatically add Windows Firewall block rules on repeated brute-force alerts. |
| **Native Dashboard AR Logs** | Format custom script output as standard Wazuh JSON so Active Response actions appear directly under `rule.groups: active_response`. |
| **File Integrity Monitoring (FIM)** | Configure a monitored honeypot directory to trigger real-time alerts on unauthorized file modifications. |

---

## 🛠️ Architecture and Technologies

The infrastructure uses a containerized single-node stack optimized for a **Synology DS224+ (6 GB RAM)** with OpenSearch JVM tuning (`-Xmx1024m`):

| Component | Technologies / Containers Used |
| :--- | :--- |
| **Host & Virtualization** | `Synology DS224+`, `Docker` (Container Manager) |
| **Zero-Trust Network** | `Tailscale` (`100.125.118.37` NAS, `100.89.179.100` endpoint) |
| **RMM Platform** | `ghcr.io/ylianst/meshcentral:latest` (Port `8443`) |
| **SIEM / XDR Stack** | `wazuh-manager:4.14.11`, `wazuh-indexer:4.14.11`, `wazuh-dashboard:4.14.11` (Ports `8444`, `1514`, `1515`) |
| **Automation & Rules** | `PowerShell`, `Wazuh Active Response`, `local_rules.xml`, `Windows Event ID 4688` |

---

## 🚀 Quick Start & Key Commands

### 1. Prerequisites
- A host running **Docker** (e.g., Synology NAS or Linux server)
- **Tailscale** installed and authenticated on both the server and managed endpoints
- Windows endpoints enrolled in **MeshCentral** (`Windows-Workstations`) and **Wazuh** (`WazuhSvc`)

### 2. Verify Containers & Rules (NAS via SSH)
```bash
# 1. Check running containers
sudo docker ps --format "table {{.Names}}\t{{.Status}}"

# 2. Validate Wazuh rule syntax after editing local_rules.xml
sudo docker exec single-node-wazuh.manager-1 /var/ossec/bin/wazuh-analysisd -t

# 3. Restart the Wazuh Manager to apply rule/config changes
sudo docker restart single-node-wazuh.manager-1
```

### 3. Enable Process Creation Auditing (Windows Endpoint)
```powershell
# Enable Event ID 4688 (language-independent GUID)
auditpol /set /subcategory:"{0CCE922B-69AE-11D9-BED3-505054503030}" /success:enable

# Verify Wazuh agent connectivity over Tailscale
Get-Service WazuhSvc
Test-NetConnection 100.125.118.37 -Port 1514
```

### 4. Custom Detection Rule (`local_rules.xml`)
```xml
<group name="local,process_monitor,">
  <rule id="100100" level="10">
    <if_sid>67027</if_sid>
    <field name="win.eventdata.newProcessName" type="pcre2">(?i)charmap\.exe</field>
    <description>Proces suspect detectat: $(win.eventdata.newProcessName)</description>
  </rule>
</group>
```

### 5. Trigger Validation Tests (PowerShell)
```powershell
# 1. Trigger Windows Defender rule 62123 (EICAR test string)
Set-Content -Path "$env:TEMP\eicar_test.txt" -Value 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*'
Start-Sleep -Seconds 10

# 2. Trigger custom rule 100100 (auto-terminated by Active Response)
Start-Process charmap.exe
Start-Sleep -Seconds 10

# 3. Inspect local Active Response log
Get-Content "C:\Users\Public\Desktop\WAZUH_AUTO_RESPONSE.txt"
```

---

## 📄 Documentation

Full technical documentation including architecture details, PowerShell scripts, and all 11 validation screenshots is available in the accompanying PDF report.

> **Security Note:** Before publishing screenshots publicly, redact personal email addresses, local usernames, and private overlay IPs if desired.