# Module 06: Document Management System (DMS) - Data Model

## Overview

This document defines the complete data model for the Document Management System module of the Loan Origination System. The DMS module provides document storage, AI-powered classification, OCR data extraction, version control, eSignature integration with DocuSign, stacking order management, and comprehensive document lifecycle management.

---

## Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                           DOCUMENT MANAGEMENT SYSTEM DATA MODEL                          │
└─────────────────────────────────────────────────────────────────────────────────────────┘

┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│   documents      │────▶│ document_versions│     │ document_types   │
│   (master)       │     │                  │     │                  │
└──────────────────┘     └──────────────────┘     └──────────────────┘
         │                        │                        │
         │                        │                        ▼
         │               ┌──────────────────┐     ┌──────────────────┐
         │               │ document_        │     │ document_        │
         │               │ classifications  │     │ categories       │
         │               └──────────────────┘     └──────────────────┘
         │                        │
         ▼                        ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ document_tags    │     │ document_        │     │ stacking_orders  │
│                  │     │ extractions      │     │                  │
└──────────────────┘     └──────────────────┘     └──────────────────┘
         │                        │                        │
         │                        ▼                        ▼
         │               ┌──────────────────┐     ┌──────────────────┐
         │               │ extraction_      │     │ stacking_order_  │
         │               │ field_values     │     │ items            │
         │               └──────────────────┘     └──────────────────┘
         │                                                 │
         ▼                                                 ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ document_tags_   │     │ document_        │     │ loan_stacking_   │
│ assignments      │     │ review_queue     │     │ order            │
└──────────────────┘     └──────────────────┘     └──────────────────┘
                                                           │
                                                           ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ esign_envelopes  │────▶│ esign_recipients │     │ document_        │
│                  │     │                  │     │ requests         │
└──────────────────┘     └──────────────────┘     └──────────────────┘
         │                                                 │
         ▼                                                 ▼
┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│ esign_documents  │     │ esign_events     │     │ document_request_│
│                  │     │                  │     │ items            │
└──────────────────┘     └──────────────────┘     └──────────────────┘
```

---

## Table Definitions

### 1. document_categories

Defines high-level document categories for organization and classification.

```sql
CREATE TABLE document_categories (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES public.tenants(id),

    -- Category Definition
    name                        VARCHAR(100) NOT NULL,
    slug                        VARCHAR(100) NOT NULL,
    description                 TEXT,

    -- Display
    display_order               INTEGER NOT NULL DEFAULT 0,
    icon                        VARCHAR(50),
    color                       VARCHAR(7),

    -- Parent Category (for hierarchical organization)
    parent_category_id          UUID REFERENCES document_categories(id),

    -- Status
    is_active                   BOOLEAN NOT NULL DEFAULT TRUE,

    -- System Flag
    is_system                   BOOLEAN NOT NULL DEFAULT FALSE,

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
    CONSTRAINT document_categories_name_tenant_unique UNIQUE (tenant_id, name),
    CONSTRAINT document_categories_slug_tenant_unique UNIQUE (tenant_id, slug),
    CONSTRAINT document_categories_no_self_parent CHECK (id != parent_category_id)
);

-- Indexes
CREATE INDEX idx_document_categories_tenant_id ON document_categories(tenant_id);
CREATE INDEX idx_document_categories_slug ON document_categories(tenant_id, slug);
CREATE INDEX idx_document_categories_parent ON document_categories(parent_category_id)
    WHERE parent_category_id IS NOT NULL;
CREATE INDEX idx_document_categories_active ON document_categories(tenant_id, is_active)
    WHERE deleted_at IS NULL;

-- Trigger for updated_at
CREATE TRIGGER document_categories_updated_at
    BEFORE UPDATE ON document_categories
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 2. document_types

Defines specific document types with metadata for classification, expiration, and validation.

```sql
CREATE TABLE document_types (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES public.tenants(id),

    -- Category Association
    category_id                 UUID NOT NULL REFERENCES document_categories(id),

    -- Type Definition
    name                        VARCHAR(150) NOT NULL,
    slug                        VARCHAR(150) NOT NULL,
    description                 TEXT,

    -- MISMO Mapping
    mismo_document_type         VARCHAR(100),
    mismo_document_type_other   VARCHAR(100),

    -- Classification
    classification_keywords     TEXT[],
    ai_classification_enabled   BOOLEAN NOT NULL DEFAULT TRUE,
    min_confidence_threshold    DECIMAL(3,2) NOT NULL DEFAULT 0.85,

    -- Document Requirements
    is_required_for_closing     BOOLEAN NOT NULL DEFAULT FALSE,
    required_for_loan_types     TEXT[],
    required_for_loan_purposes  TEXT[],

    -- Expiration Rules
    expires                     BOOLEAN NOT NULL DEFAULT FALSE,
    expiration_days             INTEGER,
    expiration_type             VARCHAR(20) CHECK (expiration_type IN (
                                    'from_document_date',
                                    'from_upload_date',
                                    'from_closing_date',
                                    'custom'
                                )),
    expiration_warning_days     INTEGER DEFAULT 30,

    -- Extraction Configuration
    extraction_enabled          BOOLEAN NOT NULL DEFAULT FALSE,
    extraction_template_id      VARCHAR(100),
    extraction_fields           JSONB DEFAULT '[]'::JSONB,

    -- Validation Rules
    validation_rules            JSONB DEFAULT '{}'::JSONB,
    required_pages_min          INTEGER,
    required_pages_max          INTEGER,

    -- File Constraints
    allowed_mime_types          TEXT[] DEFAULT ARRAY['application/pdf', 'image/jpeg', 'image/png', 'image/tiff'],
    max_file_size_mb            INTEGER DEFAULT 25,

    -- Display
    display_order               INTEGER NOT NULL DEFAULT 0,

    -- Borrower Portal
    borrower_can_upload         BOOLEAN NOT NULL DEFAULT TRUE,
    borrower_display_name       VARCHAR(150),
    borrower_instructions       TEXT,

    -- Status
    is_active                   BOOLEAN NOT NULL DEFAULT TRUE,
    is_system                   BOOLEAN NOT NULL DEFAULT FALSE,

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
    CONSTRAINT document_types_name_category_unique UNIQUE (category_id, name),
    CONSTRAINT document_types_slug_tenant_unique UNIQUE (tenant_id, slug),
    CONSTRAINT document_types_expiration_valid CHECK (
        (expires = FALSE) OR
        (expires = TRUE AND expiration_days IS NOT NULL AND expiration_type IS NOT NULL)
    )
);

-- Indexes
CREATE INDEX idx_document_types_tenant_id ON document_types(tenant_id);
CREATE INDEX idx_document_types_category_id ON document_types(category_id);
CREATE INDEX idx_document_types_slug ON document_types(tenant_id, slug);
CREATE INDEX idx_document_types_mismo ON document_types(mismo_document_type)
    WHERE mismo_document_type IS NOT NULL;
CREATE INDEX idx_document_types_active ON document_types(tenant_id, is_active)
    WHERE deleted_at IS NULL;
CREATE INDEX idx_document_types_keywords ON document_types USING gin(classification_keywords);
CREATE INDEX idx_document_types_extraction ON document_types(extraction_enabled)
    WHERE extraction_enabled = TRUE;

-- Trigger for updated_at
CREATE TRIGGER document_types_updated_at
    BEFORE UPDATE ON document_types
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- Extraction Fields JSONB Schema:
-- [
--   {
--     "fieldName": "employer_name",
--     "fieldType": "string",
--     "required": true,
--     "validation": {"maxLength": 100}
--   },
--   {
--     "fieldName": "gross_pay",
--     "fieldType": "currency",
--     "required": true,
--     "validation": {"min": 0}
--   }
-- ]

-- Validation Rules JSONB Schema:
-- {
--   "requireSignature": true,
--   "requireDate": true,
--   "dateNotOlderThan": 30,
--   "customValidations": [
--     {"type": "contains_text", "value": "W-2"}
--   ]
-- }
```

