# Module 03: Loan Product & Pricing Engine - Data Model

## Document Control
- **Version**: 1.0.0
- **Last Updated**: 2025-01-15
- **Owner**: Product & Pricing Team
- **Classification**: Highly Confidential - Proprietary IP

## Overview

The Pricing Engine data model supports multi-investor loan pricing, product eligibility determination, rate lock management, and best execution analysis. This module is central to competitive positioning and profitability.

---

## Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                              PRODUCT & PRICING DATA MODEL                                │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│  ┌─────────────────┐       ┌──────────────────────┐       ┌─────────────────────┐       │
│  │   investors     │───1:N─│  investor_products   │───N:1─│   loan_products     │       │
│  └─────────────────┘       └──────────────────────┘       └─────────────────────┘       │
│          │                           │                              │                    │
│          │                           │                              │                    │
│          │                 ┌─────────┴─────────┐                    │                    │
│          │                 │                   │                    │                    │
│          ▼                 ▼                   ▼                    ▼                    │
│  ┌─────────────────┐  ┌──────────────┐  ┌─────────────────┐  ┌──────────────────────┐   │
│  │  rate_sheets    │  │ rate_sheet_  │  │ price_          │  │ product_eligibility_ │   │
│  │                 │──│ rows         │  │ adjustments     │  │ rules                │   │
│  └─────────────────┘  └──────────────┘  └─────────────────┘  └──────────────────────┘   │
│          │                                      │                                        │
│          │                                      │                                        │
│          │                            ┌─────────┴──────────┐                            │
│          │                            │                    │                            │
│          ▼                            ▼                    ▼                            │
│  ┌─────────────────┐           ┌─────────────────┐  ┌──────────────────┐               │
│  │  rate_locks     │───────────│ adjustment_     │  │ adjustment_      │               │
│  │                 │           │ categories      │  │ matrices         │               │
│  └─────────────────┘           └─────────────────┘  └──────────────────┘               │
│          │                                                                              │
│          │                                                                              │
│    ┌─────┴──────┐                                                                       │
│    │            │                                                                       │
│    ▼            ▼                                                                       │
│  ┌──────────┐  ┌──────────────┐       ┌─────────────────────┐                          │
│  │ lock_    │  │ lock_        │       │ margin_             │                          │
│  │ history  │  │ extensions   │       │ configurations      │                          │
│  └──────────┘  └──────────────┘       └─────────────────────┘                          │
│                                                 │                                        │
│                                                 │                                        │
│                                                 ▼                                        │
│                                       ┌─────────────────────┐                           │
│                                       │ best_execution_     │                           │
│                                       │ results             │                           │
│                                       └─────────────────────┘                           │
│                                                                                          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Core Tables

### 1. loan_products

Master product definition table containing all loan product configurations.

```sql
CREATE TABLE loan_products (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Product Identification
    product_code VARCHAR(50) NOT NULL UNIQUE,
    product_name VARCHAR(255) NOT NULL,
    display_name VARCHAR(255) NOT NULL,
    description TEXT,

    -- Product Classification
    product_category VARCHAR(50) NOT NULL,
    -- Values: 'CONVENTIONAL', 'NON_QM', 'JUMBO', 'FHA', 'VA', 'USDA'

    product_type VARCHAR(50) NOT NULL,
    -- Values: 'CONFORMING', 'HIGH_BALANCE', 'BANK_STATEMENT', 'DSCR',
    --         'ASSET_DEPLETION', 'ASSET_QUALIFIER', 'JUMBO_PRIME', 'JUMBO_NON_QM'

    loan_purpose_allowed VARCHAR(50)[] NOT NULL DEFAULT ARRAY['PURCHASE', 'RATE_TERM_REFINANCE', 'CASH_OUT_REFINANCE'],

    -- Amortization Settings
    amortization_types VARCHAR(50)[] NOT NULL,
    -- Values: 'FIXED', 'ARM_5_1', 'ARM_7_1', 'ARM_10_1', 'INTEREST_ONLY'

    term_months INTEGER[] NOT NULL DEFAULT ARRAY[360, 300, 240, 180, 120],

    interest_only_allowed BOOLEAN NOT NULL DEFAULT false,
    interest_only_term_months INTEGER,

    -- Rate Type
    rate_type VARCHAR(20) NOT NULL,
    -- Values: 'FIXED', 'ADJUSTABLE'

    -- ARM Parameters (if applicable)
    arm_index_type VARCHAR(50),
    -- Values: 'SOFR', 'PRIME', 'CMT_1YR', 'CMT_5YR'

    arm_margin DECIMAL(6,4),
    arm_initial_cap DECIMAL(5,3),
    arm_periodic_cap DECIMAL(5,3),
    arm_lifetime_cap DECIMAL(5,3),
    arm_floor DECIMAL(6,4),
    arm_lookback_days INTEGER,
    arm_rate_adjustment_frequency_months INTEGER,

    -- Loan Amount Limits
    min_loan_amount DECIMAL(14,2) NOT NULL,
    max_loan_amount DECIMAL(14,2) NOT NULL,
    conforming_limit_applies BOOLEAN NOT NULL DEFAULT true,
    high_balance_eligible BOOLEAN NOT NULL DEFAULT false,

    -- LTV/CLTV Limits
    max_ltv DECIMAL(6,3) NOT NULL,
    max_cltv DECIMAL(6,3) NOT NULL,
    max_hcltv DECIMAL(6,3),
    min_ltv DECIMAL(6,3) DEFAULT 0,

    -- Credit Requirements
    min_credit_score INTEGER NOT NULL,
    min_credit_score_avm INTEGER,
    credit_score_type VARCHAR(50) NOT NULL DEFAULT 'FICO_CLASSIC',
    -- Values: 'FICO_CLASSIC', 'FICO_10', 'FICO_10T', 'VANTAGE_3'

    -- DTI Requirements
    max_dti_front DECIMAL(5,2),
    max_dti_back DECIMAL(5,2) NOT NULL,
    max_dti_with_compensating_factors DECIMAL(5,2),

    -- Property Requirements
    property_types_allowed VARCHAR(50)[] NOT NULL,
    -- Values: 'SFR', 'CONDO', 'TOWNHOUSE', 'PUD', '2_UNIT', '3_UNIT', '4_UNIT',
    --         'MANUFACTURED', 'COOP', 'MIXED_USE'

    occupancy_types_allowed VARCHAR(50)[] NOT NULL,
    -- Values: 'PRIMARY', 'SECONDARY', 'INVESTMENT'

    -- Geographic Restrictions
    allowed_states VARCHAR(2)[] DEFAULT NULL, -- NULL means all states
    excluded_states VARCHAR(2)[] DEFAULT ARRAY[]::VARCHAR[],
    excluded_counties JSONB DEFAULT '[]',

    -- Non-QM Specific Fields
    non_qm_doc_types VARCHAR(50)[],
    -- Values: 'FULL_DOC', 'BANK_STATEMENT_12MO', 'BANK_STATEMENT_24MO',
    --         'ASSET_DEPLETION', 'ASSET_QUALIFIER', 'DSCR_ONLY', '1099_ONLY',
    --         'PROFIT_LOSS', 'VOE_ONLY', 'CPA_LETTER'

    bank_statement_months_required INTEGER,
    min_dscr DECIMAL(5,3),
    asset_depletion_divisor INTEGER,
    asset_qualifier_min_months INTEGER,

    -- Documentation Requirements
    documentation_level VARCHAR(50) NOT NULL DEFAULT 'FULL',
    -- Values: 'FULL', 'REDUCED', 'ALTERNATIVE', 'STREAMLINED'

    income_documentation_required VARCHAR(50)[] NOT NULL,
    asset_documentation_required VARCHAR(50)[] NOT NULL,

    -- Special Features
    allows_non_warrantable_condo BOOLEAN NOT NULL DEFAULT false,
    allows_condotel BOOLEAN NOT NULL DEFAULT false,
    allows_rural_property BOOLEAN NOT NULL DEFAULT true,
    allows_acreage_over_10 BOOLEAN NOT NULL DEFAULT false,
    max_acreage DECIMAL(8,2),
    allows_manufactured_home BOOLEAN NOT NULL DEFAULT false,
    allows_leasehold BOOLEAN NOT NULL DEFAULT false,
    allows_foreign_national BOOLEAN NOT NULL DEFAULT false,
    allows_itin BOOLEAN NOT NULL DEFAULT false,
    allows_first_time_homebuyer BOOLEAN NOT NULL DEFAULT true,
    allows_gift_funds BOOLEAN NOT NULL DEFAULT true,
    gift_funds_restrictions JSONB,
    allows_dpa BOOLEAN NOT NULL DEFAULT true,

    -- Reserves Requirements
    min_reserves_months INTEGER NOT NULL DEFAULT 2,
    min_reserves_months_investment INTEGER,
    reserve_calculation_method VARCHAR(50) NOT NULL DEFAULT 'PITIA',
    -- Values: 'PITIA', 'PITIA_ALL_PROPERTIES', 'MORTGAGE_PAYMENTS'

    -- Prepayment Penalty
    prepayment_penalty_allowed BOOLEAN NOT NULL DEFAULT false,
    prepayment_penalty_terms JSONB,
    -- Structure: {"options": [{"term_months": 12, "type": "HARD"}, ...]}

    -- MI Requirements
    mi_required BOOLEAN NOT NULL DEFAULT true,
    mi_required_ltv_threshold DECIMAL(6,3) DEFAULT 80.000,
    mi_cancellation_ltv DECIMAL(6,3) DEFAULT 78.000,
    lpmi_allowed BOOLEAN NOT NULL DEFAULT true,

    -- Escrow Requirements
    escrow_required BOOLEAN NOT NULL DEFAULT true,
    escrow_waiver_ltv_max DECIMAL(6,3),
    escrow_waiver_fee DECIMAL(10,2),

    -- Agency Specific
    fannie_eligible BOOLEAN NOT NULL DEFAULT false,
    freddie_eligible BOOLEAN NOT NULL DEFAULT false,
    fannie_product_code VARCHAR(50),
    freddie_product_code VARCHAR(50),

    -- Pricing Flags
    eligible_for_best_execution BOOLEAN NOT NULL DEFAULT true,
    pricing_tier VARCHAR(50) DEFAULT 'STANDARD',
    -- Values: 'PREFERRED', 'STANDARD', 'SUBPRIME'

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    -- Values: 'ACTIVE', 'INACTIVE', 'SUNSET', 'PILOT'

    effective_date DATE NOT NULL,
    expiration_date DATE,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by UUID NOT NULL REFERENCES users(id),
    version INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_loan_amount_range CHECK (max_loan_amount >= min_loan_amount),
    CONSTRAINT chk_ltv_range CHECK (max_ltv >= min_ltv AND max_ltv <= 100),
    CONSTRAINT chk_cltv_range CHECK (max_cltv <= 125),
    CONSTRAINT chk_dti_range CHECK (max_dti_back <= 65),
    CONSTRAINT chk_credit_score_range CHECK (min_credit_score BETWEEN 300 AND 850),
    CONSTRAINT chk_dates CHECK (expiration_date IS NULL OR expiration_date > effective_date),
    CONSTRAINT chk_arm_params CHECK (
        rate_type != 'ADJUSTABLE' OR
        (arm_index_type IS NOT NULL AND arm_margin IS NOT NULL)
    )
);

-- Indexes
CREATE INDEX idx_loan_products_category ON loan_products(product_category);
CREATE INDEX idx_loan_products_type ON loan_products(product_type);
CREATE INDEX idx_loan_products_status ON loan_products(status);
CREATE INDEX idx_loan_products_effective ON loan_products(effective_date, expiration_date);
CREATE INDEX idx_loan_products_code ON loan_products(product_code);
CREATE INDEX idx_loan_products_fannie ON loan_products(fannie_eligible) WHERE fannie_eligible = true;
CREATE INDEX idx_loan_products_freddie ON loan_products(freddie_eligible) WHERE freddie_eligible = true;

-- Full text search
CREATE INDEX idx_loan_products_search ON loan_products
    USING gin(to_tsvector('english', product_name || ' ' || COALESCE(description, '')));
```

