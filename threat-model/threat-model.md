
# STRIDE Threat Model – Microfinance Demo Application

**Application:** Flask Microfinance Demo App  
**Assessment Type:** Static Design and Source Code Review  
**Framework:** Python Flask  
**Data Storage:** JSON files  
**Assessment Status:** Initial Security Assessment  
**Prepared by:** Syed Sharrif Hussain

## 1. Executive Summary

This document presents a STRIDE-based security threat assessment of the Microfinance Demo Application.

The application provides user registration, authentication, session management, borrower listing, borrower profiles and logout functionality.

The assessment identified potential security risks involving authentication, session security, borrower data access, audit logging, request handling and application configuration.

This assessment is based on source code review only. No live penetration testing or production security changes were performed.

## 2. Scope

The assessment covers:

- User Registration
- User Login
- Session Management
- Borrower List
- Borrower Profile
- Logout
- JSON Data Storage
- Flask Application Configuration

## 3. Critical Assets

| Asset ID | Asset | Description |
|---|---|---|
| A-01 | User Credentials | Usernames and password hashes |
| A-02 | Session Data | Authenticated user session |
| A-03 | Borrower Records | Borrower names, loan amounts and status |
| A-04 | Authentication Logic | Registration and login functionality |
| A-05 | Application Secret | Flask session-signing secret |
| A-06 | Application Availability | Availability of the Flask application |
| A-07 | Source Code | Application logic and configuration |

## 4. Application Architecture

The application consists of:

- External user accessing the application through a browser.
- Flask web application handling registration and login.
- Session management for authenticated users.
- Borrower list and profile functionality.
- JSON-based storage using `users.json` and `borrowers.json`.

The application uses local JSON files instead of a database.
![Microfinance Application STRIDE Threat Model](threat-model/diagrams/threat_model.png)
## 5. STRIDE Threat Register

### TH-01: Login Brute-Force Attack

**Category:** Spoofing  
**Severity:** High  
**Affected Asset:** A-01

**Description:** An attacker could repeatedly attempt different username and password combinations because login rate limiting and account lockout controls are not visible in the reviewed code.

