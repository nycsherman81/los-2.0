# Module 07: Compliance Engine - Data Model Specification

## Document Control

| Field | Value |
|-------|-------|
| Module ID | LOS-MOD-07 |
| Module Name | Compliance Engine |
| Version | 1.0.0 |
| Last Updated | 2025-01-15 |
| Status | Draft |
| Author | Senior Architect |

---

## 1. Overview

The Compliance Engine data model provides comprehensive storage for regulatory compliance tracking, violation management, disclosure timing, fee tolerance monitoring, HMDA reporting, QM/ATR calculations, state-specific requirements, and fair lending analysis. This module is critical for regulatory risk management and examination readiness.

---

## 2. Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                           COMPLIANCE ENGINE DATA MODEL                                    │
└─────────────────────────────────────────────────────────────────────────────────────────┘

                    ┌─────────────────────┐
                    │   compliance_rules   │
                    │   (Rule Definitions) │
                    └──────────┬──────────┘
                               │
                               │ 1:M
                               ▼
┌──────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│    loans     │───▶│  compliance_checks   │───▶│compliance_violations│
│  (External)  │1:M │  (Check Execution)   │1:M │   (Violations)      │
└──────────────┘    └──────────┬──────────┘    └─────────┬───────────┘
                               │                         │
                               │                         │ 1:M
                               │                         ▼
                               │               ┌─────────────────────┐
                               │               │compliance_overrides │
                               │               │   (Exceptions)      │
                               │               └─────────────────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         │                     │                     │
         ▼                     ▼                     ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│  trid_timeline  │  │fee_tolerance_   │  │ qm_calculations │
│   (TRID Track)  │  │   tracking      │  │  (QM/ATR Calc)  │
└─────────────────┘  └─────────────────┘  └─────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                    trid_disclosures                          │
│              (LE/CD Tracking & Versions)                     │
└─────────────────────────────────────────────────────────────┘

┌──────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│    loans     │───▶│     hmda_data       │───▶│  hmda_submissions   │
│  (External)  │1:1 │   (LAR Records)     │M:1 │   (Batch Submit)    │
└──────────────┘    └─────────────────────┘    └─────────────────────┘

┌──────────────┐    ┌─────────────────────┐
│    loans     │───▶│ state_requirements  │
│  (External)  │1:M │  (State Specific)   │
└──────────────┘    └─────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                  fair_lending_analysis                       │
│              (Fair Lending Monitoring)                       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                  compliance_audit_log                        │
│              (Complete Audit Trail)                          │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Table Definitions

### 3.1 compliance_rules

Stores all compliance rule definitions with their logic and thresholds.

```sql
CREATE TABLE compliance_rules (
    -- Primary Key
    rule_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Rule Identification
    rule_code VARCHAR(50) NOT NULL UNIQUE,
    rule_name VARCHAR(200) NOT NULL,
    rule_description TEXT NOT NULL,

    -- Categorization
    regulation_type VARCHAR(50) NOT NULL,
    -- Values: 'TRID', 'RESPA', 'ECOA', 'HMDA', 'QM_ATR', 'FAIR_LENDING',
    --         'STATE', 'HOEPA', 'HPML', 'MLA', 'FLOOD', 'SAFE_ACT', 'OTHER'
    regulation_section VARCHAR(100),
    rule_category VARCHAR(50) NOT NULL,
    -- Values: 'TIMING', 'DISCLOSURE', 'FEE_TOLERANCE', 'DATA_ACCURACY',
    --         'THRESHOLD', 'PROHIBITED_PRACTICE', 'DOCUMENTATION', 'OTHER'

    -- Rule Logic
    rule_logic_type VARCHAR(30) NOT NULL,
    -- Values: 'THRESHOLD', 'TIMING', 'COMPARISON', 'FORMULA', 'PATTERN',
    --         'EXISTENCE', 'COMPOSITE', 'CUSTOM'
    rule_expression JSONB NOT NULL,
    /*
    {
        "logic_type": "THRESHOLD",
        "field": "points_and_fees_percentage",
        "operator": "<=",
        "threshold": 3.0,
        "threshold_type": "PERCENTAGE",
        "conditional_thresholds": [
            {"condition": "loan_amount < 100000", "threshold": 5.0},
            {"condition": "loan_amount >= 100000", "threshold": 3.0}
        ]
    }
    */
    rule_parameters JSONB,
    /*
    {
        "applicable_loan_types": ["CONVENTIONAL", "FHA", "VA"],
        "applicable_property_types": ["SFR", "CONDO", "PUD"],
        "applicable_purposes": ["PURCHASE", "REFINANCE"],
        "excluded_states": [],
        "effective_date": "2021-03-01",
        "expiration_date": null
    }
    */

    -- Severity and Enforcement
    severity_level VARCHAR(20) NOT NULL,
    -- Values: 'CRITICAL', 'HIGH', 'MEDIUM', 'LOW', 'INFORMATIONAL'
    violation_type VARCHAR(30) NOT NULL,
    -- Values: 'HARD_STOP', 'WARNING', 'MONITORING', 'ADVISORY'
    auto_fail_loan BOOLEAN DEFAULT FALSE,
    requires_override BOOLEAN DEFAULT TRUE,
    override_level_required VARCHAR(30),
    -- Values: 'PROCESSOR', 'UNDERWRITER', 'MANAGER', 'COMPLIANCE_OFFICER',
    --         'SENIOR_MANAGEMENT', 'NOT_OVERRIDABLE'

    -- Penalties and Risk
    potential_penalty_amount DECIMAL(15,2),
    regulatory_citation TEXT,
    cfpb_exam_manual_reference VARCHAR(200),
    risk_weight DECIMAL(5,2) DEFAULT 1.0,

    -- Remediation
    remediation_guidance TEXT,
    auto_remediation_possible BOOLEAN DEFAULT FALSE,
    auto_remediation_action VARCHAR(100),

    -- Status and Versioning
    is_active BOOLEAN DEFAULT TRUE,
    effective_date DATE NOT NULL,
    expiration_date DATE,
    version_number INTEGER DEFAULT 1,
    previous_version_id UUID REFERENCES compliance_rules(rule_id),

    -- State-Specific
    state_code CHAR(2),
    is_federal_rule BOOLEAN DEFAULT TRUE,
    state_preemption_allowed BOOLEAN DEFAULT FALSE,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_regulation_type CHECK (
        regulation_type IN ('TRID', 'RESPA', 'ECOA', 'HMDA', 'QM_ATR',
                           'FAIR_LENDING', 'STATE', 'HOEPA', 'HPML',
                           'MLA', 'FLOOD', 'SAFE_ACT', 'OTHER')
    ),
    CONSTRAINT chk_severity_level CHECK (
        severity_level IN ('CRITICAL', 'HIGH', 'MEDIUM', 'LOW', 'INFORMATIONAL')
    ),
    CONSTRAINT chk_violation_type CHECK (
        violation_type IN ('HARD_STOP', 'WARNING', 'MONITORING', 'ADVISORY')
    ),
    CONSTRAINT chk_effective_dates CHECK (
        expiration_date IS NULL OR expiration_date >= effective_date
    )
);

-- Indexes
CREATE INDEX idx_compliance_rules_regulation ON compliance_rules(regulation_type);
CREATE INDEX idx_compliance_rules_category ON compliance_rules(rule_category);
CREATE INDEX idx_compliance_rules_active ON compliance_rules(is_active, effective_date);
CREATE INDEX idx_compliance_rules_state ON compliance_rules(state_code) WHERE state_code IS NOT NULL;
CREATE INDEX idx_compliance_rules_severity ON compliance_rules(severity_level);
CREATE INDEX idx_compliance_rules_code ON compliance_rules(rule_code);
CREATE INDEX idx_compliance_rules_expression ON compliance_rules USING GIN(rule_expression);
```

### 3.2 compliance_checks

Records all compliance check executions against loans.

```sql
CREATE TABLE compliance_checks (
    -- Primary Key
    check_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Loan Reference
    loan_id UUID NOT NULL,
    loan_number VARCHAR(50) NOT NULL,
    application_id UUID,

    -- Check Identification
    check_type VARCHAR(50) NOT NULL,
    -- Values: 'FULL_COMPLIANCE', 'TRID_TIMING', 'FEE_TOLERANCE', 'QM_ATR',
    --         'STATE_SPECIFIC', 'FAIR_LENDING', 'HMDA_VALIDATION',
    --         'PRE_CLOSING', 'POST_CLOSING', 'SINGLE_RULE', 'CUSTOM'
    check_trigger VARCHAR(50) NOT NULL,
    -- Values: 'MANUAL', 'APPLICATION_RECEIVED', 'LOAN_SUBMITTED',
    --         'UNDERWRITING_DECISION', 'DISCLOSURE_GENERATED',
    --         'PRE_CLOSING', 'POST_CLOSING', 'MILESTONE', 'SCHEDULED', 'API'
    check_milestone VARCHAR(50),

    -- Execution Details
    check_started_at TIMESTAMP WITH TIME ZONE NOT NULL,
    check_completed_at TIMESTAMP WITH TIME ZONE,
    execution_duration_ms INTEGER,
    rules_checked_count INTEGER DEFAULT 0,

    -- Results Summary
    overall_status VARCHAR(30) NOT NULL,
    -- Values: 'PASSED', 'FAILED', 'WARNING', 'PENDING', 'ERROR', 'IN_PROGRESS'
    critical_violations_count INTEGER DEFAULT 0,
    high_violations_count INTEGER DEFAULT 0,
    medium_violations_count INTEGER DEFAULT 0,
    low_violations_count INTEGER DEFAULT 0,
    total_violations_count INTEGER DEFAULT 0,
    warnings_count INTEGER DEFAULT 0,

    -- Override Status
    has_unresolved_violations BOOLEAN DEFAULT FALSE,
    all_violations_overridden BOOLEAN DEFAULT FALSE,

    -- Loan Snapshot (for audit purposes)
    loan_snapshot JSONB NOT NULL,
    /*
    {
        "loan_amount": 350000.00,
        "interest_rate": 6.75,
        "loan_type": "CONVENTIONAL",
        "property_state": "CA",
        "property_type": "SFR",
        "occupancy_type": "PRIMARY",
        "loan_purpose": "PURCHASE",
        "borrower_credit_score": 720,
        "dti_ratio": 38.5,
        "ltv_ratio": 80.0,
        "points_and_fees": 5250.00
    }
    */

    -- Check Configuration
    rules_version_date DATE,
    included_regulations JSONB,
    excluded_rules JSONB,
    check_parameters JSONB,

    -- Error Handling
    error_message TEXT,
    error_details JSONB,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_check_type CHECK (
        check_type IN ('FULL_COMPLIANCE', 'TRID_TIMING', 'FEE_TOLERANCE',
                      'QM_ATR', 'STATE_SPECIFIC', 'FAIR_LENDING',
                      'HMDA_VALIDATION', 'PRE_CLOSING', 'POST_CLOSING',
                      'SINGLE_RULE', 'CUSTOM')
    ),
    CONSTRAINT chk_overall_status CHECK (
        overall_status IN ('PASSED', 'FAILED', 'WARNING', 'PENDING',
                          'ERROR', 'IN_PROGRESS')
    )
);

-- Indexes
CREATE INDEX idx_compliance_checks_loan ON compliance_checks(loan_id);
CREATE INDEX idx_compliance_checks_loan_number ON compliance_checks(loan_number);
CREATE INDEX idx_compliance_checks_type ON compliance_checks(check_type);
CREATE INDEX idx_compliance_checks_status ON compliance_checks(overall_status);
CREATE INDEX idx_compliance_checks_date ON compliance_checks(check_started_at);
CREATE INDEX idx_compliance_checks_trigger ON compliance_checks(check_trigger);
CREATE INDEX idx_compliance_checks_violations ON compliance_checks(has_unresolved_violations)
    WHERE has_unresolved_violations = TRUE;
CREATE INDEX idx_compliance_checks_snapshot ON compliance_checks USING GIN(loan_snapshot);

-- Partitioning by month for performance
-- CREATE TABLE compliance_checks_y2025m01 PARTITION OF compliance_checks
--     FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
```

### 3.3 compliance_violations

Stores all compliance violations detected during checks.

