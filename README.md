<h1>Cybersecurity Project – Splunk SIEM Detection & SOAR Automation</h1>

<h2>Description</h2>

This project documents the implementation and use of a Splunk Security Information and Event Management (SIEM) environment for security monitoring, log analysis, threat detection, investigation, and automated response. The goal of this project is to develop hands-on experience using SIEM and SOAR technologies within a cybersecurity environment.

The project begins with learning Splunk fundamentals, including data ingestion, parsing, fields, indexes, sourcetypes, and Splunk Processing Language (SPL). These skills will then be applied to HTTP and DNS log analysis, security dashboards, detection development, alerting, and automated incident response.

The final phase will integrate the Active Directory environment from the Active Directory Attack & Defense project with Splunk. This will allow previously simulated Active Directory attacks, including Kerberoasting and password spraying, to be monitored and detected through the SIEM and incorporated into automated response workflows.

The project is divided into the following phases:
- <b>Phase 1 – Splunk SIEM Fundamentals & Environment Setup</b>
- <b>Phase 2 – Data Ingestion, Parsing & SPL Analysis</b>
- <b>Phase 3 – HTTP & DNS Security Log Analysis</b>
- <b>Phase 4 – Security Dashboards, Detections & Alerting</b>
- <b>Phase 5 – SOAR & Automated Incident Response</b>
- <b>Phase 6 – Active Directory SIEM Integration & Automated Response</b>

This project provides hands-on experience with the process of collecting security telemetry, analyzing events, developing detections, investigating suspicious activity, and building automated security response workflows.

<h2>Languages and Utilities Used</h2>

- <b>Splunk</b>
- <b>Splunk Processing Language (SPL)</b>
- <b>PowerShell</b>
- <b>Windows Event Viewer</b>
- <b>Active Directory Domain Services (AD DS)</b>
- <b>HTTP Logs</b>
- <b>DNS Logs</b>
- <b>SOAR / Security Automation Tools</b>
- <b>Additional security tools introduced throughout the project</b>


<h2>Environments Used</h2>

- <b>Host Operating System: Windows 10 / Windows 11</b>
- <b>Virtualization Platform: Oracle VirtualBox</b>
- <b>Domain Controller: Windows Server 2022</b>
- <b>Domain Workstation: Windows 11</b>
- <b>Splunk SIEM Environment</b>


<h2>Project Phases:</h2>

<h3>Phase 1 – Splunk SIEM Fundamentals & Environment Setup</h3>

Build and configure the Splunk environment while developing an understanding of the fundamental concepts required to collect, search, and analyze security data.

Topics covered:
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

Explore how raw log data is collected, parsed, organized, and transformed into searchable security information within Splunk.

Topics covered:
- <b>Log ingestion</b>
- <b>Raw event data</b>
- <b>Data parsing</b>
- <b>Field extraction</b>
- <b>Search-time fields</b>
- <b>SPL queries</b>
- <b>Filtering and transforming results</b>
- <b>Statistical analysis</b>
- <b>Tables and visualizations</b>
- <b>Time-based analysis</b>

<a href="https://github.com/royalexvo/Splunk-SIEM-Detection-SOAR-Automation-Phase-2.git">View Phase 2 – Data Ingestion, Parsing & SPL Analysis</a>

<h3>Phase 3 – HTTP & DNS Security Log Analysis</h3>

Analyze HTTP and DNS log data within Splunk to identify suspicious activity and develop practical security investigation skills.

Topics covered:
- <b>HTTP log analysis</b>
- <b>HTTP methods and status codes</b>
- <b>Source IP analysis</b>
- <b>URI analysis</b>
- <b>User-agent analysis</b>
- <b>DNS log analysis</b>
- <b>DNS queries and responses</b>
- <b>Domain analysis</b>
- <b>Suspicious query patterns</b>
- <b>Security investigations using SPL</b>

<a href="https://github.com/royalexvo/Splunk-SIEM-Detection-SOAR-Automation-Phase-3.git">View Phase 3 – HTTP & DNS Security Log Analysis</a>

<h3>Phase 4 – Security Dashboards, Detections & Alerting</h3>

Use collected security data to create dashboards, detection queries, and alerts for identifying and investigating suspicious activity.

Topics covered:
- <b>Security dashboards</b>
- <b>Dashboard panels and visualizations</b>
- <b>Detection queries</b>
- <b>Detection logic</b>
- <b>Alert creation</b>
- <b>Alert thresholds</b>
- <b>False-positive analysis</b>
- <b>Investigation workflows</b>
- <b>Security monitoring</b>

<a href="https://github.com/royalexvo/Splunk-SIEM-Detection-SOAR-Automation-Phase-4.git">View Phase 4 – Security Dashboards, Detections & Alerting</a>

<h3>Phase 5 – SOAR & Automated Incident Response</h3>

Explore Security Orchestration, Automation, and Response (SOAR) by developing workflows that respond to security detections and assist with incident investigation and remediation.

Topics covered:
- <b>SOAR concepts</b>
- <b>Automated response workflows</b>
- <b>Detection-to-response workflows</b>
- <b>Alert enrichment</b>
- <b>Alert triage</b>
- <b>Automated remediation</b>
- <b>Analyst approval workflows</b>
- <b>False-positive considerations</b>
- <b>Testing and validation</b>

<a href="https://github.com/royalexvo/Splunk-SIEM-Detection-SOAR-Automation-Phase-5.git">View Phase 5 – SOAR & Automated Incident Response</a>

<h3>Phase 6 – Active Directory SIEM Integration & Automated Response</h3>

Integrate the Active Directory environment from the Active Directory Attack & Defense project with Splunk. Monitor Windows and Domain Controller security events, recreate previously tested attacks, develop SIEM detections, and explore automated response workflows.

Topics covered:
- <b>Windows Security Event ingestion</b>
- <b>Domain Controller log monitoring</b>
- <b>Active Directory authentication monitoring</b>
- <b>Kerberos event analysis</b>
- <b>Kerberoasting detection</b>
- <b>Password spraying detection</b>
- <b>Detection rule development</b>
- <b>Alert generation</b>
- <b>SIEM investigation</b>
- <b>SOAR response workflows</b>
- <b>Automated and analyst-approved response</b>
- <b>Detection and response validation</b>

<a href="https://github.com/royalexvo/Splunk-SIEM-Detection-SOAR-Automation-Phase-6.git">View Phase 6 – Active Directory SIEM Integration & Automated Response</a>

<h2>Related Project</h2>

The Active Directory environment monitored during the final phase of this project is developed and tested as part of the Active Directory Attack & Defense project.

<a href="https://github.com/royalexvo/Cybersecurity-Project-Active-Directory-Attack-Defense.git">Cybersecurity Project – Active Directory Attack & Defense</a>

<h2>Skills Developed</h2>

- <b>Security Information and Event Management (SIEM)</b>
- <b>Splunk</b>
- <b>Splunk Processing Language (SPL)</b>
- <b>Log Analysis</b>
- <b>Data Parsing</b>
- <b>Security Monitoring</b>
- <b>Detection Engineering</b>
- <b>Dashboard Development</b>
- <b>Alert Development</b>
- <b>HTTP Analysis</b>
- <b>DNS Analysis</b>
- <b>Windows Event Log Analysis</b>
- <b>Active Directory Monitoring</b>
- <b>Incident Investigation</b>
- <b>Security Orchestration, Automation, and Response (SOAR)</b>
- <b>Automated Incident Response</b>
