# Module 05: Underwriting Workstation - Security Specification

## Overview

This document defines the comprehensive security requirements for the Underwriting Workstation module, including decision audit requirements, separation of duties, exception authorization, fair lending compliance, access control, and audit logging.

---

## 1. Decision Audit Requirements

### 1.1 Complete Decision Trail

**SEC-AUDIT-001**: Every underwriting decision must maintain a complete, immutable audit trail.

#### Required Audit Elements

| Element | Description | Retention |
|---------|-------------|-----------|
| Decision ID | Unique identifier | Permanent |
| Loan ID | Associated loan | Permanent |
| Decision Type | approve/deny/suspend/etc. | Permanent |
| Decision Date/Time | Timestamp with timezone | Permanent |
| Decision Maker | User ID and name | Permanent |
| Decision Authority | Authority level used | Permanent |
| Decision Rationale | Summary text | Permanent |
| Supporting Factors | Compensating factors | Permanent |
| Risk Assessment | Risk score at decision | Permanent |
| AUS Reference | DU/LPA findings at decision | Permanent |
| Conditions Set | All conditions created | Permanent |
| Exceptions Used | Any exceptions applied | Permanent |
| System State | Loan data snapshot | 7 years |

### 1.2 Decision Data Integrity

**SEC-AUDIT-002**: Decision records must be protected from modification.

#### Integrity Controls

| Control | Implementation |
|---------|---------------|
| Immutability | Decision records are append-only |
| Hash Verification | SHA-256 hash of decision data |
| Timestamp Certification | RFC 3161 timestamp on decisions |
| Version Control | All changes create new versions |
| Deletion Prevention | Logical delete only, no physical deletion |

#### Hash Calculation

```sql
-- Decision hash includes all critical fields
CREATE OR REPLACE FUNCTION calculate_decision_hash(decision_id UUID)
RETURNS VARCHAR(64) AS $$
DECLARE
    hash_input TEXT;
    decision_record RECORD;
BEGIN
    SELECT
        id, loan_id, decision_type, decision_date, underwriter_id,
        approved_loan_amount, approved_interest_rate, decision_summary
    INTO decision_record
    FROM underwriting_decisions
    WHERE id = decision_id;

    hash_input := decision_record.id::TEXT ||
                  decision_record.loan_id::TEXT ||
                  decision_record.decision_type ||
                  decision_record.decision_date::TEXT ||
                  decision_record.underwriter_id::TEXT ||
                  COALESCE(decision_record.approved_loan_amount::TEXT, '') ||
                  COALESCE(decision_record.approved_interest_rate::TEXT, '') ||
                  decision_record.decision_summary;

    RETURN encode(digest(hash_input, 'sha256'), 'hex');
END;
$$ LANGUAGE plpgsql;
```

### 1.3 Decision Modification Controls

**SEC-AUDIT-003**: Decision modifications require special handling.

| Modification Type | Requirement |
|-------------------|-------------|
| Correction of Error | Supervisor approval required |
| Decision Reversal | Manager approval required |
| Status Update | Original decision preserved |
| Amendment | Creates new decision version |

#### Modification Audit

```json
{
  "modificationAudit": {
    "originalDecisionId": "uuid",
    "modifiedDecisionId": "uuid",
    "modificationType": "reversal",
    "modificationReason": "Documented reason",
    "modifiedBy": {
      "userId": "uuid",
      "role": "manager",
      "authorityLevel": "elevated"
    },
    "approvedBy": {
      "userId": "uuid",
      "role": "director"
    },
    "modificationTimestamp": "2025-01-15T16:30:00Z",
    "systemJustification": "Error in original income calculation"
  }
}
```

### 1.4 Regulatory Compliance Audits

**SEC-AUDIT-004**: Support for regulatory examination requirements.

| Requirement | Implementation |
|-------------|---------------|
| CFPB Examination | Complete decision history accessible |
| State Regulator Audit | Filtered views by jurisdiction |
| Investor Audit | Decision trail for sold loans |
| Internal QC | Random sampling capability |
| Fair Lending Review | Statistical analysis support |

