# Splunk SIEM for IoT Threat Detection & Intelligence

## Overview

This project demonstrates the use of Splunk Enterprise as a Security Information and Event Management (SIEM) platform for monitoring and analyzing IoT network traffic. Using the RT-IoT2022 dataset, network events are indexed into Splunk and analyzed using Splunk Processing Language (SPL) to identify attack patterns, protocol usage, targeted services, and network behavior.

The project features an interactive dashboard that consolidates key security metrics into a single interface, enabling analysts to monitor attack activity, investigate network behavior, and prioritize threats using a custom Threat Risk Ranking model.

---

## Objectives

- Ingest IoT network traffic into Splunk.
- Analyze malicious network activity using SPL.
- Visualize attack trends and network statistics.
- Identify high-impact attack categories.
- Demonstrate SIEM dashboard development for cybersecurity monitoring.

---

## Dataset

This project uses the **RT-IoT2022 (Real-Time Internet of Things)** dataset to simulate IoT network monitoring and threat detection in Splunk.

The dataset was indexed into the `main` index and analyzed using Splunk Processing Language (SPL) to generate security dashboards and threat intelligence.

**Dataset documentation:** [`dataset.md`](data/dataset.md)

---

## Dashboard

The project includes an interactive Splunk dashboard consisting of:

- Events Overview
  - Total Events
  - Unique Total Attack Types
  - SSH Brute Force Events

- Threat Overview
  - Protocol Distribution
  - Attack Distribution

- Threat Intelligence
  - Service Distribution
  - Attack Distirbution By Protocol
  - Highest Traffic Attack Types
  - Most Targeted Ports

- Attack Analysis
  - Attack Risk Score & Severity
  - Attack Insights

### Dashboard Files

- **dashboard.xml** – Exported Splunk Classic Dashboard containing all visualizations and dashboard configuration.
- **spl/01_events_overview.spl** – SPL queries for dashboard KPIs, including Total Events, Unique Attack Categories, and SSH Brute Force Events.
- **spl/02_threat_overview.spl** – SPL queries for protocol and attack distribution visualizations.
- **spl/03_threat_intelligence.spl** – SPL queries for service distribution, attack distribution by protocol, highest traffic attack types, and targeted ports.
- **spl/04_threat_analysis.spl** – SPL queries for Threat Risk Ranking and Attack Insights analytics.

---

## Dashboard

### Events Overview

![Events Overview](screenshots/01_events_overview.png)

### Threat Overview

![Threat Overview](screenshots/02_threat_overview.png)

### Threat Intelligence

![Threat Intelligence](screenshots/03_threat_intelligence.png)

### Threat Analysis

![Threat Analysis](screenshots/04_threat_analysis.png)

---

## Threat Risk Ranking

A custom Threat Risk Ranking model was developed to prioritize attack categories using normalized event frequency and average network traffic. The resulting score provides a relative ranking of attack impact within the dataset and is intended as a demonstration of threat prioritization rather than an industry-standard severity model.

---

## Key Findings

- Successfully indexed and analyzed **123,117** IoT network events.
- Identified **12** unique attack categories.
- TCP represented the majority of observed network traffic.
- DOS_SYN_Hping generated the highest event volume and network traffic.
- FTP (Port 21) was the most frequently targeted destination port.
- Custom SPL queries were used to generate threat intelligence dashboards and security analytics.

---

## Technologies Used

- Splunk Enterprise
- Splunk Processing Language (SPL)
- RT-IoT2022 Dataset
- CSV
- XML (Dashboard Export)

---

## Repository Structure

```text
Splunk-IoT-Threat-Detection-Dashboard/
│
├── README.md
├── dashboard.xml
│
├── data/
│   ├── dataset.md
│   └── RT_IOT2022.csv
│
├── screenshots/
│   ├── 01_events_overview.png
│   ├── 02_threat_overview.png
│   ├── 03_threat_intelligence.png
│   └── 04_threat_analysis.png
│
└── spl/
    ├── 01_events_overview.spl
    ├── 02_threat_overview.spl
    ├── 03_threat_intelligence.spl
    └── 04_threat_analysis.spl
```

---

## Future Enhancements

- Real-time log ingestion using Splunk Universal Forwarders
- Automated alerting for high-risk attacks
- MITRE ATT&CK framework mapping
- Integration with external threat intelligence feeds
- Machine learning-based anomaly detection

---

## Author

**Sai Aparna Malladi**

GitHub: https://github.com/saiaparnamalladi