```sql
CREATE TABLE compliance_violations (
    -- Primary Key
    violation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    check_id UUID NOT NULL REFERENCES compliance_checks(check_id),
    rule_id UUID NOT NULL REFERENCES compliance_rules(rule_id),
    loan_id UUID NOT NULL,

    -- Violation Details
    violation_code VARCHAR(100) NOT NULL,
    violation_description TEXT NOT NULL,

    -- Categorization
    regulation_type VARCHAR(50) NOT NULL,
    severity_level VARCHAR(20) NOT NULL,
    violation_type VARCHAR(30) NOT NULL,

    -- Values at Time of Violation
    expected_value TEXT,
    actual_value TEXT,
    threshold_value TEXT,
    variance_amount DECIMAL(15,4),
    variance_percentage DECIMAL(10,4),

    -- Violation Context
    violation_context JSONB NOT NULL,
    /*
    {
        "field_name": "points_and_fees_percentage",
        "field_path": "loan.fees.total_points_and_fees",
        "calculation_details": {
            "loan_amount": 350000.00,
            "points_and_fees": 12500.00,
            "percentage": 3.57,
            "threshold": 3.00
        },
        "related_fields": ["origination_fee", "broker_compensation", "discount_points"]
    }
    */

    -- Regulatory Citation
    regulatory_citation TEXT,
    cfpb_reference VARCHAR(200),
    statute_reference VARCHAR(200),

    -- Risk Assessment
    risk_score DECIMAL(5,2),
    potential_penalty DECIMAL(15,2),
    consumer_harm_indicator BOOLEAN DEFAULT FALSE,
    pattern_violation BOOLEAN DEFAULT FALSE,

    -- Status and Resolution
    status VARCHAR(30) NOT NULL DEFAULT 'OPEN',
    -- Values: 'OPEN', 'UNDER_REVIEW', 'OVERRIDE_REQUESTED', 'OVERRIDDEN',
    --         'REMEDIATED', 'ESCALATED', 'CLOSED', 'FALSE_POSITIVE'
    resolution_type VARCHAR(30),
    -- Values: 'OVERRIDE', 'REMEDIATION', 'RESCISSION', 'ESCALATION',
    --         'FALSE_POSITIVE', 'AUTO_CLEARED'
    resolution_date TIMESTAMP WITH TIME ZONE,
    resolution_notes TEXT,
    resolved_by UUID,

    -- Override Reference
    override_id UUID,

    -- Remediation Tracking
    remediation_required BOOLEAN DEFAULT FALSE,
    remediation_deadline TIMESTAMP WITH TIME ZONE,
    remediation_action TEXT,
    remediation_completed_at TIMESTAMP WITH TIME ZONE,

    -- Notification Tracking
    notifications_sent JSONB DEFAULT '[]',
    escalation_level INTEGER DEFAULT 0,
    last_escalation_at TIMESTAMP WITH TIME ZONE,

    -- Audit Fields
    detected_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID,

    -- Constraints
    CONSTRAINT chk_violation_status CHECK (
        status IN ('OPEN', 'UNDER_REVIEW', 'OVERRIDE_REQUESTED', 'OVERRIDDEN',
                  'REMEDIATED', 'ESCALATED', 'CLOSED', 'FALSE_POSITIVE')
    ),
    CONSTRAINT chk_violation_severity CHECK (
        severity_level IN ('CRITICAL', 'HIGH', 'MEDIUM', 'LOW', 'INFORMATIONAL')
    )
);

-- Indexes
CREATE INDEX idx_violations_check ON compliance_violations(check_id);
CREATE INDEX idx_violations_rule ON compliance_violations(rule_id);
CREATE INDEX idx_violations_loan ON compliance_violations(loan_id);
CREATE INDEX idx_violations_status ON compliance_violations(status);
CREATE INDEX idx_violations_severity ON compliance_violations(severity_level);
CREATE INDEX idx_violations_regulation ON compliance_violations(regulation_type);
CREATE INDEX idx_violations_detected ON compliance_violations(detected_at);
CREATE INDEX idx_violations_open ON compliance_violations(loan_id, status)
    WHERE status IN ('OPEN', 'UNDER_REVIEW', 'OVERRIDE_REQUESTED');
CREATE INDEX idx_violations_remediation ON compliance_violations(remediation_deadline)
    WHERE remediation_required = TRUE AND remediation_completed_at IS NULL;
CREATE INDEX idx_violations_context ON compliance_violations USING GIN(violation_context);
```

### 3.4 compliance_overrides

Stores approved exceptions and override decisions.

```sql
CREATE TABLE compliance_overrides (
    -- Primary Key
    override_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    violation_id UUID NOT NULL REFERENCES compliance_violations(violation_id),
    rule_id UUID NOT NULL REFERENCES compliance_rules(rule_id),
    loan_id UUID NOT NULL,

    -- Override Request
    override_request_date TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    requested_by UUID NOT NULL,
    requestor_role VARCHAR(50) NOT NULL,
    request_justification TEXT NOT NULL,
    supporting_documentation JSONB,
    /*
    {
        "documents": [
            {
                "document_id": "doc-123",
                "document_type": "CHANGED_CIRCUMSTANCE",
                "description": "Rate lock extension due to seller delay"
            }
        ],
        "emails": ["email-456"],
        "notes": ["Additional context..."]
    }
    */

    -- Override Type
    override_type VARCHAR(50) NOT NULL,
    -- Values: 'BUSINESS_JUSTIFICATION', 'CHANGED_CIRCUMSTANCE', 'BORROWER_REQUEST',
    --         'REGULATORY_EXCEPTION', 'DATA_CORRECTION', 'SYSTEM_ERROR',
    --         'TIMING_WAIVER', 'COMPENSATING_FACTOR', 'OTHER'

    -- Approval Workflow
    approval_status VARCHAR(30) NOT NULL DEFAULT 'PENDING',
    -- Values: 'PENDING', 'APPROVED', 'DENIED', 'EXPIRED', 'WITHDRAWN', 'ESCALATED'
    required_approval_level VARCHAR(30) NOT NULL,
    current_approval_level VARCHAR(30),

    -- Approval Chain
    approval_chain JSONB NOT NULL DEFAULT '[]',
    /*
    [
        {
            "level": 1,
            "role": "COMPLIANCE_ANALYST",
            "approver_id": "user-123",
            "approver_name": "John Smith",
            "decision": "APPROVED",
            "decision_date": "2025-01-15T10:30:00Z",
            "comments": "Valid changed circumstance"
        },
        {
            "level": 2,
            "role": "COMPLIANCE_OFFICER",
            "approver_id": null,
            "decision": null,
            "decision_date": null,
            "comments": null
        }
    ]
    */

    -- Final Decision
    final_decision VARCHAR(20),
    final_decision_date TIMESTAMP WITH TIME ZONE,
    final_approver_id UUID,
    final_approver_name VARCHAR(200),
    final_approver_role VARCHAR(50),
    denial_reason TEXT,

    -- Conditions
    override_conditions JSONB,
    /*
    {
        "conditions": [
            "Borrower acknowledgment must be obtained",
            "Must close within 7 days"
        ],
        "expiration_date": "2025-01-30",
        "monitoring_required": true
    }
    */
    conditions_met BOOLEAN DEFAULT FALSE,
    conditions_verification_date TIMESTAMP WITH TIME ZONE,
    conditions_verified_by UUID,

    -- Risk Assessment
    risk_acceptance_statement TEXT,
    residual_risk_level VARCHAR(20),
    compensating_controls JSONB,

    -- Regulatory Reporting
    reportable_to_regulator BOOLEAN DEFAULT FALSE,
    regulatory_notification_required BOOLEAN DEFAULT FALSE,
    regulatory_notification_sent BOOLEAN DEFAULT FALSE,
    regulatory_notification_date TIMESTAMP WITH TIME ZONE,

    -- Validity
    effective_date TIMESTAMP WITH TIME ZONE,
    expiration_date TIMESTAMP WITH TIME ZONE,
    is_one_time_use BOOLEAN DEFAULT TRUE,
    times_used INTEGER DEFAULT 0,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_override_approval_status CHECK (
        approval_status IN ('PENDING', 'APPROVED', 'DENIED', 'EXPIRED',
                           'WITHDRAWN', 'ESCALATED')
    ),
    CONSTRAINT chk_override_type CHECK (
        override_type IN ('BUSINESS_JUSTIFICATION', 'CHANGED_CIRCUMSTANCE',
                         'BORROWER_REQUEST', 'REGULATORY_EXCEPTION',
                         'DATA_CORRECTION', 'SYSTEM_ERROR', 'TIMING_WAIVER',
                         'COMPENSATING_FACTOR', 'OTHER')
    )
);

-- Indexes
CREATE INDEX idx_overrides_violation ON compliance_overrides(violation_id);
CREATE INDEX idx_overrides_rule ON compliance_overrides(rule_id);
CREATE INDEX idx_overrides_loan ON compliance_overrides(loan_id);
CREATE INDEX idx_overrides_status ON compliance_overrides(approval_status);
CREATE INDEX idx_overrides_pending ON compliance_overrides(approval_status, current_approval_level)
    WHERE approval_status = 'PENDING';
CREATE INDEX idx_overrides_type ON compliance_overrides(override_type);
CREATE INDEX idx_overrides_date ON compliance_overrides(override_request_date);
CREATE INDEX idx_overrides_expiration ON compliance_overrides(expiration_date)
    WHERE approval_status = 'APPROVED';
```

### 3.5 trid_timeline

Tracks TRID disclosure timing requirements.

```sql
CREATE TABLE trid_timeline (
    -- Primary Key
    timeline_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Loan Reference
    loan_id UUID NOT NULL,
    loan_number VARCHAR(50) NOT NULL,
    application_id UUID NOT NULL,

    -- Application Receipt
    application_date DATE NOT NULL,
    application_receipt_timestamp TIMESTAMP WITH TIME ZONE NOT NULL,
    application_complete BOOLEAN DEFAULT FALSE,
    application_complete_date DATE,

    -- Loan Estimate (LE) Timing
    le_required_by_date DATE NOT NULL,
    -- Must be within 3 business days of application
    initial_le_issued_date DATE,
    initial_le_issued_timestamp TIMESTAMP WITH TIME ZONE,
    initial_le_delivery_method VARCHAR(30),
    -- Values: 'MAIL', 'EMAIL', 'HAND_DELIVERY', 'COURIER'
    initial_le_delivery_date DATE,
    initial_le_received_date DATE,
    -- If mailed, add 3 business days for receipt
    initial_le_compliant BOOLEAN,
    initial_le_violation_reason TEXT,

    -- LE Revisions
    le_revision_count INTEGER DEFAULT 0,
    latest_le_date DATE,
    latest_le_timestamp TIMESTAMP WITH TIME ZONE,

    -- Intent to Proceed
    intent_to_proceed_date DATE,
    intent_to_proceed_timestamp TIMESTAMP WITH TIME ZONE,
    intent_to_proceed_method VARCHAR(50),
    -- Values: 'VERBAL', 'WRITTEN', 'ELECTRONIC', 'FEE_PAYMENT'
    intent_to_proceed_documented BOOLEAN DEFAULT FALSE,

    -- Rate Lock
    rate_lock_date DATE,
    rate_lock_timestamp TIMESTAMP WITH TIME ZONE,
    rate_lock_expiration_date DATE,
    rate_lock_extended BOOLEAN DEFAULT FALSE,
    rate_lock_extension_count INTEGER DEFAULT 0,

    -- Closing Disclosure (CD) Timing
    scheduled_closing_date DATE,
    cd_required_by_date DATE,
    -- Must be 3 business days before closing
    initial_cd_issued_date DATE,
    initial_cd_issued_timestamp TIMESTAMP WITH TIME ZONE,
    initial_cd_delivery_method VARCHAR(30),
    initial_cd_delivery_date DATE,
    initial_cd_received_date DATE,
    earliest_closing_date DATE,
    -- Calculated based on receipt date + 3 business days waiting period
    initial_cd_compliant BOOLEAN,
    initial_cd_violation_reason TEXT,

    -- CD Revisions
    cd_revision_count INTEGER DEFAULT 0,
    latest_cd_date DATE,
    latest_cd_timestamp TIMESTAMP WITH TIME ZONE,

    -- Waiting Period Waivers
    waiting_period_waived BOOLEAN DEFAULT FALSE,
    waiver_type VARCHAR(50),
    -- Values: 'BONA_FIDE_EMERGENCY', 'NOT_WAIVED'
    waiver_documentation_id UUID,
    waiver_date DATE,

    -- Actual Closing
    actual_closing_date DATE,
    actual_closing_timestamp TIMESTAMP WITH TIME ZONE,
    closing_compliant BOOLEAN,
    closing_violation_reason TEXT,

    -- Changed Circumstances
    changed_circumstances JSONB DEFAULT '[]',
    /*
    [
        {
            "id": "cc-001",
            "type": "RATE_LOCK_EXTENSION",
            "date": "2025-01-10",
            "description": "Borrower requested rate lock extension",
            "triggered_revised_le": true,
            "revised_le_date": "2025-01-11",
            "within_tolerance": true,
            "documentation": ["doc-123"]
        }
    ]
    */

    -- Rescission Period (Refinances)
    is_refinance BOOLEAN DEFAULT FALSE,
    rescission_period_applies BOOLEAN DEFAULT FALSE,
    rescission_period_start DATE,
    rescission_period_end DATE,
    rescission_right_waived BOOLEAN DEFAULT FALSE,
    rescission_waiver_documentation_id UUID,

    -- Business Day Tracking
    business_days_config JSONB,
    /*
    {
        "federal_holidays_observed": ["2025-01-01", "2025-01-20"],
        "company_closures": [],
        "saturday_is_business_day": false,
        "sunday_is_business_day": false
    }
    */

    -- Overall Timeline Status
    timeline_status VARCHAR(30) NOT NULL DEFAULT 'IN_PROGRESS',
    -- Values: 'IN_PROGRESS', 'COMPLIANT', 'VIOLATION', 'CLOSED'

    -- Compliance Summary
    total_violations INTEGER DEFAULT 0,
    critical_violations INTEGER DEFAULT 0,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_timeline_status CHECK (
        timeline_status IN ('IN_PROGRESS', 'COMPLIANT', 'VIOLATION', 'CLOSED')
    ),
    CONSTRAINT chk_delivery_method CHECK (
        initial_le_delivery_method IS NULL OR
        initial_le_delivery_method IN ('MAIL', 'EMAIL', 'HAND_DELIVERY', 'COURIER')
    )
);

-- Indexes
CREATE INDEX idx_trid_timeline_loan ON trid_timeline(loan_id);
CREATE INDEX idx_trid_timeline_loan_number ON trid_timeline(loan_number);
CREATE INDEX idx_trid_timeline_app_date ON trid_timeline(application_date);
CREATE INDEX idx_trid_timeline_status ON trid_timeline(timeline_status);
CREATE INDEX idx_trid_timeline_le_required ON trid_timeline(le_required_by_date);
CREATE INDEX idx_trid_timeline_cd_required ON trid_timeline(cd_required_by_date);
CREATE INDEX idx_trid_timeline_closing ON trid_timeline(scheduled_closing_date);
CREATE INDEX idx_trid_timeline_violations ON trid_timeline(loan_id)
    WHERE total_violations > 0;
```

