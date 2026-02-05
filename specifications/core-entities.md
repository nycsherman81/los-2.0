# Core Entities - Shared Data Model Foundation

This document defines the foundational entities that are referenced across all modules. These are the "spine" of the LOS data model.

---

## 1. Tenant (Multi-Tenant Foundation)

The root entity for multi-tenancy. All data is scoped to a tenant.

```sql
CREATE TABLE tenants (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Identity
    name                    VARCHAR(255) NOT NULL,
    slug                    VARCHAR(100) NOT NULL UNIQUE,  -- URL-safe identifier
    legal_name              VARCHAR(255),

    -- Classification
    type                    tenant_type NOT NULL DEFAULT 'standard',  -- standard, enterprise, dedicated
    tier                    tenant_tier NOT NULL DEFAULT 'professional',  -- starter, professional, enterprise

    -- Configuration
    settings                JSONB NOT NULL DEFAULT '{}',
    feature_flags           JSONB NOT NULL DEFAULT '{}',
    branding                JSONB NOT NULL DEFAULT '{}',  -- logo, colors, etc.

    -- Licensing
    nmls_id                 VARCHAR(20),
    licensed_states         TEXT[] NOT NULL DEFAULT '{}',

    -- Status
    status                  tenant_status NOT NULL DEFAULT 'active',
    activated_at            TIMESTAMPTZ,
    suspended_at            TIMESTAMPTZ,
    suspension_reason       TEXT,

    -- Billing (external reference)
    billing_customer_id     VARCHAR(100),  -- Stripe customer ID

    -- Audit
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID,
    updated_by              UUID,

    -- Constraints
    CONSTRAINT tenants_slug_format CHECK (slug ~ '^[a-z0-9-]+$')
);

CREATE INDEX idx_tenants_slug ON tenants(slug);
CREATE INDEX idx_tenants_status ON tenants(status);
CREATE INDEX idx_tenants_type ON tenants(type);
```

---

## 2. User

Users belong to tenants and have roles/permissions.

```sql
CREATE TABLE users (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID NOT NULL REFERENCES tenants(id),

    -- Identity (from Auth0)
    auth_provider_id        VARCHAR(255) NOT NULL,  -- Auth0 user_id
    email                   VARCHAR(255) NOT NULL,
    email_verified          BOOLEAN NOT NULL DEFAULT FALSE,

    -- Profile
    first_name              VARCHAR(100) NOT NULL,
    last_name               VARCHAR(100) NOT NULL,
    phone                   VARCHAR(20),
    phone_verified          BOOLEAN NOT NULL DEFAULT FALSE,
    avatar_url              VARCHAR(500),

    -- Employment (for LOs)
    nmls_id                 VARCHAR(20),
    branch_id               UUID REFERENCES branches(id),
    job_title               VARCHAR(100),

    -- Preferences
    preferences             JSONB NOT NULL DEFAULT '{}',
    timezone                VARCHAR(50) NOT NULL DEFAULT 'America/New_York',
    locale                  VARCHAR(10) NOT NULL DEFAULT 'en-US',

    -- Status
    status                  user_status NOT NULL DEFAULT 'active',
    last_login_at           TIMESTAMPTZ,
    locked_at               TIMESTAMPTZ,
    lock_reason             TEXT,

    -- MFA
    mfa_enabled             BOOLEAN NOT NULL DEFAULT FALSE,
    mfa_methods             TEXT[] NOT NULL DEFAULT '{}',

    -- Audit
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID REFERENCES users(id),
    updated_by              UUID REFERENCES users(id),

    -- Constraints
    CONSTRAINT users_tenant_email_unique UNIQUE (tenant_id, email)
);

CREATE INDEX idx_users_tenant_id ON users(tenant_id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_auth_provider_id ON users(auth_provider_id);
CREATE INDEX idx_users_status ON users(status);
CREATE INDEX idx_users_branch_id ON users(branch_id);
```

---

## 3. Loan

The central entity - a mortgage loan application.

