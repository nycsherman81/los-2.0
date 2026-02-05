# Module 11: Reporting & Analytics - Security Specification

## Overview

This document defines the comprehensive security requirements for the Reporting & Analytics module, including access control, data masking, export security, and audit logging mechanisms.

---

## Table of Contents

1. [Report Access Control](#1-report-access-control)
2. [Data Masking in Reports](#2-data-masking-in-reports)
3. [Export Security](#3-export-security)
4. [Audit Logging](#4-audit-logging)
5. [Encryption Requirements](#5-encryption-requirements)
6. [Compliance Controls](#6-compliance-controls)

---

## 1. Report Access Control

### 1.1 Access Control Model

The Reporting module implements a multi-layered access control model combining Role-Based Access Control (RBAC) and Attribute-Based Access Control (ABAC).

```
┌─────────────────────────────────────────────────────────────────┐
│                     Access Control Layers                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Layer 1: Authentication                                         │
│  ├── OAuth 2.0 / OpenID Connect                                 │
│  └── Multi-Factor Authentication (required for sensitive reports)│
│                                                                  │
│  Layer 2: Role-Based Permissions                                 │
│  ├── Report Category Access                                     │
│  ├── Dashboard Access                                           │
│  └── Export Permissions                                         │
│                                                                  │
│  Layer 3: Attribute-Based Filters                               │
│  ├── Organization Scope                                         │
│  ├── Branch Access                                              │
│  └── Data Classification Level                                  │
│                                                                  │
│  Layer 4: Row-Level Security                                    │
│  ├── User-specific data filtering                               │
│  └── Dynamic query modification                                 │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

### 1.2 Permission Definitions

#### Report Permissions

| Permission | Code | Description |
|------------|------|-------------|
| View Reports | `reporting.reports.view` | View report definitions and execute |
| Create Reports | `reporting.reports.create` | Create custom reports |
| Edit Reports | `reporting.reports.edit` | Modify report definitions |
| Delete Reports | `reporting.reports.delete` | Delete report definitions |
| Schedule Reports | `reporting.reports.schedule` | Create and manage schedules |
| Export Reports | `reporting.reports.export` | Export report data |
| Share Reports | `reporting.reports.share` | Share reports with others |

#### Dashboard Permissions

| Permission | Code | Description |
|------------|------|-------------|
| View Dashboards | `reporting.dashboards.view` | View dashboard content |
| Create Dashboards | `reporting.dashboards.create` | Create custom dashboards |
| Edit Dashboards | `reporting.dashboards.edit` | Modify dashboard configurations |
| Delete Dashboards | `reporting.dashboards.delete` | Delete dashboards |
| Share Dashboards | `reporting.dashboards.share` | Share dashboards |

#### KPI & Analytics Permissions

| Permission | Code | Description |
|------------|------|-------------|
| View KPIs | `reporting.kpis.view` | View KPI values and trends |
| Manage KPIs | `reporting.kpis.manage` | Create/edit KPI definitions |
| View SLA Data | `reporting.sla.view` | View SLA tracking data |
| Manage SLAs | `reporting.sla.manage` | Configure SLA definitions |

#### Export Permissions

| Permission | Code | Description |
|------------|------|-------------|
| Execute Exports | `reporting.exports.execute` | Run data exports |
| Schedule Exports | `reporting.exports.schedule` | Schedule automated exports |
| Regulatory Exports | `reporting.exports.regulatory` | Access regulatory exports |
| Configure Exports | `reporting.exports.configure` | Create/modify export definitions |

---

### 1.3 Role-Based Access Matrix

| Role | Pipeline Reports | Production Reports | Compliance Reports | Regulatory Exports | Custom Reports |
|------|------------------|-------------------|-------------------|-------------------|----------------|
| Loan Officer | View (Own) | View (Own) | None | None | Create/View |
| Processor | View (Assigned) | View (Team) | None | None | Create/View |
| Underwriter | View (All) | View (Branch) | View (Limited) | None | Create/View |
| Branch Manager | View (Branch) | View (Branch) | View (Branch) | None | Full |
| Regional Manager | View (Region) | View (Region) | View (Region) | None | Full |
| Compliance Officer | View (All) | View (All) | Full | Full | Full |
| Executive | View (All) | View (All) | View (All) | View | Full |
| Administrator | Full | Full | Full | Full | Full |

---

### 1.4 Report Category Access Control

```yaml
report_categories:
  PIPELINE:
    description: "Pipeline status and tracking reports"
    default_access_level: "STANDARD"
    required_permissions:
      - "reporting.reports.view"
    data_scope: "ORGANIZATIONAL_HIERARCHY"

  PRODUCTION:
    description: "Funded loan production reports"
    default_access_level: "STANDARD"
    required_permissions:
      - "reporting.reports.view"
    data_scope: "ORGANIZATIONAL_HIERARCHY"

  COMPLIANCE:
    description: "Compliance and regulatory tracking"
    default_access_level: "RESTRICTED"
    required_permissions:
      - "reporting.reports.view"
      - "reporting.compliance.view"
    data_scope: "ORGANIZATIONAL_HIERARCHY"
    additional_requirements:
      - "COMPLIANCE_ROLE"

  REGULATORY:
    description: "HMDA, CRA, and regulatory submission reports"
    default_access_level: "CONFIDENTIAL"
    required_permissions:
      - "reporting.exports.regulatory"
    data_scope: "ORGANIZATION"
    additional_requirements:
      - "COMPLIANCE_OFFICER_ROLE"
      - "MFA_REQUIRED"

  FINANCIAL:
    description: "Revenue, compensation, and financial reports"
    default_access_level: "CONFIDENTIAL"
    required_permissions:
      - "reporting.financial.view"
    data_scope: "EXPLICIT_GRANT"
    additional_requirements:
      - "FINANCE_ROLE"
      - "MFA_REQUIRED"

  EXECUTIVE:
    description: "Strategic and executive-level reports"
    default_access_level: "EXECUTIVE"
    required_permissions:
      - "reporting.executive.view"
    data_scope: "ORGANIZATION"
    additional_requirements:
      - "EXECUTIVE_ROLE"
```

---

### 1.5 Row-Level Security Implementation

#### Organization Hierarchy Filter

```sql
-- Row-Level Security Policy for Loans
CREATE POLICY loan_rls_policy ON loans
    USING (
        -- User can see loan if:
        -- 1. User is assigned to the loan
        organization_id IN (
            SELECT organization_id
            FROM user_organization_access
            WHERE user_id = current_user_id()
        )
        AND (
            -- Branch-level access
            branch_id IN (
                SELECT branch_id
                FROM user_branch_access
                WHERE user_id = current_user_id()
            )
            -- OR user has org-wide access
            OR EXISTS (
                SELECT 1 FROM user_permissions
                WHERE user_id = current_user_id()
                AND permission_code = 'reporting.org_wide_access'
            )
        )
    );
```

#### Dynamic Query Modification Service

```typescript
// Row-Level Security Service
interface RLSContext {
  userId: string;
  organizationId: string;
  branchIds: string[];
  roleIds: string[];
  permissions: string[];
}

class RowLevelSecurityService {
  async applySecurityFilters(
    query: QueryBuilder,
    context: RLSContext,
    reportDefinition: ReportDefinition
  ): Promise<QueryBuilder> {
    // Get user's data scope
    const dataScope = await this.getDataScope(context, reportDefinition);

    switch (dataScope) {
      case 'SELF':
        // User sees only their own loans
        query.where('loan_officer_id', '=', context.userId)
          .orWhere('processor_id', '=', context.userId)
          .orWhere('underwriter_id', '=', context.userId);
        break;

      case 'TEAM':
        // User sees their team's loans
        const teamUserIds = await this.getTeamMembers(context.userId);
        query.whereIn('loan_officer_id', teamUserIds);
        break;

      case 'BRANCH':
        // User sees all loans in their branches
        query.whereIn('branch_id', context.branchIds);
        break;

      case 'ORGANIZATION':
        // User sees all loans in their organization
        query.where('organization_id', '=', context.organizationId);
        break;

      case 'ALL':
        // No additional filters (admin/superuser)
        break;
    }

    // Apply additional attribute-based filters
    if (reportDefinition.additionalSecurityFilters) {
      query = this.applyAttributeFilters(
        query,
        context,
        reportDefinition.additionalSecurityFilters
      );
    }

    return query;
  }

  private async getDataScope(
    context: RLSContext,
    report: ReportDefinition
  ): Promise<DataScope> {
    // Check report-specific overrides first
    const reportScope = report.organization_scope;

    // Apply most restrictive scope
    const userMaxScope = await this.getUserMaxScope(context);

    return this.getMostRestrictive(reportScope, userMaxScope);
  }
}
```

---

### 1.6 Access Validation Workflow

```
┌─────────────────┐
│  User Request   │
│  (Report/Dash)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Authenticate   │──── Invalid ────▶ 401 Unauthorized
└────────┬────────┘
         │ Valid
         ▼
┌─────────────────┐
│ Check Base      │──── Denied ─────▶ 403 Forbidden
│ Permissions     │
└────────┬────────┘
         │ Granted
         ▼
┌─────────────────┐
│ Check Report    │──── Denied ─────▶ 403 Forbidden
│ Category Access │
└────────┬────────┘
         │ Granted
         ▼
┌─────────────────┐
│ Check MFA       │──── Required ───▶ MFA Challenge
│ Requirement     │
└────────┬────────┘
         │ Passed
         ▼
┌─────────────────┐
│ Apply Row-Level │
│ Security        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Apply Data      │
│ Masking         │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Return Data    │
└─────────────────┘
```

---

## 2. Data Masking in Reports

### 2.1 Masking Classifications

| Classification | Description | Example Fields |
|---------------|-------------|----------------|
| PII_HIGH | Highly sensitive personal identifiers | SSN, Tax ID, Account Numbers |
| PII_MEDIUM | Personally identifiable information | Full Name, Address, Phone |
| PII_LOW | Less sensitive personal data | Email (partial), City/State |
| FINANCIAL | Financial data | Income, Assets, Loan Amount |
| PROTECTED | Regulatory protected data | Race, Ethnicity, Gender |

---

### 2.2 Masking Rules by Role

| Field Type | Loan Officer | Processor | Underwriter | Compliance | Admin |
|------------|--------------|-----------|-------------|------------|-------|
| SSN | Last 4 only | Last 4 only | Full (view) | Full | Full |
| Full Name | Full | Full | Full | Full | Full |
| Address | City/State | Full | Full | Full | Full |
| Phone | Masked | Full | Full | Full | Full |
| Income | Range | Full | Full | Full | Full |
| Credit Score | Range | Full | Full | Full | Full |
| Bank Account | Masked | Last 4 | Last 4 | Full | Full |
| Race/Ethnicity | Hidden | Hidden | Hidden | Full | Hidden |

---

### 2.3 Masking Implementation

#### Masking Configuration

```yaml
data_masking:
  rules:
    - field_pattern: "ssn"
      classification: "PII_HIGH"
      masking_type: "PARTIAL"
      config:
        visible_chars: 4
        position: "END"
        mask_char: "X"
        format: "XXX-XX-{visible}"

    - field_pattern: "phone_number"
      classification: "PII_MEDIUM"
      masking_type: "PARTIAL"
      config:
        visible_chars: 4
        position: "END"
        mask_char: "*"
        format: "(***) ***-{visible}"

    - field_pattern: "email"
      classification: "PII_MEDIUM"
      masking_type: "EMAIL"
      config:
        visible_local_chars: 2
        mask_domain: false
        format: "{visible}***@{domain}"

    - field_pattern: "bank_account_number"
      classification: "PII_HIGH"
      masking_type: "PARTIAL"
      config:
        visible_chars: 4
        position: "END"
        mask_char: "*"

    - field_pattern: "income|salary|annual_income"
      classification: "FINANCIAL"
      masking_type: "RANGE"
      config:
        ranges:
          - min: 0
            max: 50000
            display: "Under $50K"
          - min: 50000
            max: 100000
            display: "$50K-$100K"
          - min: 100000
            max: 200000
            display: "$100K-$200K"
          - min: 200000
            max: null
            display: "$200K+"

    - field_pattern: "credit_score"
      classification: "FINANCIAL"
      masking_type: "RANGE"
      config:
        ranges:
          - min: 300
            max: 579
            display: "Poor (300-579)"
          - min: 580
            max: 669
            display: "Fair (580-669)"
          - min: 670
            max: 739
            display: "Good (670-739)"
          - min: 740
            max: 850
            display: "Excellent (740+)"

    - field_pattern: "race|ethnicity|gender|sex"
      classification: "PROTECTED"
      masking_type: "REDACT"
      config:
        replacement: "[PROTECTED]"
```

#### Masking Service Implementation

```typescript
// Data Masking Service
class DataMaskingService {
  private maskingRules: Map<string, MaskingRule>;
  private userContext: UserSecurityContext;

  async maskDataset(
    data: Record<string, any>[],
    schema: ReportSchema,
    context: UserSecurityContext
  ): Promise<Record<string, any>[]> {
    this.userContext = context;

    return data.map(row => this.maskRow(row, schema));
  }

  private maskRow(
    row: Record<string, any>,
    schema: ReportSchema
  ): Record<string, any> {
    const maskedRow: Record<string, any> = {};

    for (const [field, value] of Object.entries(row)) {
      const fieldSchema = schema.fields.find(f => f.name === field);

      if (!fieldSchema || value === null) {
        maskedRow[field] = value;
        continue;
      }

      const maskingRule = this.getMaskingRule(field, fieldSchema);

      if (maskingRule && !this.canViewUnmasked(maskingRule)) {
        maskedRow[field] = this.applyMask(value, maskingRule);
      } else {
        maskedRow[field] = value;
      }
    }

    return maskedRow;
  }

  private canViewUnmasked(rule: MaskingRule): boolean {
    // Check if user has permission to view unmasked data
    const requiredPermission = `data.${rule.classification}.view_unmasked`;
    return this.userContext.permissions.includes(requiredPermission);
  }

  private applyMask(value: any, rule: MaskingRule): any {
    switch (rule.masking_type) {
      case 'PARTIAL':
        return this.applyPartialMask(value, rule.config);

      case 'EMAIL':
        return this.applyEmailMask(value, rule.config);

      case 'RANGE':
        return this.applyRangeMask(value, rule.config);

      case 'REDACT':
        return rule.config.replacement;

      case 'HASH':
        return this.applyHashMask(value);

      default:
        return '[MASKED]';
    }
  }

  private applyPartialMask(
    value: string,
    config: PartialMaskConfig
  ): string {
    const cleanValue = value.replace(/\D/g, '');

    if (cleanValue.length <= config.visible_chars) {
      return config.mask_char.repeat(cleanValue.length);
    }

    const maskedPortion = config.mask_char.repeat(
      cleanValue.length - config.visible_chars
    );

    const visiblePortion = config.position === 'END'
      ? cleanValue.slice(-config.visible_chars)
      : cleanValue.slice(0, config.visible_chars);

    if (config.format) {
      return config.format.replace('{visible}', visiblePortion);
    }

    return config.position === 'END'
      ? maskedPortion + visiblePortion
      : visiblePortion + maskedPortion;
  }

  private applyRangeMask(
    value: number,
    config: RangeMaskConfig
  ): string {
    for (const range of config.ranges) {
      const min = range.min ?? Number.MIN_SAFE_INTEGER;
      const max = range.max ?? Number.MAX_SAFE_INTEGER;

      if (value >= min && value < max) {
        return range.display;
      }
    }

    return '[OUT OF RANGE]';
  }
}
```

---

### 2.4 HMDA/Fair Lending Data Protection

Special handling for protected demographic data in compliance with fair lending regulations.

```yaml
protected_data_access:
  demographic_fields:
    - "race"
    - "ethnicity"
    - "sex"
    - "age"
    - "marital_status"

  access_rules:
    # Only compliance officers can view demographic data in reports
    - role: "COMPLIANCE_OFFICER"
      access: "FULL"
      audit_required: true
      justification_required: true

    # Fair lending analysts with explicit grant
    - role: "FAIR_LENDING_ANALYST"
      access: "AGGREGATED_ONLY"
      minimum_group_size: 10

    # All other roles
    - role: "*"
      access: "HIDDEN"

  aggregation_rules:
    # Minimum group size for demographic breakdowns
    minimum_cell_size: 10
    suppression_value: "<10"

    # Rounding rules for percentages
    percentage_rounding: 1  # Round to nearest 1%
```

---

## 3. Export Security

### 3.1 Export Classification

| Export Type | Classification | Security Requirements |
|-------------|----------------|----------------------|
| Pipeline CSV | STANDARD | Standard encryption, 30-day retention |
| Production Report | STANDARD | Standard encryption, 30-day retention |
| Compliance Report | RESTRICTED | Enhanced encryption, access logging |
| HMDA Export | CONFIDENTIAL | Full encryption, regulatory retention |
| Financial Export | CONFIDENTIAL | Full encryption, approval required |
| Customer PII Export | CONFIDENTIAL | Approval workflow, enhanced logging |

---

### 3.2 Export Security Controls

#### Pre-Export Validation

```typescript
// Export Security Validation Service
class ExportSecurityService {
  async validateExportRequest(
    request: ExportRequest,
    context: UserSecurityContext
  ): Promise<ValidationResult> {
    const validations: ValidationCheck[] = [];

    // 1. Check export permission
    validations.push(
      await this.checkExportPermission(request, context)
    );

    // 2. Check data classification access
    validations.push(
      await this.checkDataClassificationAccess(request, context)
    );

    // 3. Check export volume limits
    validations.push(
      await this.checkExportVolumeLimits(request, context)
    );

    // 4. Check for sensitive data
    validations.push(
      await this.checkSensitiveDataPresence(request)
    );

    // 5. Check approval requirements
    if (request.classification === 'CONFIDENTIAL') {
      validations.push(
        await this.checkApprovalStatus(request)
      );
    }

    // 6. Rate limiting check
    validations.push(
      await this.checkRateLimits(context)
    );

    return this.aggregateValidations(validations);
  }

  private async checkSensitiveDataPresence(
    request: ExportRequest
  ): Promise<ValidationCheck> {
    const sensitiveFields = await this.detectSensitiveFields(
      request.selectedFields
    );

    if (sensitiveFields.length > 0) {
      return {
        passed: false,
        code: 'SENSITIVE_DATA_DETECTED',
        message: `Export contains sensitive fields: ${sensitiveFields.join(', ')}`,
        requiresApproval: true,
        sensitiveFields
      };
    }

    return { passed: true };
  }

  private async checkExportVolumeLimits(
    request: ExportRequest,
    context: UserSecurityContext
  ): Promise<ValidationCheck> {
    // Get user's daily export quota
    const quota = await this.getExportQuota(context.userId);
    const todayExports = await this.getTodayExportCount(context.userId);

    if (todayExports >= quota.maxDailyExports) {
      return {
        passed: false,
        code: 'EXPORT_QUOTA_EXCEEDED',
        message: `Daily export limit (${quota.maxDailyExports}) exceeded`
      };
    }

    // Check record count limits
    const estimatedRecords = await this.estimateRecordCount(request);

    if (estimatedRecords > quota.maxRecordsPerExport) {
      return {
        passed: false,
        code: 'RECORD_LIMIT_EXCEEDED',
        message: `Export exceeds maximum record limit (${quota.maxRecordsPerExport})`
      };
    }

    return { passed: true };
  }
}
```

---

### 3.3 Export Encryption Requirements

```yaml
export_encryption:
  at_rest:
    algorithm: "AES-256-GCM"
    key_management: "AWS_KMS"
    key_rotation_days: 90

  in_transit:
    minimum_tls_version: "1.2"
    cipher_suites:
      - "TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384"
      - "TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256"

  file_encryption:
    standard_exports:
      enabled: false  # TLS in transit sufficient

    confidential_exports:
      enabled: true
      algorithm: "AES-256"
      password_delivery: "SEPARATE_CHANNEL"

    regulatory_exports:
      enabled: true
      algorithm: "AES-256"
      pgp_encryption: true
      recipient_key_required: true
```

---

### 3.4 Export Delivery Security

#### SFTP Security Configuration

```yaml
sftp_security:
  authentication:
    allowed_methods:
      - "PUBLIC_KEY"
      - "KEYBOARD_INTERACTIVE"
    password_auth_allowed: false
    minimum_key_size: 4096

  encryption:
    algorithms:
      - "aes256-ctr"
      - "aes192-ctr"
      - "aes128-ctr"
    macs:
      - "hmac-sha2-512"
      - "hmac-sha2-256"
    key_exchange:
      - "ecdh-sha2-nistp521"
      - "ecdh-sha2-nistp384"
      - "ecdh-sha2-nistp256"

  host_key_verification: "STRICT"

  file_permissions:
    default: "0600"
    directory: "0700"
```

#### Email Export Security

```yaml
email_security:
  encryption:
    tls_required: true
    dkim_signing: true
    spf_check: true

  attachments:
    password_protection:
      standard_exports: false
      confidential_exports: true
      password_delivery: "SEPARATE_EMAIL"

    max_size_mb: 25
    large_file_handling: "SECURE_LINK"

  secure_links:
    expiration_hours: 168  # 7 days
    download_limit: 5
    authentication_required: true
    ip_restriction: false
```

---

### 3.5 Export Watermarking

For sensitive exports, apply watermarking to track source of data leaks.

```yaml
watermarking:
  enabled_for:
    - "RESTRICTED"
    - "CONFIDENTIAL"

  pdf_exports:
    visible_watermark:
      enabled: true
      text: "CONFIDENTIAL - {user_name} - {timestamp}"
      opacity: 0.1
      position: "DIAGONAL"

    invisible_watermark:
      enabled: true
      data:
        - "export_id"
        - "user_id"
        - "timestamp"
        - "ip_address"

  excel_exports:
    header_watermark:
      enabled: true
      text: "Exported by {user_name} on {date}"

    metadata_watermark:
      enabled: true
      properties:
        - "Author: {user_name}"
        - "Export ID: {export_id}"
        - "Classification: {classification}"
```

---

## 4. Audit Logging

### 4.1 Audit Events

#### Report Access Events

| Event | Description | Data Captured |
|-------|-------------|---------------|
| REPORT_VIEWED | User viewed a report | report_id, user_id, timestamp, filters |
| REPORT_EXECUTED | User executed a report | execution_id, parameters, duration |
| REPORT_DOWNLOADED | User downloaded report | output_id, format, file_size |
| REPORT_SHARED | User shared a report | report_id, recipients, permissions |
| REPORT_SCHEDULED | User created/modified schedule | schedule_id, frequency, recipients |

#### Dashboard Access Events

| Event | Description | Data Captured |
|-------|-------------|---------------|
| DASHBOARD_VIEWED | User viewed a dashboard | dashboard_id, user_id, duration |
| WIDGET_DRILLDOWN | User drilled into widget | widget_id, drill_parameters |
| FILTER_APPLIED | User applied filters | dashboard_id, filter_values |

#### Export Events

| Event | Description | Data Captured |
|-------|-------------|---------------|
| EXPORT_INITIATED | Export job started | export_id, type, parameters |
| EXPORT_COMPLETED | Export completed | export_id, record_count, duration |
| EXPORT_DELIVERED | Export delivered | delivery_method, destination |
| EXPORT_DOWNLOADED | File downloaded | output_id, user_id, ip_address |
| EXPORT_FAILED | Export failed | export_id, error_code, error_message |

#### Security Events

| Event | Description | Data Captured |
|-------|-------------|---------------|
| ACCESS_DENIED | Permission denied | resource, permission_required, user_id |
| SENSITIVE_DATA_ACCESS | Accessed protected data | field_names, data_classification |
| MASKING_OVERRIDE | User viewed unmasked data | field, justification |
| QUOTA_EXCEEDED | Export quota exceeded | user_id, quota_type |
| SUSPICIOUS_ACTIVITY | Anomalous access pattern | activity_type, details |

---

### 4.2 Audit Log Schema

```sql
CREATE TABLE reporting_audit_log (
    -- Primary Key
    audit_id                    UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Event Identification
    event_type                  VARCHAR(50) NOT NULL,
    event_category              VARCHAR(30) NOT NULL,
    event_severity              VARCHAR(20) NOT NULL DEFAULT 'INFO',

    -- Timestamp
    event_timestamp             TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Actor
    user_id                     UUID NOT NULL,
    user_email                  VARCHAR(255),
    user_roles                  VARCHAR(100)[],
    impersonator_id             UUID,

    -- Context
    organization_id             UUID,
    branch_id                   UUID,
    session_id                  VARCHAR(100),
    request_id                  VARCHAR(100),
    correlation_id              VARCHAR(100),

    -- Resource
    resource_type               VARCHAR(50) NOT NULL,
    resource_id                 UUID,
    resource_name               VARCHAR(255),

    -- Action Details
    action                      VARCHAR(50) NOT NULL,
    action_status               VARCHAR(20) NOT NULL,
    action_details              JSONB,

    -- Data Access Details
    fields_accessed             VARCHAR(100)[],
    sensitive_fields_accessed   VARCHAR(100)[],
    record_count                INTEGER,
    data_classification         VARCHAR(30),

    -- Network Information
    ip_address                  INET,
    user_agent                  TEXT,
    geo_location                JSONB,

    -- Performance
    duration_ms                 INTEGER,

    -- Indexing
    search_vector               TSVECTOR,

    -- Constraints
    CONSTRAINT chk_event_category CHECK (event_category IN (
        'REPORT', 'DASHBOARD', 'EXPORT', 'KPI', 'SLA',
        'FILTER', 'SCHEDULE', 'SECURITY', 'SYSTEM'
    )),
    CONSTRAINT chk_event_severity CHECK (event_severity IN (
        'DEBUG', 'INFO', 'WARNING', 'ERROR', 'CRITICAL'
    )),
    CONSTRAINT chk_action_status CHECK (action_status IN (
        'SUCCESS', 'FAILURE', 'PARTIAL', 'DENIED'
    ))
);

-- Indexes for common queries
CREATE INDEX idx_audit_timestamp ON reporting_audit_log(event_timestamp);
CREATE INDEX idx_audit_user ON reporting_audit_log(user_id);
CREATE INDEX idx_audit_event_type ON reporting_audit_log(event_type);
CREATE INDEX idx_audit_resource ON reporting_audit_log(resource_type, resource_id);
CREATE INDEX idx_audit_org ON reporting_audit_log(organization_id);
CREATE INDEX idx_audit_sensitive ON reporting_audit_log(sensitive_fields_accessed)
    WHERE sensitive_fields_accessed IS NOT NULL;
CREATE INDEX idx_audit_search ON reporting_audit_log USING GIN(search_vector);

-- Partitioning by month
CREATE TABLE reporting_audit_log_partitioned (
    LIKE reporting_audit_log INCLUDING ALL
) PARTITION BY RANGE (event_timestamp);
```

---

### 4.3 Audit Log Service

```typescript
// Audit Logging Service
interface AuditEvent {
  eventType: string;
  eventCategory: AuditCategory;
  resourceType: string;
  resourceId: string;
  action: string;
  actionDetails?: Record<string, any>;
  fieldsAccessed?: string[];
  sensitiveFieldsAccessed?: string[];
  recordCount?: number;
}

class AuditLoggingService {
  private readonly SENSITIVE_FIELDS = [
    'ssn', 'tax_id', 'bank_account', 'income',
    'credit_score', 'race', 'ethnicity'
  ];

  async logEvent(
    event: AuditEvent,
    context: SecurityContext
  ): Promise<void> {
    const auditEntry: AuditLogEntry = {
      audit_id: uuid(),
      event_type: event.eventType,
      event_category: event.eventCategory,
      event_timestamp: new Date(),

      // Actor info from context
      user_id: context.userId,
      user_email: context.userEmail,
      user_roles: context.roles,
      impersonator_id: context.impersonatorId,

      // Organization context
      organization_id: context.organizationId,
      branch_id: context.branchId,
      session_id: context.sessionId,
      request_id: context.requestId,

      // Resource
      resource_type: event.resourceType,
      resource_id: event.resourceId,

      // Action
      action: event.action,
      action_status: 'SUCCESS',
      action_details: event.actionDetails,

      // Data access
      fields_accessed: event.fieldsAccessed,
      sensitive_fields_accessed: this.filterSensitiveFields(
        event.fieldsAccessed
      ),
      record_count: event.recordCount,

      // Network
      ip_address: context.ipAddress,
      user_agent: context.userAgent,

      // Classify severity
      event_severity: this.classifySeverity(event)
    };

    // Write to audit log
    await this.auditRepository.insert(auditEntry);

    // Check for alertable conditions
    await this.checkSecurityAlerts(auditEntry);

    // Stream to SIEM if configured
    await this.streamToSIEM(auditEntry);
  }

  private filterSensitiveFields(fields?: string[]): string[] {
    if (!fields) return [];

    return fields.filter(field =>
      this.SENSITIVE_FIELDS.some(sensitive =>
        field.toLowerCase().includes(sensitive)
      )
    );
  }

  private classifySeverity(event: AuditEvent): AuditSeverity {
    if (event.sensitiveFieldsAccessed?.length > 0) {
      return 'WARNING';
    }

    if (event.eventCategory === 'SECURITY') {
      return 'WARNING';
    }

    if (event.recordCount && event.recordCount > 10000) {
      return 'INFO';
    }

    return 'INFO';
  }

  private async checkSecurityAlerts(entry: AuditLogEntry): Promise<void> {
    // Check for excessive exports
    if (entry.event_type === 'EXPORT_COMPLETED') {
      const recentExports = await this.countRecentExports(
        entry.user_id,
        '1 hour'
      );

      if (recentExports > 10) {
        await this.raiseAlert({
          type: 'EXCESSIVE_EXPORTS',
          severity: 'HIGH',
          userId: entry.user_id,
          details: { exportCount: recentExports }
        });
      }
    }

    // Check for off-hours access
    if (this.isOffHours(entry.event_timestamp)) {
      if (entry.sensitive_fields_accessed?.length > 0) {
        await this.raiseAlert({
          type: 'OFF_HOURS_SENSITIVE_ACCESS',
          severity: 'MEDIUM',
          userId: entry.user_id,
          details: {
            timestamp: entry.event_timestamp,
            sensitiveFields: entry.sensitive_fields_accessed
          }
        });
      }
    }
  }
}
```

---

### 4.4 Audit Retention and Archival

```yaml
audit_retention:
  # Active audit logs in database
  active_retention_days: 90

  # Archived logs in cold storage
  archive_retention_years: 7

  # Regulatory audit logs
  regulatory_retention_years: 10

  archival:
    schedule: "0 2 * * 0"  # Weekly Sunday 2 AM
    destination: "s3://los-audit-archive/"
    encryption: "AES-256"
    compression: "GZIP"

  deletion:
    # Logs older than retention period
    schedule: "0 3 1 * *"  # Monthly 1st at 3 AM
    confirmation_required: true
    notify_compliance: true
```

---

## 5. Encryption Requirements

### 5.1 Data at Rest

```yaml
encryption_at_rest:
  database:
    enabled: true
    method: "TDE"  # Transparent Data Encryption
    algorithm: "AES-256"
    key_management: "AWS_RDS"

  file_storage:
    enabled: true
    method: "SSE-KMS"
    kms_key_alias: "alias/los-reporting-key"

  data_warehouse:
    enabled: true
    method: "SNOWFLAKE_MANAGED"
```

### 5.2 Data in Transit

```yaml
encryption_in_transit:
  internal:
    minimum_tls_version: "1.2"
    preferred_tls_version: "1.3"
    certificate_validation: "STRICT"

  external:
    minimum_tls_version: "1.2"
    hsts_enabled: true
    hsts_max_age: 31536000

  api_endpoints:
    mutual_tls: false  # Client certs optional
    api_key_in_header: true
```

### 5.3 Key Management

```yaml
key_management:
  provider: "AWS_KMS"
  region: "us-east-1"

  keys:
    - alias: "los-reporting-data"
      purpose: "General data encryption"
      rotation_days: 365

    - alias: "los-reporting-exports"
      purpose: "Export file encryption"
      rotation_days: 90

    - alias: "los-reporting-pii"
      purpose: "PII field encryption"
      rotation_days: 90

  access_policy:
    require_mfa_for_admin: true
    audit_key_usage: true
```

---

## 6. Compliance Controls

### 6.1 SOX Compliance

```yaml
sox_controls:
  segregation_of_duties:
    # Report creators cannot approve their own reports
    rule: "CREATOR_CANNOT_APPROVE"

    # Financial report access requires manager approval
    financial_reports:
      approval_required: true
      approval_level: "MANAGER"

  access_reviews:
    frequency: "QUARTERLY"
    reviewers:
      - "COMPLIANCE_OFFICER"
      - "IT_SECURITY"

  change_control:
    report_definition_changes:
      approval_required: true
      approvers: ["REPORT_ADMIN", "COMPLIANCE"]

    export_definition_changes:
      approval_required: true
      approvers: ["DATA_GOVERNANCE", "COMPLIANCE"]
```

### 6.2 GLBA Compliance

```yaml
glba_controls:
  # Safeguards Rule compliance
  safeguards:
    access_control: true
    encryption: true
    audit_logging: true
    incident_response: true

  # Privacy Rule compliance
  privacy:
    consent_tracking: true
    opt_out_respected: true
    third_party_sharing_controls: true

  # Pretexting Protection
  pretexting_protection:
    verification_required_for_exports: true
    sensitive_data_access_alerts: true
```

### 6.3 CCPA/CPRA Compliance

```yaml
ccpa_controls:
  data_subject_rights:
    # Support for consumer data requests
    access_request_support: true
    deletion_request_support: true
    portability_support: true

  data_inventory:
    # Track PII in reports
    pii_field_tagging: true
    purpose_limitation_tracking: true

  consent:
    # Honor opt-out preferences in reports
    opt_out_filter_enabled: true
    do_not_sell_filter: true
```

---

## Security Monitoring and Alerting

### Alert Configuration

```yaml
security_alerts:
  critical:
    - event: "MASS_DATA_EXPORT"
      threshold: "10000 records in 1 hour"
      action: "NOTIFY_SECURITY"

    - event: "ACCESS_DENIED_BURST"
      threshold: "10 denials in 5 minutes"
      action: "LOCK_ACCOUNT"

    - event: "SENSITIVE_DATA_BULK_ACCESS"
      threshold: "100 PII records accessed"
      action: "NOTIFY_COMPLIANCE"

  high:
    - event: "OFF_HOURS_SENSITIVE_ACCESS"
      threshold: "Any access after 10 PM"
      action: "NOTIFY_MANAGER"

    - event: "UNUSUAL_EXPORT_PATTERN"
      threshold: "3x normal volume"
      action: "FLAG_FOR_REVIEW"

  notification_channels:
    security_team:
      - type: "EMAIL"
        address: "security@company.com"
      - type: "PAGERDUTY"
        service_id: "P123456"

    compliance_team:
      - type: "EMAIL"
        address: "compliance@company.com"
      - type: "SLACK"
        channel: "#compliance-alerts"
```

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-01-15 | Security Team | Initial security specification |
| 1.1 | 2024-02-01 | Security Team | Added CCPA controls |
| 1.2 | 2024-02-15 | Security Team | Enhanced audit logging |
