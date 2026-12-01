# Brute Force Authentication

| Field | Value |
|---|---|
| Vulnerability | Brute Force Authentication — insufficient failed-login protections |
| Severity | Medium (qualitative, class-based) |
| Environment | Local DVWA training instance, low security level; tested 2026-12-01 |
| Reference | DVWA Brute Force low-security source [1]; OWASP WSTG weak lockout testing [2] |

## 1. Summary

The DVWA Brute Force module accepts repeated credential submissions without an account lockout or request-throttling control in its low-security handler. Two invalid manual attempts received the generic failure response; a third valid lab-account attempt succeeded. This establishes that the account remained usable after the limited failures, not that any particular high-volume attack rate was tested. The severity and potential impact below describe this vulnerability class if present in a real application; this is not a finding against any real service.

## 2. Technical Description

The exact sanitized local route tested was `http://127.0.0.1:8181/vulnerabilities/brute/`. After authenticating through the DVWA UI, a fresh GET of this route displayed a form using the GET method. Its fields were username, password, and submit; no `user_token` field or token parameter was present or required by the module handler. The official low-security module source reads the submitted credentials from GET parameters and checks them against the user database. It returns a generic failure for unsuccessful authentication and contains no failed-attempt counter, lockout, or throttling logic in that handler [1].

## 3. Evidence

At the local route above, exactly three manual module submissions were made through the UI: two invalid attempts returned “Username and/or password incorrect,” followed by one valid disposable lab-account attempt returning “Welcome to the password protected area.” No credentials, cookies, or query parameter values are reproduced here. The third response confirms authentication succeeded after the two preceding failures; this small test does not measure a sustained guessing rate or establish behavior beyond those attempts.

## 4. Impact Assessment

**Verified in this lab:** the module accepted a valid login after two invalid attempts, with no lockout message or other visible rejection. The low-level source handler has no failed-attempt control [1].

**Potential in a real application:** absent effective throttling or lockout, an attacker may make repeated online guesses and, if a password is guessed, gain the account’s privileges and access to protected data or functions. The practical risk depends on password strength, monitoring, and other authentication controls. OWASP describes weak lockout protection as increasing susceptibility to brute-force attacks and recommends evaluating the lockout mechanism [2].

The qualitative Medium severity is a class-level assessment of potential account compromise where this weakness exists in a real application. The local training instance is intentionally vulnerable, and no real service was tested.

## 5. Root Cause

The low-security authentication handler performs a credential check for each GET submission but does not track consecutive failures or apply a delay, rate limit, or lockout in that handler [1]. As a result, unsuccessful guesses do not cause the module to block the subsequent valid authentication during the limited test.

## 6. Remediation

Implement server-side controls that limit repeated authentication failures, such as progressive delays and risk-appropriate temporary lockout, with careful recovery paths to reduce denial-of-service risk. Monitor and alert on abnormal failed-login patterns, and consider additional risk-based verification. OWASP recommends assessing lockout thresholds and unlock mechanisms and cautions that CAPTCHA should not replace an account lockout control [2]. Submit credentials in a POST body rather than a URL query string to avoid placing them in the request URI; never log passwords or authentication tokens.

## 7. Retest Criteria

On the fixed application, verify through its supported login form that repeated invalid attempts trigger the documented server-side throttling or lockout policy; confirm the behavior persists across sessions and cannot be bypassed through direct requests. Verify that valid users can recover or unlock accounts through a secure process, that monitoring records failed attempts without storing secrets, and that credentials are not present in URLs. Use an authorized test account and an approved attempt limit for retesting.

## 8. References

- **[1]** [DVWA Brute Force low-security source](https://github.com/digininja/DVWA/blob/master/vulnerabilities/brute/source/low.php)
- **[2]** [OWASP Web Security Testing Guide 4.2: Testing for Weak Lock Out Mechanism](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/04-Authentication_Testing/03-Testing_for_Weak_Lock_Out_Mechanism/)