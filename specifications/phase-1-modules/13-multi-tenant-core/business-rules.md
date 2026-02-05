# Module 13: Multi-Tenant Core - Business Rules Specification

## Overview

This document defines the comprehensive business rules governing tenant lifecycle management, isolation, feature entitlements, billing, and data retention in the Loan Origination System multi-tenant platform.

---

## 1. Tenant Provisioning Workflow

### 1.1 Provisioning Trigger Conditions

**BR-PROV-001: Provisioning Initiation**
- Provisioning workflow MUST be triggered when:
  - A new tenant record is created via API
  - A tenant record is created via admin console
  - A self-service signup is completed
- Provisioning MUST NOT begin until all required fields are validated

**BR-PROV-002: Required Fields for Provisioning**
```
Required Fields:
- legal_name: Non-empty string, max 255 characters
- slug: Unique, lowercase, alphanumeric with hyphens, 3-63 characters
- primary_contact.email: Valid email format
- primary_contact.name: Non-empty string
- subscription_tier: Valid tier code
- deployment_model: Valid deployment model
```

**BR-PROV-003: Slug Validation**
- Slug MUST be globally unique across all tenants
- Slug MUST match pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]$`
- Slug MUST NOT be a reserved word: `admin`, `api`, `www`, `app`, `platform`, `system`, `support`, `help`, `billing`, `status`
- Slug MUST be between 3 and 63 characters
- Slug CANNOT be changed after provisioning completes

### 1.2 Provisioning Workflow Steps

**BR-PROV-010: Workflow Sequence**

The provisioning workflow MUST execute in the following order:

```
Step 1: validate_input (sync)
   ├── Validate all required fields
   ├── Check slug uniqueness
   ├── Verify subscription tier exists
   └── Validate deployment model compatibility

Step 2: create_schema (async)
   ├── Generate schema name: tenant_{uuid with underscores}
   ├── Create PostgreSQL schema
   ├── Set schema ownership
   └── Configure schema search path

Step 3: run_migrations (async)
   ├── Apply all base migrations in order
   ├── Record migration history
   └── Verify migration checksums

Step 4: seed_data (async)
   ├── Insert default lookup data
   ├── Create default workflow configurations
   ├── Insert default document templates
   └── Configure default notification templates

Step 5: configure_features (async)
   ├── Enable tier-default features
   ├── Set feature usage limits
   ├── Configure feature-specific settings
   └── Initialize usage counters

Step 6: setup_billing (async)
   ├── Create Stripe customer (if not trial-only)
   ├── Create subscription or trial
   ├── Initialize billing record
   └── Set up payment method collection

Step 7: create_admin_user (async)
   ├── Create admin user record
   ├── Generate secure temporary password
   ├── Send welcome email with credentials
   └── Create audit log entry

Step 8: configure_domain (async)
   ├── Generate subdomain: {slug}.loanorigination.io
   ├── Configure DNS records
   ├── Provision SSL certificate
   └── Enable routing

Step 9: finalize (sync)
   ├── Update tenant status to 'active' or 'trial'
   ├── Publish tenant.created event
   └── Complete workflow
