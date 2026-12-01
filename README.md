
# Mediroza General Hospital – Penetration Testing Project

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Kali Linux](https://img.shields.io/badge/OS-Kali%20Linux-purple)
![VAPT](https://img.shields.io/badge/Project-Vulnerability%20Assessment-red)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

This project involved an authorized penetration testing assessment of the Mediroza General Hospital web application as part of the NetworkWalks Cybersecurity Internship.

The assessment focused on identifying web application vulnerabilities, testing authentication security, analyzing encrypted PDF reports, investigating file metadata, and examining exposed database backups.

The objective was to understand how multiple security weaknesses could lead to unauthorized access and sensitive information disclosure.

**Target:** https://medirozahospital.com

**Environment:** Kali Linux

**Project Domain:** Cybersecurity | Ethical Hacking | VAPT

---

## Tools & Technologies Used

- Kali Linux
- Linux Terminal
- Firefox
- curl
- QPDF
- ExifTool
- NetworkWalks Hash Calculator
- NetworkWalks Password Cracker
- Wordlists
- SQL Database Analysis

---

# Milestone 1 – Initial Access & Reconnaissance

### 1. Reconnaissance using robots.txt

Started with basic reconnaissance to identify directories mentioned in the website's robots.txt file.

**Command:**

```bash
curl https://medirozahospital.com/robots.txt
```

The reconnaissance revealed the following directories:

- /patient/
- /staff/
- /old/

The patient directory was investigated during the initial access assessment, while the old directory became relevant during the later metadata investigation.

**Evidence:**

![Robots Reconnaissance](screenshots/recon_1.webp)

### 2. Patient Portal Discovery

Identified the patient portal login page:

https://medirozahospital.com/patient/login.php

Tested authentication responses to understand how the application handled invalid usernames and passwords.

**Observation:**

The application returned different error messages for invalid usernames and incorrect passwords, indicating a username enumeration vulnerability.

**Evidence:**

![Patient Login Page](screenshots/curl_1.webp)

### 3. SQL Injection Assessment

Tested the login form for SQL injection vulnerabilities in the authorized lab environment.

A database syntax error was returned after submitting a single quote in the username field.

This indicated that user input was being handled unsafely in the database query.

### 4. Authentication Bypass

Further testing demonstrated that the login mechanism was vulnerable to SQL injection-based authentication bypass.

The patient portal became accessible in the authorized testing environment.

**Result:**

Successfully accessed the portal and identified three available encrypted PDF reports.

### 5. Downloading Patient Reports

The following files were identified:

- patient_report_1.pdf
- patient_report_2.pdf
- patient_report_3.pdf

**Evidence:**

![Patient Portal Reports](screenshots/portal.webp)

---

# Milestone 2 – PDF Encryption & Password Recovery

The second milestone focused on analyzing encrypted PDF reports and performing authorized password recovery.

### 1. PDF Hash Extraction

Used the NetworkWalks Hash Calculator to extract password hashes from the encrypted PDF reports.

The extracted hashes were then used for dictionary-based password recovery.

### 2. Dictionary-Based Password Recovery

Used the NetworkWalks Password Cracker with its built-in wordlist.

Two PDF passwords were successfully recovered during the initial dictionary-based testing.

**Evidence – Report 1:**

![Password Recovery 1](screenshots/m1_achieved.webp)

**Evidence – Report 2:**

![Password Recovery 2](screenshots/m2_achieved.webp)

### 3. Extended Wordlist Testing

The built-in wordlist did not recover the third PDF password.

An extended JTR wordlist supplied for the internship exercise was used for further authorized testing.

This demonstrated the importance of testing multiple wordlists during password security assessments.

### 4. PDF Decryption Using QPDF

Used QPDF to create an unlocked copy of the third report for metadata analysis.

**Command:**

```bash
qpdf --password='<PDF_PASSWORD>' --decrypt patient_report_3.pdf report3_open.pdf
```

The decrypted file was saved as:

`report3_open.pdf`

**Evidence:**

![QPDF Decryption](screenshots/decryp_report.webp)

---

# Milestone 3 – Deep Reconnaissance & Database Analysis

This milestone involved investigating PDF metadata, discovering an exposed backup directory, and analyzing the SQL database backup.

### 1. PDF Metadata Analysis Using ExifTool

Used ExifTool to inspect the metadata of the unlocked PDF.

**Command:**

```bash
exiftool report3_open.pdf
```

Important metadata fields included:

- Author
- Creator
- Producer
- Comments
- Document Title

The metadata contained an internal comment referencing a database backup moved to the `/old/` directory.

This provided an important clue for further reconnaissance.

**Evidence:**

![ExifTool Metadata](screenshots/exif_tool.webp)

### 2. Discovery of the Old Directory

The metadata clue was correlated with the earlier robots.txt findings.

The `/old/` directory was investigated and an exposed database backup was identified.

**Directory:**

https://medirozahospital.com/old/

**Identified file:**

`mediroza_db_backup_2019.sql`

**Evidence:**

![Old Directory Discovery](screenshots/old.webp)

### 3. Downloading the SQL Backup

The database backup was retrieved for analysis in the authorized assessment environment.

**Command:**

```bash
wget https://medirozahospital.com/old/mediroza_db_backup_2019.sql
```

The downloaded SQL file contained database table structures and INSERT statements.

**Evidence:**

![Database Backup](screenshots/backup.webp)

### 4. Staff Database Analysis

Examined the `staff` table in the SQL backup.

The table contained 30 employee records.

The identified fields included:

| Field | Description |
|---|---|
| ID | Employee identifier |
| Employee Name | Staff member name |
| Job Title | Employee designation |
| Department | Assigned department |
| Monthly Salary | Salary information in ZAR |

**Key Observations:**

- Employee records covered multiple hospital departments.
- Monthly salary information was stored in the database.
- IT, management, medical and administrative employee information was present.
- Internal organizational information was exposed through the backup.

### 5. Shareholder Database Analysis

Examined the `shareholders` table.

The table contained 10 shareholder records.

The identified fields included:

| Field | Description |
|---|---|
| ID | Shareholder identifier |
| Shareholder Name | Individual or organization |
| Share Percentage | Ownership percentage |
| Shares Held | Number of shares |
| Share Class | Ordinary or Preferential |

**Key Observations:**

- Shareholder ownership information was accessible.
- Both Ordinary and Preferential share classes were present.
- Financial and organizational information was exposed.

**Security Impact:**

The exposed SQL backup demonstrated a serious information disclosure vulnerability.

An unauthorized individual with access to the backup could potentially obtain confidential employee, financial and organizational information.

Individual employee and shareholder records have intentionally been excluded from this public repository.

---

# Milestone 4 – Penetration Testing Findings & Reporting

After completing the assessment, the identified vulnerabilities were documented and classified according to their risk levels.

## Vulnerability Assessment Summary

| No. | Vulnerability | Location | Risk |
|---|---|---|---|
| 1 | Username Enumeration | patient/login.php | Medium |
| 2 | SQL Injection Login Bypass | patient/login.php | Critical |
| 3 | Encrypted PDF Access | patient/reports/ | High |
| 4 | Weak PDF Passwords | PDF Reports | High |
| 5 | Sensitive PDF Metadata Exposure | patient_report_3.pdf | Medium |
| 6 | Directory Listing Enabled | /old/ | Critical |
| 7 | Exposed Database Backup | /old/mediroza_db_backup_2019.sql | Critical |

## Security Recommendations & Remediation

**1. Username Enumeration**

Implement consistent authentication error messages for invalid usernames and passwords.

**2. SQL Injection**

Use prepared statements and parameterized queries. Avoid directly inserting user input into SQL queries.

**3. PDF Access Control**

Store sensitive PDF reports outside publicly accessible web directories and enforce proper authorization.

**4. Weak PDF Passwords**

Enforce strong, unique passwords and secure encryption practices.

**5. PDF Metadata Exposure**

Remove unnecessary sensitive metadata before distributing confidential documents.

**6. Directory Listing**

Disable directory listing on web servers and restrict access to sensitive directories.

**7. Database Backup Exposure**

Remove database backups from public web directories and implement strict access controls, encryption and secure backup storage.

---

# Key Learnings

Through this project, I gained practical exposure to:

- Web application reconnaissance
- Authentication security testing
- Username enumeration
- SQL injection vulnerability assessment
- PDF encryption and password recovery
- Linux command-line operations
- QPDF and ExifTool
- File metadata investigation
- SQL database backup analysis
- Sensitive information exposure assessment
- Vulnerability classification
- Penetration testing documentation
- Security recommendations and remediation

---

# Conclusion

This project provided practical exposure to the penetration testing process, from initial reconnaissance to vulnerability identification and reporting.

It demonstrated how multiple security weaknesses, including SQL injection, weak authentication, exposed files and insecure backup configurations, can combine to create significant security risks.

The assessment strengthened my understanding of web application security, Linux tools, database investigation and vulnerability assessment.

---

## Disclaimer

This project was performed for educational purposes as part of the authorized NetworkWalks Cybersecurity Internship.

All testing activities were conducted within the designated authorized assessment environment.

No unauthorized testing against third-party systems is intended.

**Project:** Mediroza General Hospital Penetration Testing  
**Internship:** NetworkWalks  
**Domain:** Cybersecurity | Ethical Hacking | VAPT