---

## 2. Separation of Duties

### 2.1 Role Segregation Matrix

**SEC-SOD-001**: Critical functions must be segregated across roles.

| Function | Processor | Jr UW | UW | Sr UW | Supervisor | Manager |
|----------|-----------|-------|-----|-------|------------|---------|
| Enter loan data | Yes | No | No | No | No | No |
| Modify loan data | Yes | No | No | No | No | No |
| Make decision | No | Yes | Yes | Yes | Yes | Yes |
| Clear conditions | Limited | Yes | Yes | Yes | Yes | Yes |
| Waive conditions | No | No | No | Limited | Yes | Yes |
| Approve exceptions | No | No | No | Limited | Yes | Yes |
| Override decisions | No | No | No | No | Yes | Yes |
| Modify authority | No | No | No | No | No | Yes |
| Audit decisions | No | No | No | No | Yes | Yes |

### 2.2 Conflict of Interest Rules

**SEC-SOD-002**: Prevent conflicts of interest in underwriting.

#### Prohibited Actions

| Scenario | Rule |
|----------|------|
| Self-originated loans | Cannot underwrite own-originated loans |
| Related party loans | Cannot underwrite family member loans |
| Loan officer relationship | Cannot underwrite if direct report |
| Financial interest | Cannot underwrite if personal interest |
| Prior involvement | Cannot be sole decision-maker if previously involved |

#### Conflict Detection

```json
{
  "conflictCheck": {
    "underwriterId": "uuid",
    "loanId": "uuid",
    "checksPerformed": [
      {
        "checkType": "loan_officer_relationship",
        "result": "pass",
        "details": "No reporting relationship"
      },
      {
        "checkType": "related_party",
        "result": "pass",
        "details": "No family relationship detected"
      },
      {
        "checkType": "geographic_proximity",
        "result": "warning",
        "details": "Property within 5 miles of underwriter address"
      }
    ],
    "overallResult": "pass_with_warnings",
    "requiresReview": false
  }
}
```

### 2.3 Two-Person Rules

**SEC-SOD-003**: Certain actions require two-person authorization.

| Action | First Person | Second Person |
|--------|--------------|---------------|
| Exception > $50K variance | Requesting Underwriter | Supervisor+ |
| Denial decision | Underwriter | Second reviewer |
| Override AUS recommendation | Underwriter | Senior Underwriter+ |
| Waive critical condition | Underwriter | Supervisor |
| Decision reversal | Supervisor | Manager |
| Authority level change | Manager | Director |

### 2.4 Chinese Wall Enforcement

**SEC-SOD-004**: Information barriers between functions.

| Barrier | Enforcement |
|---------|-------------|
| Production vs. QC | QC cannot access active loans until post-close |
| Origination vs. UW | UW cannot see commission/compensation data |
| Pricing vs. UW | UW cannot modify pricing decisions |
| Servicing vs. UW | UW cannot access servicing collection info |

---

## 3. Exception Approval Authorization

### 3.1 Exception Authority Matrix

**SEC-EXCEPT-001**: Exception approval requires specific authority.

#### Authority Requirements by Exception Type

| Exception Type | Sr UW | Supervisor | Manager | Director | Committee |
|----------------|-------|------------|---------|----------|-----------|
| DTI 1-2% over | Yes | Yes | Yes | Yes | Yes |
| DTI 3-5% over | No | Yes | Yes | Yes | Yes |
| DTI >5% over | No | No | Yes | Yes | Yes |
| DTI >10% over | No | No | No | Yes | Yes |
| LTV 1% over | Yes | Yes | Yes | Yes | Yes |
| LTV 2-3% over | No | Yes | Yes | Yes | Yes |
| LTV >3% over | No | No | Yes | Yes | Yes |
| Credit 10-20 pts below | Yes | Yes | Yes | Yes | Yes |
| Credit 21-40 pts below | No | Yes | Yes | Yes | Yes |
| Credit >40 pts below | No | No | No | Yes | Yes |
| Policy exception | No | No | Yes | Yes | Yes |
| Compliance exception | No | No | No | No | Yes |

