# Web Security Reports

Professional-style penetration testing reports written by **Ziad Abohashima** while practicing web application and API security in **authorized lab environments**.

Each report documents a single verified finding using a consistent, professional structure: from the technical root cause and supporting evidence to remediation and retest criteria.

---

## ⚠️ Legal & Ethical Notice

All testing in this repository was performed **only** on:

- Intentionally vulnerable applications (e.g. OWASP Juice Shop, DVWA, bWAPP)
- Training platforms (TryHackMe, PortSwigger Web Security Academy, CTF events)
- Systems I own or have explicit written permission to test

No real organization was tested without authorization. The content is for **educational purposes only**.

---

## 📑 Reports Index

| # | Report | Target (Lab) | Main Vulnerability | Severity | Status |
|---|--------|--------------|--------------------|----------|--------|
| 01 | Report 01 | TBD | SQL Injection | — | 🕓 Planned |
| 02 | Report 02 | TBD | Cross-Site Scripting (XSS) | — | 🕓 Planned |
| 03 | Report 03 | TBD | IDOR / Broken Access Control | — | 🕓 Planned |
| 04 | Report 04 | TBD | Authentication Vulnerabilities | — | 🕓 Planned |
| 05 | Report 05 | TBD | Server-Side Request Forgery (SSRF) | — | 🕓 Planned |
| 06 | Report 06 | TBD | JWT Attacks | — | 🕓 Planned |
| 07 | Report 07 | TBD | OAuth Misconfiguration | — | 🕓 Planned |
| 08 | Report 08 | TBD | API Security (BOLA / Mass Assignment) | — | 🕓 Planned |
| 09 | Report 09 | TBD | File Upload Vulnerabilities | — | 🕓 Planned |
| 10 | Report 10 | TBD | Full Web App Assessment (Multiple Findings) | — | 🕓 Planned |

> Status legend: 🕓 Planned · 🛠️ In Progress · ✅ Published

---

## 🧭 Methodology

Testing generally follows the **OWASP Web Security Testing Guide (WSTG)** and the **OWASP Top 10**:

1. **Reconnaissance**: mapping the application, endpoints, parameters, and technologies
2. **Vulnerability Discovery**: manual testing with Burp Suite, supported by tools where useful
3. **Validation & Exploitation**: confirming each issue is real and exploitable (no false positives)
4. **Impact Analysis**: what an attacker could actually achieve
5. **Reporting**: clear reproduction steps, evidence, severity, and remediation

Severity is rated as Critical / High / Medium / Low / Informational, guided by **CVSS v3.1**.

---

## 📝 Report Structure

Every report follows the same template ([`templates/REPORT_TEMPLATE.md`](templates/REPORT_TEMPLATE.md)):

| Section | Purpose |
|---------|---------|
| **Header** | Vulnerability name, severity, environment, and reference |
| **1. Summary** | A brief overview of the security issue and its nature |
| **2. Technical Description** | The underlying behavior, the weakness, and the application context |
| **3. Evidence** | Screenshots and sanitized technical artifacts that support the finding |
| **4. Impact Assessment** | Demonstrated impact, clearly separated from potential consequences |
| **5. Root Cause** | The implementation, configuration, or design issue behind the vulnerability |
| **6. Remediation** | Technical recommendations that address the root cause |
| **7. Retest Criteria** | What must be verified to confirm the issue is properly fixed |
| **8. References** | Relevant documentation and security references |

---

## 📁 Repository Structure

```
Web-Security-Reports/
├── README.md
├── templates/
│   └── REPORT_TEMPLATE.md      # Standard structure used for every report
└── reports/
    ├── report-01/
    │   ├── README.md           # The report itself
    │   └── images/             # Screenshots & evidence
    ├── report-02/
    └── ...
```

---

## 🛠️ Tools Used

Burp Suite · Nmap · Linux CLI · Python · Bash

---

## 👤 Author

**Ziad Abohashima**, Junior Penetration Tester (Web & API Security)

- LinkedIn: [linkedin.com/in/ziad-abohashima-382523383](https://linkedin.com/in/ziad-abohashima-382523383)
- TryHackMe: [tryhackme.com/p/ZIADx15](https://tryhackme.com/p/ZIADx15)
- PortSwigger Notes: [portswigger-academy-notes](https://github.com/ZiadAbuHashima/portswigger-academy-notes)
- Email: ziadsf17@gmail.com