### 3.6 trid_disclosures

Tracks individual LE and CD disclosures with versions.

```sql
CREATE TABLE trid_disclosures (
    -- Primary Key
    disclosure_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    timeline_id UUID NOT NULL REFERENCES trid_timeline(timeline_id),
    loan_id UUID NOT NULL,

    -- Disclosure Identification
    disclosure_type VARCHAR(20) NOT NULL,
    -- Values: 'LOAN_ESTIMATE', 'CLOSING_DISCLOSURE'
    disclosure_version INTEGER NOT NULL,
    is_initial BOOLEAN NOT NULL,
    is_final BOOLEAN DEFAULT FALSE,

    -- Document Reference
    document_id UUID NOT NULL,
    document_version VARCHAR(20),

    -- Issuance Details
    issued_date DATE NOT NULL,
    issued_timestamp TIMESTAMP WITH TIME ZONE NOT NULL,
    issued_by UUID NOT NULL,

    -- Delivery Details
    delivery_method VARCHAR(30) NOT NULL,
    delivery_date DATE NOT NULL,
    delivery_timestamp TIMESTAMP WITH TIME ZONE,
    delivery_tracking_number VARCHAR(100),

    -- Receipt Tracking
    presumed_receipt_date DATE NOT NULL,
    actual_receipt_date DATE,
    receipt_confirmed BOOLEAN DEFAULT FALSE,
    receipt_confirmed_method VARCHAR(50),
    -- Values: 'E_CONSENT_ACKNOWLEDGMENT', 'SIGNED_DOCUMENT', 'VERBAL', 'TRACKING'

    -- Changed Circumstance (for revisions)
    changed_circumstance_id VARCHAR(50),
    revision_reason VARCHAR(100),
    -- Values: 'CHANGED_CIRCUMSTANCE', 'BORROWER_REQUESTED_CHANGE',
    --         'RATE_LOCK', 'TOLERANCE_CURE', 'CORRECTION', 'CLERICAL_ERROR'
    revision_description TEXT,

    -- Fee Snapshot
    total_loan_costs DECIMAL(15,2),
    total_other_costs DECIMAL(15,2),
    total_closing_costs DECIMAL(15,2),
    lender_credits DECIMAL(15,2),
    cash_to_close DECIMAL(15,2),
    apr DECIMAL(8,5),

    -- Detailed Fee Breakdown
    fee_breakdown JSONB NOT NULL,
    /*
    {
        "a_origination_charges": {
            "total": 2500.00,
            "items": [
                {"description": "Origination fee", "amount": 1500.00, "tolerance": "ZERO"},
                {"description": "Discount points", "amount": 1000.00, "tolerance": "ZERO"}
            ]
        },
        "b_services_borrower_cannot_shop": {
            "total": 1200.00,
            "items": [
                {"description": "Appraisal", "amount": 650.00, "tolerance": "TEN_PERCENT"},
                {"description": "Credit report", "amount": 50.00, "tolerance": "TEN_PERCENT"}
            ]
        },
        "c_services_borrower_can_shop": {...},
        "d_total_loan_costs": 3700.00,
        "e_taxes_and_government": {...},
        "f_prepaids": {...},
        "g_initial_escrow": {...},
        "h_other": {...}
    }
    */

    -- Tolerance Category Totals
    zero_tolerance_total DECIMAL(15,2),
    ten_percent_tolerance_total DECIMAL(15,2),
    unlimited_tolerance_total DECIMAL(15,2),

    -- Compliance Status
    compliance_status VARCHAR(30) NOT NULL DEFAULT 'PENDING',
    -- Values: 'PENDING', 'COMPLIANT', 'VIOLATION', 'CURED'
    compliance_notes TEXT,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_disclosure_type CHECK (
        disclosure_type IN ('LOAN_ESTIMATE', 'CLOSING_DISCLOSURE')
    ),
    CONSTRAINT chk_delivery_method CHECK (
        delivery_method IN ('MAIL', 'EMAIL', 'HAND_DELIVERY', 'COURIER')
    ),
    CONSTRAINT unique_disclosure_version UNIQUE (loan_id, disclosure_type, disclosure_version)
);

-- Indexes
CREATE INDEX idx_trid_disclosures_timeline ON trid_disclosures(timeline_id);
CREATE INDEX idx_trid_disclosures_loan ON trid_disclosures(loan_id);
CREATE INDEX idx_trid_disclosures_type ON trid_disclosures(disclosure_type);
CREATE INDEX idx_trid_disclosures_issued ON trid_disclosures(issued_date);
CREATE INDEX idx_trid_disclosures_status ON trid_disclosures(compliance_status);
CREATE INDEX idx_trid_disclosures_fees ON trid_disclosures USING GIN(fee_breakdown);
```

### 3.7 fee_tolerance_tracking

Tracks fee tolerance compliance throughout the loan process.

```sql
CREATE TABLE fee_tolerance_tracking (
    -- Primary Key
    tracking_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Loan Reference
    loan_id UUID NOT NULL,
    loan_number VARCHAR(50) NOT NULL,

    -- Disclosure References
    initial_le_id UUID NOT NULL REFERENCES trid_disclosures(disclosure_id),
    final_cd_id UUID REFERENCES trid_disclosures(disclosure_id),
    comparison_cd_id UUID REFERENCES trid_disclosures(disclosure_id),

    -- Comparison Dates
    comparison_date DATE NOT NULL,
    initial_le_date DATE NOT NULL,
    final_cd_date DATE,

    -- Zero Tolerance (Section A - Origination + Borrower Cannot Shop)
    zero_tolerance_le_total DECIMAL(15,2) NOT NULL,
    zero_tolerance_cd_total DECIMAL(15,2),
    zero_tolerance_variance DECIMAL(15,2),
    zero_tolerance_compliant BOOLEAN,
    zero_tolerance_items JSONB NOT NULL,
    /*
    {
        "items": [
            {
                "fee_code": "ORIG001",
                "description": "Origination Fee",
                "le_amount": 1500.00,
                "cd_amount": 1500.00,
                "variance": 0.00,
                "compliant": true,
                "tolerance_category": "ZERO"
            },
            {
                "fee_code": "APPR001",
                "description": "Appraisal Fee",
                "le_amount": 650.00,
                "cd_amount": 700.00,
                "variance": 50.00,
                "compliant": false,
                "tolerance_category": "ZERO",
                "provider_selected_by": "LENDER"
            }
        ],
        "total_variance": 50.00,
        "tolerance_exceeded": true
    }
    */

    -- Ten Percent Tolerance (Section B - Services borrower cannot shop + Recording)
    ten_percent_tolerance_le_total DECIMAL(15,2) NOT NULL,
    ten_percent_tolerance_cd_total DECIMAL(15,2),
    ten_percent_tolerance_variance DECIMAL(15,2),
    ten_percent_tolerance_percentage DECIMAL(6,3),
    ten_percent_tolerance_compliant BOOLEAN,
    ten_percent_tolerance_items JSONB NOT NULL,
    /*
    {
        "items": [
            {
                "fee_code": "TITLE001",
                "description": "Title Search",
                "le_amount": 400.00,
                "cd_amount": 425.00,
                "variance": 25.00,
                "tolerance_category": "TEN_PERCENT"
            }
        ],
        "total_le": 1500.00,
        "total_cd": 1575.00,
        "total_variance": 75.00,
        "variance_percentage": 5.0,
        "threshold": 10.0,
        "tolerance_exceeded": false
    }
    */

    -- No Tolerance Limit (Section C - Services borrower can shop + Prepaids + Insurance)
    unlimited_tolerance_le_total DECIMAL(15,2) NOT NULL,
    unlimited_tolerance_cd_total DECIMAL(15,2),
    unlimited_tolerance_variance DECIMAL(15,2),
    unlimited_tolerance_items JSONB NOT NULL,
    /*
    {
        "items": [
            {
                "fee_code": "INS001",
                "description": "Homeowners Insurance Premium",
                "le_amount": 1200.00,
                "cd_amount": 1450.00,
                "variance": 250.00,
                "tolerance_category": "UNLIMITED"
            }
        ],
        "total_variance": 250.00,
        "note": "No tolerance limit applies to these fees"
    }
    */

    -- Overall Tolerance Summary
    overall_compliant BOOLEAN,
    tolerance_cure_required BOOLEAN DEFAULT FALSE,
    tolerance_cure_amount DECIMAL(15,2),

    -- Changed Circumstances Impact
    changed_circumstances_applied JSONB DEFAULT '[]',
    /*
    [
        {
            "id": "cc-001",
            "type": "RATE_LOCK",
            "date": "2025-01-10",
            "fees_reset": ["ORIG001", "DISC001"],
            "new_baseline_le_id": "le-v2-uuid"
        }
    ]
    */
    adjusted_baseline_le_id UUID,

    -- Tolerance Cure (if required)
    cure_applied BOOLEAN DEFAULT FALSE,
    cure_amount DECIMAL(15,2),
    cure_date DATE,
    cure_method VARCHAR(50),
    -- Values: 'LENDER_CREDIT', 'FEE_REDUCTION', 'REFUND_AFTER_CLOSING'
    cure_applied_to JSONB,
    /*
    {
        "method": "LENDER_CREDIT",
        "amount": 50.00,
        "line_item": "Lender Credit for Tolerance Cure",
        "cd_section": "J"
    }
    */

    -- Audit Trail
    comparison_history JSONB DEFAULT '[]',
    /*
    [
        {
            "comparison_date": "2025-01-15",
            "le_version": 1,
            "cd_version": null,
            "zero_variance": 0.00,
            "ten_percent_variance": 0.00,
            "compliant": true
        },
        {
            "comparison_date": "2025-01-25",
            "le_version": 2,
            "cd_version": 1,
            "zero_variance": 50.00,
            "ten_percent_variance": 75.00,
            "compliant": false
        }
    ]
    */

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL
);

-- Indexes
CREATE INDEX idx_fee_tolerance_loan ON fee_tolerance_tracking(loan_id);
CREATE INDEX idx_fee_tolerance_loan_number ON fee_tolerance_tracking(loan_number);
CREATE INDEX idx_fee_tolerance_le ON fee_tolerance_tracking(initial_le_id);
CREATE INDEX idx_fee_tolerance_cd ON fee_tolerance_tracking(final_cd_id);
CREATE INDEX idx_fee_tolerance_compliant ON fee_tolerance_tracking(overall_compliant);
CREATE INDEX idx_fee_tolerance_cure ON fee_tolerance_tracking(loan_id)
    WHERE tolerance_cure_required = TRUE;
CREATE INDEX idx_fee_tolerance_zero ON fee_tolerance_tracking USING GIN(zero_tolerance_items);
CREATE INDEX idx_fee_tolerance_ten ON fee_tolerance_tracking USING GIN(ten_percent_tolerance_items);
```

### 3.8 hmda_data

Stores HMDA LAR (Loan Application Register) data for each application.