### 2. product_eligibility_rules

Granular eligibility rules with matrix-style conditions for complex product qualification.

```sql
CREATE TABLE product_eligibility_rules (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent Product
    product_id UUID NOT NULL REFERENCES loan_products(id) ON DELETE CASCADE,

    -- Rule Identification
    rule_code VARCHAR(100) NOT NULL,
    rule_name VARCHAR(255) NOT NULL,
    rule_description TEXT,

    -- Rule Priority (lower = evaluated first)
    priority INTEGER NOT NULL DEFAULT 100,

    -- Rule Type
    rule_type VARCHAR(50) NOT NULL,
    -- Values: 'ELIGIBILITY', 'RESTRICTION', 'REQUIREMENT', 'OVERRIDE'

    -- Condition Structure (JSONB for flexibility)
    conditions JSONB NOT NULL,
    /*
    Structure:
    {
        "operator": "AND" | "OR",
        "conditions": [
            {
                "field": "loan_amount",
                "operator": "BETWEEN",
                "value": [100000, 750000]
            },
            {
                "field": "credit_score",
                "operator": ">=",
                "value": 680
            },
            {
                "field": "property_type",
                "operator": "IN",
                "value": ["SFR", "CONDO", "PUD"]
            },
            {
                "field": "ltv",
                "operator": "<=",
                "value": 80
            },
            {
                "nested": {
                    "operator": "OR",
                    "conditions": [...]
                }
            }
        ]
    }
    */

    -- Available fields for conditions:
    -- loan_amount, ltv, cltv, credit_score, dti_front, dti_back, property_type,
    -- occupancy_type, loan_purpose, amortization_type, term_months, state,
    -- county, units, reserves_months, first_time_buyer, citizenship_status,
    -- income_type, asset_type, bank_statement_months, dscr, employment_months,
    -- self_employed, bankruptcy_months_ago, foreclosure_months_ago,
    -- subordinate_financing, gift_funds_percent, interest_only

    -- Action when rule matches
    action_type VARCHAR(50) NOT NULL,
    -- Values: 'ALLOW', 'DENY', 'REQUIRE_CONDITION', 'APPLY_RESTRICTION', 'WARN'

    action_message TEXT,
    action_code VARCHAR(50),

    -- Override Limits (for REQUIRE_CONDITION or APPLY_RESTRICTION)
    override_field VARCHAR(100),
    override_value JSONB,

    -- Documentation Requirements when rule triggers
    required_documents VARCHAR(50)[],
    required_conditions TEXT[],

    -- Status
    is_active BOOLEAN NOT NULL DEFAULT true,
    effective_date DATE NOT NULL,
    expiration_date DATE,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by UUID NOT NULL REFERENCES users(id),

    -- Constraints
    CONSTRAINT uk_product_rule_code UNIQUE (product_id, rule_code),
    CONSTRAINT chk_dates CHECK (expiration_date IS NULL OR expiration_date > effective_date)
);

-- Indexes
CREATE INDEX idx_eligibility_rules_product ON product_eligibility_rules(product_id);
CREATE INDEX idx_eligibility_rules_active ON product_eligibility_rules(is_active, effective_date);
CREATE INDEX idx_eligibility_rules_type ON product_eligibility_rules(rule_type);
CREATE INDEX idx_eligibility_rules_priority ON product_eligibility_rules(product_id, priority);
CREATE INDEX idx_eligibility_rules_conditions ON product_eligibility_rules USING gin(conditions);
```