```

**BR-PROV-011: Step Failure Handling**
- If any step fails, workflow MUST pause and record error
- Failed step MUST be retried up to 3 times with exponential backoff
- Retry intervals: 30 seconds, 2 minutes, 10 minutes
- After 3 failures, workflow enters `failed` state
- Platform admin MUST be notified of failed provisioning

**BR-PROV-012: Idempotency**
- Each provisioning step MUST be idempotent
- Re-running a completed step MUST NOT create duplicate resources
- Step completion MUST be tracked with checksums where applicable

**BR-PROV-013: Timeout Limits**
```
Step Timeouts:
- validate_input: 30 seconds
- create_schema: 5 minutes
- run_migrations: 30 minutes
- seed_data: 10 minutes
- configure_features: 2 minutes
- setup_billing: 2 minutes
- create_admin_user: 2 minutes
- configure_domain: 5 minutes
- Total workflow: 60 minutes
```

### 1.3 Schema Creation Rules

**BR-PROV-020: Schema Naming**
```
Format: tenant_{uuid_with_underscores}
Example: tenant_550e8400_e29b_41d4_a716_446655440000
```

**BR-PROV-021: Schema Isolation**
- Each tenant schema MUST be completely isolated
- No cross-schema references allowed (except to platform schema for lookups)
- Schema owner MUST be a dedicated database role

**BR-PROV-022: Required Schema Objects**
```sql
-- Every tenant schema MUST contain:
- All application tables (loans, applications, borrowers, etc.)
- Audit trail tables
- Tenant-specific lookup tables
- Workflow state tables
- Document metadata tables
```

### 1.4 Data Seeding Rules

**BR-PROV-030: Default Data Categories**

| Category | Description | Customizable |
|----------|-------------|--------------|
| Loan Programs | Standard loan program definitions | Yes |
| Document Types | Required document categories | Partially |
| Workflow Templates | Default loan workflows | Yes |
| Notification Templates | Email/SMS templates | Yes |
| Compliance Checklists | Regulatory checklists | No |
| Fee Templates | Standard fee structures | Yes |
| Roles & Permissions | Default role definitions | Yes |

**BR-PROV-031: Seed Data Versioning**
- Seed data MUST be versioned
- New tenants receive latest seed data version
- Existing tenants are NOT automatically updated
- Seed data changes require explicit migration

### 1.5 Provisioning Status Transitions

```
                    ┌──────────────────┐
                    │ not_started      │
                    └────────┬─────────┘
                             │ create tenant
                             ▼
                    ┌──────────────────┐
         ┌─────────│  in_progress     │─────────┐
         │         └────────┬─────────┘         │
         │ failure          │ success           │ manual abort
         ▼                  ▼                   ▼
┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
│     failed       │ │   completed      │ │  rolling_back    │
└────────┬─────────┘ └──────────────────┘ └────────┬─────────┘
         │ retry                                    │
         └──────────────────┐                      │
                            ▼                      ▼
                    ┌──────────────────┐   ┌──────────────────┐
                    │   in_progress    │   │    rolled_back   │
                    └──────────────────┘   └──────────────────┘
```

---

## 2. Tenant Isolation Rules

### 2.1 Data Isolation

**BR-ISO-001: Schema Isolation**
- All tenant data MUST reside in the tenant's dedicated schema
- Database connections MUST set search_path to tenant schema
- Queries MUST NOT reference other tenant schemas
- Cross-tenant JOINs are PROHIBITED

**BR-ISO-002: Connection Context**
```go
// Every database operation MUST:
1. Validate tenant context is set
2. Set search_path to tenant schema
3. Verify tenant is active
4. Log tenant_id in all audit records
```

**BR-ISO-003: API Request Isolation**
- Every API request MUST include tenant context
- Tenant context sources (in priority order):
  1. JWT claim `tenant_id`
  2. Custom domain resolution
  3. Subdomain extraction from Host header
- Requests without valid tenant context MUST be rejected (401)

**BR-ISO-004: Platform vs Tenant Data**

| Data Type | Location | Access Pattern |
|-----------|----------|----------------|
| Tenant metadata | platform.tenants | Platform admin only |
| Tenant settings | platform.tenant_settings | Platform admin + tenant config |
| Feature flags | platform.tenant_features | Platform admin + read by tenant |
| Billing data | platform.tenant_billing | Platform admin only |
| Loan data | tenant_{id}.loans | Tenant users only |
| User data | tenant_{id}.users | Tenant users only |
| Audit logs | platform.tenant_audit_log | Platform admin + tenant read |

### 2.2 Application Layer Isolation

**BR-ISO-010: Service Context**
- All service methods MUST accept tenant context
- Services MUST validate tenant context before operations
- Background jobs MUST explicitly set tenant context
- Webhooks MUST include tenant_id in payload

**BR-ISO-011: Cache Isolation**
```
Cache Key Format: tenant:{tenant_id}:{resource_type}:{resource_id}
Example: tenant:550e8400:loan:12345