**Code Reference:** [app.py, lines 80–94](https://github.com/sharrifhussain/Threat-model-using-STRIDE/blob/main/app.py#L80-L94).

**Recommended Mitigation:**
- Implement login rate limiting.
- Introduce temporary account lockout or progressive delays.
- Monitor repeated authentication failures.
- Consider multi-factor authentication.

### TH-02: Unauthorized Borrower Data Modification

**Category:** Tampering  
**Severity:** Medium

**Affected Asset:** A-03

**Description:** Borrower records are stored in a local JSON file. Unauthorized filesystem access could allow modification or deletion of borrower information.

**Code Reference:** [app.py, lines 19–22](https://github.com/sharrifhussain/Threat-model-using-STRIDE/blob/main/app.py#L19-L22) and [lines 30–32](https://github.com/sharrifhussain/Threat-model-using-STRIDE/blob/main/app.py#L30-L32).

**Recommended Mitigation:**
- Restrict filesystem permissions.
- Implement controlled data modification workflows.
- Maintain protected backups.
- Consider database-level access controls and integrity monitoring.

### TH-03: Missing Audit Logging

**Category:** Repudiation  
**Severity:** Medium

**Affected Asset:** A-03, A-04

**Description:** The reviewed application does not implement dedicated audit logging for authentication events or borrower record access. This could make it difficult to investigate suspicious activity.

**Code Reference:** [app.py (complete source file)](https://github.com/sharrifhussain/Threat-model-using-STRIDE/blob/main/app.py).

**Recommended Mitigation:**
- Record successful and failed login attempts.
- Log borrower profile access and administrative actions.
- Protect logs against unauthorized modification.
- Include timestamps and relevant user identifiers.

### TH-04: Unauthorized Borrower Record Access

**Category:** Information Disclosure  
**Severity:** High

**Affected Asset:** A-03

**Description:** Any authenticated user can access the borrower list and individual borrower profiles. No borrower ownership checks or role-based access restrictions are visible.

**Code Reference:** [app.py, lines 107–150](https://github.com/sharrifhussain/Threat-model-using-STRIDE/blob/main/app.py#L107-L150).

**Recommended Mitigation:**
- Implement role-based access control.
- Enforce borrower-level authorization.
- Restrict sensitive financial information to authorized users.
- Log access to borrower records.

### TH-05: Weak Default Flask Secret Key

**Category:** Spoofing / Elevation of Privilege  
**Severity:** High

**Affected Asset:** A-02, A-05

**Description:** The application contains a hardcoded fallback secret key. If the environment variable is not configured, the known demo secret is used to sign Flask session cookies. An attacker who knows the key may be able to forge session data.

**Code Reference:** [app.py, lines 14–17](https://github.com/sharrifhussain/Threat-model-using-STRIDE/blob/main/app.py#L14-L17).

**Recommended Mitigation:**
- Require a strong randomly generated secret key.
- Remove the hardcoded fallback.
- Store secrets securely in environment configuration or a secret manager.
- Rotate compromised secrets.

### TH-06: Denial of Service Through Excessive Requests

**Category:** Denial of Service  
**Severity:** Medium

**Affected Asset:** A-06

**Description:** No request rate limiting or explicit request-size restrictions are visible in the reviewed application. Excessive requests could consume application resources.

**Code Reference:** [app.py, lines 50–104](https://github.com/sharrifhussain/Threat-model-using-STRIDE/blob/main/app.py#L50-L104).

**Recommended Mitigation:**
- Apply request rate limiting.
- Configure request-size limits.
- Use appropriate server-side resource limits.
- Monitor unusual request patterns.

### TH-07: Missing Role-Based Access Control

**Category:** Elevation of Privilege  
**Severity:** Medium

**Affected Asset:** A-03, A-04

**Description:** The application authenticates users but does not define separate roles or permissions. All authenticated users appear to receive the same borrower access.

**Code Reference:** [app.py, lines 107–150](https://github.com/sharrifhussain/Threat-model-using-STRIDE/blob/main/app.py#L107-L150).

**Recommended Mitigation:**
- Define appropriate user roles.
- Apply least-privilege permissions.
- Enforce authorization on every protected route.
- Test access restrictions for different roles.

### TH-08: Cross-Site Request Forgery

**Category:** Tampering  
**Severity:** Medium

**Affected Asset:** A-01, A-02

**Description:** The reviewed registration and login forms do not show CSRF token protection. Cross-site requests could potentially trigger unwanted actions through an authenticated browser session.

**Code Reference:** [app.py, lines 50–104](https://github.com/sharrifhussain/Threat-model-using-STRIDE/blob/main/app.py#L50-L104).

**Recommended Mitigation:**
- Implement CSRF protection using Flask-WTF or an equivalent mechanism.
- Validate request tokens on state-changing operations.
- Use appropriate cookie security settings.

### TH-09: Potential Cross-Site Scripting in Borrower List

**Category:** Tampering / Information Disclosure  
**Severity:** Medium

**Affected Asset:** A-03, A-02

**Description:** Borrower names are inserted directly into an HTML string using Python f-string interpolation. If untrusted content reaches the borrower name field, it may introduce executable HTML or JavaScript.

**Code Reference:** [app.py, lines 114–123](https://github.com/sharrifhussain/Threat-model-using-STRIDE/blob/main/app.py#L114-L123).

**Recommended Mitigation:**
- Use a template engine with automatic HTML escaping.
- Avoid inserting untrusted values directly into HTML.
- Validate and safely encode user-controlled content.
- Apply a suitable Content Security Policy.

## 6. Existing Security Controls

The following positive controls were observed during source code review:

| Control | Evidence | Assessment |
|---|---|---|
| Password Hashing | `generate_password_hash()` at line 64 | Implemented |
| Password Verification | `check_password_hash()` at lines 88–90 | Implemented |
| Login Authentication Check | Lines 86–94 | Implemented |
| Session Check | Lines 109–110 and 130–131 | Implemented |
| Logout Session Clearing | Line 155 | Implemented |
| Basic Input Validation | Lines 53–57 | Implemented |

These controls do not establish that the application is secure against all relevant attacks.

## 7. Risk Summary

| Severity | Number of Threats |
|---|---:|
| High | 3 |
| Medium | 6 |
| Low | 0 |

These are preliminary qualitative ratings based on the observed design and code. A formal risk assessment should validate likelihood and business impact.

## 8. Assessment Limitations

- Assessment was limited to static source code review.
- No penetration testing was performed.
- No live vulnerability scanning was performed.
- No production configuration was reviewed.
- No infrastructure-level security validation was performed.
- Findings describe potential risks, not confirmed exploitation.

## 9. Conclusion

The STRIDE assessment identified potential security weaknesses in authentication protection, session configuration, borrower data authorization, audit logging, request protection and HTML output handling.

Password hashing and authentication checks are positive existing controls. However, additional security controls are recommended before the application is considered suitable for deployment beyond a controlled demonstration environment.

## 10. Recommended Next Steps

1. Implement stronger session-secret management.
2. Introduce authentication rate limiting.
3. Implement role-based and borrower-level authorization.
4. Add audit logging.
5. Implement CSRF protection.
6. Improve safe HTML output handling.
7. Protect JSON storage and backup integrity.
8. Conduct further security testing after remediation.
