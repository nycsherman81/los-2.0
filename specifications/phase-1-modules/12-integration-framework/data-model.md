# Module 12: Integration Framework - Data Model Specification

## Overview

This document defines the complete data model for the Integration Framework module, which provides enterprise-grade API management, webhook systems, pre-built connectors, and AI-powered integration building capabilities for the Loan Origination System. This module enables seamless third-party integrations with a self-service approach.

## Architecture Overview

The Integration Framework uses a multi-schema approach:
- **`integration` schema**: Core integration tables for API management and connectors
- **`tenant_{id}` schemas**: Tenant-specific connector configurations and execution logs
- Row Level Security (RLS) ensures complete tenant isolation

### Key Design Principles

1. **Self-Service First**: Partners can register, configure, and test integrations independently
2. **AI-Assisted Development**: LLM-powered connector generation from API documentation
3. **Security by Default**: OAuth 2.0, API keys, webhook signatures, and sandboxing
4. **Observability**: Comprehensive logging, metrics, and debugging capabilities
5. **Scalability**: Rate limiting, queuing, and circuit breaker patterns

---

## Integration Schema Tables

### 1. api_clients

Registered API consumers (integration partners, third-party applications).

```sql
CREATE TABLE integration.api_clients (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id),

    -- Client Identity
    client_name                 VARCHAR(255) NOT NULL,
    client_slug                 VARCHAR(100) NOT NULL,
    client_description          TEXT,
    client_type                 VARCHAR(50) NOT NULL DEFAULT 'third_party',

    -- Organization Information
    organization_name           VARCHAR(255),
    organization_website        VARCHAR(500),
    contact_name                VARCHAR(255) NOT NULL,
    contact_email               VARCHAR(255) NOT NULL,
    contact_phone               VARCHAR(50),
    technical_contact_email     VARCHAR(255),

    -- OAuth 2.0 Configuration
    oauth_client_id             VARCHAR(64) UNIQUE NOT NULL,
    oauth_client_secret_hash    VARCHAR(128) NOT NULL,
    oauth_client_secret_prefix  VARCHAR(8) NOT NULL,
    oauth_grant_types           VARCHAR(50)[] NOT NULL DEFAULT '{client_credentials}',
    oauth_redirect_uris         VARCHAR(500)[] DEFAULT '{}',
    oauth_token_endpoint_auth   VARCHAR(50) DEFAULT 'client_secret_post',
    oauth_pkce_required         BOOLEAN DEFAULT FALSE,

    -- Access Configuration
    access_tier                 VARCHAR(50) NOT NULL DEFAULT 'standard',
    max_scopes_allowed          INTEGER DEFAULT 50,
    allowed_ip_ranges           CIDR[] DEFAULT '{}',
    allowed_origins             VARCHAR(500)[] DEFAULT '{}',
    require_ip_allowlist        BOOLEAN DEFAULT FALSE,

    -- Rate Limiting (Client-Level)
    rate_limit_tier             VARCHAR(50) DEFAULT 'standard',
    custom_rate_limit           JSONB,
    burst_allowance_percent     INTEGER DEFAULT 20,

    -- Webhook Configuration (for receiving)
    webhook_url                 VARCHAR(500),
    webhook_secret_hash         VARCHAR(128),
    webhook_secret_prefix       VARCHAR(8),
    webhook_events_subscribed   VARCHAR(100)[] DEFAULT '{}',

    -- Status Management
    status                      VARCHAR(50) NOT NULL DEFAULT 'pending_approval',
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID,

    -- Approval Workflow
    approval_required           BOOLEAN DEFAULT TRUE,
    approved_at                 TIMESTAMPTZ,
    approved_by                 UUID,
    approval_notes              TEXT,

    -- Sandbox Access
    sandbox_enabled             BOOLEAN DEFAULT TRUE,
    production_enabled          BOOLEAN DEFAULT FALSE,
    production_enabled_at       TIMESTAMPTZ,

    -- Usage Tracking
    last_api_call_at            TIMESTAMPTZ,
    total_api_calls             BIGINT DEFAULT 0,
    api_calls_this_month        INTEGER DEFAULT 0,

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,
    tags                        VARCHAR(100)[] DEFAULT '{}',
    logo_url                    VARCHAR(500),

    -- Terms Acceptance
    terms_accepted_at           TIMESTAMPTZ,
    terms_version               VARCHAR(20),
    privacy_policy_accepted     BOOLEAN DEFAULT FALSE,

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID,
    deletion_reason             TEXT,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_api_client_tenant_slug UNIQUE (tenant_id, client_slug),
    CONSTRAINT chk_client_type CHECK (client_type IN (
        'first_party', 'third_party', 'partner', 'internal',
        'vendor', 'financial_institution', 'government'
    )),
    CONSTRAINT chk_client_status CHECK (status IN (
        'pending_approval', 'approved', 'active', 'suspended',
        'revoked', 'expired', 'pending_review'
    )),
    CONSTRAINT chk_access_tier CHECK (access_tier IN (
        'free', 'standard', 'professional', 'enterprise', 'unlimited'
    )),
    CONSTRAINT chk_rate_limit_tier CHECK (rate_limit_tier IN (
        'free', 'standard', 'professional', 'enterprise', 'custom', 'unlimited'
    )),
    CONSTRAINT chk_oauth_grant_types CHECK (oauth_grant_types <@ ARRAY[
        'client_credentials', 'authorization_code', 'refresh_token',
        'password', 'implicit', 'device_code'
    ]::VARCHAR(50)[]),
    CONSTRAINT chk_oauth_token_auth CHECK (oauth_token_endpoint_auth IN (
        'client_secret_basic', 'client_secret_post', 'client_secret_jwt',
        'private_key_jwt', 'none'
    )),
    CONSTRAINT chk_slug_format CHECK (client_slug ~ '^[a-z][a-z0-9_-]*$'),
    CONSTRAINT chk_valid_email CHECK (contact_email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$')
);

-- Indexes
CREATE INDEX idx_api_clients_tenant ON integration.api_clients(tenant_id);
CREATE INDEX idx_api_clients_oauth_client_id ON integration.api_clients(oauth_client_id);
CREATE INDEX idx_api_clients_status ON integration.api_clients(status);
CREATE INDEX idx_api_clients_access_tier ON integration.api_clients(access_tier);
CREATE INDEX idx_api_clients_type ON integration.api_clients(client_type);
CREATE INDEX idx_api_clients_slug ON integration.api_clients(tenant_id, client_slug);
CREATE INDEX idx_api_clients_contact_email ON integration.api_clients(contact_email);
CREATE INDEX idx_api_clients_created_at ON integration.api_clients(created_at);
CREATE INDEX idx_api_clients_last_call ON integration.api_clients(last_api_call_at DESC NULLS LAST);
CREATE INDEX idx_api_clients_tags ON integration.api_clients USING GIN(tags);
CREATE INDEX idx_api_clients_metadata ON integration.api_clients USING GIN(metadata jsonb_path_ops);
CREATE INDEX idx_api_clients_active ON integration.api_clients(tenant_id, status)
    WHERE status = 'active' AND deleted_at IS NULL;

-- Partial index for pending approvals
CREATE INDEX idx_api_clients_pending_approval ON integration.api_clients(tenant_id, created_at)
    WHERE status = 'pending_approval';

-- Trigger for updated_at
CREATE TRIGGER trg_api_clients_updated_at
    BEFORE UPDATE ON integration.api_clients
    FOR EACH ROW
    EXECUTE FUNCTION integration.update_timestamp();

-- Trigger for version increment
CREATE TRIGGER trg_api_clients_version
    BEFORE UPDATE ON integration.api_clients
    FOR EACH ROW
    EXECUTE FUNCTION integration.increment_version();
```

### 2. api_keys

API keys for authentication (separate from OAuth clients for simple integrations).

```sql
CREATE TABLE integration.api_keys (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id),
    api_client_id               UUID REFERENCES integration.api_clients(id),

    -- Key Identity
    key_name                    VARCHAR(255) NOT NULL,
    key_description             TEXT,
    key_prefix                  VARCHAR(12) NOT NULL,
    key_hash                    VARCHAR(128) NOT NULL,
    key_fingerprint             VARCHAR(64) NOT NULL,

    -- Key Type
    key_type                    VARCHAR(50) NOT NULL DEFAULT 'standard',
    key_format                  VARCHAR(20) NOT NULL DEFAULT 'los_v1',

    -- Associated User (for user-bound keys)
    user_id                     UUID,

    -- Environment
    environment                 VARCHAR(20) NOT NULL DEFAULT 'production',

    -- Scope & Permissions
    granted_scopes              VARCHAR(200)[] NOT NULL DEFAULT '{}',
    scope_restrictions          JSONB DEFAULT '{}'::jsonb,
    resource_restrictions       JSONB DEFAULT '{}'::jsonb,

    -- IP & Origin Restrictions
    allowed_ip_ranges           CIDR[] DEFAULT '{}',
    allowed_origins             VARCHAR(500)[] DEFAULT '{}',
    enforce_ip_restriction      BOOLEAN DEFAULT FALSE,

    -- Rate Limiting
    rate_limit_per_second       INTEGER,
    rate_limit_per_minute       INTEGER DEFAULT 60,
    rate_limit_per_hour         INTEGER DEFAULT 1000,
    rate_limit_per_day          INTEGER DEFAULT 10000,
    burst_limit                 INTEGER,

    -- Validity Period
    valid_from                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at                  TIMESTAMPTZ,
    never_expires               BOOLEAN DEFAULT FALSE,

    -- Usage Tracking
    last_used_at                TIMESTAMPTZ,
    last_used_ip                INET,
    last_used_user_agent        TEXT,
    last_used_endpoint          VARCHAR(500),
    total_usage_count           BIGINT DEFAULT 0,
    usage_count_today           INTEGER DEFAULT 0,
    usage_count_this_month      BIGINT DEFAULT 0,
    usage_reset_at              TIMESTAMPTZ,

    -- Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'active',
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID,

    -- Rotation
    rotation_scheduled_at       TIMESTAMPTZ,
    rotated_from_key_id         UUID REFERENCES integration.api_keys(id),
    rotation_grace_period_hours INTEGER DEFAULT 24,

    -- Revocation
    revoked_at                  TIMESTAMPTZ,
    revoked_by                  UUID,
    revoke_reason               TEXT,

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,
    tags                        VARCHAR(100)[] DEFAULT '{}',

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_api_key_prefix UNIQUE (key_prefix),
    CONSTRAINT uq_api_key_hash UNIQUE (key_hash),
    CONSTRAINT uq_api_key_fingerprint UNIQUE (key_fingerprint),
    CONSTRAINT uq_api_key_tenant_name UNIQUE (tenant_id, key_name, environment),
    CONSTRAINT chk_key_type CHECK (key_type IN (
        'standard', 'read_only', 'write_only', 'admin', 'service',
        'webhook', 'temporary', 'sandbox'
    )),
    CONSTRAINT chk_key_format CHECK (key_format IN (
        'los_v1', 'los_v2', 'jwt', 'opaque'
    )),
    CONSTRAINT chk_environment CHECK (environment IN (
        'sandbox', 'staging', 'production'
    )),
    CONSTRAINT chk_key_status CHECK (status IN (
        'active', 'inactive', 'expired', 'revoked', 'rotating', 'suspended'
    )),
    CONSTRAINT chk_key_prefix_format CHECK (key_prefix ~ '^los_[a-z0-9]{6,8}$'),
    CONSTRAINT chk_expiry_logic CHECK (
        never_expires = TRUE OR expires_at IS NOT NULL
    )
);

-- Indexes
CREATE INDEX idx_api_keys_tenant ON integration.api_keys(tenant_id);
CREATE INDEX idx_api_keys_client ON integration.api_keys(api_client_id);
CREATE INDEX idx_api_keys_user ON integration.api_keys(user_id) WHERE user_id IS NOT NULL;
CREATE INDEX idx_api_keys_prefix ON integration.api_keys(key_prefix);
CREATE INDEX idx_api_keys_hash ON integration.api_keys(key_hash);
CREATE INDEX idx_api_keys_fingerprint ON integration.api_keys(key_fingerprint);
CREATE INDEX idx_api_keys_status ON integration.api_keys(status);
CREATE INDEX idx_api_keys_environment ON integration.api_keys(tenant_id, environment);
CREATE INDEX idx_api_keys_expires_at ON integration.api_keys(expires_at)
    WHERE expires_at IS NOT NULL AND status = 'active';
CREATE INDEX idx_api_keys_last_used ON integration.api_keys(last_used_at DESC NULLS LAST);
CREATE INDEX idx_api_keys_rotation ON integration.api_keys(rotation_scheduled_at)
    WHERE rotation_scheduled_at IS NOT NULL;
CREATE INDEX idx_api_keys_scopes ON integration.api_keys USING GIN(granted_scopes);
CREATE INDEX idx_api_keys_active ON integration.api_keys(tenant_id)
    WHERE status = 'active' AND (never_expires = TRUE OR expires_at > NOW());

-- Trigger for updated_at
CREATE TRIGGER trg_api_keys_updated_at
    BEFORE UPDATE ON integration.api_keys
    FOR EACH ROW
    EXECUTE FUNCTION integration.update_timestamp();

-- API Key Format Documentation:
-- Format: los_{env_char}{random_7}__{secret_40}
-- Example: los_p7k8m2n3__a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0
-- key_prefix: los_p7k8m2n3 (first 12 characters, stored and displayed)
-- key_hash: SHA-256(full_key) (stored for validation)
-- key_fingerprint: SHA-256(key_hash) (for audit trails without exposing hash)
```

