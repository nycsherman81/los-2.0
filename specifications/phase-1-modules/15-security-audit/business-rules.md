# Module 15: Security & Audit - Business Rules

## Overview

This document defines the comprehensive business rules governing the Security & Audit module. These rules ensure consistent security practices, regulatory compliance, and proper data handling across the Loan Origination System.

---

## 1. Audit Logging Rules

### 1.1 Mandatory Audit Events

**Rule AUD-001: Authentication Events**
All authentication-related events MUST be logged without exception.

| Event Type | Mandatory Fields | Retention |
|------------|-----------------|-----------|
| LOGIN_SUCCESS | user_id, ip_address, auth_method, session_id, mfa_used | 7 years |
| LOGIN_FAILURE | attempted_user, ip_address, failure_reason, attempt_count | 7 years |
| LOGOUT | user_id, session_id, logout_type (manual/timeout/forced) | 7 years |
| PASSWORD_CHANGE | user_id, change_type (user/admin/forced), ip_address | 7 years |
| PASSWORD_RESET | user_id, reset_method, initiated_by | 7 years |
| MFA_ENROLLMENT | user_id, factor_type, enrollment_method | 7 years |
| MFA_CHALLENGE | user_id, factor_type, result, ip_address | 7 years |
| SESSION_EXTEND | user_id, session_id, extension_reason | 7 years |
| IMPERSONATION_START | impersonator_id, target_user_id, reason | 7 years |
| IMPERSONATION_END | impersonator_id, target_user_id, duration | 7 years |

**Rule AUD-002: Data Access Events**
All access to sensitive data (PII, PHI, Financial) MUST be logged.

| Data Classification | Access Types to Log | Additional Requirements |
|--------------------|---------------------|------------------------|
| PII | All (View, Export, Print, API) | Include justification for bulk access |
| PHI | All (View, Export, Print, API) | HIPAA-compliant logging required |
| PCI | All (View, Export, Print, API) | Mask card numbers in logs |
| CONFIDENTIAL | View, Export, Print | Log accessor role verification |
| RESTRICTED | All | Require break-glass justification |

**Rule AUD-003: System Configuration Changes**
All configuration changes MUST be logged with before/after values.

| Configuration Type | Required Information |
|-------------------|---------------------|
| Security Settings | Parameter name, old value, new value, changed_by |
| Access Control | Role/permission changes, effective date, approver |
| Encryption Keys | Key rotation events, no actual key values |
| Network Rules | Firewall/security group changes |
| Integration Settings | Credential changes (no actual credentials), endpoint changes |

**Rule AUD-004: Data Modification Events**
All create, update, and delete operations on business data MUST be logged.

```
Required audit information for data modifications:
- Operation type (CREATE, UPDATE, DELETE)
- Table/collection name
- Record identifier
- Actor information (user_id, role, ip_address)
- Timestamp with millisecond precision
- Fields modified (for updates)
- Change summary (not actual sensitive values)
- Request context (request_id, trace_id)
```

**Rule AUD-005: Administrative Actions**
All administrative actions MUST be logged with enhanced detail.

| Administrative Action | Additional Requirements |
|----------------------|------------------------|
| User Creation | Creator ID, initial role assignments, approval reference |
| User Deactivation | Reason, deactivator ID, effective date |
| Role Assignment | Previous role, new role, approver, effective date |
| Permission Grant | Permission type, scope, duration, approver |
| System Shutdown | Reason, initiator, planned vs. emergency |
| Bulk Operations | Operation type, record count, duration, status |

### 1.2 Audit Log Content Rules

**Rule AUD-010: No Sensitive Data in Logs**
Audit logs MUST NOT contain:
- Passwords (current, previous, or attempted)
- Full Social Security Numbers (only last 4 digits allowed)
- Full credit card numbers (only last 4 digits allowed)
- Bank account numbers (only last 4 digits allowed)
- API keys or secrets
- Encryption keys
- Session tokens
- PII in free-text fields without masking

**Rule AUD-011: Required Log Fields**
Every audit log entry MUST contain:

```json
{
  "required_fields": {
    "log_id": "UUID - Unique identifier",
    "event_timestamp": "ISO 8601 with timezone",
    "event_type": "Standardized event type",
    "actor_type": "USER | SYSTEM | SERVICE | API",
    "resource_type": "Type of resource affected",
    "action": "CREATE | READ | UPDATE | DELETE | etc.",
    "action_status": "SUCCESS | FAILURE | DENIED",
    "source_system": "Originating system name",
    "source_environment": "PRODUCTION | STAGING | etc."
  }
}
```

**Rule AUD-012: Actor Attribution**
Every audit log entry MUST have complete actor attribution:

```
For USER actors:
- user_id (required)
- user_email (required)
- ip_address (required)
- user_agent (required for web/API)
- session_id (required if session exists)
- role (required)

For SERVICE actors:
- service_id (required)
- service_name (required)
- originating_request_id (if applicable)

For SYSTEM actors:
- system_component (required)
- scheduled_job_id (if applicable)
- trigger_event (required)
```

### 1.3 Log Immutability Rules

**Rule AUD-020: No Modifications**
Audit logs MUST be immutable once written:
- UPDATE operations are prohibited
- DELETE operations are prohibited
- Only INSERT operations are permitted
- Corrections require a new compensating log entry

**Rule AUD-021: Cryptographic Chaining**
Audit logs MUST maintain cryptographic integrity:

```
Chain Requirements:
1. Each log entry contains a SHA-256 checksum of its contents
2. Each entry references the checksum of the previous entry
3. Chain is partitioned by day with a daily merkle root
4. Chain integrity is verified hourly
5. Any break in chain triggers CRITICAL alert
```

**Rule AUD-022: Tamper Detection**
Implement tamper detection mechanisms:

```
Detection Requirements:
1. Real-time checksum verification on reads
2. Daily full chain verification
3. Weekly merkle tree validation
4. Monthly third-party audit verification
5. Immediate alerting on any tampering detection
```

**Rule AUD-023: Write-Once Storage**
Audit logs MUST be stored in write-once, read-many (WORM) storage:

```
Storage Requirements:
1. Primary storage: Immutable database table
2. Secondary storage: S3 with Object Lock
3. Archive storage: Glacier with Vault Lock
4. No delete permissions granted to any role
5. Legal hold support enabled
```

---

## 2. Data Classification Rules

### 2.1 Classification Definitions

**Rule DCL-001: Classification Levels**

| Level | Name | Description | Examples |
|-------|------|-------------|----------|
| 1 | PUBLIC | Information approved for public release | Marketing materials, public rates |
| 2 | INTERNAL | Internal use only, low sensitivity | Internal procedures, org charts |
| 3 | CONFIDENTIAL | Sensitive business information | Financial reports, strategies |
| 4 | RESTRICTED | Highly sensitive, limited access | PII, PHI, financial data |
| 5 | CRITICAL | Highest sensitivity, need-to-know only | SSN, authentication credentials |

**Rule DCL-002: PII Classification**
Personally Identifiable Information MUST be classified as follows:

| PII Type | Classification | Encryption | Masking |
|----------|---------------|------------|---------|
| Full Name | RESTRICTED | Required | None |
| SSN | CRITICAL | Required | ***-**-{last4} |
| Date of Birth | RESTRICTED | Required | None |
| Address | RESTRICTED | Required | None |
| Phone Number | RESTRICTED | Required | (***) ***-{last4} |
| Email Address | RESTRICTED | Required | {first2}***@*** |
| Bank Account | CRITICAL | Required | *****{last4} |
| Credit Card | CRITICAL | Required | ****-****-****-{last4} |
| Driver's License | CRITICAL | Required | ***{last4} |
| Passport Number | CRITICAL | Required | ***{last4} |

**Rule DCL-003: PHI Classification**
Protected Health Information (if applicable) MUST be classified as CRITICAL:

```
PHI Elements:
- Medical record numbers
- Health plan beneficiary numbers
- Account numbers related to health
- Certificate/license numbers
- Vehicle identifiers
- Device identifiers and serial numbers
- URLs and IP addresses (when linked to individual)
- Biometric identifiers
- Photographic images
- Any other unique identifying characteristic
```

**Rule DCL-004: Financial Data Classification**