### 3. investors

Investor/channel partner master table.

```sql
CREATE TABLE investors (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Investor Identification
    investor_code VARCHAR(50) NOT NULL UNIQUE,
    investor_name VARCHAR(255) NOT NULL,
    legal_name VARCHAR(255) NOT NULL,
    dba_name VARCHAR(255),

    -- Investor Type
    investor_type VARCHAR(50) NOT NULL,
    -- Values: 'GSE', 'BANK', 'CORRESPONDENT', 'AGGREGATOR', 'PRIVATE', 'PORTFOLIO'

    -- Agency Flags
    is_fannie_seller BOOLEAN NOT NULL DEFAULT false,
    fannie_seller_number VARCHAR(20),
    is_freddie_seller BOOLEAN NOT NULL DEFAULT false,
    freddie_seller_number VARCHAR(20),
    is_ginnie_issuer BOOLEAN NOT NULL DEFAULT false,
    ginnie_issuer_number VARCHAR(20),

    -- Contact Information
    primary_contact_name VARCHAR(255),
    primary_contact_email VARCHAR(255),
    primary_contact_phone VARCHAR(20),
    lock_desk_email VARCHAR(255),
    lock_desk_phone VARCHAR(20),

    -- Integration Settings
    pricing_feed_type VARCHAR(50),
    -- Values: 'OPTIMAL_BLUE', 'POLLY', 'DIRECT_API', 'MANUAL', 'SFTP'

    pricing_feed_url VARCHAR(500),
    pricing_feed_credentials_vault_key VARCHAR(255),
    lock_submission_type VARCHAR(50),
    -- Values: 'API', 'PORTAL', 'EMAIL', 'MANUAL'

    lock_submission_url VARCHAR(500),

    -- Delivery Requirements
    delivery_method VARCHAR(50) NOT NULL DEFAULT 'ELECTRONIC',
    -- Values: 'ELECTRONIC', 'PHYSICAL', 'BOTH'

    stacking_order_template_id UUID,

    -- SLA Settings
    commitment_response_hours INTEGER DEFAULT 24,
    funding_sla_days INTEGER DEFAULT 3,

    -- Financial Settings
    wire_instructions JSONB,
    funding_account_info JSONB COMMENT 'Encrypted',

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    -- Values: 'ACTIVE', 'INACTIVE', 'SUSPENDED', 'PENDING_APPROVAL'

    approval_date DATE,
    approved_by UUID REFERENCES users(id),

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by UUID NOT NULL REFERENCES users(id)
);

-- Indexes
CREATE INDEX idx_investors_type ON investors(investor_type);
CREATE INDEX idx_investors_status ON investors(status);
CREATE INDEX idx_investors_code ON investors(investor_code);
CREATE INDEX idx_investors_fannie ON investors(is_fannie_seller) WHERE is_fannie_seller = true;
CREATE INDEX idx_investors_freddie ON investors(is_freddie_seller) WHERE is_freddie_seller = true;
```

### 4. investor_products

Maps internal products to investor product codes and tracks investor-specific requirements.

```sql
CREATE TABLE investor_products (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    investor_id UUID NOT NULL REFERENCES investors(id),
    product_id UUID NOT NULL REFERENCES loan_products(id),

    -- Investor Product Mapping
    investor_product_code VARCHAR(100) NOT NULL,
    investor_product_name VARCHAR(255),

    -- Investor-Specific Limits (overrides product defaults)
    max_loan_amount_override DECIMAL(14,2),
    max_ltv_override DECIMAL(6,3),
    max_cltv_override DECIMAL(6,3),
    min_credit_score_override INTEGER,
    max_dti_override DECIMAL(5,2),

    -- Investor-Specific Requirements
    additional_requirements JSONB,
    excluded_states VARCHAR(2)[],
    excluded_property_types VARCHAR(50)[],

    -- Commitment/Lock Settings
    min_lock_days INTEGER NOT NULL DEFAULT 15,
    max_lock_days INTEGER NOT NULL DEFAULT 90,
    lock_day_options INTEGER[] NOT NULL DEFAULT ARRAY[15, 30, 45, 60, 75, 90],

    -- Extension Settings
    extension_allowed BOOLEAN NOT NULL DEFAULT true,
    max_extension_days INTEGER DEFAULT 30,
    extension_fee_per_day DECIMAL(6,4),
    max_extensions_allowed INTEGER DEFAULT 2,

    -- Relock Settings
    relock_allowed BOOLEAN NOT NULL DEFAULT true,
    relock_worse_case_pricing BOOLEAN NOT NULL DEFAULT true,
    relock_fee DECIMAL(6,4),

    -- SRP/Compensation Settings
    base_srp DECIMAL(6,4),
    srp_adjustments JSONB,
    max_lender_credit DECIMAL(6,4),

    -- Delivery Requirements
    delivery_tolerance_days INTEGER DEFAULT 5,
    mandatory_delivery BOOLEAN NOT NULL DEFAULT false,
    pair_off_fee DECIMAL(6,4),

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    effective_date DATE NOT NULL,
    expiration_date DATE,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by UUID NOT NULL REFERENCES users(id),

    -- Constraints
    CONSTRAINT uk_investor_product UNIQUE (investor_id, product_id, effective_date),
    CONSTRAINT chk_lock_days CHECK (max_lock_days >= min_lock_days)
);

-- Indexes
CREATE INDEX idx_investor_products_investor ON investor_products(investor_id);
CREATE INDEX idx_investor_products_product ON investor_products(product_id);
CREATE INDEX idx_investor_products_status ON investor_products(status);
CREATE INDEX idx_investor_products_effective ON investor_products(effective_date, expiration_date);
CREATE INDEX idx_investor_products_code ON investor_products(investor_product_code);
```

### 5. rate_sheets

Rate sheet header containing metadata about imported/configured rate data.

```sql
CREATE TABLE rate_sheets (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Rate Sheet Identification
    rate_sheet_id VARCHAR(100) NOT NULL,
    rate_sheet_name VARCHAR(255) NOT NULL,

    -- Source Information
    investor_id UUID NOT NULL REFERENCES investors(id),
    source_type VARCHAR(50) NOT NULL,
    -- Values: 'OPTIMAL_BLUE', 'POLLY', 'DIRECT_IMPORT', 'MANUAL_ENTRY', 'API_FEED'

    source_reference VARCHAR(255),
    source_timestamp TIMESTAMP WITH TIME ZONE,

    -- Effective Period
    effective_date DATE NOT NULL,
    effective_time TIME WITH TIME ZONE NOT NULL,
    expiration_date DATE,
    expiration_time TIME WITH TIME ZONE,

    -- Rate Sheet Type
    sheet_type VARCHAR(50) NOT NULL DEFAULT 'STANDARD',
    -- Values: 'STANDARD', 'PROMOTION', 'SPECIAL', 'BULK', 'RETENTION'

    -- Market Conditions (at time of sheet)
    market_date DATE NOT NULL,
    treasury_10yr DECIMAL(6,4),
    mortgage_rate_index DECIMAL(6,4),

    -- Products Covered
    product_ids UUID[] NOT NULL,

    -- Lock Period Options
    lock_periods INTEGER[] NOT NULL DEFAULT ARRAY[15, 30, 45, 60],

    -- Import Statistics
    total_rows INTEGER,
    products_count INTEGER,
    import_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    -- Values: 'PENDING', 'PROCESSING', 'COMPLETED', 'FAILED', 'PARTIAL'

    import_errors JSONB,
    import_warnings JSONB,

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    -- Values: 'ACTIVE', 'SUPERSEDED', 'EXPIRED', 'WITHDRAWN'

    superseded_by UUID REFERENCES rate_sheets(id),

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by UUID NOT NULL REFERENCES users(id),

    -- Constraints
    CONSTRAINT uk_rate_sheet UNIQUE (investor_id, rate_sheet_id, effective_date)
);

-- Indexes
CREATE INDEX idx_rate_sheets_investor ON rate_sheets(investor_id);
CREATE INDEX idx_rate_sheets_effective ON rate_sheets(effective_date, effective_time);
CREATE INDEX idx_rate_sheets_status ON rate_sheets(status);
CREATE INDEX idx_rate_sheets_market_date ON rate_sheets(market_date);
CREATE INDEX idx_rate_sheets_products ON rate_sheets USING gin(product_ids);
CREATE INDEX idx_rate_sheets_import_status ON rate_sheets(import_status);

-- Partial index for active sheets
CREATE INDEX idx_rate_sheets_active ON rate_sheets(investor_id, effective_date)
    WHERE status = 'ACTIVE';
```

