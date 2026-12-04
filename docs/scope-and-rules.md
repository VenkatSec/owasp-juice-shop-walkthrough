# Scope and Rules of Engagement

## 1. Assessment Overview

This document defines the scope, boundaries, and rules for the OWASP Juice Shop security assessment.

All testing activities are restricted to the intentionally vulnerable local application deployed for educational purposes.

## 2. In-Scope Target

| Item | Details |
|---|---|
| Application | OWASP Juice Shop |
| Deployment | Local Docker environment |
| Target URL | http://localhost:3000 |
| Testing Type | Web Application Security Assessment |
| Environment | Controlled Local Lab |

## 3. Authorized Testing Activities

The following activities are included:

- Application reconnaissance.
- HTTP request and response analysis.
- Authentication security assessment.
- Session management assessment.
- Access control testing.
- Injection vulnerability assessment.
- Cross-Site Scripting assessment.
- API security testing.
- Input validation assessment.
- Business logic testing.
- Security findings documentation.

## 4. Out-of-Scope Activities

The following activities are excluded:

- Testing public or production websites.
- Testing third-party systems.
- Attacking external infrastructure.
- Denial-of-Service testing.
- Unnecessary destructive operations.
- Accessing real user information.
- Testing systems without explicit authorization.

## 5. Rules of Engagement

1. Testing must remain within the local Juice Shop environment.
2. Only authorized application functionality may be assessed.
3. No real credentials or personal information should be used.
4. Evidence must not contain sensitive information.
5. Findings must be validated before reporting.
6. Testing activities must be documented accurately.
7. No vulnerability should be claimed without sufficient evidence.

## 6. Evidence Handling

Evidence may include:

- Screenshots of application behavior.
- Sanitized HTTP request and response samples.
- Relevant observations.
- Reproduction conditions.
- Remediation notes.

Sensitive information, session tokens, cookies, passwords, and private data must be excluded or redacted before documentation or publication.

## 7. Responsible Testing Statement

This project is conducted exclusively for educational purposes within a controlled local environment.

The assessment follows responsible security testing principles and does not authorize testing against external systems.

## 8. Scope Status

**Status:** Defined

The local testing target and assessment boundaries have been documented. The environment will be verified during deployment.