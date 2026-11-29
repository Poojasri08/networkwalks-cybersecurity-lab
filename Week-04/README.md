# Mediroza General Hospital - Web Application Penetration Testing

## Project Overview

This project involved conducting an authorised black-box web application penetration test against the Mediroza General Hospital website as part of the Networkwalks Cybersecurity Internship.

The assessment focused on identifying security weaknesses in publicly accessible web resources, authentication mechanisms, PDF document protection and exposed database files.

The project followed a milestone-based approach covering reconnaissance, initial access assessment, PDF security analysis, database exposure assessment and final reporting.

## Project Details

| Item | Details |
|---|---|
| Organisation | Networkwalks |
| Project Target | Mediroza General Hospital |
| Target URL | https://medirozahospital.com |
| Assessment Type | Black-Box Web Application Penetration Testing |
| Internship Batch | B083 |
| Testing Environment | Kali Linux |
| Project Type | Educational Security Assessment |

## Objectives

- Perform reconnaissance against the authorised target.
- Identify publicly exposed application resources.
- Assess patient portal authentication behaviour.
- Examine PDF password protection and encryption.
- Investigate the designated database backup exposure.
- Document security findings and recommend remediation measures.

## Milestones

### M1 - Initial Access and Reconnaissance

Activities performed:

- Website reconnaissance
- WHOIS information gathering
- DNS enumeration
- HTTP security-header inspection
- Technology identification
- Patient and staff login-page inspection
- Session-cookie inspection
- Patient directory-listing assessment
- Unauthenticated portal access testing

Key observations:

- Patient and staff login endpoints were identified.
- Several recommended HTTP security headers were not observed.
- The PHP session cookie lacked HttpOnly and SameSite attributes in the captured response.
- Directory listing was enabled under `/patient/`.
- Direct access to `/patient/reports/` returned HTTP 403.

### M2 - PDF Password and Encryption Assessment

Activities performed:

- Inspected three designated PDF reports.
- Examined PDF encryption properties.
- Extracted password hashes using pdf2john.
- Performed offline password auditing using Hashcat.
- Verified recovered passwords by opening the reports.
- Examined document metadata using ExifTool.

Key observations:

- All three designated PDF passwords were recovered through offline password auditing.
- RC4 encryption was identified in one report.
- PDF metadata exposed document-generation information.

### M3 - Database Exposure Assessment

Activities performed:

- Examined the designated publicly accessible directory.
- Retrieved the designated SQL backup after permission was reported.
- Calculated the SHA-256 hash.
- Identified database tables and their structures.
- Counted records without reproducing personal information in the report.

Key observations:

- A SQL backup was accessible through the `/old/` directory.
- Two tables were identified: `staff` and `shareholders`.
- The backup contained 30 staff records and 10 shareholder records.
- The staff table included employee-related personal and salary fields.
- The shareholder table included ownership-related information.

### M4 - Final Penetration Testing Report

The final milestone consolidates the assessment results into a professional penetration testing report.

The report includes:

- Executive Summary
- Scope and Methodology
- Findings and Proof of Exploitation
- Risk Ratings
- Recommendations and Remediation
- Supporting Evidence
- Conclusion

## Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Kali Linux | Testing environment |
| Burp Suite Community | HTTP request and response analysis |
| curl | HTTP requests and file retrieval |
| WhatWeb | Technology identification |
| WHOIS | Domain registration reconnaissance |
| nslookup | DNS enumeration |
| pdfinfo | PDF properties and encryption inspection |
| pdf2john | PDF hash extraction |
| Hashcat | Offline password auditing |
| ExifTool | PDF metadata analysis |
| SHA-256 | File integrity identification |

## Key Security Findings

| Finding | Severity |
|---|---|
| Reported patient portal authentication bypass behaviour | High |
| Publicly exposed database backup | High |
| Weak PDF password protection | High |
| Outdated RC4 encryption in one PDF | Medium |
| Missing HTTP security headers and incomplete cookie protections | Medium |

*Risk ratings are assessment judgments based on the observed findings. The authentication bypass requires supporting Burp evidence for definitive validation.*

## Recommendations

1. Use parameterised SQL queries and strengthen authentication validation.
2. Prevent unauthorised access to protected patient reports.
3. Remove database backups from publicly accessible directories.
4. Disable directory listing and review exposed files.
5. Use strong, randomly generated PDF passwords.
6. Replace obsolete RC4 encryption with modern encryption.
7. Configure appropriate HTTP security headers.
8. Set secure session-cookie attributes.
9. Review server logs for suspicious access.
10. Conduct regular security assessments and remediation verification.

## Project Structure

```text
Mediroza-Penetration-Testing/
│
├── M1-Initial-Access/
│   ├── README.md
│   └── Evidence/
│
├── M2-PDF-Security/
│   ├── README.md
│   └── Evidence/
│
├── M3-Database-Exposure/
│   ├── README.md
│   └── Evidence/
│
├── M4-Final-Report/
│   ├── Penetration-Testing-Report.pdf
│   └── Evidence/
│
└── README.md
```

## Conclusion

The Mediroza General Hospital assessment identified multiple security weaknesses involving web application configuration, authentication behaviour, document protection and database backup exposure.

The project provided practical experience in reconnaissance, HTTP analysis, authentication assessment, offline password auditing, metadata inspection, database exposure assessment and professional security reporting.

The findings and recommendations are documented to support remediation and improve the security of the assessed application.

## Disclaimer

This project was conducted as part of an authorised educational cybersecurity assessment under the Networkwalks programme.

Testing was limited to the approved project scope. These techniques must not be applied to systems without explicit written permission.

No passwords, recovered credentials, raw database backups or unredacted personal records are included in this repository.