### 6. rate_sheet_rows

Individual rate/price combinations from rate sheets.

```sql
CREATE TABLE rate_sheet_rows (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent Rate Sheet
    rate_sheet_id UUID NOT NULL REFERENCES rate_sheets(id) ON DELETE CASCADE,

    -- Product Reference
    investor_product_id UUID NOT NULL REFERENCES investor_products(id),

    -- Rate Information
    note_rate DECIMAL(7,5) NOT NULL,

    -- Lock Period Prices (stored as basis points, positive = rebate, negative = cost)
    -- Example: 100 = 1.000 rebate, -50 = 0.500 cost
    price_15_day DECIMAL(8,4),
    price_20_day DECIMAL(8,4),
    price_30_day DECIMAL(8,4),
    price_45_day DECIMAL(8,4),
    price_60_day DECIMAL(8,4),
    price_75_day DECIMAL(8,4),
    price_90_day DECIMAL(8,4),
    price_120_day DECIMAL(8,4),

    -- Extended Lock Prices (for forward commitments)
    price_150_day DECIMAL(8,4),
    price_180_day DECIMAL(8,4),

    -- Base Price Components
    base_price DECIMAL(8,4) NOT NULL,
    par_rate_indicator BOOLEAN NOT NULL DEFAULT false,

    -- ARM Specific (if applicable)
    arm_margin DECIMAL(6,4),
    arm_index_value DECIMAL(6,4),
    arm_fully_indexed_rate DECIMAL(7,5),

    -- Rate Tier/Bucket
    rate_tier VARCHAR(50),
    -- Values: 'PAR', 'ABOVE_PAR', 'BELOW_PAR', 'DEEP_DISCOUNT'

    -- Status
    is_active BOOLEAN NOT NULL DEFAULT true,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    -- Constraints
    CONSTRAINT chk_note_rate CHECK (note_rate BETWEEN 0 AND 20),
    CONSTRAINT chk_price_range CHECK (base_price BETWEEN -1000 AND 1000)
);

-- Indexes
CREATE INDEX idx_rate_rows_sheet ON rate_sheet_rows(rate_sheet_id);
CREATE INDEX idx_rate_rows_product ON rate_sheet_rows(investor_product_id);
CREATE INDEX idx_rate_rows_rate ON rate_sheet_rows(note_rate);
CREATE INDEX idx_rate_rows_active ON rate_sheet_rows(is_active) WHERE is_active = true;
CREATE INDEX idx_rate_rows_par ON rate_sheet_rows(par_rate_indicator) WHERE par_rate_indicator = true;

-- Composite index for pricing lookups
CREATE INDEX idx_rate_rows_lookup ON rate_sheet_rows(rate_sheet_id, investor_product_id, note_rate);

-- Partitioning by rate_sheet_id for large datasets
-- Note: Implement partitioning strategy based on volume
```

### 7. adjustment_categories

Categories for price adjustments (LLPAs, market adjustments, etc.).

```sql
CREATE TABLE adjustment_categories (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Category Identification
    category_code VARCHAR(50) NOT NULL UNIQUE,
    category_name VARCHAR(255) NOT NULL,
    description TEXT,

    -- Category Type
    category_type VARCHAR(50) NOT NULL,
    -- Values: 'LLPA', 'MARKET', 'RISK', 'FEATURE', 'COMPLIANCE', 'CUSTOM'

    -- Application Order (lower = applied first)
    application_order INTEGER NOT NULL,

    -- Source
    source VARCHAR(50) NOT NULL,
    -- Values: 'AGENCY', 'INVESTOR', 'LENDER', 'MARKET'

    -- Applies To
    applies_to_conventional BOOLEAN NOT NULL DEFAULT true,
    applies_to_non_qm BOOLEAN NOT NULL DEFAULT true,
    applies_to_jumbo BOOLEAN NOT NULL DEFAULT true,
    applies_to_government BOOLEAN NOT NULL DEFAULT false,

    -- Behavior
    is_additive BOOLEAN NOT NULL DEFAULT true, -- vs multiplicative
    is_mandatory BOOLEAN NOT NULL DEFAULT true,
    can_be_waived BOOLEAN NOT NULL DEFAULT false,
    waiver_requires_approval BOOLEAN NOT NULL DEFAULT true,

    -- Display
    display_on_le BOOLEAN NOT NULL DEFAULT true,
    display_name_le VARCHAR(255),

    -- Status
    is_active BOOLEAN NOT NULL DEFAULT true,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by UUID NOT NULL REFERENCES users(id)
);

-- Indexes
CREATE INDEX idx_adj_categories_type ON adjustment_categories(category_type);
CREATE INDEX idx_adj_categories_order ON adjustment_categories(application_order);
CREATE INDEX idx_adj_categories_active ON adjustment_categories(is_active);
```

### 8. price_adjustments

Price adjustments (LLPAs) with matrix-style conditions.

```sql
CREATE TABLE price_adjustments (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Adjustment Identification
    adjustment_code VARCHAR(100) NOT NULL,
    adjustment_name VARCHAR(255) NOT NULL,
    description TEXT,

    -- Category
    category_id UUID NOT NULL REFERENCES adjustment_categories(id),

    -- Scope
    investor_id UUID REFERENCES investors(id), -- NULL = applies to all
    product_id UUID REFERENCES loan_products(id), -- NULL = applies to all products

    -- Adjustment Type
    adjustment_type VARCHAR(50) NOT NULL,
    -- Values: 'FIXED', 'MATRIX', 'FORMULA', 'TIERED'

    -- For FIXED type
    fixed_adjustment DECIMAL(8,4),

    -- For MATRIX/TIERED type - references adjustment_matrices

    -- For FORMULA type
    formula_expression TEXT,
    formula_variables VARCHAR(100)[],

    -- Conditions for when adjustment applies
    conditions JSONB,
    /*
    Structure (same as eligibility rules):
    {
        "operator": "AND",
        "conditions": [
            {"field": "ltv", "operator": ">", "value": 80},
            {"field": "credit_score", "operator": "<", "value": 700}
        ]
    }
    */

    -- Application Rules
    is_cumulative BOOLEAN NOT NULL DEFAULT true,
    max_cumulative_adjustment DECIMAL(8,4),

    -- Caps
    adjustment_floor DECIMAL(8,4),
    adjustment_cap DECIMAL(8,4),

    -- Effective Period
    effective_date DATE NOT NULL,
    expiration_date DATE,

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    -- Values: 'ACTIVE', 'INACTIVE', 'PENDING_APPROVAL', 'EXPIRED'

    -- Audit Trail
    approved_by UUID REFERENCES users(id),
    approved_at TIMESTAMP WITH TIME ZONE,
    approval_notes TEXT,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by UUID NOT NULL REFERENCES users(id),
    version INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uk_adjustment_code UNIQUE (adjustment_code, investor_id, effective_date),
    CONSTRAINT chk_adjustment_type CHECK (
        (adjustment_type = 'FIXED' AND fixed_adjustment IS NOT NULL) OR
        (adjustment_type = 'FORMULA' AND formula_expression IS NOT NULL) OR
        (adjustment_type IN ('MATRIX', 'TIERED'))
    )
);

-- Indexes
CREATE INDEX idx_price_adj_category ON price_adjustments(category_id);
CREATE INDEX idx_price_adj_investor ON price_adjustments(investor_id);
CREATE INDEX idx_price_adj_product ON price_adjustments(product_id);
CREATE INDEX idx_price_adj_status ON price_adjustments(status);
CREATE INDEX idx_price_adj_effective ON price_adjustments(effective_date, expiration_date);
CREATE INDEX idx_price_adj_conditions ON price_adjustments USING gin(conditions);

-- Active adjustments lookup
CREATE INDEX idx_price_adj_active ON price_adjustments(investor_id, product_id)
    WHERE status = 'ACTIVE';
```

