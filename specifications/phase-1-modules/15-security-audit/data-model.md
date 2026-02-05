# Module 15: Security & Audit - Data Model

## Overview

This document defines the complete data model for the Security & Audit module, providing enterprise-grade security infrastructure for SOC 2 Type II compliance. The data model supports immutable audit logging, comprehensive security event tracking, PII/PHI data handling, and complete compliance evidence collection.

## Design Principles

1. **Immutability**: Audit logs are append-only with cryptographic verification
2. **Compliance First**: Schema designed around SOC 2 control requirements
3. **Scalability**: Time-series partitioning for high-volume log data
4. **Privacy**: PII access tracking with full attribution
5. **Forensic Ready**: Complete chain of custody for all security events

---

## Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         SECURITY & AUDIT DATA MODEL                              │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  ┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐    │
│  │   audit_logs     │       │ security_events  │       │   access_logs    │    │
│  │   (Immutable)    │       │                  │       │                  │    │
│  │                  │       │                  │       │                  │    │
│  │  - event_id      │       │  - event_id      │       │  - log_id        │    │
│  │  - checksum      │       │  - severity      │       │  - user_id       │    │
│  │  - prev_checksum │       │  - category      │       │  - resource      │    │
│  └────────┬─────────┘       └────────┬─────────┘       └────────┬─────────┘    │
│           │                          │                          │              │
│           │                          │                          │              │
│           ▼                          ▼                          ▼              │
│  ┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐    │
│  │ data_access_logs │       │security_incidents│       │ encryption_keys  │    │
│  │  (PII Tracking)  │       │                  │       │   (Registry)     │    │
│  │                  │       │                  │       │                  │    │
│  │  - access_id     │       │  - incident_id   │       │  - key_id        │    │
│  │  - data_class    │       │  - status        │       │  - purpose       │    │
│  │  - justification │       │  - timeline      │       │  - rotation_due  │    │
│  └────────┬─────────┘       └────────┬─────────┘       └──────────────────┘    │
│           │                          │                                          │
│           │                          │                                          │
│           ▼                          ▼                                          │
│  ┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐    │
│  │data_classification│      │vulnerability_    │       │ compliance_      │    │
│  │                  │       │    tracking      │       │    controls      │    │
│  │  - class_id      │       │                  │       │                  │    │
│  │  - level         │       │  - vuln_id       │       │  - control_id    │    │
│  │  - encryption    │       │  - cvss_score    │       │  - soc2_mapping  │    │
│  └──────────────────┘       └────────┬─────────┘       └────────┬─────────┘    │
│                                      │                          │              │
│                                      │                          │              │
│  ┌──────────────────┐       ┌────────┴─────────┐       ┌────────┴─────────┐    │
│  │retention_policies│       │penetration_test_ │       │ compliance_      │    │
│  │                  │       │    results       │       │    evidence      │    │
│  │  - policy_id     │       │                  │       │                  │    │
│  │  - data_type     │       │  - test_id       │       │  - evidence_id   │    │
│  │  - period        │       │  - findings      │       │  - artifact_type │    │
│  └────────┬─────────┘       └──────────────────┘       └──────────────────┘    │
│           │                                                                     │
│           ▼                                                                     │
│  ┌──────────────────┐                                                          │
│  │data_retention_   │                                                          │
│  │    tracking      │                                                          │
│  │                  │                                                          │
│  │  - tracking_id   │                                                          │
│  │  - expiry_date   │                                                          │
│  └──────────────────┘                                                          │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## Table Definitions

### 1. audit_logs (Immutable, Append-Only)

The core audit log table implementing cryptographic chaining for tamper detection.

```sql
CREATE TABLE audit_logs (
    -- Primary Identification
    log_id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sequence_number         BIGSERIAL NOT NULL,
    partition_key           DATE NOT NULL DEFAULT CURRENT_DATE,

    -- Cryptographic Chaining (Immutability)
    checksum                VARCHAR(64) NOT NULL,           -- SHA-256 of record
    previous_checksum       VARCHAR(64) NOT NULL,           -- Chain link
    chain_id                UUID NOT NULL,                  -- Partition chain ID
    merkle_root             VARCHAR(64),                    -- Periodic merkle tree root

    -- Event Classification
    event_type              VARCHAR(100) NOT NULL,
    event_category          VARCHAR(50) NOT NULL,
    event_subcategory       VARCHAR(50),
    severity                VARCHAR(20) NOT NULL DEFAULT 'INFO',

    -- Actor Information
    actor_type              VARCHAR(30) NOT NULL,           -- USER, SYSTEM, SERVICE, API
    actor_id                UUID,
    actor_email             VARCHAR(255),
    actor_ip_address        INET,
    actor_user_agent        TEXT,
    actor_session_id        UUID,
    actor_role              VARCHAR(100),
    actor_department        VARCHAR(100),

    -- Impersonation Tracking
    impersonator_id         UUID,
    impersonator_email      VARCHAR(255),
    impersonation_reason    TEXT,

    -- Resource Information
    resource_type           VARCHAR(100) NOT NULL,
    resource_id             UUID,
    resource_identifier     VARCHAR(500),                   -- Human-readable ID
    resource_name           VARCHAR(255),
    resource_owner_id       UUID,

    -- Action Details
    action                  VARCHAR(100) NOT NULL,          -- CREATE, READ, UPDATE, DELETE, etc.
    action_status           VARCHAR(30) NOT NULL,           -- SUCCESS, FAILURE, PARTIAL, DENIED
    failure_reason          TEXT,
    failure_code            VARCHAR(50),

    -- Data Change Tracking
    changes_summary         JSONB,                          -- High-level change summary
    fields_modified         TEXT[],                         -- List of modified fields
    old_values_hash         VARCHAR(64),                    -- Hash of old values (not actual values)
    new_values_hash         VARCHAR(64),                    -- Hash of new values

    -- Context
    request_id              UUID,                           -- Correlation ID
    trace_id                VARCHAR(64),                    -- Distributed tracing
    span_id                 VARCHAR(32),
    parent_span_id          VARCHAR(32),

    -- Source Information
    source_system           VARCHAR(100) NOT NULL,
    source_component        VARCHAR(100),
    source_version          VARCHAR(50),
    source_environment      VARCHAR(30) NOT NULL,           -- PRODUCTION, STAGING, etc.

    -- Geographic/Compliance
    geo_country             VARCHAR(3),                     -- ISO 3166-1 alpha-3
    geo_region              VARCHAR(100),
    geo_city                VARCHAR(100),
    geo_coordinates         POINT,
    jurisdiction            VARCHAR(50),                    -- Regulatory jurisdiction

    -- Client Information
    client_type             VARCHAR(50),                    -- WEB, MOBILE, API, INTERNAL
    client_version          VARCHAR(50),
    device_fingerprint      VARCHAR(64),

    -- Timing
    event_timestamp         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    event_timestamp_ms      BIGINT NOT NULL,                -- Millisecond precision
    server_timestamp        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processing_time_ms      INTEGER,

    -- Metadata
    tags                    TEXT[],
    custom_attributes       JSONB,

    -- Compliance Flags
    contains_pii            BOOLEAN NOT NULL DEFAULT FALSE,
    contains_phi            BOOLEAN NOT NULL DEFAULT FALSE,
    contains_financial      BOOLEAN NOT NULL DEFAULT FALSE,
    regulatory_relevant     BOOLEAN NOT NULL DEFAULT FALSE,
    retention_category      VARCHAR(50) NOT NULL DEFAULT 'STANDARD',

    -- Write-Once Enforcement
    write_locked            BOOLEAN NOT NULL DEFAULT TRUE,

    CONSTRAINT chk_severity CHECK (severity IN ('DEBUG', 'INFO', 'WARN', 'ERROR', 'CRITICAL', 'ALERT')),
    CONSTRAINT chk_actor_type CHECK (actor_type IN ('USER', 'SYSTEM', 'SERVICE', 'API', 'SCHEDULER', 'INTEGRATION')),
    CONSTRAINT chk_action_status CHECK (action_status IN ('SUCCESS', 'FAILURE', 'PARTIAL', 'DENIED', 'TIMEOUT', 'ERROR')),
    CONSTRAINT chk_environment CHECK (source_environment IN ('PRODUCTION', 'STAGING', 'UAT', 'DEVELOPMENT', 'TEST'))
) PARTITION BY RANGE (partition_key);

-- Create monthly partitions for 7 years (SOC 2 requirement)
-- Example partition creation (automated via stored procedure)
CREATE TABLE audit_logs_2024_01 PARTITION OF audit_logs
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

-- Indexes optimized for common query patterns
CREATE INDEX idx_audit_logs_timestamp ON audit_logs (event_timestamp DESC);
CREATE INDEX idx_audit_logs_actor ON audit_logs (actor_id, event_timestamp DESC);
CREATE INDEX idx_audit_logs_resource ON audit_logs (resource_type, resource_id, event_timestamp DESC);
CREATE INDEX idx_audit_logs_event_type ON audit_logs (event_type, event_timestamp DESC);
CREATE INDEX idx_audit_logs_severity ON audit_logs (severity, event_timestamp DESC) WHERE severity IN ('ERROR', 'CRITICAL', 'ALERT');
CREATE INDEX idx_audit_logs_request ON audit_logs (request_id);
CREATE INDEX idx_audit_logs_trace ON audit_logs (trace_id);
CREATE INDEX idx_audit_logs_action_status ON audit_logs (action_status, event_timestamp DESC) WHERE action_status != 'SUCCESS';
CREATE INDEX idx_audit_logs_pii ON audit_logs (event_timestamp DESC) WHERE contains_pii = TRUE;
CREATE INDEX idx_audit_logs_chain ON audit_logs (chain_id, sequence_number);
CREATE INDEX idx_audit_logs_checksum ON audit_logs (checksum);
CREATE INDEX idx_audit_logs_category ON audit_logs (event_category, event_subcategory, event_timestamp DESC);

-- BRIN index for time-series optimization
CREATE INDEX idx_audit_logs_brin ON audit_logs USING BRIN (event_timestamp) WITH (pages_per_range = 128);

-- Composite indexes for compliance queries
CREATE INDEX idx_audit_logs_compliance ON audit_logs (regulatory_relevant, event_timestamp DESC) WHERE regulatory_relevant = TRUE;
CREATE INDEX idx_audit_logs_retention ON audit_logs (retention_category, partition_key);
```

### 2. security_events