| Financial Data Type | Classification | Additional Controls |
|--------------------|----------------|---------------------|
| Annual Income | CONFIDENTIAL | Aggregate reporting only |
| Assets/Liabilities | CONFIDENTIAL | Need-to-know access |
| Credit Score | RESTRICTED | Audit all access |
| Loan Amount | CONFIDENTIAL | Standard controls |
| Interest Rate | INTERNAL | Standard controls |
| Payment History | RESTRICTED | Audit all access |
| Bank Statements | CRITICAL | Break-glass for bulk access |

### 2.2 Classification Assignment Rules

**Rule DCL-010: Default Classification**
All data without explicit classification MUST be treated as CONFIDENTIAL.

**Rule DCL-011: Composite Classification**
When data elements are combined, the highest classification applies:

```
Example:
- Name (RESTRICTED) + SSN (CRITICAL) = CRITICAL
- Loan Amount (CONFIDENTIAL) + Address (RESTRICTED) = RESTRICTED
```

**Rule DCL-012: Reclassification**
Reclassification MUST:
1. Be approved by data owner
2. Maintain audit trail of classification changes
3. Trigger re-evaluation of access permissions
4. Update retention policies as needed
5. Be reviewed quarterly

---

## 3. Encryption Requirements

### 3.1 Encryption at Rest

**Rule ENC-001: Database Encryption**
All databases MUST be encrypted at rest:

| Data Classification | Algorithm | Key Length | Key Rotation |
|--------------------|-----------|------------|--------------|
| CRITICAL | AES-256-GCM | 256-bit | 90 days |
| RESTRICTED | AES-256-GCM | 256-bit | 180 days |
| CONFIDENTIAL | AES-256-GCM | 256-bit | 365 days |
| INTERNAL | AES-256-GCM | 256-bit | 365 days |

**Rule ENC-002: File Storage Encryption**
All file storage MUST be encrypted:

```
Requirements:
- S3: Server-side encryption with AWS KMS (SSE-KMS)
- EBS: Encrypted volumes
- Backups: Encrypted with separate key
- Archives: Encrypted before archival
```

**Rule ENC-003: Column-Level Encryption**
Specific sensitive columns MUST have additional encryption:

```sql
Columns requiring column-level encryption:
- ssn
- bank_account_number
- credit_card_number
- driver_license_number
- passport_number
- biometric_data
- authentication_secrets
```

### 3.2 Encryption in Transit

**Rule ENC-010: TLS Requirements**
All network communications MUST use TLS 1.3 (TLS 1.2 minimum):

```
TLS Configuration:
- Protocol: TLS 1.3 preferred, TLS 1.2 minimum
- Cipher Suites:
  - TLS_AES_256_GCM_SHA384
  - TLS_CHACHA20_POLY1305_SHA256
  - TLS_AES_128_GCM_SHA256
- Certificate: RSA 4096-bit or ECDSA P-384
- Certificate validity: Maximum 1 year
- HSTS: Enabled with 1-year max-age
```

**Rule ENC-011: Internal Service Communication**
All internal service-to-service communication MUST be encrypted:

```
Requirements:
- mTLS for service mesh communication
- Certificate rotation every 90 days
- No self-signed certificates in production
- Certificate pinning for critical services
```

**Rule ENC-012: API Encryption**
All API communications MUST:
1. Use HTTPS only (HTTP redirected or blocked)
2. Implement certificate validation
3. Use API gateway with TLS termination
4. Encrypt sensitive request/response bodies
5. Never transmit credentials in URL parameters

### 3.3 Key Management

**Rule ENC-020: Key Hierarchy**
Implement a three-tier key hierarchy:

```
Tier 1: Master Keys (KMS)
- Stored in AWS KMS or HashiCorp Vault
- Never exported from HSM
- Accessed only by key management service

Tier 2: Data Encryption Keys (DEK)
- Encrypted by Master Keys
- Rotated per schedule
- Unique per data classification

Tier 3: Envelope Keys
- Encrypted by DEKs
- Used for individual data elements
- Rotated with data re-encryption
```

**Rule ENC-021: Key Rotation Schedule**

| Key Type | Rotation Period | Emergency Rotation Trigger |
|----------|-----------------|---------------------------|
| Master Key | Annually | Suspected compromise |
| Data Encryption Key | 90-365 days (by classification) | Staff departure with access |
| API Keys | 90 days | Any security incident |
| Service Account Credentials | 180 days | Role change |
| TLS Certificates | 365 days max | Compromise or algorithm weakness |

