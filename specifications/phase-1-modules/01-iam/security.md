# Module 01: Identity & Access Management (IAM) - Security Specification

## Overview

This document defines the security requirements, controls, and compliance mappings for the Identity & Access Management module. It covers data classification, encryption requirements, access controls, audit logging, and SOC 2 control mappings.

---

## 1. Data Classification

### 1.1 Classification Levels

| Level | Description | Handling Requirements |
|-------|-------------|----------------------|
| **Public** | Non-sensitive, can be freely shared | No special handling |
| **Internal** | Business data, limited distribution | Access control required |
| **Confidential** | Sensitive business data | Encryption at rest, access logging |
| **Restricted** | PII, credentials, financial data | Encryption at rest and in transit, strict access control, audit logging |

### 1.2 IAM Data Classification Matrix

#### Users Table

| Field | Classification | PII | Sensitive | Encryption | Masking |
|-------|----------------|-----|-----------|------------|---------|
| `id` | Internal | No | No | No | No |
| `auth0_user_id` | Confidential | No | Yes | No | Partial |
| `tenant_id` | Internal | No | No | No | No |
| `email` | Restricted | Yes | Yes | No* | Full |
| `first_name` | Restricted | Yes | No | No | Partial |
| `middle_name` | Restricted | Yes | No | No | Partial |
| `last_name` | Restricted | Yes | No | No | Partial |
| `display_name` | Confidential | Yes | No | No | Partial |
| `phone_number` | Restricted | Yes | Yes | No | Full |
| `job_title` | Internal | No | No | No | No |
| `department` | Internal | No | No | No | No |
| `employee_id` | Confidential | Yes | No | No | Partial |
| `avatar_url` | Internal | No | No | No | No |
| `timezone` | Internal | No | No | No | No |
| `locale` | Internal | No | No | No | No |
| `status` | Internal | No | No | No | No |
| `mfa_enabled` | Confidential | No | Yes | No | No |
| `mfa_methods` | Confidential | No | Yes | Yes | No |
| `last_login_ip` | Restricted | Yes | Yes | No | Partial |
| `last_login_user_agent` | Confidential | No | No | No | No |

*Email is not encrypted at rest due to query requirements; protected via access control and RLS.

#### Sessions Table

| Field | Classification | PII | Sensitive | Encryption | Masking |
|-------|----------------|-----|-----------|------------|---------|
| `id` | Internal | No | No | No | No |
| `session_token_hash` | Restricted | No | Yes | No | Full |
| `user_id` | Internal | No | No | No | No |
| `ip_address` | Restricted | Yes | Yes | No | Partial |
| `user_agent` | Confidential | No | No | No | No |
| `country_code` | Confidential | Yes | No | No | No |
| `city` | Confidential | Yes | No | No | No |
| `device_id` | Confidential | No | Yes | No | Partial |

#### API Keys Table

| Field | Classification | PII | Sensitive | Encryption | Masking |
|-------|----------------|-----|-----------|------------|---------|
| `id` | Internal | No | No | No | No |
| `key_prefix` | Internal | No | No | No | No |
| `key_hash` | Restricted | No | Yes | No | Full |
| `scopes` | Confidential | No | Yes | No | No |
| `allowed_ips` | Confidential | No | No | No | No |

#### Login History Table

| Field | Classification | PII | Sensitive | Encryption | Masking |
|-------|----------------|-----|-----------|------------|---------|
| `email_attempted` | Restricted | Yes | Yes | No | Partial |
| `ip_address` | Restricted | Yes | Yes | No | Partial |
| `user_agent` | Confidential | No | No | No | No |
| `latitude` | Confidential | Yes | No | No | No |
| `longitude` | Confidential | Yes | No | No | No |

#### Password Reset Tokens Table

| Field | Classification | PII | Sensitive | Encryption | Masking |
|-------|----------------|-----|-----------|------------|---------|
| `token_hash` | Restricted | No | Yes | No | Full |
| `email` | Restricted | Yes | Yes | No | Full |
| `requested_ip` | Restricted | Yes | Yes | No | Partial |

### 1.3 PII Inventory

**Personally Identifiable Information (PII) in IAM Module:**