### 9. adjustment_matrices

Matrix-style adjustment values for complex LLPA grids.

```sql
CREATE TABLE adjustment_matrices (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent Adjustment
    adjustment_id UUID NOT NULL REFERENCES price_adjustments(id) ON DELETE CASCADE,

    -- Matrix Dimensions (up to 4 dimensions)
    dimension_1_field VARCHAR(100) NOT NULL,
    dimension_1_min DECIMAL(12,4),
    dimension_1_max DECIMAL(12,4),
    dimension_1_value VARCHAR(100), -- For enum fields like property_type

    dimension_2_field VARCHAR(100),
    dimension_2_min DECIMAL(12,4),
    dimension_2_max DECIMAL(12,4),
    dimension_2_value VARCHAR(100),

    dimension_3_field VARCHAR(100),
    dimension_3_min DECIMAL(12,4),
    dimension_3_max DECIMAL(12,4),
    dimension_3_value VARCHAR(100),

    dimension_4_field VARCHAR(100),
    dimension_4_min DECIMAL(12,4),
    dimension_4_max DECIMAL(12,4),
    dimension_4_value VARCHAR(100),

    -- Adjustment Value (basis points)
    adjustment_value DECIMAL(8,4) NOT NULL,

    -- Priority for overlapping ranges
    priority INTEGER NOT NULL DEFAULT 100,

    -- Status
    is_active BOOLEAN NOT NULL DEFAULT true,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id)
);

-- Indexes
CREATE INDEX idx_adj_matrix_adjustment ON adjustment_matrices(adjustment_id);
CREATE INDEX idx_adj_matrix_dim1 ON adjustment_matrices(dimension_1_field, dimension_1_min, dimension_1_max);
CREATE INDEX idx_adj_matrix_dim2 ON adjustment_matrices(dimension_2_field, dimension_2_min, dimension_2_max);
CREATE INDEX idx_adj_matrix_active ON adjustment_matrices(is_active) WHERE is_active = true;

-- Example LLPA Matrix Entry:
-- LTV > 80 AND Credit Score 680-699 = -0.750 (75 bps cost)
-- dimension_1_field = 'ltv', dimension_1_min = 80.001, dimension_1_max = 85.000
-- dimension_2_field = 'credit_score', dimension_2_min = 680, dimension_2_max = 699
-- adjustment_value = -75.0000
```

---

## Rate Lock Management Tables

### 10. rate_locks

Core rate lock records tracking all locks, extensions, and relocks.

```sql
CREATE TABLE rate_locks (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Lock Identification
    lock_number VARCHAR(50) NOT NULL UNIQUE,
    lock_confirmation_number VARCHAR(100),

    -- Loan Reference
    loan_id UUID NOT NULL REFERENCES loans(id),

    -- Investor/Product
    investor_id UUID NOT NULL REFERENCES investors(id),
    investor_product_id UUID NOT NULL REFERENCES investor_products(id),
    product_id UUID NOT NULL REFERENCES loan_products(id),

    -- Rate Sheet Reference
    rate_sheet_id UUID REFERENCES rate_sheets(id),
    rate_sheet_row_id UUID REFERENCES rate_sheet_rows(id),

    -- Lock Type
    lock_type VARCHAR(50) NOT NULL,
    -- Values: 'INITIAL', 'RELOCK', 'RENEGOTIATION'

    -- Original Lock (for relocks)
    original_lock_id UUID REFERENCES rate_locks(id),

    -- Lock Status
    status VARCHAR(50) NOT NULL DEFAULT 'PENDING',
    -- Values: 'PENDING', 'CONFIRMED', 'EXTENDED', 'EXPIRED', 'CANCELLED',
    --         'RENEGOTIATED', 'BROKEN', 'DELIVERED'

    -- Rate Details
    note_rate DECIMAL(7,5) NOT NULL,
    lock_period_days INTEGER NOT NULL,

    -- Lock Dates
    lock_request_date TIMESTAMP WITH TIME ZONE NOT NULL,
    lock_date TIMESTAMP WITH TIME ZONE, -- When confirmed
    lock_expiration_date DATE NOT NULL,
    original_expiration_date DATE NOT NULL,

    -- Pricing at Lock
    base_price DECIMAL(8,4) NOT NULL,
    total_adjustments DECIMAL(8,4) NOT NULL,
    net_price DECIMAL(8,4) NOT NULL,

    -- Margin/Compensation
    lender_margin DECIMAL(8,4) NOT NULL,
    final_investor_price DECIMAL(8,4) NOT NULL,

    -- SRP (Service Release Premium)
    srp_amount DECIMAL(8,4),

    -- Lock Scenario Details (snapshot at lock time)
    lock_scenario JSONB NOT NULL,
    /*
    Structure:
    {
        "loan_amount": 500000.00,
        "ltv": 75.00,
        "cltv": 75.00,
        "credit_score": 740,
        "dti": 38.50,
        "property_type": "SFR",
        "occupancy": "PRIMARY",
        "loan_purpose": "PURCHASE",
        "state": "CA",
        "county": "Los Angeles",
        "units": 1,
        "escrow_waiver": false,
        "subordinate_financing": false
    }
    */

    -- Adjustment Details
    adjustments_applied JSONB NOT NULL,
    /*
    Structure:
    [
        {
            "adjustment_id": "uuid",
            "code": "LLPA_LTV_FICO",
            "name": "LTV/FICO Adjustment",
            "category": "LLPA",
            "value": -0.500,
            "conditions_met": {"ltv": 80, "credit_score": 720}
        },
        ...
    ]
    */

    -- Extension Tracking
    extensions_count INTEGER NOT NULL DEFAULT 0,
    total_extension_days INTEGER NOT NULL DEFAULT 0,
    total_extension_fees DECIMAL(10,2) NOT NULL DEFAULT 0,

    -- Float Down Option
    float_down_eligible BOOLEAN NOT NULL DEFAULT false,
    float_down_exercised BOOLEAN NOT NULL DEFAULT false,
    float_down_date TIMESTAMP WITH TIME ZONE,
    float_down_new_rate DECIMAL(7,5),

    -- Lock Fees
    lock_fee DECIMAL(10,2) DEFAULT 0,
    relock_fee DECIMAL(10,2) DEFAULT 0,

    -- Best Execution
    best_execution_result_id UUID,
    was_best_execution BOOLEAN,

    -- Commitment Details
    commitment_number VARCHAR(100),
    commitment_date DATE,
    commitment_expiration DATE,

    -- Delivery Tracking
    expected_delivery_date DATE,
    actual_delivery_date DATE,
    pair_off_date DATE,
    pair_off_fee DECIMAL(10,2),

    -- Internal Notes
    lock_notes TEXT,

    -- Workflow
    requested_by UUID NOT NULL REFERENCES users(id),
    confirmed_by UUID REFERENCES users(id),
    confirmation_timestamp TIMESTAMP WITH TIME ZONE,

    -- Cancellation Details
    cancelled_by UUID REFERENCES users(id),
    cancellation_timestamp TIMESTAMP WITH TIME ZONE,
    cancellation_reason VARCHAR(255),

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by UUID NOT NULL REFERENCES users(id),
    version INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_rate_range CHECK (note_rate BETWEEN 0 AND 20),
    CONSTRAINT chk_lock_period CHECK (lock_period_days BETWEEN 1 AND 365),
    CONSTRAINT chk_expiration CHECK (lock_expiration_date >= original_expiration_date - extensions_count)
);

-- Indexes
CREATE INDEX idx_rate_locks_loan ON rate_locks(loan_id);
CREATE INDEX idx_rate_locks_investor ON rate_locks(investor_id);
CREATE INDEX idx_rate_locks_status ON rate_locks(status);
CREATE INDEX idx_rate_locks_number ON rate_locks(lock_number);
CREATE INDEX idx_rate_locks_expiration ON rate_locks(lock_expiration_date);
CREATE INDEX idx_rate_locks_request_date ON rate_locks(lock_request_date);
CREATE INDEX idx_rate_locks_rate_sheet ON rate_locks(rate_sheet_id);

-- Active locks lookup
CREATE INDEX idx_rate_locks_active ON rate_locks(loan_id, status)
    WHERE status IN ('PENDING', 'CONFIRMED', 'EXTENDED');

-- Expiring locks alert
CREATE INDEX idx_rate_locks_expiring ON rate_locks(lock_expiration_date, status)
    WHERE status IN ('CONFIRMED', 'EXTENDED');

-- Partitioning consideration for high-volume environments
-- PARTITION BY RANGE (lock_request_date)
```

