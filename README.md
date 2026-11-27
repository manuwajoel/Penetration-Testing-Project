# COMPREHENSIVE WEB APPLICATION SECURITY ASSESSMENT REPORT

## Mediroza General Hospital

**Training Programme:** Networkwalks Cybersecurity Training  
**Batch:** B084  
**Assessment:** M1 – M4 Cybersecurity Practical  
**Target:** https://medirozahospital.com  
**Assessment Date:** 27 November 2026  
**Testing Environment:** Kali Linux, Windows and VirtualBox  
**Assessment Type:** Authorized Black-Box Web Application Security Assessment

**Data Disclaimer:** This is a cybersecurity training exercise. All employee names, salaries, shareholder details, identification numbers and other organizational records presented in the supplied test database are fictional test data and are not verified real-world information about actual people or organizations.

---

# 1. EXECUTIVE SUMMARY

A security assessment was conducted against the Mediroza General Hospital web application as part of the Networkwalks Cybersecurity Training Programme.

The assessment covered four practical stages:

- M1 – Reconnaissance and information gathering.
- M2 – Identification of exposed entry points and application resources.
- M3 – Investigation of confidential data exposure.
- M4 – Web application penetration testing.

During reconnaissance, information about the target's domain, DNS configuration, web technologies and server responses was collected.

Several application endpoints were identified, including the patient login portal, patient report download functionality and a publicly accessible directory.

Testing of the authentication functionality identified an SQL injection vulnerability that allowed authentication bypass. The application also revealed whether a username existed through differing login responses.

Further investigation of the patient portal identified three password-protected pathology reports. Their passwords were recovered using John the Ripper during the authorized practical.

Examination of the PDF metadata revealed an internal comment referring to a database backup stored in an `/old/` directory. This discovery led to an accessible directory listing containing `mediroza_db_backup_2019.sql`.

The SQL contents subsequently supplied from the browser contained two relevant database tables:

- `staff`: 30 employee records, including monthly salaries.
- `shareholders`: 10 shareholder records, including ownership percentages and share classifications.

The assessment identified significant security weaknesses involving authentication, input handling, document protection, metadata disclosure and backup storage.

# 2. SCOPE AND METHODOLOGY

## 2.1 Target Information

| Property | Details |
|---|---|
| Target | medirozahospital.com |
| Main URL | https://medirozahospital.com |
| Login endpoint | `/patient/login.php` |
| Patient portal | `/patient/portal.php` |
| Report endpoint | `/patient/download.php` |
| Backup directory | `/old/` |
| Database backup | `mediroza_db_backup_2019.sql` |

## 2.2 Assessment Objectives

1. Gather information about the target domain and its infrastructure.
2. Identify publicly accessible application entry points.
3. Analyse the authentication mechanism.
4. Examine how the application handles user input.
5. Test access to restricted resources.
6. Investigate potential confidential information exposure.
7. Identify employee salary and shareholder records.
8. Document findings and provide remediation recommendations.

## 2.3 Tools Used

| Tool | Purpose |
|---|---|
| Whois | Domain registration information |
| nslookup | DNS information gathering |
| WhatWeb | Web technology identification |
| Nmap / Zenmap | Network and service discovery |
| wafw00f | Web application firewall identification |
| curl | HTTP requests and response inspection |
| Web browser | Application navigation and resource inspection |
| Burp Suite | HTTP request and response analysis |
| John the Ripper | Authorized password recovery |
| Python 3.10 | File inspection and analysis |
| pikepdf | PDF metadata inspection |
| certutil | File hashing |

# 3. M1 – RECONNAISSANCE

## 3.1 Objective

The purpose of reconnaissance was to collect information about the target domain, identify its publicly observable technologies and understand the environment before conducting further security tests.

## 3.2 Domain Information

The following information was recorded during reconnaissance:

| Property | Observation |
|---|---|
| Domain | medirozahospital.com |
| Registrar | Namecheap |
| Registration date reported | 14 August 2026 |
| WHOIS privacy | Enabled |
| DNS A record | 199.188.201.16 |
| Nameservers | Namecheap hosting nameservers |
| Mail infrastructure | MX records associated with jellyfish.systems |

## 3.3 Web Technology Identification

The technology identification process produced the following observations:

| Component | Observation |
|---|---|
| Web server | OpenResty 1.31.1.1 reported |
| Additional server responses | LiteSpeed reported on some responses |
| PHP version | PHP 8.2.36 reported |
| CMS information | Mediroza CMS 1.4.2 identified in PDF metadata |
| Web protection | LiteSpeed-branded protection reported by wafw00f |

These are observations from the reconnaissance tools and application responses. They do not necessarily establish the complete underlying infrastructure.

## 3.4 Reconnaissance Findings

The reconnaissance stage established:

- The target domain and its DNS information.
- Publicly observable server and technology information.
- The presence of web application protection mechanisms.
- Potentially useful information for subsequent application testing.

## 3.5 Security Relevance

Information gathered during reconnaissance can help an assessor understand the target's technology stack and identify areas requiring further examination.

Exposed version information and infrastructure details can also assist attackers in selecting relevant attack techniques.

# 4. M2 – IDENTIFICATION OF ENTRY POINTS

## 4.1 Objective

The purpose of this stage was to identify accessible application endpoints and determine which components could be examined during the penetration-testing process.

## 4.2 Identified Application Endpoints

| Endpoint | Function | Assessment Relevance |
|---|---|---|
| `/patient/login.php` | Patient authentication | Authentication testing |
| `/patient/portal.php` | Patient portal | Restricted resource access |
| `/patient/download.php?id=1` | Report download | Access-control testing |
| `/patient/download.php?id=2` | Report download | Access-control testing |
| `/patient/download.php?id=3` | Report download | Access-control testing |
| `/old/` | Directory listing | Information disclosure |
| `/old/mediroza_db_backup_2019.sql` | Database backup | Confidential data investigation |

## 4.3 Identification of the Login Entry Point

The patient login page was identified as an important application entry point.

The endpoint accepted username and password parameters through an HTTP POST request.

This provided the basis for analysing the application's authentication mechanism in M4.

## 4.4 Identification of Report Download Functionality

The patient portal contained links to three pathology reports.

The report download functionality used an identifier parameter:

`download.php?id=1`

The same pattern was observed for report identifiers 2 and 3.

This endpoint was selected for subsequent file-access and authorization testing.

## 4.5 Identification of the Backup Directory

The `/old/` directory was discovered later during the M3 investigation after an internal comment was found in a PDF metadata field.

The directory exposed a listing containing:

`mediroza_db_backup_2019.sql`

This became the primary focus of the confidential data exposure investigation.

# 5. M3 – CONFIDENTIAL DATA EXPOSURE

## 5.1 Objective

The M3 practical required the identification of:

1. Monthly salaries of all hospital employees.
2. Shareholder details of the hospital.

The investigation involved examining previously retrieved documents, their metadata and any further exposure indicated by their properties.

## 5.2 Initial Discovery Through PDF Metadata

Three password-protected pathology reports had been retrieved during the earlier application assessment.

Their metadata was inspected using Python and pikepdf.

The reports contained metadata such as:

- Author
- Creator
- Producer
- Subject
- Keywords
- Title

The third report contained an unusual comment:

**Author:** `j.malik`

**Comments:**

`DB backup moved to /old before site migration, do not delete`

This comment revealed a potentially sensitive internal directory location.

It provided the lead for investigating the `/old/` directory.

## 5.3 Discovery of the Public Directory Listing

The following URL was opened:

`https://medirozahospital.com/old/`

The server displayed a directory listing without an authentication prompt.

The listing contained:

| Filename | Last Modified | Advertised Size |
|---|---|---|
| `mediroza_db_backup_2019.sql` | 2026-09-04 02:02 | 7 KB |