### 3.2 Authority Validation

**SEC-EXCEPT-002**: System must validate authority before allowing approval.

```sql
CREATE OR REPLACE FUNCTION validate_exception_authority(
    p_user_id UUID,
    p_exception_id UUID
) RETURNS BOOLEAN AS $$
DECLARE
    v_user_authority RECORD;
    v_exception RECORD;
    v_required_level VARCHAR(50);
BEGIN
    -- Get user authority
    SELECT * INTO v_user_authority
    FROM underwriter_authority
    WHERE user_id = p_user_id AND is_active = true;

    -- Get exception details
    SELECT * INTO v_exception
    FROM exceptions WHERE id = p_exception_id;

    -- Check if user has required authority level
    RETURN v_user_authority.authority_level >= v_exception.required_approval_level;
END;
$$ LANGUAGE plpgsql;
```

### 3.3 Exception Audit Trail

**SEC-EXCEPT-003**: Complete audit trail for all exceptions.

```json
{
  "exceptionAudit": {
    "exceptionId": "uuid",
    "loanId": "uuid",
    "exceptionType": "dti_exceed",
    "requestedVariance": "5%",
    "workflow": [
      {
        "action": "requested",
        "timestamp": "2025-01-14T10:00:00Z",
        "userId": "uuid",
        "role": "underwriter",
        "authorityLevel": "underwriter"
      },
      {
        "action": "reviewed",
        "timestamp": "2025-01-14T14:00:00Z",
        "userId": "uuid",
        "role": "supervisor",
        "authorityLevel": "supervisor",
        "decision": "approved",
        "comments": "Strong compensating factors documented"
      }
    ],
    "finalDecision": "approved",
    "approverAuthority": "supervisor",
    "authorityValidated": true,
    "integrityHash": "sha256:abc123..."
  }
}
```

### 3.4 Delegation Controls

**SEC-EXCEPT-004**: Temporary delegation of authority must be controlled.

| Delegation Rule | Requirement |
|-----------------|-------------|
| Maximum delegation | One level up |
| Duration limit | 30 calendar days |
| Approval required | Manager approval for delegation |
| Audit required | All delegated decisions flagged |
| Revocation | Immediate upon delegate return |

---

## 4. Fair Lending Compliance

### 4.1 ECOA Compliance

**SEC-FAIR-001**: Ensure Equal Credit Opportunity Act compliance.

#### Protected Classes Monitoring

| Protected Class | Monitoring Approach |
|-----------------|---------------------|
| Race/Ethnicity | Statistical analysis of decision rates |
| National Origin | Geocoding and surname analysis |
| Sex/Gender | Decision pattern analysis |
| Age | Age-band comparison |
| Marital Status | Rate comparison by status |
| Religion | Monitoring for indirect discrimination |
| Receipt of Public Assistance | Income source analysis |

### 4.2 Decision Consistency Requirements

**SEC-FAIR-002**: Ensure consistent application of underwriting standards.

#### Consistency Checks

```json
{
  "consistencyAnalysis": {
    "decisionId": "uuid",
    "comparableLoans": {
      "sampleSize": 100,
      "timeframe": "90_days",
      "criteria": "similar_credit_profile"
    },
    "comparisonResults": {
      "approvalRate": {
        "subjectDecision": "deny",
        "comparableApprovalRate": 0.85,
        "variance": "significant"
      },
      "conditionCount": {
        "subjectCount": 12,
        "comparableAverage": 6,
        "variance": "elevated"
      }
    },
    "flags": [
      {
        "flag": "approval_rate_variance",
        "severity": "warning",
        "recommendation": "Review denial rationale for consistency"
      }
    ],
    "requiresReview": true
  }
}
```

### 4.3 Denial Reason Documentation

**SEC-FAIR-003**: All denials must have documented, compliant reasons.

#### Approved Denial Reason Codes