### 11. lock_history

Audit trail for all lock status changes and modifications.

```sql
CREATE TABLE lock_history (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent Lock
    lock_id UUID NOT NULL REFERENCES rate_locks(id) ON DELETE CASCADE,

    -- Change Information
    event_type VARCHAR(50) NOT NULL,
    -- Values: 'CREATED', 'CONFIRMED', 'EXTENDED', 'RATE_CHANGED', 'PRICE_CHANGED',
    --         'SCENARIO_CHANGED', 'CANCELLED', 'EXPIRED', 'RENEGOTIATED',
    --         'FLOAT_DOWN', 'DELIVERED', 'PAIR_OFF'

    event_timestamp TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    -- Previous Values
    previous_status VARCHAR(50),
    previous_rate DECIMAL(7,5),
    previous_price DECIMAL(8,4),
    previous_expiration DATE,
    previous_scenario JSONB,

    -- New Values
    new_status VARCHAR(50),
    new_rate DECIMAL(7,5),
    new_price DECIMAL(8,4),
    new_expiration DATE,
    new_scenario JSONB,

    -- Change Details
    change_reason VARCHAR(255),
    change_notes TEXT,

    -- Related Records
    extension_id UUID REFERENCES lock_extensions(id),

    -- User Information
    performed_by UUID NOT NULL REFERENCES users(id),
    performed_by_role VARCHAR(100),
    ip_address INET,
    user_agent TEXT,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_lock_history_lock ON lock_history(lock_id);
CREATE INDEX idx_lock_history_event ON lock_history(event_type);
CREATE INDEX idx_lock_history_timestamp ON lock_history(event_timestamp);
CREATE INDEX idx_lock_history_user ON lock_history(performed_by);
```

### 12. lock_extensions

Detailed extension records for rate lock extensions.

```sql
CREATE TABLE lock_extensions (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent Lock
    lock_id UUID NOT NULL REFERENCES rate_locks(id),

    -- Extension Details
    extension_number INTEGER NOT NULL,
    extension_days INTEGER NOT NULL,

    -- Dates
    request_date TIMESTAMP WITH TIME ZONE NOT NULL,
    previous_expiration DATE NOT NULL,
    new_expiration DATE NOT NULL,

    -- Pricing
    extension_fee_rate DECIMAL(6,4) NOT NULL, -- Fee per day in bps
    extension_fee_amount DECIMAL(10,2) NOT NULL, -- Total fee
    fee_calculation_method VARCHAR(50) NOT NULL,
    -- Values: 'PER_DAY', 'FLAT', 'TIERED'

    -- Price Adjustment (if any)
    price_adjustment DECIMAL(8,4) DEFAULT 0,
    new_net_price DECIMAL(8,4) NOT NULL,

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    -- Values: 'PENDING', 'APPROVED', 'DENIED', 'CANCELLED'

    -- Workflow
    requested_by UUID NOT NULL REFERENCES users(id),
    request_reason VARCHAR(255),

    approved_by UUID REFERENCES users(id),
    approval_timestamp TIMESTAMP WITH TIME ZONE,
    approval_notes TEXT,

    denied_by UUID REFERENCES users(id),
    denial_timestamp TIMESTAMP WITH TIME ZONE,
    denial_reason VARCHAR(255),

    -- Investor Confirmation
    investor_confirmation_number VARCHAR(100),
    investor_confirmed_at TIMESTAMP WITH TIME ZONE,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by UUID NOT NULL REFERENCES users(id),

    -- Constraints
    CONSTRAINT uk_lock_extension UNIQUE (lock_id, extension_number),
    CONSTRAINT chk_extension_days CHECK (extension_days > 0 AND extension_days <= 90)
);

-- Indexes
CREATE INDEX idx_lock_extensions_lock ON lock_extensions(lock_id);
CREATE INDEX idx_lock_extensions_status ON lock_extensions(status);
CREATE INDEX idx_lock_extensions_request ON lock_extensions(request_date);
```

---

## Margin & Compensation Tables

### 13. margin_configurations

Lender margin and compensation structure configurations.

```sql
CREATE TABLE margin_configurations (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Configuration Identification
    config_code VARCHAR(50) NOT NULL,
    config_name VARCHAR(255) NOT NULL,
    description TEXT,

    -- Scope
    investor_id UUID REFERENCES investors(id), -- NULL = all investors
    product_id UUID REFERENCES loan_products(id), -- NULL = all products
    branch_id UUID REFERENCES branches(id), -- NULL = all branches
    loan_officer_id UUID REFERENCES users(id), -- NULL = all LOs

    -- Margin Type
    margin_type VARCHAR(50) NOT NULL,
    -- Values: 'FLAT', 'TIERED', 'MATRIX', 'FORMULA'

    -- Flat Margin (basis points)
    base_margin DECIMAL(8,4),

    -- Margin Range
    min_margin DECIMAL(8,4) NOT NULL,
    max_margin DECIMAL(8,4) NOT NULL,

    -- Compensation Structure
    comp_type VARCHAR(50) NOT NULL,
    -- Values: 'BORROWER_PAID', 'LENDER_PAID', 'HYBRID'

    -- For tiered margins
    margin_tiers JSONB,
    /*
    Structure:
    [
        {"min_loan_amount": 0, "max_loan_amount": 250000, "margin": 175},
        {"min_loan_amount": 250001, "max_loan_amount": 500000, "margin": 150},
        {"min_loan_amount": 500001, "max_loan_amount": null, "margin": 125}
    ]
    */

    -- LO Compensation
    lo_comp_basis VARCHAR(50) NOT NULL,
    -- Values: 'LOAN_AMOUNT', 'MARGIN_SPLIT', 'FLAT_FEE', 'HYBRID'

    lo_comp_rate DECIMAL(6,4), -- Percentage of loan amount
    lo_comp_flat DECIMAL(10,2), -- Flat fee
    lo_comp_min DECIMAL(10,2),
    lo_comp_max DECIMAL(10,2),

    -- Branch Override
    branch_override_allowed BOOLEAN NOT NULL DEFAULT false,
    branch_override_max DECIMAL(8,4),

    -- Conditions
    conditions JSONB,

    -- Effective Period
    effective_date DATE NOT NULL,
    expiration_date DATE,

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',

    -- Approval
    approved_by UUID REFERENCES users(id),
    approved_at TIMESTAMP WITH TIME ZONE,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by UUID NOT NULL REFERENCES users(id),

    -- Constraints
    CONSTRAINT uk_margin_config UNIQUE (config_code, effective_date),
    CONSTRAINT chk_margin_range CHECK (max_margin >= min_margin)
);

-- Indexes
CREATE INDEX idx_margin_config_investor ON margin_configurations(investor_id);
CREATE INDEX idx_margin_config_product ON margin_configurations(product_id);
CREATE INDEX idx_margin_config_branch ON margin_configurations(branch_id);
CREATE INDEX idx_margin_config_lo ON margin_configurations(loan_officer_id);
CREATE INDEX idx_margin_config_status ON margin_configurations(status);
CREATE INDEX idx_margin_config_effective ON margin_configurations(effective_date, expiration_date);
```

