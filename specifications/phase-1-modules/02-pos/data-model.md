# Module 02: Loan Application & Point of Sale (POS) - Data Model

## Overview

This document defines the complete data model for the Loan Application and Point of Sale module, supporting the full URLA 2020 (Uniform Residential Loan Application) data capture aligned with MISMO 3.4 standards.

---

## 1. Core Application Tables

### 1.1 loan_applications

Primary table for draft and in-progress loan applications.

```sql
CREATE TABLE loan_applications (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Application Identifiers
    application_number          VARCHAR(20) NOT NULL UNIQUE,
    external_reference_id       VARCHAR(50),

    -- Application Status & Type
    status                      VARCHAR(30) NOT NULL DEFAULT 'draft',
    application_type            VARCHAR(20) NOT NULL,
    loan_purpose                VARCHAR(30) NOT NULL,

    -- Channel & Source
    channel                     VARCHAR(20) NOT NULL,
    source                      VARCHAR(50),
    referral_source             VARCHAR(100),
    campaign_id                 VARCHAR(50),

    -- Loan Officer Assignment
    loan_officer_id             UUID,
    loan_officer_assistant_id   UUID,
    branch_id                   UUID,

    -- Property Information (Basic)
    property_street_address     VARCHAR(255),
    property_unit_number        VARCHAR(20),
    property_city               VARCHAR(100),
    property_state              CHAR(2),
    property_zip_code           VARCHAR(10),
    property_county             VARCHAR(100),
    property_type               VARCHAR(30),
    property_use                VARCHAR(30),
    number_of_units             SMALLINT,

    -- Loan Terms (Requested)
    requested_loan_amount       DECIMAL(15,2),
    estimated_property_value    DECIMAL(15,2),
    purchase_price              DECIMAL(15,2),
    down_payment_amount         DECIMAL(15,2),
    down_payment_percent        DECIMAL(5,3),
    requested_loan_term_months  INTEGER,
    requested_interest_rate     DECIMAL(6,4),
    requested_loan_program      VARCHAR(50),

    -- Non-QM Specific
    is_non_qm                   BOOLEAN DEFAULT FALSE,
    non_qm_program_type         VARCHAR(30),

    -- Pre-Qualification Results
    prequalification_status     VARCHAR(20),
    prequalification_amount     DECIMAL(15,2),
    prequalification_date       TIMESTAMP WITH TIME ZONE,
    prequalification_expires    TIMESTAMP WITH TIME ZONE,

    -- E-Consent
    econsent_provided           BOOLEAN DEFAULT FALSE,
    econsent_timestamp          TIMESTAMP WITH TIME ZONE,
    econsent_ip_address         INET,
    econsent_user_agent         TEXT,

    -- Credit Authorization
    credit_auth_provided        BOOLEAN DEFAULT FALSE,
    credit_auth_timestamp       TIMESTAMP WITH TIME ZONE,
    credit_auth_ip_address      INET,

    -- Application Progress
    current_section             VARCHAR(50),
    completion_percentage       SMALLINT DEFAULT 0,
    last_activity_at            TIMESTAMP WITH TIME ZONE,

    -- Submission
    submitted_at                TIMESTAMP WITH TIME ZONE,
    submitted_by_user_id        UUID,
    submitted_ip_address        INET,

    -- Conversion to Loan
    converted_to_loan_id        UUID,
    converted_at                TIMESTAMP WITH TIME ZONE,

    -- Abandonment Tracking
    abandoned_at                TIMESTAMP WITH TIME ZONE,
    abandonment_reason          VARCHAR(100),
    recovery_attempts           SMALLINT DEFAULT 0,
    last_recovery_attempt_at    TIMESTAMP WITH TIME ZONE,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_status CHECK (status IN (
        'draft', 'in_progress', 'pending_documents', 'pending_consent',
        'pre_qualified', 'submitted', 'converted', 'abandoned', 'expired'
    )),
    CONSTRAINT chk_application_type CHECK (application_type IN (
        'individual', 'joint', 'co_borrower'
    )),
    CONSTRAINT chk_loan_purpose CHECK (loan_purpose IN (
        'purchase', 'refinance_rate_term', 'refinance_cash_out',
        'construction', 'construction_permanent', 'other'
    )),
    CONSTRAINT chk_channel CHECK (channel IN (
        'retail', 'wholesale', 'correspondent', 'consumer_direct', 'broker'
    )),
    CONSTRAINT chk_property_type CHECK (property_type IS NULL OR property_type IN (
        'single_family', 'condo', 'townhouse', 'coop', 'pud',
        'manufactured_home', 'multi_family_2_4', 'multi_family_5_plus'
    )),
    CONSTRAINT chk_property_use CHECK (property_use IS NULL OR property_use IN (
        'primary_residence', 'secondary_residence', 'investment'
    )),
    CONSTRAINT chk_non_qm_program CHECK (non_qm_program_type IS NULL OR non_qm_program_type IN (
        'bank_statement', 'dscr', 'asset_depletion', 'foreign_national',
        'itin', 'interest_only', 'jumbo_non_qm'
    ))
);

-- Indexes
CREATE INDEX idx_loan_applications_status ON loan_applications(status);
CREATE INDEX idx_loan_applications_app_number ON loan_applications(application_number);
CREATE INDEX idx_loan_applications_loan_officer ON loan_applications(loan_officer_id);
CREATE INDEX idx_loan_applications_branch ON loan_applications(branch_id);
CREATE INDEX idx_loan_applications_created_at ON loan_applications(created_at);
CREATE INDEX idx_loan_applications_submitted_at ON loan_applications(submitted_at);
CREATE INDEX idx_loan_applications_last_activity ON loan_applications(last_activity_at);
CREATE INDEX idx_loan_applications_property_state ON loan_applications(property_state);
CREATE INDEX idx_loan_applications_channel ON loan_applications(channel);
CREATE INDEX idx_loan_applications_abandoned ON loan_applications(abandoned_at) WHERE abandoned_at IS NOT NULL;

-- Trigger for updated_at
CREATE TRIGGER trg_loan_applications_updated_at
    BEFORE UPDATE ON loan_applications
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 1.2 application_sections

Tracks completion status of each URLA section.

```sql
CREATE TABLE application_sections (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    application_id              UUID NOT NULL REFERENCES loan_applications(id) ON DELETE CASCADE,
    borrower_id                 UUID REFERENCES application_borrowers(id) ON DELETE CASCADE,

    -- Section Information
    section_code                VARCHAR(30) NOT NULL,
    section_name                VARCHAR(100) NOT NULL,
    section_order               SMALLINT NOT NULL,

    -- Completion Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'not_started',
    completion_percentage       SMALLINT DEFAULT 0,
    is_required                 BOOLEAN DEFAULT TRUE,
    is_applicable               BOOLEAN DEFAULT TRUE,

    -- Validation
    validation_status           VARCHAR(20) DEFAULT 'pending',
    validation_errors           JSONB,
    validation_warnings         JSONB,
    last_validated_at           TIMESTAMP WITH TIME ZONE,

    -- Timestamps
    started_at                  TIMESTAMP WITH TIME ZONE,
    completed_at                TIMESTAMP WITH TIME ZONE,
    last_modified_at            TIMESTAMP WITH TIME ZONE,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT uq_app_section UNIQUE (application_id, borrower_id, section_code),
    CONSTRAINT chk_section_code CHECK (section_code IN (
        'borrower_info', 'additional_borrower', 'property_loan',
        'employment_income', 'assets_liabilities', 'real_estate_owned',
        'declarations', 'demographic', 'loan_originator', 'review_submit'
    )),
    CONSTRAINT chk_section_status CHECK (status IN (
        'not_started', 'in_progress', 'completed', 'needs_review', 'locked'
    )),
    CONSTRAINT chk_validation_status CHECK (validation_status IN (
        'pending', 'valid', 'invalid', 'warnings'
    ))
);

