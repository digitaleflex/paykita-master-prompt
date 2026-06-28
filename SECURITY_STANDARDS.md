# SECURITY_STANDARDS

This document consolidates the key security standards and frameworks used for secure software development and compliance.

## OWASP Top 10
- A1:2021 Broken Access Control
- A2:2021 Cryptographic Failures
- A3:2021 Injection
- A4:2021 Insecure Design
- A5:2021 Security Misconfiguration
- A6:2021 Vulnerable and Outdated Components
- A7:2021 Identification and Authentication Failures
- A8:2021 Software and Data Integrity Failures
- A9:2021 Security Logging and Monitoring Failures
- A10:2021 Server-Side Request Forgery (SSRF)

## OWASP ASVS
- Application Security Verification Standard provides levels of verification for authentication, session management, data protection, access control, and secure coding.
- Level 1: Basic security controls for low assurance applications.
- Level 2: Standard security for applications handling sensitive data.
- Level 3: Protection for critical applications requiring high assurance.

## API Security Top 10
- API1:2023 Broken Object Level Authorization
- API2:2023 Broken Authentication
- API3:2023 Excessive Data Exposure
- API4:2023 Lack of Resources & Rate Limiting
- API5:2023 Broken Function Level Authorization
- API6:2023 Unrestricted Paths and File Access
- API7:2023 Broken Object Property Level Authorization
- API8:2023 Unsafe Data Transformation
- API9:2023 Security Misconfiguration
- API10:2023 Server-Side Request Forgery

## PCI DSS
- Requirement 1: Install and maintain firewall configuration.
- Requirement 2: Do not use vendor-supplied defaults for system passwords.
- Requirement 3: Protect stored cardholder data.
- Requirement 4: Encrypt transmission of cardholder data.
- Requirement 5: Protect all systems against malware.
- Requirement 6: Develop and maintain secure systems and applications.
- Requirement 7: Restrict access to cardholder data by business need to know.
- Requirement 8: Identify and authenticate access to system components.
- Requirement 9: Restrict physical access to cardholder data.
- Requirement 10: Track and monitor all access to network resources and cardholder data.
- Requirement 11: Regularly test security systems and processes.
- Requirement 12: Maintain a policy that addresses information security.

## CWE
- Common Weakness Enumeration provides a taxonomy of software weaknesses.
- Common entries: CWE-79 Cross-Site Scripting, CWE-89 SQL Injection, CWE-200 Information Exposure, CWE-306 Missing Authentication.
- Use CWE mappings to classify findings and standardize remediation.

## Other Standards
- NIST SP 800-53 and 800-63 for controls and identity assurance.
- ISO/IEC 27001 for information security management systems.
- GDPR and data privacy regulations for personal data handling.
- CSA CCM for cloud security controls.

## Using Standards
- Map findings to relevant standards when reporting.
- Use standards to prioritize remediation by business impact and compliance risk.
- Maintain a reference matrix for fast issue classification.
