<h1 align="center">Hi, I'm MD Shadab 👋</h1>

<p align="center">
  <strong>SOC Analyst (L1) · Cloud Security Monitoring · Threat Detection · Incident Investigation</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SIEM-Splunk-black?logo=splunk" />
  <img src="https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws" />
  <img src="https://img.shields.io/badge/SOAR-Shuffle-blue" />
  <img src="https://img.shields.io/badge/Ticketing-Jira-0052CC?logo=jira" />
  <img src="https://img.shields.io/badge/Endpoint-Sysmon-green" />
  <img src="https://img.shields.io/badge/Open%20to-SOC%20L1%20Roles-red" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/md-shadab-2098153b1">LinkedIn</a> ·
  <a href="mailto:meshadab18@gmail.com">Email</a>
</p>

---

## 👤 About Me

I'm an Information Technology graduate (B.Tech, 2026) from Jamshedpur, India, building a career in **defensive security**.

I learn by building. Every project below runs on a real SIEM with real logs, and each one ends the way a SOC alert ends: **detect → investigate → document → respond**.

**I'm looking for:** SOC Analyst L1 and Cloud Security L1 roles.

---

## 📊 At a Glance

| | |
|---|---|
| 🛡️ **Detections built in Splunk (SPL)** | AWS detections, plus Windows and Linux authentication and PowerShell investigations |
| 🌐 **Network events analyzed** | 4,500+ VPC Flow Log records in one scanning investigation |
| 🎫 **Incidents documented in Jira** | Real tickets with evidence, IOCs and response notes |
| 🤖 **SOAR automation** | Splunk → Shuffle → AbuseIPDB / VirusTotal → Jira, fully automated |
| 🎓 **Training** | TryHackMe SOC Level 1 (completed) · LetsDefend (25 alerts investigated) |

---

## 🔄 How I Work on Alert

```
Triage → Enrich → Decide (true / false positive) → Document → Contain or Escalate
```

1. **Triage:** What fired, on which user or host, and when?
2. **Enrich:** Check IP, domain and hash reputation, user history and related events.
3. **Decide:** Explain why it is a true or false positive, with evidence.
4. **Document:** Write a clear ticket another analyst can follow without asking me.
5. **Act:** Contain it, or escalate with the full context.

---

## 👨🏻‍💻 Featured Projects

### 1️⃣ AWS Cloud Security Monitoring & Incident Investigation
**CloudTrail + VPC Flow Logs + CloudWatch → Splunk → VirusTotal / AbuseIPDB → Jira → NACL containment**

I built a SIEM pipeline on AWS and ran real attack-style activity against my own account to test whether the detections would catch it.

- Detected AWS console **brute force**, **root account login**, **administrator policy attachment**, **access key used from two IPs**, **open SSH security group** and **S3 Block Public Access changes**
- Investigated a **port scan** using VPC Flow Logs (38 rejected destination ports from one IP), checked the IP against threat intel, then **blocked it with a Network ACL** and verified in the logs that the traffic stopped
- Wrote up incidents in Jira with evidence, timeline and response

**Stack:** AWS CloudTrail · VPC Flow Logs · CloudWatch · Splunk · SPL · VirusTotal · AbuseIPDB · Jira · AWS CLI

