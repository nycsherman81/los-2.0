# Module 03: Loan Product & Pricing Engine - Security Specification

## Document Control
- **Version**: 1.0.0
- **Last Updated**: 2025-01-15
- **Owner**: Security & Compliance Team
- **Classification**: Confidential

---

## Overview

The Pricing Engine handles highly sensitive competitive data including rate sheets, margin configurations, and compensation structures. This document defines comprehensive security controls to protect this intellectual property while ensuring regulatory compliance.

---

## 1. Data Classification

### 1.1 Data Sensitivity Levels

| Data Type | Classification | Handling Requirements |
|-----------|---------------|----------------------|
| Rate Sheets | Confidential | Encrypted at rest, access logged |
| Margin Configurations | Highly Confidential | Encrypted, restricted access |
| LO Compensation | Highly Confidential | Need-to-know basis only |
| LLPA Matrices | Confidential | Standard protection |
| Lock Records | Confidential | Full audit trail required |
| Pricing Calculations | Confidential | Audit logging mandatory |
| Investor Credentials | Secret | Vault storage required |
| Best Execution Results | Confidential | Time-limited access |

### 1.2 Data Retention Requirements

```yaml
data_retention:
  rate_sheets:
    active: indefinite
    superseded: 3_years
    audit_log: 7_years

  rate_locks:
    active: until_delivery_plus_90_days
    completed: 7_years
    cancelled: 3_years

  pricing_calculations:
    audit_records: 7_years
    cache: 24_hours

  margin_configurations:
    active: indefinite
    historical: 7_years

  compensation_records:
    active: indefinite
    historical: 7_years
    change_audit: 7_years
```

---

## 2. Access Control

### 2.1 Role-Based Access Control (RBAC)

#### 2.1.1 Pricing Roles

```yaml
roles:
  PRICING_ADMIN:
    description: "Full pricing system administration"
    permissions:
      - pricing:products:*
      - pricing:adjustments:*
      - pricing:rate_sheets:*
      - pricing:margins:*
      - pricing:investors:*
      - pricing:locks:*
      - pricing:reports:*
      - pricing:audit:read

  SECONDARY_MANAGER:
    description: "Secondary marketing manager"
    permissions:
      - pricing:products:read
      - pricing:products:create
      - pricing:products:update
      - pricing:adjustments:*
      - pricing:rate_sheets:*
      - pricing:margins:read
      - pricing:margins:update
      - pricing:investors:read
      - pricing:locks:*
      - pricing:reports:*

  LOCK_DESK:
    description: "Lock desk operations"
    permissions:
      - pricing:products:read
      - pricing:rate_sheets:read
      - pricing:locks:create
      - pricing:locks:read
      - pricing:locks:confirm
      - pricing:locks:extend
      - pricing:locks:cancel
      - pricing:reports:locks

  LOAN_OFFICER:
    description: "Loan originator"
    permissions:
      - pricing:products:read
      - pricing:price:calculate
      - pricing:eligibility:check
      - pricing:locks:request
      - pricing:locks:read:own
      - pricing:best_execution:run

  PROCESSOR:
    description: "Loan processor"
    permissions:
      - pricing:products:read
      - pricing:locks:read:assigned
      - pricing:price:calculate

  BRANCH_MANAGER:
    description: "Branch manager"
    permissions:
      - pricing:products:read
      - pricing:price:calculate
      - pricing:locks:read:branch
      - pricing:locks:request
      - pricing:margins:read:branch
      - pricing:reports:branch

  COMPLIANCE_OFFICER:
    description: "Compliance and audit"
    permissions:
      - pricing:audit:read
      - pricing:locks:read
      - pricing:reports:compliance
      - pricing:margins:read
```

#### 2.1.2 Permission Matrix

