# Enumerations and Lookup Tables

This document defines all standardized enumerations (enums) and lookup values used across the LOS. Using PostgreSQL ENUM types for performance and data integrity.

---

## Tenant Enums

```sql
-- Tenant classification
CREATE TYPE tenant_type AS ENUM (
    'standard',      -- Shared infrastructure, schema isolation
    'enterprise',    -- Shared infrastructure, enhanced features
    'dedicated'      -- Dedicated infrastructure
);

CREATE TYPE tenant_tier AS ENUM (
    'starter',       -- Basic features
    'professional',  -- Standard features
    'enterprise'     -- All features + dedicated support
);

CREATE TYPE tenant_status AS ENUM (
    'pending',       -- Awaiting activation
    'active',        -- Normal operation
    'suspended',     -- Temporarily disabled
    'cancelled',     -- Terminated
    'migrating'      -- Data migration in progress
);
```

---

## User Enums

```sql
CREATE TYPE user_status AS ENUM (
    'pending',       -- Invited, not yet activated
    'active',        -- Normal operation
    'inactive',      -- Deactivated but retained
    'locked',        -- Temporarily locked (security)
    'suspended'      -- Admin suspended
);

CREATE TYPE user_role AS ENUM (
    -- Admin roles
    'super_admin',           -- System-wide (platform level)
    'tenant_admin',          -- Tenant administrator

    -- Loan roles
    'loan_officer',          -- Originates loans
    'loan_officer_assistant', -- Assists LO
    'processor',             -- Processes loans
    'underwriter',           -- Underwrites loans
    'closer',                -- Handles closing
    'funder',                -- Handles funding
    'post_closer',           -- Post-closing QC

    -- Support roles
    'compliance_officer',    -- Compliance review
    'secondary_marketing',   -- Investor/pricing
    'branch_manager',        -- Branch management
    'operations_manager',    -- Operations oversight

    -- External roles
    'borrower',              -- Borrower portal access
    'realtor',               -- Realtor partner portal
    'broker',                -- Wholesale broker
    'correspondent'          -- Correspondent lender
);
```

---

## Loan Enums

```sql
-- Loan Purpose
CREATE TYPE loan_purpose AS ENUM (
    'purchase',
    'refinance_rate_term',
    'refinance_cash_out',
    'construction',
    'construction_to_perm',
    'home_equity',
    'reverse_mortgage'
);

-- Loan Type
CREATE TYPE loan_type AS ENUM (
    'conventional',
    'fha',
    'va',
    'usda',
    'non_qm',
    'jumbo',
    'harp',
    'heloc',
    'reverse'
);

-- Non-QM Type (when loan_type = 'non_qm')
CREATE TYPE non_qm_type AS ENUM (
    'bank_statement_12',     -- 12-month bank statements
    'bank_statement_24',     -- 24-month bank statements
    'dscr',                  -- Debt Service Coverage Ratio
    'asset_depletion',       -- Asset-based qualification
    'asset_qualifier',       -- Asset qualifier program
    'foreign_national',      -- Foreign national program
    'itin',                  -- ITIN borrower
    'interest_only',         -- Interest-only Non-QM
    'no_ratio',              -- No DTI calculation
    '1099_only',             -- 1099 income only
    'profit_loss',           -- P&L statement based
    'wvoe',                  -- Written VOE only
    'recent_credit_event',   -- Recent BK/foreclosure
    'no_income_verification' -- Stated income (where legal)
);

-- Amortization
CREATE TYPE amortization_type AS ENUM (
    'fixed',
    'arm_3_1',
    'arm_5_1',
    'arm_7_1',
    'arm_10_1',
    'arm_5_6',
    'arm_7_6',
    'interest_only',
    'balloon',
    'gpm',                   -- Graduated Payment
    'arm_5_1_io',            -- ARM with IO period
    'arm_7_1_io'
);

-- Loan Status (high-level workflow)
CREATE TYPE loan_status AS ENUM (
    'application',           -- Initial application
    'processing',            -- Being processed
    'submitted',             -- Submitted to underwriting
    'underwriting',          -- In underwriting
    'conditional_approval',  -- Approved with conditions
    'approved',              -- Final approval
    'clear_to_close',        -- CTC
    'closing',               -- In closing
    'funding',               -- Funding in progress
    'funded',                -- Funded
    'purchased',             -- Sold to investor
    'on_hold',               -- Temporarily paused
    'suspended',             -- Suspended
    'denied',                -- Denied
    'withdrawn',             -- Borrower withdrew
    'cancelled'              -- Cancelled
);

-- Loan Milestone (granular tracking)
CREATE TYPE loan_milestone AS ENUM (
    -- Application
    'application_received',
    'application_in_progress',
    'application_complete',

    -- Disclosure
    'initial_disclosure_sent',
    'initial_disclosure_signed',

    -- Processing
    'processing_started',
    'credit_ordered',
    'credit_received',
    'appraisal_ordered',
    'appraisal_received',
    'title_ordered',
    'title_received',
    'processing_complete',

    -- Underwriting
    'submitted_to_underwriting',
    'in_underwriting',
    'conditional_approval',
    'conditions_submitted',
    'final_approval',

    -- Closing
    'clear_to_close',
    'closing_scheduled',
    'closing_disclosure_sent',
    'closing_disclosure_signed',
    'docs_to_title',
    'closing_complete',

    -- Funding
    'funding_requested',
    'funded',

    -- Post-Closing
    'shipped_to_investor',
    'purchased_by_investor'
);

-- Lock Status
CREATE TYPE lock_status AS ENUM (
    'floating',              -- Not locked
    'locked',                -- Rate locked
    'lock_expired',          -- Lock expired
    'relocked',              -- Relocked after expiration
    'extended'               -- Lock extended
);

-- Loan Channel
CREATE TYPE loan_channel AS ENUM (
    'retail',                -- Direct to consumer
    'wholesale',             -- Via broker
    'correspondent',         -- Correspondent lender
    'consumer_direct',       -- Online direct
    'builder',               -- Builder channel
    'affinity'               -- Affinity partner
);
```