Tracks security-specific events requiring attention or response.

```sql
CREATE TABLE security_events (
    -- Primary Identification
    event_id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_number            BIGSERIAL NOT NULL,

    -- Event Classification
    event_type              VARCHAR(100) NOT NULL,
    event_category          VARCHAR(50) NOT NULL,
    severity                VARCHAR(20) NOT NULL,
    priority                VARCHAR(20) NOT NULL DEFAULT 'MEDIUM',

    -- Detection Information
    detection_method        VARCHAR(50) NOT NULL,           -- RULE, ML, ANOMALY, MANUAL, EXTERNAL
    detection_source        VARCHAR(100) NOT NULL,
    detection_rule_id       VARCHAR(100),
    detection_rule_name     VARCHAR(255),
    confidence_score        DECIMAL(5,4),                   -- 0.0000 to 1.0000

    -- Event Details
    title                   VARCHAR(500) NOT NULL,
    description             TEXT NOT NULL,
    raw_event_data          JSONB,
    normalized_data         JSONB,

    -- Threat Intelligence
    threat_type             VARCHAR(100),
    threat_actor            VARCHAR(255),
    attack_vector           VARCHAR(100),
    mitre_attack_id         VARCHAR(20)[],                  -- MITRE ATT&CK IDs
    mitre_tactics           VARCHAR(50)[],
    ioc_type                VARCHAR(50),                    -- Indicator of Compromise type
    ioc_value               TEXT,
    ioc_confidence          VARCHAR(20),

    -- Affected Resources
    affected_resource_type  VARCHAR(100),
    affected_resource_id    UUID,
    affected_resource_name  VARCHAR(255),
    affected_user_ids       UUID[],
    affected_system_ids     UUID[],
    affected_data_classes   VARCHAR(50)[],

    -- Source Information
    source_ip               INET,
    source_port             INTEGER,
    source_hostname         VARCHAR(255),
    source_geo_country      VARCHAR(3),
    source_geo_city         VARCHAR(100),
    source_asn              VARCHAR(50),
    source_isp              VARCHAR(255),

    -- Destination Information
    destination_ip          INET,
    destination_port        INTEGER,
    destination_hostname    VARCHAR(255),
    destination_service     VARCHAR(100),

    -- User Context
    user_id                 UUID,
    user_email              VARCHAR(255),
    user_role               VARCHAR(100),
    session_id              UUID,

    -- Status and Response
    status                  VARCHAR(30) NOT NULL DEFAULT 'NEW',
    triage_status           VARCHAR(30),
    assigned_to             UUID,
    assigned_team           VARCHAR(100),
    escalation_level        INTEGER DEFAULT 0,
    acknowledged_at         TIMESTAMPTZ,
    acknowledged_by         UUID,
    resolved_at             TIMESTAMPTZ,
    resolved_by             UUID,
    resolution_type         VARCHAR(50),
    resolution_notes        TEXT,
    false_positive          BOOLEAN DEFAULT FALSE,

    -- Related Events
    related_event_ids       UUID[],
    parent_event_id         UUID REFERENCES security_events(event_id),
    incident_id             UUID,                           -- Link to security_incidents

    -- Correlation
    correlation_id          UUID,
    correlation_rule        VARCHAR(255),
    event_count             INTEGER DEFAULT 1,              -- For aggregated events
    first_seen              TIMESTAMPTZ,
    last_seen               TIMESTAMPTZ,

    -- Compliance
    requires_notification   BOOLEAN DEFAULT FALSE,
    notification_sent       BOOLEAN DEFAULT FALSE,
    notification_sent_at    TIMESTAMPTZ,
    regulatory_impact       VARCHAR(50)[],                  -- GDPR, CCPA, SOC2, etc.

    -- Timestamps
    event_timestamp         TIMESTAMPTZ NOT NULL,
    detected_at             TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Metadata
    tags                    TEXT[],
    custom_fields           JSONB,

    CONSTRAINT chk_severity CHECK (severity IN ('LOW', 'MEDIUM', 'HIGH', 'CRITICAL')),
    CONSTRAINT chk_priority CHECK (priority IN ('LOW', 'MEDIUM', 'HIGH', 'CRITICAL', 'URGENT')),
    CONSTRAINT chk_status CHECK (status IN ('NEW', 'TRIAGING', 'INVESTIGATING', 'RESPONDING', 'MITIGATING', 'RESOLVED', 'CLOSED', 'FALSE_POSITIVE')),
    CONSTRAINT chk_detection_method CHECK (detection_method IN ('RULE', 'ML', 'ANOMALY', 'MANUAL', 'EXTERNAL', 'HONEYPOT', 'HEURISTIC'))
) PARTITION BY RANGE (event_timestamp);

-- Indexes
CREATE INDEX idx_security_events_timestamp ON security_events (event_timestamp DESC);
CREATE INDEX idx_security_events_severity ON security_events (severity, status, event_timestamp DESC);
CREATE INDEX idx_security_events_status ON security_events (status, priority DESC);
CREATE INDEX idx_security_events_type ON security_events (event_type, event_timestamp DESC);
CREATE INDEX idx_security_events_category ON security_events (event_category, event_timestamp DESC);
CREATE INDEX idx_security_events_user ON security_events (user_id, event_timestamp DESC);
CREATE INDEX idx_security_events_source_ip ON security_events (source_ip, event_timestamp DESC);
CREATE INDEX idx_security_events_incident ON security_events (incident_id);
CREATE INDEX idx_security_events_assigned ON security_events (assigned_to, status);
CREATE INDEX idx_security_events_open ON security_events (status, severity DESC) WHERE status NOT IN ('RESOLVED', 'CLOSED', 'FALSE_POSITIVE');
CREATE INDEX idx_security_events_correlation ON security_events (correlation_id);
CREATE INDEX idx_security_events_mitre ON security_events USING GIN (mitre_attack_id);
```

### 3. access_logs

Tracks all system access for compliance and security monitoring.

```sql
CREATE TABLE access_logs (
    -- Primary Identification
    log_id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    partition_key           DATE NOT NULL DEFAULT CURRENT_DATE,

    -- Access Classification
    access_type             VARCHAR(50) NOT NULL,           -- LOGIN, LOGOUT, API_CALL, etc.
    access_method           VARCHAR(50) NOT NULL,           -- PASSWORD, SSO, MFA, API_KEY, etc.
    access_result           VARCHAR(30) NOT NULL,           -- SUCCESS, FAILURE, DENIED, EXPIRED

    -- User Information
    user_id                 UUID,
    user_email              VARCHAR(255),
    username                VARCHAR(255),
    user_type               VARCHAR(30),                    -- EMPLOYEE, CUSTOMER, SERVICE, ADMIN
    user_role               VARCHAR(100),
    user_department         VARCHAR(100),
    user_organization       VARCHAR(255),

    -- Session Information
    session_id              UUID,
    previous_session_id     UUID,
    session_type            VARCHAR(30),                    -- WEB, MOBILE, API, SERVICE
    session_created_at      TIMESTAMPTZ,
    session_expires_at      TIMESTAMPTZ,
    session_duration_seconds INTEGER,

    -- Authentication Details
    auth_provider           VARCHAR(100),                   -- INTERNAL, OKTA, AZURE_AD, etc.
    auth_protocol           VARCHAR(30),                    -- SAML, OAUTH2, OIDC, LDAP
    auth_factor_count       INTEGER,
    auth_factors_used       VARCHAR(50)[],                  -- PASSWORD, TOTP, SMS, PUSH, BIOMETRIC
    auth_attempt_number     INTEGER DEFAULT 1,
    password_age_days       INTEGER,

    -- Client Information
    client_ip               INET NOT NULL,
    client_ip_type          VARCHAR(20),                    -- IPV4, IPV6
    forwarded_ips           INET[],
    client_port             INTEGER,
    client_user_agent       TEXT,
    client_browser          VARCHAR(100),
    client_browser_version  VARCHAR(50),
    client_os               VARCHAR(100),
    client_os_version       VARCHAR(50),
    client_device_type      VARCHAR(30),                    -- DESKTOP, MOBILE, TABLET, SERVER
    client_device_id        VARCHAR(255),
    client_fingerprint      VARCHAR(64),

    -- Geographic Information
    geo_country             VARCHAR(3),
    geo_country_name        VARCHAR(100),
    geo_region              VARCHAR(100),
    geo_city                VARCHAR(100),
    geo_postal_code         VARCHAR(20),
    geo_latitude            DECIMAL(10, 7),
    geo_longitude           DECIMAL(10, 7),
    geo_timezone            VARCHAR(50),
    geo_isp                 VARCHAR(255),
    geo_asn                 VARCHAR(50),
    geo_organization        VARCHAR(255),

    -- Risk Assessment
    risk_score              INTEGER,                        -- 0-100
    risk_factors            JSONB,
    is_suspicious           BOOLEAN DEFAULT FALSE,
    is_known_device         BOOLEAN,
    is_known_location       BOOLEAN,
    is_tor_exit             BOOLEAN DEFAULT FALSE,
    is_vpn                  BOOLEAN,
    is_proxy                BOOLEAN,
    is_datacenter           BOOLEAN,
    threat_intel_match      BOOLEAN DEFAULT FALSE,

    -- Failure Details
    failure_reason          VARCHAR(255),
    failure_code            VARCHAR(50),
    lockout_triggered       BOOLEAN DEFAULT FALSE,

    -- Resource Access
    resource_type           VARCHAR(100),
    resource_id             UUID,
    resource_path           VARCHAR(1000),
    api_endpoint            VARCHAR(500),
    api_method              VARCHAR(10),

    -- Request Details
    request_id              UUID,
    request_size_bytes      BIGINT,
    response_size_bytes     BIGINT,
    response_time_ms        INTEGER,
    response_status_code    INTEGER,

    -- Timestamps
    access_timestamp        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Metadata
    tags                    TEXT[],
    custom_attributes       JSONB,

    CONSTRAINT chk_access_type CHECK (access_type IN ('LOGIN', 'LOGOUT', 'TOKEN_REFRESH', 'PASSWORD_CHANGE', 'PASSWORD_RESET', 'MFA_ENROLL', 'MFA_CHALLENGE', 'API_CALL', 'SESSION_EXTEND', 'IMPERSONATION_START', 'IMPERSONATION_END')),
    CONSTRAINT chk_access_result CHECK (access_result IN ('SUCCESS', 'FAILURE', 'DENIED', 'EXPIRED', 'LOCKED', 'CHALLENGED', 'PENDING'))
) PARTITION BY RANGE (partition_key);

-- Indexes
CREATE INDEX idx_access_logs_timestamp ON access_logs (access_timestamp DESC);
CREATE INDEX idx_access_logs_user ON access_logs (user_id, access_timestamp DESC);
CREATE INDEX idx_access_logs_email ON access_logs (user_email, access_timestamp DESC);
CREATE INDEX idx_access_logs_ip ON access_logs (client_ip, access_timestamp DESC);
CREATE INDEX idx_access_logs_session ON access_logs (session_id);
CREATE INDEX idx_access_logs_result ON access_logs (access_result, access_timestamp DESC);
CREATE INDEX idx_access_logs_failures ON access_logs (user_id, access_timestamp DESC) WHERE access_result = 'FAILURE';
CREATE INDEX idx_access_logs_suspicious ON access_logs (access_timestamp DESC) WHERE is_suspicious = TRUE;
CREATE INDEX idx_access_logs_type ON access_logs (access_type, access_timestamp DESC);
CREATE INDEX idx_access_logs_risk ON access_logs (risk_score DESC, access_timestamp DESC) WHERE risk_score > 50;
CREATE INDEX idx_access_logs_geo ON access_logs (geo_country, access_timestamp DESC);
CREATE INDEX idx_access_logs_request ON access_logs (request_id);

-- BRIN for time-series
CREATE INDEX idx_access_logs_brin ON access_logs USING BRIN (access_timestamp) WITH (pages_per_range = 128);
```