| Action | Pricing Admin | Secondary Mgr | Lock Desk | LO | Processor | Branch Mgr | Compliance |
|--------|--------------|---------------|-----------|-----|-----------|------------|------------|
| View Products | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Create Products | Yes | Yes | No | No | No | No | No |
| Update Products | Yes | Yes | No | No | No | No | No |
| Delete Products | Yes | No | No | No | No | No | No |
| View Rate Sheets | Yes | Yes | Yes | No* | No | No | Yes |
| Import Rate Sheets | Yes | Yes | No | No | No | No | No |
| View Margins (All) | Yes | Yes | No | No | No | No | Yes |
| View Margins (Own) | N/A | N/A | No | Yes | No | Yes | N/A |
| Update Margins | Yes | Yes | No | No | No | No | No |
| Request Lock | Yes | Yes | Yes | Yes | No | Yes | No |
| Confirm Lock | Yes | Yes | Yes | No | No | No | No |
| Extend Lock | Yes | Yes | Yes | No | No | No | No |
| Cancel Lock | Yes | Yes | Yes | Yes** | No | Yes** | No |
| View Lock (All) | Yes | Yes | Yes | No | No | No | Yes |
| View Lock (Own) | N/A | N/A | N/A | Yes | Yes | Yes | N/A |
| View Compensation | Yes | Yes | No | No | No | No | Yes |
| Run Best Execution | Yes | Yes | Yes | Yes | No | Yes | No |
| View Audit Logs | Yes | No | No | No | No | No | Yes |

*LO sees pricing, not raw rate sheets
**Own loans only

### 2.2 Attribute-Based Access Control (ABAC)

Additional access restrictions based on attributes:

```yaml
abac_policies:
  branch_isolation:
    description: "Users can only access data from their branch"
    condition: "resource.branch_id == user.branch_id OR user.role IN ['PRICING_ADMIN', 'SECONDARY_MANAGER', 'COMPLIANCE_OFFICER']"
    applies_to:
      - locks
      - pricing_calculations
      - margin_configurations

  investor_restrictions:
    description: "Restrict access to specific investor data"
    condition: "user.approved_investors CONTAINS resource.investor_id OR user.approved_investors IS EMPTY"
    applies_to:
      - rate_sheets
      - investor_products

  compensation_visibility:
    description: "LO compensation only visible to authorized users"
    condition: "user.role IN ['PRICING_ADMIN', 'SECONDARY_MANAGER', 'COMPLIANCE_OFFICER'] OR (user.role == 'BRANCH_MANAGER' AND resource.branch_id == user.branch_id)"
    applies_to:
      - margin_configurations.lo_compensation
      - lo_comp_reports

  time_sensitive_data:
    description: "Rate sheets only accessible during market hours plus buffer"
    condition: "current_time BETWEEN '06:00' AND '20:00' OR user.role IN ['PRICING_ADMIN', 'SECONDARY_MANAGER']"
    applies_to:
      - rate_sheets
      - real_time_pricing
```

### 2.3 Lock Authorization Levels

```yaml
lock_authorization:
  request_lock:
    required_role: [LOAN_OFFICER, LOCK_DESK, SECONDARY_MANAGER, PRICING_ADMIN]
    additional_checks:
      - loan_assigned_to_user OR user.role IN [LOCK_DESK, SECONDARY_MANAGER]
      - loan_status IN [APPLICATION, PROCESSING, UNDERWRITING]
      - no_active_lock_exists

  confirm_lock:
    required_role: [LOCK_DESK, SECONDARY_MANAGER, PRICING_ADMIN]
    additional_checks:
      - lock_within_confirmation_window OR manager_override
      - rate_sheet_still_valid OR acknowledgment_signed

  extend_lock:
    required_role: [LOCK_DESK, SECONDARY_MANAGER, PRICING_ADMIN]
    approval_requirements:
      standard_extension:  # <= 15 days, first extension
        approver: LOCK_DESK
      extended_extension:  # > 15 days OR 2nd+ extension
        approver: SECONDARY_MANAGER
      fee_waiver:
        approver: SECONDARY_MANAGER
      exceptional:  # > 30 days total
        approver: PRICING_ADMIN

  cancel_lock:
    required_role: [LOAN_OFFICER, LOCK_DESK, SECONDARY_MANAGER, PRICING_ADMIN]
    additional_checks:
      - IF user.role == LOAN_OFFICER: loan_assigned_to_user
      - reason_required
      - IF lock_age > 7_days: manager_notification

  relock:
    required_role: [LOCK_DESK, SECONDARY_MANAGER, PRICING_ADMIN]
    approval_requirements:
      within_relock_window:
        approver: LOCK_DESK
      outside_relock_window:
        approver: SECONDARY_MANAGER
```

