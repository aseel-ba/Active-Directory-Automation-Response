# Active-Directory Automation & Response

## 📌 Project Overview

This project demonstrates the construction of a modern Security Operations Center (SOC) lab environment. The primary goal was to simulate a real-world identity attack on an Active Directory environment, detect it using a SIEM (Splunk), and automate the remediation process using a SOAR platform (Shuffle) with human-in-the-loop decision-making.
By integrating these tools, I successfully created an automated workflow that reduces the Mean Time to Respond (MTTR) to compromised user credentials from potentially hours to mere minutes.

### 🎯 Key Objectives Achieved
* Deployed a cloud-based Active Directory Forest.
* Configured advanced endpoint telemetry using splunk forwarder.
* Centralized logs into Splunk Enterprise for analysis.
* Developed detection rules for successful unauthorized login.
* Built a SOAR playbook in Shuffle to automate response actions (account disablement) across different platforms.

---

## 🏗️ Architecture & Logical Workflow

Before diving into the technical setup, I designed a comprehensive workflow to map out how data travels from a security event to an automated response. This serves as the roadmap for the entire lab integration, ensuring each component—from telemetry collection to SOAR orchestration—is synchronized.

<img width="946" height="462" alt="Screenshot 1447-07-15 at 1 25 02 PM" src="https://github.com/user-attachments/assets/cc568db0-46c4-4a72-91e4-5b1d056ea64b" />

---

## 🛠️ Technologies & Tools Used

| Category | Tool | Purpose |
| :--- | :--- | :--- |
| **Infrastructure** | Vultr Cloud (or equivalent) | Hosting Virtual Machines. |
| **OS** | Windows Server 2022 | Domain Controller & Target Machine. |
| **OS** | Ubuntu Server 22.04 LTS | Hosting Splunk. |
| **Directory Services** | Active Directory Domain Services (AD DS) | User and authentication management. |
| **Telemetry & Logging** | Splunk Universal Forwarder | Shipping logs from Windows to Splunk. |
| **SIEM** | Splunk Enterprise | Log aggregation, search, and alerting. |
| **SOAR** | Shuffle | Automation playbooks and orchestration. |
| **Collaboration** | Slack | Notifications and alerting channel. |

---

## 🔄 Incident Response Workflow: Detection & Response to Anomalous Remote Access

This scenario focuses on identifying and mitigating potential credential compromise by monitoring for logins originating from unauthorized or external IP addresses.

1.  **Anomaly Detection (The Trigger):** The system is configured to monitor for any successful login attempts originating from IP addresses outside the corporate network whitelist (Foreign/External IPs). This ensures that any remote access from an untrusted location is immediately flagged for investigation.

2.  **Data Pipeline:** The **Splunk Universal Forwarder** captures login events (Event ID 4624) from the Windows endpoints. This telemetry is streamed in real-time to the Splunk SIEM.

3.  **SIEM Alerting & Logic:** A custom Splunk alert is triggered when a successful login occurs from a non-company IP. To streamline the response, the alert is integrated via Webhook into the **Shuffle (SOAR)** platform.

4.  **Enrichment & Analyst Notification:** Shuffle orchestrates the incident data, extracting the **User Identity** and the **External Source IP**. 
    * It triggers an automated workflow that sends an **interactive email and a Tines/Slack notification** to the SOC Analyst.
    * The notification includes all forensic context and a critical "Action Gate": **"Should this account be isolated/disabled?"**

5.  **Human-in-the-Loop Decision:** * **If YES (Confirm Breach):** Shuffle immediately communicates with the **Active Directory Domain Controller** to disable the account and isolate the user, preventing further access to the network.
    * **If NO (Authorized Access):** The analyst acknowledges the alert as a false positive or authorized remote work, and no further action is taken.

6.  **Incident Closure:** All actions are logged, and a final confirmation is sent to the SOC team's communication channel, providing a clear audit trail of the detection and remediation.

---

## 📝 Implementation Summary

This project was built in five distinct phases:

### Phase 1: Design & Planning
* Mapped out the network topology and data flow using Draw.io.
* Defined the requirements for the automation playbook.

### Phase 2: Infrastructure Setup
* Provisioned cloud VMs on Vultr.
* Configured the Windows Server as a Domain Controller and promoted it to a new forest.
* Joined the target "Test Machine" to the domain.

### Phase 3: Telemetry Pipeline
* Installed Splunk Enterprise on the Ubuntu server.
* Deployed Sysmon with the Olaf Hartong configuration on Windows endpoints for enriched logging.
* Installed and configured the Splunk Universal Forwarder to send specific event logs to the SIEM.

### Phase 4: Detection Engineering
* Ingested logs into Splunk and verified field extraction.
* Wrote Splunk Processing Language (SPL) queries to identify brute-force patterns (focusing on Event Codes 4625 and 4624).
* Created a real-time alert configured to send a webhook to the SOAR platform.

### Phase 5: Automation Playbook (SOAR)
* Designed the workflow in Shuffle.
* Configured nodes for email interaction (analyst decision gate).
* Configured Active Directory nodes to perform account disablement actions.
* Set up Slack integration for final reporting.

---

# 📸 Project Evidence & Screenshots

### 1. Detection of Anomalous External Login
This screenshot from **Splunk** shows the custom alert triggering when a successful login (Event ID 4624) originates from an IP address outside the corporate whitelist. It highlights the source IP and the targeted user account.

<img width="1439" height="398" alt="Screenshot 1447-07-20 at 9 19 37 PM" src="https://github.com/user-attachments/assets/b590bdc2-0f11-4d41-9e5c-dce395630add" />

### 2. Interactive Analyst Notification (Decision Gate)
The automated email generated by **Shuffle** and sent to the SOC Analyst. It contains the forensic details of the login and provides the "Action Buttons" to either disable the account or ignore the alert.
<img width="1124" height="353" alt="Screenshot 1447-07-20 at 9 24 21 PM" src="https://github.com/user-attachments/assets/cca55b15-498a-4974-a6f3-6fe5e1a87cab" />

### 3. Automated Response Playbook Execution
The **Shuffle** workflow showing the full execution path: from receiving the Splunk Webhook, through the decision process, to the final command sent to Active Directory to isolate the user.

<img width="933" height="510" alt="Screenshot 1447-07-20 at 9 20 23 PM" src="https://github.com/user-attachments/assets/15418c38-bcf2-41cc-877d-3521238e16f9" />