```sql
CREATE TABLE hmda_data (
    -- Primary Key
    hmda_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Loan Reference
    loan_id UUID NOT NULL,
    loan_number VARCHAR(50) NOT NULL,
    application_id UUID NOT NULL,

    -- HMDA Reporting Status
    hmda_reportable BOOLEAN NOT NULL DEFAULT TRUE,
    exclusion_reason VARCHAR(100),
    -- Values: 'NOT_DWELLING_SECURED', 'BUSINESS_PURPOSE', 'TEMPORARY_FINANCING',
    --         'PURCHASED_LOAN', 'ASSET_SIZE_EXEMPTION', 'LOAN_VOLUME_EXEMPTION'

    -- Universal Loan Identifier (ULI)
    uli VARCHAR(45) NOT NULL,
    lei VARCHAR(20) NOT NULL, -- Legal Entity Identifier
    uli_check_digit CHAR(2),

    -- Application Identifiers
    application_date DATE NOT NULL,
    action_taken INTEGER NOT NULL,
    -- 1=Originated, 2=Approved not accepted, 3=Denied, 4=Withdrawn,
    -- 5=Incomplete, 6=Purchased, 7=Preapproval denied, 8=Preapproval approved
    action_taken_date DATE NOT NULL,

    -- Loan Information
    loan_type INTEGER NOT NULL,
    -- 1=Conventional, 2=FHA, 3=VA, 4=USDA
    loan_purpose INTEGER NOT NULL,
    -- 1=Purchase, 2=Refinance, 31=Cash-out refinance, 32=Other, 4=Home improvement, 5=Not applicable
    preapproval INTEGER NOT NULL,
    -- 1=Requested, 2=Not requested

    -- Loan Amount and Terms
    loan_amount DECIMAL(15,2) NOT NULL,
    combined_loan_to_value_ratio DECIMAL(6,3),
    interest_rate DECIMAL(8,5),
    rate_spread DECIMAL(6,3),
    hoepa_status INTEGER NOT NULL,
    -- 1=High-cost, 2=Not high-cost, 3=Not applicable
    lien_status INTEGER NOT NULL,
    -- 1=First lien, 2=Subordinate lien

    -- Loan Features
    loan_term INTEGER, -- In months
    introductory_rate_period VARCHAR(10),
    balloon_payment INTEGER,
    interest_only_payments INTEGER,
    negative_amortization INTEGER,
    other_non_amortizing_features INTEGER,

    -- Property Information
    property_type INTEGER NOT NULL,
    -- 1=SFR, 2=Manufactured, 3=Multifamily
    manufactured_home_secured_property_type INTEGER,
    manufactured_home_land_property_interest INTEGER,
    total_units INTEGER NOT NULL,
    multifamily_affordable_units VARCHAR(10),

    -- Property Location (Census Geography)
    property_state VARCHAR(2) NOT NULL,
    property_county VARCHAR(5) NOT NULL,
    property_census_tract VARCHAR(11) NOT NULL,
    property_street_address TEXT,
    property_city VARCHAR(100),
    property_zip VARCHAR(10),

    -- Applicant Demographics
    applicant_ethnicity_1 INTEGER,
    applicant_ethnicity_2 INTEGER,
    applicant_ethnicity_3 INTEGER,
    applicant_ethnicity_4 INTEGER,
    applicant_ethnicity_5 INTEGER,
    co_applicant_ethnicity_1 INTEGER,
    co_applicant_ethnicity_2 INTEGER,
    co_applicant_ethnicity_3 INTEGER,
    co_applicant_ethnicity_4 INTEGER,
    co_applicant_ethnicity_5 INTEGER,
    applicant_ethnicity_observed INTEGER,
    co_applicant_ethnicity_observed INTEGER,

    applicant_race_1 INTEGER,
    applicant_race_2 INTEGER,
    applicant_race_3 INTEGER,
    applicant_race_4 INTEGER,
    applicant_race_5 INTEGER,
    co_applicant_race_1 INTEGER,
    co_applicant_race_2 INTEGER,
    co_applicant_race_3 INTEGER,
    co_applicant_race_4 INTEGER,
    co_applicant_race_5 INTEGER,
    applicant_race_observed INTEGER,
    co_applicant_race_observed INTEGER,

    applicant_sex INTEGER,
    co_applicant_sex INTEGER,
    applicant_sex_observed INTEGER,
    co_applicant_sex_observed INTEGER,

    applicant_age INTEGER,
    applicant_age_above_62 VARCHAR(10),
    co_applicant_age INTEGER,
    co_applicant_age_above_62 VARCHAR(10),

    -- Income
    income INTEGER, -- In thousands

    -- Credit Information
    applicant_credit_score INTEGER,
    applicant_credit_score_type INTEGER,
    co_applicant_credit_score INTEGER,
    co_applicant_credit_score_type INTEGER,

    -- Debt-to-Income
    debt_to_income_ratio VARCHAR(10),

    -- Automated Underwriting
    aus_1 INTEGER,
    aus_2 INTEGER,
    aus_3 INTEGER,
    aus_4 INTEGER,
    aus_5 INTEGER,
    aus_result_1 INTEGER,
    aus_result_2 INTEGER,
    aus_result_3 INTEGER,
    aus_result_4 INTEGER,
    aus_result_5 INTEGER,

    -- Denial Reasons
    denial_reason_1 INTEGER,
    denial_reason_2 INTEGER,
    denial_reason_3 INTEGER,
    denial_reason_4 INTEGER,

    -- Pricing Information
    total_loan_costs DECIMAL(15,2),
    total_points_and_fees DECIMAL(15,2),
    origination_charges DECIMAL(15,2),
    discount_points DECIMAL(15,2),
    lender_credits DECIMAL(15,2),

    -- Property Values
    property_value DECIMAL(15,2),

    -- Submission Tracking
    submission_id UUID REFERENCES hmda_submissions(submission_id),
    submitted_at TIMESTAMP WITH TIME ZONE,
    submission_status VARCHAR(30) DEFAULT 'PENDING',
    -- Values: 'PENDING', 'SUBMITTED', 'ACCEPTED', 'ERROR', 'CORRECTED'

    -- Validation
    validation_status VARCHAR(30) DEFAULT 'NOT_VALIDATED',
    -- Values: 'NOT_VALIDATED', 'VALID', 'SYNTAX_ERROR', 'VALIDITY_ERROR', 'QUALITY_WARNING'
    validation_errors JSONB DEFAULT '[]',
    validation_warnings JSONB DEFAULT '[]',
    last_validated_at TIMESTAMP WITH TIME ZONE,

    -- Amendments
    is_amended BOOLEAN DEFAULT FALSE,
    amendment_reason TEXT,
    original_hmda_id UUID REFERENCES hmda_data(hmda_id),

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_action_taken CHECK (action_taken BETWEEN 1 AND 8),
    CONSTRAINT chk_loan_type CHECK (loan_type BETWEEN 1 AND 4),
    CONSTRAINT chk_hmda_uli_length CHECK (LENGTH(uli) >= 23 AND LENGTH(uli) <= 45),
    CONSTRAINT unique_hmda_uli UNIQUE (uli)
);

-- Indexes
CREATE INDEX idx_hmda_data_loan ON hmda_data(loan_id);
CREATE INDEX idx_hmda_data_loan_number ON hmda_data(loan_number);
CREATE INDEX idx_hmda_data_uli ON hmda_data(uli);
CREATE INDEX idx_hmda_data_lei ON hmda_data(lei);
CREATE INDEX idx_hmda_data_action ON hmda_data(action_taken);
CREATE INDEX idx_hmda_data_action_date ON hmda_data(action_taken_date);
CREATE INDEX idx_hmda_data_state ON hmda_data(property_state);
CREATE INDEX idx_hmda_data_county ON hmda_data(property_county);
CREATE INDEX idx_hmda_data_census ON hmda_data(property_census_tract);
CREATE INDEX idx_hmda_data_submission ON hmda_data(submission_id);
CREATE INDEX idx_hmda_data_validation ON hmda_data(validation_status);
CREATE INDEX idx_hmda_data_pending ON hmda_data(hmda_id)
    WHERE submission_status = 'PENDING';
CREATE INDEX idx_hmda_data_reportable ON hmda_data(application_date)
    WHERE hmda_reportable = TRUE;

-- Partial index for demographic analysis
CREATE INDEX idx_hmda_demographics ON hmda_data(
    applicant_ethnicity_1, applicant_race_1, applicant_sex, income
) WHERE hmda_reportable = TRUE AND action_taken IN (1, 3);
```

### 3.9 hmda_submissions

Tracks HMDA batch submissions to the CFPB.

```sql
CREATE TABLE hmda_submissions (
    -- Primary Key
    submission_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Institution Identification
    lei VARCHAR(20) NOT NULL,
    institution_name VARCHAR(200) NOT NULL,
    tax_id VARCHAR(20),
    agency_code INTEGER NOT NULL,
    -- 1=OCC, 2=FRB, 3=FDIC, 5=NCUA, 7=HUD, 9=CFPB

    -- Reporting Period
    reporting_year INTEGER NOT NULL,
    reporting_quarter INTEGER,
    -- NULL for annual, 1-4 for quarterly

    -- Submission Type
    submission_type VARCHAR(30) NOT NULL,
    -- Values: 'ANNUAL', 'QUARTERLY', 'RESUBMISSION', 'AMENDMENT'
    submission_sequence INTEGER NOT NULL DEFAULT 1,

    -- File Information
    file_name VARCHAR(200) NOT NULL,
    file_size_bytes BIGINT,
    file_hash VARCHAR(64), -- SHA-256 hash
    file_record_count INTEGER NOT NULL,
    file_storage_path TEXT,

    -- LAR Summary
    total_lar_entries INTEGER NOT NULL,
    originated_count INTEGER DEFAULT 0,
    approved_not_accepted_count INTEGER DEFAULT 0,
    denied_count INTEGER DEFAULT 0,
    withdrawn_count INTEGER DEFAULT 0,
    incomplete_count INTEGER DEFAULT 0,
    purchased_count INTEGER DEFAULT 0,

    -- Validation Summary
    pre_submission_validation_status VARCHAR(30),
    syntax_errors_count INTEGER DEFAULT 0,
    validity_errors_count INTEGER DEFAULT 0,
    quality_edits_count INTEGER DEFAULT 0,
    macro_edits_count INTEGER DEFAULT 0,
    validation_completed_at TIMESTAMP WITH TIME ZONE,

    -- Submission Status
    submission_status VARCHAR(30) NOT NULL DEFAULT 'DRAFT',
    -- Values: 'DRAFT', 'VALIDATED', 'SUBMITTED', 'ACCEPTED', 'REJECTED',
    --         'RESUBMISSION_REQUIRED', 'SIGNED', 'COMPLETE'

    -- CFPB Submission Details
    cfpb_submission_id VARCHAR(50),
    submitted_at TIMESTAMP WITH TIME ZONE,
    submitted_by UUID,
    submission_method VARCHAR(30),
    -- Values: 'PLATFORM_UI', 'API', 'BETA_PLATFORM'

    -- CFPB Response
    cfpb_response_received_at TIMESTAMP WITH TIME ZONE,
    cfpb_status VARCHAR(50),
    cfpb_status_message TEXT,

    -- Certification
    certification_status VARCHAR(30) DEFAULT 'NOT_CERTIFIED',
    -- Values: 'NOT_CERTIFIED', 'PENDING_SIGNATURE', 'CERTIFIED', 'REVOKED'
    certified_at TIMESTAMP WITH TIME ZONE,
    certified_by UUID,
    certifier_name VARCHAR(200),
    certifier_title VARCHAR(100),

    -- IRS/Agency Receipt
    irs_receipt_number VARCHAR(50),
    agency_receipt_date DATE,

    -- Error Tracking
    submission_errors JSONB DEFAULT '[]',
    /*
    [
        {
            "error_code": "S010",
            "error_type": "SYNTAX",
            "field": "ULI",
            "message": "ULI check digit invalid",
            "lar_entries_affected": ["uli-001", "uli-002"],
            "count": 2
        }
    ]
    */

    -- Resubmission Tracking
    is_resubmission BOOLEAN DEFAULT FALSE,
    original_submission_id UUID REFERENCES hmda_submissions(submission_id),
    resubmission_reason TEXT,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_reporting_year CHECK (reporting_year >= 2018),
    CONSTRAINT chk_reporting_quarter CHECK (
        reporting_quarter IS NULL OR reporting_quarter BETWEEN 1 AND 4
    ),
    CONSTRAINT chk_agency_code CHECK (agency_code IN (1, 2, 3, 5, 7, 9)),
    CONSTRAINT unique_submission UNIQUE (lei, reporting_year, reporting_quarter, submission_sequence)
);

-- Indexes
CREATE INDEX idx_hmda_submissions_lei ON hmda_submissions(lei);
CREATE INDEX idx_hmda_submissions_year ON hmda_submissions(reporting_year);
CREATE INDEX idx_hmda_submissions_status ON hmda_submissions(submission_status);
CREATE INDEX idx_hmda_submissions_cfpb ON hmda_submissions(cfpb_submission_id);
CREATE INDEX idx_hmda_submissions_pending ON hmda_submissions(submission_id)
    WHERE submission_status IN ('DRAFT', 'VALIDATED', 'SUBMITTED');
```

