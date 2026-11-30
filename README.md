<h1>Cybersecurity Project – Splunk SIEM Detection & SOAR Automation</h1>

<h2>Description</h2>

This project documents the implementation and configuration of a Splunk Security Information and Event Management (SIEM) environment for security monitoring, log analysis, threat detection, alerting, and incident investigation. The goal of this project was to develop hands-on experience with security operations, detection engineering, and security automation concepts within a virtualized cybersecurity environment.

The project began with Splunk fundamentals, including data ingestion, parsing, fields, indexes, sourcetypes, and Splunk Processing Language (SPL). These skills were then applied to Windows Security Event analysis, HTTP and DNS log analysis, security dashboard development, detection engineering, and scheduled security alerting.

The final phase integrated the Active Directory environment from the Active Directory Attack & Defense project with Splunk using Splunk Universal Forwarder. Live Windows Security Events were collected from a Windows Server 2022 Domain Controller and a Windows 11 domain workstation to monitor authentication activity, analyze Kerberos service ticket requests, develop Kerberoasting and password spraying detections, and validate scheduled security alerts.

The project is divided into the following phases:
- <b>Phase 1 – Splunk SIEM Fundamentals & Environment Setup</b>
- <b>Phase 2 – Data Ingestion, Parsing & SPL Analysis</b>
- <b>Phase 3 – HTTP & DNS Security Log Analysis</b>
- <b>Phase 4 – Security Dashboards, Detections & Alerting</b>
- <b>Phase 5 – Security Detection Engineering & Alert Automation</b>
- <b>Phase 6 – Active Directory SIEM Integration & Detection Validation</b>

This project provided hands-on experience with collecting security telemetry, analyzing events, developing detections, investigating suspicious activity, automating security alerting, and validating security monitoring workflows. The environment also established a foundation for future Security Orchestration, Automation, and Response (SOAR) integration.

<h2>Languages and Utilities Used</h2>

- <b>Splunk Enterprise</b>
- <b>Splunk Universal Forwarder</b>
- <b>Splunk Processing Language (SPL)</b>
- <b>Splunk Dashboard Studio</b>
- <b>Splunk Security Alerts</b>
- <b>PowerShell</b>
- <b>Windows Event Viewer</b>
- <b>Active Directory Domain Services (AD DS)</b>
- <b>Active Directory Users and Computers (ADUC)</b>
- <b>Group Policy Management</b>
- <b>Kerberos Authentication Utilities</b>
- <b>Windows Security Event Logs</b>
- <b>HTTP Logs</b>
- <b>DNS Logs</b>

<h2>Environments Used</h2>

- <b>Host Operating System: Windows 11</b>
- <b>Virtualization Platform: Oracle VirtualBox</b>
- <b>Splunk Server: Ubuntu Server 24.04 LTS</b>
- <b>Splunk Enterprise: Version 10.6.1.1</b>
- <b>Domain Controller: Windows Server 2022</b>
- <b>Domain Workstation: Windows 11</b>
- <b>Virtualized Active Directory Environment</b>

<h2>Project Phases:</h2>

<h3>Phase 1 – Splunk SIEM Fundamentals & Environment Setup</h3>

Built and configured a Splunk Enterprise environment on Ubuntu Server while developing an understanding of the fundamental concepts required to collect, search, and analyze security data.

Topics covered:
- <b>Ubuntu Server installation and configuration</b>
- <b>Splunk installation and configuration</b>
- <b>Splunk interface</b>
- <b>Data ingestion</b>
- <b>Indexes</b>
- <b>Sourcetypes</b>
- <b>Events and fields</b>
- <b>Basic SPL searches</b>
- <b>Search filtering</b>
- <b>Common SPL commands</b>
- <b>Splunk data pipeline</b>

<a href="https://github.com/royalexvo/Splunk-SIEM-Detection-SOAR-Automation-Phase-1.git">View Phase 1 – Splunk SIEM Fundamentals & Environment Setup</a>

<h3>Phase 2 – Data Ingestion, Parsing & SPL Analysis</h3>

Ingested and analyzed simulated Windows Security Event logs to understand how raw log data is collected, parsed, organized, and transformed into searchable security information within Splunk.

Topics covered:
- <b>Windows Security Event ingestion</b>
- <b>Raw event data</b>
- <b>Data parsing</b>
- <b>Field extraction</b>
- <b>Search-time fields</b>
- <b>SPL queries</b>
- <b>Filtering and transforming results</b>
- <b>Statistical analysis</b>
- <b>Tables and visualizations</b>
- <b>Time-based analysis</b>
- <b>Windows authentication analysis</b>
- <b>Privileged account activity analysis</b>

<a href="https://github.com/royalexvo/Splunk-SIEM-Detection-SOAR-Automation-Phase-2.git">View Phase 2 – Data Ingestion, Parsing & SPL Analysis</a>

<h3>Phase 3 – HTTP & DNS Security Log Analysis</h3>

Analyzed simulated HTTP and DNS log data within Splunk to identify suspicious network activity, investigate potential threats, and develop practical security investigation skills.

Topics covered:
- <b>HTTP log analysis</b>
- <b>HTTP methods and status codes</b>
- <b>Source IP analysis</b>
- <b>URI analysis</b>
- <b>User-agent analysis</b>
- <b>HTTP reconnaissance detection</b>
- <b>HTTP brute-force analysis</b>
- <b>DNS log analysis</b>
- <b>DNS queries and responses</b>
- <b>Domain analysis</b>
- <b>NXDOMAIN response analysis</b>
- <b>Potential Domain Generation Algorithm (DGA) activity</b>
- <b>Security investigations using SPL</b>