| Data Element | Location | Legal Basis | Retention |
|--------------|----------|-------------|-----------|
| Email address | users, login_history, password_reset_tokens, invitations | Contract, Legitimate Interest | Account lifetime + 7 years |
| Full name | users | Contract | Account lifetime + 7 years |
| Phone number | users | Consent | Until removed or account deleted |
| IP address | sessions, login_history, password_reset_tokens | Legitimate Interest (Security) | 90 days (sessions), 7 years (audit) |
| Geolocation | sessions, login_history | Legitimate Interest (Security) | 90 days (sessions), 7 years (audit) |
| Device fingerprint | sessions | Legitimate Interest (Security) | 90 days |
| Employee ID | users | Contract | Account lifetime + 7 years |

---

## 2. Encryption Requirements

### 2.1 Encryption at Rest

**Database Encryption:**

```yaml
database:
  encryption:
    type: "AES-256-GCM"
    key_management: "AWS KMS" # or Azure Key Vault, GCP KMS
    key_rotation: "90 days"
    transparent_data_encryption: true
```

**Column-Level Encryption:**

Required for the following fields:

| Table | Column | Algorithm | Key Type |
|-------|--------|-----------|----------|
| users | mfa_methods | AES-256-GCM | Tenant-specific DEK |
| api_keys | key_hash | Already hashed | N/A |
| sessions | session_token_hash | Already hashed | N/A |
| password_reset_tokens | token_hash | Already hashed | N/A |

**Encryption Key Hierarchy:**

```
Master Key (HSM/KMS)
    └── Tenant Key Encryption Key (KEK)
            └── Data Encryption Key (DEK) per table/column
```

### 2.2 Encryption in Transit

**TLS Configuration:**

```yaml
tls:
  min_version: "TLS 1.2"
  preferred_version: "TLS 1.3"
  cipher_suites:
    - "TLS_AES_256_GCM_SHA384"
    - "TLS_CHACHA20_POLY1305_SHA256"
    - "TLS_AES_128_GCM_SHA256"
    - "ECDHE-RSA-AES256-GCM-SHA384"
    - "ECDHE-RSA-AES128-GCM-SHA256"
  certificate_validation: "strict"
  hsts:
    enabled: true
    max_age: 31536000
    include_subdomains: true
    preload: true
```

**Internal Service Communication:**

```yaml
internal_tls:
  enabled: true
  mutual_tls: true
  certificate_source: "vault" # PKI integration
  certificate_rotation: "24 hours"
```

### 2.3 Hashing Algorithms

| Use Case | Algorithm | Parameters |
|----------|-----------|------------|
| Session tokens | SHA-256 | N/A |
| API keys | SHA-256 | N/A |
| Password reset tokens | SHA-256 | N/A |
| Passwords (Auth0) | bcrypt | cost=12 |
| TOTP secrets (Auth0) | AES-256 | Auth0 managed |

### 2.4 Secret Management

**Secrets to Manage:**

| Secret | Storage | Rotation | Access |
|--------|---------|----------|--------|
| Database credentials | Vault/KMS | 30 days | Service accounts only |
| Auth0 client secrets | Vault/KMS | 90 days | IAM service only |
| API key signing secret | Vault/KMS | 90 days | IAM service only |
| Webhook secrets | Database (encrypted) | Per tenant | Tenant admins |
| Encryption DEKs | Vault/KMS | 90 days | IAM service only |

**Secret Retrieval Pattern:**

```go
type SecretManager interface {
    GetSecret(ctx context.Context, key string) (string, error)
    RotateSecret(ctx context.Context, key string) error
}

// Implementation options:
// - HashiCorp Vault
// - AWS Secrets Manager
// - Azure Key Vault
// - GCP Secret Manager
```

---

## 3. Access Control Matrix

### 3.1 Role-Permission Matrix

#### User Management Permissions

| Permission | Super Admin | Tenant Admin | Manager | User | API Key |
|------------|:-----------:|:------------:|:-------:|:----:|:-------:|
| users:create | Y | Y | N | N | C* |
| users:read | Y | Y | T** | S*** | C |
| users:update | Y | Y | T | S | C |
| users:delete | Y | Y | N | N | N |
| users:invite | Y | Y | Y | N | C |
| users:impersonate | Y | N | N | N | N |

*C = Configurable via API key scopes
**T = Team members only
***S = Self only

#### Role Management Permissions

| Permission | Super Admin | Tenant Admin | Manager | User | API Key |
|------------|:-----------:|:------------:|:-------:|:----:|:-------:|
| roles:create | Y | Y | N | N | N |
| roles:read | Y | Y | Y | Y | C |
| roles:update | Y | Y | N | N | N |
| roles:delete | Y | Y | N | N | N |
| roles:assign | Y | Y | L**** | N | N |
| roles:revoke | Y | Y | L | N | N |