### 3. api_scopes

Defines available API scopes and their permissions.

```sql
CREATE TABLE integration.api_scopes (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Scope Definition
    scope_name                  VARCHAR(200) NOT NULL UNIQUE,
    scope_slug                  VARCHAR(100) NOT NULL UNIQUE,
    scope_description           TEXT NOT NULL,
    scope_category              VARCHAR(100) NOT NULL,

    -- Module Association
    module_name                 VARCHAR(100) NOT NULL,
    resource_type               VARCHAR(100) NOT NULL,

    -- Permissions Granted
    allowed_actions             VARCHAR(50)[] NOT NULL DEFAULT '{}',
    allowed_fields              VARCHAR(200)[] DEFAULT NULL,
    restricted_fields           VARCHAR(200)[] DEFAULT '{}',

    -- Scope Hierarchy
    parent_scope_id             UUID REFERENCES integration.api_scopes(id),
    hierarchy_level             INTEGER NOT NULL DEFAULT 0,
    includes_child_scopes       BOOLEAN DEFAULT FALSE,

    -- Access Requirements
    minimum_access_tier         VARCHAR(50) NOT NULL DEFAULT 'standard',
    requires_approval           BOOLEAN DEFAULT FALSE,
    requires_mfa                BOOLEAN DEFAULT FALSE,
    requires_contract           BOOLEAN DEFAULT FALSE,

    -- Rate Limiting Multiplier
    rate_limit_multiplier       DECIMAL(5,2) DEFAULT 1.00,

    -- Data Classification
    data_sensitivity_level      VARCHAR(50) DEFAULT 'standard',
    pii_access                  BOOLEAN DEFAULT FALSE,
    financial_data_access       BOOLEAN DEFAULT FALSE,

    -- Compliance
    compliance_tags             VARCHAR(100)[] DEFAULT '{}',
    audit_all_access            BOOLEAN DEFAULT FALSE,

    -- Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'active',
    deprecated_at               TIMESTAMPTZ,
    deprecated_replacement      VARCHAR(200),
    sunset_date                 DATE,

    -- Documentation
    documentation_url           VARCHAR(500),
    example_usage               TEXT,

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_scope_category CHECK (scope_category IN (
        'read', 'write', 'delete', 'admin', 'webhook', 'report',
        'integration', 'compliance', 'financial'
    )),
    CONSTRAINT chk_allowed_actions CHECK (allowed_actions <@ ARRAY[
        'create', 'read', 'update', 'delete', 'list', 'search',
        'export', 'import', 'approve', 'reject', 'execute', 'subscribe'
    ]::VARCHAR(50)[]),
    CONSTRAINT chk_data_sensitivity CHECK (data_sensitivity_level IN (
        'public', 'standard', 'confidential', 'restricted', 'highly_restricted'
    )),
    CONSTRAINT chk_scope_status CHECK (status IN (
        'active', 'deprecated', 'sunset', 'disabled'
    )),
    CONSTRAINT chk_scope_slug_format CHECK (scope_slug ~ '^[a-z][a-z0-9:_.-]+$'),
    CONSTRAINT chk_no_self_parent CHECK (id != parent_scope_id)
);

-- Indexes
CREATE INDEX idx_api_scopes_name ON integration.api_scopes(scope_name);
CREATE INDEX idx_api_scopes_slug ON integration.api_scopes(scope_slug);
CREATE INDEX idx_api_scopes_category ON integration.api_scopes(scope_category);
CREATE INDEX idx_api_scopes_module ON integration.api_scopes(module_name);
CREATE INDEX idx_api_scopes_resource ON integration.api_scopes(resource_type);
CREATE INDEX idx_api_scopes_parent ON integration.api_scopes(parent_scope_id)
    WHERE parent_scope_id IS NOT NULL;
CREATE INDEX idx_api_scopes_status ON integration.api_scopes(status);
CREATE INDEX idx_api_scopes_tier ON integration.api_scopes(minimum_access_tier);
CREATE INDEX idx_api_scopes_active ON integration.api_scopes(scope_slug)
    WHERE status = 'active';
CREATE INDEX idx_api_scopes_pii ON integration.api_scopes(scope_slug)
    WHERE pii_access = TRUE;

-- Trigger for updated_at
CREATE TRIGGER trg_api_scopes_updated_at
    BEFORE UPDATE ON integration.api_scopes
    FOR EACH ROW
    EXECUTE FUNCTION integration.update_timestamp();

-- Sample Scope Naming Convention:
-- {module}:{resource}.{action}
-- Examples:
--   loans:applications.read
--   loans:applications.write
--   borrowers:profiles.read
--   documents:files.upload
--   webhooks:subscriptions.manage
--   admin:tenants.read
```

### 4. api_rate_limits

Rate limiting configurations and tiers.

```sql
CREATE TABLE integration.api_rate_limits (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Rate Limit Identity
    rate_limit_name             VARCHAR(100) NOT NULL,
    rate_limit_slug             VARCHAR(100) NOT NULL UNIQUE,
    rate_limit_description      TEXT,

    -- Tier (can be associated with access tiers)
    tier_name                   VARCHAR(50) NOT NULL,
    tier_priority               INTEGER NOT NULL DEFAULT 5,

    -- Global Limits
    requests_per_second         INTEGER,
    requests_per_minute         INTEGER NOT NULL,
    requests_per_hour           INTEGER NOT NULL,
    requests_per_day            INTEGER NOT NULL,
    requests_per_month          BIGINT,

    -- Concurrent Limits
    max_concurrent_requests     INTEGER DEFAULT 50,
    max_connections_per_ip      INTEGER DEFAULT 10,

    -- Burst Configuration
    burst_size                  INTEGER,
    burst_window_seconds        INTEGER DEFAULT 1,
    burst_recovery_rate         DECIMAL(10,2),

    -- Endpoint-Specific Overrides (JSONB)
    endpoint_overrides          JSONB DEFAULT '{}'::jsonb,

    -- Operation-Specific Limits
    read_operations_multiplier  DECIMAL(5,2) DEFAULT 1.0,
    write_operations_multiplier DECIMAL(5,2) DEFAULT 0.5,
    bulk_operations_multiplier  DECIMAL(5,2) DEFAULT 0.1,

    -- Throttling Behavior
    throttle_strategy           VARCHAR(50) NOT NULL DEFAULT 'sliding_window',
    throttle_action             VARCHAR(50) NOT NULL DEFAULT 'reject',
    retry_after_strategy        VARCHAR(50) DEFAULT 'exponential',
    base_retry_after_seconds    INTEGER DEFAULT 60,
    max_retry_after_seconds     INTEGER DEFAULT 3600,

    -- Degradation Settings
    soft_limit_percent          INTEGER DEFAULT 80,
    soft_limit_action           VARCHAR(50) DEFAULT 'warn',

    -- Cost-Based Limiting
    daily_cost_limit            DECIMAL(10,2),
    monthly_cost_limit          DECIMAL(10,2),
    cost_per_request            DECIMAL(10,6) DEFAULT 0.0001,

    -- Headers Configuration
    include_rate_limit_headers  BOOLEAN DEFAULT TRUE,
    custom_headers              JSONB DEFAULT '{}'::jsonb,

    -- Status
    is_active                   BOOLEAN DEFAULT TRUE,
    is_default                  BOOLEAN DEFAULT FALSE,

    -- Effective Dates
    effective_from              TIMESTAMPTZ DEFAULT NOW(),
    effective_to                TIMESTAMPTZ,

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_tier_name CHECK (tier_name IN (
        'free', 'standard', 'professional', 'enterprise', 'unlimited', 'custom'
    )),
    CONSTRAINT chk_throttle_strategy CHECK (throttle_strategy IN (
        'fixed_window', 'sliding_window', 'token_bucket', 'leaky_bucket',
        'sliding_log', 'adaptive'
    )),
    CONSTRAINT chk_throttle_action CHECK (throttle_action IN (
        'reject', 'queue', 'delay', 'degrade', 'circuit_break'
    )),
    CONSTRAINT chk_retry_after_strategy CHECK (retry_after_strategy IN (
        'fixed', 'linear', 'exponential', 'adaptive'
    )),
    CONSTRAINT chk_soft_limit_action CHECK (soft_limit_action IN (
        'none', 'warn', 'log', 'notify', 'degrade'
    )),
    CONSTRAINT chk_tier_priority CHECK (tier_priority BETWEEN 1 AND 10),
    CONSTRAINT chk_soft_limit_percent CHECK (soft_limit_percent BETWEEN 50 AND 100)
);

-- Indexes
CREATE INDEX idx_api_rate_limits_tier ON integration.api_rate_limits(tier_name);
CREATE INDEX idx_api_rate_limits_slug ON integration.api_rate_limits(rate_limit_slug);
CREATE INDEX idx_api_rate_limits_active ON integration.api_rate_limits(is_active)
    WHERE is_active = TRUE;
CREATE INDEX idx_api_rate_limits_default ON integration.api_rate_limits(tier_name)
    WHERE is_default = TRUE;
CREATE INDEX idx_api_rate_limits_effective ON integration.api_rate_limits(effective_from, effective_to);

-- Trigger for updated_at
CREATE TRIGGER trg_api_rate_limits_updated_at
    BEFORE UPDATE ON integration.api_rate_limits
    FOR EACH ROW
    EXECUTE FUNCTION integration.update_timestamp();

-- Endpoint Overrides JSONB Schema:
-- {
--   "/v1/applications/*": {
--     "requests_per_minute": 30,
--     "requests_per_hour": 500
--   },
--   "/v1/documents/upload": {
--     "requests_per_minute": 10,
--     "max_concurrent": 3
--   }
-- }
```

### 5. api_usage_logs

Comprehensive API usage logging for analytics and debugging.

```sql
CREATE TABLE integration.api_usage_logs (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL,

    -- Request Identity
    request_id                  UUID NOT NULL,
    correlation_id              UUID,
    trace_id                    VARCHAR(64),
    span_id                     VARCHAR(32),

    -- Client Information
    api_client_id               UUID,
    api_key_id                  UUID,
    user_id                     UUID,
    oauth_token_id              UUID,

    -- Request Details
    http_method                 VARCHAR(10) NOT NULL,
    endpoint_path               VARCHAR(500) NOT NULL,
    endpoint_pattern            VARCHAR(500),
    query_parameters            JSONB DEFAULT '{}'::jsonb,
    request_headers             JSONB DEFAULT '{}'::jsonb,
    request_body_size_bytes     INTEGER,
    request_content_type        VARCHAR(100),

    -- API Version
    api_version                 VARCHAR(20) NOT NULL,
    api_version_deprecated      BOOLEAN DEFAULT FALSE,

    -- Authentication
    auth_type                   VARCHAR(50) NOT NULL,
    auth_scopes_used            VARCHAR(200)[] DEFAULT '{}',
    auth_scopes_required        VARCHAR(200)[] DEFAULT '{}',

    -- Response Details
    http_status_code            INTEGER NOT NULL,
    response_body_size_bytes    INTEGER,
    response_content_type       VARCHAR(100),
    error_code                  VARCHAR(100),
    error_message               TEXT,
    error_details               JSONB,

    -- Timing
    request_started_at          TIMESTAMPTZ NOT NULL,
    request_completed_at        TIMESTAMPTZ NOT NULL,
    total_duration_ms           INTEGER NOT NULL,
    auth_duration_ms            INTEGER,
    processing_duration_ms      INTEGER,
    db_query_duration_ms        INTEGER,
    external_call_duration_ms   INTEGER,

    -- Rate Limiting
    rate_limit_tier             VARCHAR(50),
    rate_limit_remaining        INTEGER,
    rate_limit_reset_at         TIMESTAMPTZ,
    rate_limited                BOOLEAN DEFAULT FALSE,
    throttled                   BOOLEAN DEFAULT FALSE,

    -- Client Context
    client_ip                   INET NOT NULL,
    client_ip_country           CHAR(2),
    client_ip_region            VARCHAR(100),
    client_ip_city              VARCHAR(100),
    client_user_agent           TEXT,
    client_device_type          VARCHAR(50),
    client_sdk_name             VARCHAR(100),
    client_sdk_version          VARCHAR(50),

    -- Environment
    environment                 VARCHAR(20) NOT NULL,
    server_region               VARCHAR(50),
    server_instance_id          VARCHAR(100),

    -- Resource Access
    resource_type               VARCHAR(100),
    resource_id                 UUID,
    resource_action             VARCHAR(50),
    resources_accessed_count    INTEGER DEFAULT 1,

    -- Data Sensitivity
    pii_accessed                BOOLEAN DEFAULT FALSE,
    financial_data_accessed     BOOLEAN DEFAULT FALSE,
    audit_required              BOOLEAN DEFAULT FALSE,

    -- Cost Attribution
    compute_cost_units          DECIMAL(10,6),
    storage_cost_units          DECIMAL(10,6),
    external_call_cost_units    DECIMAL(10,6),

    -- Quality Metrics
    cache_hit                   BOOLEAN DEFAULT FALSE,
    retried                     BOOLEAN DEFAULT FALSE,
    retry_count                 INTEGER DEFAULT 0,

    -- Request Flags
    is_internal                 BOOLEAN DEFAULT FALSE,
    is_test                     BOOLEAN DEFAULT FALSE,
    is_replay                   BOOLEAN DEFAULT FALSE,
    is_synthetic                BOOLEAN DEFAULT FALSE,

    -- Metadata
    custom_attributes           JSONB DEFAULT '{}'::jsonb,

    -- Partition Key
    logged_at                   TIMESTAMPTZ NOT NULL DEFAULT NOW()

) PARTITION BY RANGE (logged_at);

-- Create monthly partitions
CREATE TABLE integration.api_usage_logs_y2024m01 PARTITION OF integration.api_usage_logs
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
CREATE TABLE integration.api_usage_logs_y2024m02 PARTITION OF integration.api_usage_logs
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
-- Additional partitions created via automation

-- Indexes (created on each partition)
CREATE INDEX idx_api_usage_logs_tenant ON integration.api_usage_logs(tenant_id);
CREATE INDEX idx_api_usage_logs_request_id ON integration.api_usage_logs(request_id);
CREATE INDEX idx_api_usage_logs_correlation ON integration.api_usage_logs(correlation_id)
    WHERE correlation_id IS NOT NULL;
CREATE INDEX idx_api_usage_logs_client ON integration.api_usage_logs(api_client_id)
    WHERE api_client_id IS NOT NULL;
CREATE INDEX idx_api_usage_logs_key ON integration.api_usage_logs(api_key_id)
    WHERE api_key_id IS NOT NULL;
CREATE INDEX idx_api_usage_logs_user ON integration.api_usage_logs(user_id)
    WHERE user_id IS NOT NULL;
CREATE INDEX idx_api_usage_logs_endpoint ON integration.api_usage_logs(endpoint_pattern);
CREATE INDEX idx_api_usage_logs_status ON integration.api_usage_logs(http_status_code);
CREATE INDEX idx_api_usage_logs_logged_at ON integration.api_usage_logs(logged_at);
CREATE INDEX idx_api_usage_logs_errors ON integration.api_usage_logs(tenant_id, logged_at)
    WHERE http_status_code >= 400;
CREATE INDEX idx_api_usage_logs_rate_limited ON integration.api_usage_logs(tenant_id, logged_at)
    WHERE rate_limited = TRUE;
CREATE INDEX idx_api_usage_logs_slow ON integration.api_usage_logs(tenant_id, total_duration_ms)
    WHERE total_duration_ms > 5000;
CREATE INDEX idx_api_usage_logs_ip ON integration.api_usage_logs(client_ip);
CREATE INDEX idx_api_usage_logs_pii ON integration.api_usage_logs(tenant_id, logged_at)
    WHERE pii_accessed = TRUE;
CREATE INDEX idx_api_usage_logs_resource ON integration.api_usage_logs(resource_type, resource_id)
    WHERE resource_id IS NOT NULL;
CREATE INDEX idx_api_usage_logs_custom ON integration.api_usage_logs USING GIN(custom_attributes jsonb_path_ops);

-- Constraints
ALTER TABLE integration.api_usage_logs ADD CONSTRAINT chk_auth_type
    CHECK (auth_type IN (
        'api_key', 'oauth_bearer', 'oauth_client_credentials',
        'jwt', 'basic', 'none', 'internal'
    ));
ALTER TABLE integration.api_usage_logs ADD CONSTRAINT chk_usage_environment
    CHECK (environment IN ('sandbox', 'staging', 'production'));
ALTER TABLE integration.api_usage_logs ADD CONSTRAINT chk_http_method
    CHECK (http_method IN ('GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'HEAD', 'OPTIONS'));
```