-- Indexes
CREATE INDEX idx_application_sections_app ON application_sections(application_id);
CREATE INDEX idx_application_sections_borrower ON application_sections(borrower_id);
CREATE INDEX idx_application_sections_status ON application_sections(status);
```

---

## 2. Borrower Tables

### 2.1 application_borrowers

Primary borrower information aligned with URLA Section 1.

```sql
CREATE TABLE application_borrowers (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    application_id              UUID NOT NULL REFERENCES loan_applications(id) ON DELETE CASCADE,

    -- Borrower Role
    borrower_type               VARCHAR(20) NOT NULL DEFAULT 'primary',
    borrower_sequence           SMALLINT NOT NULL DEFAULT 1,
    relationship_to_primary     VARCHAR(30),

    -- Section 1a: Personal Information
    first_name                  VARCHAR(50) NOT NULL,
    middle_name                 VARCHAR(50),
    last_name                   VARCHAR(50) NOT NULL,
    suffix                      VARCHAR(10),

    -- Alternate Names
    alternate_names             JSONB,

    -- Contact Information
    email                       VARCHAR(255),
    email_verified              BOOLEAN DEFAULT FALSE,
    email_verified_at           TIMESTAMP WITH TIME ZONE,
    home_phone                  VARCHAR(20),
    cell_phone                  VARCHAR(20),
    work_phone                  VARCHAR(20),
    work_phone_extension        VARCHAR(10),
    preferred_contact_method    VARCHAR(20),

    -- Identification (ENCRYPTED)
    ssn_encrypted               BYTEA,
    ssn_last_four               CHAR(4),
    ssn_token                   VARCHAR(100),
    date_of_birth               DATE,

    -- Citizenship Status
    citizenship_status          VARCHAR(30) NOT NULL,
    country_of_citizenship      CHAR(2),
    visa_type                   VARCHAR(20),
    visa_expiration_date        DATE,

    -- ITIN (for Non-QM)
    itin_encrypted              BYTEA,
    itin_last_four              CHAR(4),

    -- Marital Status
    marital_status              VARCHAR(20),
    number_of_dependents        SMALLINT DEFAULT 0,
    dependents_ages             VARCHAR(100),

    -- Military Service (Section 1f)
    is_active_duty              BOOLEAN DEFAULT FALSE,
    is_veteran                  BOOLEAN DEFAULT FALSE,
    is_reserves_national_guard  BOOLEAN DEFAULT FALSE,
    is_surviving_spouse         BOOLEAN DEFAULT FALSE,
    military_service_expiration DATE,

    -- Language Preference
    preferred_language          VARCHAR(20) DEFAULT 'english',
    needs_language_assistance   BOOLEAN DEFAULT FALSE,

    -- Credit Information
    credit_score                SMALLINT,
    credit_score_source         VARCHAR(20),
    credit_score_date           DATE,
    credit_ref_number           VARCHAR(50),

    -- First-Time Homebuyer
    is_first_time_homebuyer     BOOLEAN,

    -- Homeownership Education
    completed_homebuyer_education BOOLEAN DEFAULT FALSE,
    homebuyer_education_provider VARCHAR(100),
    homebuyer_education_date    DATE,
    housing_counseling_completed BOOLEAN DEFAULT FALSE,
    housing_counseling_agency   VARCHAR(100),

    -- Self-Employment Flag
    is_self_employed            BOOLEAN DEFAULT FALSE,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_app_borrower_sequence UNIQUE (application_id, borrower_sequence),
    CONSTRAINT chk_borrower_type CHECK (borrower_type IN (
        'primary', 'co_borrower', 'co_signer', 'guarantor'
    )),
    CONSTRAINT chk_relationship CHECK (relationship_to_primary IS NULL OR relationship_to_primary IN (
        'spouse', 'domestic_partner', 'relative', 'non_relative'
    )),
    CONSTRAINT chk_citizenship CHECK (citizenship_status IN (
        'us_citizen', 'permanent_resident', 'non_permanent_resident', 'foreign_national'
    )),
    CONSTRAINT chk_marital_status CHECK (marital_status IS NULL OR marital_status IN (
        'married', 'separated', 'unmarried'
    )),
    CONSTRAINT chk_preferred_contact CHECK (preferred_contact_method IS NULL OR preferred_contact_method IN (
        'email', 'home_phone', 'cell_phone', 'work_phone', 'mail'
    ))
);

-- Indexes
CREATE INDEX idx_app_borrowers_application ON application_borrowers(application_id);
CREATE INDEX idx_app_borrowers_ssn_last_four ON application_borrowers(ssn_last_four);
CREATE INDEX idx_app_borrowers_email ON application_borrowers(email);
CREATE INDEX idx_app_borrowers_type ON application_borrowers(borrower_type);

-- Trigger for updated_at
CREATE TRIGGER trg_app_borrowers_updated_at
    BEFORE UPDATE ON application_borrowers
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 2.2 borrower_addresses

Current, previous, and mailing addresses (URLA Section 1b).

```sql
CREATE TABLE borrower_addresses (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    borrower_id                 UUID NOT NULL REFERENCES application_borrowers(id) ON DELETE CASCADE,

    -- Address Type
    address_type                VARCHAR(20) NOT NULL,
    is_mailing_address          BOOLEAN DEFAULT FALSE,
    address_sequence            SMALLINT NOT NULL DEFAULT 1,

    -- Address Fields
    street_address              VARCHAR(255) NOT NULL,
    unit_type                   VARCHAR(20),
    unit_number                 VARCHAR(20),
    city                        VARCHAR(100) NOT NULL,
    state                       CHAR(2) NOT NULL,
    zip_code                    VARCHAR(10) NOT NULL,
    country                     CHAR(2) DEFAULT 'US',
    county                      VARCHAR(100),

    -- Duration at Address
    residence_start_date        DATE,
    residence_end_date          DATE,
    years_at_address            SMALLINT,
    months_at_address           SMALLINT,

    -- Housing Information
    housing_type                VARCHAR(20),
    monthly_rent                DECIMAL(12,2),
    landlord_name               VARCHAR(100),
    landlord_phone              VARCHAR(20),

    -- Verification
    is_verified                 BOOLEAN DEFAULT FALSE,
    verification_method         VARCHAR(30),
    verified_at                 TIMESTAMP WITH TIME ZONE,
    verification_reference      VARCHAR(100),

    -- Standardized Address (from verification)
    standardized_street         VARCHAR(255),
    standardized_city           VARCHAR(100),
    standardized_state          CHAR(2),
    standardized_zip            VARCHAR(10),
    standardized_zip_plus_four  VARCHAR(4),

    -- Geocoding
    latitude                    DECIMAL(10,7),
    longitude                   DECIMAL(10,7),
    census_tract                VARCHAR(20),
    msa_code                    VARCHAR(10),

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_address_type CHECK (address_type IN (
        'current', 'previous', 'mailing', 'property'
    )),
    CONSTRAINT chk_unit_type CHECK (unit_type IS NULL OR unit_type IN (
        'apt', 'suite', 'unit', 'floor', 'room', 'building', 'lot', 'space'
    )),
    CONSTRAINT chk_housing_type CHECK (housing_type IS NULL OR housing_type IN (
        'own', 'rent', 'living_rent_free'
    ))
);

-- Indexes
CREATE INDEX idx_borrower_addresses_borrower ON borrower_addresses(borrower_id);
CREATE INDEX idx_borrower_addresses_type ON borrower_addresses(address_type);
CREATE INDEX idx_borrower_addresses_state ON borrower_addresses(state);
CREATE INDEX idx_borrower_addresses_zip ON borrower_addresses(zip_code);
```

---

## 3. Employment & Income Tables

### 3.1 borrower_employment_history

Employment records (URLA Section 1c/1d).

