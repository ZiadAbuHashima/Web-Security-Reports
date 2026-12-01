# Stored Cross-Site Scripting (Stored XSS)

| Field | Value |
|---|---|
| Vulnerability | Stored Cross-Site Scripting (Stored XSS) |
| Severity | High (qualitative; persistent same-origin script execution can affect visitors who render the entry; real-world severity depends on application context) |
| Environment | Local DVWA training instance; security level low; tested 2026-12-01 |
| Reference | DVWA Stored XSS source [1] [2]; OWASP WSTG [3]; OWASP XSS Prevention Cheat Sheet [4] |

## 1. Summary

Stored cross-site scripting was verified in the local DVWA Stored XSS guestbook. On the exact route `http://127.0.0.1:8181/vulnerabilities/xss_s/`, a single benign script stored through the guestbook executed when rendered, changing the document title to `XSS09-proof`. The same effect recurred after a subsequent GET of that route, confirming persistence. This report describes a finding only in the local training application; the qualitative severity and potential impact describe the vulnerability class if present in a real application, not a finding against any real service.

## 2. Technical Description

At low security, the module accepts a guestbook name and message and stores them in the guestbook table. Its low-level handler trims and SQL-escapes the submitted values before inserting them, but does not HTML-encode the message for its later browser-rendered context. The resulting stored markup is interpreted as HTML and its script executes when the guestbook is displayed. The module's route and low-security handler are in the official DVWA source [1] [2].

The proof used only a harmless document-title change; it did not access cookies, session data, network resources, or other hosts. The low-security guestbook form did not require a `user_token`; authentication itself was performed through a freshly loaded DVWA login form with its hidden token, which is not reproduced here.

## 3. Evidence

- Target and route: local DVWA training instance, low security, `http://127.0.0.1:8181/vulnerabilities/xss_s/`.
- Submitted one guestbook entry named `xss09` with the benign message `<script>document.title='XSS09-proof'</script>`.
- Immediately after submission, the browser title became `XSS09-proof`. After reloading the same route with a new GET, the title again became `XSS09-proof`; inspection of the loaded page confirmed the script body `document.title='XSS09-proof'` remained present. The entry name also remained in the guestbook. This verifies stored execution on a subsequent page load, not merely reflection in the submission response.
- Cleanup: removed only the exact test row by matching its unique name and proof message. The preexisting guestbook entry was preserved; no broad clear or database reset was performed.

## 4. Impact Assessment

**Verified in this lab:** attacker-controlled stored markup executed as script in the browser rendering the guestbook, including again on a later GET. The proof demonstrated a document-title change only.

**Potential class impact in a real application:** a stored script can execute in the origin and browser context of visitors who view the affected content. Depending on application privileges, browser protections, and available same-origin functionality, this could enable page manipulation, phishing content, or unauthorized actions performed as the affected user. No such user impact was tested or observed here. The qualitative High rating reflects the potential reach of persistent execution, not an assessment of any real service.

## 5. Root Cause

The low-security handler inserts user-controlled message content without context-specific output encoding [1]. SQL escaping is not HTML output encoding: it does not prevent the browser from treating stored angle-bracket markup as executable HTML/JavaScript. The observed execution on both the submission response and a subsequent GET confirms the missing protection at the output/rendering boundary.

## 6. Remediation

- Apply context-appropriate output encoding at every HTML rendering sink. For plain text in HTML, encode special characters (for example, with `htmlspecialchars` using quotes, substitution, and an explicit UTF-8 charset in PHP); do not rely on SQL escaping, input blacklists, or stripping script tags to prevent XSS [3] [4].
- Prefer storing the original validated text and encoding it when rendered for its specific output context. If rich HTML is a product requirement, use a maintained allowlist HTML sanitizer and still apply the appropriate protections for other contexts [4].
- Use parameterized database queries for SQL safety as a separate control; prepared statements do not replace output encoding for XSS [1] [4].

## 7. Retest Criteria

1. At the affected guestbook route and applicable security level, submit a benign string containing markup characters in both name and message fields.
2. Confirm the stored values render as inert text (or are safely sanitized according to the intended content policy) on the immediate response and after a fresh GET; no script execution or DOM mutation should occur.
3. Confirm ordinary guestbook content remains usable, that output encoding is applied at all relevant rendering contexts, and that persistence/retrieval does not bypass the protection. Verify parameterized SQL handling separately from the XSS retest.

## 8. References

- **[1]** [DVWA Stored XSS Low-Security Handler](https://github.com/digininja/DVWA/blob/master/vulnerabilities/xss_s/source/low.php)
- **[2]** [DVWA Stored XSS Module](https://github.com/digininja/DVWA/blob/master/vulnerabilities/xss_s/index.php)
- **[3]** [OWASP Web Security Testing Guide: Testing for Stored Cross Site Scripting](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/07-Input_Validation_Testing/02-Testing_for_Stored_Cross_Site_Scripting)
- **[4]** [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)