---

## 3. Audit Requirements

### 3.1 Mandatory Audit Events

All pricing-related actions must be logged with the following information:

```yaml
audit_events:
  pricing_calculation:
    logged_data:
      - calculation_id
      - loan_id
      - user_id
      - timestamp
      - input_scenario
      - rate_sheet_used
      - all_adjustments_evaluated
      - final_pricing
      - calculation_duration_ms
    retention: 7_years

  lock_request:
    logged_data:
      - lock_id
      - loan_id
      - user_id
      - timestamp
      - requested_rate
      - requested_price
      - scenario_at_request
      - pricing_calculation_id
    retention: 7_years

  lock_confirmation:
    logged_data:
      - lock_id
      - confirmed_by
      - timestamp
      - confirmation_number
      - any_variances_from_request
      - approvals_obtained
    retention: 7_years

  lock_extension:
    logged_data:
      - lock_id
      - extension_id
      - requested_by
      - approved_by
      - extension_days
      - fees
      - fee_waivers
      - approval_justification
    retention: 7_years

  lock_cancellation:
    logged_data:
      - lock_id
      - cancelled_by
      - timestamp
      - reason
      - days_since_lock
      - potential_pair_off_exposure
    retention: 7_years

  margin_change:
    logged_data:
      - configuration_id
      - changed_by
      - timestamp
      - previous_values
      - new_values
      - approval_chain
      - justification
    retention: 7_years

  rate_sheet_import:
    logged_data:
      - import_id
      - rate_sheet_id
      - imported_by
      - source
      - timestamp
      - row_count
      - validation_results
    retention: 7_years

  exception_request:
    logged_data:
      - exception_id
      - loan_id
      - requested_by
      - exception_type
      - requested_value
      - approved_by
      - approval_timestamp
      - justification
    retention: 7_years
```

### 3.2 Audit Log Structure

```json
{
  "auditId": "audit-uuid-001",
  "timestamp": "2025-01-15T15:00:00.123Z",
  "eventType": "LOCK_CONFIRMED",
  "severity": "INFO",
  "actor": {
    "userId": "user-uuid-002",
    "userName": "Sarah LockDesk",
    "role": "LOCK_DESK",
    "ipAddress": "192.168.1.100",
    "userAgent": "Mozilla/5.0...",
    "sessionId": "session-uuid-001"
  },
  "resource": {
    "type": "RATE_LOCK",
    "id": "lock-uuid-001",
    "lockNumber": "LK2501150001"
  },
  "action": {
    "type": "CONFIRM",
    "result": "SUCCESS",
    "details": {
      "confirmationNumber": "FN-2025011500123",
      "noteRate": 6.750,
      "netPrice": 101.750
    }
  },
  "context": {
    "loanId": "loan-uuid-001",
    "loanNumber": "LOAN-2025-001234",
    "branchId": "branch-uuid-001",
    "tenantId": "tenant-001"
  },
  "previousState": {
    "status": "PENDING"
  },
  "newState": {
    "status": "CONFIRMED"
  }
}
```

### 3.3 Audit Report Requirements

