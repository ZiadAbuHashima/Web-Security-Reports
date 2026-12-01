# Cross-Site Request Forgery (CSRF)

| Field | Value |
|---|---|
| Vulnerability | Cross-Site Request Forgery (CSRF) |
| Severity | Medium (qualitative, class-level) |
| Environment | Local DVWA training instance; low security level; tested 2026-12-01 |
| Reference | DVWA CSRF low-security source [1]; OWASP WSTG-SESS-05 [2]; OWASP CSRF Prevention Cheat Sheet [3] |

## 1. Summary

The DVWA CSRF module at the local route `http://127.0.0.1:8181/vulnerabilities/csrf/` presents an authenticated password-change form using GET without a CSRF token. The corresponding low-security handler accepts matching password fields and updates the current account without validating an anti-CSRF token [1]. The missing CSRF protection was confirmed by inspecting the live form and the low-security source. No password-change request was submitted, so a resulting account change or working cross-origin exploit was not tested.

Severity is assessed qualitatively as Medium because, in a real application with this behavior, an attacker could potentially induce an authenticated user to make an unintended password change, potentially enabling account compromise. This describes the vulnerability class if present in a real application; it is not a finding against any real service. No CVSS score is assigned.

## 2. Technical Description

The low-security module includes a form that submits `password_new`, `password_conf`, and `Change` to the same route via GET. The rendered form has no `user_token` field. In `source/low.php`, the handler branches on the `Change` parameter, checks that the two supplied password values match, then updates the current user's password. The handler has no CSRF-token validation in this code path [1].

Because a browser may attach its authenticated session to requests it makes to the application, a state-changing endpoint that depends only on session authentication can be susceptible to forged requests. OWASP WSTG describes testing whether requests can be initiated on a user's behalf and notes that GET-accessible state changes are particularly easy to trigger [2]. The state-changing request itself was deliberately not sent in this test.

## 3. Evidence

- Authenticated through the local DVWA UI using a fresh login-page GET and its form `user_token`; the session reached the CSRF module at `http://127.0.0.1:8181/vulnerabilities/csrf/` with HTTP 200.
- The live low-security page displayed one password-change form using GET. Its input names were `password_new`, `password_conf`, and `Change`; no `user_token` was present.
- Inspection of the low-level source confirmed the `Change`-parameter branch, matching-password check, and database update of the current user's password, with no CSRF-token validation in that branch [1].
- No request containing `Change` was sent. No password was changed and no cross-origin exploit was executed; the resulting state change is therefore unverified.

## 4. Impact Assessment

Confirmed by inspection: the module exposes an unprotected, state-changing password-change path in the local DVWA low-security module. In a real application with the same behavior, an attacker could potentially trick a signed-in user into submitting attacker-chosen password values. A successful password change could disrupt the victim's access or permit account takeover if the attacker knows the chosen value. OWASP WSTG notes that CSRF against an administrator can have broader application consequences [2]. These are potential consequences, not effects demonstrated in this test.

## 5. Root Cause

The low-security implementation treats an authenticated session and matching user-supplied password fields as sufficient authorization for a password update. It does not require and validate a session-bound CSRF token, and it performs the state change through GET parameters [1].

## 6. Remediation

Use the framework's built-in CSRF defense where available, or require an unpredictable, session-bound synchronizer token on every state-changing request and reject missing or invalid tokens server-side. Convert the password-change operation to POST, but do not treat the method change alone as a CSRF defense. Add defense in depth with appropriate SameSite session-cookie settings and strict Origin or Referer validation where applicable [3]. OWASP recommends CSRF tokens for state-changing requests and explicitly advises against using GET for state changes [3].

## 7. Retest Criteria

- Confirm the password-change operation uses a non-safe HTTP method and is not triggered by GET parameters.
- Confirm the server rejects the state-changing request when its CSRF token is missing, invalid, or not associated with the user's session.
- Verify that a valid token permits the intended password change, and that token failure leaves account state unchanged.
- Review applicable SameSite and Origin/Referer defenses as defense-in-depth measures [3].

## 8. References

- **[1]** [DVWA CSRF low-security source](https://github.com/digininja/DVWA/blob/master/vulnerabilities/csrf/source/low.php)
- **[2]** [OWASP Web Security Testing Guide: Testing for Cross Site Request Forgery](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/06-Session_Management_Testing/05-Testing_for_Cross_Site_Request_Forgery/)
- **[3]** [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)