| Code | Reason | ECOA Compliant |
|------|--------|----------------|
| D001 | Credit history insufficient | Yes |
| D002 | Debt-to-income ratio too high | Yes |
| D003 | Collateral insufficient | Yes |
| D004 | Employment history insufficient | Yes |
| D005 | Income insufficient | Yes |
| D006 | Assets insufficient for down payment | Yes |
| D007 | Incomplete application | Yes |
| D008 | Unable to verify information | Yes |
| D009 | Property does not meet requirements | Yes |
| D010 | Bankruptcy too recent | Yes |
| D011 | Foreclosure too recent | Yes |
| D012 | Delinquent credit obligations | Yes |

#### Prohibited Denial Reasons

| Prohibited Factor | Risk |
|-------------------|------|
| Age (unless qualifying for specific program) | ECOA violation |
| Marital status | ECOA violation |
| Race, color, national origin | ECOA violation |
| Religion | ECOA violation |
| Sex/Gender | ECOA violation |
| Receipt of public assistance | ECOA violation |
| Neighborhood demographics | Fair Housing violation |
| Plans to have children | ECOA violation |

### 4.4 Statistical Monitoring

**SEC-FAIR-004**: Regular statistical analysis for disparate impact.

```sql
-- Fair lending statistical analysis view
CREATE VIEW vw_fair_lending_analysis AS
SELECT
    DATE_TRUNC('month', decision_date) as period,
    property_census_tract,
    decision_type,
    COUNT(*) as decision_count,
    AVG(CASE WHEN decision_type = 'approve' THEN 1 ELSE 0 END) as approval_rate,
    AVG(loan_amount) as avg_loan_amount,
    AVG(interest_rate) as avg_rate
FROM underwriting_decisions ud
JOIN loans l ON ud.loan_id = l.id
WHERE decision_date >= CURRENT_DATE - INTERVAL '12 months'
GROUP BY
    DATE_TRUNC('month', decision_date),
    property_census_tract,
    decision_type;
```

### 4.5 Adverse Action Compliance

**SEC-FAIR-005**: Ensure timely and compliant adverse action notices.

| Requirement | Implementation |
|-------------|---------------|
| Timing | Within 30 days of application |
| Content | Specific reasons for denial |
| ECOA Statement | Standard disclosure included |
| Delivery | Mailed or electronic per preference |
| Documentation | Retain copy with loan file |

---

## 5. Access Control by Role

### 5.1 Role Definitions

**SEC-ACCESS-001**: Defined roles with specific permissions.

#### Underwriting Module Roles

| Role | Description | Permission Level |
|------|-------------|------------------|
| `uw_viewer` | View-only access | Read |
| `uw_processor` | Basic processing | Read + Limited Write |
| `uw_jr_underwriter` | Junior underwriting | Standard UW |
| `uw_underwriter` | Full underwriting | Full UW |
| `uw_sr_underwriter` | Senior underwriting | Extended UW |
| `uw_supervisor` | Team supervision | Supervisor |
| `uw_manager` | Management | Management |
| `uw_director` | Executive | Executive |
| `uw_admin` | System administration | Admin |
| `uw_compliance` | Compliance review | Compliance |
| `uw_qc` | Quality control | QC |

### 5.2 Permission Matrix

**SEC-ACCESS-002**: Granular permissions by function.

| Permission | Viewer | Processor | Jr UW | UW | Sr UW | Super | Mgr |
|------------|--------|-----------|-------|-----|-------|-------|-----|
| View queue | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| View loan | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| View decision | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Create decision | No | No | Yes | Yes | Yes | Yes | Yes |
| Create denial | No | No | No | Yes | Yes | Yes | Yes |
| Modify decision | No | No | No | No | No | Yes | Yes |
| View conditions | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Create conditions | No | No | Yes | Yes | Yes | Yes | Yes |
| Clear conditions | No | Limited | Yes | Yes | Yes | Yes | Yes |
| Waive conditions | No | No | No | No | Limited | Yes | Yes |
| View exceptions | Yes | No | Yes | Yes | Yes | Yes | Yes |
| Create exceptions | No | No | Yes | Yes | Yes | Yes | Yes |
| Approve exceptions | No | No | No | No | Limited | Yes | Yes |
| View AI recommendations | No | No | Yes | Yes | Yes | Yes | Yes |
| Override AI | No | No | No | Yes | Yes | Yes | Yes |
| View audit logs | No | No | No | No | Yes | Yes | Yes |
| Run reports | No | No | No | Yes | Yes | Yes | Yes |
| Manage users | No | No | No | No | No | No | Yes |
| Configure rules | No | No | No | No | No | No | Yes |