**Rule ENC-022: Key Access Control**
Key access MUST be restricted:

```
Access Requirements:
- Master keys: Security team only (max 3 individuals)
- DEKs: Application service accounts only
- No key material in logs
- No key material in configuration files
- Key access logged and audited
```

---

## 4. Retention Period Rules

### 4.1 Data Retention Periods

**Rule RET-001: Loan Application Data**

| Data Type | Retention Period | Regulatory Basis |
|-----------|-----------------|------------------|
| Approved Loan Applications | 7 years from closure | GLBA, ECOA |
| Denied Loan Applications | 25 months from denial | ECOA |
| Withdrawn Applications | 25 months from withdrawal | ECOA |
| Supporting Documents | 7 years from closure | GLBA |
| Credit Reports | 25 months minimum | FCRA |
| Appraisals | 7 years from closure | ECOA, TRID |

**Rule RET-002: Financial Records**

| Record Type | Retention Period | Regulatory Basis |
|-------------|-----------------|------------------|
| Transaction Records | 7 years | Bank Secrecy Act |
| Account Statements | 7 years | GLBA |
| Wire Transfer Records | 5 years | Bank Secrecy Act |
| SAR/CTR Reports | 5 years | Bank Secrecy Act |

**Rule RET-003: Audit and Compliance Records**

| Record Type | Retention Period | Regulatory Basis |
|-------------|-----------------|------------------|
| Audit Logs | 7 years | SOC 2, GLBA |
| Access Logs | 7 years | SOC 2 |
| Security Incident Records | 7 years | SOC 2 |
| Compliance Evidence | 7 years | SOC 2 |
| Training Records | 7 years | GLBA |
| Policy Documents | 7 years after superseded | SOC 2 |

**Rule RET-004: Communication Records**

| Record Type | Retention Period | Regulatory Basis |
|-------------|-----------------|------------------|
| Email Communications | 7 years | GLBA |
| Recorded Calls | 3 years | State regulations vary |
| Chat/Message Logs | 3 years | State regulations vary |
| Consent Records | Life of relationship + 7 years | TCPA, GLBA |

### 4.2 Retention Management Rules

**Rule RET-010: Retention Start Date**
Retention period begins based on data type:

```
Retention Start Triggers:
- Loan Applications: Loan closure date or final status date
- Transaction Records: Transaction date
- Communications: Send/receive date
- Audit Logs: Log creation date
- Documents: Document creation or upload date
```

**Rule RET-011: Legal Hold Override**
Legal holds MUST override standard retention:

```
Legal Hold Requirements:
1. Suspend all deletion for affected records
2. Extend retention indefinitely until hold released
3. Preserve original retention date for post-hold calculation
4. Document hold reason and scope
5. Notify relevant data custodians
6. Track hold duration and renewal
```

**Rule RET-012: Retention Extension**
Extensions MUST be approved:

| Extension Reason | Approval Required | Maximum Extension |
|------------------|-------------------|-------------------|
| Legal Hold | Legal Counsel | Indefinite |
| Regulatory Investigation | Compliance Officer | 5 years |
| Business Need | Data Owner | 2 years |
| Audit Requirement | External Auditor | 1 year |

**Rule RET-013: Destruction Certification**
Data destruction MUST be certified:

```
Destruction Requirements:
1. Generate destruction request
2. Verify no active legal holds
3. Verify retention period complete
4. Execute secure destruction
5. Generate destruction certificate
6. Retain certificate for 7 years
7. Notify relevant stakeholders
```

---

## 5. Security Event Escalation Rules

### 5.1 Severity Classification

**Rule SEC-001: Event Severity Levels**

| Severity | Response Time | Examples |
|----------|--------------|----------|
| CRITICAL | 15 minutes | Data breach, system compromise, ransomware |
| HIGH | 1 hour | Multiple failed login attempts, privilege escalation attempt |
| MEDIUM | 4 hours | Unusual data access pattern, policy violation |
| LOW | 24 hours | Minor policy deviation, informational alert |

**Rule SEC-002: Automatic Escalation Triggers**