### 6. webhook_subscriptions

Webhook subscription management.

```sql
CREATE TABLE integration.webhook_subscriptions (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id),
    api_client_id               UUID REFERENCES integration.api_clients(id),

    -- Subscription Identity
    subscription_name           VARCHAR(255) NOT NULL,
    subscription_description    TEXT,

    -- Target Configuration
    target_url                  VARCHAR(2000) NOT NULL,
    target_method               VARCHAR(10) NOT NULL DEFAULT 'POST',

    -- Events
    event_types                 VARCHAR(200)[] NOT NULL,
    event_filters               JSONB DEFAULT '{}'::jsonb,
    filter_mode                 VARCHAR(20) DEFAULT 'include',

    -- Authentication
    auth_type                   VARCHAR(50) NOT NULL DEFAULT 'hmac_sha256',
    auth_secret_hash            VARCHAR(128),
    auth_secret_prefix          VARCHAR(8),
    auth_header_name            VARCHAR(100) DEFAULT 'X-Webhook-Signature',
    auth_additional_headers     JSONB DEFAULT '{}'::jsonb,

    -- OAuth Authentication (for OAuth-protected webhooks)
    oauth_token_url             VARCHAR(500),
    oauth_client_id             VARCHAR(255),
    oauth_client_secret_enc     BYTEA,
    oauth_scopes                VARCHAR(200)[] DEFAULT '{}',

    -- Custom Headers
    custom_headers              JSONB DEFAULT '{}'::jsonb,

    -- Payload Configuration
    payload_format              VARCHAR(50) DEFAULT 'json',
    payload_version             VARCHAR(20) DEFAULT 'v1',
    payload_template            TEXT,
    include_full_resource       BOOLEAN DEFAULT TRUE,
    include_previous_state      BOOLEAN DEFAULT FALSE,

    -- Delivery Configuration
    max_retries                 INTEGER NOT NULL DEFAULT 5,
    retry_strategy              VARCHAR(50) DEFAULT 'exponential',
    initial_retry_delay_seconds INTEGER DEFAULT 30,
    max_retry_delay_seconds     INTEGER DEFAULT 3600,
    timeout_seconds             INTEGER DEFAULT 30,

    -- Batching
    batch_enabled               BOOLEAN DEFAULT FALSE,
    batch_max_size              INTEGER DEFAULT 100,
    batch_max_wait_seconds      INTEGER DEFAULT 60,

    -- Rate Limiting
    rate_limit_per_minute       INTEGER DEFAULT 100,
    rate_limit_per_hour         INTEGER DEFAULT 1000,
    concurrent_delivery_limit   INTEGER DEFAULT 10,

    -- Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'active',
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID,

    -- Health Tracking
    health_status               VARCHAR(50) DEFAULT 'healthy',
    consecutive_failures        INTEGER DEFAULT 0,
    last_failure_at             TIMESTAMPTZ,
    last_failure_reason         TEXT,
    failure_count_24h           INTEGER DEFAULT 0,
    success_count_24h           INTEGER DEFAULT 0,

    -- Circuit Breaker
    circuit_breaker_enabled     BOOLEAN DEFAULT TRUE,
    circuit_breaker_threshold   INTEGER DEFAULT 10,
    circuit_breaker_timeout_sec INTEGER DEFAULT 300,
    circuit_open_at             TIMESTAMPTZ,
    circuit_half_open_at        TIMESTAMPTZ,

    -- Delivery Statistics
    total_deliveries            BIGINT DEFAULT 0,
    successful_deliveries       BIGINT DEFAULT 0,
    failed_deliveries           BIGINT DEFAULT 0,
    last_delivery_at            TIMESTAMPTZ,
    last_successful_delivery_at TIMESTAMPTZ,
    avg_delivery_time_ms        INTEGER,

    -- Testing
    is_test_mode                BOOLEAN DEFAULT FALSE,
    test_events_only            BOOLEAN DEFAULT FALSE,

    -- Environment
    environment                 VARCHAR(20) NOT NULL DEFAULT 'production',

    -- Expiration
    expires_at                  TIMESTAMPTZ,

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,
    tags                        VARCHAR(100)[] DEFAULT '{}',

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_webhook_subscription_name UNIQUE (tenant_id, subscription_name),
    CONSTRAINT chk_target_method CHECK (target_method IN ('POST', 'PUT', 'PATCH')),
    CONSTRAINT chk_webhook_auth_type CHECK (auth_type IN (
        'none', 'hmac_sha256', 'hmac_sha512', 'basic', 'bearer',
        'oauth2', 'api_key', 'custom'
    )),
    CONSTRAINT chk_webhook_filter_mode CHECK (filter_mode IN ('include', 'exclude')),
    CONSTRAINT chk_webhook_payload_format CHECK (payload_format IN (
        'json', 'xml', 'form_urlencoded', 'custom'
    )),
    CONSTRAINT chk_webhook_retry_strategy CHECK (retry_strategy IN (
        'none', 'fixed', 'linear', 'exponential', 'fibonacci'
    )),
    CONSTRAINT chk_webhook_status CHECK (status IN (
        'active', 'paused', 'disabled', 'expired', 'suspended', 'pending_verification'
    )),
    CONSTRAINT chk_webhook_health CHECK (health_status IN (
        'healthy', 'degraded', 'unhealthy', 'unknown', 'circuit_open'
    )),
    CONSTRAINT chk_webhook_environment CHECK (environment IN (
        'sandbox', 'staging', 'production'
    )),
    CONSTRAINT chk_webhook_url CHECK (target_url ~ '^https?://'),
    CONSTRAINT chk_webhook_events_not_empty CHECK (array_length(event_types, 1) > 0)
);

-- Indexes
CREATE INDEX idx_webhook_subs_tenant ON integration.webhook_subscriptions(tenant_id);
CREATE INDEX idx_webhook_subs_client ON integration.webhook_subscriptions(api_client_id);
CREATE INDEX idx_webhook_subs_status ON integration.webhook_subscriptions(status);
CREATE INDEX idx_webhook_subs_health ON integration.webhook_subscriptions(health_status);
CREATE INDEX idx_webhook_subs_events ON integration.webhook_subscriptions USING GIN(event_types);
CREATE INDEX idx_webhook_subs_environment ON integration.webhook_subscriptions(tenant_id, environment);
CREATE INDEX idx_webhook_subs_active ON integration.webhook_subscriptions(tenant_id)
    WHERE status = 'active' AND deleted_at IS NULL;
CREATE INDEX idx_webhook_subs_circuit_open ON integration.webhook_subscriptions(circuit_open_at)
    WHERE circuit_open_at IS NOT NULL;
CREATE INDEX idx_webhook_subs_expires ON integration.webhook_subscriptions(expires_at)
    WHERE expires_at IS NOT NULL;
CREATE INDEX idx_webhook_subs_unhealthy ON integration.webhook_subscriptions(tenant_id, health_status)
    WHERE health_status IN ('degraded', 'unhealthy', 'circuit_open');
CREATE INDEX idx_webhook_subs_tags ON integration.webhook_subscriptions USING GIN(tags);

-- Trigger for updated_at
CREATE TRIGGER trg_webhook_subs_updated_at
    BEFORE UPDATE ON integration.webhook_subscriptions
    FOR EACH ROW
    EXECUTE FUNCTION integration.update_timestamp();

-- Event Filters JSONB Schema:
-- {
--   "application_id": ["uuid1", "uuid2"],
--   "loan_type": ["conventional", "fha"],
--   "status": ["approved", "funded"],
--   "amount_min": 100000,
--   "amount_max": 500000
-- }
```

### 7. webhook_events

Queued webhook events awaiting delivery.

```sql
CREATE TABLE integration.webhook_events (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL,
    subscription_id             UUID NOT NULL,

    -- Event Identity
    event_id                    UUID NOT NULL,
    event_type                  VARCHAR(200) NOT NULL,
    event_version               VARCHAR(20) DEFAULT 'v1',

    -- Source Information
    source_service              VARCHAR(100) NOT NULL,
    source_request_id           UUID,
    correlation_id              UUID,

    -- Event Data
    resource_type               VARCHAR(100) NOT NULL,
    resource_id                 UUID,
    resource_snapshot           JSONB NOT NULL,
    previous_snapshot           JSONB,
    changed_fields              VARCHAR(200)[] DEFAULT '{}',

    -- Computed Payload
    payload                     JSONB NOT NULL,
    payload_hash                VARCHAR(64) NOT NULL,
    payload_size_bytes          INTEGER NOT NULL,

    -- Processing Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'pending',
    priority                    INTEGER DEFAULT 5,

    -- Scheduling
    scheduled_for               TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    process_after               TIMESTAMPTZ,
    expires_at                  TIMESTAMPTZ,

    -- Delivery Attempts
    attempt_count               INTEGER DEFAULT 0,
    max_attempts                INTEGER NOT NULL,
    next_attempt_at             TIMESTAMPTZ,
    last_attempt_at             TIMESTAMPTZ,

    -- Batch Information
    batch_id                    UUID,
    batch_sequence              INTEGER,

    -- Error Information
    last_error_code             VARCHAR(100),
    last_error_message          TEXT,
    last_http_status            INTEGER,

    -- Idempotency
    idempotency_key             VARCHAR(255) NOT NULL,

    -- Timing
    event_occurred_at           TIMESTAMPTZ NOT NULL,
    event_received_at           TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processing_started_at       TIMESTAMPTZ,
    processing_completed_at     TIMESTAMPTZ,

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,

    -- Constraints
    CONSTRAINT uq_webhook_event_idempotency UNIQUE (subscription_id, idempotency_key),
    CONSTRAINT chk_webhook_event_status CHECK (status IN (
        'pending', 'processing', 'delivered', 'failed',
        'expired', 'cancelled', 'skipped', 'dead_letter'
    )),
    CONSTRAINT chk_webhook_event_priority CHECK (priority BETWEEN 1 AND 10)
) PARTITION BY RANGE (event_received_at);

-- Create monthly partitions
CREATE TABLE integration.webhook_events_y2024m01 PARTITION OF integration.webhook_events
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
CREATE TABLE integration.webhook_events_y2024m02 PARTITION OF integration.webhook_events
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
-- Additional partitions created via automation

-- Indexes
CREATE INDEX idx_webhook_events_tenant ON integration.webhook_events(tenant_id);
CREATE INDEX idx_webhook_events_subscription ON integration.webhook_events(subscription_id);
CREATE INDEX idx_webhook_events_event_id ON integration.webhook_events(event_id);
CREATE INDEX idx_webhook_events_status ON integration.webhook_events(status);
CREATE INDEX idx_webhook_events_pending ON integration.webhook_events(scheduled_for, priority)
    WHERE status = 'pending';
CREATE INDEX idx_webhook_events_retry ON integration.webhook_events(next_attempt_at)
    WHERE status = 'pending' AND attempt_count > 0;
CREATE INDEX idx_webhook_events_correlation ON integration.webhook_events(correlation_id)
    WHERE correlation_id IS NOT NULL;
CREATE INDEX idx_webhook_events_batch ON integration.webhook_events(batch_id)
    WHERE batch_id IS NOT NULL;
CREATE INDEX idx_webhook_events_resource ON integration.webhook_events(resource_type, resource_id);
CREATE INDEX idx_webhook_events_received ON integration.webhook_events(event_received_at);
CREATE INDEX idx_webhook_events_type ON integration.webhook_events(event_type);
CREATE INDEX idx_webhook_events_dead_letter ON integration.webhook_events(tenant_id, event_received_at)
    WHERE status = 'dead_letter';
```