This exposed the name and location of a potentially sensitive database backup.

## 5.4 Accessing the Database Backup

The backup was opened through the browser by selecting its entry in the directory listing.

**Backup URL:**

`https://medirozahospital.com/old/mediroza_db_backup_2019.sql`

The SQL contents supplied for examination included the database structure and populated records.

The beginning of the file contained:

```sql
-- mediroza_db_backup_2019.sql
-- Mediroza General Hospital - internal database backup
-- Generated by Mediroza CMS 1.4.2 backup module
-- Host: localhost    Database: mediroza_hr
-- WARNING: contains confidential staff and shareholder records
-- Backup date: 2019-08-27 02:14:03
```

### Database properties

| Property | Value |
|---|---|
| Backup filename | mediroza_db_backup_2019.sql |
| Database name | mediroza_hr |
| Database host | localhost |
| CMS | Mediroza CMS 1.4.2 |
| Backup date | 27 August 2019 |
| Relevant tables | staff, shareholders |

## 5.5 Finding One: Employee Salary Information

The employee records were stored in the `staff` table.

The table contained the following columns:

- `id`
- `full_name`
- `job_title`
- `department`
- `email`
- `phone`
- `national_id`
- `monthly_salary_zar`
- `date_joined`

A total of 30 employee records were present.

### Employee salary records

| No. | Employee | Job Title | Department | Monthly Salary (ZAR) |
|---:|---|---|---|---:|
| 1 | Dr. Rajesh Naidoo | Chief Pathologist | Diagnostics Lab | 138,000 |
| 2 | Sarah Botha | Chief Financial Officer | Finance | 152,000 |
| 3 | Dr. Johan van der Merwe | Medical Director | Management | 160,000 |
| 4 | Dr. Anita Naicker | Consultant Cardiologist | Cardiology | 132,000 |
| 5 | Dr. Ahmed Kara | Consultant Physician | Internal Medicine | 128,000 |
| 6 | Dr. Yusuf Cassim | Senior Registrar | Emergency & Trauma | 74,000 |
| 7 | Michael Roberts | HR Director | Human Resources | 96,000 |
| 8 | Susan Pretorius | HR Officer | Human Resources | 32,000 |
| 9 | Jameel Malik | IT Systems Administrator | IT | 58,000 |
| 10 | Thabo Molefe | Network Engineer | IT | 46,000 |
| 11 | Nomvula Khumalo | Registered Nurse | Emergency & Trauma | 34,000 |
| 12 | Lerato Mokoena | Registered Nurse | Pediatrics | 33,000 |
| 13 | Bongani Ndlovu | Registered Nurse | Cardiology | 35,000 |
| 14 | Zanele Mahlangu | Nursing Sister | Theatre | 42,000 |
| 15 | Kagiso Sithole | Pharmacist | Pharmacy | 61,000 |
| 16 | Naledi Zulu | Pharmacy Assistant | Pharmacy | 26,000 |
| 17 | Themba Nkosi | Radiographer | Radiology | 44,000 |
| 18 | Palesa Radebe | Radiographer | Radiology | 43,000 |
| 19 | Deepak Pillay | Lab Technologist | Diagnostics Lab | 41,000 |
| 20 | Kavitha Govender | Lab Technician | Diagnostics Lab | 35,000 |
| 21 | Dr. Suresh Moodley | Consultant Radiologist | Radiology | 130,000 |
| 22 | Dr. Fatima Patel | Pediatrician | Pediatrics | 118,000 |
| 23 | Nisha Singh | Physiotherapist | Rehabilitation | 48,000 |
| 24 | Dr. Vikram Chetty | Anaesthetist | Theatre | 135,000 |
| 25 | David Smith | Facilities Manager | Operations | 52,000 |
| 26 | Karen O'Connor | Billing Administrator | Finance | 29,000 |
| 27 | James Wilson | Security Supervisor | Operations | 27,000 |
| 28 | Linda Fourie | Receptionist | Front Office | 19,000 |
| 29 | Peter van Wyk | Procurement Officer | Supply Chain | 38,000 |
| 30 | Andile Mbeki | Ward Clerk | Administration | 21,000 |