### 3.10 qm_calculations

Stores QM/ATR calculations and documentation.

```sql
CREATE TABLE qm_calculations (
    -- Primary Key
    qm_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Loan Reference
    loan_id UUID NOT NULL,
    loan_number VARCHAR(50) NOT NULL,

    -- Calculation Date
    calculation_date TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    calculation_version INTEGER DEFAULT 1,
    is_current BOOLEAN DEFAULT TRUE,

    -- QM Determination
    is_qualified_mortgage BOOLEAN NOT NULL,
    qm_type VARCHAR(50),
    -- Values: 'GENERAL_QM', 'SMALL_CREDITOR_QM', 'BALLOON_QM', 'SEASONED_QM',
    --         'GSE_QM', 'FHA_QM', 'VA_QM', 'USDA_QM', 'NON_QM', NULL
    qm_safe_harbor BOOLEAN,
    qm_rebuttable_presumption BOOLEAN,

    -- Safe Harbor vs Rebuttable Presumption Determination
    safe_harbor_eligible BOOLEAN,
    safe_harbor_reason TEXT,
    apr_at_consummation DECIMAL(8,5) NOT NULL,
    apor_at_consummation DECIMAL(8,5) NOT NULL,
    rate_spread DECIMAL(6,3) NOT NULL,
    rate_spread_threshold DECIMAL(6,3) NOT NULL,
    -- 1.5% for first lien, 3.5% for subordinate

    -- Points and Fees Calculation
    points_and_fees_amount DECIMAL(15,2) NOT NULL,
    loan_amount DECIMAL(15,2) NOT NULL,
    points_and_fees_percentage DECIMAL(8,5) NOT NULL,
    points_and_fees_threshold DECIMAL(8,5) NOT NULL,
    points_and_fees_compliant BOOLEAN NOT NULL,

    -- Points and Fees Breakdown
    points_and_fees_breakdown JSONB NOT NULL,
    /*
    {
        "origination_charges": {
            "total": 2500.00,
            "items": [
                {"description": "Origination fee", "amount": 1500.00, "included": true},
                {"description": "Processing fee", "amount": 500.00, "included": true},
                {"description": "Application fee", "amount": 500.00, "included": true}
            ]
        },
        "broker_compensation": {
            "total": 3000.00,
            "items": [
                {"description": "Broker fee", "amount": 3000.00, "included": true}
            ]
        },
        "affiliate_charges": {
            "total": 0.00,
            "items": []
        },
        "mortgage_insurance_premiums": {
            "total": 0.00,
            "note": "Excluded - FHA/VA/USDA"
        },
        "real_estate_related_charges": {
            "total": 0.00,
            "items": []
        },
        "credit_insurance_premiums": {
            "total": 0.00,
            "items": []
        },
        "prepayment_penalties": {
            "total": 0.00,
            "items": []
        },
        "total_included": 5500.00,
        "exclusions_applied": [
            {"type": "BONA_FIDE_DISCOUNT", "amount": 1000.00, "reason": "Points reduced rate below APOR"}
        ]
    }
    */

    -- Points and Fees Thresholds (based on loan amount)
    threshold_calculation JSONB NOT NULL,
    /*
    {
        "loan_amount": 110000.00,
        "threshold_tier": "100000_TO_125000",
        "base_percentage": 3.0,
        "adjusted_threshold": 3.0,
        "dollar_cap": null,
        "calculation_method": "PERCENTAGE"
    }
    */

    -- Loan Features (QM Prohibited Features)
    has_negative_amortization BOOLEAN DEFAULT FALSE,
    has_interest_only BOOLEAN DEFAULT FALSE,
    has_balloon_payment BOOLEAN DEFAULT FALSE,
    balloon_payment_permitted BOOLEAN, -- Small creditor exception
    loan_term_months INTEGER NOT NULL,
    exceeds_30_years BOOLEAN DEFAULT FALSE,
    has_prepayment_penalty BOOLEAN DEFAULT FALSE,
    prepayment_penalty_compliant BOOLEAN,
    -- Max 3 years, max 2% yr 1, 1% yr 2, 1% yr 3

    -- Prepayment Penalty Details
    prepayment_penalty_details JSONB,
    /*
    {
        "has_penalty": true,
        "penalty_term_months": 36,
        "year_1_percentage": 2.0,
        "year_2_percentage": 1.0,
        "year_3_percentage": 1.0,
        "compliant": true
    }
    */

    -- ATR (Ability to Repay) Analysis
    atr_documented BOOLEAN NOT NULL,
    atr_8_factors_verified JSONB NOT NULL,
    /*
    {
        "current_income": {
            "verified": true,
            "documentation": ["W-2", "Pay stubs"],
            "amount": 8500.00
        },
        "current_employment": {
            "verified": true,
            "documentation": ["VOE"],
            "employer": "ABC Corp",
            "years_employed": 5
        },
        "monthly_payment": {
            "verified": true,
            "amount": 2150.00,
            "calculation_method": "FULLY_AMORTIZING"
        },
        "monthly_payment_other_loans": {
            "verified": true,
            "amount": 650.00
        },
        "monthly_payment_related_obligations": {
            "verified": true,
            "taxes": 350.00,
            "insurance": 125.00,
            "hoa": 50.00,
            "total": 525.00
        },
        "current_debt_obligations": {
            "verified": true,
            "credit_report_date": "2025-01-10",
            "total_monthly_debt": 1200.00
        },
        "monthly_dti": {
            "verified": true,
            "ratio": 43.0,
            "calculation": "4525 / 8500 * 100"
        },
        "credit_history": {
            "verified": true,
            "credit_score": 720,
            "credit_report_date": "2025-01-10"
        }
    }
    */

    -- DTI Calculation
    dti_ratio DECIMAL(6,3) NOT NULL,
    dti_threshold DECIMAL(6,3) NOT NULL,
    -- General QM: 43%, GSE/Agency QM: varies
    dti_compliant BOOLEAN NOT NULL,

    -- Income Documentation
    income_documentation_type VARCHAR(50),
    -- Values: 'FULL_DOC', 'BANK_STATEMENT', 'ASSET_DEPLETION', 'OTHER'
    income_verified BOOLEAN NOT NULL,
    income_verification_date DATE,

    -- Residual Income (for VA loans)
    residual_income_calculated BOOLEAN DEFAULT FALSE,
    residual_income_amount DECIMAL(15,2),
    residual_income_threshold DECIMAL(15,2),
    residual_income_compliant BOOLEAN,

    -- HPML (Higher-Priced Mortgage Loan) Determination
    is_hpml BOOLEAN NOT NULL,
    hpml_rate_spread DECIMAL(6,3),
    hpml_threshold DECIMAL(6,3),
    hpml_requirements JSONB,
    /*
    {
        "appraisal_required": true,
        "second_appraisal_required": false,
        "escrow_required": true,
        "escrow_duration_months": 60
    }
    */

    -- HOEPA (High-Cost Mortgage) Determination
    is_hoepa BOOLEAN NOT NULL,
    hoepa_triggers JSONB,
    /*
    {
        "apr_trigger": {
            "triggered": false,
            "apr": 8.5,
            "threshold": 8.5
        },
        "points_fees_trigger": {
            "triggered": false,
            "amount": 5500.00,
            "threshold": 5500.00
        },
        "prepayment_penalty_trigger": {
            "triggered": false
        }
    }
    */

    -- Small Creditor Determination
    is_small_creditor BOOLEAN DEFAULT FALSE,
    small_creditor_qualification JSONB,
    /*
    {
        "asset_size": 750000000.00,
        "asset_threshold": 2000000000.00,
        "originations_count": 450,
        "origination_threshold": 500,
        "rural_area_exception": false
    }
    */

    -- GSE/Agency Eligibility
    gse_eligible BOOLEAN,
    gse_eligibility_reason TEXT,

    -- Overall QM Status
    qm_status VARCHAR(30) NOT NULL,
    -- Values: 'QM_SAFE_HARBOR', 'QM_REBUTTABLE', 'NON_QM', 'PENDING'
    qm_failures JSONB DEFAULT '[]',
    /*
    [
        {
            "failure_type": "POINTS_AND_FEES",
            "description": "Points and fees exceed 3% threshold",
            "actual_value": "3.5%",
            "threshold_value": "3.0%"
        }
    ]
    */

    -- Compliance Sign-Off
    compliance_reviewed BOOLEAN DEFAULT FALSE,
    compliance_reviewer_id UUID,
    compliance_review_date TIMESTAMP WITH TIME ZONE,
    compliance_notes TEXT,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_qm_status CHECK (
        qm_status IN ('QM_SAFE_HARBOR', 'QM_REBUTTABLE', 'NON_QM', 'PENDING')
    )
);

-- Indexes
CREATE INDEX idx_qm_calculations_loan ON qm_calculations(loan_id);
CREATE INDEX idx_qm_calculations_loan_number ON qm_calculations(loan_number);
CREATE INDEX idx_qm_calculations_current ON qm_calculations(loan_id, is_current)
    WHERE is_current = TRUE;
CREATE INDEX idx_qm_calculations_qm_type ON qm_calculations(qm_type);
CREATE INDEX idx_qm_calculations_status ON qm_calculations(qm_status);
CREATE INDEX idx_qm_calculations_date ON qm_calculations(calculation_date);
CREATE INDEX idx_qm_calculations_hpml ON qm_calculations(loan_id) WHERE is_hpml = TRUE;
CREATE INDEX idx_qm_calculations_hoepa ON qm_calculations(loan_id) WHERE is_hoepa = TRUE;
CREATE INDEX idx_qm_calculations_pf ON qm_calculations USING GIN(points_and_fees_breakdown);
```

### 3.11 state_requirements

Stores state-specific compliance requirements and tracking.

```sql
CREATE TABLE state_requirements (
    -- Primary Key
    requirement_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Loan Reference
    loan_id UUID NOT NULL,
    loan_number VARCHAR(50) NOT NULL,

    -- State Identification
    state_code CHAR(2) NOT NULL,
    state_name VARCHAR(50) NOT NULL,

    -- Requirement Type
    requirement_type VARCHAR(50) NOT NULL,
    -- Values: 'HIGH_COST', 'COVERED_LOAN', 'ANTI_PREDATORY', 'DISCLOSURE',
    --         'LICENSING', 'FEES', 'COUNSELING', 'PREPAYMENT', 'OTHER'
    requirement_name VARCHAR(200) NOT NULL,
    requirement_description TEXT,

    -- Statute/Regulation Reference
    statute_reference VARCHAR(200),
    regulation_reference VARCHAR(200),
    effective_date DATE NOT NULL,
    expiration_date DATE,

    -- Threshold Checking
    threshold_type VARCHAR(30),
    -- Values: 'APR', 'POINTS_FEES', 'PREPAYMENT_PENALTY', 'LOAN_AMOUNT', 'COMBINED'
    threshold_value DECIMAL(10,4),
    threshold_comparison VARCHAR(10),
    -- Values: 'GREATER', 'GREATER_EQUAL', 'LESS', 'LESS_EQUAL', 'EQUAL'
    actual_value DECIMAL(10,4),

    -- Compliance Determination
    applies_to_loan BOOLEAN NOT NULL,
    application_reason TEXT,
    is_compliant BOOLEAN,
    compliance_determination_date TIMESTAMP WITH TIME ZONE,

    -- High-Cost Loan Determination (State-Level)
    is_state_high_cost BOOLEAN DEFAULT FALSE,
    high_cost_triggers JSONB,
    /*
    {
        "apr_trigger": {
            "triggered": true,
            "state_threshold": 6.0,
            "actual_apr_spread": 6.5
        },
        "points_fees_trigger": {
            "triggered": false,
            "state_threshold": 5.0,
            "actual_percentage": 3.5
        },
        "prepayment_trigger": {
            "triggered": false
        }
    }
    */

    -- Required Actions
    required_actions JSONB DEFAULT '[]',
    /*
    [
        {
            "action_type": "DISCLOSURE",
            "action_name": "State High-Cost Disclosure",
            "deadline_type": "BEFORE_CLOSING",
            "deadline_days": 3,
            "completed": true,
            "completed_date": "2025-01-15"
        },
        {
            "action_type": "COUNSELING",
            "action_name": "Pre-closing counseling certificate",
            "deadline_type": "BEFORE_CLOSING",
            "deadline_days": 1,
            "completed": false
        }
    ]
    */

    -- State-Specific Disclosures
    required_disclosures JSONB DEFAULT '[]',
    /*
    [
        {
            "disclosure_type": "CA_MLDS",
            "disclosure_name": "California Mortgage Loan Disclosure Statement",
            "required": true,
            "timing": "AT_APPLICATION",
            "document_id": "doc-123",
            "issued_date": "2025-01-10"
        }
    ]
    */

    -- State Licensing
    licensing_requirements JSONB,
    /*
    {
        "license_required": true,
        "license_type": "MORTGAGE_BROKER",
        "license_number": "MB-123456",
        "license_verified": true,
        "nmls_id": "123456"
    }
    */

    -- State Fee Limits
    fee_restrictions JSONB,
    /*
    {
        "max_origination_fee_percentage": 3.0,
        "max_total_fees_percentage": 5.0,
        "prohibited_fees": ["prepayment_penalty"],
        "fee_caps": [
            {"fee_type": "LATE_FEE", "max_percentage": 5.0}
        ]
    }
    */

    -- Anti-Steering (State Level)
    anti_steering_compliant BOOLEAN,
    anti_steering_documentation JSONB,

    -- Prepayment Penalty Restrictions
    prepayment_penalty_allowed BOOLEAN,
    prepayment_restrictions JSONB,
    /*
    {
        "max_term_months": 24,
        "max_penalty_percentage": 2.0,
        "prohibited_on_high_cost": true
    }
    */

    -- Counseling Requirements
    counseling_required BOOLEAN DEFAULT FALSE,
    counseling_completed BOOLEAN,
    counseling_completion_date DATE,
    counseling_certificate_id UUID,
    counseling_provider VARCHAR(200),

    -- Violations
    has_violations BOOLEAN DEFAULT FALSE,
    violations JSONB DEFAULT '[]',

    -- Remediation
    remediation_required BOOLEAN DEFAULT FALSE,
    remediation_actions JSONB DEFAULT '[]',
    remediation_completed BOOLEAN,
    remediation_date TIMESTAMP WITH TIME ZONE,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_state_code CHECK (LENGTH(state_code) = 2),
    CONSTRAINT chk_requirement_type CHECK (
        requirement_type IN ('HIGH_COST', 'COVERED_LOAN', 'ANTI_PREDATORY',
                            'DISCLOSURE', 'LICENSING', 'FEES', 'COUNSELING',
                            'PREPAYMENT', 'OTHER')
    )
);

-- Indexes
CREATE INDEX idx_state_requirements_loan ON state_requirements(loan_id);
CREATE INDEX idx_state_requirements_state ON state_requirements(state_code);
CREATE INDEX idx_state_requirements_type ON state_requirements(requirement_type);
CREATE INDEX idx_state_requirements_compliant ON state_requirements(is_compliant);
CREATE INDEX idx_state_requirements_high_cost ON state_requirements(state_code, is_state_high_cost)
    WHERE is_state_high_cost = TRUE;
CREATE INDEX idx_state_requirements_violations ON state_requirements(loan_id)
    WHERE has_violations = TRUE;
```

