# Web Application Security Assessment – DVWA v2.5

**Internship Project - ApexPlanet Software Pvt. Ltd.**

## Project Overview

This project documents a controlled web application security assessment conducted using **Damn Vulnerable Web Application (DVWA) v2.5** in a local Kali Linux lab environment.

The assessment focuses on identifying common web application security weaknesses, understanding HTTP request and response behaviour, reviewing security configurations, and documenting findings with evidence and remediation recommendations.

All testing was performed against the locally hosted DVWA lab environment.

## Objectives

- Understand common web application vulnerabilities.
- Examine HTTP requests and responses using Burp Suite.
- Assess application behaviour under different security settings.
- Review web server security headers.
- Document findings and supporting evidence.
- Recommend appropriate security improvements.

## Lab Environment

| Component | Description |
|---|---|
| Operating System | Kali Linux |
| Target Application | DVWA v2.5 |
| Local URL | `http://127.0.0.1:42001` |
| Web Server | Nginx |
| Backend | PHP-FPM |
| Database | MariaDB |
| Interception Proxy | Burp Suite |
| Browser | Firefox |

## System Architecture

The assessment environment follows this workflow:

```text
ASSESSOR / TESTER
        |
        v
BROWSER <----> BURP SUITE
        |
        | HTTP Requests / Responses
        v
DVWA v2.5 (127.0.0.1:42001)
        |
        v
NGINX --> PHP-FPM --> MARIADB
        |
        v
LOCAL LOGS + SCREENSHOTS + TEST NOTES
        |
        v
FINDINGS / REMEDIATION / FINAL REPORT
```

## Assessment Scope

The project covers the following areas:

- SQL Injection
- Cross-Site Scripting (XSS)
- Cross-Site Request Forgery (CSRF)
- File Inclusion
- HTTP request and response inspection
- Burp Suite proxy analysis
- HTTP security header configuration

## Tools and Technologies

- Kali Linux
- DVWA
- Burp Suite
- Firefox
- Nginx
- PHP-FPM
- MariaDB
- Linux command-line utilities

## Evidence and Documentation

The repository is organized to keep assessment documentation and supporting evidence easy to review.

```text
DVWA-Web-Security-Assessment/
│
├── README.md
│
├── Reports
├── Screenshots
└── Document
```

*Adjust the filenames and folders to match the files actually included in your repository.*

## Security Recommendations

- Validate and sanitize user input.
- Use parameterized database queries.
- Apply context-aware output encoding.
- Implement appropriate CSRF protection.
- Restrict file access and validate file paths.
- Configure secure HTTP response headers.
- Follow secure session-management practices.
- Maintain application updates and security reviews.

## Important Disclaimer

This project was conducted strictly in an authorized, isolated local lab environment for educational and cybersecurity training purposes.

The techniques and observations documented here are intended for learning, defensive security assessment, and improving application security. Do not test systems without explicit authorization.

## Project Outcome

The assessment provides practical experience in web application security testing, traffic inspection, vulnerability documentation, evidence collection, and remediation reporting.

**Organization:** ApexPlanet Software Pvt. Ltd.  
**Project:** Web Application Security Assessment – DVWA v2.5  
**Domain:** Cybersecurity - Web Application Security