### 8. webhook_deliveries

Webhook delivery attempt history.

```sql
CREATE TABLE integration.webhook_deliveries (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL,
    subscription_id             UUID NOT NULL,
    event_id                    UUID NOT NULL,

    -- Attempt Information
    attempt_number              INTEGER NOT NULL,

    -- Request Details
    request_url                 VARCHAR(2000) NOT NULL,
    request_method              VARCHAR(10) NOT NULL,
    request_headers             JSONB NOT NULL,
    request_body_hash           VARCHAR(64) NOT NULL,
    request_body_size_bytes     INTEGER NOT NULL,

    -- Response Details
    response_status_code        INTEGER,
    response_headers            JSONB,
    response_body               TEXT,
    response_body_size_bytes    INTEGER,

    -- Timing
    started_at                  TIMESTAMPTZ NOT NULL,
    completed_at                TIMESTAMPTZ,
    duration_ms                 INTEGER,

    -- DNS & Connection
    dns_lookup_ms               INTEGER,
    connection_ms               INTEGER,
    tls_handshake_ms            INTEGER,
    time_to_first_byte_ms       INTEGER,

    -- Result
    delivery_status             VARCHAR(50) NOT NULL,
    error_type                  VARCHAR(100),
    error_message               TEXT,
    error_code                  VARCHAR(50),

    -- Retry Information
    will_retry                  BOOLEAN DEFAULT FALSE,
    next_retry_at               TIMESTAMPTZ,
    retry_reason                TEXT,

    -- Server Information
    server_ip                   INET,
    server_region               VARCHAR(50),
    worker_id                   VARCHAR(100),

    -- Verification
    signature_sent              VARCHAR(256),

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,

    -- Partition Key
    delivered_at                TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Constraints
    CONSTRAINT chk_delivery_status CHECK (delivery_status IN (
        'pending', 'in_progress', 'delivered', 'failed',
        'timeout', 'connection_error', 'ssl_error', 'dns_error',
        'invalid_response', 'rate_limited', 'cancelled'
    )),
    CONSTRAINT chk_delivery_error_type CHECK (error_type IS NULL OR error_type IN (
        'connection_refused', 'connection_timeout', 'read_timeout',
        'dns_failure', 'ssl_certificate_error', 'ssl_handshake_error',
        'too_many_redirects', 'invalid_url', 'server_error',
        'client_error', 'rate_limited', 'cancelled', 'unknown'
    ))
) PARTITION BY RANGE (delivered_at);

-- Create monthly partitions
CREATE TABLE integration.webhook_deliveries_y2024m01 PARTITION OF integration.webhook_deliveries
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
CREATE TABLE integration.webhook_deliveries_y2024m02 PARTITION OF integration.webhook_deliveries
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
-- Additional partitions created via automation

-- Indexes
CREATE INDEX idx_webhook_deliveries_tenant ON integration.webhook_deliveries(tenant_id);
CREATE INDEX idx_webhook_deliveries_subscription ON integration.webhook_deliveries(subscription_id);
CREATE INDEX idx_webhook_deliveries_event ON integration.webhook_deliveries(event_id);
CREATE INDEX idx_webhook_deliveries_status ON integration.webhook_deliveries(delivery_status);
CREATE INDEX idx_webhook_deliveries_delivered_at ON integration.webhook_deliveries(delivered_at);
CREATE INDEX idx_webhook_deliveries_failed ON integration.webhook_deliveries(subscription_id, delivered_at)
    WHERE delivery_status NOT IN ('delivered', 'pending', 'in_progress');
CREATE INDEX idx_webhook_deliveries_retry ON integration.webhook_deliveries(next_retry_at)
    WHERE will_retry = TRUE;
CREATE INDEX idx_webhook_deliveries_slow ON integration.webhook_deliveries(subscription_id, duration_ms)
    WHERE duration_ms > 10000;
```

### 9. connectors

Pre-built and custom connector definitions.

```sql
CREATE TABLE integration.connectors (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Connector Identity
    connector_name              VARCHAR(255) NOT NULL,
    connector_slug              VARCHAR(100) NOT NULL UNIQUE,
    connector_version           VARCHAR(20) NOT NULL DEFAULT '1.0.0',
    connector_description       TEXT,
    short_description           VARCHAR(500),

    -- Connector Type & Category
    connector_type              VARCHAR(50) NOT NULL,
    connector_category          VARCHAR(100) NOT NULL,
    connector_subcategory       VARCHAR(100),

    -- Ownership
    owner_type                  VARCHAR(50) NOT NULL DEFAULT 'platform',
    owner_tenant_id             UUID REFERENCES platform.tenants(id),
    created_by_user_id          UUID,

    -- Visibility
    visibility                  VARCHAR(50) NOT NULL DEFAULT 'private',
    marketplace_listing_id      UUID,

    -- Provider Information
    provider_name               VARCHAR(255) NOT NULL,
    provider_logo_url           VARCHAR(500),
    provider_website            VARCHAR(500),
    provider_documentation_url  VARCHAR(500),
    provider_support_url        VARCHAR(500),

    -- API Configuration
    base_url_production         VARCHAR(500),
    base_url_sandbox            VARCHAR(500),
    api_version                 VARCHAR(50),
    api_style                   VARCHAR(50) NOT NULL DEFAULT 'rest',

    -- Authentication Configuration
    auth_type                   VARCHAR(50) NOT NULL,
    auth_config_schema          JSONB NOT NULL DEFAULT '{}'::jsonb,
    auth_flow_type              VARCHAR(50),
    oauth_scopes_available      VARCHAR(200)[] DEFAULT '{}',

    -- Capabilities
    supported_operations        VARCHAR(100)[] NOT NULL DEFAULT '{}',
    supported_resources         VARCHAR(100)[] NOT NULL DEFAULT '{}',
    supported_events            VARCHAR(200)[] DEFAULT '{}',
    bidirectional               BOOLEAN DEFAULT FALSE,
    real_time_capable           BOOLEAN DEFAULT FALSE,
    batch_capable               BOOLEAN DEFAULT TRUE,
    webhook_support             BOOLEAN DEFAULT FALSE,

    -- Schema Definitions
    config_schema               JSONB NOT NULL DEFAULT '{}'::jsonb,
    request_schemas             JSONB DEFAULT '{}'::jsonb,
    response_schemas            JSONB DEFAULT '{}'::jsonb,
    error_schemas               JSONB DEFAULT '{}'::jsonb,

    -- Field Mappings (default)
    default_field_mappings      JSONB DEFAULT '{}'::jsonb,

    -- Rate Limiting
    rate_limit_requests_per_min INTEGER,
    rate_limit_requests_per_day INTEGER,
    concurrent_request_limit    INTEGER DEFAULT 10,

    -- Retry Configuration
    default_retry_config        JSONB DEFAULT '{
        "max_retries": 3,
        "retry_delay_ms": 1000,
        "retry_multiplier": 2,
        "retryable_status_codes": [429, 500, 502, 503, 504]
    }'::jsonb,

    -- Timeout Configuration
    connection_timeout_ms       INTEGER DEFAULT 10000,
    request_timeout_ms          INTEGER DEFAULT 30000,

    -- Health Check Configuration
    health_check_endpoint       VARCHAR(500),
    health_check_interval_sec   INTEGER DEFAULT 300,

    -- Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'draft',
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,

    -- Certification
    certified                   BOOLEAN DEFAULT FALSE,
    certified_at                TIMESTAMPTZ,
    certified_by                UUID,
    certification_expires_at    TIMESTAMPTZ,
    certification_level         VARCHAR(50),

    -- Versioning
    is_latest_version           BOOLEAN DEFAULT TRUE,
    previous_version_id         UUID REFERENCES integration.connectors(id),
    deprecated_at               TIMESTAMPTZ,
    sunset_date                 DATE,

    -- Statistics
    installation_count          INTEGER DEFAULT 0,
    active_installation_count   INTEGER DEFAULT 0,
    avg_rating                  DECIMAL(3,2),
    rating_count                INTEGER DEFAULT 0,

    -- Compliance
    compliance_certifications   VARCHAR(100)[] DEFAULT '{}',
    data_residency_options      VARCHAR(50)[] DEFAULT '{}',

    -- Documentation
    documentation               TEXT,
    setup_instructions          TEXT,
    changelog                   TEXT,

    -- Assets
    icon_url                    VARCHAR(500),
    banner_url                  VARCHAR(500),
    screenshots                 VARCHAR(500)[] DEFAULT '{}',

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,
    tags                        VARCHAR(100)[] DEFAULT '{}',
    keywords                    VARCHAR(100)[] DEFAULT '{}',

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_connector_type CHECK (connector_type IN (
        'credit_bureau', 'identity_verification', 'document_verification',
        'fraud_detection', 'pricing_engine', 'appraisal', 'title_insurance',
        'closing', 'servicing', 'crm', 'email', 'sms', 'payment_processor',
        'accounting', 'investor', 'warehouse', 'compliance', 'data_enrichment',
        'e_signature', 'notary', 'analytics', 'custom'
    )),
    CONSTRAINT chk_connector_category CHECK (connector_category IN (
        'credit_services', 'verification_services', 'compliance_services',
        'document_services', 'communication_services', 'financial_services',
        'data_services', 'analytics_services', 'infrastructure', 'custom'
    )),
    CONSTRAINT chk_connector_owner_type CHECK (owner_type IN (
        'platform', 'tenant', 'partner', 'community'
    )),
    CONSTRAINT chk_connector_visibility CHECK (visibility IN (
        'private', 'tenant_only', 'partner', 'public', 'marketplace'
    )),
    CONSTRAINT chk_connector_api_style CHECK (api_style IN (
        'rest', 'graphql', 'soap', 'grpc', 'websocket', 'sftp', 'custom'
    )),
    CONSTRAINT chk_connector_auth_type CHECK (auth_type IN (
        'none', 'api_key', 'basic', 'bearer', 'oauth2_client_credentials',
        'oauth2_authorization_code', 'oauth2_password', 'mtls', 'custom'
    )),
    CONSTRAINT chk_connector_auth_flow CHECK (auth_flow_type IS NULL OR auth_flow_type IN (
        'api_key_header', 'api_key_query', 'basic_auth', 'bearer_token',
        'oauth2_client_credentials', 'oauth2_auth_code', 'oauth2_pkce', 'mtls'
    )),
    CONSTRAINT chk_connector_status CHECK (status IN (
        'draft', 'testing', 'pending_review', 'approved', 'published',
        'deprecated', 'disabled', 'archived'
    )),
    CONSTRAINT chk_connector_cert_level CHECK (certification_level IS NULL OR certification_level IN (
        'basic', 'standard', 'advanced', 'enterprise'
    )),
    CONSTRAINT chk_connector_slug_format CHECK (connector_slug ~ '^[a-z][a-z0-9_-]+$')
);

-- Indexes
CREATE INDEX idx_connectors_slug ON integration.connectors(connector_slug);
CREATE INDEX idx_connectors_type ON integration.connectors(connector_type);
CREATE INDEX idx_connectors_category ON integration.connectors(connector_category);
CREATE INDEX idx_connectors_owner ON integration.connectors(owner_type, owner_tenant_id);
CREATE INDEX idx_connectors_visibility ON integration.connectors(visibility);
CREATE INDEX idx_connectors_status ON integration.connectors(status);
CREATE INDEX idx_connectors_certified ON integration.connectors(certified)
    WHERE certified = TRUE;
CREATE INDEX idx_connectors_latest ON integration.connectors(connector_slug, is_latest_version)
    WHERE is_latest_version = TRUE;
CREATE INDEX idx_connectors_provider ON integration.connectors(provider_name);
CREATE INDEX idx_connectors_auth_type ON integration.connectors(auth_type);
CREATE INDEX idx_connectors_published ON integration.connectors(connector_slug)
    WHERE status = 'published' AND deleted_at IS NULL;
CREATE INDEX idx_connectors_marketplace ON integration.connectors(visibility, avg_rating DESC)
    WHERE visibility = 'marketplace' AND status = 'published';
CREATE INDEX idx_connectors_tags ON integration.connectors USING GIN(tags);
CREATE INDEX idx_connectors_keywords ON integration.connectors USING GIN(keywords);
CREATE INDEX idx_connectors_operations ON integration.connectors USING GIN(supported_operations);
CREATE INDEX idx_connectors_resources ON integration.connectors USING GIN(supported_resources);

-- Trigger for updated_at
CREATE TRIGGER trg_connectors_updated_at
    BEFORE UPDATE ON integration.connectors
    FOR EACH ROW
    EXECUTE FUNCTION integration.update_timestamp();
```