```yaml
audit_reports:
  daily_lock_activity:
    frequency: daily
    recipients: [secondary_manager, compliance]
    contents:
      - locks_requested
      - locks_confirmed
      - locks_extended
      - locks_cancelled
      - locks_expired
      - extension_fees_collected
      - fee_waivers_granted

  pricing_exception_report:
    frequency: weekly
    recipients: [compliance, risk_management]
    contents:
      - exceptions_requested
      - exceptions_approved
      - exceptions_denied
      - exception_amounts
      - exceptions_by_lo
      - exceptions_by_branch

  fair_lending_pricing_analysis:
    frequency: monthly
    recipients: [compliance, fair_lending_officer]
    contents:
      - pricing_distribution_by_demographics
      - adjustment_patterns
      - margin_variance_analysis
      - exception_demographics

  compensation_audit:
    frequency: quarterly
    recipients: [compliance, executive]
    contents:
      - compensation_by_lo
      - compensation_changes
      - overrides_and_exceptions
```

---

## 4. Compensation Disclosure Requirements

### 4.1 TILA-RESPA Integrated Disclosure (TRID) Compliance

```yaml
compensation_disclosure:
  loan_estimate:
    section_a_origination_charges:
      - origination_fee
      - points (if borrower-paid)

    section_j_credits:
      - lender_credits (from pricing)

    disclosure_timing:
      - within_3_business_days of application
      - redisclosure_triggers:
        - rate_lock
        - changed_circumstance
        - tolerance_violation

  closing_disclosure:
    section_a_origination_charges:
      - must_match_le (within tolerances)

    section_j_credits:
      - must_match_le (within tolerances)

    tolerance_categories:
      zero_tolerance:
        - lender_fees
      ten_percent_cumulative:
        - services_lender_selects
      no_limit:
        - services_borrower_can_shop
```

### 4.2 Compensation Tracking

```yaml
compensation_tracking:
  requirements:
    - track_all_compensation_to_lo
    - track_all_compensation_from_borrower
    - track_all_lender_credits
    - reconcile_to_disclosed_amounts

  prohibited_practices:
    - steering_based_on_compensation
    - varying_compensation_based_on_terms
    - dual_compensation (borrower and lender paid)

  audit_checkpoints:
    loan_estimate_issuance:
      - verify_compensation_disclosed
      - verify_credits_accurate

    rate_lock:
      - verify_compensation_unchanged (unless valid reason)
      - verify_credits_accurate

    closing:
      - verify_final_matches_disclosed
      - verify_tolerances_met
```

### 4.3 LO Compensation Rules Enforcement

```yaml
lo_compensation_rules:
  rule_1_consistent_compensation:
    description: "Compensation cannot vary based on loan terms"
    enforcement:
      - compensation_rate_fixed per LO
      - no_variation_by_rate
      - no_variation_by_product
      - no_variation_by_loan_amount (except flat fee)

  rule_2_no_dual_compensation:
    description: "LO cannot receive compensation from both borrower and lender"
    enforcement:
      - IF borrower_paid_compensation > 0:
          lender_paid_compensation = 0
      - IF lender_paid_compensation > 0:
          borrower_paid_compensation = 0

  rule_3_no_steering:
    description: "Cannot steer based on compensation"
    enforcement:
      - log_all_options_presented
      - verify_best_interest_disclosure
      - flag_unusual_patterns

  violations:
    detection:
      - automated_compensation_variance_checks
      - pattern_analysis
      - audit_sampling

    response:
      - immediate_alert to compliance
      - transaction_review
      - corrective_action_tracking
```

---

## 5. Data Protection

### 5.1 Encryption Requirements

```yaml
encryption:
  at_rest:
    algorithm: AES-256-GCM
    key_management: AWS_KMS
    encrypted_fields:
      - rate_sheets.pricing_data
      - margin_configurations.all
      - investor_credentials.all
      - lo_compensation.all

  in_transit:
    protocol: TLS_1.3
    certificate_management: auto_renewal
    cipher_suites:
      - TLS_AES_256_GCM_SHA384
      - TLS_CHACHA20_POLY1305_SHA256

  key_rotation:
    encryption_keys: 90_days
    api_keys: 180_days
    certificates: 365_days
```

