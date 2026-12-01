# SQL Injection

| Field | Value |
|---|---|
| Vulnerability | SQL Injection |
| Severity | High (qualitative, class-level if present in a real application) |
| Environment | Local DVWA training instance; low security level; tested 2026-12-01. This is an intentionally vulnerable lab, not a real service. |
| Reference | [1] [2] [3] |

## 1. Summary

A SQL injection was verified in the local DVWA SQL Injection module. A single synthetic-only query altered SQL execution and returned tester-supplied constant markers. The test did not retrieve database records, enumerate schemas, or modify data. The High severity label describes the potential SQL injection vulnerability class in a real application, not a finding against any real service; this lab proof alone does not establish broader impact.

## 2. Technical Description

The exact sanitized local route tested was `http://127.0.0.1:8181/vulnerabilities/sqli/` using the module's `id` GET parameter. In the official DVWA low-security MySQL module, the submitted `id` value is interpolated directly into a quoted `user_id` condition and the resulting SQL is executed. This permits input to change SQL syntax rather than being treated only as a data value [1]. OWASP's WSTG describes SQL injection testing as checking whether user input can cause a user-controlled SQL query to execute [2].

## 3. Evidence

After authenticating through the DVWA UI and confirming the instance reported security level `low`, one request to `GET /vulnerabilities/sqli/` used an `id` expression with a `UNION SELECT` of two literal marker strings and the true predicate `'1'='1'`. The response displayed `First name: SYNTHETIC-PROOF` and `Surname: BOOLEAN-TRUE`. The base identifier was chosen to match no ordinary record, so the response consisted only of the injected synthetic literals. This confirms SQL expression injection without returning seeded user data. No credentials, cookies, or tokens are included here.

## 4. Impact Assessment

The verified impact is limited to control of the module's SQL query and response, demonstrated using synthetic values. No real or seeded user record was retrieved, no schema was enumerated, and no data was changed. In a real application, SQL injection could enable unauthorized data access or modification depending on the query and database account privileges; those consequences were not tested here [3]. The qualitative High rating refers to that vulnerability class if present in a real application, not to any real service or to additional impact demonstrated in this lab.

## 5. Root Cause

The low-security module concatenates untrusted request data into SQL syntax rather than binding it as a parameter [1]. This allows attacker-controlled characters and expressions to be parsed by the database as part of the statement.

## 6. Remediation

Replace string concatenation with a prepared statement and a bound parameter for the identifier. Validate the identifier as the expected type and reject malformed values as defense in depth; validation does not replace parameter binding. Keep any SQL structure that cannot be parameterized fixed or selected from a strict application-owned allow-list, and limit the database account to the minimum required privileges [3].

## 7. Retest Criteria

At the same route, verify that the `id` value is bound as data and cannot alter query structure. A synthetic true-condition/union proof must no longer return injected literal rows; malformed identifiers should be rejected or handled as ordinary unmatched values without SQL errors or database behavior changes. Confirm normal valid-ID behavior still works. Review the query implementation for parameter binding and run the corresponding SQL injection test cases in the OWASP WSTG [2].

## 8. References

- **[1]** [DVWA low-security SQL Injection module source](https://github.com/digininja/DVWA/blob/master/vulnerabilities/sqli/source/low.php)
- **[2]** [OWASP Web Security Testing Guide v4.2: Testing for SQL Injection](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/07-Input_Validation_Testing/05-Testing_for_SQL_Injection/)
- **[3]** [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)