---

## Best Execution Tables

### 14. best_execution_results

Results from best execution analysis comparing multiple investor options.

```sql
CREATE TABLE best_execution_results (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Analysis Identification
    analysis_id VARCHAR(100) NOT NULL UNIQUE,

    -- Loan Reference
    loan_id UUID REFERENCES loans(id),

    -- Analysis Request
    request_timestamp TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    requested_by UUID NOT NULL REFERENCES users(id),

    -- Scenario Analyzed
    scenario JSONB NOT NULL,
    /*
    Structure: Same as lock_scenario in rate_locks
    */

    -- Target Parameters
    target_type VARCHAR(50) NOT NULL,
    -- Values: 'BEST_PRICE', 'TARGET_RATE', 'TARGET_PAYMENT', 'PAR_PRICING'

    target_rate DECIMAL(7,5),
    target_price DECIMAL(8,4),

    -- Lock Period Requested
    lock_period_days INTEGER NOT NULL,

    -- Results Summary
    total_options_analyzed INTEGER NOT NULL,
    eligible_options_count INTEGER NOT NULL,

    -- Best Option Details
    recommended_investor_id UUID REFERENCES investors(id),
    recommended_product_id UUID REFERENCES loan_products(id),
    recommended_rate DECIMAL(7,5),
    recommended_price DECIMAL(8,4),
    recommended_net_price DECIMAL(8,4),

    -- All Options (ordered by net price descending)
    all_options JSONB NOT NULL,
    /*
    Structure:
    [
        {
            "rank": 1,
            "investor_id": "uuid",
            "investor_name": "Investor A",
            "product_id": "uuid",
            "product_name": "Conv 30 Fixed",
            "note_rate": 6.875,
            "base_price": 101.250,
            "adjustments": -0.500,
            "net_price": 100.750,
            "lender_margin": 1.250,
            "final_price": 99.500,
            "monthly_payment": 2634.15,
            "eligible": true,
            "eligibility_warnings": []
        },
        ...
    ]
    */

    -- Ineligible Options (for transparency)
    ineligible_options JSONB,
    /*
    Structure:
    [
        {
            "investor_id": "uuid",
            "product_id": "uuid",
            "ineligibility_reasons": ["LTV exceeds maximum", "State not allowed"]
        }
    ]
    */

    -- Comparison Metrics
    price_variance DECIMAL(8,4), -- Difference between best and worst eligible
    rate_range_low DECIMAL(7,5),
    rate_range_high DECIMAL(7,5),

    -- Selection (if lock was created from this analysis)
    selected_option_rank INTEGER,
    lock_id UUID REFERENCES rate_locks(id),

    -- Expiration (results valid for limited time)
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,

    -- Performance Metrics
    analysis_duration_ms INTEGER,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_best_exec_loan ON best_execution_results(loan_id);
CREATE INDEX idx_best_exec_timestamp ON best_execution_results(request_timestamp);
CREATE INDEX idx_best_exec_user ON best_execution_results(requested_by);
CREATE INDEX idx_best_exec_investor ON best_execution_results(recommended_investor_id);
CREATE INDEX idx_best_exec_lock ON best_execution_results(lock_id);
CREATE INDEX idx_best_exec_expires ON best_execution_results(expires_at);
```

---

## Pricing Audit & Cache Tables

### 15. pricing_calculations_audit

Complete audit trail of all pricing calculations for compliance and debugging.

```sql
CREATE TABLE pricing_calculations_audit (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Calculation Identification
    calculation_id VARCHAR(100) NOT NULL,

    -- Request Context
    loan_id UUID REFERENCES loans(id),
    lock_id UUID REFERENCES rate_locks(id),
    best_execution_id UUID REFERENCES best_execution_results(id),

    -- Calculation Type
    calculation_type VARCHAR(50) NOT NULL,
    -- Values: 'QUOTE', 'LOCK_REQUEST', 'LOCK_CONFIRM', 'REPRICE', 'BEST_EXECUTION'

    -- Timestamp
    calculated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    -- Input Scenario
    input_scenario JSONB NOT NULL,

    -- Rate Sheet Used
    rate_sheet_id UUID REFERENCES rate_sheets(id),
    rate_sheet_timestamp TIMESTAMP WITH TIME ZONE,

    -- Calculation Steps
    calculation_steps JSONB NOT NULL,
    /*
    Structure:
    {
        "base_rate_lookup": {
            "rate_sheet_row_id": "uuid",
            "note_rate": 6.875,
            "base_price": 101.250,
            "lock_period": 30
        },
        "adjustments_applied": [
            {
                "adjustment_id": "uuid",
                "code": "LLPA_LTV_FICO",
                "input_values": {"ltv": 80, "credit_score": 720},
                "matrix_match": {"dim1": "75-80", "dim2": "700-739"},
                "adjustment_value": -0.375
            }
        ],
        "total_adjustments": -0.750,
        "net_price": 100.500,
        "margin_calculation": {
            "config_id": "uuid",
            "base_margin": 1.250,
            "tier_applied": "500k+",
            "final_margin": 1.125
        },
        "final_investor_price": 99.375
    }
    */

    -- Results
    final_rate DECIMAL(7,5) NOT NULL,
    final_price DECIMAL(8,4) NOT NULL,
    final_net_price DECIMAL(8,4) NOT NULL,

    -- User Context
    calculated_by UUID REFERENCES users(id),

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_pricing_audit_loan ON pricing_calculations_audit(loan_id);
CREATE INDEX idx_pricing_audit_lock ON pricing_calculations_audit(lock_id);
CREATE INDEX idx_pricing_audit_calc_id ON pricing_calculations_audit(calculation_id);
CREATE INDEX idx_pricing_audit_timestamp ON pricing_calculations_audit(calculated_at);
CREATE INDEX idx_pricing_audit_type ON pricing_calculations_audit(calculation_type);

-- Partitioning by month for performance
-- PARTITION BY RANGE (calculated_at)
```

### 16. rate_cache

Cached rate calculations for performance optimization.