****L = Limited to roles at or below their hierarchy level

#### API Key Management Permissions

| Permission | Super Admin | Tenant Admin | Manager | User | API Key |
|------------|:-----------:|:------------:|:-------:|:----:|:-------:|
| api_keys:create | Y | Y | Y | S | N |
| api_keys:read | Y | Y | T | S | N |
| api_keys:update | Y | Y | T | S | N |
| api_keys:revoke | Y | Y | T | S | N |

#### Session Management Permissions

| Permission | Super Admin | Tenant Admin | Manager | User | API Key |
|------------|:-----------:|:------------:|:-------:|:----:|:-------:|
| sessions:read | Y | Y | T | S | N |
| sessions:revoke | Y | Y | T | S | N |

#### Audit Log Permissions

| Permission | Super Admin | Tenant Admin | Manager | User | API Key |
|------------|:-----------:|:------------:|:-------:|:----:|:-------:|
| audit_log:read | Y | Y | N | N | C |
| audit_log:export | Y | Y | N | N | N |

### 3.2 Data Access Controls

**Row-Level Security (RLS) Enforcement:**

```sql
-- All user queries automatically filtered by tenant
SET app.current_tenant_id = 'tenant-uuid';
SET app.current_user_id = 'user-uuid';
SET app.is_service_account = false;
SET app.has_permission_users_read_all = false;
```

**Field-Level Security:**

| Field | Read Restriction | Write Restriction |
|-------|------------------|-------------------|
| `users.email` | Permission: users:read | Permission: users:update |
| `users.phone_number` | Permission: users:read, PII consent | Permission: users:update |
| `users.mfa_methods` | Self or admin only | Self only |
| `users.auth0_user_id` | Admin only | System only |
| `api_keys.key_hash` | Never exposed | System only |
| `sessions.session_token_hash` | Never exposed | System only |

### 3.3 API Access Controls

**Endpoint Authorization:**

| Endpoint | Auth Method | Required Permission | Rate Limit |
|----------|-------------|---------------------|------------|
| `POST /iam/users` | Bearer JWT | users:create | 100/min |
| `GET /iam/users` | Bearer JWT | users:read | 1000/min |
| `GET /iam/users/{id}` | Bearer JWT | users:read OR users:read_own | 1000/min |
| `PUT /iam/users/{id}` | Bearer JWT | users:update OR users:update_own | 100/min |
| `DELETE /iam/users/{id}` | Bearer JWT + MFA | users:delete | 10/min |
| `POST /iam/api-keys` | Bearer JWT | api_keys:create | 10/min |
| `GET /iam/audit-log` | Bearer JWT | audit_log:read | 100/min |

**IP-Based Access Control:**

```yaml
access_control:
  admin_endpoints:
    allowed_ips:
      - "10.0.0.0/8"      # Internal network
      - "192.168.0.0/16"  # VPN
    require_mfa: true

  api_endpoints:
    rate_limiting:
      enabled: true
      per_ip: true
      per_user: true
```

---

## 4. Audit Logging Requirements

### 4.1 Audit Event Categories

| Category | Retention | Storage | Search |
|----------|-----------|---------|--------|
| Authentication | 7 years | Cold after 1 year | Full text |
| Authorization | 7 years | Cold after 1 year | Full text |
| User Management | 7 years | Cold after 1 year | Full text |
| Role Management | 7 years | Cold after 1 year | Full text |
| API Key Management | 7 years | Cold after 1 year | Full text |
| Session Management | 90 days | Hot | Full text |
| Security Events | 7 years | Hot for 1 year | Full text |

### 4.2 Required Audit Fields

**Every Audit Entry Must Include:**

```json
{
  "event_id": "uuid",
  "event_type": "string",
  "event_category": "string",
  "timestamp": "ISO8601",
  "tenant_id": "uuid",
  "actor": {
    "id": "uuid",
    "type": "user|system|api_key",
    "email": "string",
    "ip_address": "string",
    "user_agent": "string"
  },
  "target": {
    "type": "string",
    "id": "uuid",
    "identifier": "string"
  },
  "action": "string",
  "result": "success|failure|partial",
  "result_reason": "string",
  "changes": {
    "before": {},
    "after": {},
    "diff": {}
  },
  "context": {
    "request_id": "uuid",
    "session_id": "uuid",
    "correlation_id": "uuid"
  }
}
```