### 3. documents

Master document record storing metadata and current state of each document.

```sql
CREATE TABLE documents (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES public.tenants(id),

    -- Loan Association (optional - some documents may be templates or not loan-specific)
    loan_id                     UUID REFERENCES loans(id),

    -- Borrower Association (optional)
    borrower_id                 UUID REFERENCES borrowers(id),

    -- Document Type
    document_type_id            UUID REFERENCES document_types(id),

    -- Document Identity
    document_number             VARCHAR(50) NOT NULL,
    file_name                   VARCHAR(255) NOT NULL,
    original_file_name          VARCHAR(255) NOT NULL,

    -- Document Title/Description
    title                       VARCHAR(255),
    description                 TEXT,

    -- Current Version Reference
    current_version_id          UUID,  -- Set after first version created
    current_version_number      INTEGER NOT NULL DEFAULT 1,

    -- Classification Status
    classification_status       VARCHAR(20) NOT NULL DEFAULT 'pending'
                                    CHECK (classification_status IN (
                                        'pending',
                                        'processing',
                                        'classified',
                                        'manual_review',
                                        'failed',
                                        'unclassified'
                                    )),
    classification_confidence   DECIMAL(3,2),
    classified_at               TIMESTAMPTZ,
    classified_by               UUID REFERENCES users(id),
    classification_method       VARCHAR(20) CHECK (classification_method IN (
                                    'ai_auto',
                                    'ai_confirmed',
                                    'manual',
                                    'upload_specified'
                                )),

    -- Extraction Status
    extraction_status           VARCHAR(20) NOT NULL DEFAULT 'pending'
                                    CHECK (extraction_status IN (
                                        'pending',
                                        'processing',
                                        'completed',
                                        'partial',
                                        'failed',
                                        'not_applicable'
                                    )),
    extracted_at                TIMESTAMPTZ,

    -- Document Dates
    document_date               DATE,
    effective_date              DATE,
    expiration_date             DATE,

    -- File Information
    file_size_bytes             BIGINT NOT NULL,
    mime_type                   VARCHAR(100) NOT NULL,
    page_count                  INTEGER,

    -- S3 Storage
    s3_bucket                   VARCHAR(100) NOT NULL,
    s3_key                      VARCHAR(500) NOT NULL,
    s3_version_id               VARCHAR(100),
    s3_etag                     VARCHAR(100),

    -- Virus Scan
    virus_scan_status           VARCHAR(20) NOT NULL DEFAULT 'pending'
                                    CHECK (virus_scan_status IN (
                                        'pending',
                                        'scanning',
                                        'clean',
                                        'infected',
                                        'error'
                                    )),
    virus_scan_at               TIMESTAMPTZ,
    virus_scan_result           TEXT,

    -- Document Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'active'
                                    CHECK (status IN (
                                        'uploading',
                                        'processing',
                                        'active',
                                        'archived',
                                        'superseded',
                                        'deleted',
                                        'quarantined'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Review Status
    review_status               VARCHAR(20) DEFAULT 'not_reviewed'
                                    CHECK (review_status IN (
                                        'not_reviewed',
                                        'pending_review',
                                        'approved',
                                        'rejected',
                                        'needs_reupload'
                                    )),
    reviewed_at                 TIMESTAMPTZ,
    reviewed_by                 UUID REFERENCES users(id),
    review_notes                TEXT,

    -- eSignature Association
    esign_envelope_id           UUID REFERENCES esign_envelopes(id),
    esign_status                VARCHAR(20),

    -- Document Request Association
    document_request_id         UUID REFERENCES document_requests(id),
    document_request_item_id    UUID REFERENCES document_request_items(id),

    -- Source Information
    source                      VARCHAR(30) NOT NULL DEFAULT 'upload'
                                    CHECK (source IN (
                                        'upload',
                                        'email',
                                        'borrower_portal',
                                        'integration',
                                        'esign',
                                        'generated',
                                        'migration'
                                    )),
    source_details              JSONB DEFAULT '{}'::JSONB,
    uploaded_by_type            VARCHAR(20) CHECK (uploaded_by_type IN (
                                    'user',
                                    'borrower',
                                    'system',
                                    'api'
                                )),

    -- Stacking Order
    stacking_position           INTEGER,

    -- Retention
    retention_until             TIMESTAMPTZ,
    retention_policy            VARCHAR(50),

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID REFERENCES users(id),
    deletion_reason             TEXT,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT documents_number_tenant_unique UNIQUE (tenant_id, document_number)
);

-- Indexes
CREATE INDEX idx_documents_tenant_id ON documents(tenant_id);
CREATE INDEX idx_documents_loan_id ON documents(loan_id) WHERE loan_id IS NOT NULL;
CREATE INDEX idx_documents_borrower_id ON documents(borrower_id) WHERE borrower_id IS NOT NULL;
CREATE INDEX idx_documents_type_id ON documents(document_type_id) WHERE document_type_id IS NOT NULL;
CREATE INDEX idx_documents_number ON documents(tenant_id, document_number);
CREATE INDEX idx_documents_status ON documents(status) WHERE deleted_at IS NULL;
CREATE INDEX idx_documents_classification ON documents(classification_status) WHERE deleted_at IS NULL;
CREATE INDEX idx_documents_extraction ON documents(extraction_status) WHERE deleted_at IS NULL;
CREATE INDEX idx_documents_review ON documents(review_status) WHERE deleted_at IS NULL;
CREATE INDEX idx_documents_virus_scan ON documents(virus_scan_status) WHERE virus_scan_status = 'pending';
CREATE INDEX idx_documents_expiration ON documents(expiration_date) WHERE expiration_date IS NOT NULL;
CREATE INDEX idx_documents_created_at ON documents(created_at DESC);
CREATE INDEX idx_documents_s3_key ON documents(s3_bucket, s3_key);
CREATE INDEX idx_documents_esign_envelope ON documents(esign_envelope_id) WHERE esign_envelope_id IS NOT NULL;
CREATE INDEX idx_documents_request ON documents(document_request_id) WHERE document_request_id IS NOT NULL;
CREATE INDEX idx_documents_loan_type ON documents(loan_id, document_type_id) WHERE loan_id IS NOT NULL;

-- Full text search index
CREATE INDEX idx_documents_search ON documents USING gin(
    to_tsvector('english', coalesce(title, '') || ' ' || coalesce(original_file_name, '') || ' ' || coalesce(description, ''))
);

-- Trigger for updated_at
CREATE TRIGGER documents_updated_at
    BEFORE UPDATE ON documents
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- Trigger for version increment
CREATE TRIGGER documents_version_increment
    BEFORE UPDATE ON documents
    FOR EACH ROW
    EXECUTE FUNCTION increment_version_column();

-- Source Details JSONB Schema:
-- {
--   "email": {
--     "from": "borrower@email.com",
--     "subject": "Documents for loan",
--     "received_at": "2025-01-15T10:00:00Z"
--   },
--   "integration": {
--     "system": "credit_bureau",
--     "reference_id": "12345"
--   },
--   "api": {
--     "api_key_id": "uuid",
--     "client_ip": "192.168.1.1"
--   }
-- }
```

### 4. document_versions

Tracks all versions of a document for complete version history.

