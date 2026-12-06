# NETWORKWALKS-B084-WEEK4-WEB-PENETRATION-TESTING

<div align="center">

# 🛡️ Web Application Penetration Testing Assessment

### Mediroza Hospital Demonstration Environment

**Networkwalks Cybersecurity Internship · Batch B084 · Week 4**

![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Type](https://img.shields.io/badge/Assessment-Black--Box%20Web%20App-black)
![Authorization](https://img.shields.io/badge/Authorization-Authorized%20Educational-success)
![Findings](https://img.shields.io/badge/Findings-6-orange)
![Status](https://img.shields.io/badge/Report-Sanitized-blue)

**Reconnaissance · Enumeration · Vulnerability Assessment · Risk Rating · Remediation**

</div>


---

## 📌 1. Project Overview

This project documents a web application penetration testing assessment carried out as part of the Networkwalks Cybersecurity Internship (Batch B084, Week 4).

The assessment focuses on identifying and analysing potential security weaknesses in the Mediroza Hospital demonstration environment through a structured and authorised testing process.

The exercise provides practical experience in web application security testing, reconnaissance, enumeration, vulnerability identification, risk assessment, and the documentation of security findings.

The project also highlights the importance of identifying security weaknesses and providing appropriate recommendations to improve the security of web applications.

## 🎯 2. Project Objectives

The major objectives of this assessment are to:

- Understand the basic process of web application penetration testing.
- Perform reconnaissance and information gathering.
- Identify accessible resources and potential security weaknesses.
- Examine the application's authentication and input-handling mechanisms.
- Assess identified vulnerabilities and their possible security impact.
- Document observations and supporting evidence.
- Provide recommendations for improving the application's security.

## 🔍 3. Scope of Assessment

### Target Environment

- **Application:** Mediroza Hospital Demonstration Environment
- **Assessment Type:** Web Application Penetration Testing
- **Programme:** Networkwalks Cybersecurity Internship
- **Batch:** B084
- **Week:** 4

### Areas of Assessment

The assessment covers the following areas, where applicable:

1. Information gathering and reconnaissance.
2. Web application enumeration.
3. Authentication and access control testing.
4. Input validation and injection testing.
5. Exposure of sensitive information.
6. Risk assessment and security recommendations.

### Authorisation and Disclaimer

This assessment was conducted strictly for educational purposes within the designated training environment.

All testing activities were limited to the authorised scope of the practical exercise. The techniques and observations documented in this repository should not be used against systems without explicit permission from their owners.

---


## 🛠️ 4. Tools and Technologies Used

The following tools and utilities were used during the practical assessment:

| Tool | Purpose |
|---|---|
| Kali Linux | Operating system used for the penetration-testing activities. |
| Web Browser | Accessing and examining the target web application. |
| qpdf | Inspecting PDF encryption and security information. |
| PDF2John | Extracting password hashes from protected PDF files. |
| John the Ripper | Attempting password recovery through password cracking. |
| NetworkWalks Hash Calculator | Performing hash-related analysis. |
| NetworkWalks Password Cracker | Testing password recovery using the provided practical tool. |

### Testing Techniques

- Web reconnaissance
- Information gathering
- Directory and resource enumeration
- Authentication testing
- SQL injection testing
- PDF password recovery
- Sensitive information exposure assessment

## ⚔️ 5. Attack Chain Summary

The assessment followed a structured workflow to identify and examine potential security weaknesses in the Mediroza Hospital demonstration environment.

| Phase | Activity |
|---|---|
| 1. Reconnaissance | Gathering information about the target application. |
| 2. Enumeration | Identifying accessible directories, resources, and user information. |
| 3. Authentication Testing | Examining the login functionality for weaknesses. |
| 4. Vulnerability Assessment | Investigating potential SQL injection and information disclosure. |
| 5. PDF Security Assessment | Examining protected PDF documents and attempting password recovery. |
| 6. Reporting | Documenting observations, evidence, and recommendations. |

## 🔬 6. Methodology

The assessment was carried out in different phases to systematically examine the security of the target web application.

### 6.1 Reconnaissance
- Inspected the target website.
- Examined publicly accessible resources.
- Checked the robots.txt file and sitemap.

### 6.2 Enumeration
- Investigated accessible directories and resources.
- Examined the login page and its source code.
- Tested for possible username enumeration.

### 6.3 Authentication Testing
- Examined the application's login functionality.
- Investigated potential SQL injection vulnerabilities.
- Tested whether authentication controls could be bypassed.

### 6.4 PDF Security Assessment
- Examined password-protected PDF documents.
- Used qpdf to inspect PDF encryption information.
- Used PDF2John to extract password hashes where applicable.
- Used John the Ripper to attempt password recovery.

### 6.5 Information Exposure Assessment
- Investigated publicly accessible files and resources.
- Examined the discovered database backup for possible sensitive information exposure.

### 6.6 Documentation
- Recorded observations and supporting evidence.
- Evaluated identified security weaknesses.
- Prepared recommendations for improving application security.

## 🚨 7. Findings and Vulnerability Analysis

The assessment involved investigating the following potential security issues:

| No. | Finding | Description | Risk |
|---|---|---|---|
| 1 | Username Enumeration | Potential exposure of valid usernames through the login functionality. | To be assessed |
| 2 | SQL Injection | Authentication functionality tested for SQL injection weaknesses. | To be assessed |
| 3 | Authentication Bypass | Investigated whether login controls could be bypassed. | To be assessed |
| 4 | Exposed Database Backup | Investigated publicly accessible database backup files. | To be assessed |
| 5 | Weak PDF Protection | Examined password-protected PDF documents for password recovery weaknesses. | To be assessed |

*Risk ratings will be assigned based on the confirmed evidence and potential impact of each finding.*
---

## 📊 8. Risk and Impact Summary

The identified security issues may have implications for the confidentiality, integrity, and availability of the application's information.

Potential impacts include:

- Unauthorized access to restricted application resources.
- Exposure of sensitive user or staff information.
- Unauthorized access resulting from authentication weaknesses.
- Disclosure of information contained in database backups.
- Access to documents protected by weak passwords.

## 🛡️ 9. Key Recommendations

The following security measures are recommended:

1. **Prevent SQL Injection:** Use parameterized queries and prepared statements.
2. **Improve Authentication:** Implement secure authentication mechanisms and consistent login responses.
3. **Protect Sensitive Files:** Prevent public access to database backups and confidential documents.
4. **Strengthen PDF Security:** Use strong, unique passwords and appropriate encryption.
5. **Restrict Directory Access:** Disable directory listing and properly configure access permissions.
6. **Monitor Application Activity:** Maintain logs and monitor suspicious authentication attempts.
7. **Conduct Regular Assessments:** Perform periodic vulnerability assessments and security testing.

---

## 10. Evidence and Screenshots

The following screenshots provide visual evidence of the reconnaissance, enumeration, vulnerability assessment, and password security testing activities carried out during the practical.

### 10.1 Reconnaissance

**Snap 1 – Initial Reconnaissance**
![Snap 1 - Initial Reconnaissance](screenshots/snap-1.png)


### 10.2 Login Page and Username Enumeration

**Snap 2 – Login Page Source Inspection**
![Snap 2 - Login Page Source Inspection](screenshots/snap-2.png)

**Snap 3 – Username Enumeration (First Test)**
![Snap 3 - Username Enumeration 1](screenshots/snap-3.png)

**Snap 4 – Username Enumeration (Second Test)**
![Snap 4 - Username Enumeration 2](screenshots/snap-4.png)


### 10.3 Vulnerability Testing

**Snap 5 – SQL Injection and Authentication Testing**
![Snap 5 - SQL Injection Testing](screenshots/snap-5.png)

**Snap 6 - lab report accessment
![Snap 6 - Lab report access](screenshots/snap-6.png)


**Snap 7 – PDF Password Hash Extraction**
![Snap 7 - PDF Hash Extraction](screenshots/snap-7.png)

**Snap 8 – PDF Password Cracker**
![Snap 8 - PDF Password Cracker](screenshots/snap-8.png)

### 10.4 Exposed Information Investigation

**Snap 9 – Exposed information**
![Snap 9 - Database Backup Investigation](screenshots/snap-9.png)

---

## 📝 11. Conclusion

This practical assessment provided hands-on experience in web application penetration testing, including reconnaissance, enumeration, authentication testing, vulnerability assessment, and document security analysis.

The exercise demonstrated how security weaknesses in web applications and exposed resources can create risks to sensitive information.

The assessment also highlighted the importance of secure authentication, proper file access controls, strong document encryption, and regular security testing.

---

## 📌 12. Project Metadata

| Detail | Information |
|---|---|
| Project | Web Application Penetration Testing |
| Organization | Networkwalks |
| Batch | B084 |
| Week | 4 |
| Target | Mediroza Hospital Demonstration Environment |
| Operating System | Kali Linux |
| Author | Henry Adebusola |
| Year | 2026 |


---

---

## 📄 Full Penetration Testing Report

The complete technical report for the Networkwalks B084 Week 4 Web Application Penetration Testing practical is available below.

The report provides detailed documentation of the assessment, including:

- Project introduction, aim and objectives
- Scope of assessment
- Tools and technologies used
- Reconnaissance and enumeration methodology
- Username enumeration and SQL injection testing
- PDF encryption inspection and password-cracking analysis
- Security findings and risk analysis
- Recommendations and conclusion

**View the Full Report:**

[📥 Web Application Penetration Testing Report (PDF)](report/Web-Penetration-Testing-Report.pdf)

---

**Disclaimer:** This project was conducted strictly for educational purposes within the designated demonstration environment. No unauthorized systems were targeted.
