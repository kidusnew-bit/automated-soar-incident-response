# Automated SOAR Incident Response

An open-source Security Orchestration, Automation and Response (SOAR) platform designed to automate security alert ingestion, IOC enrichment, incident triage, investigation workflows, and response actions.

## Project Overview

This project demonstrates how security operations teams can reduce manual investigation effort through automation, threat intelligence integration, and centralized incident management.

The platform uses Python as its core orchestration engine, integrating security monitoring platforms, threat intelligence services, and incident response tools.

It is designed to receive alerts from multiple security platforms, normalize alert data, extract indicators of compromise (IOCs), enrich threat intelligence, assess risk, and create structured incidents for analyst investigation.

**Project Status:** Planned

## Project Objectives

- Automate security alert ingestion and processing.
- Integrate multiple security monitoring platforms.
- Extract and enrich indicators of compromise.
- Correlate security events with threat intelligence.
- Implement automated risk scoring and prioritization.
- Integrate with incident management platforms.
- Develop reusable Python-based orchestration workflows.
- Support analyst-driven incident response.
- Maintain an auditable record of automated actions.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core automation and orchestration |
| Wazuh | Primary security alert source |
| Security Onion | Network security monitoring integration |
| Suricata | Network intrusion detection |
| TheHive | Incident and case management |
| Cortex | Observable analysis and response |
| MISP | Threat intelligence integration |
| VirusTotal | File, domain and IP enrichment |
| AbuseIPDB | IP reputation enrichment |
| OpenCTI / OTX | Threat intelligence enrichment (planned) |
| REST APIs | Platform communication |
| Docker | Containerized deployment |

## Alert Sources and Ingestion

The SOAR platform is designed to receive alerts from multiple security monitoring and detection platforms.

### Supported and Planned Alert Sources

| Alert Source | Alert Types | Integration Method |
|---|---|---|
| Wazuh | Endpoint security, authentication, malware, file integrity | Wazuh API / JSON |
| Security Onion | Network detections, Zeek and Suricata alerts | API / Elasticsearch |
| Suricata | Network intrusion detection alerts | EVE JSON |
| Microsoft Defender XDR | Endpoint and identity security alerts | Microsoft Graph APIs |
| Synthetic Security Events | Controlled testing and demonstration alerts | JSON / REST API |

### Initial Implementation Scope

The first implementation will use **Wazuh as the primary alert source**, connecting this project to the Wazuh Detection Engineering project in this portfolio.

Security Onion will be introduced as a secondary alert source.

Additional integrations will be developed incrementally as the platform evolves.

### Alert Ingestion Methods

The ingestion layer will support:

- REST API polling.
- Webhook-based alert delivery.
- Structured JSON event ingestion.
- Elasticsearch-based alert retrieval where applicable.
- Synthetic alert ingestion for development and testing.

## System Architecture

```text
+-------------------------------+
|     Security Monitoring       |
|                               |
|  Wazuh | Security Onion       |
|  Suricata | Microsoft Defender|
+---------------+---------------+
                |
                v
+-------------------------------+
|       Alert Ingestion Layer   |
|                               |
|  API | Webhooks | JSON Events |
+---------------+---------------+
                |
                v
+-------------------------------+
|       Python SOAR Engine      |
|                               |
|  Normalize | Deduplicate      |
|  Extract IOCs | Prioritize    |
+---------------+---------------+
                |
                v
+-------------------------------+
|    Threat Intelligence Layer  |
|                               |
|  MISP | VirusTotal            |
|  AbuseIPDB | OTX              |
+---------------+---------------+
                |
                v
+-------------------------------+
|       Risk Assessment         |
|                               |
|  Severity | Context | Scoring |
+---------------+---------------+
                |
                v
+-------------------------------+
|    Incident Management        |
|                               |
|  TheHive | Cortex             |
+---------------+---------------+
                |
                v
+-------------------------------+
|       Analyst Review          |
|                               |
|  Investigation | Escalation   |
|  Approved Response Actions    |
+-------------------------------+
```