### 5.2 Data Masking

```yaml
data_masking:
  pricing_data:
    full_access:
      roles: [PRICING_ADMIN, SECONDARY_MANAGER]
    masked_access:
      roles: [LOCK_DESK]
      masking: show_net_price_only

  compensation_data:
    full_access:
      roles: [PRICING_ADMIN, COMPLIANCE_OFFICER]
    masked_access:
      roles: [BRANCH_MANAGER]
      masking: show_totals_only
    no_access:
      roles: [LOAN_OFFICER, PROCESSOR]

  margin_data:
    full_access:
      roles: [PRICING_ADMIN, SECONDARY_MANAGER]
    partial_access:
      roles: [BRANCH_MANAGER]
      visible: own_branch_config_only
    computed_only:
      roles: [LOAN_OFFICER]
      visible: final_price_only
```

### 5.3 PII Protection

```yaml
pii_handling:
  lock_records:
    contains_pii: true
    pii_fields:
      - borrower_name (via loan reference)
      - property_address (via loan reference)

    protection:
      - access_logging
      - encryption_at_rest
      - minimum_necessary_access

  audit_logs:
    contains_pii: true
    pii_fields:
      - user_name
      - ip_address

    protection:
      - encryption_at_rest
      - restricted_access
      - anonymization_after_retention
```

---

## 6. Security Monitoring

### 6.1 Security Events

```yaml
security_monitoring:
  suspicious_activities:
    unusual_pricing_patterns:
      description: "Detect unusual pricing deviations"
      threshold: 2_standard_deviations
      action: alert_compliance

    bulk_rate_access:
      description: "Large volume rate sheet access"
      threshold: 100_requests_per_hour
      action: alert_security

    off_hours_access:
      description: "Access outside business hours"
      threshold: any
      action: log_and_review

    multiple_failed_locks:
      description: "Repeated lock failures"
      threshold: 5_failures_per_hour
      action: temporary_block

    exception_abuse:
      description: "High exception request rate"
      threshold: 10_per_month_per_lo
      action: alert_manager

  real_time_alerts:
    - unauthorized_margin_change
    - rate_sheet_export
    - compensation_modification
    - bulk_lock_cancellation
    - investor_credential_access
```

### 6.2 Intrusion Detection

```yaml
intrusion_detection:
  api_monitoring:
    - rate_limiting_violations
    - authentication_failures
    - authorization_bypasses
    - injection_attempts

  data_exfiltration:
    - large_data_exports
    - unusual_query_patterns
    - off_network_access

  response_procedures:
    level_1_alert:
      action: log_and_notify_security
      response_time: 1_hour

    level_2_alert:
      action: temporary_access_restriction
      response_time: 15_minutes

    level_3_alert:
      action: immediate_lockdown
      response_time: immediate
      notification: security_team, management
```

---

## 7. Compliance Controls

### 7.1 Fair Lending Compliance

```yaml
fair_lending:
  pricing_monitoring:
    description: "Monitor pricing for fair lending compliance"
    checks:
      - pricing_consistency_across_demographics
      - adjustment_application_consistency
      - exception_distribution_analysis

    reporting:
      frequency: monthly
      recipients: [compliance, fair_lending_officer]

  documentation_requirements:
    all_pricing_decisions:
      - documented_basis
      - objective_criteria
      - consistent_application

    exceptions:
      - documented_justification
      - compensating_factors
      - approval_chain

  prohibited_factors:
    never_use_in_pricing:
      - race
      - color
      - religion
      - national_origin
      - sex
      - familial_status
      - disability
      - age (except for legal purposes)
```

### 7.2 UDAAP Compliance

