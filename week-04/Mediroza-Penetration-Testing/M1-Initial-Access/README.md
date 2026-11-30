
# M1 - Initial Access

## Objective

Investigate the authorised project target and document findings related to the initial access milestone.

## Target

https://medirozahospital.com

## Project Details

- **Client:** Mediroza General Hospital
- **Project:** Networkwalks Penetration Testing
- **Batch:** B083
- **Milestone:** M1 - Initial Access
- **Testing Type:** Black-box Web Application Penetration Testing

## 1. Public Website Reconnaissance

The homepage contains navigation links for:

- Home
- About
- Doctors
- Contact
- Patient Portal
- Staff Login

Publicly accessible pages inspected:

- `index.html`
- `about.html`
- `doctors.html`
- `contact.html`

## 2. Login Pages

The following login pages were identified:

- Patient Portal: `/patient/login.php`
- Staff Login: `/staff/login.php`

Initial observations:

- Both login pages returned HTTP 200 OK.
- Both forms use the POST method.
- Both forms submit to `login.php`.
- Username and password input fields were identified.
- No valid user credentials were supplied.

### Authentication Testing

During authorised patient portal testing, a specially crafted username input resulted in access to three password-protected PDF reports.

This behavior indicates a potential SQL injection-based authentication bypass.

The exact request and response should be retained as supporting evidence. The finding should not be considered fully validated without reviewing the original HTTP request, response and resulting authenticated session.

## 3. TLS Configuration

The following observations were recorded:

- HTTPS connection observed.
- TLS 1.3 observed.
- Certificate reported as valid and trusted.
- Certificate expiry: 1 March 2027.

These observations confirm that HTTPS was configured during the assessment. They do not independently establish that the entire TLS configuration is secure.

## 4. HTTP Response Headers

The following security headers were not observed in the captured homepage, Patient Portal and Staff Login responses:

- Strict-Transport-Security
- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Referrer-Policy
- Permissions-Policy

These are preliminary configuration observations. Their absence does not independently establish an exploitable vulnerability.

## 5. Technology Disclosure

The Patient Portal and Staff Login responses exposed:

| Attribute | Observation |
|---|---|
| Web Server | LiteSpeed |
| PHP Version | PHP/8.2.36 |

Technology disclosure provides information about the target environment but does not independently establish a vulnerability.

## 6. Session Cookie Configuration

The observed `PHPSESSID` cookie had the following attributes:

| Attribute | Observation |
|---|---|
| Secure | Enabled |
| HttpOnly | Not enabled |
| SameSite | Not specified |
| Path | `/` |
| Expiry | Session |

The session identifier remained unchanged after a page refresh.

This limited observation does not establish a session fixation vulnerability. Session rotation and lifecycle behavior require further validation.

## 7. Login Form Inspection

### Patient Portal

The Patient Portal form contained:

- Username input
- Password input
- Show-password checkbox
- Sign-in button

Additional observations:

- `autocomplete="off"` was present on username and password fields.
- No hidden input fields were identified in the inspected form.
- No visible CSRF token was identified in the inspected form markup.
- No client-side `required` attributes were observed.

### Staff Login

The Staff Login form contained:

- Staff ID input
- Password input
- Sign-in button

No visible hidden fields or CSRF tokens were identified in the inspected markup.

These observations alone do not establish a CSRF or authentication vulnerability.

## 8. Publicly Available Website Resources

The following resources were inspected:

- `robots.txt`
- `sitemap.xml`
- `styles.css`

The sitemap listed four public pages:

- `index.html`
- `about.html`
- `doctors.html`
- `contact.html`

The inspected homepage source did not contain visible JavaScript script tags or `/api/` references.

The stylesheet contained presentation rules for the website, authentication pages and patient portal interface.

No sensitive configuration or credentials were identified in the inspected stylesheet.

## 9. WHOIS Domain Reconnaissance

**Tool:** WHOIS

**Command:**

```bash
whois medirozahospital.com
```

Observed results:

| Attribute | Result |
|---|---|
| Domain | medirozahospital.com |
| Registrar | NameCheap, Inc. |
| Creation Date | 14 August 2026 |
| Expiry Date | 14 August 2027 |
| Domain Status | clientTransferProhibited |
| Name Server 1 | dns1.namecheaphosting.com |
| Name Server 2 | dns2.namecheaphosting.com |
| DNSSEC | Unsigned |

The registrant information was protected by a privacy service.

**Observation:** WHOIS provided domain registration, registrar and DNS infrastructure information. No direct vulnerability was established.

## 10. DNS A Record Lookup

**Tool:** DIG

**Command:**

```bash
dig medirozahospital.com A
```

Observed results:

| Attribute | Result |
|---|---|
| Record Type | A |
| Resolved IPv4 | 199.188.201.16 |
| TTL | 14400 seconds |
| DNS Resolver | 8.8.8.8 |
| Query Time | 168 ms |
| Status | NOERROR |

**Observation:** The domain successfully resolved to IPv4 address `199.188.201.16`.

## 11. DNS MX Record Lookup

**Tool:** DIG

**Command:**

```bash
dig medirozahospital.com MX
```

Observed results:

| Priority | Mail Server |
|---:|---|
| 5 | mx1-hosting.jellyfish.systems |
| 10 | mx2-hosting.jellyfish.systems |
| 20 | mx3-hosting.jellyfish.systems |

Additional observations:

- TTL: 14400 seconds
- Query time: 124 ms
- Status: NOERROR

**Observation:** Three mail exchange records were identified. Lower priority values indicate preferred mail servers.

## 12. DNS NS Record Lookup

**Tool:** DIG

**Command:**

```bash
dig medirozahospital.com NS
```

Observed results:

| Attribute | Result |
|---|---|
| Name Server 1 | dns1.namecheaphosting.com |
| Name Server 2 | dns2.namecheaphosting.com |
| TTL | 21600 seconds |
| Query Time | 96 ms |
| Status | NOERROR |

**Observation:** Two Namecheap Hosting name servers were identified. These match the name servers reported by WHOIS.

## 13. DNS Reconnaissance Summary

The DNS and WHOIS activities identified:

- Domain registration information
- Registrar information
- IPv4 address resolution
- Three mail exchange records
- Two name server records
- DNSSEC configuration status

These results provide information about the domain's public DNS infrastructure. They do not independently establish exploitable vulnerabilities.

## 14. PDF Report Retrieval and Encryption Assessment

During authorised patient portal testing, three password-protected PDF reports were retrieved.

The reports were subsequently assessed under M2.

Observed results:

- All three PDF files were password-protected.
- Password hashes were successfully extracted.
- Offline dictionary testing recovered all three passwords.
- All three PDF reports were successfully opened and verified.
- The reports used Standard V2.3 128-bit PDF encryption.
- Report 3 metadata identified the RC4 encryption algorithm.
- PDF metadata exposed document-generation information, including the CMS version and reporting module.

The recovered passwords and patient-identifying information are excluded from this README.

## 15. Evidence

Screenshots and supporting evidence are stored in the project Evidence folders.

Evidence includes:

- Homepage screenshot
- About page screenshot
- Doctors page screenshot
- Contact page screenshot
- Patient Portal login page
- Staff Login page
- Homepage response headers
- Patient Portal response headers
- Staff Login response headers
- TLS certificate details
- TLS connection details
- Session cookie attributes
- Patient login form inspection
- Staff login form inspection
- Authentication testing request and response
- PDF retrieval evidence
- PDF encryption analysis
- PDF metadata analysis
- Robots.txt
- Sitemap.xml
- Stylesheet inspection
- WHOIS reconnaissance output
- DNS A record output
- DNS MX record output
- DNS NS record output

Sensitive session values, recovered passwords, patient information and other confidential data must be redacted before publishing or sharing evidence.

## 16. Testing Limitations

- Authenticated staff portal behavior has not been fully assessed.
- The reported patient portal authentication bypass requires preservation and review of the original HTTP request and response.
- Session rotation behavior has not been fully tested.
- The absence of visible CSRF tokens does not establish a CSRF vulnerability.
- TLS configuration was observed, but a complete cryptographic configuration assessment was not performed.
- Findings are limited to the activities and evidence collected during the authorised assessment.

## 17. Scope and Safety

All testing was conducted under the authorised project scope.

The assessment followed these restrictions:

- No social engineering.
- No denial-of-service testing.
- No destructive testing.
- No unauthorised access to out-of-scope resources.
- No publication of genuine patient or employee information.
- Sensitive evidence must be redacted before sharing.

Further testing must follow the mentor's explicit scope instructions.

## 18. Overall Status

| Activity | Status |
|---|---|
| Public website reconnaissance | Completed |
| WHOIS enumeration | Completed |
| DNS enumeration | Completed |
| Login page identification | Completed |
| HTTP header inspection | Completed |
| TLS inspection | Completed |
| Session cookie inspection | Completed |
| Login form inspection | Completed |
| Patient portal authentication testing | Access behavior observed; evidence validation required |
| PDF report retrieval | Completed |
| PDF encryption assessment | Completed under M2 |
| PDF metadata analysis | Completed under M3 investigation |

**M1 Status:** Initial reconnaissance completed. Patient portal access behavior observed and three password-protected PDF reports retrieved. Final authentication finding validation and evidence review remain necessary.

---

**Project:** Networkwalks Penetration Testing  
**Batch:** B084  
**Target:** Mediroza General Hospital