### 3.12 state_requirement_definitions

Master table of state-specific requirements.

```sql
CREATE TABLE state_requirement_definitions (
    -- Primary Key
    definition_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- State Identification
    state_code CHAR(2) NOT NULL,
    state_name VARCHAR(50) NOT NULL,

    -- Requirement Definition
    requirement_code VARCHAR(50) NOT NULL,
    requirement_name VARCHAR(200) NOT NULL,
    requirement_type VARCHAR(50) NOT NULL,
    requirement_description TEXT NOT NULL,

    -- Legal Reference
    statute_name VARCHAR(200),
    statute_section VARCHAR(100),
    regulation_name VARCHAR(200),
    regulation_section VARCHAR(100),

    -- Applicability
    loan_types_applicable JSONB NOT NULL DEFAULT '["ALL"]',
    property_types_applicable JSONB NOT NULL DEFAULT '["ALL"]',
    loan_purposes_applicable JSONB NOT NULL DEFAULT '["ALL"]',
    lien_positions_applicable JSONB NOT NULL DEFAULT '["ALL"]',

    -- Thresholds
    thresholds JSONB,
    /*
    {
        "apr_threshold": {
            "first_lien": 6.0,
            "subordinate_lien": 8.0,
            "comparison_base": "APOR"
        },
        "points_fees_threshold": {
            "percentage": 5.0,
            "dollar_amount": 2500.00,
            "use_greater": true
        },
        "loan_amount_threshold": {
            "min": null,
            "max": 750000.00
        }
    }
    */

    -- Requirements
    disclosure_requirements JSONB DEFAULT '[]',
    counseling_requirements JSONB,
    waiting_period_requirements JSONB,
    documentation_requirements JSONB DEFAULT '[]',

    -- Penalties
    penalties JSONB,
    /*
    {
        "civil_penalty_per_violation": 25000.00,
        "class_action_allowed": true,
        "actual_damages": true,
        "statutory_damages": 5000.00,
        "attorney_fees": true,
        "rescission_allowed": true,
        "rescission_period_years": 3
    }
    */

    -- Exemptions
    exemptions JSONB DEFAULT '[]',
    /*
    [
        {
            "exemption_type": "ASSET_SIZE",
            "threshold": 2000000000,
            "description": "Institutions with assets under $2B"
        }
    ]
    */

    -- Version Control
    version_number INTEGER DEFAULT 1,
    effective_date DATE NOT NULL,
    expiration_date DATE,
    is_active BOOLEAN DEFAULT TRUE,
    previous_version_id UUID REFERENCES state_requirement_definitions(definition_id),

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_state_def_code CHECK (LENGTH(state_code) = 2),
    CONSTRAINT unique_state_requirement UNIQUE (state_code, requirement_code, version_number)
);

-- Indexes
CREATE INDEX idx_state_def_state ON state_requirement_definitions(state_code);
CREATE INDEX idx_state_def_type ON state_requirement_definitions(requirement_type);
CREATE INDEX idx_state_def_active ON state_requirement_definitions(is_active, effective_date);
CREATE INDEX idx_state_def_code ON state_requirement_definitions(requirement_code);
```

### 3.13 fair_lending_analysis

Stores fair lending analysis data and monitoring results.

```sql
CREATE TABLE fair_lending_analysis (
    -- Primary Key
    analysis_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Analysis Scope
    analysis_type VARCHAR(50) NOT NULL,
    -- Values: 'INDIVIDUAL_LOAN', 'COMPARATIVE', 'STATISTICAL', 'PATTERN',
    --         'PRICING', 'UNDERWRITING', 'MARKETING', 'REDLINING', 'PERIODIC_REVIEW'
    analysis_scope VARCHAR(30) NOT NULL,
    -- Values: 'LOAN', 'BORROWER', 'PORTFOLIO', 'GEOGRAPHIC', 'TEMPORAL'

    -- Loan Reference (for individual loan analysis)
    loan_id UUID,
    loan_number VARCHAR(50),
    application_id UUID,

    -- Analysis Period (for aggregate analysis)
    analysis_period_start DATE,
    analysis_period_end DATE,

    -- Protected Classes Analyzed
    protected_classes_analyzed JSONB NOT NULL,
    /*
    {
        "race": true,
        "ethnicity": true,
        "sex": true,
        "age": true,
        "national_origin": true,
        "religion": false,
        "marital_status": true,
        "familial_status": true,
        "disability": false,
        "source_of_income": false,
        "military_status": true
    }
    */

    -- Comparative Analysis (Individual Loan)
    comparative_analysis JSONB,
    /*
    {
        "similarly_situated_loans": {
            "criteria": {
                "credit_score_range": [700, 740],
                "dti_range": [35, 40],
                "ltv_range": [75, 85],
                "loan_amount_range": [300000, 400000],
                "property_type": "SFR",
                "loan_purpose": "PURCHASE"
            },
            "control_group_count": 150,
            "control_group_characteristics": {
                "avg_rate": 6.5,
                "avg_fees": 3500.00,
                "approval_rate": 0.85
            }
        },
        "subject_loan_comparison": {
            "rate_variance": 0.25,
            "fee_variance": 500.00,
            "within_normal_range": true
        }
    }
    */

    -- Pricing Analysis
    pricing_analysis JSONB,
    /*
    {
        "interest_rate": {
            "subject_rate": 6.75,
            "expected_rate": 6.5,
            "variance": 0.25,
            "variance_percentage": 3.85,
            "statistically_significant": false,
            "explanation": "Rate variance within normal pricing discretion"
        },
        "origination_fees": {
            "subject_fees": 4000.00,
            "expected_fees": 3500.00,
            "variance": 500.00,
            "variance_percentage": 14.29
        },
        "discount_points": {...},
        "total_cost_analysis": {...}
    }
    */

    -- Underwriting Analysis
    underwriting_analysis JSONB,
    /*
    {
        "decision": "APPROVED",
        "decision_consistency": {
            "similar_profile_approval_rate": 0.82,
            "control_group_size": 200,
            "decision_consistent": true
        },
        "conditions_analysis": {
            "subject_conditions_count": 5,
            "avg_conditions_count": 4.2,
            "unusual_conditions": []
        },
        "exception_analysis": {
            "exceptions_granted": true,
            "exception_type": "DTI_EXCEPTION",
            "similarly_situated_exception_rate": 0.15
        }
    }
    */

    -- Statistical Analysis (Aggregate)
    statistical_analysis JSONB,
    /*
    {
        "methodology": "REGRESSION",
        "sample_size": 5000,
        "control_variables": [
            "credit_score", "dti", "ltv", "loan_amount",
            "loan_type", "property_type"
        ],
        "results": {
            "race_coefficient": {
                "african_american": {"coefficient": -0.02, "p_value": 0.15, "significant": false},
                "hispanic": {"coefficient": -0.01, "p_value": 0.25, "significant": false},
                "asian": {"coefficient": 0.01, "p_value": 0.30, "significant": false}
            },
            "gender_coefficient": {
                "female": {"coefficient": -0.005, "p_value": 0.45, "significant": false}
            }
        },
        "model_fit": {
            "r_squared": 0.85,
            "adjusted_r_squared": 0.84
        }
    }
    */

    -- Pattern Detection
    pattern_analysis JSONB,
    /*
    {
        "patterns_detected": [
            {
                "pattern_type": "PRICING_DISPARITY",
                "description": "Higher rates for minority borrowers in certain census tracts",
                "confidence": 0.72,
                "affected_loans": 45,
                "variance_amount": 0.15,
                "requires_investigation": true
            }
        ],
        "redlining_indicators": {
            "geographic_denial_patterns": false,
            "marketing_exclusions": false,
            "branch_coverage_gaps": false
        }
    }
    */

    -- Risk Assessment
    risk_level VARCHAR(20) NOT NULL,
    -- Values: 'LOW', 'MODERATE', 'ELEVATED', 'HIGH', 'CRITICAL'
    risk_score DECIMAL(5,2),
    risk_factors JSONB DEFAULT '[]',
    /*
    [
        {
            "factor": "PRICING_VARIANCE",
            "weight": 0.3,
            "score": 2.5,
            "description": "Rate variance above normal range"
        }
    ]
    */

    -- Findings and Conclusions
    findings JSONB DEFAULT '[]',
    /*
    [
        {
            "finding_id": "F001",
            "finding_type": "OBSERVATION",
            "description": "Slightly higher pricing for Hispanic borrowers",
            "severity": "LOW",
            "action_required": "MONITORING"
        }
    ]
    */

    -- Actions and Remediation
    actions_required JSONB DEFAULT '[]',
    /*
    [
        {
            "action_type": "INVESTIGATION",
            "description": "Review pricing decisions for affected loans",
            "assigned_to": "user-123",
            "due_date": "2025-02-15",
            "completed": false
        }
    ]
    */

    -- MAT (Matched-Pair Analysis) Results
    matched_pair_analysis JSONB,
    /*
    {
        "pairs_analyzed": 50,
        "pairs_with_disparity": 5,
        "disparity_rate": 0.10,
        "disparities": [
            {
                "protected_applicant_id": "app-001",
                "control_applicant_id": "app-002",
                "disparity_type": "PRICING",
                "disparity_amount": 0.25,
                "explanation_provided": "Market conditions"
            }
        ]
    }
    */

    -- HMDA-Based Analysis
    hmda_analysis JSONB,
    /*
    {
        "approval_rates_by_race": {
            "white": 0.85,
            "african_american": 0.75,
            "hispanic": 0.78,
            "asian": 0.82
        },
        "denial_reason_distribution": {...},
        "pricing_by_demographics": {...}
    }
    */

    -- Compliance Status
    compliance_status VARCHAR(30) NOT NULL DEFAULT 'PENDING',
    -- Values: 'PENDING', 'NO_ISSUES', 'MONITORING', 'INVESTIGATION',
    --         'REMEDIATION', 'ESCALATED', 'CLOSED'

    -- Review and Sign-Off
    analyst_id UUID,
    analyst_name VARCHAR(200),
    analysis_date TIMESTAMP WITH TIME ZONE,
    reviewer_id UUID,
    reviewer_name VARCHAR(200),
    review_date TIMESTAMP WITH TIME ZONE,
    review_notes TEXT,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_analysis_type CHECK (
        analysis_type IN ('INDIVIDUAL_LOAN', 'COMPARATIVE', 'STATISTICAL',
                         'PATTERN', 'PRICING', 'UNDERWRITING', 'MARKETING',
                         'REDLINING', 'PERIODIC_REVIEW')
    ),
    CONSTRAINT chk_risk_level CHECK (
        risk_level IN ('LOW', 'MODERATE', 'ELEVATED', 'HIGH', 'CRITICAL')
    )
);

-- Indexes
CREATE INDEX idx_fair_lending_loan ON fair_lending_analysis(loan_id);
CREATE INDEX idx_fair_lending_type ON fair_lending_analysis(analysis_type);
CREATE INDEX idx_fair_lending_risk ON fair_lending_analysis(risk_level);
CREATE INDEX idx_fair_lending_status ON fair_lending_analysis(compliance_status);
CREATE INDEX idx_fair_lending_period ON fair_lending_analysis(analysis_period_start, analysis_period_end);
CREATE INDEX idx_fair_lending_high_risk ON fair_lending_analysis(analysis_id)
    WHERE risk_level IN ('HIGH', 'CRITICAL');
CREATE INDEX idx_fair_lending_statistical ON fair_lending_analysis USING GIN(statistical_analysis);
```

