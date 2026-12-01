# OS Command Injection

| Field | Value |
|---|---|
| Vulnerability | OS Command Injection |
| Severity | High (qualitative, vulnerability-class assessment) |
| Environment | Local DVWA training instance; security level low; tested 2026-12-01 |
| Reference | Official DVWA module source [1]; OWASP OS Command Injection Defense Cheat Sheet [2] |

## 1. Summary

The low-security DVWA Command Injection module accepts an IP-address input that is incorporated into an operating-system ping command. A single harmless, loopback-only test caused a unique `printf` marker to be executed and displayed by the module, verifying command injection in this intentionally vulnerable local training application. This is not a finding against any real service.

## 2. Technical Description

The official low-security module source reads the submitted `ip` value and concatenates it into a `ping` command passed to `shell_exec`; on Unix-like systems the command includes `ping -c 4`. Because shell metacharacters in the input are interpreted by the shell, an appended command can execute in addition to the intended ping. [1]

OWASP recommends avoiding operating-system command invocation where possible. If it cannot be avoided, use a structured process API that separates arguments from commands and apply strict allowlist validation to commands and arguments. [2]

## 3. Evidence

After a fresh local DVWA login and confirmation that the instance displayed security level `low`, the tested route was `http://127.0.0.1:8181/vulnerabilities/exec/` (form submission by POST). One input used the loopback address followed by a `printf` of the unique marker `DVWA_CMDINJ_PROOF_20261201`. The page rendered `DVWA_CMDINJ_PROOF_20261201` in its command-output area, confirming that the appended shell command ran. No other host, module, or command was tested.

## 4. Impact Assessment

The observed impact is limited to execution of the harmless marker-printing command in this local DVWA lab. For the vulnerability class in a real application, command injection can allow an attacker to run operating-system commands with the privileges of the application process, potentially compromising application data or the host. Those consequences were not tested here and are not claims about a real service.

The qualitative severity is High for the vulnerability class because successful injection can cross from application input handling into operating-system command execution. This rating is a class-level assessment, not a score or a real-service finding.

## 5. Root Cause

The module constructs a shell command by directly concatenating the user-controlled `ip` value and executing the resulting string with `shell_exec`, rather than keeping user input separate from command syntax. [1]

## 6. Remediation

Prefer an application-level networking or ICMP library that does not invoke a shell. If a system command is unavoidable, use a process-execution interface that passes the executable and arguments separately, strictly validate the address against an allowlist or narrowly defined IP-address format, and reject shell metacharacters. Do not rely on escaping alone as the primary control. These measures follow OWASP's command-injection defense guidance. [2]

## 7. Retest Criteria

At the same low-level test route, verify that a valid loopback address continues to receive only the intended behavior and that input containing shell metacharacters is rejected or treated strictly as data. Confirm that an appended harmless marker command is not executed or returned in output. Review the implementation to verify that no shell-interpreted string is formed from user-controlled input and that any process invocation separates executable and arguments. [2]

## 8. References

- **[1]** [DVWA low-security command injection source](https://github.com/digininja/DVWA/blob/master/vulnerabilities/exec/source/low.php)
- **[2]** [OWASP OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)