```sql
CREATE TABLE loans (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID NOT NULL REFERENCES tenants(id),

    -- Identification
    loan_number             VARCHAR(50) NOT NULL,  -- Tenant-specific loan number
    external_loan_id        VARCHAR(100),  -- External system reference

    -- Classification
    loan_purpose            loan_purpose NOT NULL,  -- purchase, refinance_rate_term, refinance_cash_out
    loan_type               loan_type NOT NULL,  -- conventional, fha, va, usda, non_qm
    product_id              UUID REFERENCES loan_products(id),
    product_code            VARCHAR(50),

    -- Non-QM Specific
    non_qm_type             non_qm_type,  -- bank_statement, dscr, asset_depletion, etc.

    -- Amounts
    loan_amount             DECIMAL(15,2) NOT NULL,
    purchase_price          DECIMAL(15,2),
    appraised_value         DECIMAL(15,2),
    estimated_value         DECIMAL(15,2),

    -- Calculated Fields
    ltv                     DECIMAL(6,4),  -- Loan-to-Value (0.8000 = 80%)
    cltv                    DECIMAL(6,4),  -- Combined LTV
    dti                     DECIMAL(6,4),  -- Debt-to-Income

    -- Rate & Terms
    interest_rate           DECIMAL(7,5),  -- 0.06500 = 6.5%
    apr                     DECIMAL(7,5),
    loan_term_months        INTEGER,  -- 360 = 30 years
    amortization_type       amortization_type,  -- fixed, arm_5_1, arm_7_1, etc.

    -- Lock Information
    lock_status             lock_status NOT NULL DEFAULT 'floating',
    lock_date               TIMESTAMPTZ,
    lock_expiration_date    TIMESTAMPTZ,
    lock_days               INTEGER,
    locked_rate             DECIMAL(7,5),

    -- Property (denormalized for query performance)
    property_id             UUID REFERENCES properties(id),
    property_address        TEXT,
    property_city           VARCHAR(100),
    property_state          CHAR(2),
    property_zip            VARCHAR(10),
    property_type           property_type,
    occupancy_type          occupancy_type,

    -- Primary Borrower (denormalized)
    primary_borrower_id     UUID REFERENCES borrowers(id),
    primary_borrower_name   VARCHAR(200),

    -- Assignment
    loan_officer_id         UUID REFERENCES users(id),
    processor_id            UUID REFERENCES users(id),
    underwriter_id          UUID REFERENCES users(id),
    closer_id               UUID REFERENCES users(id),

    -- Channel
    channel                 loan_channel NOT NULL DEFAULT 'retail',  -- retail, wholesale, correspondent
    broker_id               UUID,

    -- Workflow
    status                  loan_status NOT NULL DEFAULT 'application',
    sub_status              VARCHAR(50),
    milestone               loan_milestone NOT NULL DEFAULT 'application_received',

    -- Key Dates
    application_date        DATE NOT NULL DEFAULT CURRENT_DATE,
    disclosure_sent_date    DATE,
    disclosure_received_date DATE,
    appraisal_ordered_date  DATE,
    appraisal_received_date DATE,
    submitted_to_uw_date    DATE,
    approved_date           DATE,
    clear_to_close_date     DATE,
    closing_date            DATE,
    funding_date            DATE,

    -- AUS
    aus_type                aus_type,  -- du, lpa, manual
    aus_recommendation      aus_recommendation,
    aus_case_id             VARCHAR(50),
    aus_run_date            TIMESTAMPTZ,

    -- Compliance
    trid_application_date   DATE,
    le_sent_date            DATE,
    le_received_date        DATE,
    cd_sent_date            DATE,
    cd_received_date        DATE,

    -- HMDA
    hmda_action_type        VARCHAR(10),
    hmda_action_date        DATE,

    -- Investor
    investor_id             UUID,
    investor_loan_number    VARCHAR(50),

    -- Metadata
    source                  VARCHAR(50),  -- pos, api, import
    tags                    TEXT[] NOT NULL DEFAULT '{}',
    custom_fields           JSONB NOT NULL DEFAULT '{}',

    -- Audit
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID REFERENCES users(id),
    updated_by              UUID REFERENCES users(id),
    version                 INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT loans_tenant_loan_number_unique UNIQUE (tenant_id, loan_number)
);

-- Indexes for common queries
CREATE INDEX idx_loans_tenant_id ON loans(tenant_id);
CREATE INDEX idx_loans_status ON loans(status);
CREATE INDEX idx_loans_milestone ON loans(milestone);
CREATE INDEX idx_loans_loan_officer_id ON loans(loan_officer_id);
CREATE INDEX idx_loans_processor_id ON loans(processor_id);
CREATE INDEX idx_loans_underwriter_id ON loans(underwriter_id);
CREATE INDEX idx_loans_application_date ON loans(application_date);
CREATE INDEX idx_loans_closing_date ON loans(closing_date);
CREATE INDEX idx_loans_property_state ON loans(property_state);
CREATE INDEX idx_loans_loan_type ON loans(loan_type);
CREATE INDEX idx_loans_lock_status ON loans(lock_status);
CREATE INDEX idx_loans_primary_borrower_id ON loans(primary_borrower_id);

-- Full-text search index
CREATE INDEX idx_loans_search ON loans USING gin(
    to_tsvector('english',
        coalesce(loan_number, '') || ' ' ||
        coalesce(primary_borrower_name, '') || ' ' ||
        coalesce(property_address, '')
    )
);
```

