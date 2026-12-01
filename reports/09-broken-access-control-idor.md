# Broken Access Control / IDOR

| Field | Value |
|---|---|
| Vulnerability | Broken Access Control / Insecure Direct Object Reference (IDOR) |
| Severity | Medium (qualitative, class-level) |
| Environment | Local DVWA training instance; low security level; tested 2026-12-01 |
| Reference | Official DVWA BAC module [1]; OWASP WSTG [2]; OWASP Authorization Cheat Sheet [3] |

## 1. Summary

A verified IDOR exists in the local DVWA Broken Access Control (`bac`) training module. While authenticated to the local instance, setting the client-controlled `user_id` cookie to a built-in test profile ID and requesting that same profile ID caused another profile's details to render. This proves unauthorized cross-account profile access in the deliberately vulnerable lab module, not a finding against any real service.

Severity is assessed as Medium for this vulnerability class because an authenticated user can access another user's profile data. In a real application, impact would depend on the sensitivity of the exposed fields, user population, and any further access enabled by the data; no CVSS score is assigned.

## 2. Technical Description

The tested endpoint accepts a profile identifier in the `user_id` query parameter. At low security, the module compares that value with a client-supplied `user_id` cookie and returns profile fields when they match. The check does not bind the cookie value to the authenticated account or enforce ownership of the requested object. The official low-security module source shows this comparison and the subsequent lookup of the target profile [1].

A user can therefore change both the target identifier and the cookie value to satisfy the module's check. This is an IDOR / authorization bypass through a user-controlled object key. OWASP describes testing authorization by attempting to access resources outside the current user's permissions [2].

## 3. Evidence

Authenticated through the DVWA UI as the lab administrator using the fresh login page; the instance displayed security level `low`. On the BAC module, the baseline request without a `user_id` cookie returned `Access denied. No user_id cookie found.`

A single controlled request was then made to the exact sanitized local route:

`GET http://127.0.0.1:8181/vulnerabilities/bac/?user_id=2&action=View+Profile`

For this request, the client-side `user_id` cookie was set to the built-in test profile identifier `2`. The response rendered a `User Profile` section showing `User ID: 2` and the `Name` and `Avatar` fields. The field values are intentionally omitted. This verifies access to a profile record by manipulating a cookie and the corresponding object identifier; no other profile IDs or modules were tested.

The module's low-security code automatically records access attempts in its `bac_log` table [1]. That module-generated log write occurred during the request. No profile, user, role, or other application data was modified by the test.

## 4. Impact Assessment

Verified impact in the training instance is unauthorized reading of another built-in test profile's displayed fields by a user who can manipulate the `user_id` cookie. The test did not modify profile data, users, roles, or permissions, and did not inspect unrelated records.

If the same authorization flaw existed in a real application, an authenticated attacker might read other users' profile data by changing an object identifier or related client-controlled value. The severity would increase if the object exposed sensitive personal, financial, or account data, or if access enabled further actions. No real service or real-user data was involved in this assessment.

## 5. Root Cause

Authorization is based on equality between the requested ID and a value supplied in a mutable client cookie, rather than a server-side permission decision tied to the authenticated session and the requested profile. The module retrieves the authenticated user's database ID, but the profile-access decision does not use that ID to verify ownership. As a result, an attacker can make the cookie and request parameter agree on another existing profile ID [1].

## 6. Remediation

Derive the authenticated subject from a trusted server-side session and authorize every profile read against that subject and the specific target object. Do not treat a cookie, query parameter, hidden field, or otherwise client-controlled identifier as proof of identity or permission. Where appropriate, scope the database lookup to the authenticated user, such as selecting a profile by both the requested ID and the server-side authenticated user ID, and deny the request if no authorized object matches.

Apply deny-by-default authorization checks on every request and verify permissions for the specific object being accessed. OWASP recommends validating authorization on every request and warns that changing a user-controlled lookup ID must not grant access to another user's resource [3]. Avoid exposing predictable identifiers when practical, but do not rely on obscuring or randomizing IDs as a substitute for access control [3].

## 7. Retest Criteria

Using at least two authorized test accounts with separate profile records, verify that a request for another account's profile is denied even when the requester changes the query ID and any client-side cookie or parameter. Confirm that a user can retrieve only profiles explicitly authorized for that account, that authorization is enforced server-side on each request, and that denied attempts do not disclose profile fields. Confirm expected access logging without exposing secrets or modifying test records.

## 8. References

- **[1]** [DVWA low-security Broken Access Control source](https://github.com/digininja/DVWA/blob/master/vulnerabilities/bac/source/low.php)
- **[2]** [OWASP Web Security Testing Guide: Testing for Bypassing Authorization Schema](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/05-Authorization_Testing/02-Testing_for_Bypassing_Authorization_Schema/)
- **[3]** [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)