Rules:
- All cache keys MUST be prefixed with tenant_id
- Cache TTL MUST be tenant-configurable
- Cache invalidation MUST be tenant-scoped
```

**BR-ISO-012: File Storage Isolation**
```
S3 Path Format: s3://los-{env}/{tenant_id}/{document_type}/{year}/{month}/{file_id}
Example: s3://los-production/550e8400/loan-documents/2024/03/doc_12345.pdf

Rules:
- Bucket policies MUST enforce tenant prefix
- Pre-signed URLs MUST validate tenant ownership
- Cross-tenant file access is PROHIBITED
```

**BR-ISO-013: Search Index Isolation**
```
Elasticsearch Index Format: los_{env}_{tenant_slug}_{resource_type}
Example: los_production_acme_loans

Rules:
- Each tenant has dedicated indices
- Queries MUST filter by tenant
- Index aliases MUST include tenant context
```

### 2.3 Network Isolation

**BR-ISO-020: Dedicated Instance Isolation**
- Enterprise tenants with dedicated instances have:
  - Dedicated RDS instance
  - Dedicated VPC subnet
  - Dedicated security groups
  - Optional dedicated IP addresses

**BR-ISO-021: Shared Instance Safeguards**
- Row-Level Security (RLS) enabled on all tenant tables
- Connection pooling with tenant-aware routing
- Query timeouts enforced per tenant
- Resource quotas enforced at database level

---

## 3. Feature Flag Inheritance

### 3.1 Feature Hierarchy

**BR-FEAT-001: Feature Sources**

Features are determined by the following hierarchy (highest to lowest priority):

```
1. Tenant Override (explicit enable/disable)
   ↓
2. Subscription Tier Default
   ↓
3. Platform Default (disabled)
```

**BR-FEAT-002: Feature Resolution Algorithm**
```go
func ResolveFeature(tenantID, featureCode string) FeatureState {
    // Check tenant override
    if override := GetTenantOverride(tenantID, featureCode); override != nil {
        if override.ExpiresAt != nil && override.ExpiresAt.Before(time.Now()) {
            // Override expired, fall through
        } else {
            return override.State
        }
    }

    // Check tier default
    tier := GetTenantTier(tenantID)
    if tierDefault := GetTierFeature(tier, featureCode); tierDefault != nil {
        return tierDefault.State
    }

    // Platform default
    return FeatureDisabled
}
```

**BR-FEAT-003: Feature States**

| State | Description |
|-------|-------------|
| enabled | Feature is active and usable |
| disabled | Feature is not available |
| beta | Feature is in beta, requires enrollment |
| deprecated | Feature will be removed, show warning |
| limited | Feature available with reduced functionality |

### 3.2 Tier-Based Features

**BR-FEAT-010: Tier Feature Matrix**

| Feature | Starter | Professional | Enterprise | Enterprise+ |
|---------|---------|--------------|------------|-------------|
| Basic Loan Processing | Yes | Yes | Yes | Yes |
| Document Management | 1GB | 10GB | 100GB | Unlimited |
| Users | 5 | 25 | 100 | Unlimited |
| API Access | Limited | Full | Full | Full |
| Automated Underwriting | No | Yes | Yes | Yes |
| Credit Bureau Integration | 1 bureau | 3 bureaus | 3 bureaus | 3 bureaus |
| Custom Workflows | No | Basic | Advanced | Advanced |
| White Label | No | Basic | Full | Full |
| SSO/SAML | No | No | Yes | Yes |
| Dedicated Instance | No | No | Optional | Included |
| 24/7 Support | No | No | Yes | Yes |
| Custom Integrations | No | No | Limited | Unlimited |
| Compliance Reporting | Basic | Standard | Advanced | Advanced |
| Audit Log Retention | 90 days | 1 year | 7 years | 7 years |

**BR-FEAT-011: Feature Upgrade Rules**
- When tenant upgrades tier:
  - New tier features are immediately enabled
  - Usage limits are immediately increased
  - Historical data remains accessible
  - No data migration required

**BR-FEAT-012: Feature Downgrade Rules**
- When tenant downgrades tier:
  - Features not in new tier are disabled at period end
  - Data associated with disabled features remains (read-only)
  - Usage limits reduced at period end
  - Grace period of 30 days to export data

### 3.3 Feature Overrides

**BR-FEAT-020: Override Types**

| Override Type | Duration | Use Case |
|---------------|----------|----------|
| Permanent | Until removed | Special pricing, custom deal |
| Time-Limited | Has expiration | Trial extension, promotional |
| Beta | Until feature GA | Early access program |
| Emergency | Until resolved | Temporary fix, issue mitigation |

**BR-FEAT-021: Override Approval**
- Permanent overrides require platform admin approval
- Time-limited overrides up to 90 days: auto-approved
- Time-limited overrides > 90 days: require approval
- All overrides MUST have documented reason

**BR-FEAT-022: Override Expiration**
- System MUST check for expired overrides daily
- 7 days before expiration: notify tenant admin
- On expiration: feature reverts to tier default
- Expired overrides are archived, not deleted

### 3.4 Feature Usage Limits

**BR-FEAT-030: Usage Tracking**
```
Tracked Metrics:
- API calls per endpoint group
- Document storage (bytes)
- Active users
- Loans processed
- Credit pulls
- OCR pages processed
- Automated underwriting runs
```

**BR-FEAT-031: Usage Periods**

| Period | Reset Schedule |
|--------|----------------|
| Hourly | Top of each hour |
| Daily | Midnight UTC |
| Weekly | Sunday midnight UTC |
| Monthly | 1st of month, midnight UTC |
| Yearly | January 1st, midnight UTC |

**BR-FEAT-032: Usage Limit Enforcement**
- At 80% usage: Send warning notification
- At 100% usage:
  - If overage allowed: Continue with overage charges
  - If overage not allowed: Block new requests (429)
- Blocked requests receive retry-after header

**BR-FEAT-033: Overage Pricing**

```
Overage Formula:
overage_charge = (usage - limit) * per_unit_rate