## Planned Features

### 1. Alert Ingestion
- Receive alerts from Wazuh and other monitoring platforms.
- Support structured JSON and API-based ingestion.
- Validate incoming alert data.

### 2. Alert Normalization
- Convert different alert formats into a common structure.
- Standardize timestamps, severity levels, host information, and event descriptions.
- Support consistent downstream processing.

### 3. IOC Extraction
- Extract IP addresses, domains, URLs, and file hashes.
- Identify relevant indicators from security events.
- Validate and classify extracted indicators.

### 4. Threat Intelligence Enrichment
- Query MISP for known threat intelligence.
- Retrieve IP reputation from AbuseIPDB.
- Enrich domains, URLs, and file hashes using VirusTotal.
- Correlate indicators with available threat intelligence.

### 5. Risk Assessment
- Assign risk scores based on alert severity and enrichment results.
- Prioritize incidents using contextual threat information.
- Identify suspicious patterns requiring analyst investigation.

### 6. Incident Management
- Create incidents in TheHive.
- Attach enriched IOC information.
- Include relevant alert evidence and investigation context.
- Support Cortex analyzers where available.

### 7. Automated Response
- Develop controlled response playbooks.
- Support analyst approval before disruptive actions.
- Record execution results and response decisions.
- Maintain an auditable investigation history.

## Repository Structure

```text
automated-soar-incident-response/
│
├── README.md
├── architecture/
│   └── architecture.md
│
├── config/
│   └── config.example.yaml
│
├── data/
│   └── sample_alerts/
│
├── src/
│   ├── ingestion/
│   ├── normalization/
│   ├── enrichment/
│   ├── scoring/
│   ├── orchestration/
│   └── integrations/
│
├── tests/
│
├── reports/
│
├── screenshots/
│
├── requirements.txt
├── .env.example
└── .gitignore
```

## Implementation Roadmap

| Phase | Deliverable | Status |
|---|---|---|
| 1 | Architecture and environment preparation | Planned |
| 2 | Wazuh alert ingestion | Planned |
| 3 | Alert normalization and IOC extraction | Planned |
| 4 | Threat intelligence integrations | Planned |
| 5 | Automated risk scoring | Planned |
| 6 | TheHive and Cortex integration | Planned |
| 7 | Security Onion integration | Planned |
| 8 | Response playbooks and analyst approval | Planned |
| 9 | Testing, validation and documentation | Planned |

## Testing and Validation

The platform will be tested using synthetic security alerts and authorized lab environments.

Planned test scenarios include:

- Suspicious PowerShell execution.
- Repeated authentication failures.
- Suspicious external IP connections.
- Malware-related file hash detection.
- Suspicious domain communication.
- Multiple alerts associated with a single incident.

Testing will evaluate:

- Alert ingestion reliability.
- IOC extraction accuracy.
- Threat intelligence enrichment.
- Risk scoring consistency.
- Incident creation success.
- Response workflow safety.

## Security Considerations

- All demonstrations will use synthetic data or authorized lab telemetry.
- API keys and credentials will be stored in environment variables.
- Secrets will never be committed to GitHub.
- Automated response actions will use appropriate safeguards.
- Potentially disruptive actions will require analyst approval.
- Production systems will not be accessed or modified without explicit authorization.

## Expected Outcomes

- A functional Python-based SOAR prototype.
- Automated security alert ingestion.
- Threat intelligence enrichment workflows.
- Integration with Wazuh, TheHive, and Cortex.
- Multi-source alert processing capabilities.
- Reproducible incident investigation scenarios.
- Documented testing and validation evidence.

## Author

**Cyber Threat Intelligence Analyst**

Focus Areas:
- Cyber Threat Intelligence
- Security Operations
- Incident Response
- Threat Hunting
- Detection Engineering
- Security Automation
- Digital Forensics

## Disclaimer

This repository is an independent cybersecurity learning and engineering project intended for authorized testing, research, and educational purposes only.

All demonstrations will be conducted in controlled lab environments using synthetic or publicly available security data.