```yaml
udaap_compliance:
  unfair_practices:
    prevention:
      - transparent_pricing
      - disclosed_fees
      - no_hidden_costs

  deceptive_practices:
    prevention:
      - accurate_rate_quotes
      - clear_lock_terms
      - honest_comparisons

  abusive_practices:
    prevention:
      - no_pressure_tactics
      - reasonable_lock_periods
      - fair_extension_policies

  monitoring:
    - pricing_complaint_analysis
    - lock_dispute_tracking
    - customer_feedback_review
```

### 7.3 State-Specific Requirements

```yaml
state_compliance:
  california:
    additional_disclosures:
      - california_finance_lender_law
    compensation_limits: applicable

  new_york:
    banking_department_requirements:
      - additional_rate_lock_disclosures
    cooling_off_periods: applicable

  texas:
    home_equity_restrictions:
      - 80_percent_ltv_cap
      - special_pricing_rules

  monitoring:
    - state_regulation_updates
    - licensing_compliance
    - disclosure_accuracy
```

---

## 8. Incident Response

### 8.1 Pricing Data Breach Response

```yaml
incident_response:
  data_breach:
    immediate_actions:
      - isolate_affected_systems
      - preserve_evidence
      - notify_security_team

    assessment:
      - determine_scope
      - identify_data_exposed
      - assess_impact

    containment:
      - revoke_compromised_credentials
      - patch_vulnerabilities
      - enhance_monitoring

    notification:
      internal:
        - security_team: immediate
        - management: 1_hour
        - legal: 2_hours

      external:
        - regulators: per_requirements
        - affected_parties: per_requirements
        - investors: if_material

    recovery:
      - restore_from_backup
      - verify_data_integrity
      - resume_operations

    post_incident:
      - root_cause_analysis
      - remediation_plan
      - policy_updates
```

### 8.2 Pricing System Outage

```yaml
outage_response:
  detection:
    - automated_monitoring
    - user_reports
    - integration_failures

  immediate_response:
    - switch_to_backup_systems
    - notify_operations
    - communicate_to_users

  manual_procedures:
    rate_locks:
      - manual_lock_confirmation_process
      - phone_confirmation_with_investor
      - paper_trail_documentation

    pricing:
      - use_cached_rate_sheets
      - manual_pricing_calculation
      - increased_validation

  recovery:
    - verify_system_integrity
    - reconcile_manual_transactions
    - resume_automated_operations
```

---

## 9. Third-Party Security

### 9.1 Vendor Security Requirements

```yaml
vendor_security:
  optimal_blue:
    security_requirements:
      - SOC2_Type_II_certification
      - annual_penetration_testing
      - encryption_at_rest_and_transit
      - access_logging

    review_frequency: annual
    data_handling: confidential

  polly:
    security_requirements:
      - SOC2_Type_II_certification
      - api_security_audit
      - data_encryption

    review_frequency: annual

  investors:
    security_requirements:
      - secure_api_connections
      - credential_management
      - audit_trail_sharing

    review_frequency: per_agreement
```

### 9.2 API Security

```yaml
api_security:
  authentication:
    internal: jwt_with_rotation
    external: oauth2_or_mutual_tls

  authorization:
    method: rbac_plus_abac
    validation: every_request

  input_validation:
    - schema_validation
    - injection_prevention
    - rate_limiting

  output_filtering:
    - sensitive_data_redaction
    - response_size_limits
    - error_message_sanitization
```

---

## 10. Security Training

### 10.1 Required Training

```yaml
security_training:
  all_pricing_users:
    courses:
      - data_handling_basics
      - phishing_awareness
      - access_control_policies
    frequency: annual
    verification: quiz

  lock_desk:
    courses:
      - lock_confirmation_procedures
      - fraud_detection
      - audit_compliance
    frequency: annual
    verification: practical_assessment

  pricing_admin:
    courses:
      - advanced_security_controls
      - incident_response
      - vendor_management
    frequency: annual
    verification: certification

  compliance:
    courses:
      - fair_lending_requirements
      - audit_procedures
      - regulatory_updates
    frequency: quarterly
    verification: certification
```

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | Security Architect | Initial specification |