```sql
CREATE TABLE document_versions (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Document Association
    document_id                 UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,

    -- Version Information
    version_number              INTEGER NOT NULL,
    version_label               VARCHAR(50),

    -- File Information
    file_name                   VARCHAR(255) NOT NULL,
    file_size_bytes             BIGINT NOT NULL,
    mime_type                   VARCHAR(100) NOT NULL,
    page_count                  INTEGER,

    -- File Hash (for duplicate detection and integrity)
    file_hash_sha256            VARCHAR(64) NOT NULL,
    file_hash_md5               VARCHAR(32),

    -- S3 Storage
    s3_bucket                   VARCHAR(100) NOT NULL,
    s3_key                      VARCHAR(500) NOT NULL,
    s3_version_id               VARCHAR(100),
    s3_etag                     VARCHAR(100),
    storage_class               VARCHAR(30) DEFAULT 'STANDARD',

    -- Version Metadata
    change_summary              TEXT,
    change_type                 VARCHAR(20) CHECK (change_type IN (
                                    'initial',
                                    'replacement',
                                    'annotation',
                                    'correction',
                                    'signed',
                                    'redacted'
                                )),

    -- Previous Version Reference
    previous_version_id         UUID REFERENCES document_versions(id),

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'active'
                                    CHECK (status IN (
                                        'active',
                                        'archived',
                                        'deleted'
                                    )),

    -- Virus Scan
    virus_scan_status           VARCHAR(20) NOT NULL DEFAULT 'pending'
                                    CHECK (virus_scan_status IN (
                                        'pending',
                                        'scanning',
                                        'clean',
                                        'infected',
                                        'error'
                                    )),
    virus_scan_at               TIMESTAMPTZ,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),

    -- Constraints
    CONSTRAINT document_versions_number_unique UNIQUE (document_id, version_number)
);

-- Indexes
CREATE INDEX idx_document_versions_document_id ON document_versions(document_id);
CREATE INDEX idx_document_versions_number ON document_versions(document_id, version_number DESC);
CREATE INDEX idx_document_versions_hash ON document_versions(file_hash_sha256);
CREATE INDEX idx_document_versions_s3_key ON document_versions(s3_bucket, s3_key);
CREATE INDEX idx_document_versions_created_at ON document_versions(created_at DESC);
CREATE INDEX idx_document_versions_virus_scan ON document_versions(virus_scan_status)
    WHERE virus_scan_status = 'pending';
```

### 5. document_classifications

Stores AI classification results and history.

```sql
CREATE TABLE document_classifications (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Document Association
    document_id                 UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    document_version_id         UUID REFERENCES document_versions(id),

    -- Classification Result
    predicted_type_id           UUID REFERENCES document_types(id),
    predicted_type_name         VARCHAR(150),
    confidence_score            DECIMAL(5,4) NOT NULL,

    -- Alternative Classifications
    alternative_classifications JSONB DEFAULT '[]'::JSONB,

    -- Classification Details
    classification_model        VARCHAR(50) NOT NULL,
    model_version               VARCHAR(20) NOT NULL,
    processing_time_ms          INTEGER,

    -- Features Used
    features_extracted          JSONB DEFAULT '{}'::JSONB,
    keywords_matched            TEXT[],

    -- Human Review
    human_review_required       BOOLEAN NOT NULL DEFAULT FALSE,
    human_confirmed             BOOLEAN,
    confirmed_type_id           UUID REFERENCES document_types(id),
    confirmed_by                UUID REFERENCES users(id),
    confirmed_at                TIMESTAMPTZ,
    confirmation_notes          TEXT,

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'active'
                                    CHECK (status IN (
                                        'active',
                                        'superseded',
                                        'rejected'
                                    )),

    -- Error Handling
    error_code                  VARCHAR(50),
    error_message               TEXT,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT document_classifications_confidence_range CHECK (
        confidence_score >= 0 AND confidence_score <= 1
    )
);

-- Indexes
CREATE INDEX idx_document_classifications_document_id ON document_classifications(document_id);
CREATE INDEX idx_document_classifications_version_id ON document_classifications(document_version_id)
    WHERE document_version_id IS NOT NULL;
CREATE INDEX idx_document_classifications_predicted_type ON document_classifications(predicted_type_id);
CREATE INDEX idx_document_classifications_confidence ON document_classifications(confidence_score DESC);
CREATE INDEX idx_document_classifications_review ON document_classifications(human_review_required)
    WHERE human_review_required = TRUE AND human_confirmed IS NULL;
CREATE INDEX idx_document_classifications_model ON document_classifications(classification_model, model_version);
CREATE INDEX idx_document_classifications_created_at ON document_classifications(created_at DESC);

-- Alternative Classifications JSONB Schema:
-- [
--   {
--     "typeId": "uuid",
--     "typeName": "W-2 Form",
--     "confidence": 0.75
--   },
--   {
--     "typeId": "uuid",
--     "typeName": "Pay Stub",
--     "confidence": 0.15
--   }
-- ]

-- Features Extracted JSONB Schema:
-- {
--   "textFeatures": {
--     "keywordsFound": ["W-2", "Wage", "Tax Statement"],
--     "formFieldsDetected": ["employer_name", "ein", "wages"]
--   },
--   "visualFeatures": {
--     "hasLogo": true,
--     "hasTable": true,
--     "layoutType": "form"
--   }
-- }
```

### 6. document_extractions

Stores OCR extraction job results.

```sql
CREATE TABLE document_extractions (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Document Association
    document_id                 UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    document_version_id         UUID REFERENCES document_versions(id),

    -- Extraction Template
    extraction_template_id      VARCHAR(100),
    template_version            VARCHAR(20),

    -- Processing Details
    ocr_engine                  VARCHAR(50) NOT NULL,
    ocr_engine_version          VARCHAR(20),
    processing_time_ms          INTEGER,

    -- Overall Results
    extraction_status           VARCHAR(20) NOT NULL DEFAULT 'processing'
                                    CHECK (extraction_status IN (
                                        'processing',
                                        'completed',
                                        'partial',
                                        'failed'
                                    )),
    overall_confidence          DECIMAL(5,4),
    fields_extracted            INTEGER DEFAULT 0,
    fields_validated            INTEGER DEFAULT 0,
    fields_failed               INTEGER DEFAULT 0,

    -- Raw OCR Output
    raw_text                    TEXT,
    raw_ocr_result              JSONB,

    -- Structured Output
    extracted_data              JSONB NOT NULL DEFAULT '{}'::JSONB,

    -- Human Review
    requires_review             BOOLEAN NOT NULL DEFAULT FALSE,
    reviewed                    BOOLEAN NOT NULL DEFAULT FALSE,
    reviewed_by                 UUID REFERENCES users(id),
    reviewed_at                 TIMESTAMPTZ,
    review_corrections          JSONB,

    -- Error Handling
    error_code                  VARCHAR(50),
    error_message               TEXT,
    error_details               JSONB,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT document_extractions_confidence_range CHECK (
        overall_confidence IS NULL OR (overall_confidence >= 0 AND overall_confidence <= 1)
    )
);

-- Indexes
CREATE INDEX idx_document_extractions_document_id ON document_extractions(document_id);
CREATE INDEX idx_document_extractions_version_id ON document_extractions(document_version_id)
    WHERE document_version_id IS NOT NULL;
CREATE INDEX idx_document_extractions_status ON document_extractions(extraction_status);
CREATE INDEX idx_document_extractions_review ON document_extractions(requires_review)
    WHERE requires_review = TRUE AND reviewed = FALSE;
CREATE INDEX idx_document_extractions_template ON document_extractions(extraction_template_id);
CREATE INDEX idx_document_extractions_created_at ON document_extractions(created_at DESC);
CREATE INDEX idx_document_extractions_data ON document_extractions USING gin(extracted_data);

-- Trigger for updated_at
CREATE TRIGGER document_extractions_updated_at
    BEFORE UPDATE ON document_extractions
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- Extracted Data JSONB Schema (example for paystub):
-- {
--   "employer": {
--     "value": "ABC Corporation",
--     "confidence": 0.95,
--     "boundingBox": {"x": 100, "y": 50, "width": 200, "height": 20},
--     "page": 1
--   },
--   "employeeName": {
--     "value": "John Smith",
--     "confidence": 0.98,
--     "boundingBox": {"x": 100, "y": 100, "width": 150, "height": 20},
--     "page": 1
--   },
--   "payPeriodStart": {
--     "value": "2025-01-01",
--     "confidence": 0.92,
--     "boundingBox": {...},
--     "page": 1
--   },
--   "grossPay": {
--     "value": 4250.00,
--     "confidence": 0.97,
--     "boundingBox": {...},
--     "page": 1
--   },
--   "ytdGross": {
--     "value": 4250.00,
--     "confidence": 0.94,
--     "boundingBox": {...},
--     "page": 1
--   }
-- }
```