```sql
CREATE TABLE rate_cache (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Cache Key (hash of scenario)
    cache_key VARCHAR(64) NOT NULL,

    -- Scenario Hash Components
    investor_id UUID NOT NULL,
    product_id UUID NOT NULL,
    rate_sheet_id UUID NOT NULL,
    scenario_hash VARCHAR(64) NOT NULL,

    -- Cached Results
    cached_rates JSONB NOT NULL,
    /*
    Structure:
    [
        {
            "note_rate": 6.875,
            "price_30": 101.250,
            "adjustments": -0.500,
            "net_price": 100.750
        },
        ...
    ]
    */

    -- Cache Metadata
    cached_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    hit_count INTEGER NOT NULL DEFAULT 0,
    last_hit_at TIMESTAMP WITH TIME ZONE,

    -- Constraints
    CONSTRAINT uk_rate_cache UNIQUE (cache_key)
);

-- Indexes
CREATE INDEX idx_rate_cache_key ON rate_cache(cache_key);
CREATE INDEX idx_rate_cache_expires ON rate_cache(expires_at);
CREATE INDEX idx_rate_cache_investor ON rate_cache(investor_id, product_id);

-- TTL cleanup (run periodically)
-- DELETE FROM rate_cache WHERE expires_at < NOW();
```

---

## Supporting Tables

### 17. conforming_loan_limits

Annual conforming loan limits by county.

```sql
CREATE TABLE conforming_loan_limits (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Geographic Scope
    state_code VARCHAR(2) NOT NULL,
    county_fips VARCHAR(5) NOT NULL,
    county_name VARCHAR(255) NOT NULL,
    msa_code VARCHAR(10),
    msa_name VARCHAR(255),

    -- Year
    effective_year INTEGER NOT NULL,

    -- Limits by Unit Count
    one_unit_limit DECIMAL(14,2) NOT NULL,
    two_unit_limit DECIMAL(14,2) NOT NULL,
    three_unit_limit DECIMAL(14,2) NOT NULL,
    four_unit_limit DECIMAL(14,2) NOT NULL,

    -- High Balance Designation
    is_high_balance_area BOOLEAN NOT NULL DEFAULT false,

    -- Effective Period
    effective_date DATE NOT NULL,
    expiration_date DATE,

    -- Source
    source VARCHAR(50) NOT NULL DEFAULT 'FHFA',
    source_url VARCHAR(500),

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    -- Constraints
    CONSTRAINT uk_conforming_limits UNIQUE (county_fips, effective_year)
);

-- Indexes
CREATE INDEX idx_conforming_limits_state ON conforming_loan_limits(state_code);
CREATE INDEX idx_conforming_limits_county ON conforming_loan_limits(county_fips);
CREATE INDEX idx_conforming_limits_year ON conforming_loan_limits(effective_year);
CREATE INDEX idx_conforming_limits_high_bal ON conforming_loan_limits(is_high_balance_area);
```

### 18. pricing_promotions

Temporary pricing promotions and specials.

```sql
CREATE TABLE pricing_promotions (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Promotion Identification
    promotion_code VARCHAR(50) NOT NULL UNIQUE,
    promotion_name VARCHAR(255) NOT NULL,
    description TEXT,

    -- Scope
    investor_id UUID REFERENCES investors(id),
    product_ids UUID[],
    branch_ids UUID[],

    -- Promotion Type
    promotion_type VARCHAR(50) NOT NULL,
    -- Values: 'RATE_BUYDOWN', 'PRICE_IMPROVEMENT', 'FEE_WAIVER', 'MARGIN_REDUCTION'

    -- Promotion Value
    rate_reduction DECIMAL(6,4),
    price_improvement DECIMAL(8,4),
    fee_waiver_amount DECIMAL(10,2),
    margin_reduction DECIMAL(6,4),

    -- Conditions
    conditions JSONB,
    min_loan_amount DECIMAL(14,2),
    max_loan_amount DECIMAL(14,2),

    -- Limits
    max_usage_count INTEGER,
    current_usage_count INTEGER NOT NULL DEFAULT 0,
    max_total_value DECIMAL(14,2),
    current_total_value DECIMAL(14,2) NOT NULL DEFAULT 0,

    -- Effective Period
    start_date TIMESTAMP WITH TIME ZONE NOT NULL,
    end_date TIMESTAMP WITH TIME ZONE NOT NULL,

    -- Status
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    -- Values: 'PENDING', 'ACTIVE', 'EXHAUSTED', 'EXPIRED', 'CANCELLED'

    -- Approval
    approved_by UUID REFERENCES users(id),
    approved_at TIMESTAMP WITH TIME ZONE,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),
    updated_by UUID NOT NULL REFERENCES users(id)
);

-- Indexes
CREATE INDEX idx_promotions_status ON pricing_promotions(status);
CREATE INDEX idx_promotions_dates ON pricing_promotions(start_date, end_date);
CREATE INDEX idx_promotions_investor ON pricing_promotions(investor_id);
CREATE INDEX idx_promotions_products ON pricing_promotions USING gin(product_ids);
```

---

## Database Functions & Triggers

### Automatic Timestamp Updates

```sql
-- Trigger function for updated_at
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

-- Apply to all tables with updated_at
CREATE TRIGGER update_loan_products_updated_at
    BEFORE UPDATE ON loan_products
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_rate_locks_updated_at
    BEFORE UPDATE ON rate_locks
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- (Apply similar triggers to all tables with updated_at column)
```

### Lock Number Generation

```sql
-- Function to generate lock numbers
CREATE OR REPLACE FUNCTION generate_lock_number()
RETURNS TRIGGER AS $$
DECLARE
    prefix VARCHAR(10);
    seq_num INTEGER;
    year_part VARCHAR(2);
BEGIN
    year_part := TO_CHAR(NOW(), 'YY');

    -- Get next sequence number for the day
    SELECT COALESCE(MAX(
        CAST(SUBSTRING(lock_number FROM 'LK\d{6}(\d{5})') AS INTEGER)
    ), 0) + 1 INTO seq_num
    FROM rate_locks
    WHERE lock_number LIKE 'LK' || TO_CHAR(NOW(), 'YYMMDD') || '%';

    NEW.lock_number := 'LK' || TO_CHAR(NOW(), 'YYMMDD') || LPAD(seq_num::TEXT, 5, '0');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER generate_lock_number_trigger
    BEFORE INSERT ON rate_locks
    FOR EACH ROW
    WHEN (NEW.lock_number IS NULL)
    EXECUTE FUNCTION generate_lock_number();
```

### Lock Expiration Check

```sql
-- Function to check and update expired locks
CREATE OR REPLACE FUNCTION check_expired_locks()
RETURNS void AS $$
BEGIN
    UPDATE rate_locks
    SET
        status = 'EXPIRED',
        updated_at = NOW()
    WHERE
        status IN ('CONFIRMED', 'EXTENDED')
        AND lock_expiration_date < CURRENT_DATE;

    -- Insert history records for expired locks
    INSERT INTO lock_history (
        lock_id, event_type, event_timestamp,
        previous_status, new_status, change_reason, performed_by
    )
    SELECT
        id, 'EXPIRED', NOW(),
        status, 'EXPIRED', 'Automatic expiration',
        (SELECT id FROM users WHERE email = 'system@lender.com' LIMIT 1)
    FROM rate_locks
    WHERE status = 'EXPIRED' AND updated_at >= NOW() - INTERVAL '1 minute';
END;
$$ LANGUAGE plpgsql;
```

---

## Data Migration Notes

### Initial Data Requirements

1. **Conforming Loan Limits**: Import current year FHFA limits
2. **Adjustment Categories**: Seed standard LLPA categories
3. **Base Products**: Create initial product configurations
4. **Margin Configurations**: Set up default margin structures

### Index Maintenance

```sql
-- Recommended index maintenance schedule
-- Daily: REINDEX CONCURRENTLY on high-write tables
-- Weekly: VACUUM ANALYZE on all pricing tables
-- Monthly: Review index usage statistics

-- Check index usage
SELECT
    schemaname,
    tablename,
    indexname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY idx_scan DESC;
```

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | System Architect | Initial specification |