<a href="https://github.com/royalexvo/Splunk-SIEM-Detection-SOAR-Automation-Phase-3.git">View Phase 3 – HTTP & DNS Security Log Analysis</a>

<h3>Phase 4 – Security Dashboards, Detections & Alerting</h3>

Developed a centralized SOC security monitoring dashboard using Splunk Dashboard Studio to visualize Windows authentication activity, HTTP traffic, DNS activity, and suspicious security events.

Topics covered:
- <b>Splunk Dashboard Studio</b>
- <b>SOC security monitoring dashboards</b>
- <b>Dashboard panels and visualizations</b>
- <b>Security event metrics</b>
- <b>Windows authentication monitoring</b>
- <b>Failed login monitoring</b>
- <b>HTTP response monitoring</b>
- <b>DNS response monitoring</b>
- <b>Suspicious source IP monitoring</b>
- <b>Privileged account activity monitoring</b>
- <b>Time-based security visualizations</b>
- <b>Centralized security monitoring</b>

<a href="https://github.com/royalexvo/Splunk-SIEM-Detection-SOAR-Automation-Phase-4.git">View Phase 4 – Security Dashboards, Detections & Alerting</a>

<h3>Phase 5 – Security Detection Engineering & Alert Automation</h3>

Developed reusable security detection searches and scheduled alerts to identify suspicious Windows authentication, privileged account activity, HTTP reconnaissance, brute-force attempts, and abnormal DNS activity. Configured detection thresholds, severity classifications, and automated alert generation to support SOC monitoring and incident investigation.

Topics covered:
- <b>Security detection engineering</b>
- <b>Windows failed login detection</b>
- <b>Suspicious Windows authentication detection</b>
- <b>Privileged account activity detection</b>
- <b>HTTP reconnaissance detection</b>
- <b>HTTP brute-force detection</b>
- <b>Suspicious DNS activity detection</b>
- <b>Detection thresholds and time windows</b>
- <b>Severity classification</b>
- <b>Reusable security detection searches</b>
- <b>Scheduled security alerts</b>
- <b>Cron-based alert scheduling</b>
- <b>Alert execution and trigger validation</b>
- <b>False-positive considerations</b>
- <b>Security alert automation</b>

<a href="https://github.com/royalexvo/Splunk-SIEM-Detection-SOAR-Automation-Phase-5.git">View Phase 5 – Security Detection Engineering & Alert Automation</a>

<h3>Phase 6 – Active Directory SIEM Integration & Detection Validation</h3>

Integrated the Active Directory environment from the Active Directory Attack & Defense project with Splunk using Splunk Universal Forwarder. Collected live Windows Security Events from the Domain Controller and domain workstation, analyzed authentication and Kerberos activity, developed Kerberoasting and password spraying detection logic, and validated scheduled security alerts using live telemetry and controlled synthetic test data.

Topics covered:
- <b>Splunk Universal Forwarder installation and configuration</b>
- <b>Live Windows Security Event ingestion</b>
- <b>Dedicated Active Directory security index</b>
- <b>Domain Controller log monitoring</b>
- <b>Domain workstation log monitoring</b>
- <b>Active Directory authentication monitoring</b>
- <b>Windows Security Event ID analysis</b>
- <b>Kerberos service ticket analysis</b>
- <b>Kerberos encryption type analysis</b>
- <b>Service Principal Name (SPN) enumeration</b>
- <b>Kerberoasting detection engineering</b>
- <b>Password spraying detection engineering</b>
- <b>Account lockout policy analysis</b>
- <b>Authentication failure analysis</b>
- <b>Detection threshold and severity classification</b>
- <b>Synthetic detection validation</b>
- <b>Scheduled security alert configuration</b>
- <b>Alert execution and trigger validation</b>
- <b>Continuous log ingestion verification</b>
- <b>Final SIEM monitoring validation</b>

<a href="https://github.com/royalexvo/Splunk-SIEM-Detection-SOAR-Automation-Phase-6.git">View Phase 6 – Active Directory SIEM Integration & Detection Validation</a>

<h2>Related Project</h2>

The Active Directory environment integrated and monitored during the final phase of this project was developed and tested as part of the Active Directory Attack & Defense project. Together, these projects demonstrate Active Directory security configuration, attack analysis, centralized security monitoring, detection engineering, and incident investigation.

<a href="https://github.com/royalexvo/Cybersecurity-Project-Active-Directory-Attack-Defense.git">Cybersecurity Project – Active Directory Attack & Defense</a>

<h2>Skills Developed</h2>

- <b>Security Information and Event Management (SIEM)</b>
- <b>Splunk Enterprise Administration</b>
- <b>Splunk Universal Forwarder Configuration</b>
- <b>Splunk Processing Language (SPL)</b>
- <b>Linux Server Administration</b>
- <b>Log Collection and Ingestion</b>
- <b>Log Analysis</b>
- <b>Data Parsing and Field Extraction</b>
- <b>Security Monitoring</b>
- <b>Detection Engineering</b>
- <b>Dashboard Development</b>
- <b>Security Alert Development</b>
- <b>HTTP Security Analysis</b>
- <b>DNS Security Analysis</b>
- <b>Windows Event Log Analysis</b>
- <b>Active Directory Security Monitoring</b>
- <b>Kerberos Authentication Analysis</b>
- <b>Kerberoasting Detection</b>
- <b>Password Spraying Detection</b>
- <b>Incident Investigation</b>
- <b>Security Alert Automation</b>
- <b>Detection Testing and Validation</b>
- <b>Security Operations Center (SOC) Workflows</b>