```yaml
automatic_escalation:
  to_critical:
    - data_exfiltration_detected
    - multiple_systems_compromised
    - confirmed_unauthorized_access
    - ransomware_detected
    - credential_compromise_confirmed

  to_high:
    - brute_force_attack: threshold_exceeded
    - privilege_escalation_attempt
    - unauthorized_pii_access
    - security_control_bypass_attempt
    - anomalous_data_export

  to_medium:
    - failed_login_threshold: 5_attempts
    - unusual_access_pattern
    - policy_violation_detected
    - suspicious_query_pattern
```

### 5.2 Escalation Procedures

**Rule SEC-010: CRITICAL Severity Escalation**

```
CRITICAL Event Response (15-minute SLA):
1. Auto-page on-call security engineer (immediate)
2. Auto-page Security Manager (5 minutes)
3. Auto-notify CISO (10 minutes)
4. Auto-activate Incident Response Team (15 minutes)
5. Executive notification (30 minutes)
6. Consider regulatory notification requirements

Actions:
- Isolate affected systems if necessary
- Preserve evidence
- Begin incident documentation
- Activate war room if needed
```

**Rule SEC-011: HIGH Severity Escalation**

```
HIGH Event Response (1-hour SLA):
1. Alert on-call security engineer (immediate)
2. Notify Security Operations team (15 minutes)
3. Notify Security Manager if unresolved (45 minutes)
4. Escalate to CRITICAL if attack ongoing (1 hour)

Actions:
- Investigate root cause
- Implement containment measures
- Document findings
- Assess potential impact
```

**Rule SEC-012: Time-Based Auto-Escalation**

| Current Severity | No Response Time | Auto-Escalate To |
|------------------|------------------|------------------|
| LOW | 48 hours | MEDIUM |
| MEDIUM | 8 hours | HIGH |
| HIGH | 2 hours | CRITICAL |
| CRITICAL | 30 minutes | Executive + External |

### 5.3 Notification Rules

**Rule SEC-020: Notification Matrix**

| Severity | Security Team | Management | Executive | Legal | Customers |
|----------|--------------|------------|-----------|-------|-----------|
| CRITICAL | Immediate | 15 min | 30 min | 1 hour | As required |
| HIGH | Immediate | 1 hour | 4 hours | If needed | No |
| MEDIUM | 4 hours | Daily digest | Weekly | No | No |
| LOW | Daily digest | Weekly | Monthly | No | No |

**Rule SEC-021: Breach Notification Requirements**

```
Regulatory Notification Timelines:
- GDPR: 72 hours to supervisory authority
- CCPA: "Expedient" notification, no later than discovery
- GLBA: As expeditiously as possible
- State Laws: Varies (24 hours to 60 days)
- Contractual: Per agreement terms

Notification Must Include:
- Nature of the breach
- Categories of data affected
- Approximate number of individuals affected
- Contact information for inquiries
- Measures taken to address the breach
- Recommendations for affected individuals
```

---

## 6. Incident Response Procedures

### 6.1 Incident Lifecycle

**Rule INC-001: Incident Phases**

```
Phase 1: Detection & Triage (0-1 hour)
- Identify incident scope
- Assess severity
- Assign incident commander
- Begin documentation
- Notify required parties

Phase 2: Containment (1-4 hours)
- Isolate affected systems
- Prevent further damage
- Preserve evidence
- Implement short-term fixes
- Communicate status

Phase 3: Eradication (4-24 hours)
- Remove threat
- Patch vulnerabilities
- Update security controls
- Verify removal complete
- Document actions taken

Phase 4: Recovery (24-72 hours)
- Restore systems
- Verify functionality
- Monitor for recurrence
- Gradually return to normal
- Update stakeholders

Phase 5: Post-Incident (1-2 weeks)
- Conduct post-mortem
- Document lessons learned
- Update procedures
- Implement improvements
- Close incident
```

**Rule INC-002: Evidence Preservation**

```
Evidence Handling Requirements:
1. Document chain of custody
2. Create forensic images before changes
3. Hash all evidence files
4. Store in tamper-evident container
5. Limit access to authorized investigators
6. Maintain detailed access log
7. Preserve for 7 years minimum or per legal requirement

Evidence Types:
- System logs
- Network captures
- Memory dumps
- Disk images
- Configuration files
- Screenshots
- Access records
- Communication records
```

### 6.2 Incident Classification

**Rule INC-010: Incident Categories**

