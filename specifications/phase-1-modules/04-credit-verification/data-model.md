# Module 04: Credit & Verification Services - Data Model

## Document Control
- **Version**: 1.0.0
- **Last Updated**: 2025-01-15
- **Author**: Senior Software Architect
- **Status**: Draft
- **Classification**: Highly Confidential - Contains PII Handling Specifications

---

## Table of Contents
1. [Overview](#overview)
2. [Entity Relationship Diagram](#entity-relationship-diagram)
3. [Credit Report Tables](#credit-report-tables)
4. [Verification Tables](#verification-tables)
5. [AUS Tables](#aus-tables)
6. [Tax Transcript Tables](#tax-transcript-tables)
7. [Fraud Detection Tables](#fraud-detection-tables)
8. [Audit and Compliance Tables](#audit-and-compliance-tables)
9. [Indexes and Performance](#indexes-and-performance)
10. [Data Retention and Archival](#data-retention-and-archival)

---

## Overview

This data model supports the Credit & Verification Services module, handling:
- Tri-merge credit reports from Equifax, Experian, and TransUnion via CoreLogic Credco
- Automated Underwriting System (AUS) submissions to DU and LPA
- Verification of Employment (VOE), Income (VOI), and Assets (VOA)
- IRS tax transcript requests and results
- Fraud detection and alerts

### Data Sensitivity Classification

| Classification | Description | Examples |
|----------------|-------------|----------|
| **PII-Critical** | Requires encryption at rest and in transit, masked in logs | SSN, full credit report XML |
| **PII-Sensitive** | Requires encryption, limited access | Names, addresses, account numbers |
| **PII-Standard** | Standard protection | Loan amounts, dates |
| **Internal** | Business data | Status codes, timestamps |

### Compliance Requirements
- **FCRA** (Fair Credit Reporting Act)
- **ECOA** (Equal Credit Opportunity Act)
- **GLBA** (Gramm-Leach-Bliley Act)
- **CCPA/CPRA** (California Consumer Privacy Act)
- **SOC 2 Type II**

---

## Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                           CREDIT & VERIFICATION DATA MODEL                               │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│  ┌──────────────┐         ┌──────────────────┐         ┌──────────────────┐            │
│  │   loans      │────────▶│  credit_reports  │────────▶│credit_tradelines │            │
│  └──────────────┘    1:N  └──────────────────┘    1:N  └──────────────────┘            │
│         │                          │                                                     │
│         │                          │ 1:N      ┌──────────────────┐                      │
│         │                          ├─────────▶│ credit_inquiries │                      │
│         │                          │          └──────────────────┘                      │
│         │                          │                                                     │
│         │                          │ 1:N      ┌────────────────────────┐                │
│         │                          ├─────────▶│credit_public_records   │                │
│         │                          │          └────────────────────────┘                │
│         │                          │                                                     │
│         │                          │ 1:3      ┌──────────────────┐                      │
│         │                          └─────────▶│  credit_scores   │                      │
│         │                                     └──────────────────┘                      │
│         │                                                                                │
│         │              ┌────────────────────┐                                           │
│         ├─────────────▶│ credit_supplements │                                           │
│         │         1:N  └────────────────────┘                                           │
│         │                                                                                │
│         │              ┌──────────────────┐         ┌──────────────────┐                │
│         ├─────────────▶│  voe_requests    │────────▶│   voe_results    │                │
│         │         1:N  └──────────────────┘    1:1  └──────────────────┘                │
│         │                                                                                │
│         │              ┌──────────────────┐         ┌──────────────────┐                │
│         ├─────────────▶│  voi_requests    │────────▶│   voi_results    │                │
│         │         1:N  └──────────────────┘    1:1  └──────────────────┘                │
│         │                                                                                │
│         │              ┌──────────────────┐         ┌──────────────────┐                │
│         ├─────────────▶│  voa_requests    │────────▶│   voa_results    │                │
│         │         1:N  └──────────────────┘    1:1  └──────────────────┘                │
│         │                                                                                │
│         │              ┌──────────────────┐         ┌──────────────────┐                │
│         ├─────────────▶│ aus_submissions  │────────▶│   aus_results    │                │
│         │         1:N  └──────────────────┘    1:1  └──────────────────┘                │
│         │                                                   │                            │
│         │                                                   │ 1:N                        │
│         │                                                   ▼                            │
│         │                                          ┌──────────────────┐                 │
│         │                                          │   aus_findings   │                 │
│         │                                          └──────────────────┘                 │
│         │                                                                                │
│         │              ┌────────────────────────┐  ┌────────────────────────┐           │
│         ├─────────────▶│tax_transcript_requests │─▶│ tax_transcript_results │           │
│         │         1:N  └────────────────────────┘  └────────────────────────┘           │
│         │                                                                                │
│         │              ┌──────────────────┐                                             │
│         └─────────────▶│   fraud_alerts   │                                             │
│                   1:N  └──────────────────┘                                             │
│                                                                                          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Credit Report Tables

### Table: `credit_reports`

Stores the master credit report record for each credit pull. Contains the raw MISMO XML and parsed summary data.

```sql
CREATE TABLE credit_reports (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    borrower_id                 UUID NOT NULL REFERENCES borrowers(id),

    -- Request Identification
    request_id                  VARCHAR(50) NOT NULL UNIQUE,
    vendor_reference_id         VARCHAR(100),
    credco_file_id              VARCHAR(50),

    -- Report Type
    report_type                 VARCHAR(20) NOT NULL CHECK (report_type IN (
                                    'TRI_MERGE',           -- Standard 3-bureau merge
                                    'SINGLE_BUREAU',       -- Single bureau pull
                                    'INFILE',              -- In-file report (soft pull)
                                    'SUPPLEMENT',          -- Credit supplement/update
                                    'RESCORE'              -- Rapid rescore
                                )),
    pull_type                   VARCHAR(10) NOT NULL CHECK (pull_type IN ('SOFT', 'HARD')),

    -- Bureaus Included
    includes_equifax            BOOLEAN DEFAULT FALSE,
    includes_experian           BOOLEAN DEFAULT FALSE,
    includes_transunion         BOOLEAN DEFAULT FALSE,

    -- Report Status
    status                      VARCHAR(30) NOT NULL CHECK (status IN (
                                    'PENDING',
                                    'ORDERED',
                                    'RECEIVED',
                                    'PARSED',
                                    'FAILED',
                                    'EXPIRED',
                                    'ARCHIVED'
                                )),

    -- Borrower Information (at time of pull)
    borrower_ssn_encrypted      BYTEA NOT NULL,          -- AES-256 encrypted
    borrower_ssn_hash           VARCHAR(64) NOT NULL,    -- SHA-256 for lookups
    borrower_first_name         VARCHAR(100),
    borrower_middle_name        VARCHAR(100),
    borrower_last_name          VARCHAR(100),
    borrower_suffix             VARCHAR(20),
    borrower_dob_encrypted      BYTEA,                   -- AES-256 encrypted

    -- Address at Time of Pull
    borrower_street_address     VARCHAR(200),
    borrower_unit               VARCHAR(50),
    borrower_city               VARCHAR(100),
    borrower_state              CHAR(2),
    borrower_zip                VARCHAR(10),

    -- Raw Report Data (Encrypted)
    raw_xml_encrypted           BYTEA,                   -- Full MISMO 3.4 XML, encrypted
    raw_xml_checksum            VARCHAR(64),             -- SHA-256 of unencrypted XML
    parsed_json                 JSONB,                   -- Parsed report data (non-sensitive)

    -- Report Timestamps
    report_date                 DATE,
    report_effective_date       DATE,
    report_expiration_date      DATE,                    -- 120 days from report_date

    -- Summary Scores (representative score from each bureau)
    equifax_score               SMALLINT CHECK (equifax_score BETWEEN 300 AND 850),
    experian_score              SMALLINT CHECK (experian_score BETWEEN 300 AND 850),
    transunion_score            SMALLINT CHECK (transunion_score BETWEEN 300 AND 850),
    representative_score        SMALLINT CHECK (representative_score BETWEEN 300 AND 850),
    score_model                 VARCHAR(50),             -- e.g., 'FICO_SCORE_9', 'VANTAGE_3'

    -- Summary Counts
    total_tradelines            INTEGER DEFAULT 0,
    open_tradelines             INTEGER DEFAULT 0,
    derogatory_count            INTEGER DEFAULT 0,
    public_record_count         INTEGER DEFAULT 0,
    inquiry_count_30_days       INTEGER DEFAULT 0,
    inquiry_count_90_days       INTEGER DEFAULT 0,
    inquiry_count_12_months     INTEGER DEFAULT 0,

    -- Liability Summary (for DTI calculation)
    total_monthly_payments      DECIMAL(12,2),
    mortgage_payment_total      DECIMAL(12,2),
    installment_payment_total   DECIMAL(12,2),
    revolving_payment_total     DECIMAL(12,2),
    other_payment_total         DECIMAL(12,2),
    total_revolving_balance     DECIMAL(14,2),
    total_revolving_limit       DECIMAL(14,2),
    revolving_utilization_pct   DECIMAL(5,2),

    -- Alert Flags
    has_fraud_alert             BOOLEAN DEFAULT FALSE,
    has_security_freeze         BOOLEAN DEFAULT FALSE,
    has_active_military         BOOLEAN DEFAULT FALSE,
    has_deceased_indicator      BOOLEAN DEFAULT FALSE,
    has_ssn_mismatch            BOOLEAN DEFAULT FALSE,
    has_address_discrepancy     BOOLEAN DEFAULT FALSE,

    -- Permissible Purpose Documentation
    permissible_purpose_code    VARCHAR(10) NOT NULL,    -- FCRA permissible purpose
    permissible_purpose_text    VARCHAR(500),
    authorization_date          TIMESTAMP WITH TIME ZONE,
    authorization_method        VARCHAR(50),             -- 'ELECTRONIC', 'WET_SIGNATURE', 'VERBAL'
    authorization_document_id   UUID,                    -- Reference to stored authorization

    -- Vendor/Cost Information
    vendor_code                 VARCHAR(20) DEFAULT 'CREDCO',
    cost_amount                 DECIMAL(8,2),
    billed_to_borrower          BOOLEAN DEFAULT FALSE,

    -- Processing Information
    ordered_at                  TIMESTAMP WITH TIME ZONE,
    received_at                 TIMESTAMP WITH TIME ZONE,
    parsed_at                   TIMESTAMP WITH TIME ZONE,
    processing_time_ms          INTEGER,
    retry_count                 INTEGER DEFAULT 0,
    last_error_message          TEXT,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Soft Delete
    is_deleted                  BOOLEAN DEFAULT FALSE,
    deleted_at                  TIMESTAMP WITH TIME ZONE,
    deleted_by                  UUID,
    deletion_reason             VARCHAR(200)
);

-- Table Comments
COMMENT ON TABLE credit_reports IS 'Stores credit reports from CoreLogic Credco tri-merge service';
COMMENT ON COLUMN credit_reports.borrower_ssn_encrypted IS 'SSN encrypted with AES-256-GCM using tenant-specific key';
COMMENT ON COLUMN credit_reports.raw_xml_encrypted IS 'Full MISMO 3.4 credit report XML, encrypted at rest';
COMMENT ON COLUMN credit_reports.representative_score IS 'Score used for underwriting (middle of 3, lower of 2, or only score)';
```

### Table: `credit_report_tradelines`

Stores individual tradeline (credit account) details from credit reports.

```sql
CREATE TABLE credit_report_tradelines (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Key
    credit_report_id            UUID NOT NULL REFERENCES credit_reports(id) ON DELETE CASCADE,

    -- Bureau Source
    reporting_bureau            VARCHAR(15) NOT NULL CHECK (reporting_bureau IN (
                                    'EQUIFAX', 'EXPERIAN', 'TRANSUNION', 'MERGED'
                                )),

    -- Creditor Information
    creditor_name               VARCHAR(200),
    creditor_name_normalized    VARCHAR(200),            -- Standardized for matching
    subscriber_code             VARCHAR(20),
    creditor_type               VARCHAR(50),             -- Industry classification

    -- Account Identification
    account_number_masked       VARCHAR(30),             -- Last 4 digits only
    account_number_encrypted    BYTEA,                   -- Full number, encrypted

    -- Account Type Classification
    account_type_code           VARCHAR(10),             -- MISMO account type code
    account_type_description    VARCHAR(100),
    ownership_type              VARCHAR(20) CHECK (ownership_type IN (
                                    'INDIVIDUAL',
                                    'JOINT',
                                    'AUTHORIZED_USER',
                                    'COSIGNER',
                                    'BUSINESS',
                                    'UNKNOWN'
                                )),

    -- Loan/Account Details
    loan_type                   VARCHAR(50),             -- Mortgage, Auto, Student, etc.
    collateral_type             VARCHAR(50),             -- For secured accounts

    -- Account Status
    account_status              VARCHAR(30),             -- Current, Paid, ChargedOff, etc.
    account_status_code         VARCHAR(10),
    is_open                     BOOLEAN,
    is_derogatory               BOOLEAN DEFAULT FALSE,
    derogatory_type             VARCHAR(50),             -- Late, ChargeOff, Collection, etc.

    -- Dates
    date_opened                 DATE,
    date_closed                 DATE,
    date_reported               DATE,
    date_last_activity          DATE,
    date_paid                   DATE,
    date_first_delinquency      DATE,
    date_major_derogatory       DATE,

    -- Financial Details
    credit_limit                DECIMAL(14,2),
    high_credit                 DECIMAL(14,2),
    original_loan_amount        DECIMAL(14,2),
    current_balance             DECIMAL(14,2),
    monthly_payment             DECIMAL(12,2),
    monthly_payment_calculated  DECIMAL(12,2),           -- Calculated if not reported
    past_due_amount             DECIMAL(12,2),

    -- Terms
    original_term_months        INTEGER,
    remaining_term_months       INTEGER,

    -- Payment History
    payment_pattern             VARCHAR(84),             -- 84-month payment history string
    times_30_days_late          SMALLINT DEFAULT 0,
    times_60_days_late          SMALLINT DEFAULT 0,
    times_90_days_late          SMALLINT DEFAULT 0,
    times_120_plus_late         SMALLINT DEFAULT 0,
    worst_rating_code           VARCHAR(10),
    worst_rating_date           DATE,

    -- Remarks/Comments
    creditor_remarks            TEXT,
    consumer_statement          TEXT,
    dispute_flag                BOOLEAN DEFAULT FALSE,
    dispute_date                DATE,

    -- DTI Treatment
    include_in_dti              BOOLEAN DEFAULT TRUE,
    dti_monthly_payment         DECIMAL(12,2),           -- Payment amount to use for DTI
    dti_exclusion_reason        VARCHAR(100),

    -- Matching/Deduplication
    tradeline_hash              VARCHAR(64),             -- For identifying duplicates across bureaus
    is_merged                   BOOLEAN DEFAULT FALSE,   -- Merged from multiple bureaus
    merged_from_ids             UUID[],                  -- IDs of source tradelines if merged

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE credit_report_tradelines IS 'Individual credit accounts/tradelines from credit reports';
COMMENT ON COLUMN credit_report_tradelines.payment_pattern IS '84-month payment history: C=Current, 1=30days, 2=60days, etc.';
```

### Table: `credit_report_inquiries`

Stores credit inquiries from the credit report.

```sql
CREATE TABLE credit_report_inquiries (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Key
    credit_report_id            UUID NOT NULL REFERENCES credit_reports(id) ON DELETE CASCADE,

    -- Bureau Source
    reporting_bureau            VARCHAR(15) NOT NULL CHECK (reporting_bureau IN (
                                    'EQUIFAX', 'EXPERIAN', 'TRANSUNION'
                                )),

    -- Inquiry Details
    inquiry_date                DATE NOT NULL,
    subscriber_code             VARCHAR(20),
    subscriber_name             VARCHAR(200),
    subscriber_name_normalized  VARCHAR(200),

    -- Industry Classification
    industry_code               VARCHAR(10),
    industry_description        VARCHAR(100),

    -- Inquiry Type
    inquiry_type                VARCHAR(20) CHECK (inquiry_type IN (
                                    'HARD',              -- Affects score
                                    'SOFT',              -- Promotional/account review
                                    'ACCOUNT_REVIEW',    -- Existing account check
                                    'PROMOTIONAL'        -- Pre-approved offers
                                )),

    -- Purpose
    inquiry_purpose             VARCHAR(100),

    -- Impact Assessment
    affects_score               BOOLEAN DEFAULT TRUE,
    is_mortgage_related         BOOLEAN DEFAULT FALSE,
    is_auto_related             BOOLEAN DEFAULT FALSE,
    is_student_loan_related     BOOLEAN DEFAULT FALSE,
    shopping_window_group_id    VARCHAR(50),             -- Groups related inquiries

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

COMMENT ON TABLE credit_report_inquiries IS 'Credit inquiries from credit report - used for rate shopping analysis';
COMMENT ON COLUMN credit_report_inquiries.shopping_window_group_id IS 'Groups mortgage/auto inquiries within 45-day shopping window';
```

### Table: `credit_report_public_records`

Stores public records from credit reports (bankruptcies, judgments, liens).

```sql
CREATE TABLE credit_report_public_records (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Key
    credit_report_id            UUID NOT NULL REFERENCES credit_reports(id) ON DELETE CASCADE,

    -- Bureau Source
    reporting_bureau            VARCHAR(15) NOT NULL CHECK (reporting_bureau IN (
                                    'EQUIFAX', 'EXPERIAN', 'TRANSUNION', 'MERGED'
                                )),

    -- Record Type
    record_type                 VARCHAR(30) NOT NULL CHECK (record_type IN (
                                    'BANKRUPTCY_CHAPTER_7',
                                    'BANKRUPTCY_CHAPTER_11',
                                    'BANKRUPTCY_CHAPTER_12',
                                    'BANKRUPTCY_CHAPTER_13',
                                    'TAX_LIEN_FEDERAL',
                                    'TAX_LIEN_STATE',
                                    'TAX_LIEN_LOCAL',
                                    'CIVIL_JUDGMENT',
                                    'FORECLOSURE',
                                    'GARNISHMENT',
                                    'OTHER'
                                )),

    -- Status
    record_status               VARCHAR(30),             -- Filed, Dismissed, Discharged, Released

    -- Court/Agency Information
    court_name                  VARCHAR(200),
    court_code                  VARCHAR(20),
    court_location              VARCHAR(200),
    docket_number               VARCHAR(100),
    case_number                 VARCHAR(100),

    -- Dates
    date_filed                  DATE,
    date_resolved               DATE,
    date_reported               DATE,
    date_verified               DATE,
    date_expires                DATE,                    -- When it ages off report

    -- Financial Details
    liability_amount            DECIMAL(14,2),
    asset_amount                DECIMAL(14,2),
    exempt_amount               DECIMAL(14,2),

    -- Bankruptcy Specific
    bankruptcy_type             VARCHAR(20),
    attorney_name               VARCHAR(200),
    trustee_name                VARCHAR(200),

    -- Plaintiff/Creditor Information
    plaintiff_name              VARCHAR(200),
    plaintiff_attorney          VARCHAR(200),

    -- Remarks
    remarks                     TEXT,
    consumer_dispute            BOOLEAN DEFAULT FALSE,

    -- Impact Assessment
    is_satisfied                BOOLEAN DEFAULT FALSE,
    years_since_discharge       DECIMAL(4,2),
    waiting_period_remaining    INTEGER,                 -- Months until eligible

    -- Matching
    record_hash                 VARCHAR(64),             -- For deduplication

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

COMMENT ON TABLE credit_report_public_records IS 'Public records from credit reports - bankruptcy, liens, judgments';
```

### Table: `credit_scores`

Stores all credit scores from each bureau with model details.

```sql
CREATE TABLE credit_scores (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Key
    credit_report_id            UUID NOT NULL REFERENCES credit_reports(id) ON DELETE CASCADE,

    -- Bureau
    bureau                      VARCHAR(15) NOT NULL CHECK (bureau IN (
                                    'EQUIFAX', 'EXPERIAN', 'TRANSUNION'
                                )),

    -- Score Details
    score_value                 SMALLINT CHECK (score_value BETWEEN 300 AND 850),
    score_model_name            VARCHAR(50) NOT NULL,    -- e.g., 'FICO Score 9'
    score_model_code            VARCHAR(20),             -- e.g., 'F9'
    score_model_version         VARCHAR(20),

    -- Score Type
    score_type                  VARCHAR(30) CHECK (score_type IN (
                                    'FICO_CLASSIC',
                                    'FICO_9',
                                    'FICO_10',
                                    'FICO_10T',
                                    'FICO_MORTGAGE',
                                    'VANTAGE_3',
                                    'VANTAGE_4',
                                    'CUSTOM'
                                )),

    -- Score Factors
    factor_1_code               VARCHAR(10),
    factor_1_description        VARCHAR(200),
    factor_2_code               VARCHAR(10),
    factor_2_description        VARCHAR(200),
    factor_3_code               VARCHAR(10),
    factor_3_description        VARCHAR(200),
    factor_4_code               VARCHAR(10),
    factor_4_description        VARCHAR(200),
    factor_5_code               VARCHAR(10),
    factor_5_description        VARCHAR(200),

    -- Score Validity
    score_date                  DATE,
    is_primary                  BOOLEAN DEFAULT FALSE,   -- Primary score for this bureau
    is_representative           BOOLEAN DEFAULT FALSE,   -- Used as the rep score for loan

    -- No Score Reason (if applicable)
    no_score_reason_code        VARCHAR(10),
    no_score_reason_description VARCHAR(200),

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

COMMENT ON TABLE credit_scores IS 'Credit scores from each bureau with scoring model details';
COMMENT ON COLUMN credit_scores.is_representative IS 'Indicates this is the score used for underwriting decisions';
```

### Table: `credit_supplements`

Stores credit supplement requests and updates.

```sql
CREATE TABLE credit_supplements (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    original_credit_report_id   UUID NOT NULL REFERENCES credit_reports(id),
    updated_credit_report_id    UUID REFERENCES credit_reports(id),

    -- Request Identification
    request_id                  VARCHAR(50) NOT NULL UNIQUE,
    vendor_reference_id         VARCHAR(100),

    -- Supplement Type
    supplement_type             VARCHAR(30) NOT NULL CHECK (supplement_type IN (
                                    'TRADELINE_UPDATE',      -- Update existing tradeline
                                    'TRADELINE_ADD',         -- Add missing tradeline
                                    'TRADELINE_DELETE',      -- Remove duplicate/error
                                    'PUBLIC_RECORD_UPDATE',  -- Update public record
                                    'INQUIRY_REMOVAL',       -- Remove unauthorized inquiry
                                    'PERSONAL_INFO_UPDATE',  -- Correct name/address/SSN
                                    'RAPID_RESCORE',         -- Rapid rescore request
                                    'FRAUD_ALERT',           -- Add/remove fraud alert
                                    'OTHER'
                                )),

    -- Status
    status                      VARCHAR(30) NOT NULL CHECK (status IN (
                                    'DRAFT',
                                    'PENDING_DOCUMENTATION',
                                    'SUBMITTED',
                                    'IN_PROGRESS',
                                    'COMPLETED',
                                    'REJECTED',
                                    'CANCELLED'
                                )),

    -- Request Details
    tradeline_id                UUID REFERENCES credit_report_tradelines(id),
    public_record_id            UUID REFERENCES credit_report_public_records(id),

    -- Change Request Details
    change_request_description  TEXT NOT NULL,
    creditor_name               VARCHAR(200),
    account_number_masked       VARCHAR(30),
    current_value               TEXT,
    requested_value             TEXT,

    -- Score Impact
    original_score              SMALLINT,
    projected_score             SMALLINT,
    actual_new_score            SMALLINT,
    score_change                SMALLINT,

    -- Supporting Documentation
    documentation_required      BOOLEAN DEFAULT FALSE,
    documentation_received      BOOLEAN DEFAULT FALSE,
    documentation_ids           UUID[],                  -- References to stored documents

    -- Creditor Contact
    creditor_contact_name       VARCHAR(200),
    creditor_contact_phone      VARCHAR(20),
    creditor_contact_fax        VARCHAR(20),
    creditor_response           TEXT,
    creditor_response_date      TIMESTAMP WITH TIME ZONE,

    -- Timing
    requested_at                TIMESTAMP WITH TIME ZONE,
    submitted_at                TIMESTAMP WITH TIME ZONE,
    completed_at                TIMESTAMP WITH TIME ZONE,
    expected_completion_date    DATE,

    -- Cost
    cost_amount                 DECIMAL(8,2),
    cost_billed                 BOOLEAN DEFAULT FALSE,

    -- Notes
    internal_notes              TEXT,
    rejection_reason            TEXT,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE credit_supplements IS 'Credit supplement and rapid rescore requests';
```

---

## Verification Tables

### Table: `voe_requests`

Verification of Employment requests.

```sql
CREATE TABLE voe_requests (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    borrower_id                 UUID NOT NULL REFERENCES borrowers(id),
    employment_id               UUID NOT NULL REFERENCES borrower_employments(id),

    -- Request Identification
    request_id                  VARCHAR(50) NOT NULL UNIQUE,
    vendor_reference_id         VARCHAR(100),

    -- Vendor
    vendor_code                 VARCHAR(30) NOT NULL CHECK (vendor_code IN (
                                    'THE_WORK_NUMBER',
                                    'TRUEWORK',
                                    'MANUAL',
                                    'EMPLOYER_DIRECT'
                                )),

    -- Request Type
    verification_type           VARCHAR(30) NOT NULL CHECK (verification_type IN (
                                    'AUTOMATED',             -- Electronic verification
                                    'MANUAL_STANDARD',       -- Standard mail/fax
                                    'MANUAL_VERBAL',         -- Verbal verification
                                    'MANUAL_WRITTEN'         -- Written verification
                                )),

    -- Status
    status                      VARCHAR(30) NOT NULL CHECK (status IN (
                                    'PENDING',
                                    'ORDERED',
                                    'IN_PROGRESS',
                                    'EMPLOYER_CONTACTED',
                                    'COMPLETED',
                                    'FAILED',
                                    'NOT_FOUND',
                                    'CANCELLED'
                                )),

    -- Employer Information (at time of request)
    employer_name               VARCHAR(200) NOT NULL,
    employer_ein_encrypted      BYTEA,
    employer_address            VARCHAR(500),
    employer_phone              VARCHAR(20),
    employer_fax                VARCHAR(20),
    employer_hr_contact         VARCHAR(200),
    employer_hr_email           VARCHAR(200),

    -- Employee Information
    employee_ssn_encrypted      BYTEA NOT NULL,
    employee_first_name         VARCHAR(100),
    employee_last_name          VARCHAR(100),
    employee_start_date_claimed DATE,
    employee_title_claimed      VARCHAR(100),
    employee_salary_claimed     DECIMAL(14,2),

    -- Request Configuration
    request_historical          BOOLEAN DEFAULT FALSE,   -- Request employment history
    request_income              BOOLEAN DEFAULT TRUE,    -- Request income verification
    request_probability         BOOLEAN DEFAULT FALSE,   -- Request probability of continued employment

    -- Timing
    ordered_at                  TIMESTAMP WITH TIME ZONE,
    employer_contacted_at       TIMESTAMP WITH TIME ZONE,
    completed_at                TIMESTAMP WITH TIME ZONE,
    expires_at                  DATE,                    -- Verification expiration

    -- Cost
    cost_amount                 DECIMAL(8,2),

    -- Error Handling
    retry_count                 INTEGER DEFAULT 0,
    last_error_code             VARCHAR(20),
    last_error_message          TEXT,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE voe_requests IS 'Verification of Employment request tracking';
```

### Table: `voe_results`

Verification of Employment results.

```sql
CREATE TABLE voe_results (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Key
    voe_request_id              UUID NOT NULL UNIQUE REFERENCES voe_requests(id),

    -- Result Status
    result_status               VARCHAR(30) NOT NULL CHECK (result_status IN (
                                    'VERIFIED',
                                    'PARTIALLY_VERIFIED',
                                    'NOT_VERIFIED',
                                    'EMPLOYER_NOT_FOUND',
                                    'EMPLOYEE_NOT_FOUND',
                                    'REFUSED'
                                )),

    -- Employment Verification
    employment_verified         BOOLEAN,
    employment_status           VARCHAR(30),             -- Active, Terminated, Leave, etc.
    employment_start_date       DATE,
    employment_end_date         DATE,
    is_currently_employed       BOOLEAN,

    -- Position Details
    job_title                   VARCHAR(200),
    department                  VARCHAR(200),
    employment_type             VARCHAR(30),             -- Full-time, Part-time, Contract
    work_schedule               VARCHAR(50),             -- Hours per week

    -- Income Verification
    income_verified             BOOLEAN,
    pay_frequency               VARCHAR(20),             -- Weekly, Bi-weekly, Monthly, etc.
    base_pay_amount             DECIMAL(14,2),
    base_pay_period             VARCHAR(20),             -- Hourly, Annual, etc.
    base_pay_annual             DECIMAL(14,2),
    overtime_average            DECIMAL(14,2),
    bonus_average               DECIMAL(14,2),
    commission_average          DECIMAL(14,2),
    other_income                DECIMAL(14,2),
    total_annual_income         DECIMAL(14,2),

    -- Pay Rate Changes
    pay_rate_effective_date     DATE,
    previous_pay_rate           DECIMAL(14,2),
    pay_increase_date           DATE,

    -- Year-to-Date Information
    ytd_gross_income            DECIMAL(14,2),
    ytd_as_of_date              DATE,

    -- Historical Income (if requested)
    prior_year_1_income         DECIMAL(14,2),
    prior_year_1                INTEGER,                 -- Year
    prior_year_2_income         DECIMAL(14,2),
    prior_year_2                INTEGER,

    -- Probability of Continued Employment
    probability_score           DECIMAL(5,2),
    probability_description     VARCHAR(200),

    -- Discrepancies
    has_discrepancy             BOOLEAN DEFAULT FALSE,
    start_date_discrepancy      BOOLEAN DEFAULT FALSE,
    income_discrepancy          BOOLEAN DEFAULT FALSE,
    title_discrepancy           BOOLEAN DEFAULT FALSE,
    discrepancy_notes           TEXT,

    -- Responder Information
    responder_name              VARCHAR(200),
    responder_title             VARCHAR(100),
    responder_phone             VARCHAR(20),
    responder_email             VARCHAR(200),
    response_date               DATE,

    -- Raw Response
    raw_response_encrypted      BYTEA,
    raw_response_format         VARCHAR(20),             -- JSON, XML, PDF

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE voe_results IS 'Verification of Employment results and findings';
```

### Table: `voi_requests`

Verification of Income requests.

```sql
CREATE TABLE voi_requests (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    borrower_id                 UUID NOT NULL REFERENCES borrowers(id),

    -- Request Identification
    request_id                  VARCHAR(50) NOT NULL UNIQUE,
    vendor_reference_id         VARCHAR(100),

    -- Vendor
    vendor_code                 VARCHAR(30) NOT NULL CHECK (vendor_code IN (
                                    'THE_WORK_NUMBER',
                                    'PLAID',
                                    'FINICITY',
                                    'ARGYLE',
                                    'TRUEWORK',
                                    'MANUAL'
                                )),

    -- Verification Type
    verification_type           VARCHAR(30) NOT NULL CHECK (verification_type IN (
                                    'PAYROLL_DIRECT',        -- Direct payroll data
                                    'BANK_INCOME',           -- Bank transaction analysis
                                    'TAX_DOCUMENT',          -- W2, 1099, etc.
                                    'MANUAL'
                                )),

    -- Status
    status                      VARCHAR(30) NOT NULL CHECK (status IN (
                                    'PENDING',
                                    'ORDERED',
                                    'AWAITING_CONSUMER',     -- Needs consumer authorization
                                    'IN_PROGRESS',
                                    'COMPLETED',
                                    'FAILED',
                                    'CANCELLED'
                                )),

    -- Borrower Information
    borrower_ssn_encrypted      BYTEA NOT NULL,
    borrower_first_name         VARCHAR(100),
    borrower_last_name          VARCHAR(100),
    borrower_email              VARCHAR(200),

    -- Request Configuration
    income_period_months        INTEGER DEFAULT 24,      -- Months of income to verify
    include_ytd                 BOOLEAN DEFAULT TRUE,
    include_w2                  BOOLEAN DEFAULT TRUE,
    include_paystubs            BOOLEAN DEFAULT TRUE,

    -- Consumer Authorization
    consumer_auth_required      BOOLEAN DEFAULT TRUE,
    consumer_auth_sent_at       TIMESTAMP WITH TIME ZONE,
    consumer_auth_completed_at  TIMESTAMP WITH TIME ZONE,
    consumer_auth_method        VARCHAR(30),

    -- Timing
    ordered_at                  TIMESTAMP WITH TIME ZONE,
    completed_at                TIMESTAMP WITH TIME ZONE,
    expires_at                  DATE,

    -- Cost
    cost_amount                 DECIMAL(8,2),

    -- Error Handling
    retry_count                 INTEGER DEFAULT 0,
    last_error_code             VARCHAR(20),
    last_error_message          TEXT,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE voi_requests IS 'Verification of Income request tracking';
```

### Table: `voi_results`

Verification of Income results.

```sql
CREATE TABLE voi_results (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Key
    voi_request_id              UUID NOT NULL UNIQUE REFERENCES voi_requests(id),

    -- Result Status
    result_status               VARCHAR(30) NOT NULL CHECK (result_status IN (
                                    'VERIFIED',
                                    'PARTIALLY_VERIFIED',
                                    'NOT_VERIFIED',
                                    'INSUFFICIENT_DATA',
                                    'FAILED'
                                )),

    -- Confidence Level
    confidence_score            DECIMAL(5,2),            -- 0-100
    confidence_level            VARCHAR(20),             -- HIGH, MEDIUM, LOW

    -- Income Summary
    verified_monthly_income     DECIMAL(14,2),
    verified_annual_income      DECIMAL(14,2),
    income_trend                VARCHAR(20),             -- INCREASING, STABLE, DECREASING
    income_stability_score      DECIMAL(5,2),

    -- Income Breakdown
    base_income_monthly         DECIMAL(14,2),
    overtime_income_monthly     DECIMAL(14,2),
    bonus_income_monthly        DECIMAL(14,2),
    commission_income_monthly   DECIMAL(14,2),
    other_income_monthly        DECIMAL(14,2),

    -- Income Sources (JSON array of income sources)
    income_sources              JSONB,

    -- Year-over-Year
    current_year_ytd_income     DECIMAL(14,2),
    current_year_projected      DECIMAL(14,2),
    prior_year_total_income     DECIMAL(14,2),
    two_years_prior_income      DECIMAL(14,2),

    -- Pay Information
    most_recent_pay_date        DATE,
    most_recent_pay_amount      DECIMAL(12,2),
    pay_frequency               VARCHAR(20),
    employer_name               VARCHAR(200),

    -- Document Verification
    w2_verified                 BOOLEAN DEFAULT FALSE,
    w2_years_verified           INTEGER[],
    paystubs_verified           BOOLEAN DEFAULT FALSE,
    paystub_count               INTEGER,
    paystub_period_start        DATE,
    paystub_period_end          DATE,

    -- Discrepancies
    has_discrepancy             BOOLEAN DEFAULT FALSE,
    discrepancy_details         TEXT,
    stated_income               DECIMAL(14,2),
    income_variance_pct         DECIMAL(5,2),

    -- Raw Data
    raw_response_encrypted      BYTEA,
    parsed_response             JSONB,

    -- Supporting Documents Generated
    generated_voi_report_id     UUID,                    -- Reference to stored report

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE voi_results IS 'Verification of Income results and analysis';
```

### Table: `voa_requests`

Verification of Assets requests.

```sql
CREATE TABLE voa_requests (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    borrower_id                 UUID NOT NULL REFERENCES borrowers(id),

    -- Request Identification
    request_id                  VARCHAR(50) NOT NULL UNIQUE,
    vendor_reference_id         VARCHAR(100),

    -- Vendor
    vendor_code                 VARCHAR(30) NOT NULL CHECK (vendor_code IN (
                                    'PLAID',
                                    'FINICITY',
                                    'YODLEE',
                                    'QUOVO',
                                    'MANUAL'
                                )),

    -- Status
    status                      VARCHAR(30) NOT NULL CHECK (status IN (
                                    'PENDING',
                                    'ORDERED',
                                    'AWAITING_CONSUMER',
                                    'CONSUMER_LINKING',
                                    'IN_PROGRESS',
                                    'COMPLETED',
                                    'FAILED',
                                    'CANCELLED',
                                    'EXPIRED'
                                )),

    -- Borrower Information
    borrower_first_name         VARCHAR(100),
    borrower_last_name          VARCHAR(100),
    borrower_email              VARCHAR(200),

    -- Request Configuration
    statement_period_days       INTEGER DEFAULT 60,
    include_checking            BOOLEAN DEFAULT TRUE,
    include_savings             BOOLEAN DEFAULT TRUE,
    include_investments         BOOLEAN DEFAULT TRUE,
    include_retirement          BOOLEAN DEFAULT TRUE,

    -- Consumer Authorization
    consumer_auth_required      BOOLEAN DEFAULT TRUE,
    consumer_auth_url           TEXT,
    consumer_auth_sent_at       TIMESTAMP WITH TIME ZONE,
    consumer_auth_expires_at    TIMESTAMP WITH TIME ZONE,
    consumer_auth_completed_at  TIMESTAMP WITH TIME ZONE,

    -- Plaid-specific
    plaid_link_token            VARCHAR(500),
    plaid_access_token_encrypted BYTEA,
    plaid_item_id               VARCHAR(100),

    -- Institution Linking
    institutions_requested      INTEGER DEFAULT 0,
    institutions_linked         INTEGER DEFAULT 0,

    -- Timing
    ordered_at                  TIMESTAMP WITH TIME ZONE,
    completed_at                TIMESTAMP WITH TIME ZONE,
    expires_at                  DATE,

    -- Cost
    cost_amount                 DECIMAL(8,2),

    -- Error Handling
    retry_count                 INTEGER DEFAULT 0,
    last_error_code             VARCHAR(20),
    last_error_message          TEXT,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE voa_requests IS 'Verification of Assets request tracking';
```

### Table: `voa_results`

Verification of Assets results.

```sql
CREATE TABLE voa_results (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Key
    voa_request_id              UUID NOT NULL UNIQUE REFERENCES voa_requests(id),

    -- Result Status
    result_status               VARCHAR(30) NOT NULL CHECK (result_status IN (
                                    'VERIFIED',
                                    'PARTIALLY_VERIFIED',
                                    'NOT_VERIFIED',
                                    'INSUFFICIENT_HISTORY',
                                    'FAILED'
                                )),

    -- Summary Totals
    total_verified_assets       DECIMAL(16,2),
    total_liquid_assets         DECIMAL(16,2),
    total_retirement_assets     DECIMAL(16,2),
    total_investment_assets     DECIMAL(16,2),

    -- Account Summary
    accounts_verified           INTEGER,
    checking_accounts           INTEGER,
    savings_accounts            INTEGER,
    investment_accounts         INTEGER,
    retirement_accounts         INTEGER,

    -- Detailed Accounts (JSON array)
    verified_accounts           JSONB,
    /*
    Example structure:
    [
        {
            "institution_name": "Chase Bank",
            "account_type": "CHECKING",
            "account_mask": "****1234",
            "current_balance": 15000.00,
            "available_balance": 14500.00,
            "average_balance_60_day": 12000.00,
            "is_owner_verified": true,
            "large_deposits": [
                {"date": "2024-01-15", "amount": 5000.00, "description": "PAYROLL"}
            ],
            "nsf_count": 0
        }
    ]
    */

    -- Large Deposit Analysis
    large_deposits_detected     INTEGER DEFAULT 0,
    large_deposit_total         DECIMAL(16,2),
    large_deposits_explained    INTEGER DEFAULT 0,

    -- Transaction Analysis
    average_monthly_deposits    DECIMAL(14,2),
    average_monthly_withdrawals DECIMAL(14,2),
    nsf_overdraft_count         INTEGER DEFAULT 0,
    nsf_last_occurrence         DATE,

    -- Fraud Indicators
    fraud_risk_score            DECIMAL(5,2),
    fraud_flags                 JSONB,
    identity_match_score        DECIMAL(5,2),

    -- Statement Period
    statement_period_start      DATE,
    statement_period_end        DATE,
    days_of_history             INTEGER,

    -- Raw Data
    raw_response_encrypted      BYTEA,
    parsed_response             JSONB,

    -- Generated Reports
    generated_voa_report_id     UUID,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE voa_results IS 'Verification of Assets results including account details and analysis';
```

---

## AUS Tables

### Table: `aus_submissions`

Automated Underwriting System submissions.

```sql
CREATE TABLE aus_submissions (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Submission Identification
    submission_id               VARCHAR(50) NOT NULL UNIQUE,

    -- AUS System
    aus_system                  VARCHAR(10) NOT NULL CHECK (aus_system IN ('DU', 'LPA')),
    aus_version                 VARCHAR(20),

    -- Status
    status                      VARCHAR(30) NOT NULL CHECK (status IN (
                                    'DRAFT',
                                    'VALIDATING',
                                    'SUBMITTED',
                                    'PROCESSING',
                                    'COMPLETED',
                                    'ERROR',
                                    'CANCELLED'
                                )),

    -- Submission Type
    submission_type             VARCHAR(30) NOT NULL CHECK (submission_type IN (
                                    'INITIAL',
                                    'RESUBMISSION',
                                    'WHAT_IF',
                                    'FINAL'
                                )),
    submission_number           INTEGER DEFAULT 1,       -- Sequence number for this loan

    -- Request Details
    request_mismo_version       VARCHAR(10),             -- e.g., '3.4'
    request_xml_encrypted       BYTEA,                   -- Full MISMO request XML
    request_checksum            VARCHAR(64),

    -- Credit Report Reference
    credit_report_id            UUID REFERENCES credit_reports(id),

    -- Key Loan Data (at time of submission)
    loan_purpose                VARCHAR(30),
    loan_amount                 DECIMAL(14,2),
    property_value              DECIMAL(14,2),
    ltv                         DECIMAL(6,3),
    cltv                        DECIMAL(6,3),
    dti                         DECIMAL(6,3),
    credit_score                SMALLINT,

    -- Borrower Snapshot
    borrower_count              INTEGER,
    borrower_snapshot           JSONB,                   -- Key borrower data at submission

    -- Timing
    submitted_at                TIMESTAMP WITH TIME ZONE,
    completed_at                TIMESTAMP WITH TIME ZONE,
    processing_time_ms          INTEGER,

    -- DU-Specific Fields
    du_case_file_id             VARCHAR(50),
    du_lender_id                VARCHAR(20),

    -- LPA-Specific Fields
    lpa_key_number              VARCHAR(50),
    lpa_loan_identifier         VARCHAR(50),
    lpa_seller_servicer_number  VARCHAR(20),

    -- Validation
    pre_submission_warnings     JSONB,
    pre_submission_errors       JSONB,

    -- Error Information
    error_code                  VARCHAR(20),
    error_message               TEXT,
    retry_count                 INTEGER DEFAULT 0,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE aus_submissions IS 'Automated Underwriting System submission tracking for DU and LPA';
```

### Table: `aus_results`

AUS results and recommendations.

```sql
CREATE TABLE aus_results (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Key
    aus_submission_id           UUID NOT NULL UNIQUE REFERENCES aus_submissions(id),

    -- Result Identification
    aus_system                  VARCHAR(10) NOT NULL CHECK (aus_system IN ('DU', 'LPA')),
    result_id                   VARCHAR(100),            -- Vendor result identifier

    -- Recommendation
    recommendation              VARCHAR(30) NOT NULL CHECK (recommendation IN (
                                    -- DU Recommendations
                                    'APPROVE_ELIGIBLE',
                                    'APPROVE_INELIGIBLE',
                                    'REFER_ELIGIBLE',
                                    'REFER_INELIGIBLE',
                                    'REFER_WITH_CAUTION',
                                    'OUT_OF_SCOPE',
                                    -- LPA Recommendations
                                    'ACCEPT',
                                    'CAUTION',
                                    'INELIGIBLE',
                                    'UNABLE_TO_DETERMINE',
                                    -- Error states
                                    'ERROR'
                                )),

    -- Risk Assessment
    risk_class                  VARCHAR(30),
    risk_assessment_description TEXT,

    -- Eligibility
    fannie_eligible             BOOLEAN,
    freddie_eligible            BOOLEAN,
    ineligibility_reasons       JSONB,

    -- Loan Parameters (as evaluated by AUS)
    evaluated_ltv               DECIMAL(6,3),
    evaluated_cltv              DECIMAL(6,3),
    evaluated_dti               DECIMAL(6,3),
    evaluated_credit_score      SMALLINT,
    evaluated_reserves_months   DECIMAL(5,2),

    -- Income Analysis
    total_qualifying_income     DECIMAL(14,2),
    income_analysis             JSONB,

    -- Property Assessment
    property_eligibility        VARCHAR(30),
    property_warnings           JSONB,

    -- Documentation Requirements
    documentation_level         VARCHAR(30),             -- FULL, REDUCED, etc.
    documentation_waivers       JSONB,

    -- Collateral Assessment
    collateral_rep_warranty     VARCHAR(30),
    appraisal_waiver_eligible   BOOLEAN DEFAULT FALSE,
    appraisal_waiver_type       VARCHAR(30),

    -- Response Data
    response_xml_encrypted      BYTEA,
    response_checksum           VARCHAR(64),
    parsed_response             JSONB,

    -- DU-Specific Results
    du_refi_plus_eligible       BOOLEAN,
    du_high_ltv_refi_eligible   BOOLEAN,
    du_condo_project_id         VARCHAR(50),

    -- LPA-Specific Results
    lpa_ace_eligible            BOOLEAN,                 -- Automated Collateral Evaluation
    lpa_ace_message             TEXT,
    lpa_asset_rep_warranty      VARCHAR(30),
    lpa_income_rep_warranty     VARCHAR(30),

    -- Finding Counts
    total_findings              INTEGER DEFAULT 0,
    critical_findings           INTEGER DEFAULT 0,
    warning_findings            INTEGER DEFAULT 0,
    info_findings               INTEGER DEFAULT 0,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE aus_results IS 'AUS recommendation results from DU and LPA';
```

### Table: `aus_findings`

Individual findings/conditions from AUS.

```sql
CREATE TABLE aus_findings (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Key
    aus_result_id               UUID NOT NULL REFERENCES aus_results(id) ON DELETE CASCADE,

    -- Finding Identification
    finding_code                VARCHAR(30),
    finding_type                VARCHAR(30) NOT NULL CHECK (finding_type IN (
                                    'CONDITION',
                                    'MESSAGE',
                                    'WARNING',
                                    'INELIGIBILITY',
                                    'DOCUMENTATION',
                                    'INFORMATION'
                                )),

    -- Severity
    severity                    VARCHAR(20) NOT NULL CHECK (severity IN (
                                    'CRITICAL',
                                    'HIGH',
                                    'MEDIUM',
                                    'LOW',
                                    'INFO'
                                )),

    -- Finding Details
    finding_category            VARCHAR(50),             -- Income, Assets, Credit, Property, etc.
    finding_description         TEXT NOT NULL,
    finding_detail              TEXT,

    -- Condition Details (if applicable)
    is_prior_to_doc             BOOLEAN,                 -- Prior to documentation
    is_prior_to_funding         BOOLEAN,                 -- Prior to funding
    is_prior_to_purchase        BOOLEAN,                 -- Prior to purchase

    -- Associated Entity
    associated_borrower_id      UUID,
    associated_entity_type      VARCHAR(30),             -- BORROWER, PROPERTY, LOAN

    -- Resolution Tracking
    is_cleared                  BOOLEAN DEFAULT FALSE,
    cleared_at                  TIMESTAMP WITH TIME ZONE,
    cleared_by                  UUID,
    cleared_notes               TEXT,
    clearing_document_ids       UUID[],

    -- Display Order
    display_order               INTEGER,

    -- Original AUS Data
    aus_finding_id              VARCHAR(100),            -- Original ID from AUS
    raw_finding_data            JSONB,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE aus_findings IS 'Individual findings and conditions from AUS submissions';
```

---

## Tax Transcript Tables

### Table: `tax_transcript_requests`

IRS 4506-C tax transcript requests.

```sql
CREATE TABLE tax_transcript_requests (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    borrower_id                 UUID NOT NULL REFERENCES borrowers(id),

    -- Request Identification
    request_id                  VARCHAR(50) NOT NULL UNIQUE,
    vendor_reference_id         VARCHAR(100),
    irs_tracking_id             VARCHAR(100),

    -- Vendor
    vendor_code                 VARCHAR(30) NOT NULL CHECK (vendor_code IN (
                                    'CORELOGIC',
                                    'DATAVERIFY',
                                    'COMPULINK',
                                    'MASTERLYNK',
                                    'MANUAL'
                                )),

    -- Status
    status                      VARCHAR(30) NOT NULL CHECK (status IN (
                                    'DRAFT',
                                    'PENDING_SIGNATURE',
                                    'SUBMITTED_TO_VENDOR',
                                    'SUBMITTED_TO_IRS',
                                    'IRS_PROCESSING',
                                    'COMPLETED',
                                    'NO_RECORD',
                                    'IRS_REJECTED',
                                    'FAILED',
                                    'CANCELLED'
                                )),

    -- Taxpayer Information
    taxpayer_ssn_encrypted      BYTEA NOT NULL,
    taxpayer_first_name         VARCHAR(100) NOT NULL,
    taxpayer_last_name          VARCHAR(100) NOT NULL,
    taxpayer_current_address    VARCHAR(500),
    taxpayer_filing_address     VARCHAR(500),            -- Address used on tax returns

    -- Spouse Information (if joint return)
    spouse_ssn_encrypted        BYTEA,
    spouse_first_name           VARCHAR(100),
    spouse_last_name            VARCHAR(100),
    is_joint_request            BOOLEAN DEFAULT FALSE,

    -- Transcript Configuration
    transcript_type             VARCHAR(30) NOT NULL CHECK (transcript_type IN (
                                    'RETURN_TRANSCRIPT',
                                    'ACCOUNT_TRANSCRIPT',
                                    'RECORD_OF_ACCOUNT',
                                    'WAGE_INCOME',           -- W-2 verification
                                    'VERIFICATION_NONFILING'
                                )),

    -- Tax Years Requested
    tax_years_requested         INTEGER[] NOT NULL,      -- e.g., {2022, 2023, 2024}

    -- Form 4506-C
    form_4506c_signed           BOOLEAN DEFAULT FALSE,
    form_4506c_signed_at        TIMESTAMP WITH TIME ZONE,
    form_4506c_signature_method VARCHAR(30),
    form_4506c_document_id      UUID,

    -- Timing
    ordered_at                  TIMESTAMP WITH TIME ZONE,
    submitted_to_irs_at         TIMESTAMP WITH TIME ZONE,
    completed_at                TIMESTAMP WITH TIME ZONE,
    expires_at                  DATE,

    -- IRS Response
    irs_response_code           VARCHAR(20),
    irs_response_message        TEXT,

    -- Cost
    cost_amount                 DECIMAL(8,2),

    -- Error Handling
    retry_count                 INTEGER DEFAULT 0,
    last_error_code             VARCHAR(20),
    last_error_message          TEXT,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE tax_transcript_requests IS 'IRS 4506-C tax transcript request tracking';
```

### Table: `tax_transcript_results`

Tax transcript results and analysis.

```sql
CREATE TABLE tax_transcript_results (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Key
    tax_transcript_request_id   UUID NOT NULL REFERENCES tax_transcript_requests(id),

    -- Tax Year (one result row per year requested)
    tax_year                    INTEGER NOT NULL,

    -- Result Status
    result_status               VARCHAR(30) NOT NULL CHECK (result_status IN (
                                    'RECEIVED',
                                    'NO_RECORD_FOUND',
                                    'PARTIAL_DATA',
                                    'IRS_ERROR',
                                    'NOT_YET_PROCESSED'      -- IRS hasn't processed return
                                )),

    -- Transcript Type Received
    transcript_type_received    VARCHAR(30),
    transcript_date             DATE,

    -- Filing Information
    filing_status               VARCHAR(30),             -- Single, MFJ, MFS, HOH, QW
    filing_date                 DATE,
    processing_date             DATE,

    -- Income from Transcript
    wages_salaries_tips         DECIMAL(14,2),
    taxable_interest            DECIMAL(14,2),
    ordinary_dividends          DECIMAL(14,2),
    qualified_dividends         DECIMAL(14,2),
    capital_gain_loss           DECIMAL(14,2),
    ira_distributions           DECIMAL(14,2),
    pensions_annuities          DECIMAL(14,2),
    social_security_benefits    DECIMAL(14,2),
    schedule_c_income           DECIMAL(14,2),
    schedule_e_income           DECIMAL(14,2),
    schedule_f_income           DECIMAL(14,2),
    other_income                DECIMAL(14,2),
    total_income                DECIMAL(14,2),
    adjusted_gross_income       DECIMAL(14,2),
    taxable_income              DECIMAL(14,2),

    -- Self-Employment
    self_employment_tax         DECIMAL(14,2),
    self_employment_income      DECIMAL(14,2),

    -- Deductions
    total_itemized_deductions   DECIMAL(14,2),
    standard_deduction_used     BOOLEAN,

    -- Tax Information
    total_tax                   DECIMAL(14,2),
    total_payments              DECIMAL(14,2),
    refund_amount               DECIMAL(14,2),
    amount_owed                 DECIMAL(14,2),

    -- W-2 Information (if wage transcript)
    w2_employers                JSONB,
    /*
    Example:
    [
        {
            "employer_name": "ABC Company",
            "employer_ein": "12-3456789",
            "wages": 85000.00,
            "federal_withholding": 15000.00,
            "social_security_wages": 85000.00,
            "medicare_wages": 85000.00
        }
    ]
    */

    -- 1099 Information (if applicable)
    form_1099_data              JSONB,

    -- Comparison with Application
    application_income          DECIMAL(14,2),
    income_variance             DECIMAL(14,2),
    income_variance_pct         DECIMAL(5,2),
    income_matches              BOOLEAN,

    -- Red Flags
    has_amended_return          BOOLEAN DEFAULT FALSE,
    has_irs_audit_flag          BOOLEAN DEFAULT FALSE,
    has_balance_due             BOOLEAN DEFAULT FALSE,
    balance_due_amount          DECIMAL(14,2),

    -- Raw Transcript Data
    raw_transcript_encrypted    BYTEA,
    parsed_transcript           JSONB,
    transcript_document_id      UUID,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Unique constraint per request/year
    UNIQUE (tax_transcript_request_id, tax_year)
);

COMMENT ON TABLE tax_transcript_results IS 'Tax transcript results by year with income analysis';
```

---

## Fraud Detection Tables

### Table: `fraud_alerts`

Fraud alerts and risk indicators.

```sql
CREATE TABLE fraud_alerts (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    loan_id                     UUID NOT NULL REFERENCES loans(id),
    borrower_id                 UUID REFERENCES borrowers(id),

    -- Source Reference
    source_type                 VARCHAR(30) NOT NULL CHECK (source_type IN (
                                    'CREDIT_REPORT',
                                    'VOE',
                                    'VOI',
                                    'VOA',
                                    'TAX_TRANSCRIPT',
                                    'AUS',
                                    'IDENTITY_VERIFICATION',
                                    'DOCUMENT_ANALYSIS',
                                    'MANUAL',
                                    'THIRD_PARTY'
                                )),
    source_reference_id         UUID,                    -- ID of source record

    -- Alert Classification
    alert_type                  VARCHAR(50) NOT NULL CHECK (alert_type IN (
                                    -- Identity Alerts
                                    'SSN_FRAUD_ALERT',
                                    'SSN_MISMATCH',
                                    'IDENTITY_THEFT_INDICATOR',
                                    'DECEASED_INDICATOR',
                                    'SYNTHETIC_IDENTITY',

                                    -- Credit Alerts
                                    'CREDIT_FREEZE',
                                    'AUTHORIZED_USER_ABUSE',
                                    'TRADELINE_MANIPULATION',

                                    -- Address Alerts
                                    'ADDRESS_DISCREPANCY',
                                    'MAIL_DROP_ADDRESS',
                                    'VACANT_ADDRESS',
                                    'COMMERCIAL_ADDRESS',

                                    -- Income/Employment Alerts
                                    'INCOME_DISCREPANCY',
                                    'EMPLOYER_VERIFICATION_FAILED',
                                    'EMPLOYER_NOT_FOUND',
                                    'PAYSTUB_MANIPULATION',

                                    -- Asset Alerts
                                    'ASSET_DISCREPANCY',
                                    'UNDISCLOSED_DEPOSITS',
                                    'FUNDS_MANIPULATION',
                                    'NSF_PATTERN',

                                    -- Property Alerts
                                    'OCCUPANCY_MISREP',
                                    'PROPERTY_FLIP',
                                    'STRAW_BUYER',

                                    -- Other
                                    'UNDISCLOSED_DEBT',
                                    'MULTIPLE_APPLICATIONS',
                                    'DOCUMENT_FRAUD',
                                    'OTHER'
                                )),

    -- Severity
    severity                    VARCHAR(20) NOT NULL CHECK (severity IN (
                                    'CRITICAL',      -- Immediate review required
                                    'HIGH',          -- Significant concern
                                    'MEDIUM',        -- Needs investigation
                                    'LOW',           -- Minor concern
                                    'INFO'           -- Informational only
                                )),

    -- Alert Details
    alert_code                  VARCHAR(30),
    alert_title                 VARCHAR(200) NOT NULL,
    alert_description           TEXT NOT NULL,
    alert_detail                JSONB,

    -- Detected Values
    expected_value              TEXT,
    actual_value                TEXT,
    variance_description        TEXT,

    -- Status
    status                      VARCHAR(30) NOT NULL CHECK (status IN (
                                    'NEW',
                                    'UNDER_REVIEW',
                                    'ESCALATED',
                                    'CLEARED',
                                    'CONFIRMED_FRAUD',
                                    'FALSE_POSITIVE',
                                    'DISMISSED'
                                )) DEFAULT 'NEW',

    -- Resolution
    resolution_notes            TEXT,
    resolution_document_ids     UUID[],
    resolved_at                 TIMESTAMP WITH TIME ZONE,
    resolved_by                 UUID,

    -- Escalation
    escalated_at                TIMESTAMP WITH TIME ZONE,
    escalated_to                UUID,
    escalation_reason           TEXT,

    -- Regulatory Reporting
    sar_required                BOOLEAN DEFAULT FALSE,   -- Suspicious Activity Report
    sar_filed                   BOOLEAN DEFAULT FALSE,
    sar_filed_date              DATE,
    sar_reference               VARCHAR(100),

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1
);

COMMENT ON TABLE fraud_alerts IS 'Fraud alerts and risk indicators from various verification sources';
```

---

## Audit and Compliance Tables

### Table: `credit_access_log`

Comprehensive audit log for all credit data access (FCRA compliance).

```sql
CREATE TABLE credit_access_log (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Access Details
    access_timestamp            TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    access_type                 VARCHAR(30) NOT NULL CHECK (access_type IN (
                                    'VIEW',
                                    'DOWNLOAD',
                                    'PRINT',
                                    'EXPORT',
                                    'API_ACCESS',
                                    'SYSTEM_PROCESS'
                                )),

    -- User Information
    user_id                     UUID NOT NULL,
    user_email                  VARCHAR(200),
    user_name                   VARCHAR(200),
    user_role                   VARCHAR(100),
    user_ip_address             INET,
    user_device_info            JSONB,

    -- Session Information
    session_id                  VARCHAR(100),

    -- Record Accessed
    entity_type                 VARCHAR(50) NOT NULL,    -- credit_reports, tradelines, etc.
    entity_id                   UUID NOT NULL,
    loan_id                     UUID,
    borrower_id                 UUID,

    -- Access Context
    access_reason               VARCHAR(200),
    permissible_purpose_code    VARCHAR(10),

    -- Data Classification
    pii_accessed                BOOLEAN DEFAULT FALSE,
    ssn_accessed                BOOLEAN DEFAULT FALSE,
    credit_score_accessed       BOOLEAN DEFAULT FALSE,
    raw_report_accessed         BOOLEAN DEFAULT FALSE,

    -- Masking Applied
    data_masked                 BOOLEAN DEFAULT TRUE,
    fields_unmasked             TEXT[],

    -- Request Details
    request_path                VARCHAR(500),
    request_method              VARCHAR(10),
    response_status_code        INTEGER,

    -- This table is append-only, no updates
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

-- This table is partitioned by month for performance and retention management
COMMENT ON TABLE credit_access_log IS 'FCRA-compliant audit log of all credit data access';
```

### Table: `permissible_purpose_log`

Documents permissible purpose for each credit pull (FCRA requirement).

```sql
CREATE TABLE permissible_purpose_log (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Associated Records
    credit_report_id            UUID NOT NULL REFERENCES credit_reports(id),
    loan_id                     UUID NOT NULL,
    borrower_id                 UUID NOT NULL,

    -- Permissible Purpose
    purpose_code                VARCHAR(10) NOT NULL,
    purpose_description         VARCHAR(500) NOT NULL,
    /*
    Common permissible purpose codes:
    - PP01: Written instruction of consumer
    - PP02: Credit transaction
    - PP03: Review/collection of account
    - PP04: Employment purposes
    - PP05: Insurance underwriting
    - PP06: Government financial responsibility
    - PP07: Legitimate business need
    */

    -- Consumer Authorization
    authorization_method        VARCHAR(30) NOT NULL CHECK (authorization_method IN (
                                    'ELECTRONIC_SIGNATURE',
                                    'WET_SIGNATURE',
                                    'VERBAL_RECORDED',
                                    'WRITTEN_CONSENT'
                                )),
    authorization_timestamp     TIMESTAMP WITH TIME ZONE NOT NULL,
    authorization_document_id   UUID,

    -- Requestor Information
    requestor_user_id           UUID NOT NULL,
    requestor_name              VARCHAR(200),
    requestor_company           VARCHAR(200),
    requestor_license           VARCHAR(100),

    -- Certification
    certified_by_user_id        UUID NOT NULL,
    certified_at                TIMESTAMP WITH TIME ZONE NOT NULL,
    certification_text          TEXT NOT NULL,

    -- Immutable record
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

COMMENT ON TABLE permissible_purpose_log IS 'FCRA permissible purpose documentation for credit pulls';
```

---

## Indexes and Performance

### Credit Report Indexes

```sql
-- Primary lookup indexes
CREATE INDEX idx_credit_reports_loan_id ON credit_reports(loan_id);
CREATE INDEX idx_credit_reports_borrower_id ON credit_reports(borrower_id);
CREATE INDEX idx_credit_reports_request_id ON credit_reports(request_id);
CREATE INDEX idx_credit_reports_status ON credit_reports(status) WHERE status NOT IN ('ARCHIVED', 'EXPIRED');
CREATE INDEX idx_credit_reports_ssn_hash ON credit_reports(borrower_ssn_hash);

-- Date-based indexes for expiration management
CREATE INDEX idx_credit_reports_expiration ON credit_reports(report_expiration_date)
    WHERE status = 'PARSED';
CREATE INDEX idx_credit_reports_report_date ON credit_reports(report_date DESC);

-- Composite index for common query pattern
CREATE INDEX idx_credit_reports_loan_status ON credit_reports(loan_id, status, report_date DESC);

-- Tradeline indexes
CREATE INDEX idx_tradelines_credit_report ON credit_report_tradelines(credit_report_id);
CREATE INDEX idx_tradelines_derogatory ON credit_report_tradelines(credit_report_id)
    WHERE is_derogatory = TRUE;
CREATE INDEX idx_tradelines_dti ON credit_report_tradelines(credit_report_id)
    WHERE include_in_dti = TRUE;
CREATE INDEX idx_tradelines_hash ON credit_report_tradelines(tradeline_hash);

-- Inquiry indexes
CREATE INDEX idx_inquiries_credit_report ON credit_report_inquiries(credit_report_id);
CREATE INDEX idx_inquiries_date ON credit_report_inquiries(credit_report_id, inquiry_date DESC);

-- Public record indexes
CREATE INDEX idx_public_records_credit_report ON credit_report_public_records(credit_report_id);
CREATE INDEX idx_public_records_type ON credit_report_public_records(credit_report_id, record_type);

-- Score indexes
CREATE INDEX idx_scores_credit_report ON credit_scores(credit_report_id);
CREATE INDEX idx_scores_representative ON credit_scores(credit_report_id)
    WHERE is_representative = TRUE;
```

### Verification Indexes

```sql
-- VOE indexes
CREATE INDEX idx_voe_requests_loan_id ON voe_requests(loan_id);
CREATE INDEX idx_voe_requests_borrower_id ON voe_requests(borrower_id);
CREATE INDEX idx_voe_requests_status ON voe_requests(status)
    WHERE status NOT IN ('COMPLETED', 'CANCELLED', 'FAILED');
CREATE INDEX idx_voe_results_request ON voe_results(voe_request_id);

-- VOI indexes
CREATE INDEX idx_voi_requests_loan_id ON voi_requests(loan_id);
CREATE INDEX idx_voi_requests_borrower_id ON voi_requests(borrower_id);
CREATE INDEX idx_voi_requests_status ON voi_requests(status)
    WHERE status NOT IN ('COMPLETED', 'CANCELLED', 'FAILED');
CREATE INDEX idx_voi_results_request ON voi_results(voi_request_id);

-- VOA indexes
CREATE INDEX idx_voa_requests_loan_id ON voa_requests(loan_id);
CREATE INDEX idx_voa_requests_borrower_id ON voa_requests(borrower_id);
CREATE INDEX idx_voa_requests_status ON voa_requests(status)
    WHERE status NOT IN ('COMPLETED', 'CANCELLED', 'FAILED', 'EXPIRED');
CREATE INDEX idx_voa_results_request ON voa_results(voa_request_id);
```

### AUS Indexes

```sql
-- Submission indexes
CREATE INDEX idx_aus_submissions_loan_id ON aus_submissions(loan_id);
CREATE INDEX idx_aus_submissions_status ON aus_submissions(status)
    WHERE status NOT IN ('COMPLETED', 'ERROR', 'CANCELLED');
CREATE INDEX idx_aus_submissions_system ON aus_submissions(aus_system, status);

-- Result indexes
CREATE INDEX idx_aus_results_submission ON aus_results(aus_submission_id);
CREATE INDEX idx_aus_results_recommendation ON aus_results(recommendation);

-- Finding indexes
CREATE INDEX idx_aus_findings_result ON aus_findings(aus_result_id);
CREATE INDEX idx_aus_findings_uncleared ON aus_findings(aus_result_id)
    WHERE is_cleared = FALSE;
CREATE INDEX idx_aus_findings_severity ON aus_findings(aus_result_id, severity);
```

### Tax Transcript Indexes

```sql
CREATE INDEX idx_tax_requests_loan_id ON tax_transcript_requests(loan_id);
CREATE INDEX idx_tax_requests_borrower_id ON tax_transcript_requests(borrower_id);
CREATE INDEX idx_tax_requests_status ON tax_transcript_requests(status)
    WHERE status NOT IN ('COMPLETED', 'NO_RECORD', 'CANCELLED');
CREATE INDEX idx_tax_results_request ON tax_transcript_results(tax_transcript_request_id);
CREATE INDEX idx_tax_results_year ON tax_transcript_results(tax_transcript_request_id, tax_year);
```

### Fraud and Audit Indexes

```sql
-- Fraud alert indexes
CREATE INDEX idx_fraud_alerts_loan_id ON fraud_alerts(loan_id);
CREATE INDEX idx_fraud_alerts_borrower_id ON fraud_alerts(borrower_id);
CREATE INDEX idx_fraud_alerts_status ON fraud_alerts(status)
    WHERE status IN ('NEW', 'UNDER_REVIEW', 'ESCALATED');
CREATE INDEX idx_fraud_alerts_severity ON fraud_alerts(severity, status);
CREATE INDEX idx_fraud_alerts_sar ON fraud_alerts(sar_required)
    WHERE sar_required = TRUE AND sar_filed = FALSE;

-- Audit log indexes (optimized for compliance queries)
CREATE INDEX idx_credit_access_log_timestamp ON credit_access_log(access_timestamp DESC);
CREATE INDEX idx_credit_access_log_user ON credit_access_log(user_id, access_timestamp DESC);
CREATE INDEX idx_credit_access_log_entity ON credit_access_log(entity_type, entity_id);
CREATE INDEX idx_credit_access_log_loan ON credit_access_log(loan_id) WHERE loan_id IS NOT NULL;
CREATE INDEX idx_credit_access_log_borrower ON credit_access_log(borrower_id) WHERE borrower_id IS NOT NULL;
CREATE INDEX idx_credit_access_log_ssn_access ON credit_access_log(access_timestamp DESC)
    WHERE ssn_accessed = TRUE;

-- Permissible purpose indexes
CREATE INDEX idx_permissible_purpose_credit_report ON permissible_purpose_log(credit_report_id);
CREATE INDEX idx_permissible_purpose_loan ON permissible_purpose_log(loan_id);
```

---

## Data Retention and Archival

### Retention Policies

| Table | Active Retention | Archive Retention | Purge Policy |
|-------|------------------|-------------------|--------------|
| `credit_reports` | Loan life + 7 years | 10 years | Anonymize after 10 years |
| `credit_report_tradelines` | Same as parent | Same as parent | Cascade with parent |
| `credit_scores` | Same as parent | Same as parent | Cascade with parent |
| `voe_requests/results` | Loan life + 3 years | 7 years | Purge after 7 years |
| `voi_requests/results` | Loan life + 3 years | 7 years | Purge after 7 years |
| `voa_requests/results` | Loan life + 3 years | 7 years | Purge after 7 years |
| `aus_submissions/results` | Loan life + 7 years | 10 years | Purge after 10 years |
| `tax_transcript_requests` | Loan life + 7 years | 10 years | Purge after 10 years |
| `fraud_alerts` | Loan life + 10 years | Permanent | Never purge |
| `credit_access_log` | 3 years online | 7 years cold | Anonymize after 7 years |
| `permissible_purpose_log` | Loan life + 7 years | Permanent | Never purge |

### Archival Strategy

```sql
-- Example archive table structure
CREATE TABLE credit_reports_archive (
    LIKE credit_reports INCLUDING ALL,
    archived_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    archived_by UUID NOT NULL,
    archive_reason VARCHAR(100)
);

-- Partitioning for access logs (by month)
CREATE TABLE credit_access_log_y2024m01 PARTITION OF credit_access_log
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
```

---

## Encryption Key Management

### Key Hierarchy

```
┌─────────────────────────────────────────────────────────┐
│                    Master Key (HSM)                      │
│               Never leaves hardware module               │
└─────────────────────────┬───────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  Tenant Key 1   │ │  Tenant Key 2   │ │  Tenant Key N   │
│ (Per-tenant)    │ │ (Per-tenant)    │ │ (Per-tenant)    │
└────────┬────────┘ └────────┬────────┘ └────────┬────────┘
         │                   │                   │
    ┌────┴────┐         ┌────┴────┐         ┌────┴────┐
    ▼         ▼         ▼         ▼         ▼         ▼
┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐
│ DEK 1 │ │ DEK 2 │ │ DEK 1 │ │ DEK 2 │ │ DEK 1 │ │ DEK 2 │
│(SSN)  │ │(Report)│ │(SSN)  │ │(Report)│ │(SSN)  │ │(Report)│
└───────┘ └───────┘ └───────┘ └───────┘ └───────┘ └───────┘
```

### Encrypted Fields Summary

| Table | Field | Algorithm | Key Type |
|-------|-------|-----------|----------|
| `credit_reports` | `borrower_ssn_encrypted` | AES-256-GCM | SSN DEK |
| `credit_reports` | `borrower_dob_encrypted` | AES-256-GCM | PII DEK |
| `credit_reports` | `raw_xml_encrypted` | AES-256-GCM | Report DEK |
| `credit_report_tradelines` | `account_number_encrypted` | AES-256-GCM | PII DEK |
| `voe_requests` | `employee_ssn_encrypted` | AES-256-GCM | SSN DEK |
| `voa_requests` | `plaid_access_token_encrypted` | AES-256-GCM | Token DEK |
| `tax_transcript_requests` | `taxpayer_ssn_encrypted` | AES-256-GCM | SSN DEK |
| `tax_transcript_results` | `raw_transcript_encrypted` | AES-256-GCM | Report DEK |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | Senior Architect | Initial specification |