Example:
- Limit: 1000 API calls
- Actual: 1200 API calls
- Per-unit rate: $0.01
- Overage: 200 * $0.01 = $2.00
```

---

## 4. Billing Tier Limits

### 4.1 Tier Definitions

**BR-BILL-001: Starter Tier**
```yaml
starter:
  base_price: $99/month
  billing_cycles: [monthly]
  limits:
    users: 5
    loans_per_month: 50
    storage_gb: 1
    api_calls_per_month: 10000
  features:
    - basic_loan_processing
    - document_upload
    - basic_reporting
    - email_support
  support_sla:
    response_time: 48_hours
    availability: business_hours
```

**BR-BILL-002: Professional Tier**
```yaml
professional:
  base_price: $499/month ($4,999/year)
  billing_cycles: [monthly, annual]
  limits:
    users: 25 (additional: $25/user/month)
    loans_per_month: 500 (additional: $2.50/loan)
    storage_gb: 10 (additional: $1/GB/month)
    api_calls_per_month: 100000
  features:
    - all_starter_features
    - automated_underwriting
    - tri_merge_credit
    - custom_workflows_basic
    - white_label_basic
    - api_full_access
    - advanced_reporting
  support_sla:
    response_time: 24_hours
    availability: extended_hours
```

**BR-BILL-003: Enterprise Tier**
```yaml
enterprise:
  base_price: $1,999/month ($19,999/year)
  billing_cycles: [monthly, annual]
  limits:
    users: 100 (additional: $20/user/month)
    loans_per_month: 2000 (additional: $2/loan)
    storage_gb: 100 (additional: $0.75/GB/month)
    api_calls_per_month: 500000
  features:
    - all_professional_features
    - sso_saml
    - custom_workflows_advanced
    - white_label_full
    - dedicated_instance_option
    - advanced_compliance
    - audit_log_extended
    - priority_support
  support_sla:
    response_time: 4_hours
    availability: 24x7
    dedicated_csm: true
```

**BR-BILL-004: Enterprise Plus Tier**
```yaml
enterprise_plus:
  base_price: custom
  billing_cycles: [annual, multi_year]
  limits:
    users: unlimited
    loans_per_month: unlimited
    storage_gb: unlimited
    api_calls_per_month: unlimited
  features:
    - all_enterprise_features
    - dedicated_instance_included
    - custom_integrations
    - on_premise_option
    - dedicated_support_team
    - custom_sla
  support_sla:
    response_time: 1_hour
    availability: 24x7
    dedicated_team: true