### 4. data_access_logs (PII Access Tracking)

Specialized table for tracking all access to sensitive data (PII, PHI, financial).

```sql
CREATE TABLE data_access_logs (
    -- Primary Identification
    access_id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    partition_key           DATE NOT NULL DEFAULT CURRENT_DATE,

    -- Data Classification
    data_classification_id  UUID NOT NULL REFERENCES data_classification(classification_id),
    data_classification     VARCHAR(50) NOT NULL,           -- PUBLIC, INTERNAL, CONFIDENTIAL, RESTRICTED, PII, PHI
    data_subcategory        VARCHAR(100),
    sensitivity_level       INTEGER NOT NULL,               -- 1-5

    -- Data Subject (whose data was accessed)
    data_subject_type       VARCHAR(50),                    -- BORROWER, EMPLOYEE, BUSINESS
    data_subject_id         UUID,
    data_subject_identifier VARCHAR(255),                   -- Loan number, customer ID, etc.

    -- Accessor Information
    accessor_type           VARCHAR(30) NOT NULL,           -- USER, SYSTEM, SERVICE, REPORT
    accessor_id             UUID,
    accessor_email          VARCHAR(255),
    accessor_role           VARCHAR(100),
    accessor_department     VARCHAR(100),
    accessor_organization   VARCHAR(255),
    accessor_ip             INET,
    accessor_session_id     UUID,

    -- Access Details
    access_type             VARCHAR(50) NOT NULL,           -- VIEW, EXPORT, PRINT, API_READ, REPORT, SEARCH
    access_method           VARCHAR(50) NOT NULL,           -- UI, API, REPORT, BULK_EXPORT, SEARCH
    access_purpose          VARCHAR(255),
    business_justification  TEXT,

    -- Data Details
    data_source_type        VARCHAR(100) NOT NULL,          -- Table/collection name
    data_source_id          UUID,
    record_count            INTEGER,
    field_names_accessed    TEXT[] NOT NULL,
    pii_fields_accessed     TEXT[],
    phi_fields_accessed     TEXT[],
    financial_fields        TEXT[],

    -- Consent and Legal Basis
    consent_id              UUID,
    legal_basis             VARCHAR(100),                   -- CONSENT, CONTRACT, LEGAL_OBLIGATION, etc.
    data_processing_purpose VARCHAR(255),

    -- Query/Request Details
    query_type              VARCHAR(50),
    query_hash              VARCHAR(64),                    -- Hash of query for pattern analysis
    query_parameters_hash   VARCHAR(64),
    result_count            INTEGER,
    data_volume_bytes       BIGINT,

    -- Export/Download Details
    export_format           VARCHAR(30),
    export_destination      VARCHAR(255),
    export_encrypted        BOOLEAN,
    export_approved_by      UUID,
    export_approval_id      UUID,

    -- Risk and Anomaly
    risk_score              INTEGER,                        -- 0-100
    risk_factors            JSONB,
    is_anomalous            BOOLEAN DEFAULT FALSE,
    anomaly_type            VARCHAR(100),
    anomaly_score           DECIMAL(5,4),

    -- Masking/Redaction
    data_masked             BOOLEAN DEFAULT FALSE,
    masking_level           VARCHAR(30),
    fields_masked           TEXT[],
    full_access_granted     BOOLEAN DEFAULT FALSE,

    -- Authorization
    authorization_type      VARCHAR(50),                    -- ROLE_BASED, ATTRIBUTE_BASED, EXPLICIT
    authorization_rule_id   VARCHAR(100),
    authorization_granted   BOOLEAN NOT NULL,
    authorization_reason    TEXT,
    break_glass_used        BOOLEAN DEFAULT FALSE,
    break_glass_reason      TEXT,
    break_glass_approved_by UUID,

    -- Correlation
    request_id              UUID,
    parent_access_id        UUID REFERENCES data_access_logs(access_id),
    related_loan_id         UUID,

    -- Timestamps
    access_timestamp        TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Compliance
    retention_period        INTERVAL,
    regulatory_framework    VARCHAR(50)[],                  -- GDPR, CCPA, HIPAA, GLBA
    cross_border_transfer   BOOLEAN DEFAULT FALSE,
    destination_country     VARCHAR(3),

    -- Metadata
    tags                    TEXT[],
    custom_attributes       JSONB,

    CONSTRAINT chk_data_class CHECK (data_classification IN ('PUBLIC', 'INTERNAL', 'CONFIDENTIAL', 'RESTRICTED', 'PII', 'PHI', 'PCI')),
    CONSTRAINT chk_accessor_type CHECK (accessor_type IN ('USER', 'SYSTEM', 'SERVICE', 'REPORT', 'INTEGRATION', 'SUPPORT')),
    CONSTRAINT chk_access_type CHECK (access_type IN ('VIEW', 'EXPORT', 'PRINT', 'API_READ', 'REPORT', 'SEARCH', 'BULK_EXPORT', 'BACKUP', 'ANALYTICS'))
) PARTITION BY RANGE (partition_key);

-- Indexes
CREATE INDEX idx_data_access_timestamp ON data_access_logs (access_timestamp DESC);
CREATE INDEX idx_data_access_accessor ON data_access_logs (accessor_id, access_timestamp DESC);
CREATE INDEX idx_data_access_subject ON data_access_logs (data_subject_id, access_timestamp DESC);
CREATE INDEX idx_data_access_classification ON data_access_logs (data_classification, access_timestamp DESC);
CREATE INDEX idx_data_access_sensitivity ON data_access_logs (sensitivity_level DESC, access_timestamp DESC);
CREATE INDEX idx_data_access_pii ON data_access_logs (access_timestamp DESC) WHERE data_classification IN ('PII', 'PHI', 'PCI');
CREATE INDEX idx_data_access_anomalous ON data_access_logs (access_timestamp DESC) WHERE is_anomalous = TRUE;
CREATE INDEX idx_data_access_export ON data_access_logs (accessor_id, access_timestamp DESC) WHERE access_type IN ('EXPORT', 'BULK_EXPORT');
CREATE INDEX idx_data_access_break_glass ON data_access_logs (access_timestamp DESC) WHERE break_glass_used = TRUE;
CREATE INDEX idx_data_access_loan ON data_access_logs (related_loan_id, access_timestamp DESC);
CREATE INDEX idx_data_access_request ON data_access_logs (request_id);
CREATE INDEX idx_data_access_fields ON data_access_logs USING GIN (pii_fields_accessed);
```

### 5. encryption_keys (Key Registry)

Registry of encryption keys (metadata only - actual keys stored in KMS/Vault).

