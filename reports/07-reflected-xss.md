# Reflected Cross-Site Scripting (XSS)

| Field | Value |
|---|---|
| Vulnerability | Reflected Cross-Site Scripting (XSS) |
| Severity | Medium (qualitative, class-level if present in a real application) |
| Environment | Local DVWA training instance; low security level; tested 2026-12-01. This is an intentionally vulnerable lab, not a real service. |
| Reference | [1] [2] [3] |

## 1. Summary

Reflected cross-site scripting was verified in the local DVWA Reflected XSS module. A single harmless, unique marker submitted through the module’s normal GET form executed in the local page and set a test-only DOM attribute. The Medium severity describes the vulnerability class if present in a real application, not a finding against any real service; the test did not target or establish impact against a real application.

## 2. Technical Description

The exact sanitized local route tested was `http://127.0.0.1:8181/vulnerabilities/xss_r/`, using the module’s `name` GET parameter. The response reflects that parameter into an HTML `<pre>` element without output encoding. The official DVWA low-security source shows direct concatenation of `$_GET['name']` into the response [1]. Because the value is parsed as markup/script in the browser rather than treated as text, a crafted link to this route can execute attacker-controlled JavaScript in a visiting user’s browser in a real application context [2].

The module’s form used GET and had no `user_token` input; authentication was performed through the DVWA UI after a fresh local login-page GET. No credentials, cookies, or tokens are included in this report.

## 3. Evidence

After UI login, the local instance displayed security level `low`. One normal GET submission to `http://127.0.0.1:8181/vulnerabilities/xss_r/` supplied a unique benign marker, `DVWA_XSS08_20261201_2138`, in a script that only set the current document’s `data-xss08-proof` attribute. The browser DOM was checked after the response: the attribute was present with that exact marker, and the reflected script element was present. This verifies script execution in the local module. No external destination, popup, data access, or persistent change was involved. The route is shown without the executable query value to keep the route sanitized.

## 4. Impact Assessment

Verified impact is limited to execution of the harmless test script in the local DVWA page. No other user’s browser, session, account data, or application action was accessed or tested. In a real application, reflected XSS can allow JavaScript to act within the vulnerable site’s origin when a victim follows a crafted link; consequences depend on the application, browser protections, and cookie settings [2]. The Medium label is a qualitative assessment of that vulnerability class only, not a claim of impact to any real service.

## 5. Root Cause

The low-security module inserts untrusted `name` input directly into an HTML response without context-appropriate output encoding [1]. This leaves HTML and script syntax executable when the response is parsed by the browser. A legacy `X-XSS-Protection: 0` header is also present in the displayed module source, but the root cause is unsafe output handling; browser filtering is not an adequate substitute for encoding [2].

## 6. Remediation

Encode untrusted values for their exact output context before inserting them into HTML. For plain text in an HTML body, use a context-aware encoder (for example, PHP `htmlspecialchars` with quotes and UTF-8 handling) or a templating system with automatic escaping; do not rely on input filtering or browser XSS filters. If HTML input is an explicit product requirement, sanitize it with a well-maintained allow-list HTML sanitizer. Use a restrictive Content Security Policy as defense in depth, not as a replacement for safe output encoding [3].

## 7. Retest Criteria

At the same local route, verify that a script-shaped `name` value is returned as inert, safely encoded text and does not create a script element or set the test DOM attribute. Confirm ordinary names still display correctly, including characters requiring HTML encoding. Review the output sink for context-aware encoding and repeat reflected-XSS checks appropriate to the output context [2] [3].

## 8. References

- **[1]** [DVWA low-security Reflected XSS module source](https://github.com/digininja/DVWA/blob/master/vulnerabilities/xss_r/source/low.php)
- **[2]** [OWASP Cross Site Scripting (XSS)](https://owasp.org/www-community/attacks/xss/)
- **[3]** [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)