# Module 05: Underwriting Workstation - Data Model

## Overview

This document defines the complete data model for the Underwriting Workstation module. The underwriting module is the decision-making heart of the LOS, managing work queues, underwriting decisions, conditions, exceptions, risk scoring, and AI-assisted recommendations.

---

## Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                           UNDERWRITING WORKSTATION DATA MODEL                            │
└─────────────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ underwriting_    │     │   underwriting_  │     │    conditions    │
│     queue        │────▶│    decisions     │────▶│                  │
└──────────────────┘     └──────────────────┘     └──────────────────┘
         │                        │                        │
         │                        ▼                        ▼
         │               ┌──────────────────┐     ┌──────────────────┐
         │               │  credit_memos    │     │   condition_     │
         │               │                  │     │   documents      │
         │               └──────────────────┘     └──────────────────┘
         │                        │                        │
         ▼                        ▼                        ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   risk_scores    │     │ underwriter_     │     │   condition_     │
│                  │────▶│     notes        │     │   history        │
└──────────────────┘     └──────────────────┘     └──────────────────┘
         │
         ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  risk_factors    │     │   exceptions     │────▶│   exception_     │
│                  │     │                  │     │   approvals      │
└──────────────────┘     └──────────────────┘     └──────────────────┘

┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   checklists     │────▶│ checklist_items  │     │ ai_recommenda-   │
│                  │     │                  │     │     tions        │
└──────────────────┘     └──────────────────┘     └──────────────────┘

┌──────────────────┐     ┌──────────────────┐
│ loan_comparisons │     │ standard_        │
│                  │     │ conditions_      │
└──────────────────┘     │    library       │
                         └──────────────────┘
```

---

## Table Definitions

### 1. underwriting_queue

The work queue for underwriters, tracking loan assignments and priority.

```sql
CREATE TABLE underwriting_queue (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    assigned_underwriter_id     UUID REFERENCES users(id),
    assigned_by_id              UUID REFERENCES users(id),
    previous_underwriter_id     UUID REFERENCES users(id),

    -- Queue Status
    queue_status                VARCHAR(50) NOT NULL DEFAULT 'pending',
    -- Values: pending, assigned, in_review, on_hold, escalated, completed, returned

    queue_priority              VARCHAR(20) NOT NULL DEFAULT 'normal',
    -- Values: critical, high, normal, low

    priority_score              INTEGER NOT NULL DEFAULT 500,
    -- Calculated score (higher = higher priority)

    -- Assignment Details
    assignment_type             VARCHAR(50) NOT NULL,
    -- Values: initial_underwrite, re_underwrite, condition_review, exception_review,
    --         second_review, investor_review, qc_review

    review_type                 VARCHAR(50),
    -- Values: full_review, limited_review, streamline, automated

    specialty_required          VARCHAR(100),
    -- Values: conventional, fha, va, usda, jumbo, non_qm, commercial, renovation

    -- Timestamps
    received_at                 TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    assigned_at                 TIMESTAMP WITH TIME ZONE,
    started_at                  TIMESTAMP WITH TIME ZONE,
    completed_at                TIMESTAMP WITH TIME ZONE,
    due_at                      TIMESTAMP WITH TIME ZONE,
    sla_deadline                TIMESTAMP WITH TIME ZONE,

    -- Time Tracking
    total_active_minutes        INTEGER DEFAULT 0,
    idle_minutes                INTEGER DEFAULT 0,
    touch_count                 INTEGER DEFAULT 0,

    -- Priority Factors
    lock_expiration_date        DATE,
    days_until_lock_expiration  INTEGER,
    rate_lock_priority          BOOLEAN DEFAULT false,
    closing_date                DATE,
    days_until_closing          INTEGER,
    closing_priority            BOOLEAN DEFAULT false,
    investor_commitment_date    DATE,
    borrower_vip                BOOLEAN DEFAULT false,
    loan_officer_priority       INTEGER DEFAULT 0,

    -- Loan Context (denormalized for queue efficiency)
    loan_number                 VARCHAR(50) NOT NULL,
    borrower_name               VARCHAR(255),
    loan_amount                 DECIMAL(15,2),
    loan_type                   VARCHAR(50),
    property_state              VARCHAR(2),
    property_type               VARCHAR(50),
    occupancy_type              VARCHAR(50),
    ltv                         DECIMAL(6,3),
    dti                         DECIMAL(6,3),
    credit_score                INTEGER,

    -- AUS/Risk Info
    aus_recommendation          VARCHAR(50),
    -- Values: approve_eligible, approve_ineligible, refer, caution,
    --         refer_with_caution, out_of_scope, accept, manual_underwrite
    risk_rating                 VARCHAR(20),
    -- Values: low, medium, high, very_high

    -- Queue Management
    escalation_level            INTEGER DEFAULT 0,
    escalation_reason           TEXT,
    hold_reason                 TEXT,
    hold_until                  TIMESTAMP WITH TIME ZONE,
    return_count                INTEGER DEFAULT 0,
    last_return_reason          TEXT,

    -- Workflow
    requires_second_review      BOOLEAN DEFAULT false,
    second_reviewer_id          UUID REFERENCES users(id),
    requires_supervisor_review  BOOLEAN DEFAULT false,
    supervisor_reviewer_id      UUID REFERENCES users(id),

    -- Notes
    queue_notes                 TEXT,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_queue_status CHECK (queue_status IN (
        'pending', 'assigned', 'in_review', 'on_hold', 'escalated', 'completed', 'returned'
    )),
    CONSTRAINT chk_queue_priority CHECK (queue_priority IN (
        'critical', 'high', 'normal', 'low'
    )),
    CONSTRAINT chk_assignment_type CHECK (assignment_type IN (
        'initial_underwrite', 're_underwrite', 'condition_review', 'exception_review',
        'second_review', 'investor_review', 'qc_review'
    ))
);

-- Indexes
CREATE INDEX idx_uw_queue_status ON underwriting_queue(queue_status);
CREATE INDEX idx_uw_queue_assigned ON underwriting_queue(assigned_underwriter_id, queue_status);
CREATE INDEX idx_uw_queue_priority ON underwriting_queue(queue_status, priority_score DESC);
CREATE INDEX idx_uw_queue_loan ON underwriting_queue(loan_id);
CREATE INDEX idx_uw_queue_specialty ON underwriting_queue(specialty_required, queue_status);
CREATE INDEX idx_uw_queue_sla ON underwriting_queue(sla_deadline) WHERE queue_status NOT IN ('completed', 'returned');
CREATE INDEX idx_uw_queue_lock_exp ON underwriting_queue(lock_expiration_date) WHERE queue_status NOT IN ('completed', 'returned');
CREATE INDEX idx_uw_queue_due ON underwriting_queue(due_at) WHERE queue_status NOT IN ('completed', 'returned');

-- Trigger for updated_at
CREATE TRIGGER trg_underwriting_queue_updated
    BEFORE UPDATE ON underwriting_queue
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 2. underwriting_decisions

Records of all underwriting decisions made on loans.

