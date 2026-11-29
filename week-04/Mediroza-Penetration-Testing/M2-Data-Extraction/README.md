\# M2 - PDF Encryption and Password Security Assessment



\## Objective



Assess the password protection and encryption security of three patient PDF reports obtained during the authorised Mediroza General Hospital penetration testing project.



The assessment focused on identifying the PDF encryption configuration, extracting password hashes, performing offline password recovery and verifying whether the recovered passwords successfully opened the reports.



\## Target



https://medirozahospital.com



\## Project Details



\- \*\*Client:\*\* Mediroza General Hospital

\- \*\*Project:\*\* Networkwalks Penetration Testing

\- \*\*Batch:\*\* B083

\- \*\*Milestone:\*\* M2 - PDF Encryption Assessment

\- \*\*Testing Type:\*\* Black-box Web Application Penetration Testing



\## 1. Assessment Environment



\*\*Operating System:\*\* Kali Linux



\*\*Tools Used:\*\*



| Tool | Purpose |

|---|---|

| pdfinfo | PDF encryption and document information inspection |

| pdf2john | PDF password hash extraction |

| Hashcat | Offline password recovery |

| ExifTool | PDF metadata and encryption inspection |

| John the Ripper | Initial hash format validation |



\*\*Wordlist Used:\*\*



`/usr/share/wordlists/rockyou.txt`



\## 2. PDF Files Assessed



Three password-protected PDF reports were obtained during authorised testing.



| Report | Filename | File Size |

|---|---|---:|

| Report 1 | patient\_report\_1.pdf | Approximately 3.6 KB |

| Report 2 | patient\_report\_2.pdf | Approximately 3.6 KB |

| Report 3 | patient\_report\_3.pdf | Approximately 3.7 KB |



All three files were successfully downloaded and stored in the local Kali Linux assessment workspace.



\## 3. Initial PDF Encryption Inspection



\*\*Tool:\*\* pdfinfo



The PDF files were initially inspected to determine whether password protection was enabled.



Example command:



```bash

pdfinfo patient\_report\_1.pdf

```



Observed result:



```text

Command Line Error: Incorrect password

```



An empty-password verification was also performed.



```bash

pdfinfo -upw '' patient\_report\_1.pdf

```



The report rejected the empty password.



The same password-protection behavior was observed when inspecting the other two reports.



\*\*Finding:\*\* All three PDF reports were password-protected.



\## 4. Password Hash Extraction



\*\*Tool:\*\* pdf2john



Password hashes were extracted from the three PDF documents for offline security assessment.



Commands used:



```bash

pdf2john patient\_report\_1.pdf > report1\_hash.txt



pdf2john patient\_report\_2.pdf > report2\_hash.txt



pdf2john patient\_report\_3.pdf > report3\_hash.txt

```



The extracted hashes were stored in separate local files.



The filename prefixes were removed to prepare the hashes for Hashcat processing.



Example:



```bash

sed 's/^\[^:]\*://' report1\_hash.txt > report1\_clean.txt

```



Equivalent processing was performed for Reports 2 and 3.



\*\*Observation:\*\* Password hashes were successfully extracted from all three PDF files.



\## 5. Offline Password Recovery



\*\*Tool:\*\* Hashcat



\*\*Hash mode:\*\* 10500 - PDF 1.4 to 1.6 (Acrobat 5-8)



\*\*Wordlist:\*\* RockYou



The extracted password hashes were tested locally using an offline dictionary-based recovery process.



Example command:



```bash

hashcat -m 10500 report1\_clean.txt /usr/share/wordlists/rockyou.txt

```



The same procedure was performed for Reports 2 and 3.



\### Results



| Report | Hash Extraction | Offline Recovery | Verification |

|---|---|---|---|

| Report 1 | Successful | Recovered | Opened successfully |

| Report 2 | Successful | Recovered | Opened successfully |

| Report 3 | Successful | Recovered | Opened successfully |



\*\*Overall result: 3 out of 3 PDF passwords were recovered.\*\*



All three recovered passwords were present in the RockYou dictionary.



The recovered passwords are intentionally excluded from this documentation.



\*\*Finding:\*\* All three PDF passwords were vulnerable to offline dictionary-based password recovery.



\## 6. PDF Encryption Analysis



\*\*Tools:\*\* pdfinfo and ExifTool



ExifTool inspection identified the following encryption configuration:



| Attribute | Observation |

|---|---|

| PDF Version | 1.4 |

| Encryption Standard | Standard V2.3 |

| Key Length | 128-bit |

| Password Protection | Enabled |



The Report 3 pdfinfo output explicitly identified the encryption algorithm as RC4.



The reports were also inspected using ExifTool after password recovery.



