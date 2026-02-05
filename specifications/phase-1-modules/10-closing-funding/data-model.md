# Module 10: Closing & Funding - Data Model

## Overview

This document defines the complete data model for the Closing & Funding module of the Loan Origination System. This module manages the final stages of the loan origination process including closing package preparation, title/escrow integration with Qualia, wire instruction management, funding conditions, post-closing quality control, and investor delivery.

**CRITICAL**: This module handles significant financial transactions and requires robust security controls, audit trails, and fraud prevention measures.

---

## Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                           CLOSING & FUNDING DATA MODEL                                   │
└─────────────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ closing_packages │────▶│closing_documents │     │ closing_schedule │
│                  │     │                  │     │                  │
└──────────────────┘     └──────────────────┘     └──────────────────┘
         │                        │                        │
         │                        ▼                        ▼
         │               ┌──────────────────┐     ┌──────────────────┐
         │               │ closing_         │     │ closing_         │
         │               │ participants     │     │ confirmations    │
         │               └──────────────────┘     └──────────────────┘
         │
         ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  title_orders    │────▶│ title_documents  │     │ title_            │
│                  │     │                  │     │ commitments      │
└──────────────────┘     └──────────────────┘     └──────────────────┘
         │                        │
         ▼                        ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ escrow_accounts  │────▶│ escrow_          │     │ escrow_          │
│                  │     │ disbursements    │     │ instructions     │
└──────────────────┘     └──────────────────┘     └──────────────────┘
         │
         ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│wire_instructions │────▶│ wire_transfers   │────▶│ wire_            │
│                  │     │                  │     │ verifications    │
└──────────────────┘     └──────────────────┘     └──────────────────┘
         │                        │
         ▼                        ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│funding_conditions│────▶│funding_requests  │────▶│ funding_         │
│                  │     │                  │     │ confirmations    │
└──────────────────┘     └──────────────────┘     └──────────────────┘
         │
         ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ post_closing_qc  │────▶│  qc_findings     │────▶│ qc_finding_      │
│                  │     │                  │     │ resolutions      │
└──────────────────┘     └──────────────────┘     └──────────────────┘
         │
         ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│investor_delivery │────▶│shipping_tracking │     │ trailing_        │
│                  │     │                  │     │ documents        │
└──────────────────┘     └──────────────────┘     └──────────────────┘
         │
         ▼
