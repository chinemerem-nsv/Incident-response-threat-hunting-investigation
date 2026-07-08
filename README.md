![Incident Response Banner](banner.jpeg.jpeg)

# Incident Response & Threat Hunting Investigation for a Nigerian Fintech Client

![Platform](https://img.shields.io/badge/Platform-Linux-blue?style=flat-square)
![Discipline](https://img.shields.io/badge/Discipline-Incident%20Response-red?style=flat-square)
![Environment](https://img.shields.io/badge/Environment-SIEM%20%7C%20Threat%20Hunting%20%7C%20OSINT-darkgreen?style=flat-square)
![Tools](https://img.shields.io/badge/Tools-SIEM%20%7C%20VirusTotal%20%7C%20Cisco%20Talos%20%7C%20urlscan.io-orange?style=flat-square)
![Status](https://img.shields.io/badge/Project-Completed-success?style=flat-square)

---

## Project Overview

This repository documents an incident response and threat hunting investigation conducted for a Nigerian fintech environment.

The investigation focused on reconstructing attacker activity through security telemetry analysis, SIEM alert investigation, threat intelligence validation, and evidence-based incident reporting.

The analysis involved correlating authentication logs, security ticket history, personnel records, and system artifacts to identify the progression of a multi-stage compromise involving unauthorized access, persistence activity, data staging, and potential exfiltration.

Threat intelligence sources were used to validate suspicious external infrastructure and provide additional context around attacker activity.

---

## Skills Demonstrated

- Incident Response
- Threat Hunting
- SIEM Analysis
- Log Correlation
- Threat Intelligence & OSINT
- Timeline Reconstruction
- MITRE ATT&CK Mapping
- Root Cause Analysis
- Risk Assessment
- Security Reporting
- Security Operations Center (SOC)
- Security Governance & Compliance

---

## Investigation Objectives

The primary objectives of this investigation were to:

- Validate security alert timelines and monitoring effectiveness.
- Identify compromised accounts and affected systems.
- Investigate suspicious authentication activity.
- Analyze potential alert suppression within SIEM workflows.
- Trace unauthorized data staging and outbound transfer activity.
- Identify persistence mechanisms and access control weaknesses.
- Assess business impact and security control failures.
- Develop containment and remediation recommendations.

---

## Investigation Environment

| Category | Details |
|-----------|---------|
| Environment Type | Production Server (Linux-based) |
| Operating System | Ubuntu Server |
| System Role | Core application server within fintech production environment |
| Investigation Type | Incident Response & Threat Hunting |
| Analysis Platform | Security Information and Event Management (SIEM) |
| Primary Data Sources | Authentication logs, security ticketing system, system artifacts, personnel records |
| Threat Intelligence Sources | VirusTotal, Cisco Talos Intelligence, urlscan.io |
| Network Focus Areas | SSH authentication activity, SCP file transfers, process execution monitoring, alert triage logs |

---

## Logging & Telemetry Scope

The investigation was conducted using centralized SIEM telemetry aggregated from production infrastructure.

Key log sources included:

- Authentication events
- Privilege escalation attempts
- Outbound network connection records
- Process execution activity
- Security ticket history

Additional context was gathered from system-level artifacts and operational records to reconstruct attacker activity across multiple stages of the intrusion.

---

## Evidence Sources

The investigation was conducted using multiple evidence sources, including:

- Authentication and access logs
- SIEM alert history
- Security ticket records
- Personnel scheduling and leave records
- System configuration artifacts
- Public threat intelligence repositories

Original evidence files are not included in this repository in accordance with programme-sharing guidelines.

---

## Threat Intelligence Validation

Suspicious infrastructure identified during log analysis was validated using public threat intelligence sources:

- VirusTotal
- Cisco Talos Intelligence
- urlscan.io

These resources were used to:

- Assess IP reputation
- Identify network ownership information
- Validate suspicious infrastructure
- Provide additional context around external connections observed during the investigation

---

## Investigation Findings

### Investigation Methodology

The investigation was conducted by correlating multiple sources of security evidence, including authentication logs, SIEM alerts, security ticket records, personnel information, and system artifacts.

The analysis focused on identifying relationships between individual security events and determining whether they represented isolated activity or part of a coordinated attack sequence.

The investigation identified a progression from:

- External reconnaissance and brute-force authentication attempts
- Successful access using compromised credentials
- Unauthorized system-level activity
- Local data staging
- Outbound data transfer activity

Threat intelligence validation was performed on suspicious infrastructure to provide additional context and determine the credibility of external indicators.

---

## Confidence Level Definitions

### High Confidence

Applied when multiple independent sources of evidence confirm malicious or unauthorized activity.

### Medium Confidence

Applied when activity is highly suspicious but requires additional investigation or supporting evidence.

### Low Confidence

Applied when activity appears unusual but may have a reasonable legitimate explanation.

---

# Forensic Evidence Summary

| # | Timestamp (UTC) | Source | User / Account | Event Type | Description | Evidence Ref | Confidence |
|---|-----------------|--------|----------------|------------|-------------|--------------|------------|
| 1 | 2024-06-01 11:14:00 | 45.95.147.12 | root | Authentication Failure | Multiple failed SSH authentication attempts targeting privileged access. | TICKET-A | High |
| 2 | 2024-06-03 02:22:00 | 45.95.147.12 | admin / oracle / postgres | Authentication Attempts | Repeated brute-force activity across multiple service accounts. | TICKET-B | High |
| 3 | 2024-06-03 21:48:00 | Production Server | Operations Manager | Authentication Event | User reported irregular SSH authentication behavior. | TICKET-C | Medium |
| 4 | 2024-06-04 02:07:00 | 185.220.101.9 | Operations Manager | Authentication Success | Successful SSH authentication observed from external network source. | TICKET-D | High |
| 5 | 2024-06-04 02:12:00 | Production Server | Operations Manager | System Activity | Manual cron daemon reload observed outside expected maintenance window. | TICKET-E | High |
| 6 | 2024-06-04 02:14:31 | Production Server | Operations Manager | File System Activity | Archive file created in temporary directory containing sensitive datasets. | TICKET-F | High |
| 7 | 2024-06-04 02:31:51 | Production Server | Operations Manager | Network Activity | Outbound SCP transfer initiated to external infrastructure. | TICKET-G | High |
| 8 | 2024-06-05 03:14:00 | 185.220.101.9 | Operations Manager | Authentication Success | Repeat external authentication using the same credential profile. | TICKET-H | High |
| 9 | 2024-06-05 23:45:00 | Network Gateway | Operations Manager | Process Execution | Browser process observed on production server environment. | TICKET-I | High |
| 10 | 2024-06-06 11:31:00 | Network Gateway | Former Employee Account | Authentication Event | Activity observed from a decommissioned account still present in directory services. | TICKET-J | High |

---

# Root Cause Analysis

## Primary Root Cause

The primary cause of the incident was insufficient access control enforcement combined with weak identity lifecycle management, allowing a valid but compromised credential to be used for unauthorized access to production infrastructure.

---

## Technical Breakdown

The attack chain progressed through the following stages:

1. External reconnaissance and brute-force attempts against exposed authentication services.
2. Successful authentication using valid credentials from an external network source.
3. Execution of unauthorized system-level commands on production infrastructure.
4. Local data staging within temporary filesystem directories.
5. Exfiltration of sensitive datasets through outbound secure file transfer.

---

## Control Failures Identified

### Identity & Access Management

- Delayed revocation of inactive or transitional user accounts.
- Insufficient enforcement of credential rotation policies.
- Lack of real-time validation for anomalous login contexts.

### Monitoring & Detection

- Failure to correlate related alerts across multiple log sources.
- Limited detection of unusual process execution on production systems.
- Incomplete session-level visibility for privileged accounts.

### Operational Security

- Absence of strict segregation of duties in alert triage workflows.
- Inconsistent escalation of repeated high-confidence indicators.
- Gaps in validation of off-hours authentication activity.

---

## Root Cause Summary

The incident was enabled by a combination of weak identity governance and insufficient alert correlation, allowing valid credentials to be used in a multi-stage intrusion without triggering coordinated incident escalation.

---

# Alert Suppression Analysis

## Overview

A review of SIEM ticketing activity identified inconsistencies in alert handling across multiple high-severity events.

Several alerts associated with the same source indicators were closed, downgraded, or linked to existing tickets without full investigation or correlation across the incident timeline.

---

## Observed Behavior Patterns

- High-severity authentication and network alerts were frequently closed as duplicates without correlation analysis.
- Multiple events originating from the same external source IP were treated as isolated incidents.
- Several alerts were resolved using automated protection references without validation of persistence or lateral movement.
- Cross-ticket linking was used instead of complete incident reconstruction.

---

## Impact on Incident Visibility

These handling patterns resulted in fragmented visibility across the attack chain.

Individual events that formed part of a larger intrusion were reviewed independently, preventing detection of coordinated malicious activity.

The lack of correlation between authentication, process execution, and data transfer events reduced SIEM detection effectiveness.

---

## Contributing Factors

- Absence of enforced SIEM correlation rules.
- Lack of separation of duties between alert generation and closure.
- Over-reliance on automated suppression and deduplication logic.
- Insufficient escalation triggers for repeated high-confidence indicators.

---

## Summary

The alert management process reduced overall detection fidelity by allowing related security events to be treated as independent occurrences rather than components of a coordinated intrusion sequence.

---

## Containment Event

The incident was identified when security leadership reviewed activity associated with the production environment and observed an unusual concentration of security events occurring within a short timeframe.

Further investigation correlated these events with earlier brute-force activity and confirmed a multi-stage compromise involving unauthorized access, system modification, data staging, and outbound transfer activity.

The affected system was isolated from external network access, compromised credentials were identified for remediation, and incident containment procedures were initiated.

---

# Business Impact Assessment

## Confirmed Impact

### Assets Affected

Analysis identified unauthorized access to customer and transaction datasets that had been staged and transferred from the production server.

### Adversary Activity

Threat intelligence analysis linked reconnaissance activity to suspicious scanning infrastructure before subsequent access originated through an external anonymity network.

### Security Control Failures

The investigation identified the following control weaknesses:

- Inadequate account monitoring
- Weak access review procedures
- Delayed credential revocation
- Lack of alert review separation of duties
- Insufficient escalation controls

---

# Framework Alignment

## NIST Cybersecurity Framework

| Function | Category |
|----------|----------|
| PR.AC | Identity Management & Access Control |
| DE.CM | Security Continuous Monitoring |
| RS.AN | Incident Analysis |

---

## ISO/IEC 27001

Relevant control areas:

- User Access Management
- Access Review Procedures
- Privileged Access Control

---

## MITRE ATT&CK Mapping

| Technique | ID |
|-----------|----|
| Brute Force | T1110 |
| Valid Accounts | T1078.003 |
| Impair Defenses | T1562.001 |

---

# Key Takeaways

- Effective incident response depends on proper correlation of alerts across multiple data sources rather than isolated event review.
- Weak identity lifecycle management significantly increases exposure to credential-based attacks.
- Valid account compromise remains one of the most effective initial access vectors in enterprise environments.
- SIEM effectiveness is reduced when alert triage processes lack enforced separation of duties.
- Threat intelligence validation strengthens internal investigations by confirming the reputation and context of external infrastructure.
- Multi-stage attacks often appear as low-severity, unrelated events unless properly correlated over time.
- Timely containment and escalation are critical in limiting data exposure and operational impact.

---

# 72-Hour Remediation Plan

## Objective

To contain the incident, eliminate persistence mechanisms, restore secure authentication integrity, and strengthen detection and response capabilities across production infrastructure.

---

## Phase 1: Immediate Containment (0–12 Hours)

### Actions

- Isolate affected production server from external network access.
- Block identified malicious source IP addresses at perimeter firewall.
- Disable or suspend affected user sessions and active credentials.
- Preserve volatile and non-volatile forensic evidence for investigation.

### Owner

Infrastructure & Security Operations Team

---

## Phase 2: Credential & Identity Remediation (12–24 Hours)

### Actions

- Revoke and rotate all privileged account credentials.
- Enforce SSH key regeneration across production systems.
- Audit all active user accounts for unauthorized persistence.
- Disable inactive or transitional accounts pending validation.

### Owner

Identity & Access Management (IAM) Team

---

## Phase 3: System Hardening & Detection Improvements (24–72 Hours)

### Actions

- Implement automated blocking for repeated authentication failures.
- Enable SIEM correlation rules for multi-stage attack detection.
- Review and update alert escalation thresholds for high-severity events.
- Enforce separation of duties between alert detection and closure.

### Owner

Security Engineering & SOC Team

---

## Phase 4: Post-Incident Validation

### Actions

- Conduct full forensic review of affected systems.
- Validate no persistence mechanisms remain active.
- Confirm integrity of authentication and logging systems.
- Produce final incident report for compliance and audit review.

---

## Expected Outcome

Successful execution of this remediation plan will restore system integrity, eliminate unauthorized access vectors, and improve detection coverage for future intrusion attempts.

---

# Professional Ethics & Incident Escalation

## Scenario Assessment

During the investigation, indicators associated with a threat actor identified in historical records were discovered within previous security events that had not received sufficient review.

The findings suggested that suspicious activity may have been overlooked during earlier investigations, creating additional risk to the organization.

---

## Recommended Response

- Preserve all relevant evidence.
- Document investigation findings.
- Submit written risk assessments.
- Follow established escalation procedures.
- Maintain objective, evidence-based reporting.

---

## Professional Responsibility

This approach supports the protection of organizational assets, maintenance of public trust, and appropriate management of cybersecurity risks.

If remediation efforts are delayed or findings are ignored, escalation should continue through appropriate management and compliance channels.

---

# What I Would Improve

The following improvements would strengthen detection, response, and overall security posture:

- Implement automated SIEM correlation rules to group related authentication, process, and network events into unified incident cases.
- Enforce strict separation of duties between alert generation, triage, and closure to prevent suppression or premature resolution of incidents.
- Introduce real-time anomaly detection for privileged account activity, especially off-hours authentication and unusual network locations.
- Strengthen identity lifecycle management with immediate deprovisioning of inactive or transitioning accounts.
- Enhance logging coverage to include full session visibility for privileged users across production systems.
- Deploy automated alert escalation thresholds for repeated high-confidence indicators originating from the same source infrastructure.
- Integrate threat intelligence feeds directly into SIEM correlation logic for faster enrichment and context-aware alerting.

---

# Disclaimer

This repository contains a sanitized version of a cybersecurity incident response and threat hunting investigation completed for training and portfolio demonstration purposes.

All personally identifiable information (PII), user identities, ticket references, hostnames, and organization-specific details have been removed or replaced with generic labels in accordance with programme-sharing guidelines.

The technical findings, methodologies, and remediation recommendations are preserved to demonstrate practical skills in:

- Incident response
- Threat hunting
- SIEM analysis
- Log investigation
- Threat intelligence
- Security reporting

No confidential datasets, platform screenshots, evidence files, flags are included in this repository.

The findings presented in this repository were developed through analysis of authentication logs, SIEM ticket history, personnel records, and supporting system artifacts provided as part of the case study. The original evidence files have been omitted because they are not authorized for public redistribution under the case study's sharing guidelines.
---