### 3.14 compliance_audit_log

Complete audit trail for all compliance activities.

```sql
CREATE TABLE compliance_audit_log (
    -- Primary Key
    audit_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Event Identification
    event_timestamp TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    event_type VARCHAR(50) NOT NULL,
    -- Values: 'CHECK_EXECUTED', 'VIOLATION_DETECTED', 'OVERRIDE_REQUESTED',
    --         'OVERRIDE_APPROVED', 'OVERRIDE_DENIED', 'REMEDIATION_COMPLETED',
    --         'RULE_ADDED', 'RULE_MODIFIED', 'DISCLOSURE_ISSUED', 'HMDA_SUBMITTED',
    --         'FAIR_LENDING_ANALYSIS', 'STATE_REQUIREMENT_CHECK', 'QM_CALCULATION',
    --         'DATA_ACCESS', 'REPORT_GENERATED', 'EXAM_PREPARATION'
    event_category VARCHAR(30) NOT NULL,
    -- Values: 'COMPLIANCE_CHECK', 'VIOLATION', 'OVERRIDE', 'REMEDIATION',
    --         'RULE_MANAGEMENT', 'DISCLOSURE', 'HMDA', 'FAIR_LENDING',
    --         'STATE', 'QM_ATR', 'ACCESS', 'REPORTING', 'EXAMINATION'

    -- Entity References
    entity_type VARCHAR(50) NOT NULL,
    -- Values: 'COMPLIANCE_CHECK', 'COMPLIANCE_RULE', 'COMPLIANCE_VIOLATION',
    --         'COMPLIANCE_OVERRIDE', 'TRID_TIMELINE', 'TRID_DISCLOSURE',
    --         'FEE_TOLERANCE', 'HMDA_DATA', 'HMDA_SUBMISSION', 'QM_CALCULATION',
    --         'STATE_REQUIREMENT', 'FAIR_LENDING_ANALYSIS', 'LOAN'
    entity_id UUID NOT NULL,

    -- Loan Context (if applicable)
    loan_id UUID,
    loan_number VARCHAR(50),
    application_id UUID,

    -- Actor Information
    actor_id UUID NOT NULL,
    actor_type VARCHAR(30) NOT NULL,
    -- Values: 'USER', 'SYSTEM', 'API', 'SCHEDULED_JOB', 'INTEGRATION'
    actor_name VARCHAR(200),
    actor_role VARCHAR(50),
    actor_ip_address INET,
    actor_user_agent TEXT,

    -- Session Context
    session_id UUID,
    correlation_id UUID,

    -- Event Details
    action VARCHAR(100) NOT NULL,
    action_description TEXT,

    -- Before and After State
    previous_state JSONB,
    new_state JSONB,
    changes_summary JSONB,
    /*
    {
        "changed_fields": [
            {
                "field": "status",
                "old_value": "OPEN",
                "new_value": "OVERRIDDEN"
            }
        ],
        "change_type": "UPDATE",
        "significant_change": true
    }
    */

    -- Compliance Context
    regulation_type VARCHAR(50),
    rule_id UUID,
    rule_code VARCHAR(50),
    violation_id UUID,
    override_id UUID,

    -- Risk Indicators
    risk_indicator BOOLEAN DEFAULT FALSE,
    risk_level VARCHAR(20),
    requires_review BOOLEAN DEFAULT FALSE,

    -- Additional Context
    additional_context JSONB,
    /*
    {
        "triggered_by": "MILESTONE_CHANGE",
        "milestone": "SUBMITTED_TO_UW",
        "related_events": ["audit-123", "audit-124"],
        "notes": "Automated compliance check on underwriting submission"
    }
    */

    -- Examination Support
    exam_relevant BOOLEAN DEFAULT FALSE,
    exam_category VARCHAR(50),
    -- Values: 'FAIR_LENDING', 'TRID', 'QM', 'HMDA', 'STATE', 'OTHER'

    -- Retention
    retention_period_days INTEGER DEFAULT 2555, -- 7 years default
    retention_expiry_date DATE,
    is_archived BOOLEAN DEFAULT FALSE,
    archived_at TIMESTAMP WITH TIME ZONE,

    -- Index for fast text search
    search_vector tsvector GENERATED ALWAYS AS (
        to_tsvector('english',
            COALESCE(action_description, '') || ' ' ||
            COALESCE(event_type, '') || ' ' ||
            COALESCE(loan_number, '')
        )
    ) STORED
);

-- Indexes
CREATE INDEX idx_audit_log_timestamp ON compliance_audit_log(event_timestamp);
CREATE INDEX idx_audit_log_type ON compliance_audit_log(event_type);
CREATE INDEX idx_audit_log_category ON compliance_audit_log(event_category);
CREATE INDEX idx_audit_log_entity ON compliance_audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_log_loan ON compliance_audit_log(loan_id);
CREATE INDEX idx_audit_log_loan_number ON compliance_audit_log(loan_number);
CREATE INDEX idx_audit_log_actor ON compliance_audit_log(actor_id);
CREATE INDEX idx_audit_log_rule ON compliance_audit_log(rule_id);
CREATE INDEX idx_audit_log_violation ON compliance_audit_log(violation_id);
CREATE INDEX idx_audit_log_override ON compliance_audit_log(override_id);
CREATE INDEX idx_audit_log_risk ON compliance_audit_log(risk_indicator) WHERE risk_indicator = TRUE;
CREATE INDEX idx_audit_log_exam ON compliance_audit_log(exam_category) WHERE exam_relevant = TRUE;
CREATE INDEX idx_audit_log_correlation ON compliance_audit_log(correlation_id);
CREATE INDEX idx_audit_log_search ON compliance_audit_log USING GIN(search_vector);

-- Partitioning by month for performance and retention management
-- CREATE TABLE compliance_audit_log_y2025m01 PARTITION OF compliance_audit_log
--     FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
```

---

## 4. Supporting Tables

### 4.1 compliance_rule_categories

```sql
CREATE TABLE compliance_rule_categories (
    category_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category_code VARCHAR(50) NOT NULL UNIQUE,
    category_name VARCHAR(100) NOT NULL,
    parent_category_id UUID REFERENCES compliance_rule_categories(category_id),
    description TEXT,
    display_order INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Seed data
INSERT INTO compliance_rule_categories (category_code, category_name, description) VALUES
('TRID', 'TRID (TILA-RESPA)', 'TILA-RESPA Integrated Disclosure rules'),
('RESPA', 'RESPA', 'Real Estate Settlement Procedures Act'),
('ECOA', 'ECOA', 'Equal Credit Opportunity Act'),
('HMDA', 'HMDA', 'Home Mortgage Disclosure Act'),
('QM_ATR', 'QM/ATR', 'Qualified Mortgage / Ability to Repay'),
('FAIR_LENDING', 'Fair Lending', 'Fair Lending laws and regulations'),
('STATE', 'State Requirements', 'State-specific compliance requirements'),
('HOEPA', 'HOEPA', 'Home Ownership and Equity Protection Act'),
('HPML', 'HPML', 'Higher-Priced Mortgage Loan requirements'),
('MLA', 'MLA', 'Military Lending Act'),
('FLOOD', 'Flood Insurance', 'Flood insurance requirements'),
('SAFE_ACT', 'SAFE Act', 'Secure and Fair Enforcement Act');
```

### 4.2 fee_tolerance_categories

```sql
CREATE TABLE fee_tolerance_categories (
    category_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tolerance_type VARCHAR(30) NOT NULL,
    -- Values: 'ZERO', 'TEN_PERCENT', 'UNLIMITED'
    fee_category VARCHAR(50) NOT NULL,
    fee_description TEXT NOT NULL,
    cd_section VARCHAR(10) NOT NULL,
    notes TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Seed data for zero tolerance fees
INSERT INTO fee_tolerance_categories (tolerance_type, fee_category, fee_description, cd_section) VALUES
('ZERO', 'ORIGINATION_FEE', 'Origination fee charged by lender or broker', 'A'),
('ZERO', 'DISCOUNT_POINTS', 'Points paid to reduce interest rate', 'A'),
('ZERO', 'LENDER_CREDITS', 'Credits from lender', 'J'),
('ZERO', 'TRANSFER_TAX', 'Transfer tax (when lender selects provider)', 'E'),
('TEN_PERCENT', 'APPRAISAL', 'Appraisal fee', 'B'),
('TEN_PERCENT', 'CREDIT_REPORT', 'Credit report fee', 'B'),
('TEN_PERCENT', 'FLOOD_CERTIFICATION', 'Flood certification fee', 'B'),
('TEN_PERCENT', 'RECORDING_FEES', 'Recording fees', 'E'),
('UNLIMITED', 'TITLE_INSURANCE', 'Title insurance (when borrower shops)', 'C'),
('UNLIMITED', 'PREPAID_INTEREST', 'Prepaid interest', 'F'),
('UNLIMITED', 'HOMEOWNERS_INSURANCE', 'Homeowners insurance premium', 'F');
```

### 4.3 changed_circumstance_types

```sql
CREATE TABLE changed_circumstance_types (
    type_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    type_code VARCHAR(50) NOT NULL UNIQUE,
    type_name VARCHAR(100) NOT NULL,
    description TEXT NOT NULL,
    resets_tolerances BOOLEAN DEFAULT FALSE,
    allows_revised_le BOOLEAN DEFAULT TRUE,
    revised_le_timing_days INTEGER,
    documentation_required JSONB DEFAULT '[]',
    regulation_reference VARCHAR(200),
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Seed data
INSERT INTO changed_circumstance_types (type_code, type_name, description, resets_tolerances, revised_le_timing_days) VALUES
('RATE_LOCK', 'Rate Lock', 'Borrower locks or re-locks interest rate', TRUE, 3),
('BORROWER_REQUESTED', 'Borrower Requested Change', 'Borrower requests change affecting fees', TRUE, 3),
('INFO_ACCURACY', 'Information Accuracy', 'Information affecting fees was inaccurate', TRUE, 3),
('NEW_INFO', 'New Information', 'New information not reasonably available before LE', TRUE, 3),
('EXTRAORDINARY_EVENT', 'Extraordinary Event', 'Natural disaster, war, or similar event', TRUE, 3),
('DELAYED_SETTLEMENT', 'Delayed Settlement', 'Settlement date delayed beyond rate lock', TRUE, 3),
('ELIGIBILITY_CHANGE', 'Eligibility Change', 'Change in loan product eligibility', TRUE, 3),
('APPRAISAL_ADJUSTMENT', 'Appraisal Adjustment', 'Appraisal value different from estimate', TRUE, 3);
```

---

## 5. Views

### 5.1 Active Compliance Violations View

```sql
CREATE OR REPLACE VIEW vw_active_compliance_violations AS
SELECT
    v.violation_id,
    v.loan_id,
    v.loan_number,
    v.violation_code,
    v.violation_description,
    v.regulation_type,
    v.severity_level,
    v.violation_type,
    v.status,
    v.detected_at,
    v.remediation_deadline,
    r.rule_name,
    r.regulatory_citation,
    CASE
        WHEN v.remediation_deadline < CURRENT_TIMESTAMP THEN 'OVERDUE'
        WHEN v.remediation_deadline < CURRENT_TIMESTAMP + INTERVAL '3 days' THEN 'DUE_SOON'
        ELSE 'ON_TRACK'
    END AS deadline_status,
    EXTRACT(DAY FROM v.remediation_deadline - CURRENT_TIMESTAMP) AS days_until_deadline
FROM compliance_violations v
JOIN compliance_rules r ON v.rule_id = r.rule_id
WHERE v.status NOT IN ('CLOSED', 'OVERRIDDEN', 'FALSE_POSITIVE')
ORDER BY
    CASE v.severity_level
        WHEN 'CRITICAL' THEN 1
        WHEN 'HIGH' THEN 2
        WHEN 'MEDIUM' THEN 3
        WHEN 'LOW' THEN 4
        ELSE 5
    END,
    v.remediation_deadline;
```