### 5.3 Data Visibility Rules

**SEC-ACCESS-003**: Control data visibility based on role and need.

| Data Element | Processor | UW | Sr UW | Super | Compliance |
|--------------|-----------|-----|-------|-------|------------|
| Borrower PII | Masked | Full | Full | Full | Full |
| SSN | Last 4 | Last 4 | Full | Full | Full |
| Bank accounts | Masked | Masked | Full | Full | Full |
| Credit report | Summary | Full | Full | Full | Full |
| Income details | Summary | Full | Full | Full | Full |
| Decision rationale | No | Own | All | All | All |
| Exception details | No | Own | All | All | All |
| AI confidence | No | Yes | Yes | Yes | Yes |
| Audit logs | No | No | Own | All | All |
| Fair lending data | No | No | No | Limited | Full |

### 5.4 Geographic/Branch Restrictions

**SEC-ACCESS-004**: Restrict access by geography or branch.

```json
{
  "accessRestriction": {
    "userId": "uuid",
    "restrictionType": "branch",
    "allowedBranches": ["BR001", "BR002", "BR003"],
    "allowedStates": ["CA", "AZ", "NV"],
    "restrictedLoanTypes": [],
    "effectiveDate": "2025-01-01",
    "expirationDate": null
  }
}
```

### 5.5 Temporary Access Elevation

**SEC-ACCESS-005**: Controlled temporary access elevation.

| Control | Requirement |
|---------|-------------|
| Justification | Documented business reason |
| Approval | Manager approval required |
| Duration | Maximum 24 hours |
| Audit | All actions logged |
| Notification | Alert on elevation and actions |
| Auto-revoke | Automatic at expiration |

---

## 6. Audit Logging

### 6.1 Audit Log Requirements

**SEC-LOG-001**: Comprehensive audit logging for all activities.

#### Logged Events

| Event Category | Events Logged |
|----------------|---------------|
| Authentication | Login, logout, failed attempts |
| Authorization | Permission checks, denials |
| Data Access | View, download, export |
| Data Modification | Create, update, delete |
| Decision Actions | All decision-related activities |
| Condition Actions | Create, clear, waive |
| Exception Actions | Request, approve, deny |
| Queue Actions | Assign, reassign, escalate |
| System Actions | Config changes, bulk operations |

### 6.2 Audit Log Schema