### Salary analysis

| Metric | Result |
|---|---:|
| Total employee records | 30 |
| Highest monthly salary | ZAR 160,000 |
| Lowest monthly salary | ZAR 19,000 |
| Average monthly salary | ZAR 67,566.67 |
| Total monthly payroll | ZAR 2,027,000 |

The salary values were stored in the `monthly_salary_zar` column.

**Security impact:**

Unauthorized access to salary records can expose confidential organizational financial information. It may facilitate targeted fraud, social engineering, employee profiling and other attacks.

**Severity:** High

## 5.6 Finding Two: Shareholder Information

The shareholder records were stored in the `shareholders` table.

The table contained:

- `id`
- `shareholder_name`
- `share_percent`
- `shares_held`
- `share_class`

A total of 10 shareholder records were present.

### Shareholder records

| No. | Shareholder | Ownership | Shares Held | Share Class |
|---:|---|---:|---:|---|
| 1 | Dr. Rajesh Naidoo | 18% | 180,000 | Ordinary |
| 2 | Cedar Health Holdings (Pty) Ltd | 15% | 150,000 | Ordinary |
| 3 | Dr. Johan van der Merwe | 12% | 120,000 | Ordinary |
| 4 | Reddy Family Trust | 11% | 110,000 | Ordinary |
| 5 | Thabo Molefe | 10% | 100,000 | Ordinary |
| 6 | Sarah Botha | 9% | 90,000 | Ordinary |
| 7 | Dr. Ahmed Kara | 8% | 80,000 | Preferential |
| 8 | Naledi Zulu | 7% | 70,000 | Ordinary |
| 9 | Michael Roberts | 6% | 60,000 | Ordinary |
| 10 | Dr. Vikram Chetty | 4% | 40,000 | Preferential |

### Shareholding analysis

| Metric | Result |
|---|---:|
| Total shareholder records | 10 |
| Combined ownership | 100% |
| Total shares held | 1,000,000 |
| Largest shareholder | Dr. Rajesh Naidoo |
| Largest ownership | 18% |
| Ordinary share records | 8 |
| Preferential share records | 2 |

**Security impact:**

Unauthorized disclosure of shareholder information can reveal confidential ownership arrangements and organizational financial information. This information could be used for targeted fraud, impersonation, social engineering and business intelligence gathering.

**Severity:** High

## 5.7 Separate curl Retrieval Attempt

A separate attempt was made to download the backup using curl:

```cmd
curl -fL "https://medirozahospital.com/old/mediroza_db_backup_2019.sql" -o "%USERPROFILE%\Documents\mediroza_db_backup_2019.sql"
```

The downloaded file was 12,102 bytes.

Python inspection showed that it began with:

```html
<!DOCTYPE html>
<html lang="en">
```

The page contained the title:

`One moment, please...`

A further check returned:

```text
SQL text: False
HTML: True
```

The response headers showed:

```http
HTTP/1.1 200 OK
Server: openresty/1.31.1.1
Content-Length: 12043
Content-Type: text/html
```

This particular curl request returned an anti-bot verification page rather than SQL content.

The browser-accessed SQL content and the curl verification response are therefore documented as separate retrieval outcomes.

**Evidence integrity note:** The SHA-256 hash calculated using certutil belongs to the downloaded HTML verification file, not the SQL backup.

## 5.8 M3 Findings

The investigation identified:

1. An accessible directory listing.
2. A publicly advertised database backup filename.
3. Internal operational information exposed in PDF metadata.
4. Employee salary information in the supplied SQL contents.
5. Shareholder ownership information in the supplied SQL contents.

The two primary M3 objectives were satisfied using the SQL records examined.

