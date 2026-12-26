# Wazuh SIEM Complete Lab Project

A hands-on, production-oriented Wazuh SIEM laboratory built by completing a full, structured course. This project covers installation, clustering, detection engineering, threat hunting, automation, dashboards, cloud monitoring, and AI-assisted analysis.

Fully documented with configurations, screenshots, custom rules, and operational notes, designed for learning and portfolio use.

---

## Project Overview

This repository documents a complete journey through a 15-module Wazuh training path and turns it into a reusable lab environment.

### Modules Covered

1. Introduction
2. Environment Preparation
3. Installing and Customizing Wazuh
4. Cluster with Wazuh Servers
5. Malware Detection
6. Threat Hunting
7. Vulnerability Detection
8. Use of IDS
9. Incident Response Automation
10. Alerts and Notifications Configuration
11. Creating Graphs and Dashboards
12. Tool Monitoring
13. Cloud Monitoring
14. Use of AI
15. System Administration

---

## Architecture

![Architecture Diagram](architecture/wazuh-lab-architecture.png)

### Key Components

- Multi-node Wazuh Cluster (Master + Workers)
- Wazuh Indexer & Dashboard
- Linux and Windows Agents
- IDS Integration (Suricata / Zeek)
- Active Response & Automation
- Multi-channel Alerting
- Custom Dashboards
- Cloud Monitoring
- AI Enrichment Layer

---

## Repository Structure

```text
wazuh-siem-lab/
├── docs/                  # Detailed notes for every module
├── labs/                  # Lab folders with configs and evidence
├── configs/               # Custom configurations, rules, and decoders
├── scripts/               # Automation and active response scripts
├── screenshots/           # Screenshots organized by module
|__ architecture/          # Architecture diagrams
```

---

## Getting Started

### Prerequisites

- Virtualization platform (VMware, VirtualBox, Proxmox, or KVM)
- Recommended resources: 16–32 GB RAM and 4+ CPU cores for the full lab
- Basic Linux knowledge

### How to Use This Repository

1. Start with the documentation in the `docs/` folder, beginning with Module 1.
2. Follow the detailed checklists inside each module.
3. Use the provided configurations and scripts as references.
4. Refer to screenshots for visual guidance.

---

## Documentation

| Module | Documentation |
|---|---|
| 01 - Introduction | `docs/01-introduction.md` |
| 02 - Environment Preparation | `docs/02-environment-preparation.md` |
| 03 - Installing and Customizing Wazuh | `docs/03-installing-and-customizing-wazuh.md` |
| 04 - Cluster with Wazuh Servers | `docs/04-cluster-with-wazuh-servers.md` |
| 05 - Malware Detection | `docs/05-malware-detection.md` |
| 06 - Threat Hunting | `docs/06-threat-hunting.md` |
| 07 - Vulnerability Detection | `docs/07-vulnerability-detection.md` |
| 08 - Use of IDS | `docs/08-use-of-ids.md` |
| 09 - Incident Response Automation | `docs/09-incident-response-automation.md` |
| 10 - Alerts and Notifications | `docs/10-alerts-and-notifications.md` |
| 11 - Graphs and Dashboards | `docs/11-creating-graphs-and-dashboards.md` |
| 12 - Tool Monitoring | `docs/12-tool-monitoring.md` |
| 13 - Cloud Monitoring | `docs/13-cloud-monitoring.md` |
| 14 - Use of AI | `docs/14-use-of-ai.md` |
| 15 - System Administration | `docs/15-system-administration.md` |

---

## Key Skills Demonstrated

- Wazuh multi-node cluster deployment
- Custom rules and decoders creation
- File Integrity Monitoring (FIM) and Malware Detection
- Vulnerability Detection
- IDS integration and event correlation
- Incident Response Automation (Active Response)
- Alerting and notification pipelines
- Custom dashboard development
- Cloud and tool log monitoring
- Practical AI use cases with SIEM

---

## Medium Series

This project is also published as a practical series on Medium.

- **Part 1:** Introduction to Wazuh *(https://medium.com/@MS-Cyberknight/how-to-prepare-the-perfect-environment-for-a-wazuh-siem-lab-9e549ae51c9f)*
- **Part 2:** Setting up Wazuh from Scratch *(https://medium.com/@MS-Cyberknight/how-to-prepare-the-perfect-environment-for-a-wazuh-siem-lab-9e549ae51c9f)*
- **Part 3:** Building the Cluster *(Comming soon)*
- **Part 4:** Detection Engineering & Threat Hunting
- **Part 5:** Automation, Dashboards & AI

*Links will be updated as articles are published.*

---

## Screenshots

Important screenshots are available in the `screenshots/` folder, organized by module number.

---

## License

This project is created for educational and portfolio purposes.

Wazuh is licensed under the GNU General Public License v2.0 (GPL-2.0).