```sql
CREATE TABLE encryption_keys (
    -- Primary Identification
    key_id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    key_alias               VARCHAR(255) NOT NULL UNIQUE,
    key_version             INTEGER NOT NULL DEFAULT 1,

    -- Key Classification
    key_type                VARCHAR(50) NOT NULL,           -- MASTER, DATA, ENVELOPE, SIGNING, etc.
    key_algorithm           VARCHAR(50) NOT NULL,           -- AES-256, RSA-4096, etc.
    key_length              INTEGER NOT NULL,               -- Bits
    key_purpose             VARCHAR(100) NOT NULL,

    -- Storage Information
    key_store               VARCHAR(50) NOT NULL,           -- AWS_KMS, HASHICORP_VAULT, HSM
    key_store_id            VARCHAR(500) NOT NULL,          -- ARN, path, or HSM slot
    key_store_region        VARCHAR(50),
    key_store_account       VARCHAR(100),

    -- Key Hierarchy
    parent_key_id           UUID REFERENCES encryption_keys(key_id),
    key_hierarchy_level     INTEGER NOT NULL DEFAULT 0,

    -- Scope and Usage
    data_classification     VARCHAR(50) NOT NULL,
    allowed_operations      VARCHAR(50)[] NOT NULL,         -- ENCRYPT, DECRYPT, SIGN, VERIFY
    usage_scope             VARCHAR(100),                   -- DATABASE, FILE, API, BACKUP
    associated_tables       TEXT[],
    associated_columns      TEXT[],
    associated_services     TEXT[],

    -- Lifecycle
    status                  VARCHAR(30) NOT NULL DEFAULT 'ACTIVE',
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    activated_at            TIMESTAMPTZ,
    expires_at              TIMESTAMPTZ,
    deactivated_at          TIMESTAMPTZ,
    scheduled_deletion_at   TIMESTAMPTZ,
    deleted_at              TIMESTAMPTZ,

    -- Rotation
    rotation_period_days    INTEGER,
    last_rotated_at         TIMESTAMPTZ,
    next_rotation_at        TIMESTAMPTZ,
    auto_rotate             BOOLEAN DEFAULT TRUE,
    rotation_count          INTEGER DEFAULT 0,
    previous_key_id         UUID REFERENCES encryption_keys(key_id),

    -- Access Control
    owner_id                UUID NOT NULL,
    owner_type              VARCHAR(30) NOT NULL,           -- USER, TEAM, SERVICE
    authorized_roles        TEXT[] NOT NULL,
    authorized_services     TEXT[],
    requires_approval       BOOLEAN DEFAULT FALSE,
    approval_workflow_id    UUID,

    -- Cryptographic Details (Metadata Only)
    key_fingerprint         VARCHAR(64) NOT NULL,
    public_key_hash         VARCHAR(64),                    -- For asymmetric keys
    initialization_vector   VARCHAR(64),

    -- Compliance
    compliance_frameworks   VARCHAR(50)[] NOT NULL,         -- PCI-DSS, HIPAA, SOC2
    fips_compliant          BOOLEAN DEFAULT TRUE,
    exportable              BOOLEAN DEFAULT FALSE,
    audit_required          BOOLEAN DEFAULT TRUE,

    -- Usage Tracking
    encryption_count        BIGINT DEFAULT 0,
    decryption_count        BIGINT DEFAULT 0,
    last_used_at            TIMESTAMPTZ,

    -- Backup and Recovery
    backup_enabled          BOOLEAN DEFAULT TRUE,
    backup_location         VARCHAR(500),
    last_backup_at          TIMESTAMPTZ,
    recovery_tested_at      TIMESTAMPTZ,

    -- Metadata
    description             TEXT,
    tags                    TEXT[],
    custom_attributes       JSONB,
    created_by              UUID NOT NULL,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by              UUID,

    CONSTRAINT chk_key_type CHECK (key_type IN ('MASTER', 'DATA', 'ENVELOPE', 'SIGNING', 'TLS', 'BACKUP', 'TOKEN', 'API')),
    CONSTRAINT chk_algorithm CHECK (key_algorithm IN ('AES-256-GCM', 'AES-256-CBC', 'RSA-2048', 'RSA-4096', 'ECDSA-P256', 'ECDSA-P384', 'ED25519')),
    CONSTRAINT chk_status CHECK (status IN ('PENDING', 'ACTIVE', 'DISABLED', 'PENDING_DELETION', 'DELETED', 'COMPROMISED')),
    CONSTRAINT chk_key_store CHECK (key_store IN ('AWS_KMS', 'HASHICORP_VAULT', 'HSM', 'AZURE_KEY_VAULT', 'GCP_KMS'))
);

-- Indexes
CREATE INDEX idx_encryption_keys_alias ON encryption_keys (key_alias);
CREATE INDEX idx_encryption_keys_status ON encryption_keys (status);
CREATE INDEX idx_encryption_keys_type ON encryption_keys (key_type, status);
CREATE INDEX idx_encryption_keys_purpose ON encryption_keys (key_purpose, status);
CREATE INDEX idx_encryption_keys_rotation ON encryption_keys (next_rotation_at) WHERE status = 'ACTIVE' AND auto_rotate = TRUE;
CREATE INDEX idx_encryption_keys_expiry ON encryption_keys (expires_at) WHERE expires_at IS NOT NULL;
CREATE INDEX idx_encryption_keys_store ON encryption_keys (key_store, key_store_id);
CREATE INDEX idx_encryption_keys_classification ON encryption_keys (data_classification);
CREATE INDEX idx_encryption_keys_parent ON encryption_keys (parent_key_id);
```

### 6. data_classification

Defines data classification policies and mappings.

```sql
CREATE TABLE data_classification (
    -- Primary Identification
    classification_id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    classification_code     VARCHAR(50) NOT NULL UNIQUE,
    classification_name     VARCHAR(255) NOT NULL,

    -- Classification Level
    level                   INTEGER NOT NULL,               -- 1-5 (1=Public, 5=Restricted)
    category                VARCHAR(50) NOT NULL,           -- GENERAL, PII, PHI, FINANCIAL, LEGAL
    subcategory             VARCHAR(100),

    -- Description
    description             TEXT NOT NULL,
    examples                TEXT[],
    non_examples            TEXT[],

    -- Data Elements
    data_elements           JSONB NOT NULL,                 -- List of data elements in this class
    regex_patterns          TEXT[],                         -- Patterns to detect this class

    -- Encryption Requirements
    encryption_required     BOOLEAN NOT NULL DEFAULT FALSE,
    encryption_at_rest      BOOLEAN NOT NULL DEFAULT FALSE,
    encryption_in_transit   BOOLEAN NOT NULL DEFAULT TRUE,
    encryption_algorithm    VARCHAR(50),
    minimum_key_length      INTEGER,

    -- Access Control
    default_access_level    VARCHAR(30) NOT NULL,
    requires_approval       BOOLEAN DEFAULT FALSE,
    approval_workflow_id    UUID,
    allowed_roles           TEXT[],
    denied_roles            TEXT[],
    break_glass_enabled     BOOLEAN DEFAULT FALSE,

    -- Masking and Redaction
    masking_required        BOOLEAN DEFAULT FALSE,
    masking_type            VARCHAR(50),                    -- FULL, PARTIAL, HASH, TOKENIZE
    masking_pattern         VARCHAR(100),
    display_format          VARCHAR(100),

    -- Retention
    retention_period_days   INTEGER NOT NULL,
    retention_policy_id     UUID REFERENCES retention_policies(policy_id),
    destruction_method      VARCHAR(50),                    -- CRYPTO_ERASE, OVERWRITE, PHYSICAL
    legal_hold_eligible     BOOLEAN DEFAULT TRUE,

    -- Compliance
    regulatory_frameworks   VARCHAR(50)[] NOT NULL,         -- GDPR, CCPA, HIPAA, GLBA, PCI-DSS
    requires_consent        BOOLEAN DEFAULT FALSE,
    consent_type            VARCHAR(50),
    cross_border_restricted BOOLEAN DEFAULT FALSE,
    allowed_jurisdictions   VARCHAR(3)[],

    -- Handling Requirements
    printing_allowed        BOOLEAN DEFAULT TRUE,
    export_allowed          BOOLEAN DEFAULT TRUE,
    export_requires_approval BOOLEAN DEFAULT FALSE,
    email_allowed           BOOLEAN DEFAULT TRUE,
    logging_level           VARCHAR(20) NOT NULL DEFAULT 'STANDARD',

    -- Audit Requirements
    audit_all_access        BOOLEAN DEFAULT TRUE,
    audit_retention_days    INTEGER NOT NULL DEFAULT 2555,  -- 7 years
    access_review_frequency VARCHAR(30),                    -- DAILY, WEEKLY, MONTHLY, QUARTERLY

    -- Status and Lifecycle
    status                  VARCHAR(30) NOT NULL DEFAULT 'ACTIVE',
    effective_date          DATE NOT NULL DEFAULT CURRENT_DATE,
    expiration_date         DATE,
    version                 INTEGER NOT NULL DEFAULT 1,
    previous_version_id     UUID REFERENCES data_classification(classification_id),

    -- Metadata
    owner_id                UUID NOT NULL,
    owner_department        VARCHAR(100),
    last_reviewed_at        TIMESTAMPTZ,
    last_reviewed_by        UUID,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID NOT NULL,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by              UUID,

    CONSTRAINT chk_level CHECK (level BETWEEN 1 AND 5),
    CONSTRAINT chk_category CHECK (category IN ('GENERAL', 'PII', 'PHI', 'FINANCIAL', 'LEGAL', 'TECHNICAL', 'BUSINESS')),
    CONSTRAINT chk_status CHECK (status IN ('DRAFT', 'ACTIVE', 'DEPRECATED', 'ARCHIVED'))
);

-- Indexes
CREATE INDEX idx_data_classification_code ON data_classification (classification_code);
CREATE INDEX idx_data_classification_level ON data_classification (level, status);
CREATE INDEX idx_data_classification_category ON data_classification (category, status);
CREATE INDEX idx_data_classification_status ON data_classification (status);
CREATE INDEX idx_data_classification_regulatory ON data_classification USING GIN (regulatory_frameworks);
```

### 7. retention_policies

Defines data retention policies for different data types.

```sql
CREATE TABLE retention_policies (
    -- Primary Identification
    policy_id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    policy_code             VARCHAR(100) NOT NULL UNIQUE,
    policy_name             VARCHAR(255) NOT NULL,

    -- Policy Scope
    data_type               VARCHAR(100) NOT NULL,          -- LOAN_APPLICATION, AUDIT_LOG, etc.
    data_classification     VARCHAR(50),
    applies_to_tables       TEXT[],
    applies_to_documents    TEXT[],

    -- Retention Periods
    retention_period_days   INTEGER NOT NULL,
    retention_period_type   VARCHAR(30) NOT NULL,           -- FROM_CREATION, FROM_CLOSURE, FROM_LAST_ACCESS
    minimum_retention_days  INTEGER NOT NULL,
    maximum_retention_days  INTEGER,

    -- Legal Hold
    legal_hold_override     BOOLEAN DEFAULT TRUE,
    legal_hold_extension    INTEGER,                        -- Additional days for legal hold

    -- Regulatory Requirements
    regulatory_basis        VARCHAR(50)[] NOT NULL,
    regulatory_citations    JSONB,
    jurisdiction            VARCHAR(50)[] DEFAULT ARRAY['US'],

    -- Archival
    archive_enabled         BOOLEAN DEFAULT TRUE,
    archive_after_days      INTEGER,
    archive_location        VARCHAR(255),
    archive_format          VARCHAR(50),
    archive_compression     VARCHAR(30),
    archive_encryption      BOOLEAN DEFAULT TRUE,

    -- Destruction
    destruction_method      VARCHAR(50) NOT NULL,
    destruction_verification BOOLEAN DEFAULT TRUE,
    destruction_certificate  BOOLEAN DEFAULT TRUE,
    destruction_witness      BOOLEAN DEFAULT FALSE,

    -- Exceptions
    exception_conditions    JSONB,
    exception_approval_required BOOLEAN DEFAULT TRUE,
    exception_approver_roles TEXT[],

    -- Notifications
    notify_before_days      INTEGER[] DEFAULT ARRAY[90, 30, 7],
    notification_recipients TEXT[],
    notification_template   VARCHAR(100),

    -- Review
    review_frequency        VARCHAR(30) DEFAULT 'ANNUAL',
    last_reviewed_at        TIMESTAMPTZ,
    last_reviewed_by        UUID,
    next_review_at          DATE,

    -- Status
    status                  VARCHAR(30) NOT NULL DEFAULT 'ACTIVE',
    effective_date          DATE NOT NULL DEFAULT CURRENT_DATE,
    expiration_date         DATE,
    version                 INTEGER NOT NULL DEFAULT 1,

    -- Metadata
    description             TEXT,
    rationale               TEXT,
    owner_id                UUID NOT NULL,
    owner_department        VARCHAR(100),
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID NOT NULL,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by              UUID,

    CONSTRAINT chk_retention_type CHECK (retention_period_type IN ('FROM_CREATION', 'FROM_CLOSURE', 'FROM_LAST_ACCESS', 'FROM_LAST_MODIFICATION', 'FIXED_DATE')),
    CONSTRAINT chk_destruction_method CHECK (destruction_method IN ('CRYPTO_ERASE', 'SECURE_DELETE', 'PHYSICAL_DESTRUCTION', 'ANONYMIZATION', 'ARCHIVE_ONLY')),
    CONSTRAINT chk_status CHECK (status IN ('DRAFT', 'ACTIVE', 'SUSPENDED', 'DEPRECATED', 'ARCHIVED'))
);

-- Indexes
CREATE INDEX idx_retention_policies_code ON retention_policies (policy_code);
CREATE INDEX idx_retention_policies_type ON retention_policies (data_type, status);
CREATE INDEX idx_retention_policies_status ON retention_policies (status);
CREATE INDEX idx_retention_policies_review ON retention_policies (next_review_at) WHERE status = 'ACTIVE';
```