### 7. extraction_field_values

Individual extracted field values with validation status.

```sql
CREATE TABLE extraction_field_values (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Extraction Association
    extraction_id               UUID NOT NULL REFERENCES document_extractions(id) ON DELETE CASCADE,

    -- Field Identity
    field_name                  VARCHAR(100) NOT NULL,
    field_type                  VARCHAR(30) NOT NULL CHECK (field_type IN (
                                    'string',
                                    'number',
                                    'currency',
                                    'date',
                                    'boolean',
                                    'phone',
                                    'email',
                                    'ssn',
                                    'ein',
                                    'address',
                                    'percentage'
                                )),

    -- Extracted Value
    raw_value                   TEXT,
    normalized_value            TEXT,
    typed_value                 JSONB,

    -- Confidence
    confidence_score            DECIMAL(5,4) NOT NULL,

    -- Location in Document
    page_number                 INTEGER,
    bounding_box                JSONB,

    -- Validation
    validation_status           VARCHAR(20) NOT NULL DEFAULT 'pending'
                                    CHECK (validation_status IN (
                                        'pending',
                                        'valid',
                                        'invalid',
                                        'corrected',
                                        'skipped'
                                    )),
    validation_errors           TEXT[],

    -- Human Correction
    was_corrected               BOOLEAN NOT NULL DEFAULT FALSE,
    original_value              TEXT,
    corrected_by                UUID REFERENCES users(id),
    corrected_at                TIMESTAMPTZ,
    correction_reason           TEXT,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT extraction_field_values_unique UNIQUE (extraction_id, field_name),
    CONSTRAINT extraction_field_values_confidence_range CHECK (
        confidence_score >= 0 AND confidence_score <= 1
    )
);

-- Indexes
CREATE INDEX idx_extraction_field_values_extraction_id ON extraction_field_values(extraction_id);
CREATE INDEX idx_extraction_field_values_field_name ON extraction_field_values(field_name);
CREATE INDEX idx_extraction_field_values_confidence ON extraction_field_values(confidence_score);
CREATE INDEX idx_extraction_field_values_validation ON extraction_field_values(validation_status);
CREATE INDEX idx_extraction_field_values_corrected ON extraction_field_values(was_corrected)
    WHERE was_corrected = TRUE;

-- Trigger for updated_at
CREATE TRIGGER extraction_field_values_updated_at
    BEFORE UPDATE ON extraction_field_values
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 8. document_tags

Tag definitions for flexible document organization.

```sql
CREATE TABLE document_tags (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES public.tenants(id),

    -- Tag Definition
    name                        VARCHAR(50) NOT NULL,
    slug                        VARCHAR(50) NOT NULL,
    description                 TEXT,

    -- Display
    color                       VARCHAR(7) DEFAULT '#6B7280',
    icon                        VARCHAR(50),

    -- Tag Type
    tag_type                    VARCHAR(20) NOT NULL DEFAULT 'user'
                                    CHECK (tag_type IN ('system', 'user', 'auto')),

    -- Status
    is_active                   BOOLEAN NOT NULL DEFAULT TRUE,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),

    -- Constraints
    CONSTRAINT document_tags_name_tenant_unique UNIQUE (tenant_id, name),
    CONSTRAINT document_tags_slug_tenant_unique UNIQUE (tenant_id, slug)
);

-- Indexes
CREATE INDEX idx_document_tags_tenant_id ON document_tags(tenant_id);
CREATE INDEX idx_document_tags_slug ON document_tags(tenant_id, slug);
CREATE INDEX idx_document_tags_type ON document_tags(tag_type);
CREATE INDEX idx_document_tags_active ON document_tags(is_active) WHERE is_active = TRUE;

-- Trigger for updated_at
CREATE TRIGGER document_tags_updated_at
    BEFORE UPDATE ON document_tags
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 9. document_tag_assignments

Junction table linking documents to tags.

```sql
CREATE TABLE document_tag_assignments (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    document_id                 UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    tag_id                      UUID NOT NULL REFERENCES document_tags(id) ON DELETE CASCADE,

    -- Assignment Details
    assigned_by_type            VARCHAR(20) NOT NULL CHECK (assigned_by_type IN (
                                    'user',
                                    'system',
                                    'ai'
                                )),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),

    -- Constraints
    CONSTRAINT document_tag_assignments_unique UNIQUE (document_id, tag_id)
);

-- Indexes
CREATE INDEX idx_document_tag_assignments_document_id ON document_tag_assignments(document_id);
CREATE INDEX idx_document_tag_assignments_tag_id ON document_tag_assignments(tag_id);
```

### 10. stacking_orders

Defines stacking order templates for different investors/programs.

```sql
CREATE TABLE stacking_orders (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES public.tenants(id),

    -- Stacking Order Definition
    name                        VARCHAR(150) NOT NULL,
    code                        VARCHAR(50) NOT NULL,
    description                 TEXT,

    -- Applicability
    investor_id                 UUID REFERENCES investors(id),
    investor_name               VARCHAR(150),
    product_types               TEXT[],
    loan_purposes               TEXT[],

    -- Effective Dates
    effective_from              DATE NOT NULL DEFAULT CURRENT_DATE,
    effective_until             DATE,

    -- Status
    is_active                   BOOLEAN NOT NULL DEFAULT TRUE,
    is_default                  BOOLEAN NOT NULL DEFAULT FALSE,

    -- Version Control
    template_version            INTEGER NOT NULL DEFAULT 1,
    previous_version_id         UUID REFERENCES stacking_orders(id),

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
    CONSTRAINT stacking_orders_code_tenant_unique UNIQUE (tenant_id, code),
    CONSTRAINT stacking_orders_single_default UNIQUE (tenant_id, is_default)
        WHERE is_default = TRUE AND deleted_at IS NULL
);

-- Indexes
CREATE INDEX idx_stacking_orders_tenant_id ON stacking_orders(tenant_id);
CREATE INDEX idx_stacking_orders_code ON stacking_orders(tenant_id, code);
CREATE INDEX idx_stacking_orders_investor ON stacking_orders(investor_id) WHERE investor_id IS NOT NULL;
CREATE INDEX idx_stacking_orders_active ON stacking_orders(tenant_id, is_active) WHERE deleted_at IS NULL;
CREATE INDEX idx_stacking_orders_effective ON stacking_orders(effective_from, effective_until);

-- Trigger for updated_at
CREATE TRIGGER stacking_orders_updated_at
    BEFORE UPDATE ON stacking_orders
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 11. stacking_order_items

Individual items within a stacking order template.

```sql
CREATE TABLE stacking_order_items (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Stacking Order Association
    stacking_order_id           UUID NOT NULL REFERENCES stacking_orders(id) ON DELETE CASCADE,

    -- Document Type Reference
    document_type_id            UUID REFERENCES document_types(id),
    document_category_id        UUID REFERENCES document_categories(id),

    -- Item Definition
    item_name                   VARCHAR(150) NOT NULL,
    item_description            TEXT,

    -- Position
    section                     VARCHAR(50),
    position                    INTEGER NOT NULL,

    -- Requirements
    is_required                 BOOLEAN NOT NULL DEFAULT FALSE,
    required_condition          VARCHAR(20) CHECK (required_condition IN (
                                    'always',
                                    'if_applicable',
                                    'conditional'
                                )),
    condition_rules             JSONB,

    -- Multiplicity
    allow_multiple              BOOLEAN NOT NULL DEFAULT TRUE,
    min_count                   INTEGER DEFAULT 1,
    max_count                   INTEGER,

    -- Notes
    notes                       TEXT,

    -- Status
    is_active                   BOOLEAN NOT NULL DEFAULT TRUE,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),

    -- Constraints
    CONSTRAINT stacking_order_items_position_unique UNIQUE (stacking_order_id, section, position)
);