**Overall severity:** Critical, because the exposed backup contained multiple categories of confidential organizational information.

# 6. M4 – WEB APPLICATION PENETRATION TESTING

## 6.1 Objective

The M4 practical involved testing the application's authentication mechanism, user-input handling and access to restricted resources.

## 6.2 Authentication Testing

The patient login functionality was tested using manipulated username values.

**Endpoint:**

`POST /patient/login.php`

### SQL injection test

The following username was submitted:

```text
admin' OR '1'='1
```

Password:

```text
anything
```

The application returned:

```http
HTTP/2 302 Found
```

The response redirected to:

```text
portal.php
```

The application granted access to the restricted portal without a valid password.

A second test using:

```text
admin'-- 
```

also reportedly produced a redirect to the portal.

### Finding: SQL Injection and Authentication Bypass

The results indicate that user input was incorporated into a database query without adequate protection.

The manipulated SQL condition altered the authentication query and allowed access without valid credentials.

**Impact:**

An attacker could potentially bypass authentication and gain access to restricted application functionality.

**Severity:** Critical

## 6.3 Username Enumeration

Different login responses were observed when testing existing and nonexistent usernames.

| Username | Password | Response |
|---|---|---|
| test | test123 | Username not found |
| admin | test123 | Incorrect password |

The application returned different messages depending on whether the username existed.

**Impact:**

An attacker could identify valid usernames and use them in subsequent attacks.

**Severity:** Medium

## 6.4 User-Input Handling

Malformed SQL input reportedly caused the application to display a raw `mysqli_query()` syntax error.

This exposed database-related implementation details.

The SQL injection tests and error responses indicate inadequate input handling.

**Recommendations:**

- Use parameterized queries.
- Validate and normalize user input.
- Avoid dynamically constructing SQL statements from user-controlled values.
- Disable detailed database errors in production.
- Return generic error messages.

**Severity:** Critical

## 6.5 Patient Report Access

After accessing the patient portal, three pathology reports were identified.

The reports were retrieved through the download functionality using identifiers 1, 2 and 3.

The documents were password-protected.

### Password recovery

John the Ripper was used during the authorized practical to recover the PDF passwords.

| Report | Recovered Password |
|---|---|
| Report 1 | `123456` |
| Report 2 | `password` |
| Report 3 | `!@#$%^&` |

The recovered passwords demonstrate weak password choices.

**Impact:**

Weak document passwords reduce the effectiveness of document protection if files become accessible to unauthorized individuals.

**Severity:** High

## 6.6 Access-Control Testing

The report download functionality was tested with the following identifiers:

```text
download.php?id=0
download.php?id=4
```

Both returned a report-not-found response.

These tests did not demonstrate successful access to another user's records.

However, they do not conclusively establish that the endpoint has proper ownership checks. Cross-account authorization testing remains necessary.

**Status:** Inconclusive

## 6.7 Session Management

Session fixation was considered as a possible issue, but a before-and-after login comparison of the PHP session identifier was not conclusively documented.

Therefore, session fixation is not reported as a confirmed vulnerability.

**Status:** Further testing required

# 7. CONSOLIDATED FINDINGS

| No. | Finding | Practical | Severity | Status |
|---:|---|---|---|---|
| 1 | SQL injection in patient login | M4 | Critical | Confirmed |
| 2 | Authentication bypass | M4 | Critical | Confirmed |
| 3 | Publicly accessible backup directory | M3 | High | Confirmed |
| 4 | Employee salary information exposed | M3 | High | Confirmed in supplied SQL |
| 5 | Shareholder information exposed | M3 | High | Confirmed in supplied SQL |
| 6 | Sensitive information in PDF metadata | M3 | High | Confirmed |
| 7 | Weak PDF passwords | M4 | High | Confirmed |
| 8 | Username enumeration | M4 | Medium | Confirmed |
| 9 | Detailed database error disclosure | M4 | Medium | Observed |
| 10 | Possible insecure direct object reference | M4 | Undetermined | Further testing required |
| 11 | Possible session fixation | M4 | Undetermined | Not confirmed |