```sql
CREATE TABLE borrower_employment_history (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    borrower_id                 UUID NOT NULL REFERENCES application_borrowers(id) ON DELETE CASCADE,

    -- Employment Classification
    employment_type             VARCHAR(30) NOT NULL,
    employment_status           VARCHAR(20) NOT NULL,
    is_current                  BOOLEAN DEFAULT FALSE,
    is_primary                  BOOLEAN DEFAULT FALSE,
    employment_sequence         SMALLINT NOT NULL DEFAULT 1,

    -- Employer Information
    employer_name               VARCHAR(200) NOT NULL,
    employer_street_address     VARCHAR(255),
    employer_unit_number        VARCHAR(20),
    employer_city               VARCHAR(100),
    employer_state              CHAR(2),
    employer_zip_code           VARCHAR(10),
    employer_country            CHAR(2) DEFAULT 'US',
    employer_phone              VARCHAR(20),
    employer_fein               VARCHAR(20),

    -- Position Details
    position_title              VARCHAR(100),
    employment_start_date       DATE NOT NULL,
    employment_end_date         DATE,
    years_in_profession         SMALLINT,
    months_in_profession        SMALLINT,
    years_on_job                SMALLINT,
    months_on_job               SMALLINT,

    -- Self-Employment Details
    is_self_employed            BOOLEAN DEFAULT FALSE,
    self_employment_type        VARCHAR(30),
    business_name               VARCHAR(200),
    business_phone              VARCHAR(20),
    business_start_date         DATE,
    ownership_percentage        DECIMAL(5,2),
    business_structure          VARCHAR(30),

    -- Verification
    employer_verified           BOOLEAN DEFAULT FALSE,
    verification_date           TIMESTAMP WITH TIME ZONE,
    verification_method         VARCHAR(30),
    verification_contact        VARCHAR(100),
    verification_reference      VARCHAR(100),

    -- For Non-QM Bank Statement
    bank_statement_months       SMALLINT,
    average_monthly_deposits    DECIMAL(15,2),
    expense_factor              DECIMAL(5,2),
    calculated_monthly_income   DECIMAL(15,2),

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_employment_type CHECK (employment_type IN (
        'employed', 'self_employed', 'military', 'retired', 'seasonal', 'contract'
    )),
    CONSTRAINT chk_employment_status CHECK (employment_status IN (
        'current', 'previous', 'secondary', 'seasonal', 'part_time'
    )),
    CONSTRAINT chk_self_employment_type CHECK (self_employment_type IS NULL OR self_employment_type IN (
        'sole_proprietor', 'partnership', 'corporation', 's_corporation', 'llc', 'independent_contractor'
    )),
    CONSTRAINT chk_business_structure CHECK (business_structure IS NULL OR business_structure IN (
        'sole_proprietorship', 'partnership', 'corporation', 's_corp', 'llc', 'llp', 'non_profit'
    ))
);

-- Indexes
CREATE INDEX idx_borrower_employment_borrower ON borrower_employment_history(borrower_id);
CREATE INDEX idx_borrower_employment_current ON borrower_employment_history(is_current);
CREATE INDEX idx_borrower_employment_employer ON borrower_employment_history(employer_name);
CREATE INDEX idx_borrower_employment_type ON borrower_employment_history(employment_type);
```

### 3.2 borrower_income_sources

All income sources (URLA Section 1c - Gross Monthly Income).

```sql
CREATE TABLE borrower_income_sources (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    borrower_id                 UUID NOT NULL REFERENCES application_borrowers(id) ON DELETE CASCADE,
    employment_id               UUID REFERENCES borrower_employment_history(id) ON DELETE SET NULL,

    -- Income Classification
    income_type                 VARCHAR(40) NOT NULL,
    income_category             VARCHAR(30) NOT NULL,
    income_source_name          VARCHAR(100),
    is_primary                  BOOLEAN DEFAULT FALSE,

    -- Income Amounts
    monthly_amount              DECIMAL(15,2) NOT NULL,
    annual_amount               DECIMAL(15,2),
    hourly_rate                 DECIMAL(10,2),
    hours_per_week              DECIMAL(5,2),
    pay_frequency               VARCHAR(20),

    -- Income Duration
    income_start_date           DATE,
    income_end_date             DATE,
    is_recurring                BOOLEAN DEFAULT TRUE,
    expected_continuance_months SMALLINT,

    -- Seasonality
    is_seasonal                 BOOLEAN DEFAULT FALSE,
    seasonal_months_per_year    SMALLINT,

    -- Documentation
    documentation_type          VARCHAR(50),
    documentation_status        VARCHAR(20) DEFAULT 'pending',

    -- For Self-Employment Income
    is_self_employment_income   BOOLEAN DEFAULT FALSE,
    business_income_type        VARCHAR(30),
    ytd_gross_income            DECIMAL(15,2),
    prior_year_income           DECIMAL(15,2),
    two_years_prior_income      DECIMAL(15,2),

    -- For Non-QM Bank Statement Income
    bank_statement_period       VARCHAR(20),
    total_deposits              DECIMAL(15,2),
    expense_ratio               DECIMAL(5,2),
    net_monthly_income          DECIMAL(15,2),

    -- For Rental Income (REO)
    property_id                 UUID,
    gross_rental_income         DECIMAL(12,2),
    vacancy_factor              DECIMAL(5,2),
    net_rental_income           DECIMAL(12,2),

    -- Verification
    is_verified                 BOOLEAN DEFAULT FALSE,
    verification_method         VARCHAR(30),
    verified_at                 TIMESTAMP WITH TIME ZONE,
    verified_amount             DECIMAL(15,2),
    verification_reference      VARCHAR(100),

    -- Qualifying Flags
    is_qualifying_income        BOOLEAN DEFAULT TRUE,
    qualifying_monthly_amount   DECIMAL(15,2),
    exclusion_reason            VARCHAR(200),

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_income_type CHECK (income_type IN (
        -- Employment Income
        'base_salary', 'overtime', 'bonus', 'commission', 'tips',
        'military_base_pay', 'military_allowances', 'military_combat_pay',
        -- Self-Employment
        'self_employment', 'business_income', 'partnership_income',
        -- Government/Retirement
        'social_security', 'pension', 'retirement_401k', 'ira_distribution',
        'disability_income', 'va_benefits', 'unemployment',
        -- Investment
        'interest_dividends', 'capital_gains', 'rental_income', 'royalties',
        -- Support
        'alimony', 'child_support', 'separate_maintenance',
        -- Other
        'trust_income', 'notes_receivable', 'annuity', 'automobile_allowance',
        'housing_allowance', 'boarder_income', 'employer_housing', 'other'
    )),
    CONSTRAINT chk_income_category CHECK (income_category IN (
        'employment', 'self_employment', 'government_retirement',
        'investment', 'support', 'other'
    )),
    CONSTRAINT chk_pay_frequency CHECK (pay_frequency IS NULL OR pay_frequency IN (
        'weekly', 'bi_weekly', 'semi_monthly', 'monthly', 'annually', 'hourly', 'irregular'
    )),
    CONSTRAINT chk_documentation_status CHECK (documentation_status IN (
        'pending', 'received', 'verified', 'insufficient', 'waived'
    ))
);

-- Indexes
CREATE INDEX idx_borrower_income_borrower ON borrower_income_sources(borrower_id);
CREATE INDEX idx_borrower_income_employment ON borrower_income_sources(employment_id);
CREATE INDEX idx_borrower_income_type ON borrower_income_sources(income_type);
CREATE INDEX idx_borrower_income_category ON borrower_income_sources(income_category);
CREATE INDEX idx_borrower_income_qualifying ON borrower_income_sources(is_qualifying_income);
```

---

## 4. Assets & Liabilities Tables

### 4.1 borrower_assets

All asset types (URLA Section 2a).

