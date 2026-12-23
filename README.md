# Web Application VAPT – OWASP Juice Shop

## About the Project

This project focuses on performing Vulnerability Assessment and Penetration Testing (VAPT) on OWASP Juice Shop, an intentionally vulnerable web application.

The objective is to understand common web application vulnerabilities, perform practical security testing, analyse application behaviour, and document the findings.

The assessment includes testing for vulnerabilities such as SQL Injection (SQLi) and Cross-Site Scripting (XSS), with further OWASP Top 10 testing as part of the project.

## Objectives

- Understand common web application vulnerabilities.
- Perform security testing on an intentionally vulnerable application.
- Identify and test SQL Injection and Cross-Site Scripting vulnerabilities.
- Intercept and analyse HTTP requests and responses.
- Understand how web application vulnerabilities can affect application security.
- Document findings and understand possible remediation measures.

## Lab Environment

| Component | Details |
|---|---|
| Testing Platform | Kali Linux |
| Target Application | OWASP Juice Shop |
| Interception Tool | Burp Suite |
| Application URL | `http://127.0.0.1:42000` |
| Testing Environment | Local virtual machine lab |

## Tools Used

- **OWASP Juice Shop:** Intentionally vulnerable web application used as the testing target.
- **Burp Suite:** Intercepting and analysing HTTP requests and responses.
- **Kali Linux:** Testing environment.

## Vulnerabilities Tested

### 1. SQL Injection (SQLi)

- Tested the login functionality for SQL Injection.
- Analysed application responses to understand how input handling can affect authentication.
- Observed behaviour associated with SQL Injection testing.

### 2. Cross-Site Scripting (XSS)

- Tested the search functionality for Cross-Site Scripting.
- Examined how user-controlled input was handled by the application.
- Tested whether injected script content could execute in the browser.

### Further Testing

Additional OWASP Top 10 vulnerability testing is ongoing.

## Testing Methodology

1. Set up OWASP Juice Shop in a local testing environment.
2. Identified application functionality and potential input points.
3. Intercepted HTTP traffic using Burp Suite.
4. Tested selected inputs for common web vulnerabilities.
5. Analysed application responses and observed behaviour.
6. Recorded findings and considered possible remediation measures.


## Learning Outcomes

- Practical understanding of web application security testing.
- Experience analysing HTTP requests and responses.
- Understanding of SQL Injection and XSS.
- Familiarity with Burp Suite and OWASP Juice Shop.
- Understanding of vulnerability assessment and reporting.

## Disclaimer

This project was conducted for educational purposes in a controlled local lab environment using OWASP Juice Shop, an intentionally vulnerable application.

All testing was performed within the authorised lab environment.
