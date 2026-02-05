# Module 08: Disclosure & Document Generation - Data Model

## Overview

This document defines the complete data model for the Disclosure & Document Generation module of the Loan Origination System. The module manages regulatory disclosures (Loan Estimate, Closing Disclosure), state-specific disclosures, and custom document generation with full compliance tracking.

## Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                         DISCLOSURE & DOCUMENT GENERATION                             │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                      │
│  ┌─────────────────────┐       ┌─────────────────────┐                              │
│  │ disclosure_packages │───────│ disclosure_documents│                              │
│  └─────────┬───────────┘       └──────────┬──────────┘                              │
│            │                              │                                          │
│            │                   ┌──────────┴──────────┐                              │
│            │                   │                     │                              │
│  ┌─────────┴───────────┐  ┌────┴─────────┐  ┌───────┴────────┐                      │
│  │disclosure_deliveries│  │disclosure_   │  │generated_      │                      │
│  └─────────┬───────────┘  │change_reasons│  │documents       │                      │
│            │              └──────────────┘  └────────────────┘                      │
│  ┌─────────┴───────────┐                                                            │
│  │disclosure_          │                                                            │
│  │acknowledgments      │                                                            │
│  └─────────────────────┘                                                            │
│                                                                                      │
│  ┌─────────────────────┐       ┌─────────────────────┐                              │
│  │ document_templates  │───────│ template_versions   │                              │
│  └─────────┬───────────┘       └──────────┬──────────┘                              │
│            │                              │                                          │
│  ┌─────────┴───────────┐       ┌──────────┴──────────┐                              │
│  │ template_fields     │       │template_conditions  │                              │
│  └─────────────────────┘       └─────────────────────┘                              │
│                                                                                      │
│  ┌─────────────────────┐       ┌─────────────────────┐                              │
│  │ state_disclosures   │───────│state_disclosure_    │                              │
│  └─────────────────────┘       │requirements         │                              │
│                                └─────────────────────┘                              │
│                                                                                      │
│  ┌─────────────────────┐       ┌─────────────────────┐                              │
│  │ tolerance_tracking  │       │ fee_itemizations    │                              │
│  └─────────────────────┘       └─────────────────────┘                              │
│                                                                                      │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

## Database Tables

### 1. disclosure_packages

Primary container for disclosure package tracking.

```sql
CREATE TABLE disclosure_packages (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Reference Information
    loan_id UUID NOT NULL,
    package_number VARCHAR(50) NOT NULL,
    package_type VARCHAR(50) NOT NULL,

    -- Package Classification
    disclosure_type VARCHAR(30) NOT NULL,
    sequence_number INTEGER NOT NULL DEFAULT 1,
    is_initial BOOLEAN NOT NULL DEFAULT true,
    revision_type VARCHAR(50),

    -- Trigger Information
    trigger_event VARCHAR(100),
    trigger_date TIMESTAMP WITH TIME ZONE,
    trigger_description TEXT,
    changed_circumstance_id UUID,

    -- Compliance Dates
    application_received_date DATE,
    disclosure_due_date DATE NOT NULL,
    disclosure_issued_date TIMESTAMP WITH TIME ZONE,
    disclosure_received_date TIMESTAMP WITH TIME ZONE,
    waiting_period_end_date DATE,
    consummation_date DATE,

    -- Package Status
    status VARCHAR(30) NOT NULL DEFAULT 'draft',
    compliance_status VARCHAR(30) NOT NULL DEFAULT 'pending',
    delivery_status VARCHAR(30) NOT NULL DEFAULT 'not_delivered',
    acknowledgment_status VARCHAR(30) NOT NULL DEFAULT 'not_acknowledged',

    -- Financial Summary (Snapshot at generation)
    loan_amount DECIMAL(15,2),
    interest_rate DECIMAL(8,5),
    apr DECIMAL(8,5),
    total_interest_cost DECIMAL(15,2),
    total_closing_costs DECIMAL(15,2),
    cash_to_close DECIMAL(15,2),
    monthly_payment DECIMAL(12,2),

    -- Tolerance Tracking
    tolerance_category VARCHAR(20),
    tolerance_status VARCHAR(30),
    tolerance_cure_amount DECIMAL(12,2) DEFAULT 0,
    tolerance_cure_required BOOLEAN DEFAULT false,

    -- Borrower Information (Snapshot)
    primary_borrower_name VARCHAR(200),
    co_borrower_names TEXT[],
    borrower_count INTEGER DEFAULT 1,

    -- Property Information (Snapshot)
    property_address_line1 VARCHAR(200),
    property_address_line2 VARCHAR(100),
    property_city VARCHAR(100),
    property_state VARCHAR(2),
    property_zip VARCHAR(10),
    property_type VARCHAR(50),

    -- Lender Information (Snapshot)
    lender_name VARCHAR(200),
    lender_nmls_id VARCHAR(20),
    lender_address TEXT,
    loan_officer_name VARCHAR(150),
    loan_officer_nmls_id VARCHAR(20),
    loan_officer_email VARCHAR(255),
    loan_officer_phone VARCHAR(20),

    -- Settlement Agent (for CD)
    settlement_agent_name VARCHAR(200),
    settlement_agent_address TEXT,
    settlement_agent_contact VARCHAR(200),

    -- Processing
    generated_by UUID NOT NULL,
    generated_at TIMESTAMP WITH TIME ZONE,
    approved_by UUID,
    approved_at TIMESTAMP WITH TIME ZONE,
    voided_by UUID,
    voided_at TIMESTAMP WITH TIME ZONE,
    void_reason TEXT,

    -- Language
    primary_language VARCHAR(10) NOT NULL DEFAULT 'en',
    secondary_language VARCHAR(10),

    -- External References
    vendor_package_id VARCHAR(100),
    doc_vendor VARCHAR(50),

    -- Metadata
    metadata JSONB DEFAULT '{}',
    notes TEXT,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,
    deleted_at TIMESTAMP WITH TIME ZONE,
    deleted_by UUID,

    -- Constraints
    CONSTRAINT chk_disclosure_type CHECK (disclosure_type IN (
        'loan_estimate', 'closing_disclosure', 'intent_to_proceed',
        'state_disclosure_package', 'custom_package'
    )),
    CONSTRAINT chk_package_status CHECK (status IN (
        'draft', 'pending_review', 'approved', 'generated',
        'delivered', 'acknowledged', 'voided', 'superseded'
    )),
    CONSTRAINT chk_compliance_status CHECK (compliance_status IN (
        'pending', 'compliant', 'non_compliant', 'cured', 'waived', 'exempt'
    )),
    CONSTRAINT chk_tolerance_category CHECK (tolerance_category IN (
        'zero_tolerance', 'ten_percent_tolerance', 'no_tolerance', 'not_applicable'
    ))
);

-- Indexes
CREATE INDEX idx_disc_pkg_loan_id ON disclosure_packages(loan_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_pkg_type ON disclosure_packages(disclosure_type) WHERE NOT is_deleted;
CREATE INDEX idx_disc_pkg_status ON disclosure_packages(status) WHERE NOT is_deleted;
CREATE INDEX idx_disc_pkg_due_date ON disclosure_packages(disclosure_due_date) WHERE NOT is_deleted;
CREATE INDEX idx_disc_pkg_compliance ON disclosure_packages(compliance_status) WHERE NOT is_deleted;
CREATE INDEX idx_disc_pkg_loan_seq ON disclosure_packages(loan_id, disclosure_type, sequence_number) WHERE NOT is_deleted;
CREATE INDEX idx_disc_pkg_waiting_period ON disclosure_packages(waiting_period_end_date) WHERE NOT is_deleted AND waiting_period_end_date IS NOT NULL;
CREATE INDEX idx_disc_pkg_tolerance ON disclosure_packages(tolerance_status) WHERE tolerance_cure_required = true;

-- Unique constraint for package number
CREATE UNIQUE INDEX idx_disc_pkg_number ON disclosure_packages(package_number) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_disclosure_packages_timestamp
    BEFORE UPDATE ON disclosure_packages
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER disclosure_packages_version
    BEFORE UPDATE ON disclosure_packages
    FOR EACH ROW EXECUTE FUNCTION increment_version();
```

### 2. disclosure_documents

Individual disclosure documents within a package.

