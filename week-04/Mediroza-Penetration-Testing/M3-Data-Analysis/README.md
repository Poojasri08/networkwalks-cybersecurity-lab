# M3 - Database Exposure Assessment

## Objective

Identify and document sensitive information exposed through publicly accessible resources on the Mediroza General Hospital web server.

The assessment focused on investigating the database exposure identified during reconnaissance, analysing the exposed database structure and determining the extent of confidential information disclosure.

## Target

https://medirozahospital.com

## Project Details

- **Client:** Mediroza General Hospital
- **Project:** Networkwalks Penetration Testing
- **Batch:** B084
- **Milestone:** M3 - Database Exposure
- **Testing Type:** Black-box Web Application Penetration Testing

## 1. Initial Reconnaissance

During reconnaissance, the following resource was identified in the website's `robots.txt` file:

```text
Disallow: /old/
```

The presence of this entry indicated a directory excluded from search engine crawling.

Further investigation, within the authorised assessment scope, identified that the directory was publicly accessible.

**Observation:** The robots.txt entry did not provide access control or prevent direct access to the directory.

## 2. Public Directory Listing

**Target URL:**

```text
https://medirozahospital.com/old/
```

**Tool:** curl

**Command:**

```bash
curl -sL https://medirozahospital.com/old/
```

The server returned a directory listing containing the following file:

```text
mediroza_db_backup_2019.sql
```

Observed details:

| Attribute | Result |
|---|---|
| Directory | `/old/` |
| Filename | `mediroza_db_backup_2019.sql` |
| File Size | 6,346 bytes |
| Last Modified | 4 September 2026 |
| Authentication Required | No |

**Finding:** A database backup was publicly discoverable through an accessible directory listing.

## 3. Database Backup Retrieval

**Tool:** curl

The identified SQL backup was downloaded to the local Kali Linux assessment environment.

Command:

```bash
mkdir -p ~/Mediroza-M3

cd ~/Mediroza-M3

curl -fL https://medirozahospital.com/old/mediroza_db_backup_2019.sql -o mediroza_db_backup_2019.sql
```

The download completed successfully.

Observed file size:

```text
6,346 bytes
```

**Finding:** The database backup could be downloaded without authentication.

## 4. File Integrity Verification

**Tool:** SHA-256

Command:

```bash
sha256sum mediroza_db_backup_2019.sql
```

Observed SHA-256 hash:

```text
15d8b49ae104b073d5b0a7289189bdc3940bbab96168e9bdac882ac59feed257
```

The hash was recorded to identify the downloaded file and support evidence integrity verification.

## 5. Database Structure Analysis

The downloaded SQL file was inspected locally to identify the database tables.

**Tool:** grep

Command:

```bash
grep -inE '^[[:space:]]*CREATE TABLE' mediroza_db_backup_2019.sql
```

Two relevant database tables were identified:

```text
CREATE TABLE `staff`
CREATE TABLE `shareholders`
```

### Staff Table

The `staff` table contained the following fields:

- id
- full_name
- job_title
- department
- email
- phone
- national_id
- monthly_salary_zar
- date_joined

**Security observation:** The table contained personally identifiable employee information, contact information, employment details and monthly salary information.

### Shareholders Table

The `shareholders` table contained the following fields:

- id
- shareholder_name
- share_percent
- shares_held
- share_class

**Security observation:** The table contained confidential shareholder identity and ownership information.

## 6. Exposed Record Analysis

The SQL backup was analysed locally to determine the number of exposed records.

The following results were identified:

| Database Table | Exposed Records |
|---|---:|
| staff | 30 |
| shareholders | 10 |
| **Total** | **40** |

### Staff Information

The 30 staff records included:

- Employee names
- Job titles
- Departments
- Email addresses
- Phone numbers
- National identification numbers
- Monthly salaries
- Joining dates

### Shareholder Information

The 10 shareholder records included:

- Shareholder names
- Ownership percentages
- Number of shares held
- Share classes

Individual employee and shareholder values are intentionally excluded from this documentation.

## 7. Additional Database Observations

The SQL backup contained the following database identification information:

| Attribute | Observation |
|---|---|
| Database Name | mediroza_hr |
| Backup Filename | mediroza_db_backup_2019.sql |
| Date Recorded in SQL Comments | 27 August 2019 |
| Web Server Last Modified | 4 September 2026 |
| Database Tables Identified | 2 relevant tables |

The difference between the date recorded in the SQL comments and the web server's Last Modified timestamp requires further verification.

These timestamps alone do not establish the original database backup creation date.

## 8. Security Findings

### Finding 1: Publicly Accessible Database Backup

**Severity: High**

A database backup was stored in a publicly accessible web directory and could be downloaded without authentication.

**Evidence:**
- Public directory listing.
- Successful HTTP download.
- Local SQL file availability.
- SHA-256 hash recorded.

**Impact:**

An unauthenticated external party could obtain a copy of the database backup and inspect its contents.

### Finding 2: Employee Information Disclosure

**Severity: High**

The exposed `staff` table contained 30 employee records.

The information included national identification numbers, contact details, employment information and monthly salary values.

**Impact:**

Potential consequences include:

- Identity theft
- Targeted fraud
- Employee privacy violations
- Salary confidentiality breaches
- Targeted social engineering

### Finding 3: Shareholder Information Disclosure

**Severity: High**

The exposed `shareholders` table contained 10 shareholder records, including ownership percentages and shareholding information.

**Impact:**

Disclosure could expose commercially sensitive ownership information and create opportunities for targeted fraud or misuse.

## 9. Root Cause

The database backup was stored within a publicly accessible web directory without sufficient access restrictions.

The server also permitted directory listing, allowing visitors to discover the backup filename.

## 10. Recommended Remediation

1. Immediately remove public access to the exposed database backup.
2. Store database backups outside the public web root.
3. Disable directory listing unless explicitly required.
4. Implement server-level access restrictions for backup and archive files.
5. Review web server access logs to determine whether unauthorized parties downloaded the backup.
6. Assess potential exposure of employee identifiers and contact information.
7. Rotate any credentials or secrets found in the backup.
8. Review other directories for accidentally exposed backups or sensitive files.
9. Establish secure backup storage and access-control procedures.
10. Perform regular security assessments to identify accidental data exposure.

## 11. Evidence Collection

The following evidence was collected and organised in the local M3 Evidence folder:

| Evidence ID | Description |
|---|---|
| M3-01 | Public directory listing |
| M3-02 | Database backup download and file size |
| M3-03 | SHA-256 hash and database table names |
| M3-04 | Staff and shareholder record counts |

Evidence directory:

```text
~/Mediroza-M3/Evidence/
```

The original SQL backup and unredacted database contents are retained privately and are not included in the public documentation.

## 12. Testing Limitations

- The assessment was limited to the authorised target and identified database backup.
- No destructive database operations were performed.
- No database modification was attempted.
- No evidence was established regarding access by unrelated third parties.
- The assessment confirmed exposure of the identified records but did not establish whether additional database backups exist.
- The original creation date of the backup requires further verification.
- The assessment does not establish whether the exposed information represents genuine or synthetic records. Any uncertainty must be resolved with the project mentor before wider disclosure.

## 13. Conclusion

The M3 assessment confirmed that a database backup was publicly accessible through the `/old/` directory of the Mediroza General Hospital website.

Analysis of the backup identified two relevant database tables containing:

- 30 employee records
- 10 shareholder records

The exposed information included employee salary details, national identification numbers, contact information and shareholder ownership information.

The exposure represents a significant confidentiality failure and requires immediate remediation.

The organisation should remove the publicly accessible backup, review access logs and implement appropriate backup storage and access-control procedures.

## 14. Final Status

| Activity | Status |
|---|---|
| Reconnaissance clue identification | Completed |
| Public directory listing inspection | Completed |
| Database backup retrieval | Completed |
| File integrity verification | Completed |
| Database table identification | Completed |
| Staff record count | 30 identified |
| Shareholder record count | 10 identified |
| Sensitive data exposure assessment | Completed |
| Evidence collection | Completed |
| Remediation recommendations | Completed |
| Final report preparation | Completed |

**M3 Status: Completed**

---