---

## Borrower Enums

```sql
CREATE TYPE borrower_type AS ENUM (
    'primary',
    'co_borrower',
    'non_borrowing_spouse',
    'guarantor'
);

CREATE TYPE citizenship_status AS ENUM (
    'us_citizen',
    'permanent_resident',
    'non_permanent_resident',
    'non_resident_alien',
    'foreign_national'
);

CREATE TYPE marital_status AS ENUM (
    'married',
    'unmarried',
    'separated',
    'domestic_partnership',
    'civil_union'
);

CREATE TYPE employment_status AS ENUM (
    'employed',
    'self_employed',
    'retired',
    'unemployed',
    'student',
    'homemaker',
    'military',
    'disabled'
);

CREATE TYPE housing_type AS ENUM (
    'own',
    'rent',
    'living_rent_free',
    'military_housing'
);

CREATE TYPE preferred_contact_method AS ENUM (
    'email',
    'phone_cell',
    'phone_home',
    'phone_work',
    'text',
    'mail'
);
```

---

## Property Enums

```sql
CREATE TYPE property_type AS ENUM (
    'single_family',
    'townhouse',
    'condo',
    'condo_low_rise',
    'condo_high_rise',
    'coop',
    'pud',
    'manufactured',
    'modular',
    '2_unit',
    '3_unit',
    '4_unit',
    'multi_family',
    'commercial',
    'mixed_use',
    'land'
);

CREATE TYPE occupancy_type AS ENUM (
    'primary_residence',
    'second_home',
    'investment'
);
```

---

## AUS (Automated Underwriting) Enums

```sql
CREATE TYPE aus_type AS ENUM (
    'du',            -- Desktop Underwriter (Fannie)
    'lpa',           -- Loan Product Advisor (Freddie)
    'du_lpa',        -- Both submitted
    'manual',        -- Manual underwriting
    'none'           -- No AUS
);

CREATE TYPE aus_recommendation AS ENUM (
    -- DU Recommendations
    'approve_eligible',
    'approve_ineligible',
    'refer_eligible',
    'refer_ineligible',
    'refer_with_caution',
    'out_of_scope',
    'unable_to_determine',

    -- LPA Recommendations
    'accept',
    'caution',
    'ineligible',

    -- Manual
    'manual_approved',
    'manual_denied'
);
```

---

## Document Enums

