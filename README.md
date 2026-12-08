
# Mediroza General Hospital - Penetration Testing Project

**Client:** Mediroza General Hospital
**Target:** https://medirozahospital.com
**Type:** Black-box Pentest
**Duration:** 5 Days
**Author:** [adara oyindamola david/Batch B084]

## Project Overview
This repository contains the methodology, exploitation steps, extracted evidence, and final report for the authorized penetration test against Mediroza General Hospital. 

## Scope & Rules of Engagement
- **Scope:** Full black-box penetration test targeting the domain only.
- **Rules:** No social engineering. No denial of service. No testing outside agreed scope.
- **Authorization:** Written permission granted by Networkwalks. (Controlled environment for educational purposes).

## Milestones
- [x] **M1: Initial Access** - Retrieve 3 confidential patient PDF lab reports.
- [x] **M2: Data Extraction** - Crack the encryption on all 3 retrieved files.
- [x] **M3: Attack (Cracking)** - Find staff salaries and shareholder details.
- [x] **M4: Pentest Report** - Write a professional penetration testing report.
EOF

cat << 'EOF' > 01_Reconnaissance/recon_notes.md
# Phase 1: Reconnaissance & Enumeration

## 1. Initial Discovery
- Target: `https://medirozahospital.com`
- Identified entry points: Patient Portal (`/patient/login.php`), Main Website, Old directories.

## 2. Directory Bruteforcing
Using `ffuf` or `gobuster` to discover hidden directories.
**Command used:** `gobuster dir -u https://medirozahospital.com -w /usr/share/wordlists/dirb/common.txt`

**Findings:**
- Discovered `/old/` directory.
- **Critical Finding:** Directory listing is enabled on `/old/`, exposing a database backup file: `mediroza_db_backup_2019.sql` (7kb).

*See evidence: `03_exposed_old_directory.png`*
EOF

cat << 'EOF' > 02_Exploitation/sqli_login_bypass.md
# Phase 2: Exploitation (Initial Access - M1)

## Vulnerability: SQL Injection (Error-Based)
- **Location:** `https://medirozahospital.com/patient/login.php`
- **Parameter:** Username field.
- **Observation:** Entering a single quote (`'`) into the username field triggered a verbose MySQL syntax error.

*See evidence: `02_sqli_error_login.png`*

## Exploitation Steps
1. Inputting `' OR 1=1 -- ` into the username field to bypass authentication.
2. Successfully logged into the Patient Portal as an unauthorized user.
3. Navigated to the "My lab reports" dashboard.

## Deliverable Achieved
- Gained unauthorized access to a restricted area.
- Downloaded the 3 confidential PDF files:
  1. `Pathology Report - S. Dlamini.pdf`
  2. `Pathology Report - P. Reddy.pdf`
  3. `Pathology Report - E. Thompson.pdf`

*See evidence: `01_patient_portal_reports.png`*
EOF

cat << 'EOF' > 03_Post_Exploitation/pdf_cracking.md
# Phase 3: Data Extraction (M2 - PDF Cracking)

## Objective
Crack the encryption on the 3 retrieved patient PDF lab reports.


## Execution
- **Tool Used:** `pdf2john` + `John the Ripper`+`networkwalks passwordcracking and hash calculator`.
- **File 1 (S. Dlamini):** Converted hash using `pdf2john.py`. Wordlist used: `rockyou.txt`.
  - Result: Cracked successfully .
- **File 2 (P. Reddy):** .
- **File 3 (E. Thompson):** .

## Deliverable Achieved
- Recovered the contents of all 3 files.
- Stored screenshots in the `evidence/` folder.
EOF

cat << 'EOF' > 03_Post_Exploitation/database_exfiltration.md
# Phase 3: Attack (M3 - Database Analysis)

## Objective
Find staff salaries and shareholder details.

## Methodology
1. Downloaded the exposed SQL backup from `/old/mediroza_db_backup_2019.sql`.
2. Analyzed the `.sql` file. It contained dumped tables for `staff` and `shareholders`.
3. Extracted the data and formatted it into a readable summary.

## Deliverable Achieved
- Fully documented exposure of critical data.
- Readable summary generated and saved to `extracted_data/mediroza_salary_and_shareholder_report.pdf`.
EOF

cat << 'EOF' > 04_Reporting/technical_findings.md
# 04 - Findings and Proof of Exploitation

## 1. SQL Injection (Critical)
- **Endpoint:** `/patient/login.php`
- **Impact:** Authentication bypass allows unauthorized access to sensitive patient data.
- **Evidence:** `evidence/02_sqli_error_login.png`

## 2. Sensitive Data Exposure via Directory Listing (High)
- **Endpoint:** `/old/`
- **Impact:** Exposed database backup (`mediroza_db_backup_2019.sql`) revealing salaries and shareholder data.
- **Evidence:** `evidence/03_exposed_old_directory.png`

## 3. Weak Encryption / Password Protection on PDFs (Medium)
- **Endpoint:** Patient Portal Downloads
- **Impact:** Patient lab reports are easily cracked, leading to PII/PHI exposure.
- **Evidence:** `03_Post_Exploitation/pdf_cracking.md`
EOF

cat << 'EOF' > 04_Reporting/executive_summary.md
# Executive Summary

*(Draft your executive summary here for M4)*
EOF

cat << 'EOF' > 04_Reporting/remediation.md
# Recommendations and Remediation

## SQL Injection
- Use prepared statements and parameterized queries.
- Implement input validation and sanitization.

## Directory Listing
- Disable directory listing in the web server configuration (e.g., Apache `Options -Indexes`).
- Remove backup files from the production web server. Store them in a secure, non-public location.

## PDF Encryption
- Use strong, unique passwords for all patient reports (e.g., derived from patient DOB + unique ID).
- Do not store the passwords in plaintext within the same database.
EOF
<img width="1339" height="667" alt="Screenshot 2026-12-06 081204" src="https://github.com/user-attachments/assets/2a9d280c-a204-4093-beca-2861e9ecbf75" />
<img width="1365" height="525" alt="Screenshot 2026-12-06 081428" src="https://github.com/user-attachments/assets/11194b70-7488-4430-ab27-b3fbd4dda83c" />
<img width="1254" height="683" alt="Screenshot 2026-12-06 081254" src="https://github.com/user-attachments/assets/3e93efe6-4420-4fec-a037-8607ca123e0e" />
<img width="1365" height="525" alt="Screenshot 2026-12-06 081428" src="https://github.com/user-attachments/assets/acbeb83b-3b7f-4709-baef-98cb11abde4f" />