### 10. connector_configurations

Tenant-specific connector configurations.

```sql
CREATE TABLE integration.connector_configurations (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id),
    connector_id                UUID NOT NULL REFERENCES integration.connectors(id),

    -- Configuration Identity
    config_name                 VARCHAR(255) NOT NULL,
    config_description          TEXT,

    -- Environment
    environment                 VARCHAR(20) NOT NULL DEFAULT 'production',

    -- Authentication Credentials (encrypted)
    credentials_encrypted       BYTEA NOT NULL,
    credentials_key_id          VARCHAR(100) NOT NULL,
    credentials_last_rotated    TIMESTAMPTZ,
    credentials_rotation_due    TIMESTAMPTZ,

    -- Connection Settings
    connection_config           JSONB NOT NULL DEFAULT '{}'::jsonb,
    base_url_override           VARCHAR(500),

    -- Custom Headers
    custom_headers              JSONB DEFAULT '{}'::jsonb,

    -- Field Mappings (tenant-specific overrides)
    field_mappings              JSONB DEFAULT '{}'::jsonb,

    -- Data Transformation Rules
    transform_rules_inbound     JSONB DEFAULT '[]'::jsonb,
    transform_rules_outbound    JSONB DEFAULT '[]'::jsonb,

    -- Rate Limiting (tenant-specific)
    rate_limit_override         JSONB,

    -- Retry Configuration Override
    retry_config_override       JSONB,

    -- Timeout Override
    timeout_override_ms         INTEGER,

    -- Webhook Configuration (for connectors that push data)
    webhook_config              JSONB DEFAULT '{}'::jsonb,

    -- Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'pending_setup',
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,

    -- Health Status
    health_status               VARCHAR(50) DEFAULT 'unknown',
    last_health_check_at        TIMESTAMPTZ,
    health_check_failures       INTEGER DEFAULT 0,
    health_details              JSONB DEFAULT '{}'::jsonb,

    -- Activation
    activated_at                TIMESTAMPTZ,
    activated_by                UUID,
    deactivated_at              TIMESTAMPTZ,
    deactivated_by              UUID,

    -- Testing
    last_test_at                TIMESTAMPTZ,
    last_test_result            VARCHAR(50),
    last_test_details           JSONB,

    -- Usage Statistics
    total_requests              BIGINT DEFAULT 0,
    successful_requests         BIGINT DEFAULT 0,
    failed_requests             BIGINT DEFAULT 0,
    last_request_at             TIMESTAMPTZ,
    last_successful_request_at  TIMESTAMPTZ,
    last_failure_at             TIMESTAMPTZ,
    avg_response_time_ms        INTEGER,

    -- Cost Tracking
    total_cost                  DECIMAL(19,4) DEFAULT 0,
    cost_this_month             DECIMAL(19,4) DEFAULT 0,
    cost_limit_monthly          DECIMAL(19,4),
    cost_alert_threshold        DECIMAL(5,2) DEFAULT 0.80,

    -- Priority & Routing
    priority                    INTEGER DEFAULT 5,
    is_primary                  BOOLEAN DEFAULT FALSE,
    is_fallback                 BOOLEAN DEFAULT FALSE,
    fallback_for_config_id      UUID REFERENCES integration.connector_configurations(id),

    -- Feature Flags
    feature_flags               JSONB DEFAULT '{}'::jsonb,

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,
    tags                        VARCHAR(100)[] DEFAULT '{}',

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_connector_config_tenant UNIQUE (tenant_id, connector_id, config_name, environment),
    CONSTRAINT chk_connector_config_env CHECK (environment IN (
        'sandbox', 'staging', 'production'
    )),
    CONSTRAINT chk_connector_config_status CHECK (status IN (
        'pending_setup', 'configuring', 'testing', 'active',
        'inactive', 'error', 'suspended', 'deprecated'
    )),
    CONSTRAINT chk_connector_config_health CHECK (health_status IN (
        'healthy', 'degraded', 'unhealthy', 'unknown', 'maintenance'
    )),
    CONSTRAINT chk_connector_config_priority CHECK (priority BETWEEN 1 AND 10),
    CONSTRAINT chk_connector_config_test_result CHECK (last_test_result IS NULL OR last_test_result IN (
        'passed', 'failed', 'partial', 'skipped', 'timeout'
    ))
);

-- Indexes
CREATE INDEX idx_connector_config_tenant ON integration.connector_configurations(tenant_id);
CREATE INDEX idx_connector_config_connector ON integration.connector_configurations(connector_id);
CREATE INDEX idx_connector_config_environment ON integration.connector_configurations(tenant_id, environment);
CREATE INDEX idx_connector_config_status ON integration.connector_configurations(status);
CREATE INDEX idx_connector_config_health ON integration.connector_configurations(health_status);
CREATE INDEX idx_connector_config_active ON integration.connector_configurations(tenant_id, connector_id)
    WHERE status = 'active' AND deleted_at IS NULL;
CREATE INDEX idx_connector_config_primary ON integration.connector_configurations(tenant_id, connector_id)
    WHERE is_primary = TRUE AND deleted_at IS NULL;
CREATE INDEX idx_connector_config_fallback ON integration.connector_configurations(fallback_for_config_id)
    WHERE fallback_for_config_id IS NOT NULL;
CREATE INDEX idx_connector_config_cost_limit ON integration.connector_configurations(tenant_id)
    WHERE cost_limit_monthly IS NOT NULL;
CREATE INDEX idx_connector_config_rotation ON integration.connector_configurations(credentials_rotation_due)
    WHERE credentials_rotation_due IS NOT NULL;
CREATE INDEX idx_connector_config_tags ON integration.connector_configurations USING GIN(tags);

-- Trigger for updated_at
CREATE TRIGGER trg_connector_config_updated_at
    BEFORE UPDATE ON integration.connector_configurations
    FOR EACH ROW
    EXECUTE FUNCTION integration.update_timestamp();

-- Ensure only one primary per connector per tenant per environment
CREATE UNIQUE INDEX idx_connector_config_single_primary
    ON integration.connector_configurations(tenant_id, connector_id, environment)
    WHERE is_primary = TRUE AND deleted_at IS NULL;
```

### 11. connector_mappings

Field mapping definitions between LOS and external systems.

```sql
CREATE TABLE integration.connector_mappings (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id),
    connector_config_id         UUID NOT NULL REFERENCES integration.connector_configurations(id),

    -- Mapping Identity
    mapping_name                VARCHAR(255) NOT NULL,
    mapping_description         TEXT,
    mapping_version             VARCHAR(20) NOT NULL DEFAULT '1.0.0',

    -- Mapping Type
    mapping_type                VARCHAR(50) NOT NULL,
    direction                   VARCHAR(20) NOT NULL,

    -- Resource Mapping
    source_resource             VARCHAR(200) NOT NULL,
    source_schema_version       VARCHAR(20),
    target_resource             VARCHAR(200) NOT NULL,
    target_schema_version       VARCHAR(20),

    -- Operation
    operation_type              VARCHAR(50) NOT NULL,

    -- Field Mappings (detailed)
    field_mappings              JSONB NOT NULL DEFAULT '[]'::jsonb,

    -- Computed Fields
    computed_fields             JSONB DEFAULT '[]'::jsonb,

    -- Conditional Mappings
    conditional_mappings        JSONB DEFAULT '[]'::jsonb,

    -- Array Handling
    array_mappings              JSONB DEFAULT '[]'::jsonb,

    -- Default Values
    default_values              JSONB DEFAULT '{}'::jsonb,

    -- Validation Rules
    validation_rules            JSONB DEFAULT '[]'::jsonb,
    strict_validation           BOOLEAN DEFAULT FALSE,
    fail_on_validation_error    BOOLEAN DEFAULT TRUE,

    -- Transformation Functions
    pre_transform_functions     VARCHAR(100)[] DEFAULT '{}',
    post_transform_functions    VARCHAR(100)[] DEFAULT '{}',

    -- Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'draft',
    status_reason               TEXT,

    -- Testing
    last_test_at                TIMESTAMPTZ,
    last_test_result            VARCHAR(50),
    test_coverage_percent       DECIMAL(5,2),

    -- Usage
    usage_count                 BIGINT DEFAULT 0,
    last_used_at                TIMESTAMPTZ,
    error_count                 BIGINT DEFAULT 0,
    last_error_at               TIMESTAMPTZ,

    -- Versioning
    is_latest_version           BOOLEAN DEFAULT TRUE,
    previous_version_id         UUID REFERENCES integration.connector_mappings(id),

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,
    tags                        VARCHAR(100)[] DEFAULT '{}',

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_connector_mapping UNIQUE (connector_config_id, mapping_name, mapping_version),
    CONSTRAINT chk_mapping_type CHECK (mapping_type IN (
        'entity', 'request', 'response', 'webhook_payload',
        'error', 'batch', 'stream'
    )),
    CONSTRAINT chk_mapping_direction CHECK (direction IN (
        'inbound', 'outbound', 'bidirectional'
    )),
    CONSTRAINT chk_mapping_operation CHECK (operation_type IN (
        'create', 'read', 'update', 'delete', 'search', 'list',
        'webhook', 'batch_import', 'batch_export', 'sync'
    )),
    CONSTRAINT chk_mapping_status CHECK (status IN (
        'draft', 'testing', 'active', 'inactive', 'deprecated', 'error'
    )),
    CONSTRAINT chk_mapping_test_result CHECK (last_test_result IS NULL OR last_test_result IN (
        'passed', 'failed', 'partial', 'error'
    ))
);

-- Indexes
CREATE INDEX idx_connector_mappings_tenant ON integration.connector_mappings(tenant_id);
CREATE INDEX idx_connector_mappings_config ON integration.connector_mappings(connector_config_id);
CREATE INDEX idx_connector_mappings_type ON integration.connector_mappings(mapping_type);
CREATE INDEX idx_connector_mappings_direction ON integration.connector_mappings(direction);
CREATE INDEX idx_connector_mappings_source ON integration.connector_mappings(source_resource);
CREATE INDEX idx_connector_mappings_target ON integration.connector_mappings(target_resource);
CREATE INDEX idx_connector_mappings_operation ON integration.connector_mappings(operation_type);
CREATE INDEX idx_connector_mappings_status ON integration.connector_mappings(status);
CREATE INDEX idx_connector_mappings_active ON integration.connector_mappings(connector_config_id)
    WHERE status = 'active' AND is_latest_version = TRUE;
CREATE INDEX idx_connector_mappings_tags ON integration.connector_mappings USING GIN(tags);

-- Trigger for updated_at
CREATE TRIGGER trg_connector_mappings_updated_at
    BEFORE UPDATE ON integration.connector_mappings
    FOR EACH ROW
    EXECUTE FUNCTION integration.update_timestamp();

-- Field Mappings JSONB Schema:
-- [
--   {
--     "source_path": "borrower.first_name",
--     "target_path": "applicant.firstName",
--     "transform": "uppercase",
--     "required": true,
--     "default": null,
--     "validation": {
--       "type": "string",
--       "max_length": 100
--     }
--   },
--   {
--     "source_path": "loan.amount",
--     "target_path": "loanDetails.requestedAmount",
--     "transform": "to_cents",
--     "required": true
--   }
-- ]
```

### 12. connector_executions

Logs of connector execution history.

