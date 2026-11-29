\# M3 - Database Exposure Finding



\## Finding

Publicly accessible database backup containing confidential employee and shareholder information.



\## Affected Resource

`https://medirozahospital.com/old/mediroza\_db\_backup\_2019.sql`



\## Evidence

\- Public directory listing exposed the backup filename.

\- The SQL backup was downloadable without authentication.

\- Database tables identified: `staff` and `shareholders`.

\- 30 staff records identified.

\- 10 shareholder records identified.

\- Staff table included salary information, national identification numbers and contact details.

\- Shareholder table included ownership percentages, shares held and share classes.

\- SHA-256 hash recorded as evidence of file integrity.



\## Impact

An unauthenticated external party could access confidential employee and shareholder information.



Potential consequences include identity theft, targeted fraud, privacy violations and exposure of commercially sensitive ownership information.



\## Preliminary Severity

\*\*High\*\*



Final severity should be determined using the organization's risk assessment framework.



\## Root Cause

A database backup was stored within a publicly accessible web directory without adequate access restrictions.



\## Recommended Remediation

1\. Immediately remove public access to the exposed backup.

2\. Store database backups outside the web root.

3\. Disable directory listing where it is not required.

4\. Review web server access logs for possible unauthorized downloads.

5\. Review the backup for exposed credentials or secrets and rotate affected credentials.

6\. Review the server for other publicly accessible sensitive files.

7\. Implement periodic checks for accidental data exposure.



\## Additional Observations

\- Backup filename: `mediroza\_db\_backup\_2019.sql`

\- Date recorded in SQL comments: `2019-08-27`

\- Web server Last Modified timestamp: `2026-09-04`

\- CMS version identified in PDF metadata: `Mediroza CMS 1.4.2`

\- Database name: `mediroza\_hr` (subject to verification against the SQL dump).



The difference between the SQL comment date and the server modification timestamp requires further investigation. The timestamps alone do not establish when the backup was originally created.



\## Conclusion

The assessment confirmed unauthenticated access to a database backup containing 30 staff records and 10 shareholder records. This represents a significant confidentiality failure requiring immediate remediation and investigation.