| Category | Description | Required Response |
|----------|-------------|-------------------|
| DATA_BREACH | Unauthorized access to sensitive data | Full IR activation, legal notification |
| UNAUTHORIZED_ACCESS | Access to systems without permission | IR investigation, access review |
| MALWARE | Malicious software detected | Isolation, forensics, cleanup |
| DENIAL_OF_SERVICE | Service availability impact | Mitigation, capacity review |
| INSIDER_THREAT | Malicious or negligent employee action | HR involvement, legal review |
| PHISHING | Social engineering attack | User notification, awareness training |
| VULNERABILITY_EXPLOIT | Exploitation of known vulnerability | Patching, control review |

**Rule INC-011: Data Breach Criteria**
A data breach is confirmed when:

```
Any of the following occur:
1. Unauthorized individual accesses PII/PHI
2. Data is exfiltrated from the network
3. Unencrypted data is lost or stolen
4. Unauthorized disclosure of confidential information
5. Evidence of data access by malicious actor
6. Ransomware encrypts data (even if not exfiltrated)
```

---

## 7. Access Control Rules

### 7.1 Principle of Least Privilege

**Rule ACC-001: Role-Based Access**
Access MUST be granted based on roles with minimum required permissions:

```
Access Assignment Process:
1. Identify job function requirements
2. Map to predefined role(s)
3. Require manager approval
4. Document business justification
5. Set access expiration if temporary
6. Review quarterly
```

**Rule ACC-002: Separation of Duties**

| Conflicting Functions | Rule |
|----------------------|------|
| Request Access / Approve Access | Cannot be same person |
| Create User / Assign Permissions | Cannot be same person |
| Process Transaction / Approve Transaction | Cannot be same person |
| Deploy Code / Approve Deployment | Cannot be same person |
| Create Key / Use Key | Different individuals required |

**Rule ACC-003: Break-Glass Access**

```
Break-Glass Requirements:
1. Pre-approved list of eligible users
2. Documented emergency criteria
3. Real-time alerting on use
4. Automatic time limitation (4 hours max)
5. Mandatory justification entry
6. Post-use review within 24 hours
7. Audit of all actions taken
8. Manager notification
```

### 7.2 Access Review Rules

**Rule ACC-010: Periodic Access Review**

| Access Type | Review Frequency | Reviewer |
|-------------|-----------------|----------|
| Privileged Access | Quarterly | Security + Manager |
| PII/PHI Access | Quarterly | Compliance + Manager |
| Standard Access | Semi-annually | Manager |
| Service Accounts | Quarterly | Security |
| Third-Party Access | Quarterly | Vendor Manager |

**Rule ACC-011: Access Recertification**

```
Recertification Process:
1. Generate access report by user/role
2. Send to designated reviewer
3. Reviewer confirms or revokes each access
4. Unconfirmed access revoked after 14 days
5. Document all decisions
6. Update access accordingly
7. Report completion to compliance
```

**Rule ACC-012: Immediate Access Revocation**
Access MUST be revoked immediately upon:

```
Trigger Events:
- Employment termination (within 4 hours)
- Role change (same day)
- Security incident involvement (immediate)
- Leave of absence > 30 days (day of leave start)
- Failed background check (immediate)
- Policy violation (based on severity)
- Access review revocation (within 24 hours)
```

---

## 8. Compliance Control Rules

### 8.1 Control Testing

**Rule CMP-001: Testing Frequency**

| Control Type | Testing Frequency | Evidence Required |
|--------------|------------------|-------------------|
| Automated Controls | Continuous monitoring | System-generated reports |
| Preventive Controls | Quarterly | Test results, screenshots |
| Detective Controls | Monthly | Alert samples, investigations |
| Corrective Controls | Per occurrence | Incident records |
| Administrative Controls | Annually | Policy reviews, training records |

**Rule CMP-002: Testing Procedures**

```
Test Execution Requirements:
1. Use documented test procedures
2. Independent tester (not control owner)
3. Document all test steps
4. Capture evidence for each test
5. Record pass/fail with explanation
6. Report exceptions immediately
7. Track remediation to completion
```

### 8.2 Evidence Collection

**Rule CMP-010: Evidence Requirements**