👉 [View this project](https://github.com/mdshadab18-cloud/AWS-cloud-security-Monitoring-and-incident-investigation.git)

---

### 2️⃣ Phishing Investigation + SOAR Automation
**Splunk → Shuffle SOAR → AbuseIPDB → VirusTotal → Python risk scoring → Jira**

I investigated phishing emails by hand (headers, SPF/DKIM/DMARC, URLs, IPs, hashes), then automated the repetitive part.

- Splunk alert sent to **Shuffle** through a webhook
- Workflow extracts the IP, enriches it through the **AbuseIPDB** and **VirusTotal** APIs, and scores it **High / Medium / Low** with a Python rule set
- Creates a prioritized **Jira ticket** automatically (HTTP 201 verified)
- The README states clearly what is simulated and what the results do and do not prove

**Stack:** Splunk · Shuffle SOAR · Python · REST APIs / JSON · AbuseIPDB · VirusTotal · Jira

👉 [View the project](https://github.com/mdshadab18-cloud/Automated-Phishing-Investigation-SOAR.git))

---

### 3️⃣ Enterprise SOC Lab: Windows, Active Directory & Linux Detection
**Sysmon + Windows Security logs + Linux auth logs → Splunk**

I built a small enterprise environment and used it to practice endpoint and identity investigations.

- Set up **Active Directory** with Windows security auditing and **Sysmon**, and forwarded logs with the **Splunk Universal Forwarder**
- Investigated suspicious authentication, **encoded PowerShell**, account creation and **security group membership changes**
- Wrote detection searches, triaged alerts and produced incident reports

**Stack:** Splunk · Sysmon · Active Directory · Windows Server · Linux · Kali Linux · AWS EC2

👉 [View the project](https://github.com/mdshadab18-cloud/Enterprise-SOC-Lab-Using-Active-Directory-Splunk-and-Kali-Linux.git)

---

## 🎯 Detection Coverage (mapped to MITRE ATT&CK)

| Detection | Data source | MITRE ATT&CK |
|---|---|---|
| Console brute force / failed logins | CloudTrail | T1110 Brute Force |
| Root account login | CloudTrail | T1078.004 Valid Accounts: Cloud Accounts |
| Administrator policy attached to a user | CloudTrail | T1098.003 Additional Cloud Roles |
| Access key used from multiple IPs | CloudTrail | T1078.004 Valid Accounts: Cloud Accounts |
| Port scanning | VPC Flow Logs | T1046 Network Service Discovery |
| SSH open to 0.0.0.0/0 | CloudTrail | T1562.007 Disable or Modify Cloud Firewall |
| S3 Block Public Access disabled | CloudTrail | T1530 Data from Cloud Storage (exposure risk) |
| Suspicious phishing email indicators | Email headers + threat intel | T1566 Phishing |
| Encoded PowerShell | Sysmon / Windows logs | T1059.001 PowerShell |

---

## 🧰 Skills

| Area | What I use |
|---|---|
| **SIEM & detection** | Splunk Enterprise, SPL, scheduled alerts, Universal Forwarder |
| **SOAR & automation** | Shuffle, webhooks, REST APIs, JSON, Python (risk scoring) |
| **Cloud security (AWS)** | IAM, CloudTrail, VPC Flow Logs, CloudWatch, Security Groups, NACLs, S3, EC2 |
| **Endpoint & identity** | Sysmon, Windows Event Logs, Active Directory |
| **Threat intelligence** | VirusTotal, AbuseIPDB, IOC identification |
| **Incident handling** | Alert triage, investigation, Jira incident documentation |
| **Email security** | Header analysis, SPF, DKIM, DMARC |
| **Systems & networking** | Windows Server, Linux, Kali, TCP/IP, DNS, HTTP/S, SSH, RDP |

---

## 📚 Training & Certifications

- ✅ **TryHackMe:** SOC Level 1 path (completed) · [profile](https://tryhackme.com/p/REPLACE-WITH-USERNAME)
- ✅ **LetsDefend:** 25 SOC alerts investigated · [profile](https://app.letsdefend.io/REPLACE-WITH-USERNAME)
- 🔄 **CompTIA Security+:** in preparation

## 🌱 Currently Learning

- Python and Bash scripting for security automation
- SQL fundamentals
- Writing and tuning more detection rules

---

## 📬 Let's Connect

I'm actively looking for a **SOC Analyst L1** opportunity and happy to walk through any project step by step.

- 💼 [LinkedIn](https://www.linkedin.com/in/md-shadab-2098153b1)
- 📧 [meshadab18@gmail.com](mailto:meshadab18@gmail.com)

<sub>All projects were built in lab environments with test data for learning purposes. No credentials or private infrastructure details are published.</sub>