```sql
CREATE TABLE borrower_assets (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    borrower_id                 UUID NOT NULL REFERENCES application_borrowers(id) ON DELETE CASCADE,

    -- Asset Classification
    asset_type                  VARCHAR(40) NOT NULL,
    asset_category              VARCHAR(30) NOT NULL,

    -- Institution/Source Information
    institution_name            VARCHAR(200),
    institution_street_address  VARCHAR(255),
    institution_city            VARCHAR(100),
    institution_state           CHAR(2),
    institution_zip_code        VARCHAR(10),
    institution_phone           VARCHAR(20),

    -- Account Information
    account_number_encrypted    BYTEA,
    account_number_last_four    VARCHAR(4),
    account_type                VARCHAR(30),

    -- Asset Values
    current_value               DECIMAL(15,2) NOT NULL,
    as_of_date                  DATE,

    -- For Retirement/Investment Accounts
    vested_amount               DECIMAL(15,2),
    unvested_amount             DECIMAL(15,2),
    is_retirement_account       BOOLEAN DEFAULT FALSE,
    can_use_for_closing         BOOLEAN DEFAULT TRUE,

    -- For Real Estate Assets
    property_address            VARCHAR(255),
    property_type               VARCHAR(30),

    -- For Gift Funds
    is_gift                     BOOLEAN DEFAULT FALSE,
    gift_donor_name             VARCHAR(200),
    gift_donor_relationship     VARCHAR(30),
    gift_amount                 DECIMAL(15,2),
    gift_received               BOOLEAN DEFAULT FALSE,
    gift_deposited              BOOLEAN DEFAULT FALSE,

    -- For Down Payment/Closing
    to_be_used_for_down_payment BOOLEAN DEFAULT FALSE,
    down_payment_amount         DECIMAL(15,2),
    to_be_used_for_closing      BOOLEAN DEFAULT FALSE,
    closing_cost_amount         DECIMAL(15,2),

    -- Plaid Integration
    plaid_account_id            VARCHAR(100),
    plaid_item_id               VARCHAR(100),
    plaid_institution_id        VARCHAR(50),
    plaid_last_sync             TIMESTAMP WITH TIME ZONE,

    -- Verification
    is_verified                 BOOLEAN DEFAULT FALSE,
    verification_method         VARCHAR(30),
    verified_at                 TIMESTAMP WITH TIME ZONE,
    verified_balance            DECIMAL(15,2),
    verification_reference      VARCHAR(100),

    -- For Asset Depletion (Non-QM)
    eligible_for_depletion      BOOLEAN DEFAULT FALSE,
    depletion_percentage        DECIMAL(5,2),
    monthly_depletion_income    DECIMAL(12,2),

    -- Joint Account Flag
    is_joint_account            BOOLEAN DEFAULT FALSE,
    joint_borrower_id           UUID,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_asset_type CHECK (asset_type IN (
        -- Liquid Assets
        'checking', 'savings', 'money_market', 'certificate_of_deposit',
        'mutual_fund', 'stocks', 'bonds', 'stock_options',
        -- Retirement
        'retirement_401k', 'retirement_403b', 'ira', 'roth_ira', 'pension', 'sep_ira',
        'keogh', 'profit_sharing',
        -- Real Property
        'real_estate', 'land',
        -- Personal Property
        'automobile', 'life_insurance_cash_value', 'trust',
        -- Business
        'business_assets', 'partnership',
        -- Gift/Grant
        'gift_funds', 'grant', 'employer_assistance',
        -- Down Payment
        'bridge_loan_proceeds', 'sale_of_property', 'secured_borrowed_funds',
        'unsecured_borrowed_funds', 'equity_on_sold_property',
        'other_liquid', 'other_non_liquid'
    )),
    CONSTRAINT chk_asset_category CHECK (asset_category IN (
        'liquid', 'retirement', 'real_property', 'personal_property',
        'business', 'gift_grant', 'proceeds', 'other'
    )),
    CONSTRAINT chk_account_type CHECK (account_type IS NULL OR account_type IN (
        'individual', 'joint', 'trust', 'custodial', 'business'
    ))
);

-- Indexes
CREATE INDEX idx_borrower_assets_borrower ON borrower_assets(borrower_id);
CREATE INDEX idx_borrower_assets_type ON borrower_assets(asset_type);
CREATE INDEX idx_borrower_assets_category ON borrower_assets(asset_category);
CREATE INDEX idx_borrower_assets_plaid ON borrower_assets(plaid_account_id);
CREATE INDEX idx_borrower_assets_institution ON borrower_assets(institution_name);
```

### 4.2 borrower_liabilities

All liabilities and debts (URLA Section 2b).

```sql
CREATE TABLE borrower_liabilities (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    borrower_id                 UUID NOT NULL REFERENCES application_borrowers(id) ON DELETE CASCADE,

    -- Liability Classification
    liability_type              VARCHAR(40) NOT NULL,
    liability_category          VARCHAR(30) NOT NULL,

    -- Creditor Information
    creditor_name               VARCHAR(200) NOT NULL,
    creditor_street_address     VARCHAR(255),
    creditor_city               VARCHAR(100),
    creditor_state              CHAR(2),
    creditor_zip_code           VARCHAR(10),
    creditor_phone              VARCHAR(20),

    -- Account Information
    account_number_encrypted    BYTEA,
    account_number_last_four    VARCHAR(4),

    -- Liability Details
    unpaid_balance              DECIMAL(15,2) NOT NULL,
    monthly_payment             DECIMAL(12,2),
    credit_limit                DECIMAL(15,2),
    high_balance                DECIMAL(15,2),
    months_remaining            SMALLINT,

    -- Payment Status
    payment_status              VARCHAR(20),
    months_delinquent           SMALLINT,

    -- Disposition
    to_be_paid_off              BOOLEAN DEFAULT FALSE,
    paid_off_amount             DECIMAL(15,2),
    paid_off_at_closing         BOOLEAN DEFAULT FALSE,
    omit_from_dti               BOOLEAN DEFAULT FALSE,
    omit_reason                 VARCHAR(100),

    -- For Mortgages
    property_address            VARCHAR(255),
    lien_position               SMALLINT,
    original_loan_amount        DECIMAL(15,2),
    interest_rate               DECIMAL(6,4),
    loan_type                   VARCHAR(30),
    is_resubordinated           BOOLEAN DEFAULT FALSE,

    -- For HELOC
    is_heloc                    BOOLEAN DEFAULT FALSE,
    heloc_draw_amount           DECIMAL(15,2),

    -- Credit Report Link
    credit_report_id            VARCHAR(100),
    credit_report_account_id    VARCHAR(100),
    reported_on_credit          BOOLEAN DEFAULT TRUE,

    -- Verification
    is_verified                 BOOLEAN DEFAULT FALSE,
    verification_date           TIMESTAMP WITH TIME ZONE,
    verification_method         VARCHAR(30),
    verified_balance            DECIMAL(15,2),
    verified_payment            DECIMAL(12,2),

    -- Joint Liability
    is_joint_liability          BOOLEAN DEFAULT FALSE,
    joint_borrower_id           UUID,
    responsibility_percentage   DECIMAL(5,2),

    -- Dispute Flag
    is_disputed                 BOOLEAN DEFAULT FALSE,
    dispute_reason              VARCHAR(200),

    -- Qualifying Calculation
    included_in_dti             BOOLEAN DEFAULT TRUE,
    dti_monthly_payment         DECIMAL(12,2),

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_liability_type CHECK (liability_type IN (
        -- Revolving
        'credit_card', 'charge_card', 'retail_card', 'heloc',
        -- Installment
        'auto_loan', 'student_loan', 'personal_loan', 'installment_loan',
        'recreational_vehicle', 'boat_loan', 'furniture_loan',
        -- Mortgage
        'first_mortgage', 'second_mortgage', 'home_equity_loan',
        -- Other
        'collections', 'child_support', 'alimony', 'separate_maintenance',
        'tax_lien', 'judgment', 'deferred_student_loan', 'lease',
        '401k_loan', 'business_loan', 'medical_debt', 'other'
    )),
    CONSTRAINT chk_liability_category CHECK (liability_category IN (
        'revolving', 'installment', 'mortgage', 'collections', 'support', 'other'
    )),
    CONSTRAINT chk_payment_status CHECK (payment_status IS NULL OR payment_status IN (
        'current', 'past_due_30', 'past_due_60', 'past_due_90',
        'past_due_120_plus', 'collections', 'charged_off', 'closed'
    ))
);

-- Indexes
CREATE INDEX idx_borrower_liabilities_borrower ON borrower_liabilities(borrower_id);
CREATE INDEX idx_borrower_liabilities_type ON borrower_liabilities(liability_type);
CREATE INDEX idx_borrower_liabilities_category ON borrower_liabilities(liability_category);
CREATE INDEX idx_borrower_liabilities_creditor ON borrower_liabilities(creditor_name);
CREATE INDEX idx_borrower_liabilities_paid_off ON borrower_liabilities(to_be_paid_off);
```