### 8. data_retention_tracking

Tracks individual data records against retention policies.

```sql
CREATE TABLE data_retention_tracking (
    -- Primary Identification
    tracking_id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Policy Reference
    policy_id               UUID NOT NULL REFERENCES retention_policies(policy_id),
    policy_code             VARCHAR(100) NOT NULL,

    -- Data Reference
    data_type               VARCHAR(100) NOT NULL,
    table_name              VARCHAR(255) NOT NULL,
    record_id               UUID NOT NULL,
    record_identifier       VARCHAR(500),                   -- Human-readable ID

    -- Ownership
    data_owner_id           UUID,
    data_owner_type         VARCHAR(30),
    related_entity_type     VARCHAR(50),                    -- LOAN, BORROWER, etc.
    related_entity_id       UUID,

    -- Retention Calculation
    creation_date           DATE NOT NULL,
    closure_date            DATE,
    last_access_date        DATE,
    last_modification_date  DATE,
    retention_start_date    DATE NOT NULL,
    retention_end_date      DATE NOT NULL,

    -- Status
    status                  VARCHAR(30) NOT NULL DEFAULT 'ACTIVE',
    archived_at             TIMESTAMPTZ,
    archive_location        VARCHAR(500),
    scheduled_destruction   DATE,
    destroyed_at            TIMESTAMPTZ,
    destruction_method      VARCHAR(50),
    destruction_certificate_id UUID,

    -- Legal Hold
    legal_hold_active       BOOLEAN DEFAULT FALSE,
    legal_hold_id           UUID,
    legal_hold_reason       TEXT,
    legal_hold_start        DATE,
    legal_hold_end          DATE,
    original_retention_end  DATE,                           -- Before legal hold extension

    -- Exceptions
    exception_granted       BOOLEAN DEFAULT FALSE,
    exception_id            UUID,
    exception_reason        TEXT,
    exception_approved_by   UUID,
    exception_approved_at   TIMESTAMPTZ,
    extended_retention_end  DATE,

    -- Notifications
    notification_90_sent    BOOLEAN DEFAULT FALSE,
    notification_30_sent    BOOLEAN DEFAULT FALSE,
    notification_7_sent     BOOLEAN DEFAULT FALSE,
    last_notification_at    TIMESTAMPTZ,

    -- Audit
    last_audit_at           TIMESTAMPTZ,
    audit_result            VARCHAR(30),
    audit_notes             TEXT,

    -- Metadata
    tags                    TEXT[],
    custom_attributes       JSONB,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT chk_status CHECK (status IN ('ACTIVE', 'ARCHIVED', 'PENDING_DESTRUCTION', 'DESTROYED', 'LEGAL_HOLD', 'EXCEPTION')),
    CONSTRAINT uq_tracking_record UNIQUE (table_name, record_id)
);

-- Indexes
CREATE INDEX idx_retention_tracking_policy ON data_retention_tracking (policy_id);
CREATE INDEX idx_retention_tracking_status ON data_retention_tracking (status);
CREATE INDEX idx_retention_tracking_end_date ON data_retention_tracking (retention_end_date) WHERE status = 'ACTIVE';
CREATE INDEX idx_retention_tracking_destruction ON data_retention_tracking (scheduled_destruction) WHERE status = 'PENDING_DESTRUCTION';
CREATE INDEX idx_retention_tracking_legal_hold ON data_retention_tracking (legal_hold_id) WHERE legal_hold_active = TRUE;
CREATE INDEX idx_retention_tracking_table ON data_retention_tracking (table_name, record_id);
CREATE INDEX idx_retention_tracking_entity ON data_retention_tracking (related_entity_type, related_entity_id);
CREATE INDEX idx_retention_tracking_notifications ON data_retention_tracking (retention_end_date)
    WHERE status = 'ACTIVE' AND (notification_30_sent = FALSE OR notification_7_sent = FALSE);
```

### 9. security_incidents

Tracks security incidents from detection through resolution.

```sql
CREATE TABLE security_incidents (
    -- Primary Identification
    incident_id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    incident_number         VARCHAR(50) NOT NULL UNIQUE,    -- INC-2024-00001 format

    -- Classification
    incident_type           VARCHAR(100) NOT NULL,
    incident_category       VARCHAR(50) NOT NULL,
    severity                VARCHAR(20) NOT NULL,
    priority                VARCHAR(20) NOT NULL,

    -- Description
    title                   VARCHAR(500) NOT NULL,
    description             TEXT NOT NULL,
    executive_summary       TEXT,

    -- Detection
    detected_at             TIMESTAMPTZ NOT NULL,
    detection_method        VARCHAR(50) NOT NULL,
    detection_source        VARCHAR(255),
    reported_by             UUID,
    reported_by_email       VARCHAR(255),
    reported_by_external    BOOLEAN DEFAULT FALSE,

    -- Timeline
    occurred_at             TIMESTAMPTZ,
    contained_at            TIMESTAMPTZ,
    eradicated_at           TIMESTAMPTZ,
    recovered_at            TIMESTAMPTZ,
    closed_at               TIMESTAMPTZ,
    post_mortem_at          TIMESTAMPTZ,

    -- Status
    status                  VARCHAR(30) NOT NULL DEFAULT 'NEW',
    substatus               VARCHAR(50),
    escalation_level        INTEGER DEFAULT 0,
    escalated_at            TIMESTAMPTZ,

    -- Assignment
    assigned_to             UUID,
    assigned_team           VARCHAR(100),
    incident_commander      UUID,

    -- Impact Assessment
    impact_level            VARCHAR(20) NOT NULL,
    business_impact         TEXT,
    technical_impact        TEXT,
    affected_systems        TEXT[],
    affected_services       TEXT[],
    affected_users_count    INTEGER,
    affected_user_ids       UUID[],
    affected_data_types     VARCHAR(50)[],
    data_breach             BOOLEAN DEFAULT FALSE,
    data_breach_type        VARCHAR(50),
    records_affected        INTEGER,

    -- Root Cause
    root_cause_category     VARCHAR(100),
    root_cause_description  TEXT,
    attack_vector           VARCHAR(100),
    vulnerability_exploited VARCHAR(255),
    cve_ids                 VARCHAR(20)[],
    mitre_attack_ids        VARCHAR(20)[],

    -- Threat Actor
    threat_actor_type       VARCHAR(50),
    threat_actor_name       VARCHAR(255),
    threat_actor_motivation VARCHAR(100),
    attribution_confidence  VARCHAR(20),

    -- Response
    containment_actions     JSONB,
    eradication_actions     JSONB,
    recovery_actions        JSONB,
    lessons_learned         TEXT,

    -- Compliance and Notification
    regulatory_notification_required BOOLEAN DEFAULT FALSE,
    notification_deadline   TIMESTAMPTZ,
    notifications_sent      JSONB,                          -- List of notifications
    breach_notification_id  UUID,

    -- Evidence
    evidence_collected      BOOLEAN DEFAULT FALSE,
    evidence_location       VARCHAR(500),
    forensics_required      BOOLEAN DEFAULT FALSE,
    forensics_status        VARCHAR(30),
    chain_of_custody_id     UUID,

    -- Related Items
    related_security_events UUID[],
    related_incidents       UUID[],
    related_vulnerabilities UUID[],
    change_request_ids      UUID[],

    -- Resolution
    resolution_type         VARCHAR(50),
    resolution_description  TEXT,
    false_positive          BOOLEAN DEFAULT FALSE,
    recurrence_prevention   TEXT,

    -- Post-Incident
    post_mortem_completed   BOOLEAN DEFAULT FALSE,
    post_mortem_document_id UUID,
    action_items            JSONB,
    metrics                 JSONB,

    -- Metadata
    tags                    TEXT[],
    custom_fields           JSONB,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID NOT NULL,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by              UUID,

    CONSTRAINT chk_severity CHECK (severity IN ('LOW', 'MEDIUM', 'HIGH', 'CRITICAL')),
    CONSTRAINT chk_priority CHECK (priority IN ('P1', 'P2', 'P3', 'P4')),
    CONSTRAINT chk_status CHECK (status IN ('NEW', 'TRIAGING', 'ANALYZING', 'CONTAINING', 'ERADICATING', 'RECOVERING', 'POST_INCIDENT', 'CLOSED', 'FALSE_POSITIVE')),
    CONSTRAINT chk_impact CHECK (impact_level IN ('NEGLIGIBLE', 'MINOR', 'MODERATE', 'MAJOR', 'SEVERE')),
    CONSTRAINT chk_detection_method CHECK (detection_method IN ('AUTOMATED', 'MANUAL', 'EXTERNAL_REPORT', 'USER_REPORT', 'THIRD_PARTY', 'AUDIT'))
);

-- Indexes
CREATE INDEX idx_incidents_number ON security_incidents (incident_number);
CREATE INDEX idx_incidents_status ON security_incidents (status, priority);
CREATE INDEX idx_incidents_severity ON security_incidents (severity, status);
CREATE INDEX idx_incidents_assigned ON security_incidents (assigned_to, status);
CREATE INDEX idx_incidents_detected ON security_incidents (detected_at DESC);
CREATE INDEX idx_incidents_type ON security_incidents (incident_type, incident_category);
CREATE INDEX idx_incidents_breach ON security_incidents (data_breach, status) WHERE data_breach = TRUE;
CREATE INDEX idx_incidents_open ON security_incidents (priority, detected_at DESC) WHERE status NOT IN ('CLOSED', 'FALSE_POSITIVE');
CREATE INDEX idx_incidents_notification ON security_incidents (notification_deadline) WHERE regulatory_notification_required = TRUE AND status != 'CLOSED';
```