### 4.3 Mandatory Audit Events

| Event | Trigger | Severity | Alert |
|-------|---------|----------|-------|
| `auth.login.success` | Successful login | Info | No |
| `auth.login.failed` | Failed login | Warning | After 5 failures |
| `auth.login.blocked` | Account locked | High | Yes |
| `auth.mfa.bypass_attempt` | MFA bypass attempt | Critical | Yes |
| `user.created` | User created | Info | No |
| `user.deleted` | User deleted | High | Yes |
| `user.suspended` | User suspended | High | Yes |
| `user.impersonated` | User impersonation | High | Yes |
| `role.elevated` | Privileges elevated | High | Yes |
| `permission.granted` | Permission granted | Medium | No |
| `permission.revoked` | Permission revoked | Medium | No |
| `apikey.created` | API key created | Medium | No |
| `apikey.revoked` | API key revoked | High | Yes |
| `session.hijack_attempt` | Session hijacking suspected | Critical | Yes |
| `data.export` | Bulk data export | High | Yes |
| `config.security_changed` | Security config changed | High | Yes |

### 4.4 Audit Log Integrity

**Tamper Protection:**

```sql
-- Audit log table has no UPDATE or DELETE permissions
REVOKE UPDATE, DELETE ON iam_audit_log FROM ALL;

-- Only insert allowed through service account
GRANT INSERT ON iam_audit_log TO iam_audit_writer;

-- Hash chain for tamper detection (optional)
ALTER TABLE iam_audit_log ADD COLUMN previous_hash VARCHAR(64);
ALTER TABLE iam_audit_log ADD COLUMN current_hash VARCHAR(64);

-- Trigger to compute hash chain
CREATE TRIGGER iam_audit_log_hash_chain
    BEFORE INSERT ON iam_audit_log
    FOR EACH ROW
    EXECUTE FUNCTION compute_audit_hash_chain();
```

**Log Forwarding:**

```yaml
audit:
  forwarding:
    enabled: true
    destinations:
      - type: siem
        target: splunk
        filter: "severity >= warning"
      - type: archive
        target: s3
        bucket: "los-audit-archive"
        encryption: true
      - type: realtime
        target: kafka
        topic: "los.audit.realtime"
```

### 4.5 Audit Search and Retrieval

**Search Capabilities:**

```sql
-- Full-text search on audit logs
CREATE INDEX idx_iam_audit_log_search ON iam_audit_log USING gin(
    to_tsvector('english',
        coalesce(event_type, '') || ' ' ||
        coalesce(actor_email, '') || ' ' ||
        coalesce(target_identifier, '') || ' ' ||
        coalesce(result_reason, '')
    )
);

-- Time-range queries optimized
CREATE INDEX idx_iam_audit_log_time_range ON iam_audit_log (tenant_id, occurred_at DESC);
```

---

## 5. Security Controls

### 5.1 Authentication Controls

| Control ID | Control | Implementation |
|------------|---------|----------------|
| AUTH-001 | Multi-factor authentication | Auth0 MFA, TOTP/WebAuthn |
| AUTH-002 | Password complexity | Auth0 password policy |
| AUTH-003 | Password history | Auth0 password history (12 passwords) |
| AUTH-004 | Account lockout | 5 failures = 5min lock, escalating |
| AUTH-005 | Session management | Token-based, configurable timeout |
| AUTH-006 | Credential storage | Auth0 managed, bcrypt hashing |
| AUTH-007 | Brute force protection | Rate limiting, CAPTCHA |

### 5.2 Authorization Controls

| Control ID | Control | Implementation |
|------------|---------|----------------|
| AUTHZ-001 | Role-based access control | RBAC with hierarchy |
| AUTHZ-002 | Least privilege | Default deny, explicit grants |
| AUTHZ-003 | Separation of duties | Role constraints, approval workflows |
| AUTHZ-004 | Time-based access | Effective dates on role assignments |
| AUTHZ-005 | Context-based access | IP restrictions, time restrictions |
| AUTHZ-006 | Privilege escalation prevention | Hierarchy enforcement |

### 5.3 Data Protection Controls