\*\*Important observation:\*\* A 128-bit key length does not automatically make an encryption configuration secure. RC4 is an obsolete encryption algorithm and should not be relied upon for protecting sensitive documents.



The available evidence does not independently establish that all three PDFs used RC4.



\## 7. PDF Metadata Inspection



The three reports were inspected using ExifTool after successful password recovery.



Example command:



```bash

exiftool -password 'RECOVERED\_PASSWORD' patient\_report\_1.pdf

```



The metadata inspection identified:



\- PDF version

\- Encryption configuration

\- Document title

\- Document author

\- Document subject

\- PDF producer

\- Document creator

\- Keywords

\- Page count



The reports identified:



| Metadata Attribute | Observation |

|---|---|

| PDF Producer | Mediroza Lab Reporting Module |

| PDF Creator | Mediroza CMS 1.4.2 |

| PDF Version | 1.4 |

| Page Count | 1 page per report |



Report 3 contained an additional metadata comment referencing a database backup directory.



This observation was investigated separately during M3.



Patient-identifying information and recovered passwords are excluded from this README.



\## 8. Security Findings



\### Finding 1: Weak PDF Passwords



\*\*Severity:\*\* High



All three PDF passwords were successfully recovered using offline dictionary-based testing.



The recovered passwords were present in a commonly available password dictionary.



\*\*Impact:\*\*



An attacker who obtains a copy of a protected PDF could potentially recover its password and access the document contents.



\### Finding 2: Outdated Encryption Algorithm



\*\*Severity:\*\* High



The Report 3 inspection identified RC4 encryption.



RC4 is considered obsolete and unsuitable for protecting sensitive information.



\*\*Impact:\*\*



Sensitive document confidentiality may be weakened by the use of outdated cryptographic protection.



\### Finding 3: Metadata Information Disclosure



\*\*Severity:\*\* Informational



The PDF metadata exposed document-generation details, including the reporting module and CMS version.



Report 3 also contained a comment referencing a database backup location.



\*\*Impact:\*\*



Metadata may disclose internal implementation details and infrastructure-related information that could assist further reconnaissance.



\## 9. Recommendations



1\. Replace weak and predictable PDF passwords with long, randomly generated passwords.

2\. Avoid passwords that appear in common password dictionaries.

3\. Use modern encryption configurations supported by the document-processing environment, such as AES-256.

4\. Avoid relying on obsolete algorithms such as RC4.

5\. Restrict access to sensitive reports through server-side authentication and authorization.

6\. Avoid exposing sensitive documents through predictable or publicly accessible URLs.

7\. Remove unnecessary internal comments and sensitive information from PDF metadata.

8\. Review existing patient documents and regenerate reports using secure encryption settings.

9\. Protect recovered passwords and encryption keys from unauthorized access.

10\. Periodically review document-generation and encryption configurations.



\## 10. Evidence



The following evidence was collected:



\- PDF password-protection inspection.

\- Empty-password rejection.

\- PDF hash extraction results.

\- Hashcat recovery results for all three reports.

\- Successful PDF opening verification.

\- PDF encryption inspection.

\- ExifTool metadata inspection.

\- Screenshots showing successful verification of all three reports.



Recovered passwords, complete password hashes and patient-identifying information must not be published in the repository.



\## 11. Testing Limitations



\- Password recovery was performed offline against locally stored PDF files.

\- The RockYou dictionary was used for password recovery.

\- No online password-guessing attempts were performed as part of this PDF assessment.

\- The assessment does not establish whether the original PDFs were accessed by unauthorized third parties.

\- RC4 was explicitly identified in Report 3. The encryption algorithm for the other reports should not be assumed to be identical without separate verification.

\- The assessment was limited to the three designated PDF reports.



\## 12. Conclusion



The M2 assessment confirmed that all three patient PDF reports were password-protected but their passwords could be recovered using offline dictionary-based testing.



The inspection also identified outdated RC4 encryption in Report 3 and internal document-generation metadata.



These findings demonstrate weaknesses in the password protection and document security configuration used for the assessed reports.



Stronger password policies, modern encryption, secure document storage and appropriate server-side access controls are recommended.



\## 13. Final Status



| Activity | Status |

|---|---|

| PDF file collection | Completed |

| Password-protection inspection | Completed |

| Empty-password verification | Completed |

| PDF hash extraction | Completed |

| Offline dictionary testing | Completed |

| Password recovery | 3/3 recovered |

| PDF opening verification | Completed |

| Encryption inspection | Completed |

| Metadata inspection | Completed |

| Evidence collection | Completed |



\*\*M2 Status: Completed\*\*



\---



\*\*Project:\*\* Networkwalks Penetration Testing  

\*\*Batch:\*\* B083  

\*\*Target:\*\* Mediroza General Hospital