### 10. penetration_test_results

Stores results from penetration testing and security assessments.

```sql
CREATE TABLE penetration_test_results (
    -- Primary Identification
    test_id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    test_number             VARCHAR(50) NOT NULL UNIQUE,    -- PT-2024-001 format

    -- Test Classification
    test_type               VARCHAR(50) NOT NULL,           -- EXTERNAL, INTERNAL, WEB_APP, API, SOCIAL
    test_scope              VARCHAR(50) NOT NULL,           -- FULL, TARGETED, COMPLIANCE
    methodology             VARCHAR(100),                   -- OWASP, PTES, NIST

    -- Test Details
    test_name               VARCHAR(255) NOT NULL,
    description             TEXT,
    objectives              TEXT[],

    -- Scheduling
    scheduled_start         DATE NOT NULL,
    scheduled_end           DATE NOT NULL,
    actual_start            TIMESTAMPTZ,
    actual_end              TIMESTAMPTZ,

    -- Status
    status                  VARCHAR(30) NOT NULL DEFAULT 'PLANNED',

    -- Tester Information
    testing_firm            VARCHAR(255),
    lead_tester             VARCHAR(255),
    tester_certifications   TEXT[],
    contract_id             VARCHAR(100),

    -- Scope Definition
    in_scope_systems        JSONB NOT NULL,
    in_scope_networks       JSONB,
    in_scope_applications   JSONB,
    out_of_scope            JSONB,
    testing_credentials     JSONB,                          -- Encrypted reference

    -- Rules of Engagement
    rules_of_engagement     JSONB NOT NULL,
    emergency_contacts      JSONB NOT NULL,
    escalation_procedures   TEXT,

    -- Results Summary
    total_findings          INTEGER DEFAULT 0,
    critical_findings       INTEGER DEFAULT 0,
    high_findings           INTEGER DEFAULT 0,
    medium_findings         INTEGER DEFAULT 0,
    low_findings            INTEGER DEFAULT 0,
    informational_findings  INTEGER DEFAULT 0,

    -- Overall Assessment
    overall_risk_rating     VARCHAR(20),
    security_posture_score  DECIMAL(5,2),                   -- 0-100
    previous_score          DECIMAL(5,2),
    score_change            DECIMAL(5,2),

    -- Detailed Findings
    findings                JSONB NOT NULL DEFAULT '[]',
    executive_summary       TEXT,
    technical_summary       TEXT,

    -- Compliance Mapping
    compliance_frameworks   VARCHAR(50)[],
    compliance_gaps         JSONB,

    -- Remediation
    remediation_required    BOOLEAN DEFAULT FALSE,
    remediation_deadline    DATE,
    remediation_status      VARCHAR(30),
    remediation_verified    BOOLEAN DEFAULT FALSE,
    retest_scheduled        DATE,
    retest_completed        DATE,

    -- Documentation
    report_document_id      UUID,
    executive_report_id     UUID,
    evidence_package_id     UUID,

    -- Sign-off
    reviewed_by             UUID,
    reviewed_at             TIMESTAMPTZ,
    accepted_by             UUID,
    accepted_at             TIMESTAMPTZ,

    -- Metadata
    tags                    TEXT[],
    custom_fields           JSONB,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID NOT NULL,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by              UUID,

    CONSTRAINT chk_test_type CHECK (test_type IN ('EXTERNAL', 'INTERNAL', 'WEB_APPLICATION', 'API', 'MOBILE', 'SOCIAL_ENGINEERING', 'PHYSICAL', 'WIRELESS', 'RED_TEAM')),
    CONSTRAINT chk_test_scope CHECK (test_scope IN ('FULL', 'TARGETED', 'COMPLIANCE', 'REGRESSION', 'SPECIFIC_VULNERABILITY')),
    CONSTRAINT chk_status CHECK (status IN ('PLANNED', 'IN_PROGRESS', 'PAUSED', 'COMPLETED', 'CANCELLED', 'REMEDIATION', 'VERIFIED')),
    CONSTRAINT chk_risk_rating CHECK (overall_risk_rating IN ('LOW', 'MEDIUM', 'HIGH', 'CRITICAL'))
);

-- Indexes
CREATE INDEX idx_pentest_number ON penetration_test_results (test_number);
CREATE INDEX idx_pentest_status ON penetration_test_results (status);
CREATE INDEX idx_pentest_type ON penetration_test_results (test_type, status);
CREATE INDEX idx_pentest_scheduled ON penetration_test_results (scheduled_start, scheduled_end);
CREATE INDEX idx_pentest_risk ON penetration_test_results (overall_risk_rating) WHERE status = 'COMPLETED';
CREATE INDEX idx_pentest_remediation ON penetration_test_results (remediation_deadline) WHERE remediation_required = TRUE AND remediation_status != 'COMPLETED';
```

### 11. vulnerability_tracking

Tracks vulnerabilities from discovery through remediation.

```sql
CREATE TABLE vulnerability_tracking (
    -- Primary Identification
    vulnerability_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    vulnerability_number    VARCHAR(50) NOT NULL UNIQUE,    -- VULN-2024-00001 format

    -- External References
    cve_id                  VARCHAR(20),
    cwe_id                  VARCHAR(20),
    nvd_id                  VARCHAR(50),
    vendor_advisory_id      VARCHAR(100),

    -- Classification
    vulnerability_type      VARCHAR(100) NOT NULL,
    vulnerability_category  VARCHAR(50) NOT NULL,

    -- Severity
    severity                VARCHAR(20) NOT NULL,
    cvss_version            VARCHAR(10) DEFAULT '3.1',
    cvss_score              DECIMAL(3,1),                   -- 0.0 - 10.0
    cvss_vector             VARCHAR(100),
    exploitability_score    DECIMAL(3,1),
    impact_score            DECIMAL(3,1),

    -- Description
    title                   VARCHAR(500) NOT NULL,
    description             TEXT NOT NULL,
    technical_details       TEXT,
    proof_of_concept        TEXT,

    -- Discovery
    discovered_at           TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    discovery_source        VARCHAR(50) NOT NULL,           -- PENTEST, SCANNER, MANUAL, EXTERNAL
    discovery_reference     VARCHAR(255),
    discovered_by           VARCHAR(255),
    pentest_id              UUID REFERENCES penetration_test_results(test_id),

    -- Affected Resources
    affected_systems        JSONB NOT NULL,
    affected_applications   JSONB,
    affected_components     JSONB,
    affected_versions       TEXT[],
    asset_criticality       VARCHAR(20),

    -- Status
    status                  VARCHAR(30) NOT NULL DEFAULT 'NEW',
    substatus               VARCHAR(50),

    -- Assignment
    assigned_to             UUID,
    assigned_team           VARCHAR(100),
    escalated               BOOLEAN DEFAULT FALSE,
    escalated_to            UUID,

    -- Risk Assessment
    risk_rating             VARCHAR(20) NOT NULL,
    risk_score              INTEGER,                        -- 0-100
    business_impact         TEXT,
    likelihood              VARCHAR(20),
    exploited_in_wild       BOOLEAN DEFAULT FALSE,
    exploit_available       BOOLEAN DEFAULT FALSE,
    patch_available         BOOLEAN DEFAULT FALSE,

    -- Remediation
    remediation_priority    VARCHAR(20) NOT NULL,
    remediation_deadline    DATE NOT NULL,
    remediation_plan        TEXT,
    remediation_options     JSONB,
    compensating_controls   TEXT,

    -- Resolution
    resolution_type         VARCHAR(50),
    resolution_description  TEXT,
    resolved_at             TIMESTAMPTZ,
    resolved_by             UUID,
    verified_at             TIMESTAMPTZ,
    verified_by             UUID,
    false_positive          BOOLEAN DEFAULT FALSE,
    accepted_risk           BOOLEAN DEFAULT FALSE,
    risk_acceptance_id      UUID,

    -- SLA Tracking
    sla_due_date            DATE,
    sla_breached            BOOLEAN DEFAULT FALSE,
    sla_breach_reason       TEXT,
    exception_granted       BOOLEAN DEFAULT FALSE,
    exception_expiry        DATE,

    -- Related Items
    related_vulnerabilities UUID[],
    related_incidents       UUID[],
    change_request_id       UUID,

    -- Compliance
    compliance_impact       VARCHAR(50)[],
    audit_finding           BOOLEAN DEFAULT FALSE,
    audit_finding_id        UUID,

    -- Metadata
    tags                    TEXT[],
    custom_fields           JSONB,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID NOT NULL,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by              UUID,

    CONSTRAINT chk_severity CHECK (severity IN ('INFO', 'LOW', 'MEDIUM', 'HIGH', 'CRITICAL')),
    CONSTRAINT chk_cvss_score CHECK (cvss_score IS NULL OR (cvss_score >= 0.0 AND cvss_score <= 10.0)),
    CONSTRAINT chk_status CHECK (status IN ('NEW', 'CONFIRMED', 'IN_PROGRESS', 'REMEDIATED', 'VERIFIED', 'CLOSED', 'FALSE_POSITIVE', 'ACCEPTED')),
    CONSTRAINT chk_risk_rating CHECK (risk_rating IN ('LOW', 'MEDIUM', 'HIGH', 'CRITICAL')),
    CONSTRAINT chk_priority CHECK (remediation_priority IN ('P1', 'P2', 'P3', 'P4')),
    CONSTRAINT chk_discovery_source CHECK (discovery_source IN ('PENTEST', 'VULNERABILITY_SCANNER', 'CODE_REVIEW', 'MANUAL', 'EXTERNAL_REPORT', 'BUG_BOUNTY', 'THREAT_INTEL'))
);

-- Indexes
CREATE INDEX idx_vuln_number ON vulnerability_tracking (vulnerability_number);
CREATE INDEX idx_vuln_cve ON vulnerability_tracking (cve_id) WHERE cve_id IS NOT NULL;
CREATE INDEX idx_vuln_severity ON vulnerability_tracking (severity, status);
CREATE INDEX idx_vuln_status ON vulnerability_tracking (status);
CREATE INDEX idx_vuln_assigned ON vulnerability_tracking (assigned_to, status);
CREATE INDEX idx_vuln_deadline ON vulnerability_tracking (remediation_deadline) WHERE status NOT IN ('CLOSED', 'FALSE_POSITIVE', 'ACCEPTED');
CREATE INDEX idx_vuln_sla ON vulnerability_tracking (sla_due_date) WHERE sla_breached = FALSE AND status NOT IN ('CLOSED', 'FALSE_POSITIVE', 'ACCEPTED');
CREATE INDEX idx_vuln_cvss ON vulnerability_tracking (cvss_score DESC) WHERE cvss_score IS NOT NULL;
CREATE INDEX idx_vuln_pentest ON vulnerability_tracking (pentest_id);
CREATE INDEX idx_vuln_open ON vulnerability_tracking (severity DESC, remediation_priority) WHERE status NOT IN ('CLOSED', 'FALSE_POSITIVE', 'ACCEPTED', 'VERIFIED');
```

