# DVWA Security Exploration

A Practical Web Application Security Testing Project

## 1. Overview

This repository documents a hands-on exploration of common web application vulnerabilities using **Damn Vulnerable Web Application (DVWA)**.

The project focuses on understanding how security vulnerabilities occur, how they can be identified through practical testing, and how different security controls affect application behavior.

Each vulnerability is examined through practical testing, source code analysis, security level comparison, and mitigation techniques.

This project is part of my self-directed learning journey in cybersecurity, with a particular focus on web application security and penetration testing fundamentals.

## 2. Project Objectives

The main objectives of this project are to:

- Understand common web application vulnerabilities and their underlying causes.
- Perform controlled security testing in a local Docker-based lab environment.
- Examine how different security configurations affect vulnerability testing.
- Analyze application source code to identify security weaknesses.
- Understand security controls and their limitations.
- Explore appropriate mitigation techniques to improve application security.
- Document practical testing procedures and findings.

## 3. Lab Environment

The testing environment is configured locally using Docker and Kali Linux.

| Component | Description |
|---|---|
| Target Application | Damn Vulnerable Web Application (DVWA) |
| Container Platform | Docker Desktop |
| DVWA Image | `ghcr.io/digininja/dvwa:latest` |
| Database | MariaDB 10 |
| Attacker Environment | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Web Server | Apache (inside Docker container) |
| Programming Language | PHP |
| Testing Tools | Burp Suite Community Edition, Firefox, Hydra, Browser Developer Tools, and other relevant tools |

### Docker Configuration

DVWA and its database run in separate Docker containers.

| Container | Purpose |
|---|---|
| `dvwa-lab-dvwa-1` | DVWA web application |
| `dvwa-lab-db-1` | MariaDB database |

The DVWA application is accessed locally through:

```text
http://localhost:4280
```

Docker is used to simplify the lab setup and keep the target application isolated from the host environment.

*Tools and configurations may vary depending on the vulnerability and testing requirements.*

## 4. Scope of Testing

This project covers 12 web application security modules available in DVWA.

| No. | Vulnerability Module | Description |
|---|---|---|
| 01 | [Brute Force](./01-brute-force/) | Examining weaknesses in authentication mechanisms. |
| 02 | [Command Injection](./02-command-injection/) | Exploring risks caused by unsafe system command execution. |
| 03 | [CSRF](./03-csrf/) | Understanding Cross-Site Request Forgery attacks. |
| 04 | [File Inclusion](./04-file-inclusion/) | Examining insecure file inclusion vulnerabilities. |
| 05 | [File Upload](./05-file-upload/) | Testing weaknesses in file upload validation. |
| 06 | [Insecure CAPTCHA](./06-insecure-captcha/) | Understanding weaknesses in CAPTCHA implementation. |
| 07 | [SQL Injection](./07-sql-injection/) | Exploring SQL query manipulation through user input. |
| 08 | [SQL Injection Blind](./08-sql-injection-blind/) | Examining SQL injection without direct database output. |
| 09 | [Weak Session IDs](./09-weak-session-ids/) | Investigating weaknesses in session identifier generation. |
| 10 | [XSS Reflected](./10-xss-reflected/) | Exploring reflected Cross-Site Scripting vulnerabilities. |
| 11 | [XSS Stored](./11-xss-stored/) | Examining persistent Cross-Site Scripting vulnerabilities. |
| 12 | [XSS DOM](./12-xss-dom/) | Understanding DOM-based Cross-Site Scripting. |

## 5. Security Level Analysis

Each vulnerability is examined using the four security levels provided by DVWA.

| Security Level | Purpose |
|---|---|
| Low | Understand the vulnerability with minimal security protection. |
| Medium | Examine basic security controls and their limitations. |
| High | Analyze stronger security mechanisms and input validation. |
| Impossible | Study the application's defensive implementation and security practices. |

Comparing these levels helps explain how application security changes when different protection mechanisms are introduced.

## 6. Testing and Documentation Methodology

Each vulnerability module follows a consistent testing and documentation approach.

### 6.1 Vulnerability Overview

An introduction to the vulnerability, including its definition, behavior, and potential security impact.

### 6.2 Lab Setup

A description of the required Docker containers, application configuration, and testing tools.

### 6.3 Testing Process

A step-by-step description of the testing procedure, relevant commands, tools, and observations.

### 6.4 Security Level Comparison

An examination of how the vulnerability behaves across Low, Medium, High, and Impossible security levels.

### 6.5 Source Code Analysis

An investigation of relevant application code to understand the root cause of the vulnerability and identify implemented security controls.

### 6.6 Evidence Collection

Screenshots documenting the testing environment, procedures, results, HTTP requests, responses, and relevant source code.

### 6.7 Security Mitigation

Recommended security practices and techniques to prevent or reduce the risk of the identified vulnerability.

## 7. Repository Structure

The repository is organized by vulnerability module, with separate directories for testing evidence.

```text
dvwa-security-exploration/
│
├── README.md
├── .gitignore
│
├── 01-brute-force/
├── 02-command-injection/
├── 03-csrf/
├── 04-file-inclusion/
├── 05-file-upload/
├── 06-insecure-captcha/
├── 07-sql-injection/
├── 08-sql-injection-blind/
├── 09-weak-session-ids/
├── 10-xss-reflected/
├── 11-xss-stored/
├── 12-xss-dom/
│
└── assets/
    └── screenshots/
        ├── 01-brute-force/
        ├── 02-command-injection/
        ├── 03-csrf/
        ├── 04-file-inclusion/
        ├── 05-file-upload/
        ├── 06-insecure-captcha/
        ├── 07-sql-injection/
        ├── 08-sql-injection-blind/
        ├── 09-weak-session-ids/
        ├── 10-xss-reflected/
        ├── 11-xss-stored/
        └── 12-xss-dom/
```

Each vulnerability directory contains its own documentation, including testing procedures, observations, security level comparisons, and mitigation recommendations.

Testing screenshots are stored separately under `assets/screenshots/` and organized by vulnerability module.

## 8. Learning Outcomes

Through this project, I aim to develop practical knowledge and skills in:

- Identifying common web application vulnerabilities.
- Understanding basic attack techniques and their underlying mechanisms.
- Analyzing HTTP requests and responses.
- Using Burp Suite for web application security testing.
- Analyzing application behavior and source code.
- Evaluating security controls across different configurations.
- Understanding secure coding practices and vulnerability mitigation.
- Building a structured approach to web application security testing.

## 9. Disclaimer

All security testing activities documented in this repository are conducted within a controlled local lab environment using DVWA, an intentionally vulnerable application developed for educational purposes.

The application runs in a local Docker-based environment for learning and experimentation.

No third-party systems are tested without explicit authorization.

This project is intended solely for cybersecurity education, practical experimentation, and skill development.

## 10. References

- [Damn Vulnerable Web Application (DVWA)](https://github.com/digininja/DVWA)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

**Project Focus:** Web Application Security | Vulnerability Analysis | Penetration Testing Fundamentals

**Project Type:** Personal Cybersecurity Learning Project