```

### 4.2 Billing Rules

**BR-BILL-010: Billing Cycle**
- Monthly billing: Charged on signup date each month
- Annual billing: Charged on signup date, 1 year period
- Proration: Applied for mid-cycle changes

**BR-BILL-011: Payment Terms**
- Default: Due on invoice date (prepaid)
- Enterprise: Net 30 available on request
- Past due: Grace period of 3 days before suspension

**BR-BILL-012: Proration Calculation**
```
Upgrade (immediate):
  credit = (days_remaining / days_in_period) * old_plan_price
  charge = (days_remaining / days_in_period) * new_plan_price
  amount_due = charge - credit

Downgrade (end of period):
  No proration
  New plan effective at next billing cycle
```

**BR-BILL-013: Usage-Based Billing**
- Usage calculated at end of billing period
- Invoice generated within 24 hours of period end
- Usage details included in invoice line items
- Disputes must be filed within 30 days

### 4.3 Payment Failure Handling

**BR-BILL-020: Dunning Schedule**

| Stage | Days Past Due | Action |
|-------|---------------|--------|
| 0 | 0 | Payment failed, retry immediately |
| 1 | 1 | Retry payment, send failure email |
| 2 | 3 | Retry payment, send warning email |
| 3 | 7 | Retry payment, send urgent email |
| 4 | 14 | Final retry, suspension warning |
| 5 | 21 | Suspend tenant, require payment |
| 6 | 45 | Schedule for cancellation |
| 7 | 60 | Cancel tenant, begin data retention |

**BR-BILL-021: Payment Retry**
- Maximum 4 automatic retries
- Retry schedule: Day 0, 1, 3, 7
- After failed retries, mark as requires_action
- Customer can manually retry via portal

**BR-BILL-022: Suspension Effects**
- Users cannot log in
- API returns 402 Payment Required
- Data remains intact
- Integrations are paused
- Automated processes are stopped

---

## 5. Domain Verification Process

### 5.1 Domain Types

**BR-DOM-001: Supported Domain Types**

| Type | Format | Verification |
|------|--------|--------------|
| Platform Subdomain | {slug}.loanorigination.io | Automatic |
| Custom Domain | loans.customerdomain.com | Required |
| Vanity Domain | apply.{brand}.com | Required |

### 5.2 Verification Methods

**BR-DOM-010: DNS TXT Verification**
```
Record Name: _los-verify.{domain}
Record Value: los-verify-{verification_token}
TTL: Any (300 recommended)

Verification Process:
1. System generates unique token
2. Customer adds TXT record
3. System queries DNS (max 48 hour window)
4. 4 successful checks = verified
5. Token expires after 7 days if not verified
```

**BR-DOM-011: DNS CNAME Verification**
```
Record Name: {subdomain}._los-verify
Record Value: verify.loanorigination.io
TTL: Any (300 recommended)

Alternative for domains where TXT not supported
```

**BR-DOM-012: HTTP File Verification**
```
URL: https://{domain}/.well-known/los-verification.txt
Content: los-verify-{verification_token}