| Evidence Type | Format | Retention | Integrity |
|---------------|--------|-----------|-----------|
| Screenshots | PNG/PDF | 7 years | Hash verification |
| Log Exports | CSV/JSON | 7 years | Hash verification |
| Configuration Exports | JSON/YAML | 7 years | Hash verification |
| Attestations | Signed PDF | 7 years | Digital signature |
| Test Results | Structured report | 7 years | Hash verification |

**Rule CMP-011: Evidence Chain of Custody**

```
Chain of Custody Requirements:
1. Document collector identity
2. Record collection timestamp
3. Calculate and store hash
4. Record storage location
5. Log all access to evidence
6. Verify integrity on retrieval
7. Track through audit lifecycle
```

---

## 9. Data Handling Rules

### 9.1 PII Handling

**Rule DH-001: PII Minimization**
Collect and retain only PII necessary for business purpose:

```
Minimization Requirements:
1. Document business justification for each PII field
2. Review annually for necessity
3. Remove unused PII fields
4. Aggregate where possible
5. Anonymize for analytics
6. Pseudonymize for non-production environments
```

**Rule DH-002: PII Display**
PII display in user interfaces MUST be masked by default:

```
Masking Requirements:
- SSN: Display as ***-**-1234 (last 4 only)
- Bank Account: Display as *****1234 (last 4 only)
- Credit Card: Display as ****-****-****-1234
- Phone: Display as (***) ***-1234
- Email: Display as jo****@****.com
- Full display requires explicit user action and audit log
```

**Rule DH-003: PII Export**

```
Export Requirements:
1. Require business justification
2. Manager approval for bulk exports (>100 records)
3. Encrypt exported files
4. Log export with recipient information
5. Set expiration on exported data (72 hours default)
6. Prohibit export to personal devices/accounts
```

### 9.2 Cross-Border Data Transfer

**Rule DH-010: Transfer Requirements**

```
Cross-Border Transfer Rules:
1. Verify destination country data protection adequacy
2. Implement Standard Contractual Clauses if required
3. Document legal basis for transfer
4. Encrypt data in transit
5. Log transfer details
6. Obtain consent if required
7. Conduct Data Protection Impact Assessment
```

---

## 10. Security Configuration Rules

### 10.1 Secure Defaults

**Rule CFG-001: Default Security Settings**

```yaml
secure_defaults:
  authentication:
    mfa_required: true
    session_timeout_minutes: 30
    max_failed_attempts: 5
    lockout_duration_minutes: 30
    password_min_length: 14
    password_complexity: true

  authorization:
    default_access: deny
    explicit_grant_required: true
    time_limited_access: true

  encryption:
    tls_minimum_version: "1.2"
    tls_preferred_version: "1.3"
    certificate_validation: strict

  logging:
    audit_enabled: true
    sensitive_data_masking: true
    log_retention_days: 2555
```

### 10.2 Change Management

**Rule CFG-010: Security Configuration Changes**

```
Change Requirements:
1. Document proposed change
2. Risk assessment required
3. Security team review
4. Test in non-production
5. Approval from Security Manager (for HIGH/CRITICAL)
6. Implement with rollback plan
7. Verify change successful
8. Document post-change state
9. Monitor for 24 hours minimum
```

---

## Rule Version Control

| Attribute | Value |
|-----------|-------|
| Version | 1.0.0 |
| Last Updated | 2024-01-15 |
| Next Review | 2024-07-15 |
| Authors | LOS Security & Compliance Team |
| Approval | CISO, Chief Compliance Officer |
| Status | Draft |

---

## Appendix A: Regulatory Reference

| Regulation | Relevant Sections | Key Requirements |
|------------|-------------------|------------------|
| GLBA | 501(b), Safeguards Rule | Information security program, risk assessment |
| ECOA | Reg B 1002.12 | Record retention (25 months minimum) |
| FCRA | 15 U.S.C. 1681c | Consumer report retention, accuracy |
| TRID | RESPA Section 4, TILA | Loan estimate and closing disclosure records |
| Bank Secrecy Act | 31 CFR 1010 | Transaction records, SAR/CTR |
| SOC 2 | Trust Service Criteria | Security, availability, confidentiality, privacy |
| CCPA | Cal. Civ. Code 1798 | Consumer privacy rights, disclosure |
| GDPR | Articles 5, 17, 32, 33 | Data protection, breach notification |