---

## 5. Real Estate Owned

### 5.1 borrower_real_estate_owned

Properties owned (URLA Section 2c).

```sql
CREATE TABLE borrower_real_estate_owned (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    borrower_id                 UUID NOT NULL REFERENCES application_borrowers(id) ON DELETE CASCADE,

    -- Property Identification
    is_subject_property         BOOLEAN DEFAULT FALSE,
    is_current_residence        BOOLEAN DEFAULT FALSE,

    -- Property Address
    property_street_address     VARCHAR(255) NOT NULL,
    property_unit_number        VARCHAR(20),
    property_city               VARCHAR(100) NOT NULL,
    property_state              CHAR(2) NOT NULL,
    property_zip_code           VARCHAR(10) NOT NULL,
    property_county             VARCHAR(100),

    -- Property Details
    property_type               VARCHAR(30) NOT NULL,
    property_use                VARCHAR(30) NOT NULL,
    number_of_units             SMALLINT DEFAULT 1,
    year_acquired               SMALLINT,
    original_cost               DECIMAL(15,2),

    -- Value Information
    current_market_value        DECIMAL(15,2) NOT NULL,
    valuation_method            VARCHAR(30),
    valuation_date              DATE,

    -- Ownership
    ownership_type              VARCHAR(30),
    ownership_percentage        DECIMAL(5,2),
    joint_owner_name            VARCHAR(200),

    -- Disposition (for sales)
    intended_disposition        VARCHAR(30),
    pending_sale                BOOLEAN DEFAULT FALSE,
    expected_net_proceeds       DECIMAL(15,2),

    -- Mortgage Information
    has_mortgage                BOOLEAN DEFAULT TRUE,
    first_mortgage_balance      DECIMAL(15,2),
    first_mortgage_payment      DECIMAL(12,2),
    first_mortgage_lender       VARCHAR(200),
    first_mortgage_rate         DECIMAL(6,4),
    first_mortgage_type         VARCHAR(30),

    second_mortgage_balance     DECIMAL(15,2),
    second_mortgage_payment     DECIMAL(12,2),
    second_mortgage_lender      VARCHAR(200),
    second_mortgage_rate        DECIMAL(6,4),

    heloc_balance               DECIMAL(15,2),
    heloc_limit                 DECIMAL(15,2),
    heloc_payment               DECIMAL(12,2),

    -- Combined Loan to Value
    total_liens                 DECIMAL(15,2),
    combined_ltv                DECIMAL(6,3),
    equity                      DECIMAL(15,2),

    -- Rental Income (for investment properties)
    is_rental_property          BOOLEAN DEFAULT FALSE,
    gross_monthly_rent          DECIMAL(12,2),
    vacancy_factor_percent      DECIMAL(5,2),
    net_monthly_rent            DECIMAL(12,2),

    -- Operating Expenses
    monthly_insurance           DECIMAL(10,2),
    monthly_taxes               DECIMAL(10,2),
    monthly_hoa                 DECIMAL(10,2),
    monthly_maintenance         DECIMAL(10,2),
    other_monthly_expenses      DECIMAL(10,2),

    -- DSCR Calculation (Non-QM)
    total_monthly_debt_service  DECIMAL(12,2),
    dscr_ratio                  DECIMAL(6,3),

    -- Net Cash Flow
    monthly_net_cash_flow       DECIMAL(12,2),
    included_in_income          BOOLEAN DEFAULT FALSE,

    -- For Subject Property
    will_be_sold                BOOLEAN DEFAULT FALSE,
    will_be_retained            BOOLEAN DEFAULT FALSE,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_reo_property_type CHECK (property_type IN (
        'single_family', 'condo', 'townhouse', 'coop', 'pud',
        'manufactured_home', 'multi_family_2_4', 'multi_family_5_plus',
        'commercial', 'mixed_use', 'land'
    )),
    CONSTRAINT chk_reo_property_use CHECK (property_use IN (
        'primary_residence', 'secondary_residence', 'investment', 'mixed_use'
    )),
    CONSTRAINT chk_reo_ownership CHECK (ownership_type IS NULL OR ownership_type IN (
        'sole', 'joint_spouse', 'joint_other', 'trust', 'llc', 'partnership'
    )),
    CONSTRAINT chk_reo_disposition CHECK (intended_disposition IS NULL OR intended_disposition IN (
        'retain', 'sold', 'pending_sale', 'convert_to_rental',
        'convert_to_primary', 'refinance'
    ))
);

-- Indexes
CREATE INDEX idx_borrower_reo_borrower ON borrower_real_estate_owned(borrower_id);
CREATE INDEX idx_borrower_reo_subject ON borrower_real_estate_owned(is_subject_property);
CREATE INDEX idx_borrower_reo_use ON borrower_real_estate_owned(property_use);
CREATE INDEX idx_borrower_reo_state ON borrower_real_estate_owned(property_state);
```

---

## 6. Declarations

### 6.1 borrower_declarations

Section 8 of URLA declarations and acknowledgments.