For domains with existing web presence
Requires HTTPS to be already configured
```

### 5.3 Verification Rules

**BR-DOM-020: Verification Timing**
- Initial check: Immediate on request
- Retry checks: Every 5 minutes for first hour
- After 1 hour: Every 30 minutes
- After 24 hours: Every 2 hours
- Maximum verification window: 7 days

**BR-DOM-021: Verification Success Criteria**
- DNS propagation confirmed (4 consecutive successful lookups)
- No existing claims by other tenants
- Domain not on blocked list
- SSL certificate can be issued

**BR-DOM-022: Domain Blocklist**
```
Blocked domains include:
- loanorigination.io and subdomains
- Competitor domains
- Government domains (.gov, .mil)
- Financial regulator domains
- Known phishing domains
```

### 5.4 SSL Certificate Management

**BR-DOM-030: Certificate Issuance**
- Certificates issued via Let's Encrypt or AWS ACM
- Automatic renewal 30 days before expiration
- Wildcard certificates not supported for custom domains
- Certificate includes both www and non-www variants

**BR-DOM-031: Certificate Monitoring**
- Daily check for certificates expiring within 45 days
- Alert tenant admin at 30, 14, 7, 3 days
- Auto-renewal attempted at 30 days
- Manual intervention required if renewal fails

---

## 6. Tenant Suspension and Cancellation Rules

### 6.1 Suspension Triggers

**BR-SUSP-001: Automatic Suspension**

| Trigger | Grace Period | Notification |
|---------|--------------|--------------|
| Payment 21+ days overdue | None | 48 hours warning |
| Terms of Service violation | Immediate or 24 hours | Immediate |
| Security incident | Immediate | Immediate |
| Abuse/spam detected | Immediate | Immediate |
| Regulatory compliance issue | 7 days | Immediate |

**BR-SUSP-002: Manual Suspension**
- Platform admin can suspend any tenant
- Reason MUST be documented
- Tenant admin MUST be notified
- Scheduled end date is optional

### 6.2 Suspension Effects

**BR-SUSP-010: Access Restrictions**
```
Suspended State:
- User login: Blocked (show suspension message)
- API access: 403 Forbidden with suspension reason
- Webhooks: Paused (queued for up to 7 days)
- Integrations: Disabled
- Scheduled jobs: Paused
- Data access: Blocked (except export for billing suspension)
```

**BR-SUSP-011: Data Preservation**
- All data remains intact during suspension
- No automatic deletion during suspension
- Audit logging continues (system events only)
- Billing accrues (if not payment-related suspension)

**BR-SUSP-012: Reactivation**
- Payment suspension: Auto-reactivate on payment
- Policy violation: Require admin approval
- Security: Require security review
- All cases: Verify tenant contact

### 6.3 Cancellation Process

**BR-CANC-001: Cancellation Request**
```
Cancellation can be requested by:
- Tenant admin (via portal)
- Platform admin (for cause)
- Automated (non-payment after 60 days)

Required information:
- Reason for cancellation
- Requested effective date
- Data export preference
- Final billing instructions
```

**BR-CANC-002: Cancellation Effective Date**
- Requested date must be >= current period end (prepaid)
- Enterprise annual: Must complete contract term or pay early termination
- Month-to-month: 30 days notice
- Immediate cancellation: Requires platform admin override

**BR-CANC-003: Cancellation Grace Period**
```
Standard Timeline:
Day 0: Cancellation requested
Day 1-30: Active (can be reversed)
Day 30: Cancellation effective
Day 30-60: Read-only access for data export
Day 60: Account locked
Day 60-90: Data retained but inaccessible
Day 90: Data deletion begins
Day 90-97: Data deletion in progress
Day 97: Data deletion complete
Day 97+: Anonymized usage data retained
```

### 6.4 Cancellation Data Handling

**BR-CANC-010: Data Export**
- Tenant admin can export all data during grace period
- Export formats: JSON, CSV, PDF (documents)
- Export includes: All loans, documents, users, audit logs
- Export excludes: Platform-owned data, derived analytics

**BR-CANC-011: Data Deletion Scope**

| Data Type | Deletion | Retention |
|-----------|----------|-----------|
| Tenant schema | Full drop | None |
| Uploaded documents | Permanent delete | None |
| Audit logs (detailed) | Delete | 7 years anonymized |
| Billing records | Anonymize | 7 years |
| Support tickets | Anonymize | 3 years |
| Usage analytics | Anonymize | Permanent |

**BR-CANC-012: Regulatory Hold**
- If tenant under legal/regulatory hold, deletion paused
- Hold notification to platform admin
- Data retained until hold lifted
- Minimum hold period: Duration of investigation

---

## 7. Data Retention on Cancellation

### 7.1 Retention Categories

**BR-RET-001: Immediate Deletion**
```
Deleted immediately at cancellation effective date:
- Active sessions
- API keys
- Temporary files
- Cache entries
- Search indices
```

**BR-RET-002: Standard Retention (90 days)**
```
Retained for 90 days post-cancellation:
- Full database schema
- Document storage
- User accounts
- Configuration data
- Integration credentials (encrypted)
```

**BR-RET-003: Extended Retention (7 years)**
```
Retained for 7 years (anonymized/aggregated):
- Billing invoices
- Payment records
- Audit trail summaries
- Compliance reports
- Regulatory filings
```

**BR-RET-004: Permanent Retention**
```
Retained indefinitely (fully anonymized):
- Aggregate usage statistics
- Feature adoption metrics
- Performance benchmarks
- Error patterns (no PII)
```

### 7.2 Anonymization Rules

**BR-RET-010: Anonymization Process**
```
Step 1: Replace identifiers
  - tenant_id -> anonymous_id (hash)
  - user emails -> removed
  - borrower data -> removed
  - company names -> "Tenant-{hash}"

