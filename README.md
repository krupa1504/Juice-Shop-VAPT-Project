# OWASP Juice Shop: Web Application VAPT

Ongoing security assessment of a local OWASP Juice Shop instance, a deliberately vulnerable training application.

**Tools:** Burp Suite Community Edition, web browser, Kali Linux

## Findings

| ID | Finding | OWASP Top 10 (2021) / CWE | Severity | Location |
|---|---|---|---|---|
| VAPT-01 | SQL injection (login bypass) | A03 Injection / CWE-89 | Critical | `POST /rest/user/login` |
| VAPT-02 | DOM-based XSS | A03 Injection / CWE-79 | High | `/#/search?q=` |

## VAPT-01: SQL injection

Sending `' OR 1=1--` in the `email` field returned `200 OK` and logged in as `admin@juice-sh.op`.

![Request and response, token hidden](evidence/01-sqli-request-response.png)
![Admin login challenge solved](evidence/02-sqli-admin-login.png)

**Fix:** use parameterised queries and validate input on the server.

## VAPT-02: Cross-site scripting

Searching for `<img src=x onerror=alert('XSS-Test')>` ran JavaScript in the browser.

![XSS alert](evidence/03-xss-alert.png)

**Fix:** treat search input as text, keep framework sanitisation on and add a Content Security Policy.

## Next steps

Testing access control and session management.

## Disclaimer

All testing was done on my own local lab for learning. Do not test systems without permission.
