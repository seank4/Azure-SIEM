# Azure SIEM & Threat Detection Lab 🔐☁️

A hands-on Azure-based cybersecurity monitoring environment built with honeypot VMs, Microsoft Sentinel, and Log Analytics to centralize, analyze, and visualize real-world security events using KQL and geographic attack mapping.

---

## 📋 Objective

Set up a cybersecurity monitoring and analysis environment on Azure by deploying a honeypot virtual machine to attract real attack traffic, collecting and centralizing logs through Log Analytics and Microsoft Sentinel, and enriching security event data with geographic location information to build an interactive attack map.

---

## 🗺️ Attack Map Result

<img width="1372" height="643" alt="Attack Map" src="https://github.com/user-attachments/assets/7d70693f-732d-464f-9e41-ea09efe2c262" />


---

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| Microsoft Azure | Resource group, virtual network, and VM setup |
| Microsoft Sentinel | SIEM log ingestion, analysis, and workbook visualization |
| Log Analytics Workspace | Centralized log aggregation and querying |
| KQL (Kusto Query Language) | Security log queries and IP geolocation correlation |
| Azure Workbooks | Attack map visualization using JSON configuration |
| Windows Security Events AMA | Log forwarding connector |

---

## 💡 Skills Demonstrated

- Advanced understanding of SIEM concepts and practical application
- Proficiency in analyzing and interpreting network logs
- Experience writing KQL queries for threat detection and log enrichment
- Enhanced knowledge of network protocols and security vulnerabilities
- Geographic data enrichment and attack visualization
- Critical thinking and problem-solving in a live threat environment

---

## 🔧 Project Walkthrough

### Part 1 — Honeypot Setup (Azure Virtual Machine)

**Created a Windows 10 Virtual Machine**
- Used the Azure portal to provision a Windows 10 VM as the honeypot target

**Configured Network Security**
- Modified the Network Security Group to allow all inbound traffic, exposing the VM to real-world attack attempts

**Disabled Windows Firewall**
- Disabled the firewall after logging into the VM to allow unrestricted inbound traffic and maximize log generation

---

### Part 2 — Log Forwarding & KQL

**Created Log Analytics Workspace**
- Set up a Log Analytics Workspace and integrated it with Microsoft Sentinel for centralized log aggregation

**Connected Security Events**
- Configured the "Windows Security Events via AMA" connector to forward VM logs into Log Analytics

**Queried Logs with KQL**
- Wrote KQL queries to surface insights from security logs, focusing on failed login attempts and suspicious activity

---

### Part 3 — Log Enrichment with Geographic Data

**Imported Geographic Data**
- Imported a CSV file containing IP-to-location mappings as a Sentinel Watchlist to enrich raw logs with geographic context

**Queried Enriched Logs**
- Used KQL to correlate attacker IP addresses with geographic data, identifying the origin countries and regions of incoming attacks

---

### Part 4 — Attack Map Visualization

**Built the Attack Map**
- Created a Workbook in Microsoft Sentinel with a query element configured to display an attack map using a custom JSON layout

**Visualized Attack Locations**
- The finished attack map displays the geographic distribution of security events in real time, making threat patterns immediately visible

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