```sql
CREATE TABLE integration.connector_executions (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL,
    connector_config_id         UUID NOT NULL,
    mapping_id                  UUID,

    -- Execution Identity
    execution_id                UUID NOT NULL,
    correlation_id              UUID,
    parent_execution_id         UUID REFERENCES integration.connector_executions(id),

    -- Context
    triggered_by                VARCHAR(50) NOT NULL,
    triggered_by_user_id        UUID,
    triggered_by_request_id     UUID,

    -- Operation
    operation_type              VARCHAR(50) NOT NULL,
    operation_name              VARCHAR(255),

    -- Resource Context
    resource_type               VARCHAR(100),
    resource_id                 UUID,
    resource_ids                UUID[] DEFAULT '{}',

    -- Request Details
    request_method              VARCHAR(10),
    request_url                 VARCHAR(2000),
    request_headers             JSONB,
    request_body_hash           VARCHAR(64),
    request_body_size_bytes     INTEGER,

    -- Response Details
    response_status_code        INTEGER,
    response_headers            JSONB,
    response_body_hash          VARCHAR(64),
    response_body_size_bytes    INTEGER,

    -- Execution Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'pending',
    status_message              TEXT,

    -- Timing
    queued_at                   TIMESTAMPTZ,
    started_at                  TIMESTAMPTZ,
    completed_at                TIMESTAMPTZ,
    total_duration_ms           INTEGER,
    queue_wait_ms               INTEGER,
    execution_time_ms           INTEGER,
    network_time_ms             INTEGER,

    -- Retry Information
    attempt_number              INTEGER DEFAULT 1,
    max_attempts                INTEGER,
    will_retry                  BOOLEAN DEFAULT FALSE,
    retry_at                    TIMESTAMPTZ,

    -- Error Details
    error_type                  VARCHAR(100),
    error_code                  VARCHAR(100),
    error_message               TEXT,
    error_details               JSONB,
    error_stack                 TEXT,

    -- Result
    result_summary              JSONB,
    records_processed           INTEGER DEFAULT 0,
    records_succeeded           INTEGER DEFAULT 0,
    records_failed              INTEGER DEFAULT 0,

    -- Data Transformation
    input_hash                  VARCHAR(64),
    output_hash                 VARCHAR(64),
    transformation_applied      BOOLEAN DEFAULT FALSE,

    -- Cost & Billing
    estimated_cost              DECIMAL(10,6),
    actual_cost                 DECIMAL(10,6),
    cost_currency               CHAR(3) DEFAULT 'USD',

    -- Performance Metrics
    cache_hit                   BOOLEAN DEFAULT FALSE,
    rate_limited                BOOLEAN DEFAULT FALSE,
    throttled                   BOOLEAN DEFAULT FALSE,
    circuit_breaker_open        BOOLEAN DEFAULT FALSE,

    -- Environment
    environment                 VARCHAR(20) NOT NULL,
    server_region               VARCHAR(50),
    worker_id                   VARCHAR(100),

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,
    tags                        VARCHAR(100)[] DEFAULT '{}',

    -- Partition Key
    executed_at                 TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Constraints
    CONSTRAINT chk_execution_triggered_by CHECK (triggered_by IN (
        'user', 'api', 'workflow', 'scheduler', 'webhook', 'event',
        'retry', 'manual', 'system', 'test'
    )),
    CONSTRAINT chk_execution_operation CHECK (operation_type IN (
        'create', 'read', 'update', 'delete', 'search', 'list',
        'batch_create', 'batch_update', 'batch_delete',
        'sync', 'webhook', 'health_check', 'test'
    )),
    CONSTRAINT chk_execution_status CHECK (status IN (
        'pending', 'queued', 'running', 'succeeded', 'partial_success',
        'failed', 'timeout', 'cancelled', 'skipped', 'rate_limited'
    )),
    CONSTRAINT chk_execution_error_type CHECK (error_type IS NULL OR error_type IN (
        'authentication', 'authorization', 'validation', 'rate_limit',
        'timeout', 'connection', 'server', 'client', 'transformation',
        'mapping', 'circuit_breaker', 'unknown'
    )),
    CONSTRAINT chk_execution_environment CHECK (environment IN (
        'sandbox', 'staging', 'production'
    ))
) PARTITION BY RANGE (executed_at);

-- Create monthly partitions
CREATE TABLE integration.connector_executions_y2024m01 PARTITION OF integration.connector_executions
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
CREATE TABLE integration.connector_executions_y2024m02 PARTITION OF integration.connector_executions
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
-- Additional partitions created via automation

-- Indexes
CREATE INDEX idx_connector_exec_tenant ON integration.connector_executions(tenant_id);
CREATE INDEX idx_connector_exec_config ON integration.connector_executions(connector_config_id);
CREATE INDEX idx_connector_exec_mapping ON integration.connector_executions(mapping_id)
    WHERE mapping_id IS NOT NULL;
CREATE INDEX idx_connector_exec_execution_id ON integration.connector_executions(execution_id);
CREATE INDEX idx_connector_exec_correlation ON integration.connector_executions(correlation_id)
    WHERE correlation_id IS NOT NULL;
CREATE INDEX idx_connector_exec_parent ON integration.connector_executions(parent_execution_id)
    WHERE parent_execution_id IS NOT NULL;
CREATE INDEX idx_connector_exec_status ON integration.connector_executions(status);
CREATE INDEX idx_connector_exec_executed_at ON integration.connector_executions(executed_at);
CREATE INDEX idx_connector_exec_operation ON integration.connector_executions(operation_type);
CREATE INDEX idx_connector_exec_resource ON integration.connector_executions(resource_type, resource_id)
    WHERE resource_id IS NOT NULL;
CREATE INDEX idx_connector_exec_errors ON integration.connector_executions(tenant_id, executed_at)
    WHERE status IN ('failed', 'partial_success', 'timeout');
CREATE INDEX idx_connector_exec_retry ON integration.connector_executions(retry_at)
    WHERE will_retry = TRUE;
CREATE INDEX idx_connector_exec_slow ON integration.connector_executions(tenant_id, total_duration_ms)
    WHERE total_duration_ms > 10000;
CREATE INDEX idx_connector_exec_rate_limited ON integration.connector_executions(tenant_id, executed_at)
    WHERE rate_limited = TRUE;
CREATE INDEX idx_connector_exec_tags ON integration.connector_executions USING GIN(tags);
```

### 13. integration_templates

Pre-built integration templates for common use cases.

```sql
CREATE TABLE integration.integration_templates (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Template Identity
    template_name               VARCHAR(255) NOT NULL,
    template_slug               VARCHAR(100) NOT NULL UNIQUE,
    template_description        TEXT,
    short_description           VARCHAR(500),
    template_version            VARCHAR(20) NOT NULL DEFAULT '1.0.0',

    -- Categorization
    template_category           VARCHAR(100) NOT NULL,
    use_case                    VARCHAR(200) NOT NULL,
    industry_vertical           VARCHAR(100),

    -- Ownership
    owner_type                  VARCHAR(50) NOT NULL DEFAULT 'platform',
    owner_tenant_id             UUID REFERENCES platform.tenants(id),

    -- Visibility
    visibility                  VARCHAR(50) NOT NULL DEFAULT 'public',

    -- Connectors Required
    required_connectors         UUID[] NOT NULL DEFAULT '{}',
    optional_connectors         UUID[] DEFAULT '{}',

    -- Template Configuration
    workflow_definition         JSONB NOT NULL,
    default_settings            JSONB DEFAULT '{}'::jsonb,
    required_settings           VARCHAR(200)[] DEFAULT '{}',

    -- Field Mappings
    default_mappings            JSONB DEFAULT '[]'::jsonb,

    -- Triggers
    available_triggers          JSONB DEFAULT '[]'::jsonb,
    default_trigger             JSONB,

    -- Actions
    available_actions           JSONB DEFAULT '[]'::jsonb,

    -- Scheduling Options
    scheduling_options          JSONB DEFAULT '{}'::jsonb,
    default_schedule            VARCHAR(100),

    -- Error Handling
    error_handling_config       JSONB DEFAULT '{}'::jsonb,

    -- Estimated Stats
    estimated_setup_time_min    INTEGER DEFAULT 15,
    complexity_level            VARCHAR(20) DEFAULT 'intermediate',

    -- Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'draft',
    status_reason               TEXT,

    -- Versioning
    is_latest_version           BOOLEAN DEFAULT TRUE,
    previous_version_id         UUID REFERENCES integration.integration_templates(id),

    -- Statistics
    installation_count          INTEGER DEFAULT 0,
    active_installations        INTEGER DEFAULT 0,
    avg_rating                  DECIMAL(3,2),
    rating_count                INTEGER DEFAULT 0,

    -- Documentation
    documentation               TEXT,
    setup_guide                 TEXT,
    video_url                   VARCHAR(500),

    -- Assets
    icon_url                    VARCHAR(500),
    banner_url                  VARCHAR(500),
    screenshots                 VARCHAR(500)[] DEFAULT '{}',

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,
    tags                        VARCHAR(100)[] DEFAULT '{}',
    keywords                    VARCHAR(100)[] DEFAULT '{}',

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_template_category CHECK (template_category IN (
        'credit_check', 'identity_verification', 'document_collection',
        'loan_submission', 'closing_automation', 'servicing_transfer',
        'investor_delivery', 'compliance_check', 'communication',
        'data_sync', 'reporting', 'custom'
    )),
    CONSTRAINT chk_template_owner_type CHECK (owner_type IN (
        'platform', 'tenant', 'partner', 'community'
    )),
    CONSTRAINT chk_template_visibility CHECK (visibility IN (
        'private', 'tenant_only', 'partner', 'public'
    )),
    CONSTRAINT chk_template_status CHECK (status IN (
        'draft', 'testing', 'pending_review', 'published',
        'deprecated', 'disabled', 'archived'
    )),
    CONSTRAINT chk_template_complexity CHECK (complexity_level IN (
        'beginner', 'intermediate', 'advanced', 'expert'
    )),
    CONSTRAINT chk_template_slug_format CHECK (template_slug ~ '^[a-z][a-z0-9_-]+$')
);

-- Indexes
CREATE INDEX idx_integration_templates_slug ON integration.integration_templates(template_slug);
CREATE INDEX idx_integration_templates_category ON integration.integration_templates(template_category);
CREATE INDEX idx_integration_templates_use_case ON integration.integration_templates(use_case);
CREATE INDEX idx_integration_templates_owner ON integration.integration_templates(owner_type, owner_tenant_id);
CREATE INDEX idx_integration_templates_visibility ON integration.integration_templates(visibility);
CREATE INDEX idx_integration_templates_status ON integration.integration_templates(status);
CREATE INDEX idx_integration_templates_published ON integration.integration_templates(template_slug)
    WHERE status = 'published' AND is_latest_version = TRUE;
CREATE INDEX idx_integration_templates_connectors ON integration.integration_templates USING GIN(required_connectors);
CREATE INDEX idx_integration_templates_tags ON integration.integration_templates USING GIN(tags);
CREATE INDEX idx_integration_templates_keywords ON integration.integration_templates USING GIN(keywords);

-- Trigger for updated_at
CREATE TRIGGER trg_integration_templates_updated_at
    BEFORE UPDATE ON integration.integration_templates
    FOR EACH ROW
    EXECUTE FUNCTION integration.update_timestamp();
```

### 14. ai_generated_connectors

AI/LLM-generated connector definitions.

```sql
CREATE TABLE integration.ai_generated_connectors (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id),

    -- Generated Connector Reference
    connector_id                UUID REFERENCES integration.connectors(id),

    -- Generation Request
    request_id                  UUID NOT NULL,
    requested_by                UUID NOT NULL,
    requested_at                TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Input Sources
    api_documentation_url       VARCHAR(2000),
    api_documentation_content   TEXT,
    openapi_spec_url            VARCHAR(2000),
    openapi_spec_content        JSONB,
    postman_collection_url      VARCHAR(2000),
    postman_collection_content  JSONB,
    sample_requests             JSONB DEFAULT '[]'::jsonb,
    sample_responses            JSONB DEFAULT '[]'::jsonb,
    additional_context          TEXT,

    -- Source Analysis
    source_analysis             JSONB,
    detected_endpoints          JSONB DEFAULT '[]'::jsonb,
    detected_auth_type          VARCHAR(50),
    detected_resources          JSONB DEFAULT '[]'::jsonb,
    detected_operations         JSONB DEFAULT '[]'::jsonb,

    -- AI Model Information
    ai_model                    VARCHAR(100) NOT NULL,
    ai_model_version            VARCHAR(50),
    ai_provider                 VARCHAR(100) NOT NULL,

    -- Generation Parameters
    generation_params           JSONB DEFAULT '{}'::jsonb,
    temperature                 DECIMAL(3,2),

    -- Generation Progress
    generation_status           VARCHAR(50) NOT NULL DEFAULT 'pending',
    generation_started_at       TIMESTAMPTZ,
    generation_completed_at     TIMESTAMPTZ,
    generation_duration_ms      INTEGER,

    -- Generation Stages
    stages_completed            VARCHAR(100)[] DEFAULT '{}',
    current_stage               VARCHAR(100),
    stage_progress_percent      INTEGER DEFAULT 0,

    -- Generated Artifacts
    generated_connector_config  JSONB,
    generated_auth_config       JSONB,
    generated_endpoints         JSONB DEFAULT '[]'::jsonb,
    generated_schemas           JSONB DEFAULT '{}'::jsonb,
    generated_mappings          JSONB DEFAULT '[]'::jsonb,
    generated_error_handlers    JSONB DEFAULT '[]'::jsonb,
    generated_documentation     TEXT,

    -- Validation Results
    validation_status           VARCHAR(50),
    validation_results          JSONB DEFAULT '[]'::jsonb,
    validation_errors           INTEGER DEFAULT 0,
    validation_warnings         INTEGER DEFAULT 0,

    -- Human Review
    review_status               VARCHAR(50) DEFAULT 'pending_review',
    reviewed_at                 TIMESTAMPTZ,
    reviewed_by                 UUID,
    review_notes                TEXT,
    review_adjustments          JSONB DEFAULT '[]'::jsonb,

    -- Approval
    approval_status             VARCHAR(50) DEFAULT 'pending',
    approved_at                 TIMESTAMPTZ,
    approved_by                 UUID,
    approval_notes              TEXT,

    -- Testing
    auto_test_enabled           BOOLEAN DEFAULT TRUE,
    test_status                 VARCHAR(50),
    test_results                JSONB,
    test_coverage_percent       DECIMAL(5,2),

    -- Confidence Scores
    overall_confidence          DECIMAL(5,4),
    endpoint_confidence         JSONB DEFAULT '{}'::jsonb,
    schema_confidence           JSONB DEFAULT '{}'::jsonb,
    auth_confidence             DECIMAL(5,4),

    -- Cost Tracking
    ai_tokens_used              INTEGER DEFAULT 0,
    ai_cost_usd                 DECIMAL(10,6),

    -- Error Information
    error_type                  VARCHAR(100),
    error_message               TEXT,
    error_details               JSONB,

    -- Retry Information
    retry_count                 INTEGER DEFAULT 0,
    max_retries                 INTEGER DEFAULT 3,
    last_retry_at               TIMESTAMPTZ,

    -- Publication
    published_at                TIMESTAMPTZ,
    published_connector_id      UUID REFERENCES integration.connectors(id),

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,
    tags                        VARCHAR(100)[] DEFAULT '{}',

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_ai_gen_status CHECK (generation_status IN (
        'pending', 'analyzing', 'generating', 'validating',
        'completed', 'failed', 'cancelled'
    )),
    CONSTRAINT chk_ai_gen_review_status CHECK (review_status IN (
        'pending_review', 'in_review', 'approved', 'rejected',
        'needs_changes', 'skipped'
    )),
    CONSTRAINT chk_ai_gen_approval_status CHECK (approval_status IN (
        'pending', 'approved', 'rejected', 'conditional'
    )),
    CONSTRAINT chk_ai_gen_validation_status CHECK (validation_status IS NULL OR validation_status IN (
        'pending', 'running', 'passed', 'failed', 'partial'
    )),
    CONSTRAINT chk_ai_gen_test_status CHECK (test_status IS NULL OR test_status IN (
        'pending', 'running', 'passed', 'failed', 'partial', 'skipped'
    )),
    CONSTRAINT chk_ai_gen_confidence CHECK (
        overall_confidence IS NULL OR (overall_confidence >= 0 AND overall_confidence <= 1)
    )
);

-- Indexes
CREATE INDEX idx_ai_gen_connectors_tenant ON integration.ai_generated_connectors(tenant_id);
CREATE INDEX idx_ai_gen_connectors_request_id ON integration.ai_generated_connectors(request_id);
CREATE INDEX idx_ai_gen_connectors_requested_by ON integration.ai_generated_connectors(requested_by);
CREATE INDEX idx_ai_gen_connectors_status ON integration.ai_generated_connectors(generation_status);
CREATE INDEX idx_ai_gen_connectors_review ON integration.ai_generated_connectors(review_status);
CREATE INDEX idx_ai_gen_connectors_approval ON integration.ai_generated_connectors(approval_status);
CREATE INDEX idx_ai_gen_connectors_model ON integration.ai_generated_connectors(ai_model, ai_provider);
CREATE INDEX idx_ai_gen_connectors_connector ON integration.ai_generated_connectors(connector_id)
    WHERE connector_id IS NOT NULL;
CREATE INDEX idx_ai_gen_connectors_published ON integration.ai_generated_connectors(published_connector_id)
    WHERE published_connector_id IS NOT NULL;
CREATE INDEX idx_ai_gen_connectors_pending ON integration.ai_generated_connectors(tenant_id, requested_at)
    WHERE generation_status IN ('pending', 'analyzing', 'generating');
CREATE INDEX idx_ai_gen_connectors_failed ON integration.ai_generated_connectors(tenant_id, requested_at)
    WHERE generation_status = 'failed';
CREATE INDEX idx_ai_gen_connectors_tags ON integration.ai_generated_connectors USING GIN(tags);

-- Trigger for updated_at
CREATE TRIGGER trg_ai_gen_connectors_updated_at
    BEFORE UPDATE ON integration.ai_generated_connectors
    FOR EACH ROW
    EXECUTE FUNCTION integration.update_timestamp();
```