---

## 4. Borrower

Individuals applying for the loan (borrower, co-borrower, etc.)

```sql
CREATE TABLE borrowers (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID NOT NULL REFERENCES tenants(id),
    loan_id                 UUID NOT NULL REFERENCES loans(id),

    -- Role
    borrower_type           borrower_type NOT NULL DEFAULT 'primary',  -- primary, co_borrower
    borrower_index          INTEGER NOT NULL DEFAULT 1,  -- 1, 2, 3...

    -- Identity
    first_name              VARCHAR(100) NOT NULL,
    middle_name             VARCHAR(100),
    last_name               VARCHAR(100) NOT NULL,
    suffix                  VARCHAR(20),

    -- Contact
    email                   VARCHAR(255),
    phone_home              VARCHAR(20),
    phone_cell              VARCHAR(20),
    phone_work              VARCHAR(20),
    preferred_contact       preferred_contact_method DEFAULT 'email',

    -- Demographics (HMDA)
    date_of_birth           DATE,
    ssn_encrypted           BYTEA,  -- Encrypted SSN
    ssn_last_four           CHAR(4),  -- For display
    citizenship_status      citizenship_status,
    marital_status          marital_status,
    dependents_count        INTEGER DEFAULT 0,
    dependents_ages         TEXT,

    -- HMDA Demographics (optional, self-reported)
    ethnicity               TEXT[],
    race                    TEXT[],
    sex                     VARCHAR(20),

    -- Residency
    current_address_id      UUID REFERENCES addresses(id),
    mailing_address_id      UUID REFERENCES addresses(id),
    years_at_address        DECIMAL(4,2),
    housing_type            housing_type,  -- own, rent, living_rent_free
    monthly_rent            DECIMAL(10,2),

    -- Employment (current)
    employment_status       employment_status,
    employer_name           VARCHAR(200),
    employer_phone          VARCHAR(20),
    job_title               VARCHAR(100),
    years_employed          DECIMAL(4,2),
    months_employed         INTEGER,
    self_employed           BOOLEAN DEFAULT FALSE,

    -- Income (monthly)
    base_income             DECIMAL(12,2),
    overtime_income         DECIMAL(12,2),
    bonus_income            DECIMAL(12,2),
    commission_income       DECIMAL(12,2),
    self_employment_income  DECIMAL(12,2),
    rental_income           DECIMAL(12,2),
    other_income            DECIMAL(12,2),
    total_income            DECIMAL(12,2),  -- Calculated

    -- Credit
    credit_score            INTEGER,
    credit_score_date       DATE,
    credit_ref_number       VARCHAR(50),

    -- Assets
    total_assets            DECIMAL(15,2),

    -- Liabilities
    total_liabilities       DECIMAL(15,2),

    -- Declarations (1003 Section)
    declarations            JSONB NOT NULL DEFAULT '{}',

    -- E-Consent
    econsent_given          BOOLEAN DEFAULT FALSE,
    econsent_date           TIMESTAMPTZ,
    econsent_ip             INET,

    -- Verification Status
    identity_verified       BOOLEAN DEFAULT FALSE,
    income_verified         BOOLEAN DEFAULT FALSE,
    employment_verified     BOOLEAN DEFAULT FALSE,
    assets_verified         BOOLEAN DEFAULT FALSE,

    -- Portal Access
    portal_user_id          UUID,  -- If borrower has portal access

    -- Audit
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID REFERENCES users(id),
    updated_by              UUID REFERENCES users(id)
);

CREATE INDEX idx_borrowers_tenant_id ON borrowers(tenant_id);
CREATE INDEX idx_borrowers_loan_id ON borrowers(loan_id);
CREATE INDEX idx_borrowers_email ON borrowers(email);
CREATE INDEX idx_borrowers_ssn_last_four ON borrowers(ssn_last_four);
CREATE INDEX idx_borrowers_borrower_type ON borrowers(borrower_type);
```