```sql
CREATE TYPE document_status AS ENUM (
    'pending',           -- Awaiting upload
    'uploaded',          -- File received
    'processing',        -- AI processing
    'classified',        -- AI classified
    'reviewed',          -- Human reviewed
    'approved',          -- Accepted
    'rejected',          -- Rejected
    'expired'            -- Document expired
);

CREATE TYPE document_category AS ENUM (
    'application',       -- 1003, disclosures
    'income',            -- Pay stubs, W2s, tax returns
    'asset',             -- Bank statements, investment accounts
    'employment',        -- VOE, offer letters
    'credit',            -- Credit reports, explanations
    'property',          -- Appraisal, title, insurance
    'identity',          -- ID, SSN card
    'closing',           -- CD, notes, deed
    'compliance',        -- Disclosures, acknowledgments
    'other'              -- Miscellaneous
);

-- Specific document types (non-exhaustive, can be extended)
CREATE TYPE document_type AS ENUM (
    -- Application
    'urla_1003',
    'initial_le',
    'revised_le',
    'closing_disclosure',
    'intent_to_proceed',

    -- Income
    'paystub',
    'w2',
    'tax_return_personal',
    'tax_return_business',
    '1099',
    'profit_loss_statement',
    'bank_statement',
    'award_letter',

    -- Employment
    'voe_verbal',
    'voe_written',
    'offer_letter',
    'employment_contract',

    -- Assets
    'bank_statement_checking',
    'bank_statement_savings',
    'investment_statement',
    'retirement_statement',
    'gift_letter',
    'gift_source',

    -- Credit
    'credit_report',
    'credit_supplement',
    'letter_of_explanation',

    -- Property
    'appraisal',
    'title_commitment',
    'title_policy',
    'hazard_insurance',
    'flood_insurance',
    'hoa_certification',
    'condo_questionnaire',
    'purchase_contract',

    -- Identity
    'drivers_license',
    'passport',
    'ssn_card',
    'green_card',

    -- Closing
    'note',
    'deed_of_trust',
    'settlement_statement',
    'wire_instructions',

    -- Other
    'other'
);
```

---

## Compliance Enums

```sql
CREATE TYPE disclosure_type AS ENUM (
    'initial_le',
    'revised_le',
    'closing_disclosure',
    'initial_cd',
    'revised_cd',
    'final_cd',
    'intent_to_proceed',
    'appraisal_waiver',
    'right_to_receive_appraisal',
    'servicing_disclosure',
    'affiliated_business',
    'privacy_notice',
    'econsent',
    'credit_authorization',
    'state_specific'
);

CREATE TYPE hmda_action_type AS ENUM (
    '1',     -- Loan originated
    '2',     -- Application approved but not accepted
    '3',     -- Application denied
    '4',     -- Application withdrawn
    '5',     -- File closed for incompleteness
    '6',     -- Purchased loan
    '7',     -- Preapproval request denied
    '8'      -- Preapproval request approved but not accepted
);

CREATE TYPE qm_status AS ENUM (
    'qm_safe_harbor',        -- Safe Harbor QM
    'qm_rebuttable',         -- Rebuttable Presumption QM
    'qm_small_creditor',     -- Small Creditor QM
    'qm_balloon',            -- Balloon QM (rural)
    'qm_seasoned',           -- Seasoned QM
    'non_qm',                -- Non-QM
    'exempt'                 -- QM exempt
);
```

---

## Integration Enums

```sql
CREATE TYPE integration_status AS ENUM (
    'active',
    'inactive',
    'error',
    'pending_setup',
    'pending_approval'
);

CREATE TYPE webhook_event_type AS ENUM (
    -- Loan events
    'loan.created',
    'loan.updated',
    'loan.status_changed',
    'loan.milestone_changed',
    'loan.locked',
    'loan.approved',
    'loan.denied',
    'loan.funded',

    -- Borrower events
    'borrower.created',
    'borrower.updated',
    'borrower.econsent_received',

    -- Document events
    'document.uploaded',
    'document.classified',
    'document.approved',
    'document.rejected',

    -- Disclosure events
    'disclosure.sent',
    'disclosure.received',
    'disclosure.signed',

    -- Condition events
    'condition.added',
    'condition.cleared',
    'condition.waived',

    -- Communication events
    'task.created',
    'task.completed',
    'notification.sent'
);
```

---

## Branch/Office Enums

```sql
CREATE TYPE branch_status AS ENUM (
    'active',
    'inactive',
    'pending'
);
```

---

## Task/Workflow Enums

```sql
CREATE TYPE task_status AS ENUM (
    'pending',
    'in_progress',
    'completed',
    'cancelled',
    'blocked',
    'overdue'
);

CREATE TYPE task_priority AS ENUM (
    'low',
    'normal',
    'high',
    'urgent'
);

CREATE TYPE condition_status AS ENUM (
    'pending',
    'received',
    'under_review',
    'cleared',
    'waived',
    'not_applicable',
    'rejected'
);

CREATE TYPE condition_category AS ENUM (
    'prior_to_docs',
    'prior_to_funding',
    'prior_to_purchase',
    'post_closing'
);
```

---

## Fee Enums