### 15. sandbox_environments

Sandbox/test environment management.

```sql
CREATE TABLE integration.sandbox_environments (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id),
    api_client_id               UUID REFERENCES integration.api_clients(id),

    -- Sandbox Identity
    sandbox_name                VARCHAR(255) NOT NULL,
    sandbox_slug                VARCHAR(100) NOT NULL,
    sandbox_description         TEXT,

    -- Environment Configuration
    base_url                    VARCHAR(500) NOT NULL,
    api_version                 VARCHAR(20) NOT NULL DEFAULT 'v1',

    -- Authentication
    sandbox_api_key_id          UUID REFERENCES integration.api_keys(id),
    sandbox_oauth_client_id     VARCHAR(64),

    -- Data Configuration
    data_mode                   VARCHAR(50) NOT NULL DEFAULT 'synthetic',
    data_seed                   INTEGER,
    data_refresh_enabled        BOOLEAN DEFAULT TRUE,
    data_refresh_interval_hours INTEGER DEFAULT 24,
    last_data_refresh_at        TIMESTAMPTZ,

    -- Synthetic Data Configuration
    synthetic_config            JSONB DEFAULT '{}'::jsonb,
    synthetic_borrower_count    INTEGER DEFAULT 100,
    synthetic_loan_count        INTEGER DEFAULT 50,
    synthetic_document_count    INTEGER DEFAULT 200,

    -- Data Snapshot (for snapshot mode)
    snapshot_id                 UUID,
    snapshot_created_at         TIMESTAMPTZ,
    snapshot_size_bytes         BIGINT,

    -- Feature Flags
    feature_flags               JSONB DEFAULT '{}'::jsonb,
    enabled_modules             VARCHAR(100)[] DEFAULT '{}',
    disabled_modules            VARCHAR(100)[] DEFAULT '{}',

    -- Rate Limiting (Sandbox-specific)
    rate_limit_per_minute       INTEGER DEFAULT 100,
    rate_limit_per_hour         INTEGER DEFAULT 1000,
    rate_limit_per_day          INTEGER DEFAULT 10000,

    -- Usage Limits
    max_api_calls_per_day       INTEGER DEFAULT 10000,
    max_storage_mb              INTEGER DEFAULT 100,
    max_concurrent_requests     INTEGER DEFAULT 10,

    -- Current Usage
    api_calls_today             INTEGER DEFAULT 0,
    storage_used_mb             INTEGER DEFAULT 0,
    api_calls_total             BIGINT DEFAULT 0,

    -- External Connectors (Sandbox Versions)
    sandbox_connectors          JSONB DEFAULT '[]'::jsonb,

    -- Webhook Testing
    webhook_capture_enabled     BOOLEAN DEFAULT TRUE,
    captured_webhooks           JSONB DEFAULT '[]'::jsonb,
    max_captured_webhooks       INTEGER DEFAULT 100,

    -- Request Recording
    request_recording_enabled   BOOLEAN DEFAULT TRUE,
    recorded_requests           JSONB DEFAULT '[]'::jsonb,
    max_recorded_requests       INTEGER DEFAULT 500,

    -- Time Travel (Testing Past States)
    time_travel_enabled         BOOLEAN DEFAULT FALSE,
    simulated_timestamp         TIMESTAMPTZ,

    -- Error Simulation
    error_simulation_enabled    BOOLEAN DEFAULT FALSE,
    error_simulation_config     JSONB DEFAULT '{}'::jsonb,

    -- Latency Simulation
    latency_simulation_enabled  BOOLEAN DEFAULT FALSE,
    simulated_latency_ms        INTEGER DEFAULT 0,
    latency_variance_ms         INTEGER DEFAULT 0,

    -- Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'provisioning',
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,

    -- Provisioning
    provisioning_status         VARCHAR(50) DEFAULT 'pending',
    provisioned_at              TIMESTAMPTZ,
    provisioning_error          TEXT,

    -- Expiration
    expires_at                  TIMESTAMPTZ,
    auto_extend                 BOOLEAN DEFAULT FALSE,
    extension_count             INTEGER DEFAULT 0,
    max_extensions              INTEGER DEFAULT 5,

    -- Access Control
    allowed_users               UUID[] DEFAULT '{}',
    allowed_ips                 CIDR[] DEFAULT '{}',

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,
    tags                        VARCHAR(100)[] DEFAULT '{}',

    -- Soft Delete
    deleted_at                  TIMESTAMPTZ,
    deleted_by                  UUID,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_sandbox_tenant_slug UNIQUE (tenant_id, sandbox_slug),
    CONSTRAINT chk_sandbox_data_mode CHECK (data_mode IN (
        'synthetic', 'snapshot', 'anonymized', 'minimal', 'custom'
    )),
    CONSTRAINT chk_sandbox_status CHECK (status IN (
        'provisioning', 'active', 'paused', 'expired',
        'maintenance', 'error', 'deleted'
    )),
    CONSTRAINT chk_sandbox_provisioning CHECK (provisioning_status IN (
        'pending', 'in_progress', 'completed', 'failed'
    )),
    CONSTRAINT chk_sandbox_slug_format CHECK (sandbox_slug ~ '^[a-z][a-z0-9_-]*$')
);

-- Indexes
CREATE INDEX idx_sandbox_tenant ON integration.sandbox_environments(tenant_id);
CREATE INDEX idx_sandbox_client ON integration.sandbox_environments(api_client_id);
CREATE INDEX idx_sandbox_slug ON integration.sandbox_environments(tenant_id, sandbox_slug);
CREATE INDEX idx_sandbox_status ON integration.sandbox_environments(status);
CREATE INDEX idx_sandbox_active ON integration.sandbox_environments(tenant_id)
    WHERE status = 'active' AND deleted_at IS NULL;
CREATE INDEX idx_sandbox_expires ON integration.sandbox_environments(expires_at)
    WHERE expires_at IS NOT NULL;
CREATE INDEX idx_sandbox_provisioning ON integration.sandbox_environments(provisioning_status)
    WHERE provisioning_status IN ('pending', 'in_progress');
CREATE INDEX idx_sandbox_refresh ON integration.sandbox_environments(last_data_refresh_at)
    WHERE data_refresh_enabled = TRUE;
CREATE INDEX idx_sandbox_tags ON integration.sandbox_environments USING GIN(tags);
CREATE INDEX idx_sandbox_users ON integration.sandbox_environments USING GIN(allowed_users);

-- Trigger for updated_at
CREATE TRIGGER trg_sandbox_updated_at
    BEFORE UPDATE ON integration.sandbox_environments
    FOR EACH ROW
    EXECUTE FUNCTION integration.update_timestamp();
```

---

## Supporting Tables

### 16. oauth_tokens

OAuth token storage for external integrations.

```sql
CREATE TABLE integration.oauth_tokens (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id),
    connector_config_id         UUID REFERENCES integration.connector_configurations(id),

    -- Token Identity
    token_type                  VARCHAR(50) NOT NULL DEFAULT 'access_token',

    -- Token Data (encrypted)
    access_token_encrypted      BYTEA NOT NULL,
    refresh_token_encrypted     BYTEA,
    id_token_encrypted          BYTEA,
    encryption_key_id           VARCHAR(100) NOT NULL,

    -- Token Metadata
    token_format                VARCHAR(50) DEFAULT 'opaque',
    scopes_granted              VARCHAR(200)[] DEFAULT '{}',

    -- Expiration
    access_token_expires_at     TIMESTAMPTZ NOT NULL,
    refresh_token_expires_at    TIMESTAMPTZ,

    -- Refresh Tracking
    last_refreshed_at           TIMESTAMPTZ,
    refresh_count               INTEGER DEFAULT 0,
    refresh_failures            INTEGER DEFAULT 0,
    last_refresh_error          TEXT,

    -- Usage
    last_used_at                TIMESTAMPTZ,
    usage_count                 BIGINT DEFAULT 0,

    -- Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'active',
    revoked_at                  TIMESTAMPTZ,
    revoke_reason               TEXT,

    -- Metadata
    metadata                    JSONB DEFAULT '{}'::jsonb,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,

    -- Constraints
    CONSTRAINT chk_oauth_token_type CHECK (token_type IN (
        'access_token', 'refresh_token', 'authorization_code', 'id_token'
    )),
    CONSTRAINT chk_oauth_token_format CHECK (token_format IN (
        'opaque', 'jwt', 'reference'
    )),
    CONSTRAINT chk_oauth_token_status CHECK (status IN (
        'active', 'expired', 'revoked', 'invalid'
    ))
);

-- Indexes
CREATE INDEX idx_oauth_tokens_tenant ON integration.oauth_tokens(tenant_id);
CREATE INDEX idx_oauth_tokens_config ON integration.oauth_tokens(connector_config_id);
CREATE INDEX idx_oauth_tokens_status ON integration.oauth_tokens(status);
CREATE INDEX idx_oauth_tokens_expires ON integration.oauth_tokens(access_token_expires_at)
    WHERE status = 'active';
CREATE INDEX idx_oauth_tokens_refresh ON integration.oauth_tokens(refresh_token_expires_at)
    WHERE refresh_token_encrypted IS NOT NULL AND status = 'active';

-- Trigger for updated_at
CREATE TRIGGER trg_oauth_tokens_updated_at
    BEFORE UPDATE ON integration.oauth_tokens
    FOR EACH ROW
    EXECUTE FUNCTION integration.update_timestamp();
```

### 17. integration_audit_log

Comprehensive audit logging for integration activities.

```sql
CREATE TABLE integration.integration_audit_log (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID,

    -- Event Identity
    event_id                    UUID NOT NULL DEFAULT gen_random_uuid(),
    event_type                  VARCHAR(100) NOT NULL,
    event_category              VARCHAR(50) NOT NULL,
    event_severity              VARCHAR(20) NOT NULL DEFAULT 'info',

    -- Actor Information
    actor_type                  VARCHAR(50) NOT NULL,
    actor_id                    UUID,
    actor_email                 VARCHAR(255),
    actor_ip_address            INET,
    actor_user_agent            TEXT,

    -- Resource Information
    resource_type               VARCHAR(100) NOT NULL,
    resource_id                 UUID,
    resource_name               VARCHAR(255),

    -- Action Details
    action                      VARCHAR(100) NOT NULL,
    action_result               VARCHAR(50) NOT NULL,

    -- Change Tracking
    previous_state              JSONB,
    new_state                   JSONB,
    changed_fields              VARCHAR(255)[],

    -- Request Context
    request_id                  UUID,
    correlation_id              UUID,

    -- Error Details
    error_code                  VARCHAR(100),
    error_message               TEXT,

    -- Additional Context
    context                     JSONB DEFAULT '{}'::jsonb,

    -- Timing
    occurred_at                 TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    -- Constraints
    CONSTRAINT chk_audit_event_category CHECK (event_category IN (
        'api_client', 'api_key', 'webhook', 'connector', 'mapping',
        'execution', 'sandbox', 'ai_generation', 'security', 'configuration'
    )),
    CONSTRAINT chk_audit_severity CHECK (event_severity IN (
        'debug', 'info', 'notice', 'warning', 'error', 'critical', 'alert'
    )),
    CONSTRAINT chk_audit_actor_type CHECK (actor_type IN (
        'user', 'api_key', 'system', 'scheduler', 'webhook', 'ai'
    )),
    CONSTRAINT chk_audit_action_result CHECK (action_result IN (
        'success', 'failure', 'partial', 'denied', 'skipped'
    ))
) PARTITION BY RANGE (occurred_at);

-- Create monthly partitions
CREATE TABLE integration.integration_audit_log_y2024m01 PARTITION OF integration.integration_audit_log
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
CREATE TABLE integration.integration_audit_log_y2024m02 PARTITION OF integration.integration_audit_log
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

-- Indexes
CREATE INDEX idx_integration_audit_tenant ON integration.integration_audit_log(tenant_id);
CREATE INDEX idx_integration_audit_event_type ON integration.integration_audit_log(event_type);
CREATE INDEX idx_integration_audit_category ON integration.integration_audit_log(event_category);
CREATE INDEX idx_integration_audit_actor ON integration.integration_audit_log(actor_id);
CREATE INDEX idx_integration_audit_resource ON integration.integration_audit_log(resource_type, resource_id);
CREATE INDEX idx_integration_audit_occurred ON integration.integration_audit_log(occurred_at);
CREATE INDEX idx_integration_audit_correlation ON integration.integration_audit_log(correlation_id)
    WHERE correlation_id IS NOT NULL;
CREATE INDEX idx_integration_audit_errors ON integration.integration_audit_log(tenant_id, occurred_at)
    WHERE action_result IN ('failure', 'denied');
CREATE INDEX idx_integration_audit_security ON integration.integration_audit_log(occurred_at)
    WHERE event_category = 'security';
```

