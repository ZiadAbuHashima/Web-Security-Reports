# Web Security Reports

Penetration-testing style reports written by **Ziad Abohashima** while practicing web application security in an **authorized, local lab environment**.

Each report documents one verified finding in a consistent, professional structure: from the technical description and evidence to root cause, remediation, and retest criteria.

---

## ⚠️ Legal & Ethical Notice

All testing in this repository was performed **only** against a local [DVWA](https://github.com/digininja/DVWA) (Damn Vulnerable Web Application) instance running at **low security level**, an intentionally vulnerable training application.

- No real service, organization, or user was tested.
- Severity ratings describe the **vulnerability class** if the same flaw existed in a real application. They are not findings against any real system.
- Proofs of concept use harmless markers only. No real data was accessed and no destructive payloads were used.
- The content is for **educational purposes only**.

---

## 📑 Reports Index

| # | Report | Vulnerability Class | Severity (class-level) | Status |
|---|--------|---------------------|------------------------|--------|
| 01 | [Brute Force Authentication](reports/01-brute-force-authentication.md) | Missing lockout / throttling | Medium | ✅ Published |
| 02 | [OS Command Injection](reports/02-os-command-injection.md) | Injection | High | ✅ Published |
| 03 | [Cross-Site Request Forgery (CSRF)](reports/03-csrf.md) | Missing anti-CSRF protection | Medium | ✅ Published |
| 04 | [File Inclusion](reports/04-file-inclusion.md) | Local File Inclusion (LFI) | High | ✅ Published |
| 05 | [Unrestricted File Upload](reports/05-unrestricted-file-upload.md) | Insecure file handling | High | ✅ Published |
| 06 | [SQL Injection](reports/06-sql-injection.md) | Injection | High | ✅ Published |
| 07 | [Reflected XSS](reports/07-reflected-xss.md) | Cross-Site Scripting | Medium | ✅ Published |
| 08 | [Stored XSS](reports/08-stored-xss.md) | Cross-Site Scripting | High | ✅ Published |
| 09 | [Broken Access Control / IDOR](reports/09-broken-access-control-idor.md) | Broken Access Control | Medium | ✅ Published |

---

## 📝 Report Structure

Every report follows the same template ([`templates/REPORT_TEMPLATE.md`](templates/REPORT_TEMPLATE.md)):

| Section | Purpose |
|---------|---------|
| **Header** | Vulnerability name, severity, environment, and references |
| **1. Summary** | A brief overview of the security issue and its nature |
| **2. Technical Description** | The underlying behavior, the weakness, and the application context |
| **3. Evidence** | The exact route tested and the observed result that supports the finding |
| **4. Impact Assessment** | Verified impact, clearly separated from potential consequences |
| **5. Root Cause** | The implementation, configuration, or design issue behind the vulnerability |
| **6. Remediation** | Technical recommendations that address the root cause |
| **7. Retest Criteria** | What must be verified to confirm the issue is properly fixed |
| **8. References** | Relevant documentation and security references |

---

## 🧭 Approach

Testing is guided by the **OWASP Web Security Testing Guide (WSTG)** and the **OWASP Top 10**, with these principles:

- **Minimal, harmless proof:** use unique benign markers to confirm a vulnerability without touching real data.
- **Verified vs. potential:** every report separates what was actually demonstrated from what could happen in a real application.
- **Root cause first:** remediation targets the underlying flaw, not just the symptom.
- **Qualitative severity:** ratings are class-level (Critical / High / Medium / Low), and no CVSS scores are assigned because the findings are in a lab.

---

## 📁 Repository Structure

```
Web-Security-Reports/
├── README.md
├── templates/
│   └── REPORT_TEMPLATE.md      # Standard structure used for every report
└── reports/
    ├── 01-brute-force-authentication.md
    ├── 02-os-command-injection.md
    ├── 03-csrf.md
    ├── 04-file-inclusion.md
    ├── 05-unrestricted-file-upload.md
    ├── 06-sql-injection.md
    ├── 07-reflected-xss.md
    ├── 08-stored-xss.md
    └── 09-broken-access-control-idor.md
```

---

## 👤 Author

**Ziad Abohashima**, Junior Penetration Tester (Web & API Security)

- LinkedIn: [linkedin.com/in/ziad-abohashima-382523383](https://linkedin.com/in/ziad-abohashima-382523383)
- TryHackMe: [tryhackme.com/p/ZIADx15](https://tryhackme.com/p/ZIADx15)
- PortSwigger Notes: [portswigger-academy-notes](https://github.com/ZiadAbuHashima/portswigger-academy-notes)
- Email: ziadsf17@gmail.com