```sql
CREATE TYPE fee_type AS ENUM (
    -- Origination
    'origination_fee',
    'discount_points',
    'application_fee',
    'processing_fee',
    'underwriting_fee',
    'administration_fee',

    -- Third Party
    'appraisal_fee',
    'credit_report_fee',
    'flood_certification_fee',
    'tax_service_fee',
    'title_search_fee',
    'title_insurance_lender',
    'title_insurance_owner',
    'settlement_fee',
    'recording_fee',
    'transfer_tax',
    'survey_fee',
    'pest_inspection_fee',
    'hoa_transfer_fee',
    'hoa_certification_fee',
    'attorney_fee',

    -- Prepaids
    'prepaid_interest',
    'homeowners_insurance_premium',
    'flood_insurance_premium',
    'mortgage_insurance_premium',
    'property_taxes',

    -- Escrows
    'escrow_homeowners_insurance',
    'escrow_property_taxes',
    'escrow_mortgage_insurance',
    'escrow_flood_insurance',
    'escrow_hoa',

    -- Other
    'other_fee'
);

CREATE TYPE fee_paid_by AS ENUM (
    'borrower',
    'seller',
    'lender',
    'broker',
    'other'
);

CREATE TYPE fee_paid_to AS ENUM (
    'lender',
    'broker',
    'affiliate',
    'third_party',
    'government'
);
```

---

## Communication Enums

```sql
CREATE TYPE notification_channel AS ENUM (
    'email',
    'sms',
    'in_app',
    'push',
    'webhook'
);

CREATE TYPE notification_status AS ENUM (
    'pending',
    'sent',
    'delivered',
    'failed',
    'bounced',
    'opened',
    'clicked'
);

CREATE TYPE message_type AS ENUM (
    'system',
    'user',
    'automated',
    'document_request',
    'task_reminder',
    'status_update',
    'compliance'
);
```

---

## State Codes (Reference)

```sql
CREATE TABLE ref_states (
    code        CHAR(2) PRIMARY KEY,
    name        VARCHAR(50) NOT NULL,
    is_active   BOOLEAN NOT NULL DEFAULT TRUE
);

INSERT INTO ref_states (code, name) VALUES
('AL', 'Alabama'), ('AK', 'Alaska'), ('AZ', 'Arizona'), ('AR', 'Arkansas'),
('CA', 'California'), ('CO', 'Colorado'), ('CT', 'Connecticut'), ('DE', 'Delaware'),
('DC', 'District of Columbia'), ('FL', 'Florida'), ('GA', 'Georgia'), ('HI', 'Hawaii'),
('ID', 'Idaho'), ('IL', 'Illinois'), ('IN', 'Indiana'), ('IA', 'Iowa'),
('KS', 'Kansas'), ('KY', 'Kentucky'), ('LA', 'Louisiana'), ('ME', 'Maine'),
('MD', 'Maryland'), ('MA', 'Massachusetts'), ('MI', 'Michigan'), ('MN', 'Minnesota'),
('MS', 'Mississippi'), ('MO', 'Missouri'), ('MT', 'Montana'), ('NE', 'Nebraska'),
('NV', 'Nevada'), ('NH', 'New Hampshire'), ('NJ', 'New Jersey'), ('NM', 'New Mexico'),
('NY', 'New York'), ('NC', 'North Carolina'), ('ND', 'North Dakota'), ('OH', 'Ohio'),
('OK', 'Oklahoma'), ('OR', 'Oregon'), ('PA', 'Pennsylvania'), ('RI', 'Rhode Island'),
('SC', 'South Carolina'), ('SD', 'South Dakota'), ('TN', 'Tennessee'), ('TX', 'Texas'),
('UT', 'Utah'), ('VT', 'Vermont'), ('VA', 'Virginia'), ('WA', 'Washington'),
('WV', 'West Virginia'), ('WI', 'Wisconsin'), ('WY', 'Wyoming'),
('PR', 'Puerto Rico'), ('VI', 'Virgin Islands'), ('GU', 'Guam');
```

---

## Index Recommendations

For ENUM columns frequently used in WHERE clauses:

```sql
-- Create indexes on commonly filtered enum columns
CREATE INDEX idx_loans_status ON loans(status);
CREATE INDEX idx_loans_loan_type ON loans(loan_type);
CREATE INDEX idx_loans_milestone ON loans(milestone);
CREATE INDEX idx_documents_status ON documents(status);
CREATE INDEX idx_documents_category ON documents(category);
CREATE INDEX idx_conditions_status ON conditions(status);
CREATE INDEX idx_tasks_status ON tasks(status);
```

---

## Enum Extension Pattern

When adding new enum values (PostgreSQL):

```sql
-- Add new value to existing enum
ALTER TYPE loan_status ADD VALUE 'new_status' AFTER 'existing_status';

-- Note: Cannot remove enum values in PostgreSQL
-- For major changes, create new enum and migrate data
```