```sql
CREATE TABLE underwriting_audit_logs (
    -- Primary Key
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Event Identification
    event_id                VARCHAR(50) NOT NULL,
    event_type              VARCHAR(100) NOT NULL,
    event_category          VARCHAR(50) NOT NULL,
    event_severity          VARCHAR(20) NOT NULL DEFAULT 'info',

    -- Actor Information
    user_id                 UUID,
    user_name               VARCHAR(255),
    user_role               VARCHAR(50),
    user_ip_address         INET,
    user_session_id         VARCHAR(100),
    user_device_info        JSONB,

    -- Target Information
    resource_type           VARCHAR(50),
    resource_id             UUID,
    loan_id                 UUID,
    loan_number             VARCHAR(50),

    -- Event Details
    action                  VARCHAR(100) NOT NULL,
    action_details          JSONB,
    previous_state          JSONB,
    new_state               JSONB,

    -- Request Context
    request_id              VARCHAR(100),
    api_endpoint            VARCHAR(255),
    http_method             VARCHAR(10),
    request_parameters      JSONB,
    response_status         INTEGER,

    -- Outcome
    outcome                 VARCHAR(20) NOT NULL,
    outcome_reason          TEXT,
    error_code              VARCHAR(50),
    error_message           TEXT,

    -- Timestamps
    event_timestamp         TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    server_timestamp        TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    -- Integrity
    checksum                VARCHAR(64),

    -- Indexes will be created separately
    CONSTRAINT chk_outcome CHECK (outcome IN ('success', 'failure', 'partial', 'denied'))
);

-- Indexes for common queries
CREATE INDEX idx_audit_timestamp ON underwriting_audit_logs(event_timestamp);
CREATE INDEX idx_audit_user ON underwriting_audit_logs(user_id, event_timestamp);
CREATE INDEX idx_audit_loan ON underwriting_audit_logs(loan_id, event_timestamp);
CREATE INDEX idx_audit_type ON underwriting_audit_logs(event_type, event_timestamp);
CREATE INDEX idx_audit_category ON underwriting_audit_logs(event_category, event_timestamp);
CREATE INDEX idx_audit_severity ON underwriting_audit_logs(event_severity)
    WHERE event_severity IN ('warning', 'error', 'critical');
```

### 6.3 Log Entry Examples

#### Decision Created Log

```json
{
  "eventId": "EVT-2025011512300001",
  "eventType": "decision.created",
  "eventCategory": "decision",
  "eventSeverity": "info",
  "actor": {
    "userId": "uuid",
    "userName": "jane.underwriter@company.com",
    "userRole": "uw_sr_underwriter",
    "ipAddress": "192.168.1.100",
    "sessionId": "sess_abc123"
  },
  "target": {
    "resourceType": "decision",
    "resourceId": "uuid",
    "loanId": "uuid",
    "loanNumber": "2025-001234"
  },
  "action": "create",
  "actionDetails": {
    "decisionType": "conditional_approve",
    "approvedAmount": 450000.00,
    "conditionsCount": 8,
    "exceptionsUsed": 1,
    "authorityLevel": "standard"
  },
  "outcome": "success",
  "eventTimestamp": "2025-01-15T12:30:00Z",
  "checksum": "sha256:abc123..."
}
```

#### Unauthorized Access Attempt Log

```json
{
  "eventId": "EVT-2025011513450001",
  "eventType": "authorization.denied",
  "eventCategory": "security",
  "eventSeverity": "warning",
  "actor": {
    "userId": "uuid",
    "userName": "john.processor@company.com",
    "userRole": "uw_processor",
    "ipAddress": "192.168.1.150",
    "sessionId": "sess_xyz789"
  },
  "target": {
    "resourceType": "exception",
    "resourceId": "uuid",
    "loanId": "uuid"
  },
  "action": "approve",
  "actionDetails": {
    "attemptedOperation": "exception_approval",
    "requiredRole": "uw_supervisor",
    "userRole": "uw_processor"
  },
  "outcome": "denied",
  "outcomeReason": "Insufficient role privileges",
  "eventTimestamp": "2025-01-15T13:45:00Z",
  "checksum": "sha256:def456..."
}
```

### 6.4 Log Retention and Protection

**SEC-LOG-002**: Audit log protection requirements.

| Requirement | Implementation |
|-------------|---------------|
| Retention | 7 years minimum |
| Immutability | Append-only, no modification |
| Encryption | Encrypted at rest |
| Backup | Daily backup to separate system |
| Access | Read-only for auditors |
| Integrity | Hash chain for tamper detection |
| Archival | Annual archive to cold storage |

### 6.5 Log Monitoring and Alerting

**SEC-LOG-003**: Real-time monitoring of security events.

#### Alert Triggers

| Trigger | Severity | Action |
|---------|----------|--------|
| Multiple failed logins | High | Lock account, notify security |
| Unauthorized access attempt | Medium | Notify supervisor |
| Bulk data export | Medium | Notify compliance |
| Off-hours access | Low | Log for review |
| Decision modification | Medium | Notify manager |
| Exception approval outside authority | High | Block and escalate |
| Unusual decision pattern | Medium | Flag for review |