| Control ID | Control | Implementation |
|------------|---------|----------------|
| DATA-001 | Encryption at rest | TDE + column encryption |
| DATA-002 | Encryption in transit | TLS 1.2+ mandatory |
| DATA-003 | Data masking | PII masking in logs/exports |
| DATA-004 | Data retention | Configurable, compliance-based |
| DATA-005 | Secure deletion | Crypto-shredding for tenant delete |
| DATA-006 | Backup encryption | Encrypted backups with separate keys |

### 5.4 Network Security Controls

| Control ID | Control | Implementation |
|------------|---------|----------------|
| NET-001 | API gateway | Kong/AWS API Gateway |
| NET-002 | WAF protection | OWASP rule set |
| NET-003 | DDoS protection | CloudFlare/AWS Shield |
| NET-004 | Internal segmentation | Service mesh (Istio) |
| NET-005 | Private endpoints | VPC endpoints for AWS services |

### 5.5 Monitoring Controls

| Control ID | Control | Implementation |
|------------|---------|----------------|
| MON-001 | Security event monitoring | SIEM integration |
| MON-002 | Anomaly detection | ML-based behavior analysis |
| MON-003 | Real-time alerting | PagerDuty/Opsgenie |
| MON-004 | Log aggregation | ELK/Splunk |
| MON-005 | Metrics collection | Prometheus/Datadog |

---

## 6. SOC 2 Control Mappings

### 6.1 Trust Service Criteria Mapping

#### CC1: Control Environment

| TSC | Control | IAM Implementation |
|-----|---------|-------------------|
| CC1.1 | COSO principle 1 - Integrity and ethical values | Code of conduct policy, security training |
| CC1.2 | COSO principle 2 - Board oversight | Security governance documented |
| CC1.3 | COSO principle 3 - Authority and responsibility | Role definitions, RACI matrix |
| CC1.4 | COSO principle 4 - Competence | Security certifications, training records |
| CC1.5 | COSO principle 5 - Accountability | Audit logging, performance reviews |

#### CC2: Communication and Information

| TSC | Control | IAM Implementation |
|-----|---------|-------------------|
| CC2.1 | Internal communication | Security policies in wiki, Slack channels |
| CC2.2 | External communication | Customer security portal, status page |
| CC2.3 | Policies and procedures | Documented in Confluence, version controlled |

#### CC3: Risk Assessment

| TSC | Control | IAM Implementation |
|-----|---------|-------------------|
| CC3.1 | Risk identification | Threat modeling, vulnerability assessments |
| CC3.2 | Risk assessment | CVSS scoring, risk register |
| CC3.3 | Fraud risk | Access reviews, segregation of duties |
| CC3.4 | Change impact | Change management process |

#### CC4: Monitoring Activities

| TSC | Control | IAM Implementation |
|-----|---------|-------------------|
| CC4.1 | Ongoing monitoring | SIEM, security dashboards |
| CC4.2 | Deficiency evaluation | Incident response, post-mortems |

#### CC5: Control Activities

| TSC | Control | IAM Implementation |
|-----|---------|-------------------|
| CC5.1 | Control selection | Risk-based control selection |
| CC5.2 | Technology controls | Automated security controls |
| CC5.3 | Policy deployment | Infrastructure as code, GitOps |

#### CC6: Logical and Physical Access Controls

| TSC | Control | IAM Implementation | Evidence |
|-----|---------|-------------------|----------|
| CC6.1 | Logical access security | RBAC, MFA, SSO | Role definitions, Auth0 config |
| CC6.2 | Access provisioning | Invitation flow, JIT provisioning | User creation audit logs |
| CC6.3 | Access removal | Deactivation, session revocation | User deletion audit logs |
| CC6.4 | Access review | Quarterly access reviews | Review reports |
| CC6.5 | Physical access | N/A (cloud-hosted) | Cloud provider attestation |
| CC6.6 | Access changes | Role assignment workflow | Role change audit logs |
| CC6.7 | Transmission protection | TLS 1.2+ | TLS configuration |
| CC6.8 | Malicious software | N/A (cloud-hosted) | Cloud provider attestation |

#### CC7: System Operations

| TSC | Control | IAM Implementation | Evidence |
|-----|---------|-------------------|----------|
| CC7.1 | Infrastructure detection | Intrusion detection, WAF | Security event logs |
| CC7.2 | Security incident | Incident response plan | Incident tickets, post-mortems |
| CC7.3 | Event analysis | SIEM correlation | Alert configurations |
| CC7.4 | Incident response | PagerDuty runbooks | Incident response records |
| CC7.5 | Incident recovery | Disaster recovery plan | DR test results |

