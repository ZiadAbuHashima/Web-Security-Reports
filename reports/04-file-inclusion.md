# File Inclusion

| Field | Value |
|---|---|
| Vulnerability | File Inclusion (Local File Inclusion) |
| Severity | High (qualitative class-level assessment; see rationale below) |
| Environment | Local DVWA training instance; low security level; tested 2026-12-01 |
| Reference | [1] [2] |

## 1. Summary

A local file inclusion was verified in the local DVWA training instance at low security level on 2026-12-01. The `page` query parameter was accepted as a PHP include target: one request displayed the contents of a harmless marker file created for this test. This is a finding about the intentionally vulnerable local training module only, not a finding against any real service.

## 2. Technical Description

The low-security module assigns the `page` request parameter directly to `$file`, and the module entry point passes that value to PHP `include()` without an allowlist or path restriction [1]. The observed behavior is consistent with local file inclusion: a user-controlled path causes a local file's contents to be incorporated into the response. The DVWA File Inclusion page links to the OWASP Web Security Testing Guide's local file inclusion testing section [2].

## 3. Evidence

After a fresh UI login, the module showed the active security level as `low`. The single proof request used this sanitized local route:

`http://127.0.0.1:8181/vulnerabilities/fi/?page=/tmp/dvwa-fi-marker.txt`

The response displayed the exact harmless marker text `DVWA_FI_MARKER_20261201`, confirming inclusion of the test file. No credential, cookie, environment file, or sensitive system file was requested or read. No code execution was attempted.

## 4. Impact Assessment

The proof establishes local file inclusion of a harmless file only. In an equivalent real application, an unrestricted include parameter can expose local file contents and, depending on the application, runtime configuration, and attacker control of included content, may enable more severe consequences such as code execution. Those consequences were not tested here.

The qualitative severity is **High for this vulnerability class if equivalent unrestricted behavior is present in a real application**, because inclusion can cross from user-controlled input into server-side file handling. This rating describes potential class-level impact and is not a severity finding against any real service or the training environment as a production system.

## 5. Root Cause

The application treats a request parameter as a filesystem include path. In the low-security module, `$_GET['page']` is assigned without validation, and the module entry point calls `include($file)` [1]. This permits a caller to select a local file outside the module's intended fixed page choices.

## 6. Remediation

Do not use request-supplied paths as include targets. Map a small set of fixed, validated page identifiers to server-controlled filenames and reject any other value; do not rely on filtering traversal strings or other blacklist patterns. This follows OWASP's input-validation guidance to validate user input against the expected values for its context [2]. Where file inclusion is not needed, remove the dynamic include. Keep PHP URL inclusion disabled unless a reviewed requirement explicitly needs it, and apply least privilege to the application process's filesystem access.

## 7. Retest Criteria

Verify that the page parameter accepts only explicitly allowlisted page identifiers and that unknown values, absolute filesystem paths, and traversal attempts are rejected without including file contents. Confirm that normal approved pages continue to render. Test only with a harmless marker file in an authorized local environment, and confirm that it is not included.

## 8. References

- **[1]** [DVWA low-security File Inclusion module source](https://github.com/digininja/DVWA/blob/502ac150ce37c20ca6e04cab7c5ca959f315f2d0/vulnerabilities/fi/source/low.php)
- **[2]** [OWASP Web Security Testing Guide: Testing for Local File Inclusion](https://owasp.org/www-project-web-security-testing-guide/stable/4-Web_Application_Security_Testing/07-Input_Validation_Testing/11.1-Testing_for_Local_File_Inclusion)