```sql
CREATE TABLE underwriting_decisions (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    queue_item_id               UUID REFERENCES underwriting_queue(id),
    underwriter_id              UUID NOT NULL REFERENCES users(id),
    credit_memo_id              UUID REFERENCES credit_memos(id),

    -- Decision Details
    decision_type               VARCHAR(50) NOT NULL,
    -- Values: approve, conditional_approve, suspend, deny, counter_offer,
    --         refer_to_supervisor, request_exception, withdraw

    decision_status             VARCHAR(50) NOT NULL DEFAULT 'pending',
    -- Values: pending, active, superseded, reversed, expired

    decision_date               TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    effective_date              DATE NOT NULL DEFAULT CURRENT_DATE,
    expiration_date             DATE,

    -- Approval Details (if approved)
    approval_type               VARCHAR(50),
    -- Values: full_approval, conditional_approval, streamline_approval

    approved_loan_amount        DECIMAL(15,2),
    approved_interest_rate      DECIMAL(7,5),
    approved_loan_term          INTEGER,
    approved_ltv                DECIMAL(6,3),
    approved_cltv               DECIMAL(6,3),
    approved_dti                DECIMAL(6,3),

    -- Denial Details (if denied)
    denial_reasons              JSONB,
    -- Array of: {code, description, category}

    adverse_action_required     BOOLEAN DEFAULT false,
    adverse_action_sent_date    DATE,

    -- Suspend Details (if suspended)
    suspend_reasons             JSONB,
    -- Array of: {code, description, items_needed}

    suspension_expiration       DATE,

    -- Counter Offer Details (if counter offer)
    counter_offer_terms         JSONB,
    -- {loan_amount, rate, term, ltv, conditions}

    counter_offer_expiration    DATE,
    counter_offer_response      VARCHAR(50),
    -- Values: accepted, rejected, expired, modified

    counter_offer_response_date TIMESTAMP WITH TIME ZONE,

    -- Decision Rationale
    decision_summary            TEXT NOT NULL,
    detailed_analysis           TEXT,
    risk_assessment             TEXT,
    compensating_factors        JSONB,
    -- Array of: {factor, description, weight}

    mitigating_factors          JSONB,
    -- Array of: {factor, description, mitigation}

    -- AUS Reference
    aus_findings_reference      UUID,
    aus_recommendation_followed BOOLEAN,
    aus_deviation_reason        TEXT,

    -- Loan Program Eligibility
    program_code                VARCHAR(50),
    investor_code               VARCHAR(50),
    eligibility_confirmed       BOOLEAN DEFAULT false,

    -- Quality Metrics
    income_verified             BOOLEAN,
    employment_verified         BOOLEAN,
    assets_verified             BOOLEAN,
    credit_verified             BOOLEAN,
    property_verified           BOOLEAN,

    -- Risk Scores at Decision
    decision_risk_score         INTEGER,
    fraud_risk_score            INTEGER,
    compliance_risk_score       INTEGER,

    -- Authority Level
    decision_authority_level    VARCHAR(50) NOT NULL,
    -- Values: standard, elevated, supervisor, committee

    within_delegated_authority  BOOLEAN DEFAULT true,
    authority_exception_reason  TEXT,

    -- Review Chain
    requires_second_review      BOOLEAN DEFAULT false,
    second_reviewer_id          UUID REFERENCES users(id),
    second_review_date          TIMESTAMP WITH TIME ZONE,
    second_review_decision      VARCHAR(50),
    -- Values: concur, override, escalate

    second_review_comments      TEXT,

    requires_supervisor_review  BOOLEAN DEFAULT false,
    supervisor_id               UUID REFERENCES users(id),
    supervisor_review_date      TIMESTAMP WITH TIME ZONE,
    supervisor_decision         VARCHAR(50),
    supervisor_comments         TEXT,

    -- Fair Lending Compliance
    fair_lending_review_done    BOOLEAN DEFAULT false,
    fair_lending_flags          JSONB,

    -- Metadata
    decision_metadata           JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_decision_type CHECK (decision_type IN (
        'approve', 'conditional_approve', 'suspend', 'deny', 'counter_offer',
        'refer_to_supervisor', 'request_exception', 'withdraw'
    )),
    CONSTRAINT chk_decision_status CHECK (decision_status IN (
        'pending', 'active', 'superseded', 'reversed', 'expired'
    ))
);

-- Indexes
CREATE INDEX idx_uw_decisions_loan ON underwriting_decisions(loan_id);
CREATE INDEX idx_uw_decisions_underwriter ON underwriting_decisions(underwriter_id);
CREATE INDEX idx_uw_decisions_type ON underwriting_decisions(decision_type);
CREATE INDEX idx_uw_decisions_status ON underwriting_decisions(decision_status);
CREATE INDEX idx_uw_decisions_date ON underwriting_decisions(decision_date);
CREATE INDEX idx_uw_decisions_queue ON underwriting_decisions(queue_item_id);
CREATE INDEX idx_uw_decisions_active ON underwriting_decisions(loan_id, decision_status)
    WHERE decision_status = 'active';

-- Trigger for updated_at
CREATE TRIGGER trg_underwriting_decisions_updated
    BEFORE UPDATE ON underwriting_decisions
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 3. conditions

Loan conditions (prior to docs, prior to funding, post-closing).

```sql
CREATE TABLE conditions (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    decision_id                 UUID REFERENCES underwriting_decisions(id),
    standard_condition_id       UUID REFERENCES standard_conditions_library(id),
    assigned_to_id              UUID REFERENCES users(id),
    responsible_party_id        UUID REFERENCES users(id),

    -- Condition Identification
    condition_code              VARCHAR(50) NOT NULL,
    condition_category          VARCHAR(50) NOT NULL,
    -- Values: credit, income, employment, assets, property, title, insurance,
    --         legal, compliance, documentation, appraisal, other

    condition_type              VARCHAR(50) NOT NULL,
    -- Values: prior_to_docs, prior_to_funding, prior_to_purchase, post_closing,
    --         prior_to_approval, prior_to_clear_to_close

    -- Condition Details
    condition_name              VARCHAR(255) NOT NULL,
    condition_description       TEXT NOT NULL,
    detailed_requirements       TEXT,

    -- Severity/Priority
    severity                    VARCHAR(20) NOT NULL DEFAULT 'standard',
    -- Values: critical, high, standard, low

    is_blocking                 BOOLEAN DEFAULT false,
    blocks_milestone            VARCHAR(50),
    -- Values: approval, clear_to_close, docs, funding, purchase

    -- Status Tracking
    condition_status            VARCHAR(50) NOT NULL DEFAULT 'open',
    -- Values: open, in_review, cleared, waived, not_applicable, expired

    status_reason               TEXT,

    -- Dates
    created_date                DATE NOT NULL DEFAULT CURRENT_DATE,
    due_date                    DATE,
    reminder_date               DATE,
    received_date               DATE,
    review_started_date         DATE,
    cleared_date                DATE,

    -- Clearing Details
    cleared_by_id               UUID REFERENCES users(id),
    clearing_method             VARCHAR(50),
    -- Values: document_received, verbal_verification, system_verified,
    --         waived, not_applicable, exception_approved

    clearing_notes              TEXT,

    -- Waiver Details
    waived_by_id                UUID REFERENCES users(id),
    waiver_date                 DATE,
    waiver_reason               TEXT,
    waiver_authority_level      VARCHAR(50),
    waiver_requires_approval    BOOLEAN DEFAULT false,
    waiver_approval_id          UUID REFERENCES exception_approvals(id),

    -- Responsible Party
    responsible_party_type      VARCHAR(50) NOT NULL DEFAULT 'underwriter',
    -- Values: underwriter, processor, loan_officer, borrower, third_party,
    --         title_company, appraiser, employer, insurance

    responsible_party_name      VARCHAR(255),
    responsible_party_contact   VARCHAR(255),

    -- Follow-up Tracking
    follow_up_count             INTEGER DEFAULT 0,
    last_follow_up_date         DATE,
    next_follow_up_date         DATE,
    follow_up_notes             TEXT,

    -- Document Requirements
    document_required           BOOLEAN DEFAULT true,
    required_document_types     JSONB,
    -- Array of document type codes

    -- Source Information
    condition_source            VARCHAR(50) NOT NULL,
    -- Values: underwriter, aus_finding, investor, compliance, title,
    --         appraisal, insurance, system_generated, checklist

    aus_finding_id              VARCHAR(100),
    investor_requirement_code   VARCHAR(50),

    -- Internal Tracking
    internal_notes              TEXT,
    borrower_visible            BOOLEAN DEFAULT false,
    borrower_message            TEXT,

    -- Aging
    days_outstanding            INTEGER GENERATED ALWAYS AS (
        CASE WHEN condition_status IN ('cleared', 'waived', 'not_applicable') THEN 0
             ELSE CURRENT_DATE - created_date
        END
    ) STORED,

    -- Metadata
    condition_metadata          JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_condition_category CHECK (condition_category IN (
        'credit', 'income', 'employment', 'assets', 'property', 'title',
        'insurance', 'legal', 'compliance', 'documentation', 'appraisal', 'other'
    )),
    CONSTRAINT chk_condition_type CHECK (condition_type IN (
        'prior_to_docs', 'prior_to_funding', 'prior_to_purchase', 'post_closing',
        'prior_to_approval', 'prior_to_clear_to_close'
    )),
    CONSTRAINT chk_condition_status CHECK (condition_status IN (
        'open', 'in_review', 'cleared', 'waived', 'not_applicable', 'expired'
    )),
    CONSTRAINT chk_condition_severity CHECK (severity IN (
        'critical', 'high', 'standard', 'low'
    ))
);

-- Indexes
CREATE INDEX idx_conditions_loan ON conditions(loan_id);
CREATE INDEX idx_conditions_decision ON conditions(decision_id);
CREATE INDEX idx_conditions_status ON conditions(condition_status);
CREATE INDEX idx_conditions_type ON conditions(condition_type);
CREATE INDEX idx_conditions_category ON conditions(condition_category);
CREATE INDEX idx_conditions_assigned ON conditions(assigned_to_id, condition_status);
CREATE INDEX idx_conditions_due ON conditions(due_date) WHERE condition_status = 'open';
CREATE INDEX idx_conditions_loan_open ON conditions(loan_id, condition_status)
    WHERE condition_status IN ('open', 'in_review');
CREATE INDEX idx_conditions_standard ON conditions(standard_condition_id);
CREATE INDEX idx_conditions_blocking ON conditions(loan_id, blocks_milestone)
    WHERE is_blocking = true AND condition_status = 'open';

-- Trigger for updated_at
CREATE TRIGGER trg_conditions_updated
    BEFORE UPDATE ON conditions
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 4. condition_documents

Documents submitted to satisfy conditions.