-- Indexes
CREATE INDEX idx_stacking_order_items_order_id ON stacking_order_items(stacking_order_id);
CREATE INDEX idx_stacking_order_items_document_type ON stacking_order_items(document_type_id)
    WHERE document_type_id IS NOT NULL;
CREATE INDEX idx_stacking_order_items_category ON stacking_order_items(document_category_id)
    WHERE document_category_id IS NOT NULL;
CREATE INDEX idx_stacking_order_items_position ON stacking_order_items(stacking_order_id, position);

-- Trigger for updated_at
CREATE TRIGGER stacking_order_items_updated_at
    BEFORE UPDATE ON stacking_order_items
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- Condition Rules JSONB Schema:
-- {
--   "loanType": ["FHA", "VA"],
--   "ltv": {"operator": "gt", "value": 80},
--   "subordinateFinancing": true,
--   "customField": {"fieldPath": "loan.hasHOA", "value": true}
-- }
```

### 12. loan_stacking_order

Loan-specific stacking order with actual documents mapped.

```sql
CREATE TABLE loan_stacking_order (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id) ON DELETE CASCADE,

    -- Stacking Order Template
    stacking_order_id           UUID NOT NULL REFERENCES stacking_orders(id),
    stacking_order_item_id      UUID REFERENCES stacking_order_items(id),

    -- Document Association (nullable until document uploaded)
    document_id                 UUID REFERENCES documents(id),

    -- Position Override
    position_override           INTEGER,
    final_position              INTEGER NOT NULL,
    section                     VARCHAR(50),

    -- Item Details
    item_name                   VARCHAR(150) NOT NULL,

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'required'
                                    CHECK (status IN (
                                        'required',
                                        'optional',
                                        'received',
                                        'approved',
                                        'waived',
                                        'not_applicable'
                                    )),
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Review
    reviewed_at                 TIMESTAMPTZ,
    reviewed_by                 UUID REFERENCES users(id),

    -- Notes
    notes                       TEXT,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id),

    -- Constraints
    CONSTRAINT loan_stacking_order_position_unique UNIQUE (loan_id, section, final_position)
);

-- Indexes
CREATE INDEX idx_loan_stacking_order_loan_id ON loan_stacking_order(loan_id);
CREATE INDEX idx_loan_stacking_order_template ON loan_stacking_order(stacking_order_id);
CREATE INDEX idx_loan_stacking_order_document ON loan_stacking_order(document_id)
    WHERE document_id IS NOT NULL;
CREATE INDEX idx_loan_stacking_order_status ON loan_stacking_order(loan_id, status);
CREATE INDEX idx_loan_stacking_order_position ON loan_stacking_order(loan_id, final_position);

-- Trigger for updated_at
CREATE TRIGGER loan_stacking_order_updated_at
    BEFORE UPDATE ON loan_stacking_order
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 13. esign_envelopes

DocuSign envelope records.