---

## 5. Property

The real estate securing the loan.

```sql
CREATE TABLE properties (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID NOT NULL REFERENCES tenants(id),
    loan_id                 UUID NOT NULL REFERENCES loans(id),

    -- Address
    street_address          VARCHAR(255) NOT NULL,
    unit_number             VARCHAR(50),
    city                    VARCHAR(100) NOT NULL,
    state                   CHAR(2) NOT NULL,
    zip_code                VARCHAR(10) NOT NULL,
    county                  VARCHAR(100),
    country                 CHAR(2) NOT NULL DEFAULT 'US',

    -- Geocoding
    latitude                DECIMAL(10,7),
    longitude               DECIMAL(10,7),
    geocode_accuracy        VARCHAR(20),
    census_tract            VARCHAR(20),
    msa_code                VARCHAR(10),

    -- Classification
    property_type           property_type NOT NULL,
    occupancy_type          occupancy_type NOT NULL,
    number_of_units         INTEGER NOT NULL DEFAULT 1,

    -- Construction
    year_built              INTEGER,
    construction_type       VARCHAR(50),
    stories                 INTEGER,
    square_feet             INTEGER,
    lot_size_sqft           INTEGER,
    lot_size_acres          DECIMAL(10,4),

    -- Features
    bedrooms                INTEGER,
    bathrooms               DECIMAL(3,1),
    garage_spaces           INTEGER,
    pool                    BOOLEAN DEFAULT FALSE,
    hoa                     BOOLEAN DEFAULT FALSE,

    -- HOA
    hoa_name                VARCHAR(200),
    hoa_monthly_fee         DECIMAL(10,2),
    hoa_phone               VARCHAR(20),

    -- Valuation
    purchase_price          DECIMAL(15,2),
    appraised_value         DECIMAL(15,2),
    estimated_value         DECIMAL(15,2),
    avm_value               DECIMAL(15,2),
    avm_date                DATE,

    -- Appraisal
    appraisal_id            UUID,
    appraisal_date          DATE,
    appraiser_name          VARCHAR(200),
    appraiser_license       VARCHAR(50),

    -- Title
    legal_description       TEXT,
    parcel_number           VARCHAR(100),
    title_vesting           VARCHAR(200),

    -- Flood
    flood_zone              VARCHAR(10),
    flood_zone_date         DATE,
    flood_insurance_required BOOLEAN DEFAULT FALSE,

    -- Hazard
    in_special_hazard_area  BOOLEAN DEFAULT FALSE,
    hazard_type             VARCHAR(50),

    -- Investment Property (if applicable)
    rental_income_monthly   DECIMAL(10,2),
    market_rent             DECIMAL(10,2),
    vacancy_factor          DECIMAL(5,4),

    -- Audit
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID REFERENCES users(id),
    updated_by              UUID REFERENCES users(id)
);

CREATE INDEX idx_properties_tenant_id ON properties(tenant_id);
CREATE INDEX idx_properties_loan_id ON properties(loan_id);
CREATE INDEX idx_properties_state ON properties(state);
CREATE INDEX idx_properties_zip_code ON properties(zip_code);
CREATE INDEX idx_properties_property_type ON properties(property_type);
```