### 12. compliance_controls

Defines compliance controls and their mappings to frameworks.

```sql
CREATE TABLE compliance_controls (
    -- Primary Identification
    control_id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    control_code            VARCHAR(50) NOT NULL UNIQUE,
    control_family          VARCHAR(100) NOT NULL,

    -- Control Details
    control_name            VARCHAR(255) NOT NULL,
    control_description     TEXT NOT NULL,
    control_objective       TEXT NOT NULL,

    -- Classification
    control_type            VARCHAR(30) NOT NULL,           -- PREVENTIVE, DETECTIVE, CORRECTIVE
    control_category        VARCHAR(50) NOT NULL,           -- TECHNICAL, ADMINISTRATIVE, PHYSICAL
    automation_level        VARCHAR(30) NOT NULL,           -- FULLY_AUTOMATED, PARTIALLY_AUTOMATED, MANUAL

    -- Framework Mappings
    soc2_criteria           VARCHAR(20)[],                  -- CC1.1, CC2.1, etc.
    soc2_trust_principles   VARCHAR(20)[],                  -- Security, Availability, etc.
    iso27001_controls       VARCHAR(20)[],
    nist_csf_controls       VARCHAR(20)[],
    pci_dss_requirements    VARCHAR(20)[],
    hipaa_requirements      VARCHAR(50)[],
    gdpr_articles           VARCHAR(20)[],
    ccpa_sections           VARCHAR(20)[],
    cis_controls            VARCHAR(20)[],

    -- Implementation
    implementation_status   VARCHAR(30) NOT NULL DEFAULT 'NOT_STARTED',
    implementation_date     DATE,
    implementation_details  TEXT,
    responsible_party       VARCHAR(255),
    responsible_team        VARCHAR(100),

    -- Testing
    test_frequency          VARCHAR(30) NOT NULL,           -- CONTINUOUS, DAILY, WEEKLY, MONTHLY, QUARTERLY, ANNUAL
    last_tested_at          TIMESTAMPTZ,
    last_tested_by          UUID,
    last_test_result        VARCHAR(30),
    next_test_due           DATE,
    test_procedure          TEXT,
    test_evidence_required  TEXT[],

    -- Effectiveness
    effectiveness_rating    VARCHAR(30),
    maturity_level          INTEGER,                        -- 1-5
    gap_identified          BOOLEAN DEFAULT FALSE,
    gap_description         TEXT,
    remediation_plan        TEXT,
    remediation_deadline    DATE,

    -- Risk
    risk_if_failed          VARCHAR(20),
    compensating_controls   UUID[],
    dependencies            UUID[],

    -- Documentation
    policy_references       JSONB,
    procedure_references    JSONB,
    evidence_locations      JSONB,

    -- Review
    review_frequency        VARCHAR(30) DEFAULT 'ANNUAL',
    last_reviewed_at        TIMESTAMPTZ,
    last_reviewed_by        UUID,
    next_review_due         DATE,

    -- Status
    status                  VARCHAR(30) NOT NULL DEFAULT 'ACTIVE',
    effective_date          DATE NOT NULL DEFAULT CURRENT_DATE,
    retirement_date         DATE,
    version                 INTEGER NOT NULL DEFAULT 1,

    -- Metadata
    owner_id                UUID NOT NULL,
    owner_name              VARCHAR(255),
    tags                    TEXT[],
    custom_fields           JSONB,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID NOT NULL,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by              UUID,

    CONSTRAINT chk_control_type CHECK (control_type IN ('PREVENTIVE', 'DETECTIVE', 'CORRECTIVE', 'DETERRENT', 'RECOVERY')),
    CONSTRAINT chk_control_category CHECK (control_category IN ('TECHNICAL', 'ADMINISTRATIVE', 'PHYSICAL', 'OPERATIONAL')),
    CONSTRAINT chk_automation CHECK (automation_level IN ('FULLY_AUTOMATED', 'PARTIALLY_AUTOMATED', 'MANUAL')),
    CONSTRAINT chk_impl_status CHECK (implementation_status IN ('NOT_STARTED', 'IN_PROGRESS', 'IMPLEMENTED', 'VERIFIED', 'NEEDS_REMEDIATION')),
    CONSTRAINT chk_status CHECK (status IN ('DRAFT', 'ACTIVE', 'UNDER_REVIEW', 'DEPRECATED', 'RETIRED'))
);

-- Indexes
CREATE INDEX idx_controls_code ON compliance_controls (control_code);
CREATE INDEX idx_controls_family ON compliance_controls (control_family, status);
CREATE INDEX idx_controls_status ON compliance_controls (status);
CREATE INDEX idx_controls_impl ON compliance_controls (implementation_status);
CREATE INDEX idx_controls_test_due ON compliance_controls (next_test_due) WHERE status = 'ACTIVE';
CREATE INDEX idx_controls_review_due ON compliance_controls (next_review_due) WHERE status = 'ACTIVE';
CREATE INDEX idx_controls_soc2 ON compliance_controls USING GIN (soc2_criteria);
CREATE INDEX idx_controls_gaps ON compliance_controls (control_family) WHERE gap_identified = TRUE;
```

### 13. compliance_evidence

Stores evidence for compliance control testing and audits.

```sql
CREATE TABLE compliance_evidence (
    -- Primary Identification
    evidence_id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    evidence_number         VARCHAR(50) NOT NULL UNIQUE,    -- EVD-2024-00001 format

    -- Control Reference
    control_id              UUID NOT NULL REFERENCES compliance_controls(control_id),
    control_code            VARCHAR(50) NOT NULL,

    -- Evidence Classification
    evidence_type           VARCHAR(50) NOT NULL,           -- SCREENSHOT, LOG, REPORT, CONFIG, etc.
    evidence_category       VARCHAR(50) NOT NULL,           -- AUTOMATED, MANUAL, THIRD_PARTY
    evidence_format         VARCHAR(30) NOT NULL,           -- PDF, JSON, CSV, IMAGE, VIDEO

    -- Evidence Details
    title                   VARCHAR(255) NOT NULL,
    description             TEXT NOT NULL,
    collection_method       VARCHAR(100) NOT NULL,

    -- Time Period
    evidence_period_start   DATE NOT NULL,
    evidence_period_end     DATE NOT NULL,
    collection_timestamp    TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Storage
    storage_type            VARCHAR(30) NOT NULL,           -- S3, DATABASE, EXTERNAL
    storage_location        VARCHAR(500) NOT NULL,
    storage_bucket          VARCHAR(255),
    storage_key             VARCHAR(500),
    file_name               VARCHAR(255),
    file_size_bytes         BIGINT,
    file_hash               VARCHAR(64) NOT NULL,           -- SHA-256
    mime_type               VARCHAR(100),
    encrypted               BOOLEAN DEFAULT TRUE,
    encryption_key_id       UUID REFERENCES encryption_keys(key_id),

    -- Integrity
    integrity_verified      BOOLEAN DEFAULT FALSE,
    integrity_verified_at   TIMESTAMPTZ,
    chain_of_custody        JSONB,
    tamper_evident          BOOLEAN DEFAULT TRUE,

    -- Source
    source_system           VARCHAR(100) NOT NULL,
    source_component        VARCHAR(100),
    collected_by            UUID,
    collected_by_type       VARCHAR(30),                    -- USER, SYSTEM, AUTOMATED

    -- Audit Context
    audit_id                UUID,
    audit_period            VARCHAR(50),
    audit_firm              VARCHAR(255),
    auditor_name            VARCHAR(255),
    requested_by            UUID,
    request_date            DATE,

    -- Review
    review_status           VARCHAR(30) NOT NULL DEFAULT 'PENDING',
    reviewed_by             UUID,
    reviewed_at             TIMESTAMPTZ,
    review_notes            TEXT,
    review_result           VARCHAR(30),

    -- Effectiveness
    demonstrates_effectiveness BOOLEAN,
    effectiveness_notes     TEXT,
    gaps_identified         TEXT,

    -- Compliance Mapping
    frameworks_covered      VARCHAR(50)[] NOT NULL,
    soc2_criteria           VARCHAR(20)[],
    control_objectives_met  TEXT[],

    -- Retention
    retention_policy_id     UUID REFERENCES retention_policies(policy_id),
    retention_end_date      DATE NOT NULL,
    archived                BOOLEAN DEFAULT FALSE,
    archived_at             TIMESTAMPTZ,

    -- Status
    status                  VARCHAR(30) NOT NULL DEFAULT 'ACTIVE',
    superseded_by           UUID REFERENCES compliance_evidence(evidence_id),

    -- Metadata
    tags                    TEXT[],
    custom_fields           JSONB,
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID NOT NULL,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by              UUID,

    CONSTRAINT chk_evidence_type CHECK (evidence_type IN ('SCREENSHOT', 'LOG_EXPORT', 'REPORT', 'CONFIGURATION', 'POLICY_DOCUMENT', 'PROCEDURE_DOCUMENT', 'ATTESTATION', 'CERTIFICATE', 'AUDIT_REPORT', 'SCAN_RESULT', 'TEST_RESULT', 'INTERVIEW', 'OBSERVATION')),
    CONSTRAINT chk_evidence_category CHECK (evidence_category IN ('AUTOMATED', 'MANUAL', 'THIRD_PARTY', 'SYSTEM_GENERATED')),
    CONSTRAINT chk_storage_type CHECK (storage_type IN ('S3', 'DATABASE', 'EXTERNAL', 'AZURE_BLOB', 'GCS')),
    CONSTRAINT chk_review_status CHECK (review_status IN ('PENDING', 'IN_REVIEW', 'APPROVED', 'REJECTED', 'NEEDS_UPDATE')),
    CONSTRAINT chk_status CHECK (status IN ('ACTIVE', 'SUPERSEDED', 'ARCHIVED', 'DELETED'))
);

-- Indexes
CREATE INDEX idx_evidence_number ON compliance_evidence (evidence_number);
CREATE INDEX idx_evidence_control ON compliance_evidence (control_id, evidence_period_end DESC);
CREATE INDEX idx_evidence_period ON compliance_evidence (evidence_period_start, evidence_period_end);
CREATE INDEX idx_evidence_status ON compliance_evidence (status, review_status);
CREATE INDEX idx_evidence_audit ON compliance_evidence (audit_id);
CREATE INDEX idx_evidence_review ON compliance_evidence (review_status) WHERE status = 'ACTIVE';
CREATE INDEX idx_evidence_retention ON compliance_evidence (retention_end_date) WHERE status = 'ACTIVE';
CREATE INDEX idx_evidence_soc2 ON compliance_evidence USING GIN (soc2_criteria);
CREATE INDEX idx_evidence_hash ON compliance_evidence (file_hash);
```