┌──────────────────┐     ┌──────────────────┐
│ bailee_letters   │     │ custodian_       │
│                  │     │ receipts         │
└──────────────────┘     └──────────────────┘
```

---

## Table Definitions

### 1. closing_packages

Master record for loan closing packages containing all documents required for closing.

```sql
CREATE TABLE closing_packages (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Package Identity
    package_number              VARCHAR(50) NOT NULL,
    package_name                VARCHAR(255),

    -- Package Type
    package_type                VARCHAR(30) NOT NULL CHECK (package_type IN (
                                    'initial_closing',
                                    'refinance_closing',
                                    'modification_closing',
                                    'assumption_closing',
                                    'corrected_closing'
                                )),

    -- Clear to Close Status
    ctc_status                  VARCHAR(30) NOT NULL DEFAULT 'pending'
                                    CHECK (ctc_status IN (
                                        'pending',
                                        'conditions_outstanding',
                                        'ctc_requested',
                                        'ctc_approved',
                                        'ctc_suspended',
                                        'ctc_denied'
                                    )),
    ctc_requested_at            TIMESTAMPTZ,
    ctc_requested_by            UUID REFERENCES users(id),
    ctc_approved_at             TIMESTAMPTZ,
    ctc_approved_by             UUID REFERENCES users(id),
    ctc_conditions_remaining    INTEGER DEFAULT 0,

    -- CD (Closing Disclosure) Information
    cd_issued_at                TIMESTAMPTZ,
    cd_received_at              TIMESTAMPTZ,
    cd_waiting_period_end       TIMESTAMPTZ,
    cd_waiting_period_waived    BOOLEAN NOT NULL DEFAULT FALSE,
    cd_version                  INTEGER DEFAULT 1,

    -- Closing Type
    closing_type                VARCHAR(30) NOT NULL CHECK (closing_type IN (
                                    'wet_closing',
                                    'dry_closing',
                                    'hybrid_closing',
                                    'mail_away',
                                    'escrow_closing',
                                    'attorney_closing'
                                )),

    -- Document Preparation
    doc_prep_vendor             VARCHAR(100),
    doc_prep_order_id           VARCHAR(100),
    doc_prep_ordered_at         TIMESTAMPTZ,
    doc_prep_received_at        TIMESTAMPTZ,
    doc_prep_status             VARCHAR(30) DEFAULT 'not_ordered'
                                    CHECK (doc_prep_status IN (
                                        'not_ordered',
                                        'ordered',
                                        'in_progress',
                                        'completed',
                                        'error',
                                        'cancelled'
                                    )),

    -- Package Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'draft'
                                    CHECK (status IN (
                                        'draft',
                                        'preparing',
                                        'pending_review',
                                        'approved',
                                        'sent_to_title',
                                        'ready_for_closing',
                                        'closing_scheduled',
                                        'closed',
                                        'funded',
                                        'cancelled',
                                        'void'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Package Totals
    total_documents             INTEGER DEFAULT 0,
    documents_complete          INTEGER DEFAULT 0,
    documents_pending           INTEGER DEFAULT 0,

    -- Key Dates
    estimated_closing_date      DATE,
    actual_closing_date         DATE,
    scheduled_closing_datetime  TIMESTAMPTZ,
    funded_date                 DATE,

    -- Closing Location
    closing_location_type       VARCHAR(30) CHECK (closing_location_type IN (
                                    'title_company',
                                    'attorney_office',
                                    'lender_office',
                                    'borrower_location',
                                    'remote_online',
                                    'other'
                                )),
    closing_location_name       VARCHAR(255),
    closing_location_address    JSONB,

    -- eClosing Information
    is_eclosing                 BOOLEAN NOT NULL DEFAULT FALSE,
    eclosing_platform           VARCHAR(50),
    eclosing_session_id         VARCHAR(100),
    ron_enabled                 BOOLEAN NOT NULL DEFAULT FALSE,
    ron_vendor                  VARCHAR(50),

    -- Notary Information
    notary_required             BOOLEAN NOT NULL DEFAULT TRUE,
    notary_name                 VARCHAR(150),
    notary_commission_number    VARCHAR(50),
    notary_commission_state     VARCHAR(2),
    notary_commission_expiry    DATE,

    -- Power of Attorney
    poa_used                    BOOLEAN NOT NULL DEFAULT FALSE,
    poa_document_id             UUID REFERENCES documents(id),
    poa_approved_by             UUID REFERENCES users(id),
    poa_approved_at             TIMESTAMPTZ,

    -- Quality Control Flags
    qc_required                 BOOLEAN NOT NULL DEFAULT TRUE,
    qc_completed                BOOLEAN NOT NULL DEFAULT FALSE,
    qc_completed_at             TIMESTAMPTZ,

    -- Audit Trail
    package_history             JSONB DEFAULT '[]'::JSONB,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID REFERENCES users(id),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT closing_packages_number_unique UNIQUE (tenant_id, package_number),
    CONSTRAINT closing_packages_loan_active UNIQUE (loan_id)
        WHERE status NOT IN ('cancelled', 'void')
);

-- Indexes
CREATE INDEX idx_closing_packages_tenant_id ON closing_packages(tenant_id);
CREATE INDEX idx_closing_packages_loan_id ON closing_packages(loan_id);
CREATE INDEX idx_closing_packages_number ON closing_packages(tenant_id, package_number);
CREATE INDEX idx_closing_packages_status ON closing_packages(status)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_closing_packages_ctc_status ON closing_packages(ctc_status)
    WHERE deleted_at IS NULL AND status NOT IN ('cancelled', 'void', 'funded');
CREATE INDEX idx_closing_packages_closing_date ON closing_packages(scheduled_closing_datetime)
    WHERE scheduled_closing_datetime IS NOT NULL AND status IN ('closing_scheduled', 'ready_for_closing');
CREATE INDEX idx_closing_packages_doc_prep ON closing_packages(doc_prep_status)
    WHERE doc_prep_status IN ('ordered', 'in_progress');
CREATE INDEX idx_closing_packages_created_at ON closing_packages(created_at DESC);

-- Trigger for updated_at
CREATE TRIGGER closing_packages_updated_at
    BEFORE UPDATE ON closing_packages
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 2. closing_documents

Individual documents within a closing package.

```sql
CREATE TABLE closing_documents (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Package Association
    closing_package_id          UUID NOT NULL REFERENCES closing_packages(id) ON DELETE CASCADE,

    -- Document Association
    document_id                 UUID REFERENCES documents(id),
    document_type_id            UUID REFERENCES document_types(id),

    -- Document Identity
    document_name               VARCHAR(255) NOT NULL,
    document_code               VARCHAR(50),

    -- MISMO Document Type
    mismo_document_type         VARCHAR(100),

    -- Document Category
    category                    VARCHAR(50) NOT NULL CHECK (category IN (
                                    'note',
                                    'deed_of_trust',
                                    'mortgage',
                                    'closing_disclosure',
                                    'loan_estimate',
                                    'title',
                                    'insurance',
                                    'compliance',
                                    'state_specific',
                                    'rider',
                                    'affidavit',
                                    'power_of_attorney',
                                    'authorization',
                                    'other'
                                )),

    -- Requirements
    is_required                 BOOLEAN NOT NULL DEFAULT TRUE,
    required_for_funding        BOOLEAN NOT NULL DEFAULT FALSE,
    required_for_investor       BOOLEAN NOT NULL DEFAULT FALSE,
    requires_notarization       BOOLEAN NOT NULL DEFAULT FALSE,
    requires_witness            BOOLEAN NOT NULL DEFAULT FALSE,
    witness_count_required      INTEGER DEFAULT 0,

    -- Signing Requirements
    requires_borrower_signature BOOLEAN NOT NULL DEFAULT TRUE,
    requires_coborrower_signature BOOLEAN NOT NULL DEFAULT FALSE,
    requires_seller_signature   BOOLEAN NOT NULL DEFAULT FALSE,
    requires_lender_signature   BOOLEAN NOT NULL DEFAULT FALSE,

    -- Preparation Source
    preparation_source          VARCHAR(30) NOT NULL CHECK (preparation_source IN (
                                    'doc_prep_vendor',
                                    'title_company',
                                    'attorney',
                                    'lender_generated',
                                    'third_party',
                                    'borrower_provided'
                                )),

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'pending'
                                    CHECK (status IN (
                                        'pending',
                                        'ordered',
                                        'received',
                                        'reviewing',
                                        'approved',
                                        'rejected',
                                        'signed',
                                        'notarized',
                                        'recorded',
                                        'waived',
                                        'not_applicable'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Review Information
    reviewed_at                 TIMESTAMPTZ,
    reviewed_by                 UUID REFERENCES users(id),
    review_notes                TEXT,

    -- Signature Tracking
    borrower_signed_at          TIMESTAMPTZ,
    coborrower_signed_at        TIMESTAMPTZ,
    seller_signed_at            TIMESTAMPTZ,
    lender_signed_at            TIMESTAMPTZ,
    notarized_at                TIMESTAMPTZ,

    -- Recording Information (for recordable documents)
    is_recordable               BOOLEAN NOT NULL DEFAULT FALSE,
    recording_required          BOOLEAN NOT NULL DEFAULT FALSE,
    recorded_at                 TIMESTAMPTZ,
    recording_number            VARCHAR(100),
    recording_book              VARCHAR(50),
    recording_page              VARCHAR(50),
    recording_county            VARCHAR(100),
    recording_state             VARCHAR(2),
    recording_fee               DECIMAL(10,2),

    -- Document Order
    stacking_order              INTEGER NOT NULL DEFAULT 0,

    -- Page Information
    page_count                  INTEGER,

    -- Error Tracking
    has_errors                  BOOLEAN NOT NULL DEFAULT FALSE,
    error_details               JSONB,

    -- Notes
    internal_notes              TEXT,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),

    -- Constraints
    CONSTRAINT closing_documents_order_unique UNIQUE (closing_package_id, stacking_order)
);

-- Indexes
CREATE INDEX idx_closing_documents_package_id ON closing_documents(closing_package_id);
CREATE INDEX idx_closing_documents_document_id ON closing_documents(document_id)
    WHERE document_id IS NOT NULL;
CREATE INDEX idx_closing_documents_status ON closing_documents(status);
CREATE INDEX idx_closing_documents_category ON closing_documents(category);
CREATE INDEX idx_closing_documents_required ON closing_documents(is_required)
    WHERE is_required = TRUE;
CREATE INDEX idx_closing_documents_funding_required ON closing_documents(required_for_funding)
    WHERE required_for_funding = TRUE;
CREATE INDEX idx_closing_documents_recordable ON closing_documents(is_recordable)
    WHERE is_recordable = TRUE AND recorded_at IS NULL;
CREATE INDEX idx_closing_documents_stacking ON closing_documents(closing_package_id, stacking_order);

-- Trigger for updated_at
CREATE TRIGGER closing_documents_updated_at
    BEFORE UPDATE ON closing_documents
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 3. closing_schedule

Manages closing appointment scheduling.

```sql
CREATE TABLE closing_schedule (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Package Association
    closing_package_id          UUID NOT NULL REFERENCES closing_packages(id),

    -- Schedule Identity
    schedule_number             VARCHAR(50) NOT NULL,

    -- Appointment Details
    scheduled_datetime          TIMESTAMPTZ NOT NULL,
    scheduled_end_datetime      TIMESTAMPTZ,
    time_zone                   VARCHAR(50) NOT NULL DEFAULT 'America/New_York',
    duration_minutes            INTEGER NOT NULL DEFAULT 60,

    -- Location
    location_type               VARCHAR(30) NOT NULL CHECK (location_type IN (
                                    'title_company',
                                    'attorney_office',
                                    'lender_office',
                                    'borrower_home',
                                    'other_address',
                                    'remote_online'
                                )),
    location_name               VARCHAR(255),
    location_address_line1      VARCHAR(255),
    location_address_line2      VARCHAR(255),
    location_city               VARCHAR(100),
    location_state              VARCHAR(2),
    location_zip                VARCHAR(10),
    location_instructions       TEXT,

    -- Remote/eClosing Details
    is_remote                   BOOLEAN NOT NULL DEFAULT FALSE,
    remote_platform             VARCHAR(50),
    remote_meeting_url          VARCHAR(500),
    remote_meeting_id           VARCHAR(100),
    remote_meeting_password     VARCHAR(100),

    -- Contact Information
    closing_agent_name          VARCHAR(150),
    closing_agent_phone         VARCHAR(20),
    closing_agent_email         VARCHAR(255),
    closing_agent_company       VARCHAR(255),

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'scheduled'
                                    CHECK (status IN (
                                        'tentative',
                                        'scheduled',
                                        'confirmed',
                                        'in_progress',
                                        'completed',
                                        'rescheduled',
                                        'cancelled',
                                        'no_show'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Confirmation Tracking
    borrower_confirmed          BOOLEAN NOT NULL DEFAULT FALSE,
    borrower_confirmed_at       TIMESTAMPTZ,
    coborrower_confirmed        BOOLEAN NOT NULL DEFAULT FALSE,
    coborrower_confirmed_at     TIMESTAMPTZ,
    title_confirmed             BOOLEAN NOT NULL DEFAULT FALSE,
    title_confirmed_at          TIMESTAMPTZ,

    -- Completion
    actual_start_datetime       TIMESTAMPTZ,
    actual_end_datetime         TIMESTAMPTZ,
    completed_by                UUID REFERENCES users(id),
    completion_notes            TEXT,

    -- Rescheduling
    reschedule_count            INTEGER DEFAULT 0,
    previous_schedule_id        UUID REFERENCES closing_schedule(id),
    reschedule_reason           TEXT,

    -- Reminders
    reminder_sent_24hr          BOOLEAN NOT NULL DEFAULT FALSE,
    reminder_sent_24hr_at       TIMESTAMPTZ,
    reminder_sent_1hr           BOOLEAN NOT NULL DEFAULT FALSE,
    reminder_sent_1hr_at        TIMESTAMPTZ,

    -- Special Instructions
    special_instructions        TEXT,
    documents_to_bring          TEXT[],

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID REFERENCES users(id),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT closing_schedule_number_unique UNIQUE (tenant_id, schedule_number)
);

-- Indexes
CREATE INDEX idx_closing_schedule_tenant_id ON closing_schedule(tenant_id);
CREATE INDEX idx_closing_schedule_loan_id ON closing_schedule(loan_id);
CREATE INDEX idx_closing_schedule_package_id ON closing_schedule(closing_package_id);
CREATE INDEX idx_closing_schedule_datetime ON closing_schedule(scheduled_datetime)
    WHERE status IN ('scheduled', 'confirmed');
CREATE INDEX idx_closing_schedule_status ON closing_schedule(status)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_closing_schedule_upcoming ON closing_schedule(scheduled_datetime)
    WHERE status IN ('scheduled', 'confirmed')
    AND scheduled_datetime > CURRENT_TIMESTAMP;

-- Trigger for updated_at
CREATE TRIGGER closing_schedule_updated_at
    BEFORE UPDATE ON closing_schedule
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 4. title_orders

Title orders for Qualia and other title company integrations.

```sql
CREATE TABLE title_orders (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Package Association
    closing_package_id          UUID REFERENCES closing_packages(id),

    -- Order Identity
    order_number                VARCHAR(50) NOT NULL,

    -- Title Company Information
    title_company_id            UUID REFERENCES vendors(id),
    title_company_name          VARCHAR(255) NOT NULL,
    title_company_branch        VARCHAR(255),
    title_company_address       JSONB,
    title_company_phone         VARCHAR(20),
    title_company_email         VARCHAR(255),

    -- Qualia Integration
    qualia_order_id             VARCHAR(100),
    qualia_file_number          VARCHAR(100),
    qualia_workflow_status      VARCHAR(50),
    qualia_sync_enabled         BOOLEAN NOT NULL DEFAULT TRUE,
    qualia_last_sync_at         TIMESTAMPTZ,
    qualia_webhook_url          VARCHAR(500),

    -- Title Officer
    title_officer_name          VARCHAR(150),
    title_officer_phone         VARCHAR(20),
    title_officer_email         VARCHAR(255),

    -- Escrow Officer
    escrow_officer_name         VARCHAR(150),
    escrow_officer_phone        VARCHAR(20),
    escrow_officer_email        VARCHAR(255),

    -- Order Type
    order_type                  VARCHAR(30) NOT NULL CHECK (order_type IN (
                                    'full_title',
                                    'title_update',
                                    'title_endorsement',
                                    'title_search_only',
                                    'commitment_only',
                                    'closing_only'
                                )),

    -- Property Information
    property_address            JSONB NOT NULL,
    property_county             VARCHAR(100) NOT NULL,
    property_state              VARCHAR(2) NOT NULL,
    property_type               VARCHAR(50),
    legal_description           TEXT,
    parcel_number               VARCHAR(100),

    -- Transaction Details
    transaction_type            VARCHAR(30) NOT NULL CHECK (transaction_type IN (
                                    'purchase',
                                    'refinance',
                                    'construction',
                                    'heloc',
                                    'cash_out'
                                )),
    purchase_price              DECIMAL(15,2),
    loan_amount                 DECIMAL(15,2) NOT NULL,

    -- Parties
    buyer_names                 TEXT[],
    seller_names                TEXT[],
    vesting_information         TEXT,

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'ordered'
                                    CHECK (status IN (
                                        'pending',
                                        'ordered',
                                        'in_progress',
                                        'commitment_issued',
                                        'commitment_approved',
                                        'clear_to_close',
                                        'closing_scheduled',
                                        'closed',
                                        'policy_issued',
                                        'cancelled',
                                        'on_hold'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Key Dates
    ordered_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    commitment_due_date         DATE,
    commitment_received_date    DATE,
    closing_scheduled_date      DATE,
    actual_closing_date         DATE,
    policy_issued_date          DATE,

    -- Title Commitment Details
    commitment_number           VARCHAR(100),
    commitment_effective_date   DATE,
    commitment_expiration_date  DATE,

    -- Title Policy Details
    owners_policy_number        VARCHAR(100),
    owners_policy_amount        DECIMAL(15,2),
    lenders_policy_number       VARCHAR(100),
    lenders_policy_amount       DECIMAL(15,2),

    -- Fees
    title_search_fee            DECIMAL(10,2),
    title_exam_fee              DECIMAL(10,2),
    closing_fee                 DECIMAL(10,2),
    settlement_fee              DECIMAL(10,2),
    owners_policy_premium       DECIMAL(10,2),
    lenders_policy_premium      DECIMAL(10,2),
    endorsement_fees            DECIMAL(10,2),
    recording_fees              DECIMAL(10,2),
    total_title_fees            DECIMAL(12,2),

    -- Requirements and Exceptions
    title_requirements          JSONB DEFAULT '[]'::JSONB,
    title_exceptions            JSONB DEFAULT '[]'::JSONB,
    schedule_b_exceptions       JSONB DEFAULT '[]'::JSONB,

    -- CPL (Closing Protection Letter)
    cpl_issued                  BOOLEAN NOT NULL DEFAULT FALSE,
    cpl_number                  VARCHAR(100),
    cpl_issued_date             DATE,
    cpl_document_id             UUID REFERENCES documents(id),

    -- Notes
    internal_notes              TEXT,
    title_company_notes         TEXT,

    -- Error Tracking
    has_errors                  BOOLEAN NOT NULL DEFAULT FALSE,
    error_details               JSONB,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID REFERENCES users(id),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT title_orders_number_unique UNIQUE (tenant_id, order_number),
    CONSTRAINT title_orders_qualia_unique UNIQUE (qualia_order_id) WHERE qualia_order_id IS NOT NULL
);

-- Indexes
CREATE INDEX idx_title_orders_tenant_id ON title_orders(tenant_id);
CREATE INDEX idx_title_orders_loan_id ON title_orders(loan_id);
CREATE INDEX idx_title_orders_package_id ON title_orders(closing_package_id)
    WHERE closing_package_id IS NOT NULL;
CREATE INDEX idx_title_orders_number ON title_orders(tenant_id, order_number);
CREATE INDEX idx_title_orders_qualia_id ON title_orders(qualia_order_id)
    WHERE qualia_order_id IS NOT NULL;
CREATE INDEX idx_title_orders_status ON title_orders(status)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_title_orders_company ON title_orders(title_company_id)
    WHERE title_company_id IS NOT NULL;
CREATE INDEX idx_title_orders_closing_date ON title_orders(closing_scheduled_date)
    WHERE closing_scheduled_date IS NOT NULL;
CREATE INDEX idx_title_orders_created_at ON title_orders(created_at DESC);

-- Trigger for updated_at
CREATE TRIGGER title_orders_updated_at
    BEFORE UPDATE ON title_orders
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 5. title_documents

Documents received from or sent to title company.

```sql
CREATE TABLE title_documents (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Title Order Association
    title_order_id              UUID NOT NULL REFERENCES title_orders(id) ON DELETE CASCADE,

    -- Document Association
    document_id                 UUID REFERENCES documents(id),

    -- Document Information
    document_name               VARCHAR(255) NOT NULL,
    document_type               VARCHAR(50) NOT NULL CHECK (document_type IN (
                                    'commitment',
                                    'commitment_update',
                                    'preliminary_report',
                                    'title_search',
                                    'owners_policy',
                                    'lenders_policy',
                                    'endorsement',
                                    'exception_document',
                                    'cpl',
                                    'settlement_statement',
                                    'hud1',
                                    'alta',
                                    'closing_instructions',
                                    'wire_instructions',
                                    'recorded_deed',
                                    'recorded_mortgage',
                                    'payoff_letter',
                                    'subordination',
                                    'other'
                                )),

    -- Qualia Document
    qualia_document_id          VARCHAR(100),

    -- Direction
    direction                   VARCHAR(10) NOT NULL CHECK (direction IN (
                                    'inbound',
                                    'outbound'
                                )),

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'received'
                                    CHECK (status IN (
                                        'pending',
                                        'received',
                                        'reviewed',
                                        'approved',
                                        'rejected',
                                        'superseded'
                                    )),

    -- Review
    reviewed_at                 TIMESTAMPTZ,
    reviewed_by                 UUID REFERENCES users(id),
    review_notes                TEXT,

    -- Effective Dates
    effective_date              DATE,
    expiration_date             DATE,

    -- Version Tracking
    version_number              INTEGER DEFAULT 1,
    supersedes_document_id      UUID REFERENCES title_documents(id),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id)
);

-- Indexes
CREATE INDEX idx_title_documents_order_id ON title_documents(title_order_id);
CREATE INDEX idx_title_documents_document_id ON title_documents(document_id)
    WHERE document_id IS NOT NULL;
CREATE INDEX idx_title_documents_type ON title_documents(document_type);
CREATE INDEX idx_title_documents_qualia_id ON title_documents(qualia_document_id)
    WHERE qualia_document_id IS NOT NULL;
CREATE INDEX idx_title_documents_status ON title_documents(status);

-- Trigger for updated_at
CREATE TRIGGER title_documents_updated_at
    BEFORE UPDATE ON title_documents
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 6. escrow_accounts

Escrow account management for closings.

```sql
CREATE TABLE escrow_accounts (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Title Order Association
    title_order_id              UUID NOT NULL REFERENCES title_orders(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Account Identity
    account_number              VARCHAR(50) NOT NULL,
    escrow_file_number          VARCHAR(100),

    -- Escrow Holder
    escrow_company_name         VARCHAR(255) NOT NULL,
    escrow_company_address      JSONB,
    escrow_officer_name         VARCHAR(150),
    escrow_officer_phone        VARCHAR(20),
    escrow_officer_email        VARCHAR(255),

    -- Bank Account Information (for wire routing)
    bank_name                   VARCHAR(255),
    bank_aba_routing            VARCHAR(9),
    bank_account_number_masked  VARCHAR(20),
    bank_account_type           VARCHAR(20) CHECK (bank_account_type IN (
                                    'checking',
                                    'savings',
                                    'trust'
                                )),

    -- Account Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'open'
                                    CHECK (status IN (
                                        'pending',
                                        'open',
                                        'funded',
                                        'disbursing',
                                        'disbursed',
                                        'reconciled',
                                        'closed',
                                        'cancelled'
                                    )),
    status_changed_at           TIMESTAMPTZ,

    -- Financial Totals
    total_deposits              DECIMAL(15,2) DEFAULT 0,
    total_disbursements         DECIMAL(15,2) DEFAULT 0,
    current_balance             DECIMAL(15,2) DEFAULT 0,

    -- Expected Amounts
    expected_buyer_funds        DECIMAL(15,2),
    expected_seller_funds       DECIMAL(15,2),
    expected_lender_funds       DECIMAL(15,2),

    -- Key Dates
    opened_at                   TIMESTAMPTZ,
    funded_at                   TIMESTAMPTZ,
    disbursed_at                TIMESTAMPTZ,
    closed_at                   TIMESTAMPTZ,

    -- Reconciliation
    is_reconciled               BOOLEAN NOT NULL DEFAULT FALSE,
    reconciled_at               TIMESTAMPTZ,
    reconciled_by               UUID REFERENCES users(id),
    reconciliation_notes        TEXT,

    -- Notes
    notes                       TEXT,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT escrow_accounts_number_unique UNIQUE (tenant_id, account_number)
);

-- Indexes
CREATE INDEX idx_escrow_accounts_tenant_id ON escrow_accounts(tenant_id);
CREATE INDEX idx_escrow_accounts_title_order_id ON escrow_accounts(title_order_id);
CREATE INDEX idx_escrow_accounts_loan_id ON escrow_accounts(loan_id);
CREATE INDEX idx_escrow_accounts_number ON escrow_accounts(tenant_id, account_number);
CREATE INDEX idx_escrow_accounts_status ON escrow_accounts(status)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_escrow_accounts_reconciliation ON escrow_accounts(is_reconciled)
    WHERE status = 'disbursed' AND is_reconciled = FALSE;

-- Trigger for updated_at
CREATE TRIGGER escrow_accounts_updated_at
    BEFORE UPDATE ON escrow_accounts
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 7. wire_instructions

Wire instruction management with fraud prevention controls.

```sql
CREATE TABLE wire_instructions (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Associations
    loan_id                     UUID REFERENCES loans(id),
    escrow_account_id           UUID REFERENCES escrow_accounts(id),
    title_order_id              UUID REFERENCES title_orders(id),

    -- Instruction Identity
    instruction_number          VARCHAR(50) NOT NULL,
    instruction_type            VARCHAR(30) NOT NULL CHECK (instruction_type IN (
                                    'closing_funds',
                                    'earnest_money',
                                    'payoff',
                                    'disbursement',
                                    'refund',
                                    'investor_remittance'
                                )),

    -- Direction
    direction                   VARCHAR(10) NOT NULL CHECK (direction IN (
                                    'incoming',
                                    'outgoing'
                                )),

    -- Beneficiary Information
    beneficiary_name            VARCHAR(255) NOT NULL,
    beneficiary_address_line1   VARCHAR(255),
    beneficiary_address_line2   VARCHAR(255),
    beneficiary_city            VARCHAR(100),
    beneficiary_state           VARCHAR(2),
    beneficiary_zip             VARCHAR(10),
    beneficiary_country         VARCHAR(2) DEFAULT 'US',

    -- Beneficiary Bank Information
    beneficiary_bank_name       VARCHAR(255) NOT NULL,
    beneficiary_bank_address    VARCHAR(255),
    beneficiary_bank_city       VARCHAR(100),
    beneficiary_bank_state      VARCHAR(2),
    beneficiary_aba_routing     VARCHAR(9) NOT NULL,
    beneficiary_account_number  VARCHAR(34) NOT NULL,
    beneficiary_account_type    VARCHAR(20) CHECK (beneficiary_account_type IN (
                                    'checking',
                                    'savings',
                                    'trust'
                                )),
    beneficiary_swift_code      VARCHAR(11),

    -- Intermediary Bank (if applicable)
    intermediary_bank_name      VARCHAR(255),
    intermediary_aba_routing    VARCHAR(9),
    intermediary_account_number VARCHAR(34),

    -- Reference Information
    reference_number            VARCHAR(100),
    additional_instructions     TEXT,
    for_further_credit          VARCHAR(255),

    -- Amount
    wire_amount                 DECIMAL(15,2) NOT NULL,
    currency_code               VARCHAR(3) NOT NULL DEFAULT 'USD',

    -- Source Document
    source_document_id          UUID REFERENCES documents(id),

    -- SECURITY: Verification Chain (Wire Fraud Prevention)
    verification_status         VARCHAR(30) NOT NULL DEFAULT 'unverified'
                                    CHECK (verification_status IN (
                                        'unverified',
                                        'pending_verification',
                                        'callback_pending',
                                        'callback_completed',
                                        'verified',
                                        'verification_failed',
                                        'flagged_suspicious'
                                    )),

    -- Primary Verification
    verified_by                 UUID REFERENCES users(id),
    verified_at                 TIMESTAMPTZ,
    verification_method         VARCHAR(30) CHECK (verification_method IN (
                                    'phone_callback',
                                    'secure_portal',
                                    'in_person',
                                    'known_account',
                                    'bank_verification'
                                )),
    verification_phone_number   VARCHAR(20),
    verification_contact_name   VARCHAR(150),
    verification_notes          TEXT,

    -- Secondary Verification (Dual Control)
    requires_dual_verification  BOOLEAN NOT NULL DEFAULT TRUE,
    secondary_verified_by       UUID REFERENCES users(id),
    secondary_verified_at       TIMESTAMPTZ,
    secondary_verification_notes TEXT,

    -- Change Detection
    previous_instruction_id     UUID REFERENCES wire_instructions(id),
    change_detected             BOOLEAN NOT NULL DEFAULT FALSE,
    change_type                 VARCHAR(30) CHECK (change_type IN (
                                    'new_account',
                                    'routing_change',
                                    'account_change',
                                    'amount_change',
                                    'beneficiary_change'
                                )),
    change_review_required      BOOLEAN NOT NULL DEFAULT FALSE,
    change_reviewed_by          UUID REFERENCES users(id),
    change_reviewed_at          TIMESTAMPTZ,

    -- Fraud Flags
    fraud_check_status          VARCHAR(20) NOT NULL DEFAULT 'pending'
                                    CHECK (fraud_check_status IN (
                                        'pending',
                                        'passed',
                                        'flagged',
                                        'cleared',
                                        'blocked'
                                    )),
    fraud_check_at              TIMESTAMPTZ,
    fraud_flags                 JSONB DEFAULT '[]'::JSONB,
    fraud_score                 INTEGER,

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'draft'
                                    CHECK (status IN (
                                        'draft',
                                        'pending_verification',
                                        'verified',
                                        'approved',
                                        'sent_for_processing',
                                        'completed',
                                        'failed',
                                        'cancelled',
                                        'expired',
                                        'superseded'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Approval
    approved_by                 UUID REFERENCES users(id),
    approved_at                 TIMESTAMPTZ,
    approval_notes              TEXT,

    -- Expiration
    valid_from                  DATE NOT NULL DEFAULT CURRENT_DATE,
    valid_until                 DATE NOT NULL,
    is_expired                  BOOLEAN GENERATED ALWAYS AS (valid_until < CURRENT_DATE) STORED,

    -- Version Control
    version_number              INTEGER NOT NULL DEFAULT 1,
    supersedes_instruction_id   UUID REFERENCES wire_instructions(id),

    -- Audit Trail (immutable)
    instruction_hash            VARCHAR(64) NOT NULL,
    audit_trail                 JSONB DEFAULT '[]'::JSONB,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID REFERENCES users(id),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT wire_instructions_number_unique UNIQUE (tenant_id, instruction_number),
    CONSTRAINT wire_instructions_valid_dates CHECK (valid_until >= valid_from),
    CONSTRAINT wire_instructions_amount_positive CHECK (wire_amount > 0)
);

-- Indexes
CREATE INDEX idx_wire_instructions_tenant_id ON wire_instructions(tenant_id);
CREATE INDEX idx_wire_instructions_loan_id ON wire_instructions(loan_id)
    WHERE loan_id IS NOT NULL;
CREATE INDEX idx_wire_instructions_escrow_id ON wire_instructions(escrow_account_id)
    WHERE escrow_account_id IS NOT NULL;
CREATE INDEX idx_wire_instructions_number ON wire_instructions(tenant_id, instruction_number);
CREATE INDEX idx_wire_instructions_status ON wire_instructions(status)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_wire_instructions_verification ON wire_instructions(verification_status)
    WHERE status NOT IN ('completed', 'cancelled', 'expired');
CREATE INDEX idx_wire_instructions_fraud_check ON wire_instructions(fraud_check_status)
    WHERE fraud_check_status IN ('pending', 'flagged');
CREATE INDEX idx_wire_instructions_expiration ON wire_instructions(valid_until)
    WHERE status NOT IN ('completed', 'cancelled', 'expired');
CREATE INDEX idx_wire_instructions_routing ON wire_instructions(beneficiary_aba_routing);
CREATE INDEX idx_wire_instructions_hash ON wire_instructions(instruction_hash);

-- Trigger for updated_at
CREATE TRIGGER wire_instructions_updated_at
    BEFORE UPDATE ON wire_instructions
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- Function to compute instruction hash
CREATE OR REPLACE FUNCTION compute_wire_instruction_hash()
RETURNS TRIGGER AS $$
BEGIN
    NEW.instruction_hash := encode(
        sha256(
            (COALESCE(NEW.beneficiary_name, '') ||
             COALESCE(NEW.beneficiary_aba_routing, '') ||
             COALESCE(NEW.beneficiary_account_number, '') ||
             COALESCE(NEW.wire_amount::TEXT, '') ||
             COALESCE(NEW.reference_number, ''))::bytea
        ),
        'hex'
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER wire_instructions_compute_hash
    BEFORE INSERT OR UPDATE ON wire_instructions
    FOR EACH ROW
    EXECUTE FUNCTION compute_wire_instruction_hash();
```

### 8. wire_transfers

Actual wire transfer execution records.

```sql
CREATE TABLE wire_transfers (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Wire Instruction Association
    wire_instruction_id         UUID NOT NULL REFERENCES wire_instructions(id),

    -- Loan Association
    loan_id                     UUID REFERENCES loans(id),

    -- Transfer Identity
    transfer_number             VARCHAR(50) NOT NULL,

    -- Bank Reference Numbers
    fed_reference_number        VARCHAR(50),
    bank_reference_number       VARCHAR(100),
    confirmation_number         VARCHAR(100),

    -- Transfer Details
    transfer_amount             DECIMAL(15,2) NOT NULL,
    currency_code               VARCHAR(3) NOT NULL DEFAULT 'USD',

    -- Sender Information
    sender_bank_name            VARCHAR(255),
    sender_aba_routing          VARCHAR(9),
    sender_account_masked       VARCHAR(20),

    -- Execution Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'pending'
                                    CHECK (status IN (
                                        'pending',
                                        'initiated',
                                        'processing',
                                        'sent',
                                        'completed',
                                        'failed',
                                        'returned',
                                        'cancelled',
                                        'reversed'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,

    -- Timestamps
    initiated_at                TIMESTAMPTZ,
    initiated_by                UUID REFERENCES users(id),
    sent_at                     TIMESTAMPTZ,
    completed_at                TIMESTAMPTZ,
    failed_at                   TIMESTAMPTZ,

    -- Failure Details
    failure_code                VARCHAR(50),
    failure_reason              TEXT,
    failure_details             JSONB,

    -- Return Details
    return_reason_code          VARCHAR(10),
    return_reason               TEXT,
    returned_at                 TIMESTAMPTZ,
    return_amount               DECIMAL(15,2),

    -- Reversal Details
    reversal_reason             TEXT,
    reversed_at                 TIMESTAMPTZ,
    reversal_reference          VARCHAR(100),

    -- Treasury Integration
    treasury_system             VARCHAR(50),
    treasury_transaction_id     VARCHAR(100),
    treasury_batch_id           VARCHAR(100),
    treasury_response           JSONB,

    -- Timing
    expected_completion_date    DATE,
    actual_value_date           DATE,

    -- Fees
    wire_fee                    DECIMAL(10,2),
    fee_paid_by                 VARCHAR(20) CHECK (fee_paid_by IN (
                                    'sender',
                                    'recipient',
                                    'shared'
                                )),

    -- Audit Trail
    audit_trail                 JSONB DEFAULT '[]'::JSONB,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT wire_transfers_number_unique UNIQUE (tenant_id, transfer_number),
    CONSTRAINT wire_transfers_amount_positive CHECK (transfer_amount > 0)
);

-- Indexes
CREATE INDEX idx_wire_transfers_tenant_id ON wire_transfers(tenant_id);
CREATE INDEX idx_wire_transfers_instruction_id ON wire_transfers(wire_instruction_id);
CREATE INDEX idx_wire_transfers_loan_id ON wire_transfers(loan_id)
    WHERE loan_id IS NOT NULL;
CREATE INDEX idx_wire_transfers_number ON wire_transfers(tenant_id, transfer_number);
CREATE INDEX idx_wire_transfers_status ON wire_transfers(status)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_wire_transfers_fed_ref ON wire_transfers(fed_reference_number)
    WHERE fed_reference_number IS NOT NULL;
CREATE INDEX idx_wire_transfers_pending ON wire_transfers(status, initiated_at)
    WHERE status IN ('pending', 'initiated', 'processing', 'sent');
CREATE INDEX idx_wire_transfers_created_at ON wire_transfers(created_at DESC);

-- Trigger for updated_at
CREATE TRIGGER wire_transfers_updated_at
    BEFORE UPDATE ON wire_transfers
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 9. funding_conditions

Conditions that must be satisfied before funding.

```sql
CREATE TABLE funding_conditions (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Package Association
    closing_package_id          UUID REFERENCES closing_packages(id),

    -- Condition Identity
    condition_number            VARCHAR(50) NOT NULL,

    -- Condition Definition
    condition_name              VARCHAR(255) NOT NULL,
    condition_description       TEXT,
    condition_category          VARCHAR(50) NOT NULL CHECK (condition_category IN (
                                    'document',
                                    'verification',
                                    'title',
                                    'insurance',
                                    'financial',
                                    'compliance',
                                    'investor',
                                    'other'
                                )),

    -- Condition Type
    condition_type              VARCHAR(30) NOT NULL CHECK (condition_type IN (
                                    'prior_to_funding',
                                    'prior_to_docs',
                                    'prior_to_closing',
                                    'at_closing',
                                    'post_closing',
                                    'trailing'
                                )),

    -- Priority
    priority                    VARCHAR(10) NOT NULL DEFAULT 'normal'
                                    CHECK (priority IN ('low', 'normal', 'high', 'critical')),
    is_blocking                 BOOLEAN NOT NULL DEFAULT TRUE,

    -- Responsibility
    responsible_party           VARCHAR(30) NOT NULL CHECK (responsible_party IN (
                                    'borrower',
                                    'lender',
                                    'title_company',
                                    'appraiser',
                                    'insurance',
                                    'employer',
                                    'third_party',
                                    'investor'
                                )),
    assigned_to                 UUID REFERENCES users(id),

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'pending'
                                    CHECK (status IN (
                                        'pending',
                                        'in_progress',
                                        'received',
                                        'under_review',
                                        'satisfied',
                                        'waived',
                                        'not_applicable',
                                        'failed'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Satisfaction
    satisfied_at                TIMESTAMPTZ,
    satisfied_by                UUID REFERENCES users(id),
    satisfaction_notes          TEXT,
    satisfaction_document_id    UUID REFERENCES documents(id),

    -- Waiver
    waived_at                   TIMESTAMPTZ,
    waived_by                   UUID REFERENCES users(id),
    waiver_reason               TEXT,
    waiver_approved_by          UUID REFERENCES users(id),
    waiver_requires_approval    BOOLEAN NOT NULL DEFAULT TRUE,

    -- Due Date
    due_date                    DATE,
    is_overdue                  BOOLEAN GENERATED ALWAYS AS (
                                    due_date < CURRENT_DATE AND
                                    status NOT IN ('satisfied', 'waived', 'not_applicable')
                                ) STORED,

    -- Original Underwriting Condition Link
    underwriting_condition_id   UUID REFERENCES conditions(id),

    -- Investor Requirements
    investor_required           BOOLEAN NOT NULL DEFAULT FALSE,
    investor_id                 UUID,
    investor_condition_code     VARCHAR(50),

    -- Notes
    internal_notes              TEXT,
    borrower_instructions       TEXT,

    -- Reminders
    reminder_sent               BOOLEAN NOT NULL DEFAULT FALSE,
    reminder_sent_at            TIMESTAMPTZ,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID REFERENCES users(id),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT funding_conditions_number_unique UNIQUE (tenant_id, condition_number)
);

-- Indexes
CREATE INDEX idx_funding_conditions_tenant_id ON funding_conditions(tenant_id);
CREATE INDEX idx_funding_conditions_loan_id ON funding_conditions(loan_id);
CREATE INDEX idx_funding_conditions_package_id ON funding_conditions(closing_package_id)
    WHERE closing_package_id IS NOT NULL;
CREATE INDEX idx_funding_conditions_number ON funding_conditions(tenant_id, condition_number);
CREATE INDEX idx_funding_conditions_status ON funding_conditions(status)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_funding_conditions_type ON funding_conditions(condition_type);
CREATE INDEX idx_funding_conditions_blocking ON funding_conditions(is_blocking)
    WHERE is_blocking = TRUE AND status NOT IN ('satisfied', 'waived', 'not_applicable');
CREATE INDEX idx_funding_conditions_overdue ON funding_conditions(due_date)
    WHERE status NOT IN ('satisfied', 'waived', 'not_applicable');
CREATE INDEX idx_funding_conditions_assigned ON funding_conditions(assigned_to)
    WHERE assigned_to IS NOT NULL AND status NOT IN ('satisfied', 'waived', 'not_applicable');

-- Trigger for updated_at
CREATE TRIGGER funding_conditions_updated_at
    BEFORE UPDATE ON funding_conditions
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 10. funding_requests

Funding request records.

```sql
CREATE TABLE funding_requests (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Package Association
    closing_package_id          UUID NOT NULL REFERENCES closing_packages(id),

    -- Request Identity
    request_number              VARCHAR(50) NOT NULL,

    -- Funding Details
    funding_type                VARCHAR(30) NOT NULL CHECK (funding_type IN (
                                    'table_funding',
                                    'warehouse_funding',
                                    'direct_funding',
                                    'correspondent_funding'
                                )),

    -- Amounts
    requested_amount            DECIMAL(15,2) NOT NULL,
    approved_amount             DECIMAL(15,2),
    funded_amount               DECIMAL(15,2),

    -- Warehouse Line (if applicable)
    warehouse_bank_id           UUID REFERENCES vendors(id),
    warehouse_bank_name         VARCHAR(255),
    warehouse_line_id           VARCHAR(100),
    warehouse_advance_rate      DECIMAL(5,4),

    -- Wire Instructions
    wire_instruction_id         UUID REFERENCES wire_instructions(id),

    -- Funding Source
    funding_source              VARCHAR(30) NOT NULL CHECK (funding_source IN (
                                    'warehouse_line',
                                    'operating_account',
                                    'investor_direct',
                                    'aggregator'
                                )),

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'draft'
                                    CHECK (status IN (
                                        'draft',
                                        'pending_conditions',
                                        'conditions_cleared',
                                        'submitted',
                                        'under_review',
                                        'approved',
                                        'funded',
                                        'rejected',
                                        'cancelled',
                                        'returned'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Condition Verification
    all_conditions_satisfied    BOOLEAN NOT NULL DEFAULT FALSE,
    conditions_verified_at      TIMESTAMPTZ,
    conditions_verified_by      UUID REFERENCES users(id),
    outstanding_conditions      INTEGER DEFAULT 0,

    -- Approval Workflow
    submitted_at                TIMESTAMPTZ,
    submitted_by                UUID REFERENCES users(id),
    reviewed_at                 TIMESTAMPTZ,
    reviewed_by                 UUID REFERENCES users(id),
    approved_at                 TIMESTAMPTZ,
    approved_by                 UUID REFERENCES users(id),
    approval_notes              TEXT,

    -- Rejection Details
    rejected_at                 TIMESTAMPTZ,
    rejected_by                 UUID REFERENCES users(id),
    rejection_reason            TEXT,

    -- Funding Execution
    funded_at                   TIMESTAMPTZ,
    funded_by                   UUID REFERENCES users(id),
    funding_reference           VARCHAR(100),

    -- Timing
    requested_funding_date      DATE NOT NULL,
    actual_funding_date         DATE,

    -- Cut-off Time
    funding_cutoff_time         TIME,
    met_cutoff                  BOOLEAN,

    -- Return Details
    returned_at                 TIMESTAMPTZ,
    return_reason               TEXT,
    return_amount               DECIMAL(15,2),

    -- Checklist Verification
    checklist_complete          BOOLEAN NOT NULL DEFAULT FALSE,
    checklist_items             JSONB DEFAULT '[]'::JSONB,

    -- Notes
    internal_notes              TEXT,
    funder_notes                TEXT,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID REFERENCES users(id),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT funding_requests_number_unique UNIQUE (tenant_id, request_number),
    CONSTRAINT funding_requests_amount_positive CHECK (requested_amount > 0)
);

-- Indexes
CREATE INDEX idx_funding_requests_tenant_id ON funding_requests(tenant_id);
CREATE INDEX idx_funding_requests_loan_id ON funding_requests(loan_id);
CREATE INDEX idx_funding_requests_package_id ON funding_requests(closing_package_id);
CREATE INDEX idx_funding_requests_number ON funding_requests(tenant_id, request_number);
CREATE INDEX idx_funding_requests_status ON funding_requests(status)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_funding_requests_funding_date ON funding_requests(requested_funding_date)
    WHERE status IN ('submitted', 'approved');
CREATE INDEX idx_funding_requests_warehouse ON funding_requests(warehouse_bank_id)
    WHERE warehouse_bank_id IS NOT NULL;
CREATE INDEX idx_funding_requests_pending ON funding_requests(status, requested_funding_date)
    WHERE status IN ('submitted', 'under_review', 'approved');

-- Trigger for updated_at
CREATE TRIGGER funding_requests_updated_at
    BEFORE UPDATE ON funding_requests
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 11. funding_confirmations

Funding confirmation records.

```sql
CREATE TABLE funding_confirmations (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Funding Request Association
    funding_request_id          UUID NOT NULL REFERENCES funding_requests(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Confirmation Identity
    confirmation_number         VARCHAR(50) NOT NULL,

    -- Wire Transfer Association
    wire_transfer_id            UUID REFERENCES wire_transfers(id),

    -- Confirmation Details
    funded_amount               DECIMAL(15,2) NOT NULL,
    funding_date                DATE NOT NULL,
    value_date                  DATE,

    -- Source Account
    source_bank_name            VARCHAR(255),
    source_account_masked       VARCHAR(20),

    -- Destination Account
    destination_bank_name       VARCHAR(255),
    destination_account_masked  VARCHAR(20),

    -- Reference Numbers
    fed_reference_number        VARCHAR(50),
    bank_reference_number       VARCHAR(100),
    warehouse_reference         VARCHAR(100),

    -- Confirmation Source
    confirmation_source         VARCHAR(30) NOT NULL CHECK (confirmation_source IN (
                                    'wire_confirmation',
                                    'bank_statement',
                                    'warehouse_report',
                                    'treasury_system',
                                    'manual_entry'
                                )),
    confirmation_document_id    UUID REFERENCES documents(id),

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'confirmed'
                                    CHECK (status IN (
                                        'pending',
                                        'confirmed',
                                        'reconciled',
                                        'disputed',
                                        'reversed'
                                    )),

    -- Reconciliation
    reconciled_at               TIMESTAMPTZ,
    reconciled_by               UUID REFERENCES users(id),
    reconciliation_notes        TEXT,

    -- Variance
    has_variance                BOOLEAN NOT NULL DEFAULT FALSE,
    variance_amount             DECIMAL(15,2),
    variance_reason             TEXT,
    variance_resolved           BOOLEAN DEFAULT FALSE,
    variance_resolved_at        TIMESTAMPTZ,

    -- Reversal Details
    reversed_at                 TIMESTAMPTZ,
    reversal_reason             TEXT,
    reversal_reference          VARCHAR(100),

    -- Notes
    notes                       TEXT,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT funding_confirmations_number_unique UNIQUE (tenant_id, confirmation_number)
);

-- Indexes
CREATE INDEX idx_funding_confirmations_tenant_id ON funding_confirmations(tenant_id);
CREATE INDEX idx_funding_confirmations_request_id ON funding_confirmations(funding_request_id);
CREATE INDEX idx_funding_confirmations_loan_id ON funding_confirmations(loan_id);
CREATE INDEX idx_funding_confirmations_number ON funding_confirmations(tenant_id, confirmation_number);
CREATE INDEX idx_funding_confirmations_wire_id ON funding_confirmations(wire_transfer_id)
    WHERE wire_transfer_id IS NOT NULL;
CREATE INDEX idx_funding_confirmations_status ON funding_confirmations(status);
CREATE INDEX idx_funding_confirmations_funding_date ON funding_confirmations(funding_date);
CREATE INDEX idx_funding_confirmations_variance ON funding_confirmations(has_variance)
    WHERE has_variance = TRUE AND variance_resolved = FALSE;

-- Trigger for updated_at
CREATE TRIGGER funding_confirmations_updated_at
    BEFORE UPDATE ON funding_confirmations
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 12. post_closing_qc

Post-closing quality control reviews.

```sql
CREATE TABLE post_closing_qc (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Package Association
    closing_package_id          UUID NOT NULL REFERENCES closing_packages(id),

    -- QC Identity
    qc_number                   VARCHAR(50) NOT NULL,

    -- QC Type
    qc_type                     VARCHAR(30) NOT NULL CHECK (qc_type IN (
                                    'standard',
                                    'prefunding',
                                    'post_closing',
                                    'targeted',
                                    'random_sample',
                                    'investor_required',
                                    'repurchase_review'
                                )),

    -- Selection Method
    selection_method            VARCHAR(30) NOT NULL CHECK (selection_method IN (
                                    'random',
                                    'discretionary',
                                    'mandatory',
                                    'adverse_selection',
                                    'epr_selection',
                                    'investor_request'
                                )),
    selection_reason            TEXT,

    -- Assignment
    assigned_to                 UUID REFERENCES users(id),
    assigned_at                 TIMESTAMPTZ,
    assigned_by                 UUID REFERENCES users(id),

    -- QC Vendor (if outsourced)
    qc_vendor_id                UUID REFERENCES vendors(id),
    qc_vendor_name              VARCHAR(255),
    qc_vendor_order_id          VARCHAR(100),

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'pending'
                                    CHECK (status IN (
                                        'pending',
                                        'assigned',
                                        'in_progress',
                                        'findings_review',
                                        'completed',
                                        'escalated',
                                        'cancelled'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Review Dates
    started_at                  TIMESTAMPTZ,
    completed_at                TIMESTAMPTZ,
    due_date                    DATE,

    -- Results
    overall_grade               VARCHAR(20) CHECK (overall_grade IN (
                                    'pass',
                                    'pass_with_conditions',
                                    'fail',
                                    'critical_fail',
                                    'incomplete'
                                )),

    -- Findings Summary
    total_findings              INTEGER DEFAULT 0,
    critical_findings           INTEGER DEFAULT 0,
    major_findings              INTEGER DEFAULT 0,
    minor_findings              INTEGER DEFAULT 0,
    findings_resolved           INTEGER DEFAULT 0,
    findings_open               INTEGER DEFAULT 0,

    -- Checklist Progress
    checklist_items_total       INTEGER DEFAULT 0,
    checklist_items_complete    INTEGER DEFAULT 0,
    checklist_items_failed      INTEGER DEFAULT 0,

    -- Document Review
    documents_reviewed          INTEGER DEFAULT 0,
    documents_with_issues       INTEGER DEFAULT 0,

    -- Calculation Verification
    calculations_verified       BOOLEAN NOT NULL DEFAULT FALSE,
    calculation_variances       JSONB DEFAULT '[]'::JSONB,

    -- Compliance Review
    compliance_verified         BOOLEAN NOT NULL DEFAULT FALSE,
    compliance_issues           JSONB DEFAULT '[]'::JSONB,

    -- Data Integrity
    data_integrity_verified     BOOLEAN NOT NULL DEFAULT FALSE,
    data_discrepancies          JSONB DEFAULT '[]'::JSONB,

    -- Investor Eligibility
    investor_eligible           BOOLEAN,
    investor_eligibility_issues JSONB DEFAULT '[]'::JSONB,

    -- Repurchase Risk
    repurchase_risk_flag        BOOLEAN NOT NULL DEFAULT FALSE,
    repurchase_risk_reason      TEXT,

    -- Sign-off
    qc_reviewer_id              UUID REFERENCES users(id),
    qc_reviewer_sign_off        BOOLEAN NOT NULL DEFAULT FALSE,
    qc_reviewer_sign_off_at     TIMESTAMPTZ,

    -- Manager Review
    manager_review_required     BOOLEAN NOT NULL DEFAULT FALSE,
    manager_reviewer_id         UUID REFERENCES users(id),
    manager_sign_off            BOOLEAN NOT NULL DEFAULT FALSE,
    manager_sign_off_at         TIMESTAMPTZ,
    manager_notes               TEXT,

    -- Final Report
    report_document_id          UUID REFERENCES documents(id),
    report_generated_at         TIMESTAMPTZ,

    -- Notes
    qc_notes                    TEXT,
    internal_notes              TEXT,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID REFERENCES users(id),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT post_closing_qc_number_unique UNIQUE (tenant_id, qc_number)
);

-- Indexes
CREATE INDEX idx_post_closing_qc_tenant_id ON post_closing_qc(tenant_id);
CREATE INDEX idx_post_closing_qc_loan_id ON post_closing_qc(loan_id);
CREATE INDEX idx_post_closing_qc_package_id ON post_closing_qc(closing_package_id);
CREATE INDEX idx_post_closing_qc_number ON post_closing_qc(tenant_id, qc_number);
CREATE INDEX idx_post_closing_qc_status ON post_closing_qc(status)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_post_closing_qc_assigned ON post_closing_qc(assigned_to)
    WHERE assigned_to IS NOT NULL AND status IN ('assigned', 'in_progress');
CREATE INDEX idx_post_closing_qc_due_date ON post_closing_qc(due_date)
    WHERE status NOT IN ('completed', 'cancelled');
CREATE INDEX idx_post_closing_qc_grade ON post_closing_qc(overall_grade)
    WHERE overall_grade IS NOT NULL;
CREATE INDEX idx_post_closing_qc_repurchase ON post_closing_qc(repurchase_risk_flag)
    WHERE repurchase_risk_flag = TRUE;
CREATE INDEX idx_post_closing_qc_vendor ON post_closing_qc(qc_vendor_id)
    WHERE qc_vendor_id IS NOT NULL;

-- Trigger for updated_at
CREATE TRIGGER post_closing_qc_updated_at
    BEFORE UPDATE ON post_closing_qc
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 13. qc_findings

Individual QC findings within a review.

```sql
CREATE TABLE qc_findings (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- QC Review Association
    post_closing_qc_id          UUID NOT NULL REFERENCES post_closing_qc(id) ON DELETE CASCADE,

    -- Finding Identity
    finding_number              VARCHAR(50) NOT NULL,

    -- Finding Category
    category                    VARCHAR(50) NOT NULL CHECK (category IN (
                                    'documentation',
                                    'calculation',
                                    'compliance',
                                    'data_integrity',
                                    'underwriting',
                                    'appraisal',
                                    'title',
                                    'insurance',
                                    'closing',
                                    'fraud_indicator',
                                    'investor_requirement',
                                    'other'
                                )),

    -- Finding Subcategory
    subcategory                 VARCHAR(100),

    -- Severity
    severity                    VARCHAR(20) NOT NULL CHECK (severity IN (
                                    'critical',
                                    'major',
                                    'minor',
                                    'observation'
                                )),

    -- Finding Details
    finding_code                VARCHAR(50),
    finding_title               VARCHAR(255) NOT NULL,
    finding_description         TEXT NOT NULL,

    -- Affected Area
    affected_document_id        UUID REFERENCES documents(id),
    affected_field              VARCHAR(100),
    affected_value              TEXT,
    expected_value              TEXT,

    -- Checklist Item Reference
    checklist_item_code         VARCHAR(50),
    checklist_item_name         VARCHAR(255),

    -- Impact Assessment
    investor_impact             BOOLEAN NOT NULL DEFAULT FALSE,
    compliance_impact           BOOLEAN NOT NULL DEFAULT FALSE,
    repurchase_risk             BOOLEAN NOT NULL DEFAULT FALSE,

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'open'
                                    CHECK (status IN (
                                        'open',
                                        'in_progress',
                                        'pending_response',
                                        'resolved',
                                        'waived',
                                        'escalated',
                                        'closed_no_action'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Response
    response_due_date           DATE,
    response_received_at        TIMESTAMPTZ,
    response_notes              TEXT,

    -- Resolution
    resolution_type             VARCHAR(30) CHECK (resolution_type IN (
                                    'corrected',
                                    'explained',
                                    'waived',
                                    'accepted',
                                    'cured',
                                    'not_curable'
                                )),
    resolution_notes            TEXT,
    resolved_at                 TIMESTAMPTZ,
    resolved_by                 UUID REFERENCES users(id),
    resolution_document_id      UUID REFERENCES documents(id),

    -- Waiver (if applicable)
    waiver_required             BOOLEAN NOT NULL DEFAULT FALSE,
    waiver_approved             BOOLEAN,
    waiver_approved_by          UUID REFERENCES users(id),
    waiver_approved_at          TIMESTAMPTZ,
    waiver_reason               TEXT,

    -- Escalation
    escalated_to                UUID REFERENCES users(id),
    escalated_at                TIMESTAMPTZ,
    escalation_reason           TEXT,

    -- Root Cause
    root_cause                  VARCHAR(50) CHECK (root_cause IN (
                                    'human_error',
                                    'system_error',
                                    'process_gap',
                                    'training_issue',
                                    'vendor_error',
                                    'borrower_misrepresentation',
                                    'other'
                                )),
    root_cause_notes            TEXT,

    -- Responsible Party
    responsible_party           VARCHAR(30) CHECK (responsible_party IN (
                                    'processor',
                                    'underwriter',
                                    'closer',
                                    'funder',
                                    'vendor',
                                    'borrower',
                                    'title_company',
                                    'other'
                                )),
    responsible_user_id         UUID REFERENCES users(id),

    -- Notes
    internal_notes              TEXT,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),

    -- Constraints
    CONSTRAINT qc_findings_number_unique UNIQUE (post_closing_qc_id, finding_number)
);

-- Indexes
CREATE INDEX idx_qc_findings_qc_id ON qc_findings(post_closing_qc_id);
CREATE INDEX idx_qc_findings_number ON qc_findings(finding_number);
CREATE INDEX idx_qc_findings_category ON qc_findings(category);
CREATE INDEX idx_qc_findings_severity ON qc_findings(severity);
CREATE INDEX idx_qc_findings_status ON qc_findings(status)
    WHERE status NOT IN ('resolved', 'waived', 'closed_no_action');
CREATE INDEX idx_qc_findings_repurchase ON qc_findings(repurchase_risk)
    WHERE repurchase_risk = TRUE;
CREATE INDEX idx_qc_findings_response_due ON qc_findings(response_due_date)
    WHERE status = 'pending_response';
CREATE INDEX idx_qc_findings_responsible ON qc_findings(responsible_user_id)
    WHERE responsible_user_id IS NOT NULL;

-- Trigger for updated_at
CREATE TRIGGER qc_findings_updated_at
    BEFORE UPDATE ON qc_findings
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 14. investor_delivery

Investor delivery tracking for loan sale.

```sql
CREATE TABLE investor_delivery (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Package Association
    closing_package_id          UUID NOT NULL REFERENCES closing_packages(id),

    -- Delivery Identity
    delivery_number             VARCHAR(50) NOT NULL,

    -- Investor Information
    investor_id                 UUID NOT NULL REFERENCES investors(id),
    investor_name               VARCHAR(255) NOT NULL,
    investor_loan_number        VARCHAR(100),
    commitment_number           VARCHAR(100),

    -- Delivery Type
    delivery_type               VARCHAR(30) NOT NULL CHECK (delivery_type IN (
                                    'whole_loan',
                                    'mbs_pool',
                                    'correspondent',
                                    'bulk_sale'
                                )),

    -- Pool Information (if MBS)
    pool_number                 VARCHAR(50),
    pool_type                   VARCHAR(50),
    pool_issue_date             DATE,

    -- Delivery Method
    delivery_method             VARCHAR(30) NOT NULL CHECK (delivery_method IN (
                                    'physical',
                                    'electronic',
                                    'hybrid'
                                )),

    -- Custodian Information
    custodian_id                UUID REFERENCES vendors(id),
    custodian_name              VARCHAR(255),
    custodian_account_number    VARCHAR(100),

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'pending'
                                    CHECK (status IN (
                                        'pending',
                                        'preparing',
                                        'ready_to_ship',
                                        'shipped',
                                        'delivered',
                                        'received_by_custodian',
                                        'under_review',
                                        'accepted',
                                        'rejected',
                                        'suspended',
                                        'purchased',
                                        'returned'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Key Dates
    scheduled_delivery_date     DATE,
    actual_delivery_date        DATE,
    custodian_received_date     DATE,
    investor_review_date        DATE,
    purchase_date               DATE,

    -- Purchase Details
    purchase_price              DECIMAL(15,2),
    purchase_price_percent      DECIMAL(7,5),
    srp_amount                  DECIMAL(12,2),
    net_funding_amount          DECIMAL(15,2),

    -- Document Tracking
    required_documents          INTEGER DEFAULT 0,
    delivered_documents         INTEGER DEFAULT 0,
    trailing_documents          INTEGER DEFAULT 0,
    documents_complete          BOOLEAN NOT NULL DEFAULT FALSE,

    -- Collateral File
    collateral_file_complete    BOOLEAN NOT NULL DEFAULT FALSE,
    note_delivered              BOOLEAN NOT NULL DEFAULT FALSE,
    note_delivery_date          DATE,
    security_instrument_delivered BOOLEAN NOT NULL DEFAULT FALSE,
    security_instrument_date    DATE,

    -- Recording Status
    all_documents_recorded      BOOLEAN NOT NULL DEFAULT FALSE,
    recording_complete_date     DATE,

    -- Review Results
    initial_review_passed       BOOLEAN,
    initial_review_date         DATE,
    initial_review_findings     JSONB DEFAULT '[]'::JSONB,

    -- Final Review
    final_review_passed         BOOLEAN,
    final_review_date           DATE,
    final_review_findings       JSONB DEFAULT '[]'::JSONB,

    -- Rejection Details
    rejection_date              DATE,
    rejection_reason            TEXT,
    rejection_codes             TEXT[],
    cure_deadline               DATE,

    -- Return Details
    return_date                 DATE,
    return_reason               TEXT,
    return_tracking             VARCHAR(100),

    -- Purchase Advice
    purchase_advice_received    BOOLEAN NOT NULL DEFAULT FALSE,
    purchase_advice_date        DATE,
    purchase_advice_document_id UUID REFERENCES documents(id),

    -- Bailee Letter
    bailee_letter_id            UUID REFERENCES bailee_letters(id),

    -- Notes
    investor_notes              TEXT,
    internal_notes              TEXT,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID REFERENCES users(id),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT investor_delivery_number_unique UNIQUE (tenant_id, delivery_number)
);

-- Indexes
CREATE INDEX idx_investor_delivery_tenant_id ON investor_delivery(tenant_id);
CREATE INDEX idx_investor_delivery_loan_id ON investor_delivery(loan_id);
CREATE INDEX idx_investor_delivery_package_id ON investor_delivery(closing_package_id);
CREATE INDEX idx_investor_delivery_number ON investor_delivery(tenant_id, delivery_number);
CREATE INDEX idx_investor_delivery_investor_id ON investor_delivery(investor_id);
CREATE INDEX idx_investor_delivery_status ON investor_delivery(status)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_investor_delivery_scheduled ON investor_delivery(scheduled_delivery_date)
    WHERE status IN ('pending', 'preparing', 'ready_to_ship');
CREATE INDEX idx_investor_delivery_custodian ON investor_delivery(custodian_id)
    WHERE custodian_id IS NOT NULL;
CREATE INDEX idx_investor_delivery_pool ON investor_delivery(pool_number)
    WHERE pool_number IS NOT NULL;
CREATE INDEX idx_investor_delivery_purchase ON investor_delivery(purchase_date)
    WHERE purchase_date IS NOT NULL;

-- Trigger for updated_at
CREATE TRIGGER investor_delivery_updated_at
    BEFORE UPDATE ON investor_delivery
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 15. shipping_tracking

Physical document shipping tracking.

```sql
CREATE TABLE shipping_tracking (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Delivery Association
    investor_delivery_id        UUID NOT NULL REFERENCES investor_delivery(id),

    -- Tracking Identity
    tracking_number             VARCHAR(100) NOT NULL,

    -- Carrier Information
    carrier                     VARCHAR(50) NOT NULL CHECK (carrier IN (
                                    'fedex',
                                    'ups',
                                    'usps',
                                    'dhl',
                                    'courier',
                                    'other'
                                )),
    carrier_account             VARCHAR(100),
    service_type                VARCHAR(50),

    -- Shipment Details
    shipment_type               VARCHAR(30) NOT NULL CHECK (shipment_type IN (
                                    'initial_delivery',
                                    'trailing_documents',
                                    'return_shipment',
                                    'correction'
                                )),
    package_count               INTEGER NOT NULL DEFAULT 1,
    weight_lbs                  DECIMAL(10,2),

    -- Origin
    origin_name                 VARCHAR(255),
    origin_address_line1        VARCHAR(255),
    origin_address_line2        VARCHAR(255),
    origin_city                 VARCHAR(100),
    origin_state                VARCHAR(2),
    origin_zip                  VARCHAR(10),

    -- Destination
    destination_name            VARCHAR(255) NOT NULL,
    destination_address_line1   VARCHAR(255) NOT NULL,
    destination_address_line2   VARCHAR(255),
    destination_city            VARCHAR(100) NOT NULL,
    destination_state           VARCHAR(2) NOT NULL,
    destination_zip             VARCHAR(10) NOT NULL,
    destination_attention       VARCHAR(150),

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'label_created'
                                    CHECK (status IN (
                                        'label_created',
                                        'picked_up',
                                        'in_transit',
                                        'out_for_delivery',
                                        'delivered',
                                        'exception',
                                        'returned',
                                        'lost'
                                    )),
    status_changed_at           TIMESTAMPTZ,

    -- Dates
    ship_date                   DATE,
    estimated_delivery_date     DATE,
    actual_delivery_date        DATE,
    delivery_time               TIME,

    -- Delivery Confirmation
    signed_by                   VARCHAR(150),
    delivery_location           VARCHAR(100),
    proof_of_delivery_url       VARCHAR(500),

    -- Exception Handling
    exception_code              VARCHAR(50),
    exception_reason            TEXT,
    exception_resolved          BOOLEAN DEFAULT FALSE,
    exception_resolved_at       TIMESTAMPTZ,

    -- Cost
    shipping_cost               DECIMAL(10,2),
    insurance_amount            DECIMAL(15,2),

    -- Contents
    contents_description        TEXT,
    document_count              INTEGER,
    contains_original_note      BOOLEAN NOT NULL DEFAULT FALSE,

    -- Insurance and Declaration
    declared_value              DECIMAL(15,2),
    is_insured                  BOOLEAN NOT NULL DEFAULT TRUE,

    -- Carrier Updates
    last_carrier_update         TIMESTAMPTZ,
    carrier_status_history      JSONB DEFAULT '[]'::JSONB,

    -- Notes
    special_instructions        TEXT,
    notes                       TEXT,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id)
);

-- Indexes
CREATE INDEX idx_shipping_tracking_tenant_id ON shipping_tracking(tenant_id);
CREATE INDEX idx_shipping_tracking_delivery_id ON shipping_tracking(investor_delivery_id);
CREATE INDEX idx_shipping_tracking_number ON shipping_tracking(tracking_number);
CREATE INDEX idx_shipping_tracking_carrier ON shipping_tracking(carrier, tracking_number);
CREATE INDEX idx_shipping_tracking_status ON shipping_tracking(status)
    WHERE status NOT IN ('delivered', 'returned');
CREATE INDEX idx_shipping_tracking_ship_date ON shipping_tracking(ship_date);
CREATE INDEX idx_shipping_tracking_exception ON shipping_tracking(status)
    WHERE status = 'exception' AND exception_resolved = FALSE;

-- Trigger for updated_at
CREATE TRIGGER shipping_tracking_updated_at
    BEFORE UPDATE ON shipping_tracking
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 16. trailing_documents

Tracking for trailing documents required after closing.

```sql
CREATE TABLE trailing_documents (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Delivery Association
    investor_delivery_id        UUID REFERENCES investor_delivery(id),

    -- Document Identity
    document_name               VARCHAR(255) NOT NULL,
    document_type               VARCHAR(50) NOT NULL CHECK (document_type IN (
                                    'recorded_deed',
                                    'recorded_mortgage',
                                    'recorded_assignment',
                                    'title_policy',
                                    'final_title_policy',
                                    'recorded_subordination',
                                    'final_hud1',
                                    'survey',
                                    'tax_certificate',
                                    'flood_certificate',
                                    'other'
                                )),

    -- Document Reference
    document_id                 UUID REFERENCES documents(id),

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'expected'
                                    CHECK (status IN (
                                        'expected',
                                        'ordered',
                                        'received',
                                        'reviewed',
                                        'accepted',
                                        'rejected',
                                        'delivered_to_investor',
                                        'waived',
                                        'not_applicable'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Due Dates
    expected_date               DATE,
    due_date                    DATE NOT NULL,
    received_date               DATE,
    delivered_date              DATE,

    -- Overdue Tracking
    is_overdue                  BOOLEAN GENERATED ALWAYS AS (
                                    due_date < CURRENT_DATE AND
                                    status NOT IN ('received', 'accepted', 'delivered_to_investor', 'waived', 'not_applicable')
                                ) STORED,
    days_overdue                INTEGER,

    -- Responsible Party
    responsible_party           VARCHAR(30) NOT NULL CHECK (responsible_party IN (
                                    'title_company',
                                    'county_recorder',
                                    'insurance_company',
                                    'appraiser',
                                    'surveyor',
                                    'borrower',
                                    'lender',
                                    'other'
                                )),

    -- Vendor Information
    vendor_id                   UUID REFERENCES vendors(id),
    vendor_name                 VARCHAR(255),
    vendor_order_number         VARCHAR(100),

    -- Recording Information
    recording_number            VARCHAR(100),
    recording_date              DATE,
    recording_county            VARCHAR(100),
    recording_state             VARCHAR(2),

    -- Review
    reviewed_at                 TIMESTAMPTZ,
    reviewed_by                 UUID REFERENCES users(id),
    review_notes                TEXT,

    -- Rejection
    rejection_reason            TEXT,
    rejection_date              DATE,

    -- Investor Requirements
    investor_required           BOOLEAN NOT NULL DEFAULT TRUE,
    investor_due_date           DATE,
    investor_delivered_date     DATE,

    -- Reminders
    reminder_sent_count         INTEGER DEFAULT 0,
    last_reminder_sent_at       TIMESTAMPTZ,
    next_reminder_date          DATE,

    -- Notes
    notes                       TEXT,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id)
);

-- Indexes
CREATE INDEX idx_trailing_documents_tenant_id ON trailing_documents(tenant_id);
CREATE INDEX idx_trailing_documents_loan_id ON trailing_documents(loan_id);
CREATE INDEX idx_trailing_documents_delivery_id ON trailing_documents(investor_delivery_id)
    WHERE investor_delivery_id IS NOT NULL;
CREATE INDEX idx_trailing_documents_status ON trailing_documents(status)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_trailing_documents_due_date ON trailing_documents(due_date)
    WHERE status NOT IN ('received', 'accepted', 'delivered_to_investor', 'waived', 'not_applicable');
CREATE INDEX idx_trailing_documents_overdue ON trailing_documents(is_overdue)
    WHERE is_overdue = TRUE;
CREATE INDEX idx_trailing_documents_type ON trailing_documents(document_type);
CREATE INDEX idx_trailing_documents_vendor ON trailing_documents(vendor_id)
    WHERE vendor_id IS NOT NULL;

-- Trigger for updated_at
CREATE TRIGGER trailing_documents_updated_at
    BEFORE UPDATE ON trailing_documents
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 17. bailee_letters

Bailee letter management for custodial arrangements.

```sql
CREATE TABLE bailee_letters (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES tenants(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Letter Identity
    letter_number               VARCHAR(50) NOT NULL,

    -- Bailee Information
    bailee_type                 VARCHAR(30) NOT NULL CHECK (bailee_type IN (
                                    'warehouse_bank',
                                    'investor',
                                    'custodian',
                                    'document_custodian',
                                    'servicer'
                                )),
    bailee_name                 VARCHAR(255) NOT NULL,
    bailee_address              JSONB,
    bailee_contact_name         VARCHAR(150),
    bailee_contact_phone        VARCHAR(20),
    bailee_contact_email        VARCHAR(255),

    -- Bailor Information
    bailor_name                 VARCHAR(255) NOT NULL,
    bailor_address              JSONB,

    -- Letter Details
    letter_date                 DATE NOT NULL,
    effective_date              DATE NOT NULL,
    expiration_date             DATE,

    -- Documents Covered
    documents_description       TEXT,
    includes_original_note      BOOLEAN NOT NULL DEFAULT TRUE,
    includes_security_instrument BOOLEAN NOT NULL DEFAULT TRUE,
    includes_assignments        BOOLEAN NOT NULL DEFAULT FALSE,
    document_list               JSONB DEFAULT '[]'::JSONB,

    -- Authorization
    release_authorization       TEXT,
    release_conditions          TEXT,

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'draft'
                                    CHECK (status IN (
                                        'draft',
                                        'pending_signature',
                                        'executed',
                                        'delivered',
                                        'acknowledged',
                                        'released',
                                        'expired',
                                        'cancelled'
                                    )),
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Signature
    signed_at                   TIMESTAMPTZ,
    signed_by                   UUID REFERENCES users(id),
    signatory_name              VARCHAR(150),
    signatory_title             VARCHAR(100),

    -- Acknowledgment
    acknowledged_at             TIMESTAMPTZ,
    acknowledged_by             VARCHAR(150),
    acknowledgment_document_id  UUID REFERENCES documents(id),

    -- Release
    release_requested_at        TIMESTAMPTZ,
    release_requested_by        UUID REFERENCES users(id),
    released_at                 TIMESTAMPTZ,
    released_to                 VARCHAR(255),
    release_tracking_number     VARCHAR(100),

    -- Document References
    letter_document_id          UUID REFERENCES documents(id),

    -- Notes
    special_instructions        TEXT,
    notes                       TEXT,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT bailee_letters_number_unique UNIQUE (tenant_id, letter_number)
);

-- Indexes
CREATE INDEX idx_bailee_letters_tenant_id ON bailee_letters(tenant_id);
CREATE INDEX idx_bailee_letters_loan_id ON bailee_letters(loan_id);
CREATE INDEX idx_bailee_letters_number ON bailee_letters(tenant_id, letter_number);
CREATE INDEX idx_bailee_letters_status ON bailee_letters(status)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_bailee_letters_expiration ON bailee_letters(expiration_date)
    WHERE status IN ('executed', 'delivered', 'acknowledged');
CREATE INDEX idx_bailee_letters_bailee ON bailee_letters(bailee_name);

-- Trigger for updated_at
CREATE TRIGGER bailee_letters_updated_at
    BEFORE UPDATE ON bailee_letters
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 18. closing_funding_audit_log

Dedicated audit log for closing and funding operations (immutable).

```sql
CREATE TABLE closing_funding_audit_log (
    -- Primary Key
    id                          BIGSERIAL PRIMARY KEY,

    -- Event Identity
    event_id                    UUID NOT NULL DEFAULT gen_random_uuid(),
    event_type                  VARCHAR(50) NOT NULL,
    event_category              VARCHAR(30) NOT NULL CHECK (event_category IN (
                                    'closing_package',
                                    'closing_schedule',
                                    'title_order',
                                    'escrow',
                                    'wire_instruction',
                                    'wire_transfer',
                                    'funding_condition',
                                    'funding_request',
                                    'funding_confirmation',
                                    'post_closing_qc',
                                    'qc_finding',
                                    'investor_delivery',
                                    'shipping',
                                    'trailing_document',
                                    'bailee_letter',
                                    'fraud_alert',
                                    'security'
                                )),

    -- Tenant Association
    tenant_id                   UUID REFERENCES tenants(id),

    -- Entity References
    entity_type                 VARCHAR(50) NOT NULL,
    entity_id                   UUID NOT NULL,

    -- Loan Association
    loan_id                     UUID,
    loan_number                 VARCHAR(50),

    -- Actor Information
    actor_id                    UUID,
    actor_type                  VARCHAR(20) NOT NULL CHECK (actor_type IN (
                                    'user',
                                    'system',
                                    'api_key',
                                    'integration',
                                    'scheduler'
                                )),
    actor_email                 VARCHAR(255),
    actor_ip                    INET,
    actor_user_agent            TEXT,

    -- Action Details
    action                      VARCHAR(100) NOT NULL,
    result                      VARCHAR(20) NOT NULL CHECK (result IN (
                                    'success',
                                    'failure',
                                    'partial',
                                    'blocked'
                                )),
    result_reason               TEXT,

    -- State Changes
    previous_state              JSONB,
    new_state                   JSONB,
    changes                     JSONB,

    -- Financial Impact (for wire/funding events)
    amount                      DECIMAL(15,2),
    currency                    VARCHAR(3),

    -- Security Context
    security_flags              TEXT[],
    risk_score                  INTEGER,

    -- Request Context
    request_id                  UUID,
    session_id                  UUID,
    correlation_id              UUID,

    -- Integration Context
    integration_name            VARCHAR(50),
    external_reference          VARCHAR(100),

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::JSONB,

    -- Timing
    occurred_at                 TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Retention (7 years for financial records)
    retention_until             TIMESTAMPTZ NOT NULL DEFAULT (CURRENT_TIMESTAMP + INTERVAL '7 years')
);

-- Indexes
CREATE INDEX idx_cf_audit_log_event_id ON closing_funding_audit_log(event_id);
CREATE INDEX idx_cf_audit_log_event_type ON closing_funding_audit_log(event_type);
CREATE INDEX idx_cf_audit_log_category ON closing_funding_audit_log(event_category);
CREATE INDEX idx_cf_audit_log_tenant_id ON closing_funding_audit_log(tenant_id);
CREATE INDEX idx_cf_audit_log_entity ON closing_funding_audit_log(entity_type, entity_id);
CREATE INDEX idx_cf_audit_log_loan_id ON closing_funding_audit_log(loan_id)
    WHERE loan_id IS NOT NULL;
CREATE INDEX idx_cf_audit_log_actor_id ON closing_funding_audit_log(actor_id)
    WHERE actor_id IS NOT NULL;
CREATE INDEX idx_cf_audit_log_occurred_at ON closing_funding_audit_log(occurred_at DESC);
CREATE INDEX idx_cf_audit_log_security ON closing_funding_audit_log USING gin(security_flags)
    WHERE security_flags IS NOT NULL;
CREATE INDEX idx_cf_audit_log_amount ON closing_funding_audit_log(amount)
    WHERE amount IS NOT NULL;

-- Prevent updates and deletes (immutable audit log)
CREATE RULE cf_audit_log_no_update AS ON UPDATE TO closing_funding_audit_log DO INSTEAD NOTHING;
CREATE RULE cf_audit_log_no_delete AS ON DELETE TO closing_funding_audit_log DO INSTEAD NOTHING;
```

---

## Row Level Security (RLS) Policies

### Enable RLS on all tables

```sql
ALTER TABLE closing_packages ENABLE ROW LEVEL SECURITY;
ALTER TABLE closing_documents ENABLE ROW LEVEL SECURITY;
ALTER TABLE closing_schedule ENABLE ROW LEVEL SECURITY;
ALTER TABLE title_orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE title_documents ENABLE ROW LEVEL SECURITY;
ALTER TABLE escrow_accounts ENABLE ROW LEVEL SECURITY;
ALTER TABLE wire_instructions ENABLE ROW LEVEL SECURITY;
ALTER TABLE wire_transfers ENABLE ROW LEVEL SECURITY;
ALTER TABLE funding_conditions ENABLE ROW LEVEL SECURITY;
ALTER TABLE funding_requests ENABLE ROW LEVEL SECURITY;
ALTER TABLE funding_confirmations ENABLE ROW LEVEL SECURITY;
ALTER TABLE post_closing_qc ENABLE ROW LEVEL SECURITY;
ALTER TABLE qc_findings ENABLE ROW LEVEL SECURITY;
ALTER TABLE investor_delivery ENABLE ROW LEVEL SECURITY;
ALTER TABLE shipping_tracking ENABLE ROW LEVEL SECURITY;
ALTER TABLE trailing_documents ENABLE ROW LEVEL SECURITY;
ALTER TABLE bailee_letters ENABLE ROW LEVEL SECURITY;
ALTER TABLE closing_funding_audit_log ENABLE ROW LEVEL SECURITY;
```

### Tenant Isolation Policies

```sql
-- Closing Packages
CREATE POLICY closing_packages_tenant_isolation ON closing_packages
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Wire Instructions (critical security)
CREATE POLICY wire_instructions_tenant_isolation ON wire_instructions
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Funding Requests
CREATE POLICY funding_requests_tenant_isolation ON funding_requests
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Audit Log (read-only for tenants)
CREATE POLICY cf_audit_log_tenant_read ON closing_funding_audit_log
    FOR SELECT
    USING (
        tenant_id = current_setting('app.current_tenant_id')::UUID OR
        tenant_id IS NULL
    );

-- Only service accounts can insert audit records
CREATE POLICY cf_audit_log_insert ON closing_funding_audit_log
    FOR INSERT
    WITH CHECK (current_setting('app.is_service_account', TRUE)::BOOLEAN = TRUE);
```

---

## Version History

| Version | Date       | Author           | Changes              |
|---------|------------|------------------|----------------------|
| 1.0     | 2025-01-15 | System Architect | Initial specification |