#### CC8: Change Management

| TSC | Control | IAM Implementation | Evidence |
|-----|---------|-------------------|----------|
| CC8.1 | Change management | GitHub PRs, CI/CD | Pull request history |

#### CC9: Risk Mitigation

| TSC | Control | IAM Implementation | Evidence |
|-----|---------|-------------------|----------|
| CC9.1 | Vendor management | Vendor security assessments | Assessment reports |
| CC9.2 | Business continuity | HA architecture, failover | Architecture diagrams |

### 6.2 Specific IAM Controls for SOC 2

| Control ID | Description | Implementation | Testing |
|------------|-------------|----------------|---------|
| IAM-SOC-001 | Unique user identification | UUID-based user IDs | Query for duplicate IDs |
| IAM-SOC-002 | Password requirements | Auth0 password policy | Policy configuration review |
| IAM-SOC-003 | MFA enforcement | Configurable MFA | Configuration review, test login |
| IAM-SOC-004 | Session timeout | 30min idle, 24hr absolute | Configuration review, test timeout |
| IAM-SOC-005 | Access provisioning | Invitation workflow | Sample invitation review |
| IAM-SOC-006 | Access revocation | Immediate session revocation | Test deactivation |
| IAM-SOC-007 | Privilege access review | Quarterly review process | Review meeting minutes |
| IAM-SOC-008 | Audit logging | Comprehensive audit trail | Log sample review |
| IAM-SOC-009 | Log retention | 7 year retention | Retention policy review |
| IAM-SOC-010 | Encryption at rest | TDE enabled | Database configuration |
| IAM-SOC-011 | Encryption in transit | TLS 1.2+ | Certificate and cipher review |
| IAM-SOC-012 | Key management | KMS/Vault | Key rotation logs |

### 6.3 Evidence Collection

**Automated Evidence Collection:**

```yaml
soc2_evidence:
  collection:
    - type: configuration
      source: auth0
      schedule: daily
      artifacts:
        - password_policy
        - mfa_settings
        - connections

    - type: access_reviews
      source: iam_database
      schedule: quarterly
      artifacts:
        - user_role_report
        - admin_user_list
        - api_key_inventory

    - type: audit_logs
      source: iam_audit_log
      schedule: continuous
      artifacts:
        - authentication_events
        - authorization_events
        - security_events

    - type: metrics
      source: prometheus
      schedule: monthly
      artifacts:
        - failed_login_rate
        - mfa_adoption_rate
        - session_duration_stats
```

---

## 7. Vulnerability Management

### 7.1 Security Testing Requirements

| Test Type | Frequency | Scope | Tooling |
|-----------|-----------|-------|---------|
| SAST | Every commit | All code | SonarQube, Semgrep |
| DAST | Weekly | API endpoints | OWASP ZAP, Burp Suite |
| Dependency scan | Daily | All dependencies | Snyk, Dependabot |
| Container scan | Every build | Docker images | Trivy, Clair |
| Penetration test | Annually | Full system | Third-party vendor |
| Red team exercise | Annually | Full system | Third-party vendor |

### 7.2 OWASP Top 10 Mitigations

| OWASP Risk | IAM Mitigation |
|------------|----------------|
| A01:2021 Broken Access Control | RBAC, RLS, permission checks on every request |
| A02:2021 Cryptographic Failures | TLS 1.2+, AES-256, proper key management |
| A03:2021 Injection | Parameterized queries, input validation |
| A04:2021 Insecure Design | Threat modeling, security reviews |
| A05:2021 Security Misconfiguration | Infrastructure as code, security baselines |
| A06:2021 Vulnerable Components | Dependency scanning, automated updates |
| A07:2021 Identification Failures | MFA, session management, Auth0 |
| A08:2021 Software Integrity Failures | Signed commits, verified dependencies |
| A09:2021 Logging Failures | Comprehensive audit logging |
| A10:2021 SSRF | URL validation, allowlists for external calls |

### 7.3 Security Headers

**Required HTTP Security Headers:**

