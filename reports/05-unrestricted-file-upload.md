# Unrestricted File Upload

| Field | Value |
|---|---|
| Vulnerability | Unrestricted File Upload |
| Severity | High (class-based; conditional impact) |
| Environment | Local DVWA training instance, low security level; tested on 2026-12-01 |
| Reference | Official DVWA upload source [1]; OWASP WSTG 4.2 [2] |

## 1. Summary

The local DVWA File Upload module accepted a benign `.txt` file even though the page prompts for an image. The application reported the upload as successful, and the uploaded file was retrievable from a web-accessible URL. This confirms unrestricted file-type acceptance in this low-security training module. The severity and potential impacts below describe this vulnerability class if present in a real application; this is not a finding against any real service.

## 2. Technical Description

The tested module route was `http://127.0.0.1:8181/vulnerabilities/upload/`. Its low-security implementation constructs a destination under `hackable/uploads/` using the submitted filename's basename and moves the uploaded temporary file there. It does not validate an extension or content type before storing the file [1].

OWASP's upload-testing guidance calls for verifying that unexpected file types are rejected and handled safely, and specifically recommends checking whether uploaded files can be accessed directly by URL [2].

## 3. Evidence

Using the authenticated DVWA UI at the exact local module route above, one harmless temporary text file named `dvwa-benign-upload-proof.txt` was uploaded. The application displayed: `../../hackable/uploads/dvwa-benign-upload-proof.txt succesfully uploaded!`

A subsequent GET to `http://127.0.0.1:8181/hackable/uploads/dvwa-benign-upload-proof.txt` returned `HTTP/1.1 200 OK` with `Content-Type: text/plain` and the benign body `DVWA benign upload verification file.` No executable file was uploaded, and code execution was not tested.

## 4. Impact Assessment

Verified impact is acceptance and public retrieval of a file type outside the page's stated image purpose. In a real application, an attacker may use an unrestricted upload to distribute unsafe content or, if the stored location is web-accessible and configured to execute uploaded code, potentially execute server-side code. That execution and any downstream compromise were not demonstrated here; they depend on deployment and server configuration. The class-based severity is High because that conditional execution path can affect application and server confidentiality, integrity, and availability.

## 5. Root Cause

The low-security handler relies on `move_uploaded_file()` and a basename-derived destination without enforcing an approved type or isolating uploads from the web-served application tree [1]. As a result, the handler accepts the harmless `.txt` test file and stores it at a directly retrievable path, contrary to the rejection and safe-handling checks described by OWASP [2].

## 6. Remediation

Enforce a server-side allowlist of required formats and reject all other types. Validate the file content against the intended format rather than trusting only the client-provided filename or `Content-Type`; for images, decode and re-encode accepted content when feasible. Store uploads outside the web root, use generated filenames, and configure storage so uploaded content cannot be executed. Apply size limits and return a safe, non-disclosing response. OWASP recommends testing that disallowed types are rejected and checking direct access to stored uploads [2].

## 7. Retest Criteria

Verify that the server rejects `.txt` and other unapproved file types, including extension and MIME-type mismatches, and that rejected files are not retained. Confirm that accepted files meet the application's content-validation rules, are stored under non-guessable names outside executable web paths, and cannot be executed by the server. Confirm that direct access to stored uploads is denied or mediated as intended. Repeat with benign fixtures only; do not use executable payloads outside an explicitly authorized isolated test. These checks align with OWASP's unexpected-file-type test objectives [2].

## 8. References

- **[1]** [DVWA File Upload Low Security Source](https://github.com/digininja/DVWA/blob/master/vulnerabilities/upload/source/low.php)
- **[2]** [OWASP Web Security Testing Guide 4.2: Test Upload of Unexpected File Types](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/10-Business_Logic_Testing/08-Test_Upload_of_Unexpected_File_Types/)