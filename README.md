# 🚨 24-Hour Incident Response Playbook: Bazaarjo Data-Sale Notification

**Analyst:** Rawan Semrin  
**Program:** NCSC — Masar Cybersecurity Training (Incident Handling & Crisis Response)  
**Incident Trigger:** NCSC Notification of Bazaarjo Sensitive Data Sale (Infostealer Breach)  
**Classification:** `TLP:WHITE` — Educational & Operational Playbook  

---

## 1. 24-Hour Incident Response Playbook

### 1.1 Immediate Actions (`0–4 Hours`): Containment
* **Identity Isolation:** Execute a global credential reset for all administrative and privileged accounts, and immediately revoke all active OAuth tokens and web session cookies across cloud tenants.
* **Infrastructure Lockdown:** Apply emergency ACL rules on perimeter firewalls and DNS resolvers to block outbound traffic to identified Command & Control (`C2`) IP addresses and domains.
* **Host Isolation:** Quarantine suspected compromised endpoints from production VLANs via EDR network isolation to halt lateral movement and ongoing data exfiltration.

### 1.2 Mid-Term Actions (`4–24 Hours`): Forensic Acquisition & Visibility
* **Volatile Memory Dumps (`RAM`):** Acquire full physical memory images from suspected hosts prior to rebooting to extract decrypted `Lumma Stealer` payloads, mutexes, and C2 configurations.
* **Network Forensics (`NetFlow / PCAP`):** Collect perimeter NetFlow and packet capture logs to analyze outbound traffic spikes and quantify the exact volume and destination of exfiltrated archives.
* **Cloud Identity Audit:** Review `Microsoft Entra ID (Azure AD)` and `M365` Unified Audit Logs for `"Impossible Travel"` anomalies, unfamiliar user agents, and unauthorized API/token activity.

### 1.3 Crisis Communication Plan
* **Internal Escalation Chain:** `IR Lead` ➔ `CTO / Legal Counsel` ➔ `CEO`

> **Draft Notification to NCSC (Regulator):**  
> *"Bazaarjo has formally initiated its Incident Response Plan following the NCSC notification. Affected accounts and endpoints have been isolated, and full forensic acquisition is underway. We remain committed to complete transparency and regulatory compliance."*

> **Draft Public Advisory:**  
> *"We are actively investigating a potential security incident affecting our systems. Immediate containment measures have been implemented to protect customer data, and further updates will be shared as we verify the scope."*

### 1.4 Operational Risks & Business Trade-Offs
* **Core Trade-Off:** `Service Availability` vs. `Containment Speed`
* **Business Impact Analysis:** Enforcing a global session revocation alongside isolating production-access workstations guarantees rapid, 100% containment of session-hijacking vectors, but introduces an estimated **15–20% temporary drop in daily transaction volume** due to internal operational downtime and customer re-authentication friction.

---

## 2. Root-Cause Failure Analysis & Forensic Priorities

### 2.1 Single Point of Control Failure
The breach reached production due to relying on **phishable Multi-Factor Authentication (SMS/app-based MFA)** paired with an **unrestricted (`Allow-All`) endpoint execution policy**. Because the infostealer harvested active browser session cookies (`T1539`), standard MFA protections were bypassed entirely. Enforcing phishing-resistant **Hardware Security Keys (`FIDO2/WebAuthn`)** and **Application Allowlisting (`AppLocker / WDAC`)** would have prevented both payload execution and session replay.

### 2.2 Top 3 Priority Evidence Sources

| Priority | Evidence Source | Forensic & Investigative Justification |
| :---: | :--- | :--- |
| **1** | **Volatile Memory (`RAM`)** | Highest volatility; captures decrypted infostealer payloads, injected process artifacts, and active C2 addresses before system reboot or power loss. |
| **2** | **Network Traffic (`NetFlow / PCAP`)** | Essential for breach scoping—quantifies exact outbound byte volumes, timestamps, and external destinations to determine what data was exfiltrated. |
| **3** | **M365 / Entra ID Unified Audit Logs** | Provides definitive proof of stolen session cookie replay, unauthorized resource access, and attacker pivot timelines across cloud services. |