```go
func SecurityHeadersMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Prevent clickjacking
        w.Header().Set("X-Frame-Options", "DENY")

        // XSS protection
        w.Header().Set("X-Content-Type-Options", "nosniff")
        w.Header().Set("X-XSS-Protection", "1; mode=block")

        // Content Security Policy
        w.Header().Set("Content-Security-Policy",
            "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'")

        // HSTS
        w.Header().Set("Strict-Transport-Security",
            "max-age=31536000; includeSubDomains; preload")

        // Referrer Policy
        w.Header().Set("Referrer-Policy", "strict-origin-when-cross-origin")

        // Permissions Policy
        w.Header().Set("Permissions-Policy",
            "geolocation=(), microphone=(), camera=()")

        next.ServeHTTP(w, r)
    })
}
```

---

## 8. Incident Response

### 8.1 Security Incident Classification

| Severity | Description | Response Time | Examples |
|----------|-------------|---------------|----------|
| Critical | Active breach, data exfiltration | 15 minutes | Account takeover, credential leak |
| High | Potential breach, significant vulnerability | 1 hour | Privilege escalation, auth bypass |
| Medium | Security weakness, limited impact | 4 hours | Excessive permissions, weak config |
| Low | Minor security issue | 24 hours | Missing header, minor misconfiguration |

### 8.2 IAM-Specific Incident Playbooks

**Playbook: Account Compromise**

```
1. Detection
   - Unusual login location
   - Multiple failed MFA attempts
   - Suspicious activity pattern

2. Containment
   - Immediately revoke all user sessions
   - Lock user account
   - Revoke all API keys for user
   - Notify user via secondary channel

3. Investigation
   - Review login history
   - Review audit logs for user
   - Identify compromised timeframe
   - Identify affected resources

4. Eradication
   - Force password reset
   - Re-enroll MFA
   - Review and revoke suspicious permissions

5. Recovery
   - Unlock account after verification
   - Monitor for recurrence

6. Lessons Learned
   - Document incident
   - Update detection rules
   - Improve controls if needed
```

**Playbook: Credential Leak**

```
1. Detection
   - External notification
   - Credential monitoring service alert
   - Unusual login patterns

2. Containment
   - Identify affected credentials
   - Force password reset for affected users
   - Revoke affected API keys
   - Rotate affected service credentials

3. Investigation
   - Determine leak source
   - Assess scope of exposure
   - Check for unauthorized access

4. Eradication
   - Remove leaked credentials from source
   - Update all affected secrets
   - Patch vulnerability if internal

5. Recovery
   - Verify new credentials working
   - Resume normal operations

6. Lessons Learned
   - Root cause analysis
   - Improve credential management
```

### 8.3 Communication Templates

**User Notification: Account Security Alert**

```
Subject: Security Alert: Action Required for Your LOS Account

Dear [User Name],

We detected unusual activity on your LOS account on [Date] at [Time] from [Location].

For your security, we have:
- Logged you out of all sessions
- Temporarily locked your account

To restore access:
1. Click here to verify your identity: [Link]
2. Reset your password
3. Review your recent activity

If you recognize this activity, no further action is needed after restoring access.

If you did not perform this activity:
1. Contact our security team immediately: security@los.example.com
2. Review any changes made to your account
3. Consider enabling additional security features

Your security is our priority.

LOS Security Team
```

---

## 9. Compliance Checklist

### 9.1 Pre-Deployment Security Checklist

- [ ] All authentication flows tested
- [ ] MFA enrollment and verification tested
- [ ] Session management tested (timeout, revocation)
- [ ] RBAC permissions verified
- [ ] RLS policies tested for tenant isolation
- [ ] API rate limiting configured and tested
- [ ] Security headers configured
- [ ] TLS configuration verified (SSL Labs A+ rating)
- [ ] Audit logging verified
- [ ] PII handling reviewed
- [ ] Encryption at rest verified
- [ ] Encryption in transit verified
- [ ] Secret management configured
- [ ] Security scanning passed (SAST, DAST, dependencies)
- [ ] Penetration test completed (if applicable)
- [ ] Incident response playbooks reviewed
- [ ] SOC 2 controls documented

### 9.2 Ongoing Security Checklist (Monthly)

- [ ] Review failed login reports
- [ ] Review privilege escalation events
- [ ] Review API key usage
- [ ] Review security alerts
- [ ] Update dependencies with security patches
- [ ] Review access for terminated employees
- [ ] Verify backup encryption
- [ ] Test incident response procedures

### 9.3 Quarterly Security Checklist

- [ ] Conduct access review
- [ ] Review role permissions
- [ ] Review API key inventory
- [ ] Penetration testing
- [ ] Security awareness training
- [ ] Review and update security policies
- [ ] SOC 2 evidence collection