```sql
CREATE TABLE esign_envelopes (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES public.tenants(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- DocuSign Integration
    docusign_envelope_id        VARCHAR(100) NOT NULL,
    docusign_account_id         VARCHAR(100) NOT NULL,

    -- Envelope Details
    envelope_name               VARCHAR(255) NOT NULL,
    envelope_description        TEXT,
    email_subject               VARCHAR(200),
    email_body                  TEXT,

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'created'
                                    CHECK (status IN (
                                        'created',
                                        'sent',
                                        'delivered',
                                        'signed',
                                        'completed',
                                        'declined',
                                        'voided',
                                        'expired',
                                        'template'
                                    )),
    status_changed_at           TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    status_reason               TEXT,

    -- Signing Order
    signing_order_type          VARCHAR(20) NOT NULL DEFAULT 'parallel'
                                    CHECK (signing_order_type IN ('parallel', 'sequential')),

    -- Timestamps
    sent_at                     TIMESTAMPTZ,
    delivered_at                TIMESTAMPTZ,
    signed_at                   TIMESTAMPTZ,
    completed_at                TIMESTAMPTZ,
    declined_at                 TIMESTAMPTZ,
    voided_at                   TIMESTAMPTZ,
    expired_at                  TIMESTAMPTZ,

    -- Expiration
    expiration_date             TIMESTAMPTZ,
    reminder_enabled            BOOLEAN NOT NULL DEFAULT TRUE,
    reminder_frequency_days     INTEGER DEFAULT 3,
    reminder_count              INTEGER DEFAULT 0,
    last_reminder_sent_at       TIMESTAMPTZ,

    -- Void Details
    void_reason                 TEXT,
    voided_by                   UUID REFERENCES users(id),

    -- Error Handling
    last_error                  TEXT,
    error_count                 INTEGER DEFAULT 0,

    -- Webhook Data
    last_webhook_event          VARCHAR(50),
    last_webhook_at             TIMESTAMPTZ,

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::JSONB,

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
    CONSTRAINT esign_envelopes_docusign_unique UNIQUE (docusign_account_id, docusign_envelope_id)
);

-- Indexes
CREATE INDEX idx_esign_envelopes_tenant_id ON esign_envelopes(tenant_id);
CREATE INDEX idx_esign_envelopes_loan_id ON esign_envelopes(loan_id);
CREATE INDEX idx_esign_envelopes_docusign_id ON esign_envelopes(docusign_envelope_id);
CREATE INDEX idx_esign_envelopes_status ON esign_envelopes(status);
CREATE INDEX idx_esign_envelopes_expiration ON esign_envelopes(expiration_date)
    WHERE expiration_date IS NOT NULL AND status NOT IN ('completed', 'voided', 'declined');
CREATE INDEX idx_esign_envelopes_created_at ON esign_envelopes(created_at DESC);

-- Trigger for updated_at
CREATE TRIGGER esign_envelopes_updated_at
    BEFORE UPDATE ON esign_envelopes
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 14. esign_recipients

Recipients (signers, CC, etc.) for DocuSign envelopes.

```sql
CREATE TABLE esign_recipients (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Envelope Association
    envelope_id                 UUID NOT NULL REFERENCES esign_envelopes(id) ON DELETE CASCADE,

    -- Borrower Association (optional)
    borrower_id                 UUID REFERENCES borrowers(id),

    -- DocuSign Recipient ID
    docusign_recipient_id       VARCHAR(100),

    -- Recipient Type
    recipient_type              VARCHAR(30) NOT NULL CHECK (recipient_type IN (
                                    'signer',
                                    'carbon_copy',
                                    'certified_delivery',
                                    'in_person_signer',
                                    'notary',
                                    'witness'
                                )),

    -- Recipient Identity
    email                       VARCHAR(255) NOT NULL,
    name                        VARCHAR(150) NOT NULL,
    role_name                   VARCHAR(100),

    -- Signing Order (for sequential signing)
    routing_order               INTEGER NOT NULL DEFAULT 1,

    -- Status
    status                      VARCHAR(30) NOT NULL DEFAULT 'created'
                                    CHECK (status IN (
                                        'created',
                                        'sent',
                                        'delivered',
                                        'signed',
                                        'completed',
                                        'declined',
                                        'auto_responded',
                                        'fax_pending'
                                    )),
    status_changed_at           TIMESTAMPTZ,

    -- Timestamps
    sent_at                     TIMESTAMPTZ,
    delivered_at                TIMESTAMPTZ,
    signed_at                   TIMESTAMPTZ,
    declined_at                 TIMESTAMPTZ,

    -- Decline Details
    decline_reason              TEXT,

    -- Authentication
    authentication_method       VARCHAR(30) CHECK (authentication_method IN (
                                    'none',
                                    'phone',
                                    'sms',
                                    'access_code',
                                    'id_verification',
                                    'knowledge_based'
                                )),
    access_code                 VARCHAR(50),
    phone_number                VARCHAR(20),

    -- Client User ID (for embedded signing)
    client_user_id              VARCHAR(100),

    -- IP and Location (captured on sign)
    signed_ip_address           INET,
    signed_location             VARCHAR(255),

    -- Error Handling
    delivery_error              TEXT,
    error_count                 INTEGER DEFAULT 0,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_esign_recipients_envelope_id ON esign_recipients(envelope_id);
CREATE INDEX idx_esign_recipients_borrower_id ON esign_recipients(borrower_id)
    WHERE borrower_id IS NOT NULL;
CREATE INDEX idx_esign_recipients_email ON esign_recipients(email);
CREATE INDEX idx_esign_recipients_status ON esign_recipients(status);
CREATE INDEX idx_esign_recipients_docusign_id ON esign_recipients(docusign_recipient_id)
    WHERE docusign_recipient_id IS NOT NULL;
CREATE INDEX idx_esign_recipients_routing_order ON esign_recipients(envelope_id, routing_order);

-- Trigger for updated_at
CREATE TRIGGER esign_recipients_updated_at
    BEFORE UPDATE ON esign_recipients
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 15. esign_documents

Documents within a DocuSign envelope.

```sql
CREATE TABLE esign_documents (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Envelope Association
    envelope_id                 UUID NOT NULL REFERENCES esign_envelopes(id) ON DELETE CASCADE,

    -- Source Document
    source_document_id          UUID REFERENCES documents(id),

    -- DocuSign Document ID
    docusign_document_id        VARCHAR(100),

    -- Document Details
    document_name               VARCHAR(255) NOT NULL,
    file_extension              VARCHAR(10) NOT NULL,
    document_order              INTEGER NOT NULL DEFAULT 1,

    -- File Information
    page_count                  INTEGER,
    file_size_bytes             BIGINT,

    -- Document Type
    document_type               VARCHAR(30) NOT NULL DEFAULT 'document'
                                    CHECK (document_type IN (
                                        'document',
                                        'summary',
                                        'certificate'
                                    )),

    -- Signed Document (after completion)
    signed_document_id          UUID REFERENCES documents(id),
    signed_s3_bucket            VARCHAR(100),
    signed_s3_key               VARCHAR(500),

    -- Certificate of Completion
    certificate_s3_bucket       VARCHAR(100),
    certificate_s3_key          VARCHAR(500),

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'pending'
                                    CHECK (status IN (
                                        'pending',
                                        'sent',
                                        'signed',
                                        'completed'
                                    )),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_esign_documents_envelope_id ON esign_documents(envelope_id);
CREATE INDEX idx_esign_documents_source_document ON esign_documents(source_document_id)
    WHERE source_document_id IS NOT NULL;
CREATE INDEX idx_esign_documents_docusign_id ON esign_documents(docusign_document_id)
    WHERE docusign_document_id IS NOT NULL;
CREATE INDEX idx_esign_documents_signed_document ON esign_documents(signed_document_id)
    WHERE signed_document_id IS NOT NULL;
CREATE INDEX idx_esign_documents_order ON esign_documents(envelope_id, document_order);

-- Trigger for updated_at
CREATE TRIGGER esign_documents_updated_at
    BEFORE UPDATE ON esign_documents
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 16. esign_events

Event log for eSignature activities (webhook events).

```sql
CREATE TABLE esign_events (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Envelope Association
    envelope_id                 UUID NOT NULL REFERENCES esign_envelopes(id) ON DELETE CASCADE,

    -- Recipient Association (if applicable)
    recipient_id                UUID REFERENCES esign_recipients(id),

    -- Event Details
    event_type                  VARCHAR(50) NOT NULL,
    event_timestamp             TIMESTAMPTZ NOT NULL,

    -- DocuSign Event Data
    docusign_event_id           VARCHAR(100),
    raw_event_data              JSONB NOT NULL,

    -- Processing
    processed                   BOOLEAN NOT NULL DEFAULT FALSE,
    processed_at                TIMESTAMPTZ,
    processing_error            TEXT,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_esign_events_envelope_id ON esign_events(envelope_id);
CREATE INDEX idx_esign_events_recipient_id ON esign_events(recipient_id)
    WHERE recipient_id IS NOT NULL;
CREATE INDEX idx_esign_events_type ON esign_events(event_type);
CREATE INDEX idx_esign_events_timestamp ON esign_events(event_timestamp DESC);
CREATE INDEX idx_esign_events_processed ON esign_events(processed) WHERE processed = FALSE;
CREATE INDEX idx_esign_events_docusign_id ON esign_events(docusign_event_id)
    WHERE docusign_event_id IS NOT NULL;
```

### 17. document_requests

Requests for documents sent to borrowers.

```sql
CREATE TABLE document_requests (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES public.tenants(id),

    -- Loan Association
    loan_id                     UUID NOT NULL REFERENCES loans(id),

    -- Borrower Association
    borrower_id                 UUID NOT NULL REFERENCES borrowers(id),

    -- Request Identity
    request_number              VARCHAR(50) NOT NULL,

    -- Request Details
    title                       VARCHAR(255) NOT NULL,
    message                     TEXT,

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'draft'
                                    CHECK (status IN (
                                        'draft',
                                        'sent',
                                        'partially_received',
                                        'completed',
                                        'expired',
                                        'cancelled'
                                    )),
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Request Dates
    sent_at                     TIMESTAMPTZ,
    due_date                    DATE,
    completed_at                TIMESTAMPTZ,
    expired_at                  TIMESTAMPTZ,
    cancelled_at                TIMESTAMPTZ,

    -- Delivery Method
    delivery_method             VARCHAR(20) NOT NULL DEFAULT 'email'
                                    CHECK (delivery_method IN (
                                        'email',
                                        'portal',
                                        'sms',
                                        'both'
                                    )),
    delivery_email              VARCHAR(255),
    delivery_phone              VARCHAR(20),

    -- Portal Access
    portal_link                 VARCHAR(500),
    portal_access_code          VARCHAR(50),
    portal_access_expires_at    TIMESTAMPTZ,

    -- Reminders
    reminder_enabled            BOOLEAN NOT NULL DEFAULT TRUE,
    reminder_frequency_days     INTEGER DEFAULT 3,
    reminder_count              INTEGER DEFAULT 0,
    max_reminders               INTEGER DEFAULT 5,
    last_reminder_sent_at       TIMESTAMPTZ,
    next_reminder_at            TIMESTAMPTZ,

    -- Priority
    priority                    VARCHAR(10) NOT NULL DEFAULT 'normal'
                                    CHECK (priority IN ('low', 'normal', 'high', 'urgent')),

    -- Condition Link (if from underwriting condition)
    condition_id                UUID REFERENCES conditions(id),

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
    CONSTRAINT document_requests_number_tenant_unique UNIQUE (tenant_id, request_number)
);

-- Indexes
CREATE INDEX idx_document_requests_tenant_id ON document_requests(tenant_id);
CREATE INDEX idx_document_requests_loan_id ON document_requests(loan_id);
CREATE INDEX idx_document_requests_borrower_id ON document_requests(borrower_id);
CREATE INDEX idx_document_requests_number ON document_requests(tenant_id, request_number);
CREATE INDEX idx_document_requests_status ON document_requests(status);
CREATE INDEX idx_document_requests_due_date ON document_requests(due_date)
    WHERE due_date IS NOT NULL AND status = 'sent';
CREATE INDEX idx_document_requests_next_reminder ON document_requests(next_reminder_at)
    WHERE reminder_enabled = TRUE AND status = 'sent';
CREATE INDEX idx_document_requests_condition ON document_requests(condition_id)
    WHERE condition_id IS NOT NULL;
CREATE INDEX idx_document_requests_created_at ON document_requests(created_at DESC);

-- Trigger for updated_at
CREATE TRIGGER document_requests_updated_at
    BEFORE UPDATE ON document_requests
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 18. document_request_items

Individual document items within a request.

```sql
CREATE TABLE document_request_items (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Request Association
    request_id                  UUID NOT NULL REFERENCES document_requests(id) ON DELETE CASCADE,

    -- Document Type
    document_type_id            UUID REFERENCES document_types(id),

    -- Item Details
    item_name                   VARCHAR(150) NOT NULL,
    description                 TEXT,
    instructions                TEXT,

    -- Requirements
    is_required                 BOOLEAN NOT NULL DEFAULT TRUE,
    min_files                   INTEGER DEFAULT 1,
    max_files                   INTEGER,

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'pending'
                                    CHECK (status IN (
                                        'pending',
                                        'received',
                                        'approved',
                                        'rejected',
                                        'waived'
                                    )),
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Rejection Details
    rejection_reason            TEXT,

    -- Waiver Details
    waiver_reason               TEXT,
    waived_by                   UUID REFERENCES users(id),
    waived_at                   TIMESTAMPTZ,

    -- Display
    display_order               INTEGER NOT NULL DEFAULT 0,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID REFERENCES users(id),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID REFERENCES users(id)
);

-- Indexes
CREATE INDEX idx_document_request_items_request_id ON document_request_items(request_id);
CREATE INDEX idx_document_request_items_type ON document_request_items(document_type_id)
    WHERE document_type_id IS NOT NULL;
CREATE INDEX idx_document_request_items_status ON document_request_items(status);
CREATE INDEX idx_document_request_items_order ON document_request_items(request_id, display_order);

-- Trigger for updated_at
CREATE TRIGGER document_request_items_updated_at
    BEFORE UPDATE ON document_request_items
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 19. document_review_queue

Queue for documents requiring review.

```sql
CREATE TABLE document_review_queue (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES public.tenants(id),

    -- Document Association
    document_id                 UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,

    -- Loan Association
    loan_id                     UUID REFERENCES loans(id),

    -- Queue Details
    queue_type                  VARCHAR(30) NOT NULL CHECK (queue_type IN (
                                    'classification_review',
                                    'extraction_review',
                                    'compliance_review',
                                    'quality_review',
                                    'condition_review',
                                    'general'
                                )),

    -- Priority
    priority                    INTEGER NOT NULL DEFAULT 50,
    priority_reason             TEXT,

    -- Assignment
    assigned_to                 UUID REFERENCES users(id),
    assigned_at                 TIMESTAMPTZ,
    assigned_by                 UUID REFERENCES users(id),

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'pending'
                                    CHECK (status IN (
                                        'pending',
                                        'assigned',
                                        'in_progress',
                                        'completed',
                                        'escalated',
                                        'cancelled'
                                    )),

    -- Timing
    queued_at                   TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    started_at                  TIMESTAMPTZ,
    completed_at                TIMESTAMPTZ,
    due_at                      TIMESTAMPTZ,

    -- SLA
    sla_target_minutes          INTEGER,
    sla_breached                BOOLEAN NOT NULL DEFAULT FALSE,
    sla_breached_at             TIMESTAMPTZ,

    -- Review Result
    review_action               VARCHAR(20) CHECK (review_action IN (
                                    'approved',
                                    'rejected',
                                    'corrected',
                                    'escalated',
                                    'deferred'
                                )),
    review_notes                TEXT,

    -- Escalation
    escalated_to                UUID REFERENCES users(id),
    escalated_at                TIMESTAMPTZ,
    escalation_reason           TEXT,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_document_review_queue_tenant_id ON document_review_queue(tenant_id);
CREATE INDEX idx_document_review_queue_document_id ON document_review_queue(document_id);
CREATE INDEX idx_document_review_queue_loan_id ON document_review_queue(loan_id)
    WHERE loan_id IS NOT NULL;
CREATE INDEX idx_document_review_queue_queue_type ON document_review_queue(queue_type);
CREATE INDEX idx_document_review_queue_status ON document_review_queue(status)
    WHERE status NOT IN ('completed', 'cancelled');
CREATE INDEX idx_document_review_queue_assigned_to ON document_review_queue(assigned_to)
    WHERE assigned_to IS NOT NULL;
CREATE INDEX idx_document_review_queue_priority ON document_review_queue(priority DESC, queued_at ASC)
    WHERE status IN ('pending', 'assigned');
CREATE INDEX idx_document_review_queue_sla ON document_review_queue(due_at)
    WHERE due_at IS NOT NULL AND status NOT IN ('completed', 'cancelled');
CREATE INDEX idx_document_review_queue_sla_breached ON document_review_queue(sla_breached)
    WHERE sla_breached = TRUE;

-- Trigger for updated_at
CREATE TRIGGER document_review_queue_updated_at
    BEFORE UPDATE ON document_review_queue
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 20. document_audit_log

Dedicated audit log for document operations.

```sql
CREATE TABLE document_audit_log (
    -- Primary Key
    id                          BIGSERIAL PRIMARY KEY,

    -- Event Identity
    event_id                    UUID NOT NULL DEFAULT gen_random_uuid(),
    event_type                  VARCHAR(50) NOT NULL,
    event_category              VARCHAR(30) NOT NULL
                                    CHECK (event_category IN (
                                        'upload',
                                        'download',
                                        'view',
                                        'classification',
                                        'extraction',
                                        'version',
                                        'status_change',
                                        'review',
                                        'esign',
                                        'request',
                                        'delete',
                                        'security'
                                    )),

    -- Tenant Association
    tenant_id                   UUID REFERENCES public.tenants(id),

    -- Document Association
    document_id                 UUID,
    document_number             VARCHAR(50),
    document_version_id         UUID,

    -- Loan Association
    loan_id                     UUID,
    loan_number                 VARCHAR(50),

    -- Actor
    actor_id                    UUID,
    actor_type                  VARCHAR(20) NOT NULL
                                    CHECK (actor_type IN ('user', 'system', 'api_key', 'borrower')),
    actor_email                 VARCHAR(255),
    actor_ip                    INET,
    actor_user_agent            TEXT,

    -- Action Details
    action                      VARCHAR(50) NOT NULL,
    result                      VARCHAR(20) NOT NULL
                                    CHECK (result IN ('success', 'failure', 'partial')),
    result_reason               TEXT,

    -- Change Tracking
    previous_state              JSONB,
    new_state                   JSONB,
    changes                     JSONB,

    -- Context
    request_id                  UUID,
    session_id                  UUID,
    correlation_id              UUID,

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::JSONB,

    -- Timing
    occurred_at                 TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Retention
    retention_until             TIMESTAMPTZ NOT NULL DEFAULT (CURRENT_TIMESTAMP + INTERVAL '7 years')
);

-- Indexes
CREATE INDEX idx_document_audit_log_event_id ON document_audit_log(event_id);
CREATE INDEX idx_document_audit_log_event_type ON document_audit_log(event_type);
CREATE INDEX idx_document_audit_log_category ON document_audit_log(event_category);
CREATE INDEX idx_document_audit_log_tenant_id ON document_audit_log(tenant_id);
CREATE INDEX idx_document_audit_log_document_id ON document_audit_log(document_id)
    WHERE document_id IS NOT NULL;
CREATE INDEX idx_document_audit_log_loan_id ON document_audit_log(loan_id)
    WHERE loan_id IS NOT NULL;
CREATE INDEX idx_document_audit_log_actor_id ON document_audit_log(actor_id)
    WHERE actor_id IS NOT NULL;
CREATE INDEX idx_document_audit_log_occurred_at ON document_audit_log(occurred_at DESC);
CREATE INDEX idx_document_audit_log_retention ON document_audit_log(retention_until);

-- Prevent updates and deletes
CREATE RULE document_audit_log_no_update AS ON UPDATE TO document_audit_log DO INSTEAD NOTHING;
CREATE RULE document_audit_log_no_delete AS ON DELETE TO document_audit_log DO INSTEAD NOTHING;

-- Partition by month for performance (recommended for high volume)
-- CREATE TABLE document_audit_log (...) PARTITION BY RANGE (occurred_at);
```

---

## Row Level Security (RLS) Policies

### Enable RLS on all tables

```sql
ALTER TABLE document_categories ENABLE ROW LEVEL SECURITY;
ALTER TABLE document_types ENABLE ROW LEVEL SECURITY;
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;
ALTER TABLE document_versions ENABLE ROW LEVEL SECURITY;
ALTER TABLE document_classifications ENABLE ROW LEVEL SECURITY;
ALTER TABLE document_extractions ENABLE ROW LEVEL SECURITY;
ALTER TABLE extraction_field_values ENABLE ROW LEVEL SECURITY;
ALTER TABLE document_tags ENABLE ROW LEVEL SECURITY;
ALTER TABLE document_tag_assignments ENABLE ROW LEVEL SECURITY;
ALTER TABLE stacking_orders ENABLE ROW LEVEL SECURITY;
ALTER TABLE stacking_order_items ENABLE ROW LEVEL SECURITY;
ALTER TABLE loan_stacking_order ENABLE ROW LEVEL SECURITY;
ALTER TABLE esign_envelopes ENABLE ROW LEVEL SECURITY;
ALTER TABLE esign_recipients ENABLE ROW LEVEL SECURITY;
ALTER TABLE esign_documents ENABLE ROW LEVEL SECURITY;
ALTER TABLE esign_events ENABLE ROW LEVEL SECURITY;
ALTER TABLE document_requests ENABLE ROW LEVEL SECURITY;
ALTER TABLE document_request_items ENABLE ROW LEVEL SECURITY;
ALTER TABLE document_review_queue ENABLE ROW LEVEL SECURITY;
ALTER TABLE document_audit_log ENABLE ROW LEVEL SECURITY;
```

### Documents Table RLS Policies

```sql
-- Tenant isolation policy
CREATE POLICY documents_tenant_isolation ON documents
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Service account bypass (for system operations)
CREATE POLICY documents_service_bypass ON documents
    FOR ALL
    USING (current_setting('app.is_service_account', TRUE)::BOOLEAN = TRUE);
```

### Document Audit Log RLS Policies

```sql
-- Tenant isolation for audit log viewing
CREATE POLICY document_audit_log_tenant_isolation ON document_audit_log
    FOR SELECT
    USING (
        tenant_id = current_setting('app.current_tenant_id')::UUID OR
        tenant_id IS NULL
    );

-- Only service accounts can insert
CREATE POLICY document_audit_log_insert ON document_audit_log
    FOR INSERT
    WITH CHECK (current_setting('app.is_service_account', TRUE)::BOOLEAN = TRUE);
```

---

## Default Data Seeding

### System Document Categories

```sql
INSERT INTO document_categories (tenant_id, name, slug, description, display_order, is_system) VALUES
-- Global categories (for all tenants during setup)
(tenant_id, 'Income Documentation', 'income', 'Income verification documents', 1, TRUE),
(tenant_id, 'Asset Documentation', 'assets', 'Bank statements and asset verification', 2, TRUE),
(tenant_id, 'Property Documentation', 'property', 'Property-related documents', 3, TRUE),
(tenant_id, 'Credit Documentation', 'credit', 'Credit reports and explanations', 4, TRUE),
(tenant_id, 'Identity Documentation', 'identity', 'ID and identity verification', 5, TRUE),
(tenant_id, 'Loan Documentation', 'loan', 'Loan application and disclosures', 6, TRUE),
(tenant_id, 'Title Documentation', 'title', 'Title and insurance documents', 7, TRUE),
(tenant_id, 'Closing Documentation', 'closing', 'Closing and funding documents', 8, TRUE),
(tenant_id, 'Compliance Documentation', 'compliance', 'Regulatory compliance documents', 9, TRUE),
(tenant_id, 'Miscellaneous', 'misc', 'Other documents', 99, TRUE);
```

### System Document Types (example subset)

```sql
INSERT INTO document_types (tenant_id, category_id, name, slug, mismo_document_type, expires, expiration_days, expiration_type, extraction_enabled, is_system) VALUES
-- Income Documents
(tenant_id, income_cat_id, 'W-2 Form', 'w2', 'W2', FALSE, NULL, NULL, TRUE, TRUE),
(tenant_id, income_cat_id, 'Pay Stub', 'paystub', 'PayStub', TRUE, 30, 'from_document_date', TRUE, TRUE),
(tenant_id, income_cat_id, '1099 Form', '1099', '1099', FALSE, NULL, NULL, TRUE, TRUE),
(tenant_id, income_cat_id, 'Tax Return (Personal)', 'tax-return-personal', 'TaxReturn', FALSE, NULL, NULL, TRUE, TRUE),
(tenant_id, income_cat_id, 'Tax Return (Business)', 'tax-return-business', 'TaxReturnBusiness', FALSE, NULL, NULL, TRUE, TRUE),
(tenant_id, income_cat_id, 'Verification of Employment', 'voe', 'VOE', TRUE, 30, 'from_document_date', TRUE, TRUE),

-- Asset Documents
(tenant_id, asset_cat_id, 'Bank Statement', 'bank-statement', 'BankStatement', TRUE, 60, 'from_document_date', TRUE, TRUE),
(tenant_id, asset_cat_id, 'Investment Account Statement', 'investment-statement', 'InvestmentStatement', TRUE, 60, 'from_document_date', TRUE, TRUE),
(tenant_id, asset_cat_id, 'Retirement Account Statement', 'retirement-statement', 'RetirementStatement', TRUE, 60, 'from_document_date', TRUE, TRUE),
(tenant_id, asset_cat_id, 'Gift Letter', 'gift-letter', 'GiftLetter', FALSE, NULL, NULL, FALSE, TRUE),

-- Property Documents
(tenant_id, property_cat_id, 'Appraisal Report', 'appraisal', 'AppraisalReport', TRUE, 120, 'from_document_date', TRUE, TRUE),
(tenant_id, property_cat_id, 'Purchase Contract', 'purchase-contract', 'SalesContract', FALSE, NULL, NULL, TRUE, TRUE),
(tenant_id, property_cat_id, 'Homeowners Insurance', 'homeowners-insurance', 'HazardInsurance', TRUE, 365, 'from_document_date', FALSE, TRUE),
(tenant_id, property_cat_id, 'Property Survey', 'survey', 'Survey', FALSE, NULL, NULL, FALSE, TRUE),

-- Identity Documents
(tenant_id, identity_cat_id, 'Driver License', 'drivers-license', 'DriversLicense', TRUE, 365, 'from_document_date', TRUE, TRUE),
(tenant_id, identity_cat_id, 'Passport', 'passport', 'Passport', TRUE, 365, 'from_document_date', TRUE, TRUE),
(tenant_id, identity_cat_id, 'Social Security Card', 'ssn-card', 'SocialSecurityCard', FALSE, NULL, NULL, FALSE, TRUE);
```

### System Document Tags

```sql
INSERT INTO document_tags (tenant_id, name, slug, tag_type, color) VALUES
(tenant_id, 'Urgent Review', 'urgent-review', 'system', '#EF4444'),
(tenant_id, 'Missing Signature', 'missing-signature', 'system', '#F59E0B'),
(tenant_id, 'Expired', 'expired', 'system', '#DC2626'),
(tenant_id, 'Low Quality', 'low-quality', 'system', '#6B7280'),
(tenant_id, 'Verified', 'verified', 'system', '#10B981'),
(tenant_id, 'Trailing Document', 'trailing', 'system', '#8B5CF6');
```

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