---

## 6. Address (Reusable)

Normalized address entity for all address references.

```sql
CREATE TABLE addresses (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID NOT NULL REFERENCES tenants(id),

    -- Address Fields
    street_line_1           VARCHAR(255) NOT NULL,
    street_line_2           VARCHAR(255),
    city                    VARCHAR(100) NOT NULL,
    state                   CHAR(2) NOT NULL,
    zip_code                VARCHAR(10) NOT NULL,
    county                  VARCHAR(100),
    country                 CHAR(2) NOT NULL DEFAULT 'US',

    -- Standardized (from address verification)
    is_verified             BOOLEAN DEFAULT FALSE,
    verified_at             TIMESTAMPTZ,
    standardized_address    JSONB,  -- Full standardized response

    -- Geocoding
    latitude                DECIMAL(10,7),
    longitude               DECIMAL(10,7),

    -- Audit
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_addresses_tenant_id ON addresses(tenant_id);
CREATE INDEX idx_addresses_zip_code ON addresses(zip_code);
```

---

## 7. Branch

Physical office locations within a tenant.

```sql
CREATE TABLE branches (
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID NOT NULL REFERENCES tenants(id),

    -- Identity
    name                    VARCHAR(200) NOT NULL,
    code                    VARCHAR(50),
    nmls_id                 VARCHAR(20),

    -- Address
    address_id              UUID REFERENCES addresses(id),

    -- Contact
    phone                   VARCHAR(20),
    fax                     VARCHAR(20),
    email                   VARCHAR(255),

    -- Management
    manager_id              UUID REFERENCES users(id),

    -- Status
    status                  branch_status NOT NULL DEFAULT 'active',

    -- Audit
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID REFERENCES users(id),
    updated_by              UUID REFERENCES users(id)
);

CREATE INDEX idx_branches_tenant_id ON branches(tenant_id);
CREATE INDEX idx_branches_status ON branches(status);
```

---

## Relationships Summary

```
Tenant (1) ──────────┬──── (M) Users
                     ├──── (M) Branches
                     ├──── (M) Loans
                     │           │
                     │           ├──── (M) Borrowers
                     │           ├──── (1) Property
                     │           └──── (M) Documents
                     │
                     └──── (M) Addresses (shared)
```

---

## Standard Audit Fields

All entities MUST include these audit fields:

```sql
-- Standard audit columns (add to every table)
created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
created_by              UUID REFERENCES users(id),
updated_by              UUID REFERENCES users(id)

-- For entities requiring version tracking:
version                 INTEGER NOT NULL DEFAULT 1

-- Trigger for updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';
```

---

## Soft Delete Pattern

For entities that should never be hard-deleted:

```sql
-- Add to tables requiring soft delete
deleted_at              TIMESTAMPTZ,
deleted_by              UUID REFERENCES users(id),

-- Index for filtering deleted records
CREATE INDEX idx_[table]_deleted_at ON [table](deleted_at) WHERE deleted_at IS NULL;
```

---

## Multi-Tenant Query Pattern

ALL queries must be scoped by tenant_id:

```sql
-- Example: Get loans for a tenant
SELECT * FROM loans
WHERE tenant_id = $1
  AND deleted_at IS NULL
ORDER BY created_at DESC;

-- Row Level Security (RLS) policy
ALTER TABLE loans ENABLE ROW LEVEL SECURITY;

CREATE POLICY loans_tenant_isolation ON loans
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```