```sql
CREATE TABLE disclosure_documents (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent References
    package_id UUID NOT NULL REFERENCES disclosure_packages(id),
    loan_id UUID NOT NULL,

    -- Document Identification
    document_number VARCHAR(50) NOT NULL,
    document_type VARCHAR(100) NOT NULL,
    document_code VARCHAR(50) NOT NULL,
    form_number VARCHAR(50),

    -- Document Classification
    category VARCHAR(50) NOT NULL,
    subcategory VARCHAR(50),
    is_regulatory BOOLEAN NOT NULL DEFAULT true,
    regulation_reference VARCHAR(100),

    -- Version Control
    version_number INTEGER NOT NULL DEFAULT 1,
    is_current_version BOOLEAN NOT NULL DEFAULT true,
    previous_version_id UUID REFERENCES disclosure_documents(id),
    supersedes_document_id UUID REFERENCES disclosure_documents(id),

    -- Document Status
    status VARCHAR(30) NOT NULL DEFAULT 'draft',
    generation_status VARCHAR(30) NOT NULL DEFAULT 'pending',
    delivery_status VARCHAR(30) NOT NULL DEFAULT 'not_delivered',
    signature_status VARCHAR(30) NOT NULL DEFAULT 'not_required',

    -- Template Information
    template_id UUID,
    template_version_id UUID,
    template_name VARCHAR(200),

    -- Generated Document
    document_content BYTEA,
    document_format VARCHAR(20) DEFAULT 'pdf',
    document_size_bytes BIGINT,
    page_count INTEGER,
    document_hash VARCHAR(128),
    hash_algorithm VARCHAR(20) DEFAULT 'SHA-256',

    -- Storage Reference
    storage_location VARCHAR(500),
    storage_provider VARCHAR(50),
    storage_bucket VARCHAR(100),
    storage_key VARCHAR(500),
    cdn_url VARCHAR(500),

    -- Generation Details
    generation_method VARCHAR(50),
    generation_source VARCHAR(100),
    generation_started_at TIMESTAMP WITH TIME ZONE,
    generation_completed_at TIMESTAMP WITH TIME ZONE,
    generation_duration_ms INTEGER,
    generation_errors JSONB,

    -- Delivery Tracking
    first_delivered_at TIMESTAMP WITH TIME ZONE,
    last_delivered_at TIMESTAMP WITH TIME ZONE,
    delivery_count INTEGER DEFAULT 0,

    -- Acknowledgment
    requires_acknowledgment BOOLEAN DEFAULT false,
    acknowledged_at TIMESTAMP WITH TIME ZONE,
    acknowledged_by VARCHAR(200),
    acknowledgment_method VARCHAR(50),

    -- Signature Requirements
    requires_signature BOOLEAN DEFAULT false,
    requires_wet_signature BOOLEAN DEFAULT false,
    signature_type VARCHAR(30),
    signed_at TIMESTAMP WITH TIME ZONE,
    signed_by VARCHAR(200),

    -- State-Specific
    applicable_states TEXT[],
    state_form_reference VARCHAR(100),

    -- Language
    language VARCHAR(10) NOT NULL DEFAULT 'en',
    is_translated BOOLEAN DEFAULT false,
    translation_source_id UUID REFERENCES disclosure_documents(id),

    -- Data Snapshot
    merge_data_snapshot JSONB,
    calculation_snapshot JSONB,

    -- Compliance
    compliance_notes TEXT,
    review_required BOOLEAN DEFAULT false,
    reviewed_by UUID,
    reviewed_at TIMESTAMP WITH TIME ZONE,

    -- Retention
    retention_period_years INTEGER,
    retention_expiration_date DATE,
    legal_hold BOOLEAN DEFAULT false,

    -- Metadata
    metadata JSONB DEFAULT '{}',

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,
    deleted_at TIMESTAMP WITH TIME ZONE,
    deleted_by UUID,

    -- Constraints
    CONSTRAINT chk_doc_status CHECK (status IN (
        'draft', 'generating', 'generated', 'approved', 'delivered',
        'acknowledged', 'signed', 'voided', 'expired', 'superseded'
    )),
    CONSTRAINT chk_generation_status CHECK (generation_status IN (
        'pending', 'in_progress', 'completed', 'failed', 'cancelled'
    )),
    CONSTRAINT chk_document_format CHECK (document_format IN (
        'pdf', 'pdf_a', 'html', 'xml', 'mismo_xml', 'docx'
    )),
    CONSTRAINT chk_signature_type CHECK (signature_type IS NULL OR signature_type IN (
        'electronic', 'digital', 'wet', 'notarized', 'witnessed'
    ))
);

-- Indexes
CREATE INDEX idx_disc_doc_package ON disclosure_documents(package_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_doc_loan ON disclosure_documents(loan_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_doc_type ON disclosure_documents(document_type) WHERE NOT is_deleted;
CREATE INDEX idx_disc_doc_status ON disclosure_documents(status) WHERE NOT is_deleted;
CREATE INDEX idx_disc_doc_template ON disclosure_documents(template_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_doc_current ON disclosure_documents(loan_id, document_type, is_current_version) WHERE NOT is_deleted AND is_current_version = true;
CREATE INDEX idx_disc_doc_signature ON disclosure_documents(signature_status) WHERE requires_signature = true AND NOT is_deleted;
CREATE INDEX idx_disc_doc_ack ON disclosure_documents(acknowledged_at) WHERE requires_acknowledgment = true AND NOT is_deleted;
CREATE INDEX idx_disc_doc_retention ON disclosure_documents(retention_expiration_date) WHERE NOT is_deleted AND NOT legal_hold;
CREATE INDEX idx_disc_doc_hash ON disclosure_documents(document_hash) WHERE document_hash IS NOT NULL;

-- Unique constraint
CREATE UNIQUE INDEX idx_disc_doc_number ON disclosure_documents(document_number) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_disclosure_documents_timestamp
    BEFORE UPDATE ON disclosure_documents
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 3. disclosure_deliveries

Tracks all disclosure delivery attempts and receipts.

```sql
CREATE TABLE disclosure_deliveries (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent References
    package_id UUID NOT NULL REFERENCES disclosure_packages(id),
    document_id UUID REFERENCES disclosure_documents(id),
    loan_id UUID NOT NULL,

    -- Delivery Identification
    delivery_number VARCHAR(50) NOT NULL,
    delivery_batch_id UUID,

    -- Recipient Information
    recipient_type VARCHAR(30) NOT NULL,
    recipient_id UUID,
    recipient_name VARCHAR(200) NOT NULL,
    recipient_email VARCHAR(255),
    recipient_phone VARCHAR(20),
    recipient_address TEXT,

    -- Delivery Method
    delivery_method VARCHAR(30) NOT NULL,
    delivery_channel VARCHAR(50),
    is_electronic BOOLEAN NOT NULL DEFAULT true,

    -- Email Delivery Details
    email_to VARCHAR(255),
    email_cc TEXT[],
    email_subject VARCHAR(500),
    email_template_id UUID,
    email_message_id VARCHAR(200),
    email_provider VARCHAR(50),

    -- Portal Delivery Details
    portal_url VARCHAR(500),
    portal_access_code VARCHAR(100),
    portal_expiration_date TIMESTAMP WITH TIME ZONE,
    portal_access_count INTEGER DEFAULT 0,

    -- Mail Delivery Details
    mail_carrier VARCHAR(50),
    mail_tracking_number VARCHAR(100),
    mail_class VARCHAR(30),
    mail_cost DECIMAL(8,2),
    mail_sent_date DATE,
    mail_estimated_delivery DATE,

    -- Fax Delivery Details
    fax_number VARCHAR(20),
    fax_confirmation_number VARCHAR(50),
    fax_page_count INTEGER,

    -- Delivery Status
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    delivery_attempted_at TIMESTAMP WITH TIME ZONE,
    delivery_completed_at TIMESTAMP WITH TIME ZONE,
    delivery_failed_at TIMESTAMP WITH TIME ZONE,
    failure_reason TEXT,
    failure_code VARCHAR(50),
    retry_count INTEGER DEFAULT 0,
    max_retries INTEGER DEFAULT 3,
    next_retry_at TIMESTAMP WITH TIME ZONE,

    -- Receipt Confirmation
    receipt_confirmed BOOLEAN DEFAULT false,
    receipt_confirmed_at TIMESTAMP WITH TIME ZONE,
    receipt_confirmation_method VARCHAR(50),
    receipt_confirmation_details JSONB,

    -- Electronic Receipt (Email)
    email_opened BOOLEAN DEFAULT false,
    email_opened_at TIMESTAMP WITH TIME ZONE,
    email_clicked BOOLEAN DEFAULT false,
    email_clicked_at TIMESTAMP WITH TIME ZONE,
    email_bounced BOOLEAN DEFAULT false,
    email_bounce_type VARCHAR(30),

    -- USPS/Carrier Tracking
    mail_delivered BOOLEAN,
    mail_delivered_at TIMESTAMP WITH TIME ZONE,
    mail_delivery_signature VARCHAR(200),
    mail_returned BOOLEAN DEFAULT false,
    mail_return_reason VARCHAR(100),

    -- Regulatory Dating
    presumed_receipt_date DATE,
    presumed_receipt_method VARCHAR(50),
    three_day_mail_rule_applied BOOLEAN DEFAULT false,

    -- Consent
    electronic_consent_id UUID,
    electronic_consent_given BOOLEAN,
    electronic_consent_date TIMESTAMP WITH TIME ZONE,

    -- Documents Included
    documents_delivered JSONB,
    attachment_count INTEGER DEFAULT 0,
    total_attachment_size BIGINT,

    -- Metadata
    delivery_metadata JSONB DEFAULT '{}',
    provider_response JSONB,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,

    -- Constraints
    CONSTRAINT chk_recipient_type CHECK (recipient_type IN (
        'borrower', 'co_borrower', 'seller', 'settlement_agent',
        'title_company', 'attorney', 'realtor', 'other'
    )),
    CONSTRAINT chk_delivery_method CHECK (delivery_method IN (
        'email', 'portal', 'mail', 'certified_mail', 'overnight',
        'fax', 'in_person', 'edelivery'
    )),
    CONSTRAINT chk_delivery_status CHECK (status IN (
        'pending', 'queued', 'sending', 'sent', 'delivered',
        'bounced', 'failed', 'cancelled', 'returned'
    ))
);