### 6.6 Compliance Reporting

**SEC-LOG-004**: Support compliance reporting requirements.

| Report | Frequency | Audience |
|--------|-----------|----------|
| Access Summary | Weekly | Management |
| Decision Audit | Monthly | Compliance |
| Exception Summary | Monthly | Management |
| Fair Lending Analysis | Quarterly | Compliance |
| Security Incidents | As needed | Security team |
| Regulator Examination | On demand | Regulators |

---

## 7. Data Protection

### 7.1 Data Classification

**SEC-DATA-001**: Data classification for underwriting data.

| Classification | Examples | Protection |
|----------------|----------|------------|
| Public | Product guidelines | None |
| Internal | Process documentation | Employee access |
| Confidential | Loan details, conditions | Role-based access |
| Restricted | SSN, financial data | Encrypted, limited access |
| Highly Restricted | Credit reports | Encrypted, audit logged |

### 7.2 Encryption Requirements

**SEC-DATA-002**: Encryption standards.

| Data State | Encryption |
|------------|------------|
| At Rest | AES-256 |
| In Transit | TLS 1.3 |
| In Database | Column-level for PII |
| In Logs | Masked/tokenized |
| In Backups | Encrypted backup |

### 7.3 Data Masking

**SEC-DATA-003**: PII masking rules.

```json
{
  "maskingRules": {
    "ssn": {
      "display": "***-**-1234",
      "log": "XXX-XX-1234",
      "export": "REDACTED"
    },
    "bankAccount": {
      "display": "****1234",
      "log": "XXXX1234",
      "export": "REDACTED"
    },
    "creditScore": {
      "display": "720",
      "log": "720",
      "export": "720"
    },
    "income": {
      "display": "$8,500",
      "log": "8500",
      "export": "$8,500"
    }
  }
}
```

---

## 8. Incident Response

### 8.1 Security Incident Classification

**SEC-INCIDENT-001**: Incident severity levels.

| Level | Description | Response Time |
|-------|-------------|---------------|
| Critical | Data breach, system compromise | Immediate |
| High | Unauthorized access, policy violation | < 1 hour |
| Medium | Suspicious activity, failed attacks | < 4 hours |
| Low | Policy reminder, minor issue | < 24 hours |

### 8.2 Incident Response Procedures

**SEC-INCIDENT-002**: Response workflow.

1. **Detection**: Automated monitoring or user report
2. **Assessment**: Determine severity and scope
3. **Containment**: Limit damage and access
4. **Notification**: Alert appropriate parties
5. **Investigation**: Determine root cause
6. **Remediation**: Fix vulnerability
7. **Recovery**: Restore normal operations
8. **Documentation**: Complete incident report
9. **Review**: Post-incident analysis

### 8.3 Breach Notification

**SEC-INCIDENT-003**: Breach notification requirements.

| Requirement | Timeline | Audience |
|-------------|----------|----------|
| Internal notification | Immediate | Security team, management |
| Regulatory notification | Within 72 hours | State regulators, CFPB |
| Customer notification | Within 30 days | Affected customers |
| Documentation | Ongoing | Internal records |

---

## 9. Compliance Certifications

### 9.1 Required Certifications

| Certification | Scope | Review Frequency |
|---------------|-------|------------------|
| SOC 2 Type II | Security controls | Annual |
| GLBA | Data protection | Annual |
| FCRA | Credit reporting | Annual |
| ECOA | Fair lending | Annual |
| State licensing | State requirements | Per state schedule |

### 9.2 Audit Schedule

| Audit Type | Frequency | Scope |
|------------|-----------|-------|
| Internal security audit | Quarterly | All controls |
| External penetration test | Annual | Application and network |
| Compliance audit | Annual | Regulatory requirements |
| Fair lending analysis | Quarterly | Decision patterns |
| QC audit | Monthly | Decision quality |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