```sql
CREATE TABLE borrower_declarations (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    borrower_id                 UUID NOT NULL REFERENCES application_borrowers(id) ON DELETE CASCADE,

    -- Section 5a: About This Property and Your Money for This Loan
    will_occupy_as_primary      BOOLEAN,
    have_ownership_in_property  BOOLEAN,
    ownership_type_held         VARCHAR(30),
    title_held_with_others      BOOLEAN,

    have_family_relationship    BOOLEAN,
    relationship_with_seller    VARCHAR(100),

    borrowing_money_for_closing BOOLEAN,
    borrowed_funds_amount       DECIMAL(15,2),
    borrowed_funds_source       VARCHAR(100),

    applying_for_mortgage_on_other BOOLEAN,
    applying_for_credit_on_other BOOLEAN,
    other_credit_amount         DECIMAL(15,2),
    other_credit_type           VARCHAR(100),

    subject_to_lien             BOOLEAN,
    lien_details                VARCHAR(200),

    -- Section 5b: About Your Finances
    co_signer_on_other_debt     BOOLEAN,
    co_signer_debt_details      VARCHAR(200),

    outstanding_judgments       BOOLEAN,
    judgment_details            VARCHAR(200),

    currently_delinquent        BOOLEAN,
    delinquency_details         VARCHAR(200),

    party_to_lawsuit            BOOLEAN,
    lawsuit_details             VARCHAR(200),

    conveyed_title_in_lieu      BOOLEAN,
    deed_in_lieu_details        VARCHAR(200),

    preforeclosure_short_sale   BOOLEAN,
    short_sale_details          VARCHAR(200),

    foreclosure_property        BOOLEAN,
    foreclosure_details         VARCHAR(200),

    declared_bankruptcy         BOOLEAN,
    bankruptcy_type             VARCHAR(30),
    bankruptcy_details          VARCHAR(200),

    -- Bankruptcy History (last 7 years)
    bankruptcy_chapter_7        BOOLEAN DEFAULT FALSE,
    bankruptcy_chapter_7_date   DATE,
    bankruptcy_chapter_7_discharged DATE,

    bankruptcy_chapter_11       BOOLEAN DEFAULT FALSE,
    bankruptcy_chapter_11_date  DATE,
    bankruptcy_chapter_11_discharged DATE,

    bankruptcy_chapter_12       BOOLEAN DEFAULT FALSE,
    bankruptcy_chapter_12_date  DATE,
    bankruptcy_chapter_12_discharged DATE,

    bankruptcy_chapter_13       BOOLEAN DEFAULT FALSE,
    bankruptcy_chapter_13_date  DATE,
    bankruptcy_chapter_13_discharged DATE,

    -- Section 5c: About This Property (Government Monitoring)
    intend_to_occupy_type       VARCHAR(30),

    -- Declarations Timestamp
    declarations_completed_at   TIMESTAMP WITH TIME ZONE,
    declarations_ip_address     INET,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT uq_borrower_declarations UNIQUE (borrower_id),
    CONSTRAINT chk_ownership_type_held CHECK (ownership_type_held IS NULL OR ownership_type_held IN (
        'fee_simple', 'leasehold', 'other'
    )),
    CONSTRAINT chk_bankruptcy_type CHECK (bankruptcy_type IS NULL OR bankruptcy_type IN (
        'chapter_7', 'chapter_11', 'chapter_12', 'chapter_13'
    ))
);

-- Indexes
CREATE INDEX idx_borrower_declarations_borrower ON borrower_declarations(borrower_id);
```

### 6.2 borrower_demographics

Voluntary demographic information (URLA Section 9).

```sql
CREATE TABLE borrower_demographics (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    borrower_id                 UUID NOT NULL REFERENCES application_borrowers(id) ON DELETE CASCADE,

    -- Collection Method
    collection_method           VARCHAR(30) NOT NULL,

    -- Ethnicity (can select multiple)
    ethnicity_hispanic_latino   BOOLEAN,
    ethnicity_mexican           BOOLEAN,
    ethnicity_puerto_rican      BOOLEAN,
    ethnicity_cuban             BOOLEAN,
    ethnicity_other_hispanic    BOOLEAN,
    ethnicity_other_hispanic_text VARCHAR(100),
    ethnicity_not_hispanic      BOOLEAN,
    ethnicity_not_provided      BOOLEAN,

    -- Race (can select multiple)
    race_american_indian        BOOLEAN,
    race_american_indian_tribe  VARCHAR(100),
    race_asian                  BOOLEAN,
    race_asian_indian           BOOLEAN,
    race_chinese                BOOLEAN,
    race_filipino               BOOLEAN,
    race_japanese               BOOLEAN,
    race_korean                 BOOLEAN,
    race_vietnamese             BOOLEAN,
    race_other_asian            BOOLEAN,
    race_other_asian_text       VARCHAR(100),
    race_black_african_american BOOLEAN,
    race_pacific_islander       BOOLEAN,
    race_native_hawaiian        BOOLEAN,
    race_guamanian_chamorro     BOOLEAN,
    race_samoan                 BOOLEAN,
    race_other_pacific          BOOLEAN,
    race_other_pacific_text     VARCHAR(100),
    race_white                  BOOLEAN,
    race_not_provided           BOOLEAN,

    -- Sex
    sex                         VARCHAR(30),

    -- Collected Timestamp
    demographics_completed_at   TIMESTAMP WITH TIME ZONE,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT uq_borrower_demographics UNIQUE (borrower_id),
    CONSTRAINT chk_collection_method CHECK (collection_method IN (
        'face_to_face', 'telephone', 'fax', 'email', 'internet'
    )),
    CONSTRAINT chk_sex CHECK (sex IS NULL OR sex IN (
        'female', 'male', 'not_provided'
    ))
);

-- Indexes
CREATE INDEX idx_borrower_demographics_borrower ON borrower_demographics(borrower_id);
```

---

## 7. Documents & Pre-Qualification

### 7.1 application_documents

Documents uploaded during application.

```sql
CREATE TABLE application_documents (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    application_id              UUID NOT NULL REFERENCES loan_applications(id) ON DELETE CASCADE,
    borrower_id                 UUID REFERENCES application_borrowers(id) ON DELETE SET NULL,

    -- Document Classification
    document_type               VARCHAR(50) NOT NULL,
    document_category           VARCHAR(30) NOT NULL,
    document_purpose            VARCHAR(50),

    -- Document Details
    original_filename           VARCHAR(255) NOT NULL,
    stored_filename             VARCHAR(255) NOT NULL,
    file_extension              VARCHAR(10) NOT NULL,
    mime_type                   VARCHAR(100),
    file_size_bytes             BIGINT,
    page_count                  INTEGER,

    -- Storage Location
    storage_provider            VARCHAR(20) DEFAULT 's3',
    storage_bucket              VARCHAR(100),
    storage_path                VARCHAR(500),
    storage_region              VARCHAR(20),

    -- Encryption
    is_encrypted                BOOLEAN DEFAULT TRUE,
    encryption_key_id           VARCHAR(100),

    -- Document Status
    status                      VARCHAR(20) DEFAULT 'uploaded',

    -- OCR/Data Extraction
    ocr_processed               BOOLEAN DEFAULT FALSE,
    ocr_confidence_score        DECIMAL(5,2),
    extracted_data              JSONB,

    -- Verification
    is_verified                 BOOLEAN DEFAULT FALSE,
    verified_by                 UUID,
    verified_at                 TIMESTAMP WITH TIME ZONE,
    verification_notes          TEXT,

    -- Expiration (for time-sensitive docs)
    document_date               DATE,
    expiration_date             DATE,

    -- Virus Scan
    virus_scan_status           VARCHAR(20),
    virus_scan_date             TIMESTAMP WITH TIME ZONE,

    -- Audit Fields
    uploaded_at                 TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    uploaded_by                 UUID,
    uploaded_ip_address         INET,
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_document_type CHECK (document_type IN (
        -- Identity
        'drivers_license', 'passport', 'state_id', 'military_id', 'visa',
        'green_card', 'ssn_card', 'itin_letter',
        -- Income
        'paystub', 'w2', '1099', 'tax_return_personal', 'tax_return_business',
        'profit_loss_statement', 'award_letter', 'pension_statement',
        'social_security_letter', 'bank_statement_income',
        -- Assets
        'bank_statement', 'investment_statement', 'retirement_statement',
        'gift_letter', 'gift_source_documentation',
        -- Employment
        'employment_verification', 'offer_letter', 'business_license',
        'cpa_letter', 'articles_of_incorporation',
        -- Property
        'purchase_contract', 'appraisal', 'title_report', 'homeowners_insurance',
        'property_tax_statement', 'hoa_statement', 'lease_agreement',
        -- Credit
        'credit_explanation_letter', 'bankruptcy_discharge', 'divorce_decree',
        -- Other
        'signed_1003', 'signed_disclosure', 'other'
    )),
    CONSTRAINT chk_document_category CHECK (document_category IN (
        'identity', 'income', 'assets', 'employment', 'property', 'credit', 'other'
    )),
    CONSTRAINT chk_document_status CHECK (status IN (
        'uploaded', 'processing', 'verified', 'rejected', 'expired', 'archived'
    )),
    CONSTRAINT chk_virus_scan CHECK (virus_scan_status IS NULL OR virus_scan_status IN (
        'pending', 'clean', 'infected', 'error'
    ))
);

-- Indexes
CREATE INDEX idx_application_documents_app ON application_documents(application_id);
CREATE INDEX idx_application_documents_borrower ON application_documents(borrower_id);
CREATE INDEX idx_application_documents_type ON application_documents(document_type);
CREATE INDEX idx_application_documents_category ON application_documents(document_category);
CREATE INDEX idx_application_documents_status ON application_documents(status);
CREATE INDEX idx_application_documents_uploaded ON application_documents(uploaded_at);
```