### 5.2 TRID Compliance Dashboard View

```sql
CREATE OR REPLACE VIEW vw_trid_compliance_dashboard AS
SELECT
    t.loan_id,
    t.loan_number,
    t.application_date,
    t.le_required_by_date,
    t.initial_le_issued_date,
    t.initial_le_compliant,
    t.scheduled_closing_date,
    t.cd_required_by_date,
    t.initial_cd_issued_date,
    t.initial_cd_compliant,
    t.earliest_closing_date,
    t.waiting_period_waived,
    t.timeline_status,
    t.total_violations,
    f.overall_compliant AS fee_tolerance_compliant,
    f.tolerance_cure_required,
    f.tolerance_cure_amount,
    CASE
        WHEN t.le_required_by_date > CURRENT_DATE AND t.initial_le_issued_date IS NULL THEN 'LE_PENDING'
        WHEN t.cd_required_by_date > CURRENT_DATE AND t.initial_cd_issued_date IS NULL THEN 'CD_PENDING'
        WHEN t.timeline_status = 'VIOLATION' THEN 'VIOLATION'
        ELSE t.timeline_status
    END AS overall_trid_status
FROM trid_timeline t
LEFT JOIN fee_tolerance_tracking f ON t.loan_id = f.loan_id
WHERE t.timeline_status != 'CLOSED'
ORDER BY t.le_required_by_date;
```

### 5.3 QM Summary View

```sql
CREATE OR REPLACE VIEW vw_qm_summary AS
SELECT
    q.loan_id,
    q.loan_number,
    q.is_qualified_mortgage,
    q.qm_type,
    q.qm_status,
    q.points_and_fees_percentage,
    q.points_and_fees_compliant,
    q.dti_ratio,
    q.dti_compliant,
    q.is_hpml,
    q.is_hoepa,
    q.safe_harbor_eligible,
    q.rate_spread,
    q.atr_documented,
    q.calculation_date,
    CASE
        WHEN q.qm_status = 'QM_SAFE_HARBOR' THEN 'Low Risk'
        WHEN q.qm_status = 'QM_REBUTTABLE' THEN 'Moderate Risk'
        WHEN q.qm_status = 'NON_QM' THEN 'Higher Risk'
        ELSE 'Pending'
    END AS risk_classification
FROM qm_calculations q
WHERE q.is_current = TRUE
ORDER BY q.calculation_date DESC;
```

### 5.4 HMDA Reporting View

```sql
CREATE OR REPLACE VIEW vw_hmda_reporting AS
SELECT
    h.hmda_id,
    h.uli,
    h.loan_id,
    h.loan_number,
    h.action_taken,
    CASE h.action_taken
        WHEN 1 THEN 'Originated'
        WHEN 2 THEN 'Approved Not Accepted'
        WHEN 3 THEN 'Denied'
        WHEN 4 THEN 'Withdrawn'
        WHEN 5 THEN 'Incomplete'
        WHEN 6 THEN 'Purchased'
        WHEN 7 THEN 'Preapproval Denied'
        WHEN 8 THEN 'Preapproval Approved'
    END AS action_taken_description,
    h.action_taken_date,
    h.loan_amount,
    h.interest_rate,
    h.property_state,
    h.property_county,
    h.property_census_tract,
    h.applicant_ethnicity_1,
    h.applicant_race_1,
    h.applicant_sex,
    h.income,
    h.validation_status,
    h.submission_status,
    s.reporting_year,
    s.submission_status AS batch_status
FROM hmda_data h
LEFT JOIN hmda_submissions s ON h.submission_id = s.submission_id
WHERE h.hmda_reportable = TRUE
ORDER BY h.action_taken_date DESC;
```

### 5.5 Fair Lending Risk Dashboard View

```sql
CREATE OR REPLACE VIEW vw_fair_lending_risk_dashboard AS
SELECT
    analysis_type,
    analysis_scope,
    risk_level,
    COUNT(*) AS analysis_count,
    AVG(risk_score) AS avg_risk_score,
    SUM(CASE WHEN compliance_status = 'INVESTIGATION' THEN 1 ELSE 0 END) AS investigations,
    SUM(CASE WHEN compliance_status = 'ESCALATED' THEN 1 ELSE 0 END) AS escalations,
    MAX(created_at) AS latest_analysis
FROM fair_lending_analysis
WHERE created_at >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY analysis_type, analysis_scope, risk_level
ORDER BY
    CASE risk_level
        WHEN 'CRITICAL' THEN 1
        WHEN 'HIGH' THEN 2
        WHEN 'ELEVATED' THEN 3
        WHEN 'MODERATE' THEN 4
        ELSE 5
    END;
```

---

## 6. Functions and Triggers

### 6.1 Calculate Business Days Function

```sql
CREATE OR REPLACE FUNCTION calculate_business_days(
    start_date DATE,
    num_days INTEGER,
    exclude_holidays DATE[] DEFAULT NULL
) RETURNS DATE AS $$
DECLARE
    current_date DATE := start_date;
    days_counted INTEGER := 0;
BEGIN
    WHILE days_counted < num_days LOOP
        current_date := current_date + 1;

        -- Skip weekends
        IF EXTRACT(DOW FROM current_date) NOT IN (0, 6) THEN
            -- Skip holidays if provided
            IF exclude_holidays IS NULL OR NOT (current_date = ANY(exclude_holidays)) THEN
                days_counted := days_counted + 1;
            END IF;
        END IF;
    END LOOP;

    RETURN current_date;
END;
$$ LANGUAGE plpgsql;
```

### 6.2 TRID LE Deadline Trigger

```sql
CREATE OR REPLACE FUNCTION calculate_le_deadline()
RETURNS TRIGGER AS $$
BEGIN
    -- Calculate LE required date (3 business days from application)
    NEW.le_required_by_date := calculate_business_days(NEW.application_date, 3);

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_calculate_le_deadline
    BEFORE INSERT ON trid_timeline
    FOR EACH ROW
    EXECUTE FUNCTION calculate_le_deadline();
```

### 6.3 Violation Detection Trigger

```sql
CREATE OR REPLACE FUNCTION notify_compliance_violation()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.severity_level IN ('CRITICAL', 'HIGH') THEN
        -- Publish event for notification system
        PERFORM pg_notify(
            'compliance_violation',
            json_build_object(
                'violation_id', NEW.violation_id,
                'loan_id', NEW.loan_id,
                'loan_number', NEW.loan_number,
                'severity', NEW.severity_level,
                'violation_code', NEW.violation_code,
                'regulation_type', NEW.regulation_type,
                'detected_at', NEW.detected_at
            )::text
        );
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_notify_compliance_violation
    AFTER INSERT ON compliance_violations
    FOR EACH ROW
    EXECUTE FUNCTION notify_compliance_violation();
```

### 6.4 Audit Log Trigger

```sql
CREATE OR REPLACE FUNCTION log_compliance_changes()
RETURNS TRIGGER AS $$
DECLARE
    old_data JSONB;
    new_data JSONB;
BEGIN
    IF TG_OP = 'UPDATE' THEN
        old_data := to_jsonb(OLD);
        new_data := to_jsonb(NEW);

        INSERT INTO compliance_audit_log (
            event_type,
            event_category,
            entity_type,
            entity_id,
            loan_id,
            actor_id,
            actor_type,
            action,
            action_description,
            previous_state,
            new_state
        ) VALUES (
            TG_ARGV[0],
            TG_ARGV[1],
            TG_TABLE_NAME,
            NEW.violation_id,
            NEW.loan_id,
            COALESCE(NEW.updated_by, current_setting('app.current_user_id', true)::uuid),
            'USER',
            'UPDATE',
            'Record updated',
            old_data,
            new_data
        );
    ELSIF TG_OP = 'INSERT' THEN
        new_data := to_jsonb(NEW);

        INSERT INTO compliance_audit_log (
            event_type,
            event_category,
            entity_type,
            entity_id,
            loan_id,
            actor_id,
            actor_type,
            action,
            action_description,
            new_state
        ) VALUES (
            TG_ARGV[0],
            TG_ARGV[1],
            TG_TABLE_NAME,
            NEW.violation_id,
            NEW.loan_id,
            COALESCE(NEW.created_by, current_setting('app.current_user_id', true)::uuid),
            'USER',
            'INSERT',
            'Record created',
            new_data
        );
    END IF;

    RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

-- Apply to violations table
CREATE TRIGGER trg_audit_compliance_violations
    AFTER INSERT OR UPDATE ON compliance_violations
    FOR EACH ROW
    EXECUTE FUNCTION log_compliance_changes('VIOLATION_CHANGE', 'VIOLATION');
```

### 6.5 Points and Fees Threshold Calculator

```sql
CREATE OR REPLACE FUNCTION calculate_qm_points_fees_threshold(
    loan_amount DECIMAL
) RETURNS DECIMAL AS $$
BEGIN
    -- 2024 QM points and fees thresholds
    IF loan_amount >= 130787 THEN
        RETURN 3.0; -- 3% of loan amount
    ELSIF loan_amount >= 78472 THEN
        RETURN 3923.00 / loan_amount * 100; -- $3,923 cap
    ELSIF loan_amount >= 26157 THEN
        RETURN 5.0; -- 5% of loan amount
    ELSIF loan_amount >= 16348 THEN
        RETURN 1308.00 / loan_amount * 100; -- $1,308 cap
    ELSE
        RETURN 8.0; -- 8% of loan amount
    END IF;
END;
$$ LANGUAGE plpgsql;
```

---

## 7. Data Retention and Archiving

### 7.1 Retention Policies

| Table | Retention Period | Archive Strategy |
|-------|-----------------|------------------|
| compliance_checks | 7 years | Partition by month, archive to cold storage |
| compliance_violations | 7 years | Keep with related loan data |
| compliance_overrides | 7 years | Keep with related violation |
| trid_timeline | 7 years | Keep with loan records |
| trid_disclosures | 7 years | Archive documents separately |
| fee_tolerance_tracking | 7 years | Keep with loan records |
| hmda_data | 7 years | Required for resubmission |
| hmda_submissions | 7 years | Regulatory requirement |
| qm_calculations | 7 years | Litigation protection |
| state_requirements | 7 years | Keep with loan records |
| fair_lending_analysis | 7 years | Examination support |
| compliance_audit_log | 7 years | Regulatory requirement |

### 7.2 Archive Process

```sql
-- Archive old compliance checks
CREATE OR REPLACE PROCEDURE archive_compliance_data(
    cutoff_date DATE
) AS $$
BEGIN
    -- Move old audit logs to archive
    INSERT INTO compliance_audit_log_archive
    SELECT * FROM compliance_audit_log
    WHERE event_timestamp < cutoff_date
    AND is_archived = FALSE;

    -- Mark as archived
    UPDATE compliance_audit_log
    SET is_archived = TRUE, archived_at = CURRENT_TIMESTAMP
    WHERE event_timestamp < cutoff_date
    AND is_archived = FALSE;

    -- Similar process for other tables...
END;
$$ LANGUAGE plpgsql;
```

---

## 8. Performance Considerations

### 8.1 Partitioning Strategy

- **compliance_checks**: Partition by `check_started_at` (monthly)
- **compliance_audit_log**: Partition by `event_timestamp` (monthly)
- **hmda_data**: Partition by `action_taken_date` (yearly)

### 8.2 Index Maintenance

```sql
-- Regular index maintenance
CREATE OR REPLACE PROCEDURE maintain_compliance_indexes()
AS $$
BEGIN
    -- Reindex frequently updated tables
    REINDEX TABLE CONCURRENTLY compliance_violations;
    REINDEX TABLE CONCURRENTLY compliance_checks;

    -- Update statistics
    ANALYZE compliance_violations;
    ANALYZE compliance_checks;
    ANALYZE compliance_audit_log;
END;
$$ LANGUAGE plpgsql;
```

---

## 9. Migration Scripts

### 9.1 Initial Schema Creation Order

1. `compliance_rule_categories`
2. `compliance_rules`
3. `fee_tolerance_categories`
4. `changed_circumstance_types`
5. `state_requirement_definitions`
6. `hmda_submissions`
7. `compliance_checks`
8. `compliance_violations`
9. `compliance_overrides`
10. `trid_timeline`
11. `trid_disclosures`
12. `fee_tolerance_tracking`
13. `hmda_data`
14. `qm_calculations`
15. `state_requirements`
16. `fair_lending_analysis`
17. `compliance_audit_log`

---

## 10. Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | Senior Architect | Initial specification |