---

## Integration Schema Functions

```sql
-- Create integration schema
CREATE SCHEMA IF NOT EXISTS integration;

-- Update timestamp function
CREATE OR REPLACE FUNCTION integration.update_timestamp()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Version increment function
CREATE OR REPLACE FUNCTION integration.increment_version()
RETURNS TRIGGER AS $$
BEGIN
    NEW.version = OLD.version + 1;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Generate API key function
CREATE OR REPLACE FUNCTION integration.generate_api_key_prefix(p_environment VARCHAR(20))
RETURNS VARCHAR(12) AS $$
DECLARE
    v_env_char CHAR(1);
    v_random VARCHAR(7);
BEGIN
    -- Environment character: p=production, s=sandbox, t=staging
    v_env_char := CASE p_environment
        WHEN 'production' THEN 'p'
        WHEN 'sandbox' THEN 's'
        WHEN 'staging' THEN 't'
        ELSE 'x'
    END;

    -- Generate random alphanumeric string
    v_random := substr(md5(random()::text || clock_timestamp()::text), 1, 7);

    RETURN 'los_' || v_env_char || v_random;
END;
$$ LANGUAGE plpgsql;

-- Check rate limit function
CREATE OR REPLACE FUNCTION integration.check_rate_limit(
    p_tenant_id UUID,
    p_api_key_id UUID,
    p_endpoint VARCHAR(500)
)
RETURNS TABLE (
    allowed BOOLEAN,
    remaining INTEGER,
    reset_at TIMESTAMPTZ,
    tier VARCHAR(50)
) AS $$
DECLARE
    v_key_record RECORD;
    v_rate_limit RECORD;
    v_current_count INTEGER;
BEGIN
    -- Get API key details
    SELECT * INTO v_key_record
    FROM integration.api_keys
    WHERE id = p_api_key_id AND tenant_id = p_tenant_id;

    IF NOT FOUND THEN
        RETURN QUERY SELECT FALSE, 0, NOW(), 'invalid'::VARCHAR(50);
        RETURN;
    END IF;

    -- Simple rate limit check (actual implementation would use Redis)
    RETURN QUERY SELECT
        TRUE,
        COALESCE(v_key_record.rate_limit_per_minute, 60) - v_key_record.usage_count_today::INTEGER,
        NOW() + INTERVAL '1 minute',
        'standard'::VARCHAR(50);
END;
$$ LANGUAGE plpgsql;

-- Verify webhook signature function
CREATE OR REPLACE FUNCTION integration.verify_webhook_signature(
    p_subscription_id UUID,
    p_timestamp BIGINT,
    p_body TEXT,
    p_signature VARCHAR(256)
)
RETURNS BOOLEAN AS $$
DECLARE
    v_subscription RECORD;
    v_expected_signature VARCHAR(256);
    v_message TEXT;
BEGIN
    -- Get subscription
    SELECT * INTO v_subscription
    FROM integration.webhook_subscriptions
    WHERE id = p_subscription_id;

    IF NOT FOUND THEN
        RETURN FALSE;
    END IF;

    -- Build message
    v_message := p_timestamp::TEXT || '.' || p_body;

    -- In production, use pgcrypto for HMAC
    -- This is a placeholder
    RETURN TRUE;
END;
$$ LANGUAGE plpgsql;
```

---

## Row-Level Security Policies

```sql
-- Enable RLS on all integration tables
ALTER TABLE integration.api_clients ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.api_keys ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.webhook_subscriptions ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.webhook_events ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.webhook_deliveries ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.connector_configurations ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.connector_mappings ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.connector_executions ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.ai_generated_connectors ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.sandbox_environments ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.oauth_tokens ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.api_usage_logs ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.integration_audit_log ENABLE ROW LEVEL SECURITY;

-- RLS Policy: api_clients tenant isolation
CREATE POLICY api_clients_tenant_isolation ON integration.api_clients
    FOR ALL
    USING (
        tenant_id = current_setting('app.current_tenant_id', true)::UUID OR
        current_setting('app.is_platform_admin', true)::BOOLEAN = TRUE
    );

-- RLS Policy: api_keys tenant isolation
CREATE POLICY api_keys_tenant_isolation ON integration.api_keys
    FOR ALL
    USING (
        tenant_id = current_setting('app.current_tenant_id', true)::UUID OR
        current_setting('app.is_platform_admin', true)::BOOLEAN = TRUE
    );

-- RLS Policy: webhook_subscriptions tenant isolation
CREATE POLICY webhook_subscriptions_tenant_isolation ON integration.webhook_subscriptions
    FOR ALL
    USING (
        tenant_id = current_setting('app.current_tenant_id', true)::UUID OR
        current_setting('app.is_platform_admin', true)::BOOLEAN = TRUE
    );

-- RLS Policy: connector_configurations tenant isolation
CREATE POLICY connector_configurations_tenant_isolation ON integration.connector_configurations
    FOR ALL
    USING (
        tenant_id = current_setting('app.current_tenant_id', true)::UUID OR
        current_setting('app.is_platform_admin', true)::BOOLEAN = TRUE
    );

-- RLS Policy: sandbox_environments tenant isolation
CREATE POLICY sandbox_environments_tenant_isolation ON integration.sandbox_environments
    FOR ALL
    USING (
        tenant_id = current_setting('app.current_tenant_id', true)::UUID OR
        current_setting('app.is_platform_admin', true)::BOOLEAN = TRUE
    );

-- RLS Policy: connector_executions tenant isolation
CREATE POLICY connector_executions_tenant_isolation ON integration.connector_executions
    FOR ALL
    USING (
        tenant_id = current_setting('app.current_tenant_id', true)::UUID OR
        current_setting('app.is_platform_admin', true)::BOOLEAN = TRUE
    );

-- RLS Policy: api_usage_logs tenant isolation
CREATE POLICY api_usage_logs_tenant_isolation ON integration.api_usage_logs
    FOR ALL
    USING (
        tenant_id = current_setting('app.current_tenant_id', true)::UUID OR
        current_setting('app.is_platform_admin', true)::BOOLEAN = TRUE
    );
```

---

## Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────────────┐
│                              INTEGRATION SCHEMA                                          │
├─────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                          │
│  ┌─────────────────┐         ┌────────────────┐         ┌────────────────────┐         │
│  │   api_clients   │◄───────▶│    api_keys    │         │    api_scopes      │         │
│  │                 │         │                │         │                    │         │
│  │ - oauth_config  │         │ - key_hash     │         │ - permissions      │         │
│  │ - rate_limits   │         │ - scopes       │         │ - hierarchy        │         │
│  │ - status        │         │ - expiry       │         │ - data_sensitivity │         │
│  └────────┬────────┘         └────────────────┘         └────────────────────┘         │
│           │                                                                              │
│           │                  ┌────────────────┐         ┌────────────────────┐         │
│           │                  │ api_rate_limits│         │   api_usage_logs   │         │
│           │                  │                │         │                    │         │
│           │                  │ - tiers        │         │ - request details  │         │
│           │                  │ - strategies   │         │ - metrics          │         │
│           │                  │ - burst config │         │ - partitioned      │         │
│           │                  └────────────────┘         └────────────────────┘         │
│           │                                                                              │
│           ▼                                                                              │
│  ┌─────────────────┐         ┌────────────────┐         ┌────────────────────┐         │
│  │   webhook_      │────────▶│  webhook_      │────────▶│   webhook_         │         │
│  │  subscriptions  │         │    events      │         │   deliveries       │         │
│  │                 │         │                │         │                    │         │
│  │ - target_url    │         │ - payload      │         │ - attempt details  │         │
│  │ - auth_config   │         │ - status       │         │ - timing metrics   │         │
│  │ - retry_policy  │         │ - retry_info   │         │ - error info       │         │
│  └─────────────────┘         └────────────────┘         └────────────────────┘         │
│                                                                                          │
│  ┌─────────────────┐         ┌────────────────┐         ┌────────────────────┐         │
│  │   connectors    │◄───────▶│  connector_    │────────▶│   connector_       │         │
│  │                 │         │ configurations │         │    mappings        │         │
│  │ - type/category │         │                │         │                    │         │
│  │ - auth_config   │         │ - credentials  │         │ - field mappings   │         │
│  │ - schemas       │         │ - overrides    │         │ - transforms       │         │
│  │ - certified     │         │ - health       │         │ - validation       │         │
│  └────────┬────────┘         └────────┬───────┘         └────────────────────┘         │
│           │                           │                                                  │
│           │                           ▼                                                  │
│           │                  ┌────────────────┐         ┌────────────────────┐         │
│           │                  │  connector_    │         │   oauth_tokens     │         │
│           │                  │  executions    │         │                    │         │
│           │                  │                │         │ - encrypted tokens │         │
│           │                  │ - request/resp │         │ - refresh tracking │         │
│           │                  │ - timing       │         │ - expiry           │         │
│           │                  │ - errors       │         └────────────────────┘         │
│           │                  └────────────────┘                                         │
│           │                                                                              │
│           ▼                                                                              │
│  ┌─────────────────┐         ┌────────────────┐         ┌────────────────────┐         │
│  │  integration_   │         │ ai_generated_  │         │    sandbox_        │         │
│  │   templates     │         │   connectors   │         │   environments     │         │
│  │                 │         │                │         │                    │         │
│  │ - workflow_def  │         │ - AI analysis  │         │ - synthetic data   │         │
│  │ - connectors    │         │ - generated    │         │ - rate limits      │         │
│  │ - triggers      │         │ - validation   │         │ - webhook capture  │         │
│  └─────────────────┘         └────────────────┘         └────────────────────┘         │
│                                                                                          │
│  ┌─────────────────────────────────────────────────────────────────────────────┐       │
│  │                        integration_audit_log                                  │       │
│  │  - event tracking  - actor info  - resource changes  - partitioned by date   │       │
│  └─────────────────────────────────────────────────────────────────────────────┘       │
│                                                                                          │
└─────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## Index Summary

| Table | Key Indexes | Purpose |
|-------|-------------|---------|
| api_clients | oauth_client_id, status, tenant_slug | OAuth lookup, status filtering |
| api_keys | key_hash, key_prefix, fingerprint | Key validation, lookup |
| api_scopes | scope_slug, module, category | Permission lookup |
| api_rate_limits | tier_name, is_active | Rate limit tier lookup |
| api_usage_logs | tenant, endpoint, logged_at | Usage analytics |
| webhook_subscriptions | event_types (GIN), health_status | Event routing, health monitoring |
| webhook_events | status, scheduled_for | Event processing queue |
| webhook_deliveries | subscription_id, delivery_status | Delivery history |
| connectors | slug, type, category, status | Connector discovery |
| connector_configurations | tenant, connector, environment | Configuration lookup |
| connector_mappings | config_id, status | Active mappings |
| connector_executions | execution_id, status, executed_at | Execution history |
| ai_generated_connectors | status, review_status | AI generation pipeline |
| sandbox_environments | tenant, status | Sandbox management |

---

## Migration Strategy

1. **Phase 1**: Create integration schema and utility functions
2. **Phase 2**: Create core tables (api_clients, api_keys, api_scopes)
3. **Phase 3**: Create webhook tables (subscriptions, events, deliveries)
4. **Phase 4**: Create connector tables (connectors, configurations, mappings, executions)
5. **Phase 5**: Create supporting tables (templates, AI generation, sandbox)
6. **Phase 6**: Create audit log with partitioning
7. **Phase 7**: Enable RLS and create policies
8. **Phase 8**: Create indexes (can be done concurrently)
9. **Phase 9**: Seed reference data (scopes, rate limits, system connectors)
10. **Phase 10**: Set up partition management automation

---

## Data Retention

| Table | Retention Period | Archive Strategy |
|-------|------------------|------------------|
| api_usage_logs | 90 days hot, 1 year cold | Move to S3/cold storage |
| webhook_events | 30 days | Delete completed events |
| webhook_deliveries | 90 days | Archive to cold storage |
| connector_executions | 90 days hot, 1 year cold | Move to S3/cold storage |
| integration_audit_log | 7 years | Required for compliance |