```sql
CREATE TABLE condition_documents (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    condition_id                UUID NOT NULL REFERENCES conditions(id),
    document_id                 UUID NOT NULL REFERENCES documents(id),
    reviewed_by_id              UUID REFERENCES users(id),

    -- Document Association
    association_type            VARCHAR(50) NOT NULL DEFAULT 'submitted',
    -- Values: submitted, supplemental, replacement, clarification

    -- Review Status
    review_status               VARCHAR(50) NOT NULL DEFAULT 'pending_review',
    -- Values: pending_review, under_review, accepted, rejected,
    --         partially_accepted, needs_clarification

    review_date                 TIMESTAMP WITH TIME ZONE,

    -- Review Details
    satisfies_condition         BOOLEAN,
    partial_satisfaction        BOOLEAN DEFAULT false,
    satisfaction_percentage     INTEGER,

    -- Acceptance/Rejection
    acceptance_notes            TEXT,
    rejection_reason            TEXT,
    rejection_code              VARCHAR(50),

    -- Quality Assessment
    document_quality            VARCHAR(20),
    -- Values: excellent, good, acceptable, poor, unacceptable

    legibility_ok               BOOLEAN,
    completeness_ok             BOOLEAN,
    authenticity_verified       BOOLEAN,

    -- Issues Found
    issues_found                JSONB,
    -- Array of: {issue_type, description, severity}

    -- Follow-up
    follow_up_required          BOOLEAN DEFAULT false,
    follow_up_items             JSONB,
    -- Array of: {item, description}

    -- Metadata
    submitted_date              TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    submitted_by_id             UUID REFERENCES users(id),

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_review_status CHECK (review_status IN (
        'pending_review', 'under_review', 'accepted', 'rejected',
        'partially_accepted', 'needs_clarification'
    ))
);

-- Indexes
CREATE INDEX idx_cond_docs_condition ON condition_documents(condition_id);
CREATE INDEX idx_cond_docs_document ON condition_documents(document_id);
CREATE INDEX idx_cond_docs_status ON condition_documents(review_status);
CREATE INDEX idx_cond_docs_reviewer ON condition_documents(reviewed_by_id);
CREATE INDEX idx_cond_docs_pending ON condition_documents(condition_id, review_status)
    WHERE review_status = 'pending_review';

-- Trigger for updated_at
CREATE TRIGGER trg_condition_documents_updated
    BEFORE UPDATE ON condition_documents
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 5. condition_history

Audit trail of all condition status changes.

```sql
CREATE TABLE condition_history (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    condition_id                UUID NOT NULL REFERENCES conditions(id),
    changed_by_id               UUID NOT NULL REFERENCES users(id),

    -- Change Details
    change_type                 VARCHAR(50) NOT NULL,
    -- Values: created, status_change, assigned, updated, cleared, waived,
    --         reopened, follow_up, note_added, document_linked, escalated

    previous_status             VARCHAR(50),
    new_status                  VARCHAR(50),

    previous_assigned_to        UUID REFERENCES users(id),
    new_assigned_to             UUID REFERENCES users(id),

    -- Change Context
    change_reason               TEXT,
    change_notes                TEXT,

    -- Field Changes (for detailed tracking)
    field_changes               JSONB,
    -- Array of: {field_name, old_value, new_value}

    -- System Context
    change_source               VARCHAR(50),
    -- Values: user_action, system_automated, api_call, workflow, integration

    related_document_id         UUID REFERENCES documents(id),

    -- Timestamp
    changed_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_cond_history_condition ON condition_history(condition_id);
CREATE INDEX idx_cond_history_changed_by ON condition_history(changed_by_id);
CREATE INDEX idx_cond_history_type ON condition_history(change_type);
CREATE INDEX idx_cond_history_timestamp ON condition_history(changed_at);
CREATE INDEX idx_cond_history_condition_time ON condition_history(condition_id, changed_at);
```

---

### 6. standard_conditions_library

Master library of standard conditions.

```sql
CREATE TABLE standard_conditions_library (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Identification
    condition_code              VARCHAR(50) NOT NULL UNIQUE,
    condition_name              VARCHAR(255) NOT NULL,

    -- Categorization
    condition_category          VARCHAR(50) NOT NULL,
    condition_type              VARCHAR(50) NOT NULL,
    severity                    VARCHAR(20) NOT NULL DEFAULT 'standard',

    -- Description Templates
    condition_template          TEXT NOT NULL,
    detailed_requirements       TEXT,
    clearing_instructions       TEXT,

    -- Applicability
    applicable_loan_types       JSONB,
    -- Array: ['conventional', 'fha', 'va', 'usda', 'jumbo', 'non_qm']

    applicable_property_types   JSONB,
    -- Array: ['single_family', 'condo', 'townhouse', 'multi_family', 'manufactured']

    applicable_transaction_types JSONB,
    -- Array: ['purchase', 'rate_term_refi', 'cash_out_refi']

    applicable_occupancy_types  JSONB,
    -- Array: ['primary', 'secondary', 'investment']

    -- Triggers/Rules
    auto_add_triggers           JSONB,
    -- Rules for automatic addition: {trigger_type, conditions}

    aus_finding_codes           JSONB,
    -- DU/LPA finding codes that trigger this condition

    -- Document Requirements
    required_document_types     JSONB,
    -- Array of document type codes

    -- Timing
    default_due_days            INTEGER,
    reminder_days_before        INTEGER,

    -- Flags
    is_blocking                 BOOLEAN DEFAULT false,
    blocks_milestone            VARCHAR(50),
    borrower_visible            BOOLEAN DEFAULT false,
    borrower_message_template   TEXT,

    -- Investor Mappings
    investor_condition_mappings JSONB,
    -- {investor_code: investor_condition_code}

    -- Status
    is_active                   BOOLEAN DEFAULT true,
    effective_date              DATE NOT NULL DEFAULT CURRENT_DATE,
    expiration_date             DATE,

    -- Metadata
    condition_metadata          JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1
);

-- Indexes
CREATE INDEX idx_std_cond_code ON standard_conditions_library(condition_code);
CREATE INDEX idx_std_cond_category ON standard_conditions_library(condition_category);
CREATE INDEX idx_std_cond_type ON standard_conditions_library(condition_type);
CREATE INDEX idx_std_cond_active ON standard_conditions_library(is_active);
CREATE INDEX idx_std_cond_loan_types ON standard_conditions_library USING GIN(applicable_loan_types);
CREATE INDEX idx_std_cond_aus_codes ON standard_conditions_library USING GIN(aus_finding_codes);

-- Trigger for updated_at
CREATE TRIGGER trg_std_conditions_library_updated
    BEFORE UPDATE ON standard_conditions_library
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 7. checklists

Underwriting checklists by loan type.

```sql
CREATE TABLE checklists (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    decision_id                 UUID REFERENCES underwriting_decisions(id),
    checklist_template_id       UUID REFERENCES checklist_templates(id),
    assigned_to_id              UUID REFERENCES users(id),

    -- Identification
    checklist_name              VARCHAR(255) NOT NULL,
    checklist_type              VARCHAR(50) NOT NULL,
    -- Values: initial_review, full_underwrite, condition_review,
    --         final_review, qc_review, investor_review

    -- Status
    checklist_status            VARCHAR(50) NOT NULL DEFAULT 'not_started',
    -- Values: not_started, in_progress, completed, approved, requires_review

    -- Progress Tracking
    total_items                 INTEGER NOT NULL DEFAULT 0,
    completed_items             INTEGER NOT NULL DEFAULT 0,
    passed_items                INTEGER NOT NULL DEFAULT 0,
    failed_items                INTEGER NOT NULL DEFAULT 0,
    na_items                    INTEGER NOT NULL DEFAULT 0,
    completion_percentage       DECIMAL(5,2) GENERATED ALWAYS AS (
        CASE WHEN total_items > 0 THEN (completed_items::DECIMAL / total_items) * 100
             ELSE 0 END
    ) STORED,

    -- Dates
    started_at                  TIMESTAMP WITH TIME ZONE,
    completed_at                TIMESTAMP WITH TIME ZONE,
    reviewed_at                 TIMESTAMP WITH TIME ZONE,

    -- Review
    reviewed_by_id              UUID REFERENCES users(id),
    review_notes                TEXT,

    -- Flags
    has_exceptions              BOOLEAN DEFAULT false,
    has_failures                BOOLEAN DEFAULT false,
    requires_supervisor_review  BOOLEAN DEFAULT false,

    -- Notes
    checklist_notes             TEXT,

    -- Metadata
    checklist_metadata          JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_checklist_status CHECK (checklist_status IN (
        'not_started', 'in_progress', 'completed', 'approved', 'requires_review'
    ))
);

-- Indexes
CREATE INDEX idx_checklists_loan ON checklists(loan_id);
CREATE INDEX idx_checklists_decision ON checklists(decision_id);
CREATE INDEX idx_checklists_status ON checklists(checklist_status);
CREATE INDEX idx_checklists_assigned ON checklists(assigned_to_id, checklist_status);
CREATE INDEX idx_checklists_type ON checklists(checklist_type);

-- Trigger for updated_at
CREATE TRIGGER trg_checklists_updated
    BEFORE UPDATE ON checklists
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 8. checklist_items

Individual items within checklists.

```sql
CREATE TABLE checklist_items (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    checklist_id                UUID NOT NULL REFERENCES checklists(id) ON DELETE CASCADE,
    parent_item_id              UUID REFERENCES checklist_items(id),

    -- Identification
    item_sequence               INTEGER NOT NULL,
    item_code                   VARCHAR(50),
    section_name                VARCHAR(255),

    -- Item Details
    item_description            TEXT NOT NULL,
    item_instructions           TEXT,
    regulatory_reference        VARCHAR(255),
    guideline_reference         VARCHAR(255),

    -- Item Type
    item_type                   VARCHAR(50) NOT NULL DEFAULT 'verification',
    -- Values: verification, calculation, comparison, documentation,
    --         compliance, yes_no, data_entry, comment

    -- Response
    response_type               VARCHAR(50) NOT NULL DEFAULT 'pass_fail',
    -- Values: pass_fail, yes_no, numeric, text, selection, date

    response_value              TEXT,
    numeric_value               DECIMAL(15,4),
    date_value                  DATE,

    -- Pass/Fail
    item_result                 VARCHAR(50),
    -- Values: pass, fail, na, pending, exception

    -- Validation
    expected_value              TEXT,
    validation_rule             TEXT,
    tolerance_range             JSONB,
    -- {min, max, tolerance_type: 'absolute'|'percentage'}

    -- Evidence
    evidence_required           BOOLEAN DEFAULT false,
    evidence_document_id        UUID REFERENCES documents(id),
    evidence_notes              TEXT,

    -- Completion
    completed_at                TIMESTAMP WITH TIME ZONE,
    completed_by_id             UUID REFERENCES users(id),

    -- Review
    reviewer_notes              TEXT,
    exception_requested         BOOLEAN DEFAULT false,
    exception_id                UUID REFERENCES exceptions(id),

    -- System Data
    auto_populated              BOOLEAN DEFAULT false,
    auto_populated_value        TEXT,
    auto_populated_source       VARCHAR(255),
    auto_populated_at           TIMESTAMP WITH TIME ZONE,

    -- Flags
    is_required                 BOOLEAN DEFAULT true,
    is_critical                 BOOLEAN DEFAULT false,
    skip_reason                 TEXT,

    -- Metadata
    item_metadata               JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_item_result CHECK (item_result IN (
        'pass', 'fail', 'na', 'pending', 'exception'
    )),
    CONSTRAINT uq_checklist_sequence UNIQUE (checklist_id, item_sequence)
);

-- Indexes
CREATE INDEX idx_checklist_items_checklist ON checklist_items(checklist_id);
CREATE INDEX idx_checklist_items_parent ON checklist_items(parent_item_id);
CREATE INDEX idx_checklist_items_result ON checklist_items(item_result);
CREATE INDEX idx_checklist_items_sequence ON checklist_items(checklist_id, item_sequence);
CREATE INDEX idx_checklist_items_critical ON checklist_items(checklist_id)
    WHERE is_critical = true;
CREATE INDEX idx_checklist_items_exception ON checklist_items(exception_id)
    WHERE exception_requested = true;

-- Trigger for updated_at
CREATE TRIGGER trg_checklist_items_updated
    BEFORE UPDATE ON checklist_items
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 9. checklist_templates

Master checklist templates.

```sql
CREATE TABLE checklist_templates (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Identification
    template_code               VARCHAR(50) NOT NULL UNIQUE,
    template_name               VARCHAR(255) NOT NULL,
    template_description        TEXT,

    -- Type
    checklist_type              VARCHAR(50) NOT NULL,

    -- Applicability
    applicable_loan_types       JSONB,
    applicable_property_types   JSONB,
    applicable_transaction_types JSONB,
    applicable_investors        JSONB,

    -- Template Items (JSON structure)
    template_items              JSONB NOT NULL,
    -- Array of checklist item definitions

    -- Status
    is_active                   BOOLEAN DEFAULT true,
    effective_date              DATE NOT NULL DEFAULT CURRENT_DATE,
    expiration_date             DATE,

    -- Versioning
    template_version            VARCHAR(20) NOT NULL DEFAULT '1.0',
    previous_version_id         UUID REFERENCES checklist_templates(id),

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1
);

-- Indexes
CREATE INDEX idx_checklist_templates_code ON checklist_templates(template_code);
CREATE INDEX idx_checklist_templates_type ON checklist_templates(checklist_type);
CREATE INDEX idx_checklist_templates_active ON checklist_templates(is_active);
CREATE INDEX idx_checklist_templates_loan_types ON checklist_templates USING GIN(applicable_loan_types);

-- Trigger for updated_at
CREATE TRIGGER trg_checklist_templates_updated
    BEFORE UPDATE ON checklist_templates
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 10. exceptions

Guideline exceptions requested/approved.

```sql
CREATE TABLE exceptions (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    decision_id                 UUID REFERENCES underwriting_decisions(id),
    requested_by_id             UUID NOT NULL REFERENCES users(id),

    -- Exception Identification
    exception_code              VARCHAR(50) NOT NULL,
    exception_type              VARCHAR(50) NOT NULL,
    -- Values: guideline, pricing, eligibility, documentation, ltv, dti,
    --         credit_score, reserves, income, property, compliance, policy

    -- Exception Details
    exception_name              VARCHAR(255) NOT NULL,
    exception_description       TEXT NOT NULL,

    -- Guideline Reference
    guideline_category          VARCHAR(50),
    guideline_reference         VARCHAR(255),
    guideline_requirement       TEXT,
    actual_value                TEXT,
    required_value              TEXT,
    variance_amount             TEXT,
    variance_percentage         DECIMAL(6,3),

    -- Business Justification
    business_justification      TEXT NOT NULL,
    compensating_factors        JSONB,
    -- Array of: {factor, description, supporting_evidence}

    risk_assessment             TEXT,
    mitigating_factors          TEXT,

    -- Request Status
    exception_status            VARCHAR(50) NOT NULL DEFAULT 'pending',
    -- Values: pending, under_review, approved, conditionally_approved,
    --         denied, withdrawn, expired

    -- Approval Requirements
    required_approval_level     VARCHAR(50) NOT NULL,
    -- Values: underwriter, senior_underwriter, supervisor, manager,
    --         director, committee, investor

    current_approval_level      VARCHAR(50),

    -- Dates
    requested_date              DATE NOT NULL DEFAULT CURRENT_DATE,
    due_date                    DATE,
    decision_date               DATE,
    expiration_date             DATE,

    -- Decision Details
    final_decision              VARCHAR(50),
    -- Values: approved, conditionally_approved, denied

    decision_comments           TEXT,
    decision_by_id              UUID REFERENCES users(id),

    -- Conditions (if conditionally approved)
    approval_conditions         JSONB,
    -- Array of conditions attached to approval

    -- Impact Assessment
    pricing_impact              JSONB,
    -- {llpa_adjustment, rate_adjustment, fee_adjustment}

    risk_rating_impact          VARCHAR(50),
    salability_impact           TEXT,
    investor_impact             TEXT,

    -- Supporting Documentation
    supporting_document_ids     JSONB,
    -- Array of document UUIDs

    -- Precedent Reference
    has_precedent               BOOLEAN DEFAULT false,
    precedent_loan_ids          JSONB,
    precedent_notes             TEXT,

    -- Tracking
    escalation_count            INTEGER DEFAULT 0,
    last_escalation_date        DATE,

    -- Metadata
    exception_metadata          JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_exception_type CHECK (exception_type IN (
        'guideline', 'pricing', 'eligibility', 'documentation', 'ltv', 'dti',
        'credit_score', 'reserves', 'income', 'property', 'compliance', 'policy'
    )),
    CONSTRAINT chk_exception_status CHECK (exception_status IN (
        'pending', 'under_review', 'approved', 'conditionally_approved',
        'denied', 'withdrawn', 'expired'
    ))
);

-- Indexes
CREATE INDEX idx_exceptions_loan ON exceptions(loan_id);
CREATE INDEX idx_exceptions_decision ON exceptions(decision_id);
CREATE INDEX idx_exceptions_status ON exceptions(exception_status);
CREATE INDEX idx_exceptions_type ON exceptions(exception_type);
CREATE INDEX idx_exceptions_requested_by ON exceptions(requested_by_id);
CREATE INDEX idx_exceptions_pending ON exceptions(required_approval_level, exception_status)
    WHERE exception_status IN ('pending', 'under_review');
CREATE INDEX idx_exceptions_date ON exceptions(requested_date);

-- Trigger for updated_at
CREATE TRIGGER trg_exceptions_updated
    BEFORE UPDATE ON exceptions
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 11. exception_approvals

Approval chain for exceptions.

```sql
CREATE TABLE exception_approvals (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    exception_id                UUID NOT NULL REFERENCES exceptions(id),
    approver_id                 UUID NOT NULL REFERENCES users(id),
    delegated_from_id           UUID REFERENCES users(id),

    -- Approval Details
    approval_level              VARCHAR(50) NOT NULL,
    -- Values: underwriter, senior_underwriter, supervisor, manager,
    --         director, committee, investor

    approval_sequence           INTEGER NOT NULL,

    -- Decision
    approval_decision           VARCHAR(50) NOT NULL,
    -- Values: approved, conditionally_approved, denied, escalated, abstained

    decision_date               TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    -- Comments
    decision_comments           TEXT,
    conditions_added            JSONB,
    -- Array of conditions added by this approver

    -- Risk Assessment by Approver
    risk_assessment             VARCHAR(20),
    -- Values: acceptable, elevated, high, unacceptable

    risk_notes                  TEXT,

    -- Authority Validation
    within_delegated_authority  BOOLEAN DEFAULT true,
    authority_limit             DECIMAL(15,2),
    delegation_reference        VARCHAR(100),

    -- Timing
    assigned_at                 TIMESTAMP WITH TIME ZONE,
    due_at                      TIMESTAMP WITH TIME ZONE,
    response_time_minutes       INTEGER,

    -- Escalation
    escalated_to_id             UUID REFERENCES users(id),
    escalation_reason           TEXT,

    -- Metadata
    approval_metadata           JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_approval_decision CHECK (approval_decision IN (
        'approved', 'conditionally_approved', 'denied', 'escalated', 'abstained'
    )),
    CONSTRAINT uq_exception_approver_sequence UNIQUE (exception_id, approval_sequence)
);

-- Indexes
CREATE INDEX idx_exc_approvals_exception ON exception_approvals(exception_id);
CREATE INDEX idx_exc_approvals_approver ON exception_approvals(approver_id);
CREATE INDEX idx_exc_approvals_decision ON exception_approvals(approval_decision);
CREATE INDEX idx_exc_approvals_level ON exception_approvals(approval_level);
CREATE INDEX idx_exc_approvals_date ON exception_approvals(decision_date);
CREATE INDEX idx_exc_approvals_sequence ON exception_approvals(exception_id, approval_sequence);

-- Trigger for updated_at
CREATE TRIGGER trg_exception_approvals_updated
    BEFORE UPDATE ON exception_approvals
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 12. risk_scores

Composite risk scores for loans.

```sql
CREATE TABLE risk_scores (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    decision_id                 UUID REFERENCES underwriting_decisions(id),
    calculated_by_id            UUID REFERENCES users(id),

    -- Score Identification
    score_type                  VARCHAR(50) NOT NULL,
    -- Values: overall, credit, fraud, compliance, collateral, capacity,
    --         character, conditions, prepayment

    score_version               VARCHAR(20) NOT NULL,
    scoring_model               VARCHAR(100) NOT NULL,

    -- Calculated Score
    raw_score                   DECIMAL(10,4) NOT NULL,
    normalized_score            INTEGER NOT NULL,
    -- Normalized to 0-1000 scale

    score_percentile            DECIMAL(5,2),

    -- Risk Rating
    risk_rating                 VARCHAR(20) NOT NULL,
    -- Values: very_low, low, moderate, elevated, high, very_high, critical

    risk_grade                  VARCHAR(10),
    -- Letter grades: A+, A, A-, B+, B, B-, C+, C, C-, D, F

    -- Score Components
    component_scores            JSONB NOT NULL,
    -- {component_name: {score, weight, contribution}}

    -- Risk Factors
    positive_factors            JSONB,
    -- Array of: {factor, impact, description}

    negative_factors            JSONB,
    -- Array of: {factor, impact, description, mitigation}

    neutral_factors             JSONB,

    -- Thresholds
    auto_approve_threshold      INTEGER,
    auto_decline_threshold      INTEGER,
    review_required             BOOLEAN DEFAULT false,
    threshold_action            VARCHAR(50),
    -- Values: auto_approve, auto_decline, manual_review, escalate

    -- Confidence
    confidence_level            DECIMAL(5,2),
    confidence_factors          JSONB,
    data_quality_score          DECIMAL(5,2),

    -- Comparison
    peer_comparison             JSONB,
    -- {avg_score, median_score, percentile, similar_loan_count}

    historical_comparison       JSONB,
    -- {previous_scores, trend, change_factors}

    -- Model Performance
    model_accuracy_rate         DECIMAL(5,4),
    expected_default_rate       DECIMAL(8,6),
    expected_loss_amount        DECIMAL(15,2),

    -- Effective Period
    score_date                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    effective_date              DATE NOT NULL DEFAULT CURRENT_DATE,
    expiration_date             DATE,
    is_current                  BOOLEAN DEFAULT true,

    -- Flags
    requires_review             BOOLEAN DEFAULT false,
    review_reason               TEXT,
    override_applied            BOOLEAN DEFAULT false,
    override_reason             TEXT,
    override_by_id              UUID REFERENCES users(id),

    -- Metadata
    score_metadata              JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_score_type CHECK (score_type IN (
        'overall', 'credit', 'fraud', 'compliance', 'collateral', 'capacity',
        'character', 'conditions', 'prepayment'
    )),
    CONSTRAINT chk_risk_rating CHECK (risk_rating IN (
        'very_low', 'low', 'moderate', 'elevated', 'high', 'very_high', 'critical'
    ))
);

-- Indexes
CREATE INDEX idx_risk_scores_loan ON risk_scores(loan_id);
CREATE INDEX idx_risk_scores_decision ON risk_scores(decision_id);
CREATE INDEX idx_risk_scores_type ON risk_scores(score_type);
CREATE INDEX idx_risk_scores_rating ON risk_scores(risk_rating);
CREATE INDEX idx_risk_scores_date ON risk_scores(score_date);
CREATE INDEX idx_risk_scores_current ON risk_scores(loan_id, score_type, is_current)
    WHERE is_current = true;
CREATE INDEX idx_risk_scores_normalized ON risk_scores(normalized_score);

-- Trigger for updated_at
CREATE TRIGGER trg_risk_scores_updated
    BEFORE UPDATE ON risk_scores
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 13. risk_factors

Individual risk factors contributing to risk scores.

```sql
CREATE TABLE risk_factors (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    risk_score_id               UUID NOT NULL REFERENCES risk_scores(id) ON DELETE CASCADE,
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Factor Identification
    factor_code                 VARCHAR(50) NOT NULL,
    factor_name                 VARCHAR(255) NOT NULL,
    factor_category             VARCHAR(50) NOT NULL,
    -- Values: credit, income, employment, assets, property, debt,
    --         fraud, compliance, market, borrower

    -- Factor Value
    factor_value                TEXT NOT NULL,
    expected_value              TEXT,
    threshold_value             TEXT,
    variance_from_threshold     DECIMAL(15,4),
    variance_percentage         DECIMAL(6,3),

    -- Impact Assessment
    impact_direction            VARCHAR(20) NOT NULL,
    -- Values: positive, negative, neutral

    impact_magnitude            VARCHAR(20) NOT NULL,
    -- Values: critical, significant, moderate, minor, negligible

    impact_score                DECIMAL(10,4) NOT NULL,
    weighted_impact             DECIMAL(10,4) NOT NULL,
    weight_applied              DECIMAL(6,4) NOT NULL,

    -- Risk Contribution
    contribution_to_total       DECIMAL(6,4),
    rank_in_category            INTEGER,
    is_primary_factor           BOOLEAN DEFAULT false,

    -- Factor Details
    factor_description          TEXT,
    data_source                 VARCHAR(100),
    calculation_method          TEXT,

    -- Thresholds and Limits
    lower_limit                 DECIMAL(15,4),
    upper_limit                 DECIMAL(15,4),
    optimal_range_min           DECIMAL(15,4),
    optimal_range_max           DECIMAL(15,4),

    -- Flags
    is_exception                BOOLEAN DEFAULT false,
    exception_id                UUID REFERENCES exceptions(id),
    requires_explanation        BOOLEAN DEFAULT false,
    explanation_provided        TEXT,

    -- Compensating Factors
    has_compensating_factor     BOOLEAN DEFAULT false,
    compensating_factor_ids     JSONB,
    -- Array of related factor IDs that compensate

    -- Metadata
    factor_metadata             JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_factor_category CHECK (factor_category IN (
        'credit', 'income', 'employment', 'assets', 'property', 'debt',
        'fraud', 'compliance', 'market', 'borrower'
    )),
    CONSTRAINT chk_impact_direction CHECK (impact_direction IN (
        'positive', 'negative', 'neutral'
    )),
    CONSTRAINT chk_impact_magnitude CHECK (impact_magnitude IN (
        'critical', 'significant', 'moderate', 'minor', 'negligible'
    ))
);

-- Indexes
CREATE INDEX idx_risk_factors_score ON risk_factors(risk_score_id);
CREATE INDEX idx_risk_factors_loan ON risk_factors(loan_id);
CREATE INDEX idx_risk_factors_code ON risk_factors(factor_code);
CREATE INDEX idx_risk_factors_category ON risk_factors(factor_category);
CREATE INDEX idx_risk_factors_impact ON risk_factors(impact_direction, impact_magnitude);
CREATE INDEX idx_risk_factors_primary ON risk_factors(risk_score_id)
    WHERE is_primary_factor = true;
CREATE INDEX idx_risk_factors_exception ON risk_factors(exception_id)
    WHERE is_exception = true;

-- Trigger for updated_at
CREATE TRIGGER trg_risk_factors_updated
    BEFORE UPDATE ON risk_factors
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 14. underwriter_notes

Notes and comments by underwriters.

```sql
CREATE TABLE underwriter_notes (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    decision_id                 UUID REFERENCES underwriting_decisions(id),
    author_id                   UUID NOT NULL REFERENCES users(id),
    parent_note_id              UUID REFERENCES underwriter_notes(id),

    -- Note Type
    note_type                   VARCHAR(50) NOT NULL DEFAULT 'general',
    -- Values: general, analysis, risk_assessment, condition_note,
    --         exception_note, communication, escalation, qc_finding,
    --         supervisor_review, investor_comment

    note_category               VARCHAR(50),
    -- Values: credit, income, employment, assets, property, appraisal,
    --         title, insurance, compliance, documentation, other

    -- Note Content
    subject                     VARCHAR(255),
    note_content                TEXT NOT NULL,

    -- Visibility
    visibility                  VARCHAR(50) NOT NULL DEFAULT 'internal',
    -- Values: internal, team, management, compliance, investor, borrower

    is_confidential             BOOLEAN DEFAULT false,
    confidentiality_reason      TEXT,

    -- Importance
    importance                  VARCHAR(20) DEFAULT 'normal',
    -- Values: critical, high, normal, low, fyi

    is_pinned                   BOOLEAN DEFAULT false,

    -- Status
    note_status                 VARCHAR(50) DEFAULT 'active',
    -- Values: active, resolved, archived, deleted

    -- Related Items
    related_condition_id        UUID REFERENCES conditions(id),
    related_exception_id        UUID REFERENCES exceptions(id),
    related_document_id         UUID REFERENCES documents(id),
    related_checklist_item_id   UUID REFERENCES checklist_items(id),

    -- Action Required
    action_required             BOOLEAN DEFAULT false,
    action_description          TEXT,
    action_assigned_to_id       UUID REFERENCES users(id),
    action_due_date             DATE,
    action_completed            BOOLEAN DEFAULT false,
    action_completed_date       DATE,
    action_completed_by_id      UUID REFERENCES users(id),

    -- Attachments
    attachment_ids              JSONB,
    -- Array of document/attachment UUIDs

    -- Replies
    reply_count                 INTEGER DEFAULT 0,
    last_reply_at               TIMESTAMP WITH TIME ZONE,

    -- Metadata
    note_metadata               JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_note_type CHECK (note_type IN (
        'general', 'analysis', 'risk_assessment', 'condition_note',
        'exception_note', 'communication', 'escalation', 'qc_finding',
        'supervisor_review', 'investor_comment'
    )),
    CONSTRAINT chk_note_visibility CHECK (visibility IN (
        'internal', 'team', 'management', 'compliance', 'investor', 'borrower'
    ))
);

-- Indexes
CREATE INDEX idx_uw_notes_loan ON underwriter_notes(loan_id);
CREATE INDEX idx_uw_notes_decision ON underwriter_notes(decision_id);
CREATE INDEX idx_uw_notes_author ON underwriter_notes(author_id);
CREATE INDEX idx_uw_notes_type ON underwriter_notes(note_type);
CREATE INDEX idx_uw_notes_parent ON underwriter_notes(parent_note_id);
CREATE INDEX idx_uw_notes_created ON underwriter_notes(created_at);
CREATE INDEX idx_uw_notes_pinned ON underwriter_notes(loan_id) WHERE is_pinned = true;
CREATE INDEX idx_uw_notes_action ON underwriter_notes(action_assigned_to_id, action_due_date)
    WHERE action_required = true AND action_completed = false;
CREATE INDEX idx_uw_notes_loan_active ON underwriter_notes(loan_id, note_status)
    WHERE note_status = 'active';

-- Trigger for updated_at
CREATE TRIGGER trg_underwriter_notes_updated
    BEFORE UPDATE ON underwriter_notes
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 15. credit_memos

Formal credit memoranda documenting underwriting decisions.

```sql
CREATE TABLE credit_memos (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    decision_id                 UUID REFERENCES underwriting_decisions(id),
    author_id                   UUID NOT NULL REFERENCES users(id),
    template_id                 UUID REFERENCES credit_memo_templates(id),

    -- Memo Identification
    memo_number                 VARCHAR(50) NOT NULL UNIQUE,
    memo_type                   VARCHAR(50) NOT NULL,
    -- Values: initial_approval, conditional_approval, final_approval,
    --         denial, suspension, exception_request, counter_offer,
    --         re_underwrite, appeal_response

    memo_status                 VARCHAR(50) NOT NULL DEFAULT 'draft',
    -- Values: draft, pending_review, under_review, approved, rejected, finalized

    -- Memo Content
    memo_title                  VARCHAR(255) NOT NULL,
    executive_summary           TEXT NOT NULL,

    -- Loan Summary Section
    loan_summary                JSONB NOT NULL,
    -- {loan_amount, term, rate, ltv, cltv, dti, loan_purpose, property_info}

    -- Borrower Analysis
    borrower_analysis           JSONB NOT NULL,
    -- {credit_summary, income_analysis, employment_history,
    --  assets_analysis, liabilities_analysis}

    credit_history_summary      TEXT,
    income_analysis             TEXT,
    employment_analysis         TEXT,
    asset_analysis              TEXT,
    debt_analysis               TEXT,

    -- Property Analysis
    property_analysis           JSONB NOT NULL,
    -- {property_description, value_analysis, condition, marketability}

    collateral_analysis         TEXT,
    appraisal_review            TEXT,

    -- Risk Analysis
    risk_analysis               JSONB NOT NULL,
    -- {overall_risk, risk_factors, mitigants}

    risk_summary                TEXT,
    compensating_factors        TEXT,

    -- AUS Analysis
    aus_summary                 JSONB,
    -- {system, recommendation, findings, deviations}

    aus_findings_analysis       TEXT,

    -- Compliance Review
    compliance_summary          JSONB,
    -- {qm_status, atr_status, hoepa_status, hmda_data}

    compliance_analysis         TEXT,

    -- Conditions
    conditions_summary          JSONB,
    -- {ptd_conditions, ptf_conditions, post_closing}

    -- Exceptions (if any)
    exceptions_summary          JSONB,
    -- Array of exception details

    -- Recommendation
    recommendation              VARCHAR(50) NOT NULL,
    -- Values: approve, conditional_approve, deny, suspend, counter_offer

    recommendation_rationale    TEXT NOT NULL,

    -- Decision Terms
    decision_terms              JSONB,
    -- {approved_amount, approved_rate, approved_term, conditions}

    -- Signatures
    prepared_by_id              UUID REFERENCES users(id),
    prepared_date               TIMESTAMP WITH TIME ZONE,

    reviewed_by_id              UUID REFERENCES users(id),
    reviewed_date               TIMESTAMP WITH TIME ZONE,
    review_comments             TEXT,

    approved_by_id              UUID REFERENCES users(id),
    approved_date               TIMESTAMP WITH TIME ZONE,
    approval_comments           TEXT,

    -- Document Generation
    generated_document_id       UUID REFERENCES documents(id),
    generated_at                TIMESTAMP WITH TIME ZONE,

    -- Version Control
    memo_version                INTEGER DEFAULT 1,
    previous_memo_id            UUID REFERENCES credit_memos(id),
    superseded_by_id            UUID REFERENCES credit_memos(id),

    -- Metadata
    memo_metadata               JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_memo_type CHECK (memo_type IN (
        'initial_approval', 'conditional_approval', 'final_approval',
        'denial', 'suspension', 'exception_request', 'counter_offer',
        're_underwrite', 'appeal_response'
    )),
    CONSTRAINT chk_memo_status CHECK (memo_status IN (
        'draft', 'pending_review', 'under_review', 'approved', 'rejected', 'finalized'
    ))
);

-- Indexes
CREATE INDEX idx_credit_memos_loan ON credit_memos(loan_id);
CREATE INDEX idx_credit_memos_decision ON credit_memos(decision_id);
CREATE INDEX idx_credit_memos_author ON credit_memos(author_id);
CREATE INDEX idx_credit_memos_type ON credit_memos(memo_type);
CREATE INDEX idx_credit_memos_status ON credit_memos(memo_status);
CREATE INDEX idx_credit_memos_number ON credit_memos(memo_number);
CREATE INDEX idx_credit_memos_created ON credit_memos(created_at);

-- Trigger for updated_at
CREATE TRIGGER trg_credit_memos_updated
    BEFORE UPDATE ON credit_memos
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 16. credit_memo_templates

Templates for credit memos.

```sql
CREATE TABLE credit_memo_templates (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Identification
    template_code               VARCHAR(50) NOT NULL UNIQUE,
    template_name               VARCHAR(255) NOT NULL,
    template_description        TEXT,

    -- Type
    memo_type                   VARCHAR(50) NOT NULL,

    -- Applicability
    applicable_loan_types       JSONB,
    applicable_decision_types   JSONB,

    -- Template Structure
    template_sections           JSONB NOT NULL,
    -- Array of section definitions

    section_requirements        JSONB,
    -- Required fields per section

    -- Formatting
    header_template             TEXT,
    footer_template             TEXT,
    signature_block_template    TEXT,

    -- Status
    is_active                   BOOLEAN DEFAULT true,
    effective_date              DATE NOT NULL DEFAULT CURRENT_DATE,
    expiration_date             DATE,

    -- Versioning
    template_version            VARCHAR(20) NOT NULL DEFAULT '1.0',

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1
);

-- Indexes
CREATE INDEX idx_memo_templates_code ON credit_memo_templates(template_code);
CREATE INDEX idx_memo_templates_type ON credit_memo_templates(memo_type);
CREATE INDEX idx_memo_templates_active ON credit_memo_templates(is_active);

-- Trigger for updated_at
CREATE TRIGGER trg_credit_memo_templates_updated
    BEFORE UPDATE ON credit_memo_templates
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 17. loan_comparisons

Comparison of current loan to similar funded loans.

```sql
CREATE TABLE loan_comparisons (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    decision_id                 UUID REFERENCES underwriting_decisions(id),
    generated_by_id             UUID REFERENCES users(id),

    -- Comparison Context
    comparison_type             VARCHAR(50) NOT NULL,
    -- Values: peer_loans, similar_risk, similar_property, similar_borrower,
    --         historical_performance, exception_precedent

    comparison_purpose          VARCHAR(50) NOT NULL,
    -- Values: risk_validation, pricing_validation, exception_support,
    --         decision_support, trending_analysis

    -- Comparison Criteria
    comparison_criteria         JSONB NOT NULL,
    -- {loan_type, property_type, ltv_range, dti_range, credit_range,
    --  property_state, time_period, etc.}

    -- Comparison Results
    total_loans_compared        INTEGER NOT NULL,
    matching_criteria_count     INTEGER NOT NULL,

    -- Comparable Loans
    comparable_loans            JSONB NOT NULL,
    -- Array of: {loan_id, loan_number, similarity_score, key_metrics,
    --            performance_data, comparison_notes}

    -- Statistical Analysis
    statistical_summary         JSONB NOT NULL,
    -- {mean, median, std_dev, min, max, percentiles} for each metric

    -- Subject Loan Position
    subject_loan_metrics        JSONB NOT NULL,
    -- Current loan's metrics for comparison

    subject_percentile_rank     JSONB,
    -- Percentile rank for each metric

    -- Performance Comparison
    performance_comparison      JSONB,
    -- {default_rate, prepayment_rate, delinquency_rate, loss_severity}

    expected_performance        JSONB,
    -- Predicted performance based on comparisons

    -- Analysis Summary
    analysis_summary            TEXT,
    key_findings                JSONB,
    -- Array of: {finding, significance, recommendation}

    risk_indicators             JSONB,
    -- Array of: {indicator, value, benchmark, status}

    -- Model Information
    comparison_model            VARCHAR(100),
    model_version               VARCHAR(20),
    similarity_algorithm        VARCHAR(100),

    -- Confidence
    confidence_score            DECIMAL(5,2),
    data_quality_score          DECIMAL(5,2),
    sample_size_adequate        BOOLEAN DEFAULT true,

    -- Flags
    outliers_detected           BOOLEAN DEFAULT false,
    outlier_details             JSONB,

    requires_review             BOOLEAN DEFAULT false,
    review_reason               TEXT,

    -- Validity
    valid_from                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    valid_until                 TIMESTAMP WITH TIME ZONE,
    is_current                  BOOLEAN DEFAULT true,

    -- Metadata
    comparison_metadata         JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_comparison_type CHECK (comparison_type IN (
        'peer_loans', 'similar_risk', 'similar_property', 'similar_borrower',
        'historical_performance', 'exception_precedent'
    ))
);

-- Indexes
CREATE INDEX idx_loan_comp_loan ON loan_comparisons(loan_id);
CREATE INDEX idx_loan_comp_decision ON loan_comparisons(decision_id);
CREATE INDEX idx_loan_comp_type ON loan_comparisons(comparison_type);
CREATE INDEX idx_loan_comp_current ON loan_comparisons(loan_id, is_current)
    WHERE is_current = true;
CREATE INDEX idx_loan_comp_created ON loan_comparisons(created_at);

-- Trigger for updated_at
CREATE TRIGGER trg_loan_comparisons_updated
    BEFORE UPDATE ON loan_comparisons
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 18. ai_recommendations

AI-generated underwriting recommendations.

```sql
CREATE TABLE ai_recommendations (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    decision_id                 UUID REFERENCES underwriting_decisions(id),

    -- AI Model Information
    ai_model_name               VARCHAR(100) NOT NULL,
    ai_model_version            VARCHAR(50) NOT NULL,
    model_type                  VARCHAR(50) NOT NULL,
    -- Values: risk_assessment, fraud_detection, income_analysis,
    --         document_verification, condition_suggestion, decision_support

    -- Recommendation Type
    recommendation_type         VARCHAR(50) NOT NULL,
    -- Values: approval_recommendation, condition_recommendation,
    --         risk_flag, fraud_alert, income_adjustment,
    --         document_request, exception_recommendation

    -- Recommendation Details
    recommendation_code         VARCHAR(50) NOT NULL,
    recommendation_title        VARCHAR(255) NOT NULL,
    recommendation_description  TEXT NOT NULL,
    detailed_rationale          TEXT,

    -- Primary Recommendation
    primary_action              VARCHAR(50) NOT NULL,
    -- Values: approve, conditional_approve, deny, suspend, review,
    --         request_docs, flag_risk, suggest_exception

    action_details              JSONB,
    -- Specific details about the recommended action

    -- Confidence Metrics
    confidence_score            DECIMAL(5,4) NOT NULL,
    -- 0.0000 to 1.0000

    confidence_level            VARCHAR(20) NOT NULL,
    -- Values: very_high, high, medium, low, very_low

    confidence_factors          JSONB,
    -- Array of: {factor, contribution, explanation}

    -- Risk Assessment
    predicted_risk_score        INTEGER,
    predicted_risk_rating       VARCHAR(20),
    predicted_default_probability DECIMAL(8,6),
    predicted_loss_severity     DECIMAL(6,4),

    -- Supporting Analysis
    key_factors                 JSONB NOT NULL,
    -- Array of: {factor_name, value, weight, impact, explanation}

    positive_indicators         JSONB,
    negative_indicators         JSONB,
    neutral_indicators          JSONB,

    -- Suggested Conditions
    suggested_conditions        JSONB,
    -- Array of: {condition_code, condition_text, reason}

    -- Alternative Recommendations
    alternative_recommendations JSONB,
    -- Array of: {action, confidence, rationale}

    -- Data Points Used
    data_inputs                 JSONB,
    -- Summary of data points used in analysis

    missing_data                JSONB,
    -- Data that was not available

    data_quality_assessment     JSONB,
    -- Assessment of input data quality

    -- Comparison to Similar Loans
    similar_loans_analysis      JSONB,
    -- {count, avg_performance, similarity_score}

    -- Human Override Tracking
    human_decision              VARCHAR(50),
    -- Values: accepted, rejected, modified, pending

    human_decision_date         TIMESTAMP WITH TIME ZONE,
    human_decision_by_id        UUID REFERENCES users(id),
    human_override_reason       TEXT,
    agreement_with_human        BOOLEAN,

    -- Feedback Loop
    feedback_provided           BOOLEAN DEFAULT false,
    feedback_score              INTEGER,
    -- 1-5 rating of recommendation quality

    feedback_comments           TEXT,
    feedback_by_id              UUID REFERENCES users(id),
    feedback_date               TIMESTAMP WITH TIME ZONE,

    -- Performance Tracking
    actual_outcome              VARCHAR(50),
    -- Values: performing, delinquent_30, delinquent_60, delinquent_90,
    --         default, prepaid, modified

    outcome_date                DATE,
    prediction_accuracy         BOOLEAN,

    -- Status
    recommendation_status       VARCHAR(50) NOT NULL DEFAULT 'active',
    -- Values: active, superseded, expired, invalidated

    expiration_date             TIMESTAMP WITH TIME ZONE,

    -- Regulatory/Compliance
    explainability_report       JSONB,
    -- Fair lending and regulatory compliance explanation

    protected_class_impact      JSONB,
    -- Analysis of potential disparate impact

    -- Metadata
    processing_time_ms          INTEGER,
    request_timestamp           TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    response_timestamp          TIMESTAMP WITH TIME ZONE,
    recommendation_metadata     JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_recommendation_type CHECK (recommendation_type IN (
        'approval_recommendation', 'condition_recommendation',
        'risk_flag', 'fraud_alert', 'income_adjustment',
        'document_request', 'exception_recommendation'
    )),
    CONSTRAINT chk_primary_action CHECK (primary_action IN (
        'approve', 'conditional_approve', 'deny', 'suspend', 'review',
        'request_docs', 'flag_risk', 'suggest_exception'
    )),
    CONSTRAINT chk_confidence_level CHECK (confidence_level IN (
        'very_high', 'high', 'medium', 'low', 'very_low'
    )),
    CONSTRAINT chk_confidence_score CHECK (confidence_score >= 0 AND confidence_score <= 1)
);

-- Indexes
CREATE INDEX idx_ai_rec_loan ON ai_recommendations(loan_id);
CREATE INDEX idx_ai_rec_decision ON ai_recommendations(decision_id);
CREATE INDEX idx_ai_rec_type ON ai_recommendations(recommendation_type);
CREATE INDEX idx_ai_rec_action ON ai_recommendations(primary_action);
CREATE INDEX idx_ai_rec_confidence ON ai_recommendations(confidence_score);
CREATE INDEX idx_ai_rec_status ON ai_recommendations(recommendation_status);
CREATE INDEX idx_ai_rec_model ON ai_recommendations(ai_model_name, ai_model_version);
CREATE INDEX idx_ai_rec_human ON ai_recommendations(human_decision);
CREATE INDEX idx_ai_rec_created ON ai_recommendations(created_at);
CREATE INDEX idx_ai_rec_active ON ai_recommendations(loan_id, recommendation_status)
    WHERE recommendation_status = 'active';

-- Trigger for updated_at
CREATE TRIGGER trg_ai_recommendations_updated
    BEFORE UPDATE ON ai_recommendations
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

### 19. underwriter_authority

Delegated authority levels for underwriters.

```sql
CREATE TABLE underwriter_authority (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    user_id                     UUID NOT NULL REFERENCES users(id),
    granted_by_id               UUID NOT NULL REFERENCES users(id),

    -- Authority Level
    authority_level             VARCHAR(50) NOT NULL,
    -- Values: jr_underwriter, underwriter, sr_underwriter,
    --         supervisor, manager, director, vp, committee

    -- Loan Type Authorities
    conventional_authority      BOOLEAN DEFAULT false,
    fha_authority               BOOLEAN DEFAULT false,
    va_authority                BOOLEAN DEFAULT false,
    usda_authority              BOOLEAN DEFAULT false,
    jumbo_authority             BOOLEAN DEFAULT false,
    non_qm_authority            BOOLEAN DEFAULT false,
    commercial_authority        BOOLEAN DEFAULT false,
    renovation_authority        BOOLEAN DEFAULT false,

    -- Amount Limits
    max_loan_amount             DECIMAL(15,2),
    max_ltv                     DECIMAL(6,3),
    max_cltv                    DECIMAL(6,3),
    min_credit_score            INTEGER,
    max_dti                     DECIMAL(6,3),

    -- Exception Authority
    exception_authority_level   VARCHAR(50),
    max_exception_amount        DECIMAL(15,2),
    max_ltv_exception           DECIMAL(6,3),
    max_dti_exception           DECIMAL(6,3),

    -- Decision Types
    can_approve                 BOOLEAN DEFAULT true,
    can_deny                    BOOLEAN DEFAULT true,
    can_suspend                 BOOLEAN DEFAULT true,
    can_counter_offer           BOOLEAN DEFAULT false,
    can_clear_conditions        BOOLEAN DEFAULT true,
    can_waive_conditions        BOOLEAN DEFAULT false,
    can_approve_exceptions      BOOLEAN DEFAULT false,

    -- Queue Management
    max_queue_capacity          INTEGER DEFAULT 50,
    daily_decision_target       INTEGER,

    -- Validity
    effective_date              DATE NOT NULL DEFAULT CURRENT_DATE,
    expiration_date             DATE,
    is_active                   BOOLEAN DEFAULT true,

    -- Training/Certification
    certifications              JSONB,
    -- Array of: {certification_type, certification_date, expiration_date}

    last_training_date          DATE,
    next_training_due           DATE,

    -- Notes
    authority_notes             TEXT,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL REFERENCES users(id),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID NOT NULL REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_authority_level CHECK (authority_level IN (
        'jr_underwriter', 'underwriter', 'sr_underwriter',
        'supervisor', 'manager', 'director', 'vp', 'committee'
    ))
);

-- Indexes
CREATE INDEX idx_uw_authority_user ON underwriter_authority(user_id);
CREATE INDEX idx_uw_authority_level ON underwriter_authority(authority_level);
CREATE INDEX idx_uw_authority_active ON underwriter_authority(user_id, is_active)
    WHERE is_active = true;

-- Trigger for updated_at
CREATE TRIGGER trg_underwriter_authority_updated
    BEFORE UPDATE ON underwriter_authority
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

---

## Supporting Functions

### 1. Calculate Priority Score

```sql
CREATE OR REPLACE FUNCTION calculate_queue_priority_score(
    p_lock_expiration_date DATE,
    p_closing_date DATE,
    p_sla_deadline TIMESTAMP WITH TIME ZONE,
    p_borrower_vip BOOLEAN,
    p_loan_officer_priority INTEGER,
    p_return_count INTEGER,
    p_aus_recommendation VARCHAR(50),
    p_loan_amount DECIMAL(15,2)
) RETURNS INTEGER AS $$
DECLARE
    v_score INTEGER := 500;  -- Base score
    v_days_to_lock INTEGER;
    v_days_to_closing INTEGER;
    v_hours_to_sla DECIMAL;
BEGIN
    -- Lock expiration urgency (max +200)
    IF p_lock_expiration_date IS NOT NULL THEN
        v_days_to_lock := p_lock_expiration_date - CURRENT_DATE;
        IF v_days_to_lock <= 0 THEN
            v_score := v_score + 200;
        ELSIF v_days_to_lock <= 3 THEN
            v_score := v_score + 150;
        ELSIF v_days_to_lock <= 7 THEN
            v_score := v_score + 100;
        ELSIF v_days_to_lock <= 14 THEN
            v_score := v_score + 50;
        END IF;
    END IF;

    -- Closing date urgency (max +150)
    IF p_closing_date IS NOT NULL THEN
        v_days_to_closing := p_closing_date - CURRENT_DATE;
        IF v_days_to_closing <= 7 THEN
            v_score := v_score + 150;
        ELSIF v_days_to_closing <= 14 THEN
            v_score := v_score + 100;
        ELSIF v_days_to_closing <= 21 THEN
            v_score := v_score + 50;
        END IF;
    END IF;

    -- SLA urgency (max +100)
    IF p_sla_deadline IS NOT NULL THEN
        v_hours_to_sla := EXTRACT(EPOCH FROM (p_sla_deadline - NOW())) / 3600;
        IF v_hours_to_sla <= 0 THEN
            v_score := v_score + 100;
        ELSIF v_hours_to_sla <= 4 THEN
            v_score := v_score + 75;
        ELSIF v_hours_to_sla <= 8 THEN
            v_score := v_score + 50;
        ELSIF v_hours_to_sla <= 24 THEN
            v_score := v_score + 25;
        END IF;
    END IF;

    -- VIP borrower bonus
    IF p_borrower_vip THEN
        v_score := v_score + 50;
    END IF;

    -- Loan officer priority (0-5 scale, max +25)
    v_score := v_score + COALESCE(p_loan_officer_priority, 0) * 5;

    -- Return count penalty/priority (returns get higher priority)
    v_score := v_score + COALESCE(p_return_count, 0) * 20;

    -- AUS recommendation factor
    IF p_aus_recommendation IN ('approve_eligible', 'accept') THEN
        v_score := v_score + 10;  -- Cleaner files slightly higher
    ELSIF p_aus_recommendation IN ('refer', 'caution', 'manual_underwrite') THEN
        v_score := v_score - 10;  -- Complex files slightly lower
    END IF;

    -- Loan amount factor (larger loans slightly higher priority)
    IF p_loan_amount >= 1000000 THEN
        v_score := v_score + 30;
    ELSIF p_loan_amount >= 500000 THEN
        v_score := v_score + 15;
    END IF;

    RETURN LEAST(GREATEST(v_score, 0), 1000);  -- Clamp to 0-1000
END;
$$ LANGUAGE plpgsql IMMUTABLE;
```

### 2. Auto-Assign to Underwriter

```sql
CREATE OR REPLACE FUNCTION auto_assign_to_underwriter(
    p_queue_item_id UUID
) RETURNS UUID AS $$
DECLARE
    v_queue_item RECORD;
    v_underwriter_id UUID;
BEGIN
    -- Get queue item details
    SELECT * INTO v_queue_item FROM underwriting_queue WHERE id = p_queue_item_id;

    -- Find best available underwriter
    SELECT ua.user_id INTO v_underwriter_id
    FROM underwriter_authority ua
    JOIN users u ON ua.user_id = u.id
    LEFT JOIN (
        SELECT assigned_underwriter_id, COUNT(*) as current_count
        FROM underwriting_queue
        WHERE queue_status IN ('assigned', 'in_review')
        GROUP BY assigned_underwriter_id
    ) q ON ua.user_id = q.assigned_underwriter_id
    WHERE ua.is_active = true
      AND u.is_active = true
      AND u.is_available = true
      -- Match specialty
      AND (
          (v_queue_item.specialty_required = 'conventional' AND ua.conventional_authority = true) OR
          (v_queue_item.specialty_required = 'fha' AND ua.fha_authority = true) OR
          (v_queue_item.specialty_required = 'va' AND ua.va_authority = true) OR
          (v_queue_item.specialty_required = 'jumbo' AND ua.jumbo_authority = true) OR
          (v_queue_item.specialty_required = 'non_qm' AND ua.non_qm_authority = true) OR
          (v_queue_item.specialty_required IS NULL)
      )
      -- Within authority limits
      AND (ua.max_loan_amount IS NULL OR ua.max_loan_amount >= v_queue_item.loan_amount)
      -- Under capacity
      AND (COALESCE(q.current_count, 0) < ua.max_queue_capacity)
    ORDER BY
      COALESCE(q.current_count, 0) ASC,  -- Least loaded first
      ua.authority_level DESC  -- Higher authority as tiebreaker
    LIMIT 1;

    IF v_underwriter_id IS NOT NULL THEN
        UPDATE underwriting_queue
        SET assigned_underwriter_id = v_underwriter_id,
            assigned_at = NOW(),
            queue_status = 'assigned'
        WHERE id = p_queue_item_id;
    END IF;

    RETURN v_underwriter_id;
END;
$$ LANGUAGE plpgsql;
```

---

## Materialized Views

### Queue Dashboard View

```sql
CREATE MATERIALIZED VIEW mv_underwriting_dashboard AS
SELECT
    uq.assigned_underwriter_id,
    u.full_name as underwriter_name,
    COUNT(*) FILTER (WHERE uq.queue_status = 'pending') as pending_count,
    COUNT(*) FILTER (WHERE uq.queue_status = 'assigned') as assigned_count,
    COUNT(*) FILTER (WHERE uq.queue_status = 'in_review') as in_review_count,
    COUNT(*) FILTER (WHERE uq.queue_status = 'on_hold') as on_hold_count,
    COUNT(*) FILTER (WHERE uq.queue_priority = 'critical') as critical_count,
    COUNT(*) FILTER (WHERE uq.queue_priority = 'high') as high_priority_count,
    COUNT(*) FILTER (WHERE uq.sla_deadline < NOW()) as sla_breach_count,
    COUNT(*) FILTER (WHERE uq.lock_expiration_date <= CURRENT_DATE + 7) as lock_expiring_count,
    AVG(uq.priority_score) as avg_priority_score,
    SUM(uq.loan_amount) as total_pipeline_amount
FROM underwriting_queue uq
LEFT JOIN users u ON uq.assigned_underwriter_id = u.id
WHERE uq.queue_status NOT IN ('completed', 'returned')
GROUP BY uq.assigned_underwriter_id, u.full_name;

CREATE UNIQUE INDEX idx_mv_uw_dashboard ON mv_underwriting_dashboard(assigned_underwriter_id);
```

### Condition Summary View

```sql
CREATE MATERIALIZED VIEW mv_condition_summary AS
SELECT
    c.loan_id,
    COUNT(*) as total_conditions,
    COUNT(*) FILTER (WHERE c.condition_status = 'open') as open_count,
    COUNT(*) FILTER (WHERE c.condition_status = 'in_review') as in_review_count,
    COUNT(*) FILTER (WHERE c.condition_status = 'cleared') as cleared_count,
    COUNT(*) FILTER (WHERE c.condition_status = 'waived') as waived_count,
    COUNT(*) FILTER (WHERE c.condition_type = 'prior_to_docs') as ptd_count,
    COUNT(*) FILTER (WHERE c.condition_type = 'prior_to_funding') as ptf_count,
    COUNT(*) FILTER (WHERE c.condition_type = 'post_closing') as post_closing_count,
    COUNT(*) FILTER (WHERE c.is_blocking = true AND c.condition_status = 'open') as blocking_count,
    MIN(c.due_date) FILTER (WHERE c.condition_status = 'open') as earliest_due_date,
    MAX(c.days_outstanding) as max_days_outstanding
FROM conditions c
GROUP BY c.loan_id;

CREATE UNIQUE INDEX idx_mv_cond_summary ON mv_condition_summary(loan_id);
```

---

## Refresh Functions

```sql
-- Refresh dashboard views (run every 5 minutes)
CREATE OR REPLACE FUNCTION refresh_underwriting_views()
RETURNS VOID AS $$
BEGIN
    REFRESH MATERIALIZED VIEW CONCURRENTLY mv_underwriting_dashboard;
    REFRESH MATERIALIZED VIEW CONCURRENTLY mv_condition_summary;
END;
$$ LANGUAGE plpgsql;
```

---

## Data Retention Policies

| Table | Retention Period | Archive Strategy |
|-------|------------------|------------------|
| underwriting_queue | 7 years | Archive completed items after 90 days |
| underwriting_decisions | Permanent | No deletion, regulatory requirement |
| conditions | 7 years | Archive with loan data |
| condition_documents | 7 years | Archive with conditions |
| condition_history | 7 years | Archive with conditions |
| exceptions | Permanent | No deletion, audit trail |
| exception_approvals | Permanent | No deletion, audit trail |
| risk_scores | 7 years | Archive non-current after 1 year |
| underwriter_notes | 7 years | Archive with loan data |
| credit_memos | Permanent | No deletion, regulatory requirement |
| ai_recommendations | 5 years | Archive for model training |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