-- Indexes
CREATE INDEX idx_disc_deliv_package ON disclosure_deliveries(package_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_deliv_document ON disclosure_deliveries(document_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_deliv_loan ON disclosure_deliveries(loan_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_deliv_status ON disclosure_deliveries(status) WHERE NOT is_deleted;
CREATE INDEX idx_disc_deliv_recipient ON disclosure_deliveries(recipient_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_deliv_method ON disclosure_deliveries(delivery_method) WHERE NOT is_deleted;
CREATE INDEX idx_disc_deliv_email ON disclosure_deliveries(email_to) WHERE delivery_method = 'email' AND NOT is_deleted;
CREATE INDEX idx_disc_deliv_retry ON disclosure_deliveries(next_retry_at) WHERE status = 'failed' AND retry_count < max_retries;
CREATE INDEX idx_disc_deliv_receipt ON disclosure_deliveries(presumed_receipt_date) WHERE NOT is_deleted;
CREATE INDEX idx_disc_deliv_tracking ON disclosure_deliveries(mail_tracking_number) WHERE mail_tracking_number IS NOT NULL;

-- Unique constraint
CREATE UNIQUE INDEX idx_disc_deliv_number ON disclosure_deliveries(delivery_number) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_disclosure_deliveries_timestamp
    BEFORE UPDATE ON disclosure_deliveries
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 4. disclosure_acknowledgments

Tracks borrower acknowledgments of disclosures.

```sql
CREATE TABLE disclosure_acknowledgments (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent References
    package_id UUID NOT NULL REFERENCES disclosure_packages(id),
    document_id UUID REFERENCES disclosure_documents(id),
    delivery_id UUID REFERENCES disclosure_deliveries(id),
    loan_id UUID NOT NULL,

    -- Acknowledgment Identification
    acknowledgment_number VARCHAR(50) NOT NULL,
    acknowledgment_type VARCHAR(50) NOT NULL,

    -- Acknowledger Information
    acknowledger_type VARCHAR(30) NOT NULL,
    acknowledger_id UUID,
    acknowledger_name VARCHAR(200) NOT NULL,
    acknowledger_email VARCHAR(255),
    acknowledger_ip_address INET,
    acknowledger_user_agent TEXT,
    acknowledger_device_fingerprint VARCHAR(200),

    -- Acknowledgment Details
    acknowledgment_method VARCHAR(50) NOT NULL,
    acknowledged_at TIMESTAMP WITH TIME ZONE NOT NULL,
    acknowledgment_text TEXT,
    acknowledgment_consent_version VARCHAR(20),

    -- Electronic Acknowledgment
    esign_session_id VARCHAR(200),
    esign_envelope_id VARCHAR(200),
    esign_provider VARCHAR(50),
    esign_certificate BYTEA,
    esign_certificate_hash VARCHAR(128),

    -- Click-to-Sign Details
    click_timestamp TIMESTAMP WITH TIME ZONE,
    click_element_id VARCHAR(100),
    click_page_url VARCHAR(500),

    -- Signature Capture (if applicable)
    signature_image BYTEA,
    signature_image_hash VARCHAR(128),
    signature_data JSONB,

    -- Intent to Proceed Specific
    is_intent_to_proceed BOOLEAN DEFAULT false,
    itp_fee_amount DECIMAL(12,2),
    itp_fee_collected BOOLEAN DEFAULT false,
    itp_method VARCHAR(50),

    -- Verification
    identity_verified BOOLEAN DEFAULT false,
    identity_verification_method VARCHAR(50),
    identity_verification_id UUID,
    kba_passed BOOLEAN,
    kba_session_id VARCHAR(200),

    -- Status
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    is_valid BOOLEAN DEFAULT true,
    invalidated_at TIMESTAMP WITH TIME ZONE,
    invalidated_reason TEXT,

    -- Regulatory Compliance
    tila_respa_compliant BOOLEAN DEFAULT true,
    esign_act_compliant BOOLEAN DEFAULT true,
    state_compliant BOOLEAN DEFAULT true,
    compliance_notes TEXT,

    -- Evidence Package
    evidence_package_url VARCHAR(500),
    evidence_package_hash VARCHAR(128),
    evidence_generated_at TIMESTAMP WITH TIME ZONE,

    -- Metadata
    metadata JSONB DEFAULT '{}',

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,

    -- Constraints
    CONSTRAINT chk_acknowledger_type CHECK (acknowledger_type IN (
        'borrower', 'co_borrower', 'seller', 'guarantor', 'attorney', 'other'
    )),
    CONSTRAINT chk_ack_method CHECK (acknowledgment_method IN (
        'electronic_signature', 'click_to_sign', 'typed_signature',
        'wet_signature', 'verbal', 'in_person', 'notarized'
    )),
    CONSTRAINT chk_ack_status CHECK (status IN (
        'pending', 'acknowledged', 'declined', 'expired', 'invalidated'
    ))
);

-- Indexes
CREATE INDEX idx_disc_ack_package ON disclosure_acknowledgments(package_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_ack_document ON disclosure_acknowledgments(document_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_ack_loan ON disclosure_acknowledgments(loan_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_ack_acknowledger ON disclosure_acknowledgments(acknowledger_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_ack_status ON disclosure_acknowledgments(status) WHERE NOT is_deleted;
CREATE INDEX idx_disc_ack_timestamp ON disclosure_acknowledgments(acknowledged_at) WHERE NOT is_deleted;
CREATE INDEX idx_disc_ack_itp ON disclosure_acknowledgments(loan_id, is_intent_to_proceed) WHERE is_intent_to_proceed = true AND NOT is_deleted;
CREATE INDEX idx_disc_ack_esign ON disclosure_acknowledgments(esign_envelope_id) WHERE esign_envelope_id IS NOT NULL;

-- Unique constraint
CREATE UNIQUE INDEX idx_disc_ack_number ON disclosure_acknowledgments(acknowledgment_number) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_disclosure_acknowledgments_timestamp
    BEFORE UPDATE ON disclosure_acknowledgments
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 5. document_templates

Master template definitions.

```sql
CREATE TABLE document_templates (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Template Identification
    template_code VARCHAR(50) NOT NULL,
    template_name VARCHAR(200) NOT NULL,
    template_display_name VARCHAR(200),
    description TEXT,

    -- Classification
    category VARCHAR(50) NOT NULL,
    subcategory VARCHAR(50),
    document_type VARCHAR(100) NOT NULL,
    form_number VARCHAR(50),

    -- Regulatory Information
    is_regulatory BOOLEAN NOT NULL DEFAULT false,
    regulation_reference VARCHAR(100),
    regulatory_body VARCHAR(100),
    regulatory_effective_date DATE,
    regulatory_expiration_date DATE,

    -- Template Ownership
    owner_type VARCHAR(30) NOT NULL DEFAULT 'system',
    owner_id UUID,
    owner_organization_id UUID,

    -- Applicability
    applicable_loan_types TEXT[],
    applicable_property_types TEXT[],
    applicable_transaction_types TEXT[],
    applicable_states TEXT[],
    excluded_states TEXT[],
    applicable_channels TEXT[],
    applicable_investors TEXT[],

    -- Template Source
    source_type VARCHAR(30) NOT NULL,
    source_vendor VARCHAR(100),
    source_form_id VARCHAR(100),

    -- Current Version
    current_version_id UUID,
    current_version_number VARCHAR(20),

    -- Output Settings
    output_formats TEXT[] DEFAULT ARRAY['pdf'],
    default_output_format VARCHAR(20) DEFAULT 'pdf',
    supports_esign BOOLEAN DEFAULT true,
    supports_print BOOLEAN DEFAULT true,

    -- Language Support
    available_languages TEXT[] DEFAULT ARRAY['en'],
    default_language VARCHAR(10) DEFAULT 'en',
    requires_translation BOOLEAN DEFAULT false,

    -- Page Settings
    page_size VARCHAR(20) DEFAULT 'letter',
    page_orientation VARCHAR(20) DEFAULT 'portrait',
    page_margins JSONB DEFAULT '{"top": 1, "bottom": 1, "left": 1, "right": 1}',

    -- Acknowledgment/Signature Requirements
    requires_acknowledgment BOOLEAN DEFAULT false,
    requires_signature BOOLEAN DEFAULT false,
    signature_locations JSONB,
    requires_notarization BOOLEAN DEFAULT false,
    requires_witness BOOLEAN DEFAULT false,

    -- Generation Settings
    generation_engine VARCHAR(50) DEFAULT 'internal',
    generation_timeout_seconds INTEGER DEFAULT 60,
    retry_on_failure BOOLEAN DEFAULT true,
    max_retries INTEGER DEFAULT 3,

    -- Caching
    cache_enabled BOOLEAN DEFAULT false,
    cache_ttl_seconds INTEGER,

    -- Status
    status VARCHAR(30) NOT NULL DEFAULT 'draft',
    is_active BOOLEAN DEFAULT true,
    deprecated BOOLEAN DEFAULT false,
    deprecated_date DATE,
    replacement_template_id UUID REFERENCES document_templates(id),

    -- Metadata
    tags TEXT[],
    metadata JSONB DEFAULT '{}',

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,
    deleted_at TIMESTAMP WITH TIME ZONE,
    deleted_by UUID,

    -- Constraints
    CONSTRAINT chk_template_category CHECK (category IN (
        'regulatory_disclosure', 'state_disclosure', 'loan_document',
        'closing_document', 'compliance', 'correspondence', 'custom'
    )),
    CONSTRAINT chk_owner_type CHECK (owner_type IN (
        'system', 'organization', 'branch', 'user'
    )),
    CONSTRAINT chk_source_type CHECK (source_type IN (
        'system', 'vendor', 'uploaded', 'custom_built'
    )),
    CONSTRAINT chk_template_status CHECK (status IN (
        'draft', 'pending_review', 'approved', 'active', 'inactive', 'deprecated'
    ))
);

-- Indexes
CREATE INDEX idx_doc_templ_code ON document_templates(template_code) WHERE NOT is_deleted;
CREATE INDEX idx_doc_templ_category ON document_templates(category) WHERE NOT is_deleted;
CREATE INDEX idx_doc_templ_type ON document_templates(document_type) WHERE NOT is_deleted;
CREATE INDEX idx_doc_templ_regulatory ON document_templates(is_regulatory) WHERE is_regulatory = true AND NOT is_deleted;
CREATE INDEX idx_doc_templ_active ON document_templates(is_active, status) WHERE NOT is_deleted;
CREATE INDEX idx_doc_templ_owner ON document_templates(owner_type, owner_id) WHERE NOT is_deleted;
CREATE INDEX idx_doc_templ_states ON document_templates USING GIN(applicable_states) WHERE NOT is_deleted;
CREATE INDEX idx_doc_templ_loan_types ON document_templates USING GIN(applicable_loan_types) WHERE NOT is_deleted;

-- Unique constraint
CREATE UNIQUE INDEX idx_doc_templ_code_unique ON document_templates(template_code, owner_organization_id) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_document_templates_timestamp
    BEFORE UPDATE ON document_templates
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 6. template_versions

Version control for templates.

```sql
CREATE TABLE template_versions (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent Reference
    template_id UUID NOT NULL REFERENCES document_templates(id),

    -- Version Identification
    version_number VARCHAR(20) NOT NULL,
    major_version INTEGER NOT NULL,
    minor_version INTEGER NOT NULL,
    patch_version INTEGER NOT NULL DEFAULT 0,
    version_label VARCHAR(100),

    -- Version Status
    status VARCHAR(30) NOT NULL DEFAULT 'draft',
    is_current BOOLEAN NOT NULL DEFAULT false,
    is_published BOOLEAN NOT NULL DEFAULT false,

    -- Template Content
    template_content BYTEA,
    template_content_type VARCHAR(50),
    template_content_hash VARCHAR(128),
    template_source_url VARCHAR(500),

    -- HTML Template (for web rendering)
    html_template TEXT,
    css_styles TEXT,

    -- PDF Template
    pdf_template_url VARCHAR(500),
    pdf_template_hash VARCHAR(128),

    -- MISMO/XML Schema
    mismo_version VARCHAR(20),
    xml_schema_url VARCHAR(500),

    -- Change Tracking
    change_summary TEXT,
    change_details JSONB,
    breaking_changes BOOLEAN DEFAULT false,

    -- Regulatory Changes
    regulatory_change BOOLEAN DEFAULT false,
    regulatory_change_effective DATE,
    regulatory_change_reference VARCHAR(200),

    -- Approval Workflow
    submitted_for_review_at TIMESTAMP WITH TIME ZONE,
    submitted_by UUID,
    reviewed_at TIMESTAMP WITH TIME ZONE,
    reviewed_by UUID,
    review_comments TEXT,
    approved_at TIMESTAMP WITH TIME ZONE,
    approved_by UUID,
    rejected_at TIMESTAMP WITH TIME ZONE,
    rejected_by UUID,
    rejection_reason TEXT,

    -- Publishing
    published_at TIMESTAMP WITH TIME ZONE,
    published_by UUID,
    effective_date DATE,
    expiration_date DATE,

    -- Testing
    test_status VARCHAR(30) DEFAULT 'not_tested',
    tested_at TIMESTAMP WITH TIME ZONE,
    tested_by UUID,
    test_results JSONB,

    -- Usage Statistics
    usage_count BIGINT DEFAULT 0,
    last_used_at TIMESTAMP WITH TIME ZONE,
    error_count INTEGER DEFAULT 0,
    last_error_at TIMESTAMP WITH TIME ZONE,

    -- Metadata
    metadata JSONB DEFAULT '{}',

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,
    deleted_at TIMESTAMP WITH TIME ZONE,
    deleted_by UUID,

    -- Constraints
    CONSTRAINT chk_version_status CHECK (status IN (
        'draft', 'pending_review', 'approved', 'published', 'deprecated', 'archived'
    )),
    CONSTRAINT chk_test_status CHECK (test_status IN (
        'not_tested', 'testing', 'passed', 'failed', 'skipped'
    ))
);

-- Indexes
CREATE INDEX idx_templ_ver_template ON template_versions(template_id) WHERE NOT is_deleted;
CREATE INDEX idx_templ_ver_status ON template_versions(status) WHERE NOT is_deleted;
CREATE INDEX idx_templ_ver_current ON template_versions(template_id, is_current) WHERE is_current = true AND NOT is_deleted;
CREATE INDEX idx_templ_ver_published ON template_versions(template_id, is_published) WHERE is_published = true AND NOT is_deleted;
CREATE INDEX idx_templ_ver_effective ON template_versions(effective_date) WHERE NOT is_deleted;
CREATE INDEX idx_templ_ver_hash ON template_versions(template_content_hash) WHERE template_content_hash IS NOT NULL;

-- Unique constraint for version number within template
CREATE UNIQUE INDEX idx_templ_ver_number ON template_versions(template_id, version_number) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_template_versions_timestamp
    BEFORE UPDATE ON template_versions
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 7. template_fields

Merge fields for document templates.

```sql
CREATE TABLE template_fields (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent References
    template_id UUID NOT NULL REFERENCES document_templates(id),
    template_version_id UUID REFERENCES template_versions(id),

    -- Field Identification
    field_code VARCHAR(100) NOT NULL,
    field_name VARCHAR(200) NOT NULL,
    field_label VARCHAR(200),
    description TEXT,

    -- Field Classification
    field_category VARCHAR(50) NOT NULL,
    field_group VARCHAR(100),
    field_order INTEGER DEFAULT 0,

    -- Data Source
    source_type VARCHAR(50) NOT NULL,
    source_path VARCHAR(500),
    source_entity VARCHAR(100),
    source_field VARCHAR(100),
    mismo_path VARCHAR(500),

    -- Data Type and Validation
    data_type VARCHAR(30) NOT NULL,
    format_pattern VARCHAR(200),
    display_format VARCHAR(100),

    -- Field Constraints
    is_required BOOLEAN DEFAULT false,
    required_condition TEXT,
    min_length INTEGER,
    max_length INTEGER,
    min_value DECIMAL(18,6),
    max_value DECIMAL(18,6),
    allowed_values TEXT[],
    validation_regex VARCHAR(500),

    -- Default Value
    default_value TEXT,
    default_value_expression TEXT,

    -- Calculations
    is_calculated BOOLEAN DEFAULT false,
    calculation_formula TEXT,
    calculation_dependencies TEXT[],

    -- Conditional Display
    is_conditional BOOLEAN DEFAULT false,
    display_condition TEXT,
    hide_if_empty BOOLEAN DEFAULT false,

    -- Formatting
    number_format VARCHAR(50),
    decimal_places INTEGER,
    date_format VARCHAR(50),
    currency_code VARCHAR(3) DEFAULT 'USD',
    prefix VARCHAR(20),
    suffix VARCHAR(20),
    text_transform VARCHAR(20),

    -- Position in Template
    page_number INTEGER,
    x_position DECIMAL(8,2),
    y_position DECIMAL(8,2),
    width DECIMAL(8,2),
    height DECIMAL(8,2),
    font_name VARCHAR(100),
    font_size INTEGER,
    font_style VARCHAR(30),
    alignment VARCHAR(20),

    -- Repeating Fields
    is_repeating BOOLEAN DEFAULT false,
    repeat_source VARCHAR(200),
    repeat_limit INTEGER,

    -- Multi-language
    translations JSONB DEFAULT '{}',

    -- Metadata
    metadata JSONB DEFAULT '{}',

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,

    -- Constraints
    CONSTRAINT chk_field_category CHECK (field_category IN (
        'borrower', 'property', 'loan', 'pricing', 'fees',
        'dates', 'lender', 'settlement', 'compliance', 'custom'
    )),
    CONSTRAINT chk_source_type CHECK (source_type IN (
        'loan_data', 'borrower_data', 'property_data', 'pricing_data',
        'fee_data', 'calculation', 'static', 'custom', 'lookup'
    )),
    CONSTRAINT chk_data_type CHECK (data_type IN (
        'string', 'integer', 'decimal', 'currency', 'percentage',
        'date', 'datetime', 'boolean', 'address', 'phone', 'ssn',
        'ein', 'email', 'multiline', 'array', 'object'
    )),
    CONSTRAINT chk_text_transform CHECK (text_transform IS NULL OR text_transform IN (
        'uppercase', 'lowercase', 'capitalize', 'title_case'
    ))
);

-- Indexes
CREATE INDEX idx_templ_field_template ON template_fields(template_id) WHERE NOT is_deleted;
CREATE INDEX idx_templ_field_version ON template_fields(template_version_id) WHERE NOT is_deleted;
CREATE INDEX idx_templ_field_code ON template_fields(field_code) WHERE NOT is_deleted;
CREATE INDEX idx_templ_field_category ON template_fields(field_category) WHERE NOT is_deleted;
CREATE INDEX idx_templ_field_source ON template_fields(source_entity, source_field) WHERE NOT is_deleted;

-- Unique constraint
CREATE UNIQUE INDEX idx_templ_field_unique ON template_fields(template_id, template_version_id, field_code) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_template_fields_timestamp
    BEFORE UPDATE ON template_fields
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 8. template_conditions

Conditional content rules for templates.

```sql
CREATE TABLE template_conditions (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent References
    template_id UUID NOT NULL REFERENCES document_templates(id),
    template_version_id UUID REFERENCES template_versions(id),

    -- Condition Identification
    condition_code VARCHAR(100) NOT NULL,
    condition_name VARCHAR(200) NOT NULL,
    description TEXT,

    -- Condition Type
    condition_type VARCHAR(30) NOT NULL,

    -- Condition Logic
    evaluation_order INTEGER DEFAULT 0,
    condition_expression TEXT NOT NULL,
    condition_language VARCHAR(30) DEFAULT 'simple',

    -- Simple Condition Components
    left_operand VARCHAR(500),
    operator VARCHAR(30),
    right_operand VARCHAR(500),

    -- Compound Conditions
    logical_operator VARCHAR(10),
    parent_condition_id UUID REFERENCES template_conditions(id),
    child_conditions UUID[],

    -- Action when True
    true_action VARCHAR(30) NOT NULL,
    true_content TEXT,
    true_template_section VARCHAR(100),
    true_field_values JSONB,

    -- Action when False
    false_action VARCHAR(30) DEFAULT 'hide',
    false_content TEXT,
    false_template_section VARCHAR(100),
    false_field_values JSONB,

    -- Affected Elements
    affected_elements JSONB,
    affected_pages INTEGER[],
    affected_fields TEXT[],

    -- State-Specific Conditions
    applicable_states TEXT[],

    -- Loan Type Conditions
    applicable_loan_types TEXT[],
    applicable_property_types TEXT[],

    -- Metadata
    metadata JSONB DEFAULT '{}',

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,

    -- Constraints
    CONSTRAINT chk_condition_type CHECK (condition_type IN (
        'field_visibility', 'section_visibility', 'page_inclusion',
        'content_swap', 'value_override', 'format_change', 'validation'
    )),
    CONSTRAINT chk_condition_language CHECK (condition_language IN (
        'simple', 'javascript', 'jsonpath', 'sql'
    )),
    CONSTRAINT chk_operator CHECK (operator IS NULL OR operator IN (
        'equals', 'not_equals', 'greater_than', 'less_than',
        'greater_equals', 'less_equals', 'contains', 'not_contains',
        'starts_with', 'ends_with', 'in', 'not_in', 'is_empty',
        'is_not_empty', 'is_true', 'is_false', 'matches_regex'
    )),
    CONSTRAINT chk_logical_operator CHECK (logical_operator IS NULL OR logical_operator IN (
        'AND', 'OR', 'NOT'
    )),
    CONSTRAINT chk_true_action CHECK (true_action IN (
        'show', 'hide', 'include', 'exclude', 'replace',
        'append', 'prepend', 'set_value', 'apply_format'
    )),
    CONSTRAINT chk_false_action CHECK (false_action IS NULL OR false_action IN (
        'show', 'hide', 'include', 'exclude', 'replace',
        'append', 'prepend', 'set_value', 'apply_format'
    ))
);

-- Indexes
CREATE INDEX idx_templ_cond_template ON template_conditions(template_id) WHERE NOT is_deleted;
CREATE INDEX idx_templ_cond_version ON template_conditions(template_version_id) WHERE NOT is_deleted;
CREATE INDEX idx_templ_cond_type ON template_conditions(condition_type) WHERE NOT is_deleted;
CREATE INDEX idx_templ_cond_parent ON template_conditions(parent_condition_id) WHERE parent_condition_id IS NOT NULL AND NOT is_deleted;
CREATE INDEX idx_templ_cond_order ON template_conditions(template_id, evaluation_order) WHERE NOT is_deleted;
CREATE INDEX idx_templ_cond_states ON template_conditions USING GIN(applicable_states) WHERE applicable_states IS NOT NULL AND NOT is_deleted;

-- Unique constraint
CREATE UNIQUE INDEX idx_templ_cond_unique ON template_conditions(template_id, template_version_id, condition_code) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_template_conditions_timestamp
    BEFORE UPDATE ON template_conditions
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 9. generated_documents

Tracks all generated documents.

```sql
CREATE TABLE generated_documents (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent References
    disclosure_document_id UUID REFERENCES disclosure_documents(id),
    package_id UUID REFERENCES disclosure_packages(id),
    loan_id UUID NOT NULL,

    -- Document Identification
    document_guid VARCHAR(100) NOT NULL,
    document_type VARCHAR(100) NOT NULL,
    document_name VARCHAR(300) NOT NULL,

    -- Template Reference
    template_id UUID REFERENCES document_templates(id),
    template_version_id UUID REFERENCES template_versions(id),
    template_code VARCHAR(50),

    -- Generation Details
    generation_request_id UUID,
    generation_method VARCHAR(50) NOT NULL,
    generation_engine VARCHAR(50),
    generation_engine_version VARCHAR(20),

    -- Generation Timing
    generation_requested_at TIMESTAMP WITH TIME ZONE NOT NULL,
    generation_started_at TIMESTAMP WITH TIME ZONE,
    generation_completed_at TIMESTAMP WITH TIME ZONE,
    generation_duration_ms INTEGER,

    -- Generation Status
    status VARCHAR(30) NOT NULL DEFAULT 'pending',
    error_code VARCHAR(50),
    error_message TEXT,
    error_details JSONB,
    retry_count INTEGER DEFAULT 0,

    -- Input Data
    merge_data JSONB,
    merge_data_hash VARCHAR(128),
    merge_field_count INTEGER,
    conditional_sections_applied TEXT[],

    -- Output Document
    output_format VARCHAR(20) NOT NULL,
    file_name VARCHAR(300),
    file_size_bytes BIGINT,
    page_count INTEGER,
    document_hash VARCHAR(128),
    hash_algorithm VARCHAR(20) DEFAULT 'SHA-256',

    -- Storage
    storage_provider VARCHAR(50),
    storage_bucket VARCHAR(100),
    storage_key VARCHAR(500),
    storage_url VARCHAR(500),
    storage_redundancy VARCHAR(30),

    -- Content Extraction
    extracted_text TEXT,
    extracted_text_hash VARCHAR(128),
    ocr_performed BOOLEAN DEFAULT false,

    -- Watermark
    watermarked BOOLEAN DEFAULT false,
    watermark_type VARCHAR(30),
    watermark_text VARCHAR(200),

    -- Digital Signature
    digitally_signed BOOLEAN DEFAULT false,
    digital_signature BYTEA,
    signing_certificate_id VARCHAR(200),
    signed_at TIMESTAMP WITH TIME ZONE,

    -- Compliance
    pdf_a_compliant BOOLEAN DEFAULT false,
    pdf_version VARCHAR(10),
    accessibility_compliant BOOLEAN DEFAULT false,

    -- Caching
    cached BOOLEAN DEFAULT false,
    cache_key VARCHAR(200),
    cache_expires_at TIMESTAMP WITH TIME ZONE,

    -- Metadata
    metadata JSONB DEFAULT '{}',

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,
    deleted_at TIMESTAMP WITH TIME ZONE,
    deleted_by UUID,

    -- Constraints
    CONSTRAINT chk_gen_doc_status CHECK (status IN (
        'pending', 'queued', 'generating', 'completed',
        'failed', 'cancelled', 'expired'
    )),
    CONSTRAINT chk_gen_method CHECK (generation_method IN (
        'template_merge', 'dynamic_generation', 'form_fill',
        'pdf_assembly', 'external_vendor', 'manual_upload'
    )),
    CONSTRAINT chk_gen_output_format CHECK (output_format IN (
        'pdf', 'pdf_a', 'html', 'xml', 'mismo_xml', 'docx', 'tiff'
    ))
);

-- Indexes
CREATE INDEX idx_gen_doc_disclosure ON generated_documents(disclosure_document_id) WHERE NOT is_deleted;
CREATE INDEX idx_gen_doc_package ON generated_documents(package_id) WHERE NOT is_deleted;
CREATE INDEX idx_gen_doc_loan ON generated_documents(loan_id) WHERE NOT is_deleted;
CREATE INDEX idx_gen_doc_template ON generated_documents(template_id) WHERE NOT is_deleted;
CREATE INDEX idx_gen_doc_status ON generated_documents(status) WHERE NOT is_deleted;
CREATE INDEX idx_gen_doc_type ON generated_documents(document_type) WHERE NOT is_deleted;
CREATE INDEX idx_gen_doc_hash ON generated_documents(document_hash) WHERE document_hash IS NOT NULL;
CREATE INDEX idx_gen_doc_cache ON generated_documents(cache_key) WHERE cached = true AND cache_expires_at > CURRENT_TIMESTAMP;

-- Unique constraint
CREATE UNIQUE INDEX idx_gen_doc_guid ON generated_documents(document_guid) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_generated_documents_timestamp
    BEFORE UPDATE ON generated_documents
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 10. state_disclosures

State-specific disclosure requirements.

```sql
CREATE TABLE state_disclosures (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- State Identification
    state_code VARCHAR(2) NOT NULL,
    state_name VARCHAR(100) NOT NULL,

    -- Disclosure Identification
    disclosure_code VARCHAR(50) NOT NULL,
    disclosure_name VARCHAR(200) NOT NULL,
    disclosure_description TEXT,

    -- Legal Reference
    statute_reference VARCHAR(200),
    regulation_reference VARCHAR(200),
    administrative_code VARCHAR(200),

    -- Applicability
    loan_types_required TEXT[],
    property_types_required TEXT[],
    transaction_types_required TEXT[],
    lien_positions TEXT[],
    loan_purposes TEXT[],

    -- Amount Thresholds
    min_loan_amount DECIMAL(15,2),
    max_loan_amount DECIMAL(15,2),
    min_apr DECIMAL(8,5),
    max_apr DECIMAL(8,5),

    -- Timing Requirements
    timing_requirement VARCHAR(100) NOT NULL,
    days_before_closing INTEGER,
    days_after_application INTEGER,
    business_days BOOLEAN DEFAULT true,

    -- Delivery Requirements
    delivery_methods_allowed TEXT[],
    electronic_delivery_allowed BOOLEAN DEFAULT true,
    wet_signature_required BOOLEAN DEFAULT false,
    notarization_required BOOLEAN DEFAULT false,
    witness_required BOOLEAN DEFAULT false,

    -- Acknowledgment Requirements
    acknowledgment_required BOOLEAN DEFAULT false,
    acknowledgment_timing VARCHAR(100),
    acknowledgment_type VARCHAR(50),

    -- Template
    template_id UUID REFERENCES document_templates(id),
    form_number VARCHAR(50),
    official_form_url VARCHAR(500),

    -- Language Requirements
    primary_language_required VARCHAR(10) DEFAULT 'en',
    translation_required BOOLEAN DEFAULT false,
    translated_languages TEXT[],

    -- Content Requirements
    required_content JSONB,
    prohibited_content JSONB,
    content_notes TEXT,

    -- Fee Requirements
    fee_disclosure_required BOOLEAN DEFAULT false,
    max_fees_allowed JSONB,

    -- Effective Dates
    effective_date DATE NOT NULL,
    expiration_date DATE,

    -- Compliance Tracking
    compliance_priority VARCHAR(20) DEFAULT 'required',
    penalty_for_noncompliance TEXT,
    cure_period_days INTEGER,

    -- Status
    is_active BOOLEAN DEFAULT true,
    superseded_by_id UUID REFERENCES state_disclosures(id),

    -- Metadata
    source_url VARCHAR(500),
    last_verified_date DATE,
    verified_by VARCHAR(200),
    notes TEXT,
    metadata JSONB DEFAULT '{}',

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,

    -- Constraints
    CONSTRAINT chk_state_code CHECK (state_code ~ '^[A-Z]{2}$'),
    CONSTRAINT chk_timing_requirement CHECK (timing_requirement IN (
        'at_application', 'within_3_days', 'before_closing',
        'at_closing', 'within_3_days_of_closing', 'upon_request',
        'before_commitment', 'custom'
    )),
    CONSTRAINT chk_compliance_priority CHECK (compliance_priority IN (
        'required', 'recommended', 'optional', 'conditional'
    ))
);

-- Indexes
CREATE INDEX idx_state_disc_state ON state_disclosures(state_code) WHERE NOT is_deleted;
CREATE INDEX idx_state_disc_code ON state_disclosures(disclosure_code) WHERE NOT is_deleted;
CREATE INDEX idx_state_disc_active ON state_disclosures(is_active) WHERE NOT is_deleted;
CREATE INDEX idx_state_disc_effective ON state_disclosures(effective_date, expiration_date) WHERE NOT is_deleted;
CREATE INDEX idx_state_disc_template ON state_disclosures(template_id) WHERE template_id IS NOT NULL AND NOT is_deleted;
CREATE INDEX idx_state_disc_loan_types ON state_disclosures USING GIN(loan_types_required) WHERE NOT is_deleted;

-- Unique constraint
CREATE UNIQUE INDEX idx_state_disc_unique ON state_disclosures(state_code, disclosure_code, effective_date) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_state_disclosures_timestamp
    BEFORE UPDATE ON state_disclosures
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 11. state_disclosure_requirements

Additional state-specific requirements tracking.

```sql
CREATE TABLE state_disclosure_requirements (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- State Reference
    state_code VARCHAR(2) NOT NULL,
    state_disclosure_id UUID REFERENCES state_disclosures(id),

    -- Requirement Identification
    requirement_code VARCHAR(50) NOT NULL,
    requirement_name VARCHAR(200) NOT NULL,
    requirement_type VARCHAR(50) NOT NULL,
    description TEXT,

    -- Applicability Conditions
    applies_when JSONB,
    condition_expression TEXT,

    -- Requirement Details
    requirement_text TEXT,
    prescribed_language TEXT,
    font_size_minimum INTEGER,
    prominence_requirements TEXT,

    -- Location Requirements
    document_section VARCHAR(100),
    page_placement VARCHAR(50),
    proximity_requirements TEXT,

    -- Citation
    legal_citation VARCHAR(200),
    enforcement_agency VARCHAR(200),

    -- Effective Dates
    effective_date DATE NOT NULL,
    expiration_date DATE,

    -- Status
    is_active BOOLEAN DEFAULT true,

    -- Metadata
    metadata JSONB DEFAULT '{}',

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,

    -- Constraints
    CONSTRAINT chk_req_type CHECK (requirement_type IN (
        'content', 'format', 'timing', 'delivery', 'signature',
        'acknowledgment', 'language', 'fee_limit', 'calculation'
    ))
);

-- Indexes
CREATE INDEX idx_state_req_state ON state_disclosure_requirements(state_code) WHERE NOT is_deleted;
CREATE INDEX idx_state_req_disclosure ON state_disclosure_requirements(state_disclosure_id) WHERE NOT is_deleted;
CREATE INDEX idx_state_req_type ON state_disclosure_requirements(requirement_type) WHERE NOT is_deleted;
CREATE INDEX idx_state_req_active ON state_disclosure_requirements(is_active, effective_date) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_state_disclosure_requirements_timestamp
    BEFORE UPDATE ON state_disclosure_requirements
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 12. disclosure_change_reasons

Changed circumstance tracking for revised disclosures.

```sql
CREATE TABLE disclosure_change_reasons (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent References
    package_id UUID NOT NULL REFERENCES disclosure_packages(id),
    original_package_id UUID REFERENCES disclosure_packages(id),
    loan_id UUID NOT NULL,

    -- Change Identification
    change_number VARCHAR(50) NOT NULL,
    change_sequence INTEGER NOT NULL,

    -- Change Classification
    change_category VARCHAR(50) NOT NULL,
    change_type VARCHAR(100) NOT NULL,
    is_valid_change_circumstance BOOLEAN NOT NULL,
    regulatory_category VARCHAR(50),

    -- Change Trigger
    trigger_event VARCHAR(100) NOT NULL,
    trigger_date DATE NOT NULL,
    trigger_description TEXT,
    trigger_source VARCHAR(100),

    -- Changed Values
    changed_fields JSONB NOT NULL,
    original_values JSONB NOT NULL,
    new_values JSONB NOT NULL,

    -- Specific Change Details
    rate_changed BOOLEAN DEFAULT false,
    original_rate DECIMAL(8,5),
    new_rate DECIMAL(8,5),
    rate_lock_changed BOOLEAN DEFAULT false,

    fees_changed BOOLEAN DEFAULT false,
    original_total_fees DECIMAL(12,2),
    new_total_fees DECIMAL(12,2),
    fee_changes JSONB,

    loan_amount_changed BOOLEAN DEFAULT false,
    original_loan_amount DECIMAL(15,2),
    new_loan_amount DECIMAL(15,2),

    loan_program_changed BOOLEAN DEFAULT false,
    original_program VARCHAR(100),
    new_program VARCHAR(100),

    property_value_changed BOOLEAN DEFAULT false,
    original_property_value DECIMAL(15,2),
    new_property_value DECIMAL(15,2),

    -- Borrower-Requested Changes
    borrower_requested BOOLEAN DEFAULT false,
    borrower_request_date DATE,
    borrower_request_method VARCHAR(50),
    borrower_request_documentation VARCHAR(500),

    -- Timing Compliance
    redisclosure_deadline DATE NOT NULL,
    redisclosure_issued_date TIMESTAMP WITH TIME ZONE,
    timing_compliant BOOLEAN,
    days_to_redisclosure INTEGER,

    -- Tolerance Impact
    tolerance_category_impacted VARCHAR(20),
    tolerance_impact_amount DECIMAL(12,2),
    tolerance_cure_required BOOLEAN DEFAULT false,

    -- Documentation
    documentation_required BOOLEAN DEFAULT true,
    documentation_provided BOOLEAN DEFAULT false,
    documentation_references TEXT[],
    supporting_document_ids UUID[],

    -- Approval
    requires_approval BOOLEAN DEFAULT true,
    approved BOOLEAN,
    approved_by UUID,
    approved_at TIMESTAMP WITH TIME ZONE,
    approval_notes TEXT,

    -- Rejection
    rejected BOOLEAN DEFAULT false,
    rejected_by UUID,
    rejected_at TIMESTAMP WITH TIME ZONE,
    rejection_reason TEXT,

    -- Status
    status VARCHAR(30) NOT NULL DEFAULT 'pending',

    -- Metadata
    metadata JSONB DEFAULT '{}',
    notes TEXT,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,

    -- Constraints
    CONSTRAINT chk_change_category CHECK (change_category IN (
        'changed_circumstance', 'borrower_requested', 'tolerance_cure',
        'rate_lock_extension', 'rate_lock_expiration', 'settlement_delay',
        'construction_phase', 'information_correction', 'other'
    )),
    CONSTRAINT chk_regulatory_category CHECK (regulatory_category IS NULL OR regulatory_category IN (
        'extraordinary_event', 'information_inaccuracy', 'new_information',
        'borrower_requested_change', 'rate_lock_expired', 'tolerance_cure',
        'construction_loan', 'settlement_date_change'
    )),
    CONSTRAINT chk_change_status CHECK (status IN (
        'pending', 'approved', 'rejected', 'applied', 'voided'
    ))
);

-- Indexes
CREATE INDEX idx_disc_change_package ON disclosure_change_reasons(package_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_change_original ON disclosure_change_reasons(original_package_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_change_loan ON disclosure_change_reasons(loan_id) WHERE NOT is_deleted;
CREATE INDEX idx_disc_change_category ON disclosure_change_reasons(change_category) WHERE NOT is_deleted;
CREATE INDEX idx_disc_change_trigger ON disclosure_change_reasons(trigger_date) WHERE NOT is_deleted;
CREATE INDEX idx_disc_change_deadline ON disclosure_change_reasons(redisclosure_deadline) WHERE NOT is_deleted;
CREATE INDEX idx_disc_change_status ON disclosure_change_reasons(status) WHERE NOT is_deleted;
CREATE INDEX idx_disc_change_valid ON disclosure_change_reasons(is_valid_change_circumstance) WHERE NOT is_deleted;

-- Unique constraint
CREATE UNIQUE INDEX idx_disc_change_number ON disclosure_change_reasons(change_number) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_disclosure_change_reasons_timestamp
    BEFORE UPDATE ON disclosure_change_reasons
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 13. tolerance_tracking

Tolerance calculation and cure tracking.

```sql
CREATE TABLE tolerance_tracking (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent References
    loan_id UUID NOT NULL,
    initial_le_package_id UUID REFERENCES disclosure_packages(id),
    final_cd_package_id UUID REFERENCES disclosure_packages(id),

    -- Tracking Period
    tracking_start_date DATE NOT NULL,
    tracking_end_date DATE,
    consummation_date DATE,

    -- Zero Tolerance Category
    zero_tolerance_le_total DECIMAL(12,2) DEFAULT 0,
    zero_tolerance_cd_total DECIMAL(12,2) DEFAULT 0,
    zero_tolerance_variance DECIMAL(12,2) DEFAULT 0,
    zero_tolerance_compliant BOOLEAN,
    zero_tolerance_items JSONB,

    -- 10% Tolerance Category
    ten_pct_tolerance_le_total DECIMAL(12,2) DEFAULT 0,
    ten_pct_tolerance_cd_total DECIMAL(12,2) DEFAULT 0,
    ten_pct_tolerance_allowed DECIMAL(12,2) DEFAULT 0,
    ten_pct_tolerance_variance DECIMAL(12,2) DEFAULT 0,
    ten_pct_tolerance_compliant BOOLEAN,
    ten_pct_tolerance_items JSONB,

    -- No Tolerance Category
    no_tolerance_le_total DECIMAL(12,2) DEFAULT 0,
    no_tolerance_cd_total DECIMAL(12,2) DEFAULT 0,
    no_tolerance_variance DECIMAL(12,2) DEFAULT 0,
    no_tolerance_items JSONB,

    -- Overall Compliance
    overall_compliant BOOLEAN,
    total_variance DECIMAL(12,2) DEFAULT 0,
    total_cure_amount DECIMAL(12,2) DEFAULT 0,

    -- Cure Information
    cure_required BOOLEAN DEFAULT false,
    cure_amount DECIMAL(12,2) DEFAULT 0,
    cure_deadline DATE,
    cure_method VARCHAR(50),
    cure_completed BOOLEAN DEFAULT false,
    cure_completed_date DATE,
    cure_payment_reference VARCHAR(100),

    -- Itemized Variances
    itemized_variances JSONB,

    -- Changed Circumstance Adjustments
    valid_increases JSONB,
    total_valid_increase_amount DECIMAL(12,2) DEFAULT 0,

    -- Status
    status VARCHAR(30) NOT NULL DEFAULT 'tracking',
    calculation_date TIMESTAMP WITH TIME ZONE,
    final_calculation BOOLEAN DEFAULT false,

    -- Metadata
    metadata JSONB DEFAULT '{}',
    notes TEXT,

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,

    -- Constraints
    CONSTRAINT chk_tolerance_status CHECK (status IN (
        'tracking', 'calculated', 'compliant', 'non_compliant', 'cured', 'closed'
    )),
    CONSTRAINT chk_cure_method CHECK (cure_method IS NULL OR cure_method IN (
        'lender_credit', 'check_refund', 'wire_refund', 'escrow_adjustment'
    ))
);

-- Indexes
CREATE INDEX idx_tolerance_loan ON tolerance_tracking(loan_id) WHERE NOT is_deleted;
CREATE INDEX idx_tolerance_initial_le ON tolerance_tracking(initial_le_package_id) WHERE NOT is_deleted;
CREATE INDEX idx_tolerance_final_cd ON tolerance_tracking(final_cd_package_id) WHERE NOT is_deleted;
CREATE INDEX idx_tolerance_status ON tolerance_tracking(status) WHERE NOT is_deleted;
CREATE INDEX idx_tolerance_cure ON tolerance_tracking(cure_required, cure_completed) WHERE cure_required = true AND NOT is_deleted;
CREATE INDEX idx_tolerance_compliant ON tolerance_tracking(overall_compliant) WHERE NOT is_deleted;

-- Triggers
CREATE TRIGGER update_tolerance_tracking_timestamp
    BEFORE UPDATE ON tolerance_tracking
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 14. fee_itemizations

Detailed fee itemization for disclosures.

```sql
CREATE TABLE fee_itemizations (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Parent References
    package_id UUID NOT NULL REFERENCES disclosure_packages(id),
    document_id UUID REFERENCES disclosure_documents(id),
    loan_id UUID NOT NULL,

    -- Fee Source Reference
    source_fee_id UUID,

    -- Fee Identification
    fee_code VARCHAR(50) NOT NULL,
    fee_name VARCHAR(200) NOT NULL,
    fee_description TEXT,

    -- Disclosure Section
    disclosure_section VARCHAR(10) NOT NULL,
    section_letter VARCHAR(5),
    line_number VARCHAR(10),
    is_aggregate_line BOOLEAN DEFAULT false,

    -- Fee Classification
    fee_type VARCHAR(50) NOT NULL,
    fee_category VARCHAR(50) NOT NULL,
    tolerance_category VARCHAR(30) NOT NULL,

    -- Fee Amount
    disclosed_amount DECIMAL(12,2) NOT NULL,
    actual_amount DECIMAL(12,2),
    variance_amount DECIMAL(12,2),

    -- Component Breakdown
    base_amount DECIMAL(12,2),
    tax_amount DECIMAL(12,2),
    points_amount DECIMAL(12,2),
    other_amount DECIMAL(12,2),

    -- Payment Details
    paid_by VARCHAR(30) NOT NULL,
    paid_to VARCHAR(200),
    paid_at VARCHAR(30),
    poc_amount DECIMAL(12,2) DEFAULT 0,
    financed_amount DECIMAL(12,2) DEFAULT 0,

    -- APR/Finance Charge
    apr_fee BOOLEAN DEFAULT false,
    finance_charge_fee BOOLEAN DEFAULT false,
    prepaid_finance_charge BOOLEAN DEFAULT false,

    -- Service Provider
    provider_name VARCHAR(200),
    provider_id UUID,
    can_shop BOOLEAN DEFAULT false,
    borrower_selected_provider BOOLEAN DEFAULT false,

    -- Regulatory Flags
    is_required BOOLEAN DEFAULT true,
    is_optional BOOLEAN DEFAULT false,
    is_third_party BOOLEAN DEFAULT false,

    -- Comparison
    comparison_reference_id UUID,
    changed_from_prior BOOLEAN DEFAULT false,
    prior_amount DECIMAL(12,2),
    change_reason VARCHAR(200),

    -- Display Order
    display_order INTEGER DEFAULT 0,

    -- Metadata
    metadata JSONB DEFAULT '{}',

    -- Audit Fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID NOT NULL,
    version INTEGER DEFAULT 1,
    is_deleted BOOLEAN DEFAULT false,

    -- Constraints
    CONSTRAINT chk_fee_section CHECK (disclosure_section IN (
        'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O'
    )),
    CONSTRAINT chk_tolerance_cat CHECK (tolerance_category IN (
        'zero_tolerance', 'ten_percent_tolerance', 'no_tolerance', 'not_applicable'
    )),
    CONSTRAINT chk_paid_by CHECK (paid_by IN (
        'borrower', 'seller', 'lender', 'broker', 'other', 'split'
    )),
    CONSTRAINT chk_paid_at CHECK (paid_at IS NULL OR paid_at IN (
        'closing', 'before_closing', 'poc'
    ))
);

-- Indexes
CREATE INDEX idx_fee_item_package ON fee_itemizations(package_id) WHERE NOT is_deleted;
CREATE INDEX idx_fee_item_document ON fee_itemizations(document_id) WHERE NOT is_deleted;
CREATE INDEX idx_fee_item_loan ON fee_itemizations(loan_id) WHERE NOT is_deleted;
CREATE INDEX idx_fee_item_section ON fee_itemizations(disclosure_section, line_number) WHERE NOT is_deleted;
CREATE INDEX idx_fee_item_tolerance ON fee_itemizations(tolerance_category) WHERE NOT is_deleted;
CREATE INDEX idx_fee_item_code ON fee_itemizations(fee_code) WHERE NOT is_deleted;
CREATE INDEX idx_fee_item_apr ON fee_itemizations(apr_fee) WHERE apr_fee = true AND NOT is_deleted;

-- Triggers
CREATE TRIGGER update_fee_itemizations_timestamp
    BEFORE UPDATE ON fee_itemizations
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

### 15. disclosure_audit_log

Comprehensive audit trail for disclosure operations.

```sql
CREATE TABLE disclosure_audit_log (
    -- Primary Key
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Reference
    entity_type VARCHAR(50) NOT NULL,
    entity_id UUID NOT NULL,
    loan_id UUID,
    package_id UUID,

    -- Action Details
    action VARCHAR(50) NOT NULL,
    action_category VARCHAR(50) NOT NULL,
    action_description TEXT,

    -- Change Details
    field_changed VARCHAR(200),
    old_value TEXT,
    new_value TEXT,
    changes JSONB,

    -- Actor Information
    performed_by UUID NOT NULL,
    performed_by_name VARCHAR(200),
    performed_by_role VARCHAR(100),
    performed_at TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Context
    ip_address INET,
    user_agent TEXT,
    session_id VARCHAR(200),
    request_id VARCHAR(200),

    -- System Context
    system_source VARCHAR(100),
    api_version VARCHAR(20),

    -- Compliance
    compliance_relevant BOOLEAN DEFAULT false,
    compliance_category VARCHAR(50),

    -- Metadata
    metadata JSONB DEFAULT '{}',

    -- Constraints
    CONSTRAINT chk_audit_action_category CHECK (action_category IN (
        'generation', 'delivery', 'acknowledgment', 'revision',
        'approval', 'template', 'compliance', 'access', 'system'
    ))
);

-- Indexes (partitioned by month for performance)
CREATE INDEX idx_disc_audit_entity ON disclosure_audit_log(entity_type, entity_id);
CREATE INDEX idx_disc_audit_loan ON disclosure_audit_log(loan_id) WHERE loan_id IS NOT NULL;
CREATE INDEX idx_disc_audit_package ON disclosure_audit_log(package_id) WHERE package_id IS NOT NULL;
CREATE INDEX idx_disc_audit_timestamp ON disclosure_audit_log(performed_at);
CREATE INDEX idx_disc_audit_user ON disclosure_audit_log(performed_by);
CREATE INDEX idx_disc_audit_action ON disclosure_audit_log(action);
CREATE INDEX idx_disc_audit_compliance ON disclosure_audit_log(compliance_relevant, compliance_category) WHERE compliance_relevant = true;

-- Partitioning (optional - for large deployments)
-- CREATE TABLE disclosure_audit_log_y2024m01 PARTITION OF disclosure_audit_log
--     FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
```

## Supporting Functions

### Disclosure Package Number Generator

```sql
CREATE OR REPLACE FUNCTION generate_disclosure_package_number(
    p_loan_id UUID,
    p_disclosure_type VARCHAR(50),
    p_sequence INTEGER
) RETURNS VARCHAR(50) AS $$
DECLARE
    v_loan_number VARCHAR(50);
    v_type_code VARCHAR(5);
    v_package_number VARCHAR(50);
BEGIN
    -- Get loan number
    SELECT loan_number INTO v_loan_number
    FROM loans WHERE id = p_loan_id;

    -- Map disclosure type to code
    v_type_code := CASE p_disclosure_type
        WHEN 'loan_estimate' THEN 'LE'
        WHEN 'closing_disclosure' THEN 'CD'
        WHEN 'intent_to_proceed' THEN 'ITP'
        WHEN 'state_disclosure_package' THEN 'SD'
        ELSE 'DOC'
    END;

    -- Generate package number
    v_package_number := v_loan_number || '-' || v_type_code || '-' ||
                        LPAD(p_sequence::TEXT, 3, '0');

    RETURN v_package_number;
END;
$$ LANGUAGE plpgsql;
```

### Tolerance Calculation Function

```sql
CREATE OR REPLACE FUNCTION calculate_tolerance_variance(
    p_loan_id UUID,
    p_le_package_id UUID,
    p_cd_package_id UUID
) RETURNS JSONB AS $$
DECLARE
    v_result JSONB;
    v_zero_tol_le DECIMAL(12,2) := 0;
    v_zero_tol_cd DECIMAL(12,2) := 0;
    v_ten_pct_le DECIMAL(12,2) := 0;
    v_ten_pct_cd DECIMAL(12,2) := 0;
    v_ten_pct_allowed DECIMAL(12,2);
BEGIN
    -- Calculate zero tolerance totals
    SELECT
        COALESCE(SUM(CASE WHEN package_id = p_le_package_id THEN disclosed_amount END), 0),
        COALESCE(SUM(CASE WHEN package_id = p_cd_package_id THEN disclosed_amount END), 0)
    INTO v_zero_tol_le, v_zero_tol_cd
    FROM fee_itemizations
    WHERE loan_id = p_loan_id
    AND tolerance_category = 'zero_tolerance'
    AND NOT is_deleted;

    -- Calculate 10% tolerance totals
    SELECT
        COALESCE(SUM(CASE WHEN package_id = p_le_package_id THEN disclosed_amount END), 0),
        COALESCE(SUM(CASE WHEN package_id = p_cd_package_id THEN disclosed_amount END), 0)
    INTO v_ten_pct_le, v_ten_pct_cd
    FROM fee_itemizations
    WHERE loan_id = p_loan_id
    AND tolerance_category = 'ten_percent_tolerance'
    AND NOT is_deleted;

    -- Calculate allowed 10% increase
    v_ten_pct_allowed := v_ten_pct_le * 0.10;

    -- Build result
    v_result := jsonb_build_object(
        'zero_tolerance', jsonb_build_object(
            'le_total', v_zero_tol_le,
            'cd_total', v_zero_tol_cd,
            'variance', v_zero_tol_cd - v_zero_tol_le,
            'compliant', v_zero_tol_cd <= v_zero_tol_le
        ),
        'ten_percent_tolerance', jsonb_build_object(
            'le_total', v_ten_pct_le,
            'cd_total', v_ten_pct_cd,
            'allowed_increase', v_ten_pct_allowed,
            'variance', v_ten_pct_cd - v_ten_pct_le,
            'compliant', (v_ten_pct_cd - v_ten_pct_le) <= v_ten_pct_allowed
        ),
        'overall_compliant', (v_zero_tol_cd <= v_zero_tol_le) AND
                             ((v_ten_pct_cd - v_ten_pct_le) <= v_ten_pct_allowed),
        'total_cure_required', GREATEST(0, v_zero_tol_cd - v_zero_tol_le) +
                               GREATEST(0, (v_ten_pct_cd - v_ten_pct_le) - v_ten_pct_allowed)
    );

    RETURN v_result;
END;
$$ LANGUAGE plpgsql;
```

### Presumed Receipt Date Calculator

```sql
CREATE OR REPLACE FUNCTION calculate_presumed_receipt_date(
    p_delivery_method VARCHAR(30),
    p_delivery_date DATE,
    p_electronic_consent BOOLEAN DEFAULT false
) RETURNS DATE AS $$
BEGIN
    -- Electronic delivery with consent - same day
    IF p_delivery_method IN ('email', 'portal', 'edelivery') AND p_electronic_consent THEN
        RETURN p_delivery_date;
    END IF;

    -- Mail delivery - 3 business days
    IF p_delivery_method IN ('mail', 'certified_mail') THEN
        -- Add 3 business days
        RETURN p_delivery_date + INTERVAL '3 days' +
            (CASE WHEN EXTRACT(DOW FROM p_delivery_date) = 5 THEN INTERVAL '2 days'
                  WHEN EXTRACT(DOW FROM p_delivery_date) = 6 THEN INTERVAL '2 days'
                  ELSE INTERVAL '0 days' END);
    END IF;

    -- Overnight - next business day
    IF p_delivery_method = 'overnight' THEN
        RETURN p_delivery_date + INTERVAL '1 day' +
            (CASE WHEN EXTRACT(DOW FROM p_delivery_date + INTERVAL '1 day') = 0 THEN INTERVAL '1 day'
                  WHEN EXTRACT(DOW FROM p_delivery_date + INTERVAL '1 day') = 6 THEN INTERVAL '2 days'
                  ELSE INTERVAL '0 days' END);
    END IF;

    -- In-person - same day
    IF p_delivery_method = 'in_person' THEN
        RETURN p_delivery_date;
    END IF;

    -- Default - same day
    RETURN p_delivery_date;
END;
$$ LANGUAGE plpgsql;
```

## Data Migration Considerations

### Initial Data Load Requirements

1. **State Disclosures**: Load all 50 state disclosure requirements
2. **Template Library**: Import standard TRID templates (LE, CD)
3. **Fee Codes**: Map standard fee codes to tolerance categories
4. **Merge Field Mappings**: Define MISMO-to-template field mappings

### Data Archival Strategy

```sql
-- Archive disclosures older than retention period
CREATE OR REPLACE FUNCTION archive_old_disclosures(
    p_retention_years INTEGER DEFAULT 7
) RETURNS INTEGER AS $$
DECLARE
    v_cutoff_date DATE;
    v_archived_count INTEGER;
BEGIN
    v_cutoff_date := CURRENT_DATE - (p_retention_years || ' years')::INTERVAL;

    -- Archive to cold storage (implementation depends on storage strategy)
    -- This is a placeholder for the archival logic

    SELECT COUNT(*) INTO v_archived_count
    FROM disclosure_packages
    WHERE created_at < v_cutoff_date
    AND NOT legal_hold
    AND status IN ('acknowledged', 'voided', 'superseded');

    RETURN v_archived_count;
END;
$$ LANGUAGE plpgsql;
```

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-01-15 | System Architect | Initial data model |
| 1.1 | 2024-02-01 | System Architect | Added tolerance tracking |
| 1.2 | 2024-02-15 | System Architect | Added state requirements |