### 7.2 pre_qualification_results

Pre-qualification calculation results.

```sql
CREATE TABLE pre_qualification_results (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    application_id              UUID NOT NULL REFERENCES loan_applications(id) ON DELETE CASCADE,

    -- Pre-Qual Type
    prequal_type                VARCHAR(30) NOT NULL,
    calculation_version         VARCHAR(20) NOT NULL,

    -- Input Summary
    stated_income               DECIMAL(15,2),
    verified_income             DECIMAL(15,2),
    total_monthly_income        DECIMAL(12,2),
    stated_assets               DECIMAL(15,2),
    verified_assets             DECIMAL(15,2),
    total_assets                DECIMAL(15,2),
    total_monthly_debt          DECIMAL(12,2),

    -- Credit
    credit_score_used           SMALLINT,
    credit_tier                 VARCHAR(20),

    -- Property
    property_type               VARCHAR(30),
    property_use                VARCHAR(30),
    property_state              CHAR(2),

    -- Calculation Results
    max_purchase_price          DECIMAL(15,2),
    max_loan_amount             DECIMAL(15,2),
    max_monthly_payment         DECIMAL(12,2),

    -- DTI Calculations
    front_end_dti               DECIMAL(5,2),
    back_end_dti                DECIMAL(5,2),
    max_front_end_dti           DECIMAL(5,2),
    max_back_end_dti            DECIMAL(5,2),

    -- LTV
    max_ltv                     DECIMAL(5,2),
    max_cltv                    DECIMAL(5,2),

    -- Cash Required
    min_down_payment            DECIMAL(15,2),
    min_down_payment_percent    DECIMAL(5,2),
    estimated_closing_costs     DECIMAL(12,2),
    estimated_prepaids          DECIMAL(12,2),
    total_cash_required         DECIMAL(15,2),

    -- Loan Programs Qualified
    qualified_programs          JSONB,
    recommended_program         VARCHAR(50),

    -- Non-QM Specific
    is_non_qm_qualified         BOOLEAN DEFAULT FALSE,
    non_qm_programs_qualified   JSONB,
    bank_statement_income       DECIMAL(12,2),
    dscr_ratio                  DECIMAL(6,3),
    asset_depletion_income      DECIMAL(12,2),

    -- Conditions/Warnings
    prequal_conditions          JSONB,
    prequal_warnings            JSONB,
    disqualification_reasons    JSONB,

    -- Result Status
    result_status               VARCHAR(20) NOT NULL,

    -- Expiration
    valid_from                  TIMESTAMP WITH TIME ZONE NOT NULL,
    valid_until                 TIMESTAMP WITH TIME ZONE NOT NULL,

    -- Letter Generation
    letter_generated            BOOLEAN DEFAULT FALSE,
    letter_document_id          UUID,
    letter_generated_at         TIMESTAMP WITH TIME ZONE,

    -- Audit Fields
    calculated_at               TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    calculated_by               VARCHAR(50),
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_prequal_type CHECK (prequal_type IN (
        'quick', 'standard', 'verified', 'non_qm'
    )),
    CONSTRAINT chk_result_status CHECK (result_status IN (
        'qualified', 'conditionally_qualified', 'not_qualified', 'refer', 'error'
    ))
);

-- Indexes
CREATE INDEX idx_prequal_results_app ON pre_qualification_results(application_id);
CREATE INDEX idx_prequal_results_status ON pre_qualification_results(result_status);
CREATE INDEX idx_prequal_results_valid ON pre_qualification_results(valid_until);
CREATE INDEX idx_prequal_results_calculated ON pre_qualification_results(calculated_at);
```

---

## 8. E-Consent & Audit

### 8.1 application_consents

E-consent records for compliance.

```sql
CREATE TABLE application_consents (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    application_id              UUID NOT NULL REFERENCES loan_applications(id) ON DELETE CASCADE,
    borrower_id                 UUID REFERENCES application_borrowers(id) ON DELETE SET NULL,

    -- Consent Type
    consent_type                VARCHAR(50) NOT NULL,
    consent_version             VARCHAR(20) NOT NULL,

    -- Consent Details
    consent_text_hash           VARCHAR(64),
    consent_document_id         UUID,

    -- Consent Status
    consent_given               BOOLEAN NOT NULL,
    consent_timestamp           TIMESTAMP WITH TIME ZONE NOT NULL,
    consent_method              VARCHAR(30) NOT NULL,

    -- Digital Signature
    signature_type              VARCHAR(30),
    signature_data              TEXT,
    signature_certificate_id    VARCHAR(100),

    -- Device/Session Information
    ip_address                  INET NOT NULL,
    user_agent                  TEXT,
    device_fingerprint          VARCHAR(100),
    session_id                  VARCHAR(100),

    -- Geolocation (optional)
    geo_latitude                DECIMAL(10,7),
    geo_longitude               DECIMAL(10,7),
    geo_accuracy_meters         DECIMAL(10,2),

    -- Withdrawal
    withdrawn                   BOOLEAN DEFAULT FALSE,
    withdrawn_at                TIMESTAMP WITH TIME ZONE,
    withdrawn_reason            VARCHAR(200),

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_consent_type CHECK (consent_type IN (
        'econsent', 'credit_authorization', 'privacy_policy',
        'terms_of_use', 'communication_preference', 'esign_act',
        'third_party_disclosure', 'hmda_authorization', 'patriot_act'
    )),
    CONSTRAINT chk_consent_method CHECK (consent_method IN (
        'checkbox', 'electronic_signature', 'typed_signature',
        'click_accept', 'verbal', 'wet_signature'
    ))
);

-- Indexes
CREATE INDEX idx_application_consents_app ON application_consents(application_id);
CREATE INDEX idx_application_consents_borrower ON application_consents(borrower_id);
CREATE INDEX idx_application_consents_type ON application_consents(consent_type);
CREATE INDEX idx_application_consents_timestamp ON application_consents(consent_timestamp);
```

### 8.2 application_audit_log

Comprehensive audit trail.

```sql
CREATE TABLE application_audit_log (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    application_id              UUID NOT NULL REFERENCES loan_applications(id) ON DELETE CASCADE,
    borrower_id                 UUID,

    -- Event Information
    event_type                  VARCHAR(50) NOT NULL,
    event_category              VARCHAR(30) NOT NULL,
    event_description           TEXT,

    -- Change Details
    table_name                  VARCHAR(100),
    record_id                   UUID,
    field_name                  VARCHAR(100),
    old_value                   TEXT,
    new_value                   TEXT,
    change_summary              JSONB,

    -- Actor Information
    actor_type                  VARCHAR(20) NOT NULL,
    actor_id                    UUID,
    actor_email                 VARCHAR(255),
    actor_name                  VARCHAR(200),

    -- Session/Request Information
    ip_address                  INET,
    user_agent                  TEXT,
    session_id                  VARCHAR(100),
    request_id                  VARCHAR(100),

    -- Timestamp
    event_timestamp             TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_event_category CHECK (event_category IN (
        'application', 'borrower', 'document', 'consent',
        'calculation', 'integration', 'security', 'system'
    )),
    CONSTRAINT chk_actor_type CHECK (actor_type IN (
        'borrower', 'loan_officer', 'processor', 'admin', 'system', 'integration'
    ))
);

-- Indexes
CREATE INDEX idx_audit_log_app ON application_audit_log(application_id);
CREATE INDEX idx_audit_log_borrower ON application_audit_log(borrower_id);
CREATE INDEX idx_audit_log_event_type ON application_audit_log(event_type);
CREATE INDEX idx_audit_log_timestamp ON application_audit_log(event_timestamp);
CREATE INDEX idx_audit_log_actor ON application_audit_log(actor_id);

-- Partition by time for large-scale deployments
-- CREATE TABLE application_audit_log_y2024m01 PARTITION OF application_audit_log
--     FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
```

