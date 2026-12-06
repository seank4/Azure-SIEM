# Azure SIEM & Threat Detection Lab 🔐☁️

Hands-on Azure lab: a Windows 10 honeypot sends security events to Microsoft Sentinel and Log Analytics. KQL and an IP-location watchlist place failed login attempts on a world map.

---

## 📋 Objective

Deploy a honeypot virtual machine, centralize its logs in Log Analytics and Microsoft Sentinel, and add geographic context so the origin of failed login attempts is visible on an attack map.

---

## 🗺️ Attack Map Result

<img width="1372" height="643" alt="Attack Map" src="https://github.com/user-attachments/assets/7d70693f-732d-464f-9e41-ea09efe2c262" />

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| Microsoft Azure | Resource group, virtual network, and VM |
| Microsoft Sentinel | Ingestion, analysis, and the attack-map workbook |
| Log Analytics Workspace | Central log store and KQL |
| KQL (Kusto Query Language) | Failed-login queries and IP geolocation joins |
| Azure Workbooks | Attack map from a JSON layout |
| Windows Security Events AMA | Forwards VM security events |

---

## 💡 Skills Demonstrated

- Hands-on experience with Microsoft Sentinel, Log Analytics, and KQL
- Collecting Windows security events and reviewing failed login attempts
- Enriching source IPs with a Sentinel watchlist and mapping them in an Azure Workbook

---

## 🔧 Project Walkthrough

### Part 1 — Honeypot Setup (Azure Virtual Machine)

- Provisioned a Windows 10 VM in the Azure portal as the honeypot
- Allowed all inbound traffic on the network security group
- Disabled Windows Firewall on the VM so connection attempts were logged

### Part 2 — Log Forwarding & KQL

- Created a Log Analytics workspace and connected Microsoft Sentinel
- Enabled the Windows Security Events via AMA connector
- Wrote KQL against those logs, focused on failed logins and other suspicious activity

### Part 3 — Log Enrichment with Geographic Data

- Imported an IP-to-location CSV as a Sentinel watchlist
- Joined source IPs to the watchlist in KQL to get country and region

### Part 4 — Attack Map Visualization

- Built a Sentinel workbook with a map element and a custom JSON layout
- The map shows where the collected security events originated

---

## 📐 Architecture Overview

```
Windows 10 VM (Honeypot)
        │
        │ Security Events (AMA Connector)
        ▼
Log Analytics Workspace
        │
        ├── KQL Queries
        │
        ├── Sentinel Watchlist (IP → Location CSV)
        │
        └── Microsoft Sentinel
                │
                └── Attack Map Workbook (JSON)
```

---

## What I'd add next

- The KQL detection queries for failed logins and geographic enrichment
- The workbook JSON for the attack map
- Microsoft Sentinel alert rules based on those queries