Step 2: Remove sensitive fields
  - SSN, DOB, addresses
  - Financial account numbers
  - Credit data
  - Document contents

Step 3: Aggregate numeric data
  - Loan amounts -> ranges
  - User counts -> rounded
  - Timestamps -> month/year only
```

**BR-RET-011: Verification**
- Anonymization verified by automated scan
- Random sample reviewed manually
- Certification logged in audit trail
- Report generated for compliance

### 7.3 Data Restoration

**BR-RET-020: Restoration Window**
- Full restoration possible within 90 days
- Restoration requires:
  - Written request from authorized contact
  - Identity verification
  - Payment of reactivation fee
  - New terms agreement

**BR-RET-021: Restoration Process**
```
Timeline:
Day 0: Restoration request received
Day 1: Identity verification
Day 2: Payment processed
Day 3-5: Schema restored
Day 5-7: Data validated
Day 7: Access restored
```

**BR-RET-022: Partial Restoration**
- After 90 days, only billing/compliance data available
- Loan and customer data permanently deleted
- Partial restoration provided as exports only

---

## 8. Cross-Cutting Business Rules

### 8.1 Audit Requirements

**BR-AUD-001: Audit Events**
All of the following MUST be logged:
- Tenant status changes
- Feature enables/disables
- Setting modifications
- Billing changes
- Domain changes
- User access (admin portal)
- API key operations
- Data exports
- Suspension/cancellation events

**BR-AUD-002: Audit Log Immutability**
- Audit logs MUST NOT be modifiable
- Deletion only via retention policy
- Append-only storage
- Cryptographic verification available

### 8.2 Notification Requirements

**BR-NOT-001: Required Notifications**

| Event | Recipients | Channels |
|-------|------------|----------|
| Provisioning complete | Primary contact | Email |
| Suspension warning | All tenant admins | Email, SMS |
| Suspension effective | All tenant admins | Email, SMS |
| Cancellation scheduled | All tenant admins | Email |
| Data deletion warning | Primary contact | Email |
| Feature limit warning | Tenant admins | Email, In-app |
| Payment failure | Billing contact | Email |
| Domain expiry warning | Technical contact | Email |

**BR-NOT-002: Notification Timing**
- Critical (suspension, security): Immediate
- Warning: At threshold crossing
- Informational: Next scheduled batch (hourly)

### 8.3 SLA Enforcement

**BR-SLA-001: Uptime Commitments**

| Tier | Uptime SLA | Credit Threshold |
|------|------------|------------------|
| Starter | 99.0% | 10% credit below |
| Professional | 99.5% | 10% credit below |
| Enterprise | 99.9% | 25% credit below |
| Enterprise+ | 99.99% | 50% credit below |

**BR-SLA-002: SLA Calculation**
```
Uptime % = ((total_minutes - downtime_minutes) / total_minutes) * 100

Excluded from downtime:
- Scheduled maintenance (with 72hr notice)
- Customer-caused issues
- Force majeure events
- Third-party service outages
```

**BR-SLA-003: Credit Application**
- Credits applied automatically to next invoice
- Maximum credit: 1 month subscription
- Must be claimed within 30 days
- Does not apply to usage charges