**Project:** Networkwalks Penetration Testing  
**Batch:** B084  
**Target:** Mediroza General Hospital

# M3 - Database Exposure Assessment

## Objective

Identify and document sensitive information exposed through publicly accessible resources on the Mediroza General Hospital web server.

The assessment focused on investigating the database exposure identified during reconnaissance, analysing the exposed database structure and determining the extent of confidential information disclosure.

## Target

https://medirozahospital.com

## Project Details

- **Client:** Mediroza General Hospital
- **Project:** Networkwalks Penetration Testing
- **Batch:** B084
- **Milestone:** M3 - Database Exposure
- **Testing Type:** Black-box Web Application Penetration Testing

## 1. Initial Reconnaissance

During reconnaissance, the following resource was identified in the website's `robots.txt` file:

```text
Disallow: /old/
```

The presence of this entry indicated a directory excluded from search engine crawling.

Further investigation, within the authorised assessment scope, identified that the directory was publicly accessible.

**Observation:** The robots.txt entry did not provide access control or prevent direct access to the directory.

## 2. Public Directory Listing

**Target URL:**

```text
https://medirozahospital.com/old/
```

**Tool:** curl

**Command:**

```bash
curl -sL https://medirozahospital.com/old/
```

The server returned a directory listing containing the following file:

```text
mediroza_db_backup_2019.sql
```

Observed details:

| Attribute | Result |
|---|---|
| Directory | `/old/` |
| Filename | `mediroza_db_backup_2019.sql` |
| File Size | 6,346 bytes |
| Last Modified | 4 September 2026 |
| Authentication Required | No |

**Finding:** A database backup was publicly discoverable through an accessible directory listing.

## 3. Database Backup Retrieval

**Tool:** curl

The identified SQL backup was downloaded to the local Kali Linux assessment environment.

Command:

```bash
mkdir -p ~/Mediroza-M3

cd ~/Mediroza-M3

curl -fL https://medirozahospital.com/old/mediroza_db_backup_2019.sql -o mediroza_db_backup_2019.sql
```

The download completed successfully.

Observed file size:

```text
6,346 bytes
```

**Finding:** The database backup could be downloaded without authentication.

## 4. File Integrity Verification

**Tool:** SHA-256

Command:

```bash
sha256sum mediroza_db_backup_2019.sql
```

Observed SHA-256 hash:

```text
15d8b49ae104b073d5b0a7289189bdc3940bbab96168e9bdac882ac59feed257
```

The hash was recorded to identify the downloaded file and support evidence integrity verification.

## 5. Database Structure Analysis

The downloaded SQL file was inspected locally to identify the database tables.

**Tool:** grep

Command:

```bash
grep -inE '^[[:space:]]*CREATE TABLE' mediroza_db_backup_2019.sql
```

Two relevant database tables were identified:

```text
CREATE TABLE `staff`
CREATE TABLE `shareholders`
```

### Staff Table

The `staff` table contained the following fields:

- id
- full_name
- job_title
- department
- email
- phone
- national_id
- monthly_salary_zar
- date_joined

**Security observation:** The table contained personally identifiable employee information, contact information, employment details and monthly salary information.

### Shareholders Table

The `shareholders` table contained the following fields:

- id
- shareholder_name
- share_percent
- shares_held
- share_class

**Security observation:** The table contained confidential shareholder identity and ownership information.

## 6. Exposed Record Analysis

The SQL backup was analysed locally to determine the number of exposed records.

The following results were identified:

| Database Table | Exposed Records |
|---|---:|
| staff | 30 |
| shareholders | 10 |
| **Total** | **40** |

### Staff Information

The 30 staff records included:

- Employee names
- Job titles
- Departments
- Email addresses
- Phone numbers
- National identification numbers
- Monthly salaries
- Joining dates

### Shareholder Information

The 10 shareholder records included:

- Shareholder names
- Ownership percentages
- Number of shares held
- Share classes

Individual employee and shareholder values are intentionally excluded from this documentation.

## 7. Additional Database Observations

The SQL backup contained the following database identification information:

| Attribute | Observation |
|---|---|
| Database Name | mediroza_hr |
| Backup Filename | mediroza_db_backup_2019.sql |
| Date Recorded in SQL Comments | 27 August 2019 |
| Web Server Last Modified | 4 September 2026 |
| Database Tables Identified | 2 relevant tables |

The difference between the date recorded in the SQL comments and the web server's Last Modified timestamp requires further verification.

These timestamps alone do not establish the original database backup creation date.

## 8. Security Findings

### Finding 1: Publicly Accessible Database Backup

**Severity: High**

A database backup was stored in a publicly accessible web directory and could be downloaded without authentication.

**Evidence:**
- Public directory listing.
- Successful HTTP download.
- Local SQL file availability.
- SHA-256 hash recorded.

**Impact:**

An unauthenticated external party could obtain a copy of the database backup and inspect its contents.

### Finding 2: Employee Information Disclosure

**Severity: High**

The exposed `staff` table contained 30 employee records.

The information included national identification numbers, contact details, employment information and monthly salary values.

**Impact:**

Potential consequences include:

- Identity theft
- Targeted fraud
- Employee privacy violations
- Salary confidentiality breaches
- Targeted social engineering

### Finding 3: Shareholder Information Disclosure

**Severity: High**

The exposed `shareholders` table contained 10 shareholder records, including ownership percentages and shareholding information.

**Impact:**

Disclosure could expose commercially sensitive ownership information and create opportunities for targeted fraud or misuse.

## 9. Root Cause

The database backup was stored within a publicly accessible web directory without sufficient access restrictions.

The server also permitted directory listing, allowing visitors to discover the backup filename.

## 10. Recommended Remediation

1. Immediately remove public access to the exposed database backup.
2. Store database backups outside the public web root.
3. Disable directory listing unless explicitly required.
4. Implement server-level access restrictions for backup and archive files.
5. Review web server access logs to determine whether unauthorized parties downloaded the backup.
6. Assess potential exposure of employee identifiers and contact information.
7. Rotate any credentials or secrets found in the backup.
8. Review other directories for accidentally exposed backups or sensitive files.
9. Establish secure backup storage and access-control procedures.
10. Perform regular security assessments to identify accidental data exposure.

## 11. Evidence Collection

The following evidence was collected and organised in the local M3 Evidence folder:

| Evidence ID | Description |
|---|---|
| M3-01 | Public directory listing |
| M3-02 | Database backup download and file size |
| M3-03 | SHA-256 hash and database table names |
| M3-04 | Staff and shareholder record counts |

Evidence directory:

```text
~/Mediroza-M3/Evidence/
```

The original SQL backup and unredacted database contents are retained privately and are not included in the public documentation.

## 12. Testing Limitations

- The assessment was limited to the authorised target and identified database backup.
- No destructive database operations were performed.
- No database modification was attempted.
- No evidence was established regarding access by unrelated third parties.
- The assessment confirmed exposure of the identified records but did not establish whether additional database backups exist.
- The original creation date of the backup requires further verification.
- The assessment does not establish whether the exposed information represents genuine or synthetic records. Any uncertainty must be resolved with the project mentor before wider disclosure.

## 13. Conclusion

The M3 assessment confirmed that a database backup was publicly accessible through the `/old/` directory of the Mediroza General Hospital website.

Analysis of the backup identified two relevant database tables containing:

- 30 employee records
- 10 shareholder records

The exposed information included employee salary details, national identification numbers, contact information and shareholder ownership information.

The exposure represents a significant confidentiality failure and requires immediate remediation.

The organisation should remove the publicly accessible backup, review access logs and implement appropriate backup storage and access-control procedures.

## 14. Final Status

| Activity | Status |
|---|---|
| Reconnaissance clue identification | Completed |
| Public directory listing inspection | Completed |
| Database backup retrieval | Completed |
| File integrity verification | Completed |
| Database table identification | Completed |
| Staff record count | 30 identified |
| Shareholder record count | 10 identified |
| Sensitive data exposure assessment | Completed |
| Evidence collection | Completed |
| Remediation recommendations | Completed |
| Final report preparation | Completed |

**M3 Status: Completed**

---

**Project:** Networkwalks Penetration Testing  
**Batch:** B084  
**Target:** Mediroza General Hospital