---

## Partitioning Strategy

### Time-Based Partitioning

High-volume tables are partitioned by time for optimal query performance and data lifecycle management.

```sql
-- Automated partition management
CREATE OR REPLACE FUNCTION create_monthly_partitions(
    p_table_name TEXT,
    p_months_ahead INTEGER DEFAULT 3
) RETURNS VOID AS $$
DECLARE
    v_partition_date DATE;
    v_partition_name TEXT;
    v_start_date DATE;
    v_end_date DATE;
BEGIN
    FOR i IN 0..p_months_ahead LOOP
        v_partition_date := DATE_TRUNC('month', CURRENT_DATE + (i || ' months')::INTERVAL);
        v_partition_name := p_table_name || '_' || TO_CHAR(v_partition_date, 'YYYY_MM');
        v_start_date := v_partition_date;
        v_end_date := v_partition_date + INTERVAL '1 month';

        -- Check if partition exists
        IF NOT EXISTS (
            SELECT 1 FROM pg_class c
            JOIN pg_namespace n ON n.oid = c.relnamespace
            WHERE c.relname = v_partition_name
        ) THEN
            EXECUTE format(
                'CREATE TABLE %I PARTITION OF %I FOR VALUES FROM (%L) TO (%L)',
                v_partition_name, p_table_name, v_start_date, v_end_date
            );
        END IF;
    END LOOP;
END;
$$ LANGUAGE plpgsql;

-- Schedule partition creation
SELECT cron.schedule('create-audit-partitions', '0 0 1 * *',
    $$SELECT create_monthly_partitions('audit_logs', 3)$$);
SELECT cron.schedule('create-access-partitions', '0 0 1 * *',
    $$SELECT create_monthly_partitions('access_logs', 3)$$);
SELECT cron.schedule('create-data-access-partitions', '0 0 1 * *',
    $$SELECT create_monthly_partitions('data_access_logs', 3)$$);
SELECT cron.schedule('create-security-event-partitions', '0 0 1 * *',
    $$SELECT create_monthly_partitions('security_events', 3)$$);
```

### Partition Retention

```sql
-- Archive and drop old partitions
CREATE OR REPLACE FUNCTION archive_old_partitions(
    p_table_name TEXT,
    p_retention_months INTEGER
) RETURNS VOID AS $$
DECLARE
    v_partition RECORD;
    v_cutoff_date DATE;
BEGIN
    v_cutoff_date := DATE_TRUNC('month', CURRENT_DATE - (p_retention_months || ' months')::INTERVAL);

    FOR v_partition IN
        SELECT c.relname as partition_name
        FROM pg_inherits i
        JOIN pg_class c ON c.oid = i.inhrelid
        JOIN pg_class p ON p.oid = i.inhparent
        WHERE p.relname = p_table_name
        AND c.relname < p_table_name || '_' || TO_CHAR(v_cutoff_date, 'YYYY_MM')
    LOOP
        -- Archive to cold storage before dropping
        PERFORM archive_partition_to_s3(v_partition.partition_name);

        -- Detach and drop
        EXECUTE format('ALTER TABLE %I DETACH PARTITION %I', p_table_name, v_partition.partition_name);
        EXECUTE format('DROP TABLE %I', v_partition.partition_name);
    END LOOP;
END;
$$ LANGUAGE plpgsql;
```

---

## Audit Log Immutability

### Cryptographic Chain Implementation

```sql
-- Trigger to enforce immutability and chain integrity
CREATE OR REPLACE FUNCTION audit_log_immutability() RETURNS TRIGGER AS $$
DECLARE
    v_previous_checksum VARCHAR(64);
    v_record_data TEXT;
BEGIN
    -- Prevent updates and deletes
    IF TG_OP = 'UPDATE' THEN
        RAISE EXCEPTION 'Audit logs are immutable and cannot be updated';
    END IF;

    IF TG_OP = 'DELETE' THEN
        RAISE EXCEPTION 'Audit logs are immutable and cannot be deleted';
    END IF;

    -- For inserts, create the cryptographic chain
    IF TG_OP = 'INSERT' THEN
        -- Get the previous checksum
        SELECT checksum INTO v_previous_checksum
        FROM audit_logs
        WHERE chain_id = NEW.chain_id
        ORDER BY sequence_number DESC
        LIMIT 1;

        IF v_previous_checksum IS NULL THEN
            v_previous_checksum := 'GENESIS';
        END IF;

        NEW.previous_checksum := v_previous_checksum;

        -- Calculate checksum of record
        v_record_data := NEW.event_type || NEW.actor_id || NEW.resource_type ||
                        NEW.resource_id || NEW.action || NEW.event_timestamp ||
                        v_previous_checksum;

        NEW.checksum := encode(sha256(v_record_data::bytea), 'hex');
        NEW.write_locked := TRUE;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_log_immutability
    BEFORE INSERT OR UPDATE OR DELETE ON audit_logs
    FOR EACH ROW EXECUTE FUNCTION audit_log_immutability();

-- Verify chain integrity
CREATE OR REPLACE FUNCTION verify_audit_chain(
    p_chain_id UUID,
    p_start_sequence BIGINT DEFAULT 1,
    p_end_sequence BIGINT DEFAULT NULL
) RETURNS TABLE (
    sequence_number BIGINT,
    valid BOOLEAN,
    expected_checksum VARCHAR(64),
    actual_checksum VARCHAR(64)
) AS $$
DECLARE
    v_record RECORD;
    v_prev_checksum VARCHAR(64) := 'GENESIS';
    v_expected VARCHAR(64);
    v_record_data TEXT;
BEGIN
    FOR v_record IN
        SELECT * FROM audit_logs
        WHERE chain_id = p_chain_id
        AND audit_logs.sequence_number >= p_start_sequence
        AND (p_end_sequence IS NULL OR audit_logs.sequence_number <= p_end_sequence)
        ORDER BY audit_logs.sequence_number
    LOOP
        v_record_data := v_record.event_type || v_record.actor_id || v_record.resource_type ||
                        v_record.resource_id || v_record.action || v_record.event_timestamp ||
                        v_prev_checksum;

        v_expected := encode(sha256(v_record_data::bytea), 'hex');

        sequence_number := v_record.sequence_number;
        actual_checksum := v_record.checksum;
        expected_checksum := v_expected;
        valid := (v_record.checksum = v_expected AND v_record.previous_checksum = v_prev_checksum);

        RETURN NEXT;

        v_prev_checksum := v_record.checksum;
    END LOOP;
END;
$$ LANGUAGE plpgsql;
```

---

## Materialized Views for Reporting

```sql
-- Security metrics dashboard
CREATE MATERIALIZED VIEW mv_security_metrics_daily AS
SELECT
    DATE(event_timestamp) as metric_date,
    COUNT(*) FILTER (WHERE event_type = 'LOGIN') as login_attempts,
    COUNT(*) FILTER (WHERE event_type = 'LOGIN' AND action_status = 'FAILURE') as failed_logins,
    COUNT(*) FILTER (WHERE severity IN ('ERROR', 'CRITICAL', 'ALERT')) as security_alerts,
    COUNT(DISTINCT actor_id) as unique_users,
    COUNT(*) FILTER (WHERE contains_pii = TRUE) as pii_access_events,
    AVG(CASE WHEN processing_time_ms IS NOT NULL THEN processing_time_ms END) as avg_processing_time
FROM audit_logs
WHERE event_timestamp >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY DATE(event_timestamp)
WITH DATA;

CREATE UNIQUE INDEX idx_mv_security_metrics_date ON mv_security_metrics_daily (metric_date);

-- Refresh schedule
SELECT cron.schedule('refresh-security-metrics', '0 */1 * * *',
    'REFRESH MATERIALIZED VIEW CONCURRENTLY mv_security_metrics_daily');

-- Compliance control status summary
CREATE MATERIALIZED VIEW mv_compliance_status AS
SELECT
    control_family,
    COUNT(*) as total_controls,
    COUNT(*) FILTER (WHERE implementation_status = 'IMPLEMENTED') as implemented,
    COUNT(*) FILTER (WHERE implementation_status = 'VERIFIED') as verified,
    COUNT(*) FILTER (WHERE gap_identified = TRUE) as with_gaps,
    COUNT(*) FILTER (WHERE next_test_due <= CURRENT_DATE) as tests_overdue,
    ROUND(100.0 * COUNT(*) FILTER (WHERE last_test_result = 'PASS') /
          NULLIF(COUNT(*) FILTER (WHERE last_tested_at IS NOT NULL), 0), 2) as pass_rate
FROM compliance_controls
WHERE status = 'ACTIVE'
GROUP BY control_family
WITH DATA;

CREATE UNIQUE INDEX idx_mv_compliance_status ON mv_compliance_status (control_family);
```

---

## Data Model Version

| Attribute | Value |
|-----------|-------|
| Version | 1.0.0 |
| Last Updated | 2024-01-15 |
| Authors | LOS Security Architecture Team |
| Status | Draft |