---

## 9. Supporting Tables

### 9.1 application_notes

Notes added during application process.

```sql
CREATE TABLE application_notes (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    application_id              UUID NOT NULL REFERENCES loan_applications(id) ON DELETE CASCADE,
    borrower_id                 UUID REFERENCES application_borrowers(id) ON DELETE SET NULL,

    -- Note Content
    note_type                   VARCHAR(30) NOT NULL,
    subject                     VARCHAR(200),
    content                     TEXT NOT NULL,

    -- Visibility
    is_internal                 BOOLEAN DEFAULT TRUE,
    visible_to_borrower         BOOLEAN DEFAULT FALSE,

    -- Related Entity
    related_entity_type         VARCHAR(50),
    related_entity_id           UUID,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID,

    -- Constraints
    CONSTRAINT chk_note_type CHECK (note_type IN (
        'general', 'income', 'asset', 'credit', 'property',
        'document', 'condition', 'conversation', 'system'
    ))
);

-- Indexes
CREATE INDEX idx_application_notes_app ON application_notes(application_id);
CREATE INDEX idx_application_notes_borrower ON application_notes(borrower_id);
CREATE INDEX idx_application_notes_type ON application_notes(note_type);
```

### 9.2 application_tasks

Tasks/to-dos for application processing.

```sql
CREATE TABLE application_tasks (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    application_id              UUID NOT NULL REFERENCES loan_applications(id) ON DELETE CASCADE,
    borrower_id                 UUID REFERENCES application_borrowers(id) ON DELETE SET NULL,

    -- Task Details
    task_type                   VARCHAR(50) NOT NULL,
    task_name                   VARCHAR(200) NOT NULL,
    task_description            TEXT,

    -- Assignment
    assigned_to                 UUID,
    assigned_role               VARCHAR(30),

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'pending',
    priority                    VARCHAR(10) DEFAULT 'normal',

    -- Dates
    due_date                    TIMESTAMP WITH TIME ZONE,
    completed_at                TIMESTAMP WITH TIME ZONE,
    completed_by                UUID,

    -- Related Document
    document_type_required      VARCHAR(50),
    document_id                 UUID,

    -- Automation
    is_automated                BOOLEAN DEFAULT FALSE,
    automation_rule_id          UUID,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_task_status CHECK (status IN (
        'pending', 'in_progress', 'completed', 'cancelled', 'blocked'
    )),
    CONSTRAINT chk_task_priority CHECK (priority IN (
        'low', 'normal', 'high', 'urgent'
    ))
);

-- Indexes
CREATE INDEX idx_application_tasks_app ON application_tasks(application_id);
CREATE INDEX idx_application_tasks_assigned ON application_tasks(assigned_to);
CREATE INDEX idx_application_tasks_status ON application_tasks(status);
CREATE INDEX idx_application_tasks_due ON application_tasks(due_date);
```

---

## 10. Lookup/Reference Tables

### 10.1 loan_programs

Available loan programs for pre-qualification.

```sql
CREATE TABLE loan_programs (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Program Identification
    program_code                VARCHAR(30) NOT NULL UNIQUE,
    program_name                VARCHAR(100) NOT NULL,
    program_category            VARCHAR(30) NOT NULL,

    -- Investor/Agency
    investor_code               VARCHAR(20),
    agency                      VARCHAR(30),

    -- Eligibility Criteria
    min_credit_score            SMALLINT,
    max_dti_front               DECIMAL(5,2),
    max_dti_back                DECIMAL(5,2),
    max_ltv                     DECIMAL(5,2),
    max_cltv                    DECIMAL(5,2),
    min_loan_amount             DECIMAL(15,2),
    max_loan_amount             DECIMAL(15,2),

    -- Property Requirements
    allowed_property_types      JSONB,
    allowed_occupancy_types     JSONB,
    allowed_states              JSONB,
    excluded_states             JSONB,

    -- Loan Terms
    allowed_terms_months        JSONB,
    allowed_amortization_types  JSONB,

    -- Non-QM Flags
    is_non_qm                   BOOLEAN DEFAULT FALSE,
    non_qm_type                 VARCHAR(30),

    -- Status
    is_active                   BOOLEAN DEFAULT TRUE,
    effective_date              DATE,
    expiration_date             DATE,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_loan_programs_code ON loan_programs(program_code);
CREATE INDEX idx_loan_programs_category ON loan_programs(program_category);
CREATE INDEX idx_loan_programs_active ON loan_programs(is_active);
```

---

## 11. Database Functions and Triggers

### 11.1 Update Timestamp Trigger

```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ language 'plpgsql';
```

### 11.2 Application Number Generator

```sql
CREATE OR REPLACE FUNCTION generate_application_number()
RETURNS VARCHAR(20) AS $$
DECLARE
    new_number VARCHAR(20);
    year_prefix VARCHAR(4);
    sequence_num INTEGER;
BEGIN
    year_prefix := TO_CHAR(CURRENT_DATE, 'YYYY');

    SELECT COALESCE(MAX(CAST(SUBSTRING(application_number FROM 5) AS INTEGER)), 0) + 1
    INTO sequence_num
    FROM loan_applications
    WHERE application_number LIKE year_prefix || '%';

    new_number := year_prefix || LPAD(sequence_num::TEXT, 8, '0');

    RETURN new_number;
END;
$$ LANGUAGE plpgsql;
```

### 11.3 Calculate Completion Percentage

```sql
CREATE OR REPLACE FUNCTION calculate_application_completion(app_id UUID)
RETURNS SMALLINT AS $$
DECLARE
    total_sections INTEGER;
    completed_sections INTEGER;
    completion_pct SMALLINT;
BEGIN
    SELECT
        COUNT(*),
        COUNT(*) FILTER (WHERE status = 'completed')
    INTO total_sections, completed_sections
    FROM application_sections
    WHERE application_id = app_id
    AND is_required = TRUE
    AND is_applicable = TRUE;

    IF total_sections = 0 THEN
        RETURN 0;
    END IF;

    completion_pct := (completed_sections * 100 / total_sections)::SMALLINT;

    RETURN completion_pct;
END;
$$ LANGUAGE plpgsql;
```

---

## 12. Entity Relationship Summary

```
loan_applications
    |-- application_sections (1:N)
    |-- application_borrowers (1:N)
    |       |-- borrower_addresses (1:N)
    |       |-- borrower_employment_history (1:N)
    |       |-- borrower_income_sources (1:N)
    |       |-- borrower_assets (1:N)
    |       |-- borrower_liabilities (1:N)
    |       |-- borrower_real_estate_owned (1:N)
    |       |-- borrower_declarations (1:1)
    |       |-- borrower_demographics (1:1)
    |-- application_documents (1:N)
    |-- application_consents (1:N)
    |-- pre_qualification_results (1:N)
    |-- application_audit_log (1:N)
    |-- application_notes (1:N)
    |-- application_tasks (1:N)
```

---

## 13. Data Migration Considerations

### 13.1 SSN/Sensitive Data Encryption
- All SSN fields use AES-256 encryption
- Encryption keys stored in AWS KMS or HashiCorp Vault
- Last-four stored separately for quick lookup
- Consider tokenization for PCI-like compliance

### 13.2 Historical Data
- Maintain full history through audit_log table
- Consider temporal tables for regulatory requirements
- Archive abandoned applications after retention period

### 13.3 Performance Optimization
- Partition audit_log by month for large deployments
- Consider read replicas for reporting queries
- Index strategy optimized for common query patterns