# 8. OVERALL RECOMMENDATIONS

## 8.1 Authentication and Database Security

- Implement prepared statements for all database operations.
- Use secure password hashing algorithms such as Argon2id or bcrypt.
- Apply login rate limiting.
- Use generic authentication error messages.
- Disable detailed database errors in production.
- Implement secure session management.

## 8.2 File and Backup Security

- Store database backups outside the public web root.
- Disable directory listing on sensitive directories.
- Restrict access to backups through proper authorization.
- Encrypt backup files at rest.
- Remove obsolete backups after migrations.
- Regularly audit publicly accessible directories.

## 8.3 Document Security

- Use strong document passwords where password protection is required.
- Remove unnecessary internal metadata before distributing documents.
- Review PDF properties, comments and embedded information before publication.
- Apply access controls to confidential reports.

## 8.4 Access Control

- Verify that users can access only their own records.
- Implement server-side authorization checks for every report request.
- Avoid relying solely on numeric identifiers to protect resources.
- Log and monitor access to confidential records.

## 8.5 Monitoring and Maintenance

- Review server access logs.
- Monitor requests to sensitive directories.
- Conduct regular vulnerability assessments.
- Establish secure procedures for website migrations and backup retention.
- Periodically review exposed files and outdated resources.

# 9. CONCLUSION

The M1–M4 assessment identified significant weaknesses in the Mediroza General Hospital web application.

The reconnaissance stage provided information about the domain, DNS configuration, server responses and technologies.

The entry-point identification stage established the important application endpoints, including the patient login functionality, report download mechanism and backup directory.

The M3 investigation demonstrated how PDF metadata could reveal internal operational information that led to the discovery of a publicly accessible backup directory. The SQL contents supplied from the browser contained 30 employee salary records and 10 shareholder records.

The M4 assessment identified SQL injection in the patient login functionality, authentication bypass, username enumeration, weak PDF passwords and database error disclosure.

These findings demonstrate the importance of secure input handling, proper authentication, effective access control, safe document management and secure storage of database backups.

The assessment achieved its primary objectives while identifying additional areas requiring further security testing.

---

# 10. EVIDENCE APPENDIX

The following evidence should accompany the report.

## M1 – Reconnaissance

- [ ] Whois output.
- [ ] DNS lookup results.
- [ ] WhatWeb output.
- [ ] Nmap or Zenmap results.
- [ ] wafw00f output.
- [ ] Screenshots of relevant server responses.

## M2 – Entry-Point Identification

- [ ] Patient login page screenshot.
- [ ] Patient portal screenshot.
- [ ] Report download endpoint evidence.
- [ ] Screenshot of the `/old/` directory listing.

## M3 – Confidential Data Exposure

- [ ] PDF metadata output showing the internal backup comment.
- [ ] Screenshot of the database backup opened in the browser.
- [ ] SQL header showing the database name and backup date.
- [ ] `staff` table structure.
- [ ] Employee salary records.
- [ ] `shareholders` table structure.
- [ ] Shareholder ownership records.
- [ ] Salary and shareholding calculations.
- [ ] Separate curl response showing the HTML verification page.

## M4 – Penetration Testing

- [ ] SQL injection request and response.
- [ ] Evidence of the redirect to the patient portal.
- [ ] Username enumeration responses.
- [ ] Database error response.
- [ ] Evidence of the three retrieved pathology reports, with patient information redacted.
- [ ] John the Ripper password recovery output, with recovered passwords redacted in any public-facing copy.
- [ ] Report identifier testing results.

---

**FINAL DATA DISCLAIMER**

This report documents a cybersecurity training exercise using fictional test data. The names, salaries, contact details, national identification numbers and shareholder records in the supplied database are not verified real-world personal or financial information.

The assessment findings are intended for educational and security-improvement purposes only.
