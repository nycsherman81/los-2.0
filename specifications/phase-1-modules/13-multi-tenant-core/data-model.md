# Module 13: Multi-Tenant Core - Data Model Specification

## Overview

This document defines the complete data model for the Multi-Tenant Core module, which provides the foundation for tenant isolation, configuration, and management in the Loan Origination System SaaS platform.

## Architecture Decision: Schema-Per-Tenant

The LOS platform uses a **schema-per-tenant** isolation model within PostgreSQL:

- Each tenant has a dedicated PostgreSQL schema
- Shared platform tables reside in the `platform` schema
- Enterprise customers may optionally have dedicated database instances
- Cross-tenant queries are prevented at the application and database level

### Schema Naming Convention

```
Schema Pattern: tenant_{tenant_id}
Example: tenant_550e8400_e29b_41d4_a716_446655440000
```

---

## Platform Schema Tables

All tables in this section reside in the `platform` schema and manage tenant metadata.

### 1. tenants

Primary table for tenant registration and configuration.

```sql
CREATE TABLE platform.tenants (
    -- Primary Identification
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    external_id                 VARCHAR(50) UNIQUE NOT NULL,
    slug                        VARCHAR(63) UNIQUE NOT NULL,

    -- Basic Information
    legal_name                  VARCHAR(255) NOT NULL,
    dba_name                    VARCHAR(255),
    company_type                VARCHAR(50) NOT NULL,
    tax_id                      VARCHAR(50),
    tax_id_encrypted            BYTEA,

    -- Contact Information
    primary_contact_name        VARCHAR(255) NOT NULL,
    primary_contact_email       VARCHAR(255) NOT NULL,
    primary_contact_phone       VARCHAR(50),
    billing_contact_name        VARCHAR(255),
    billing_contact_email       VARCHAR(255),
    technical_contact_name      VARCHAR(255),
    technical_contact_email     VARCHAR(255),

    -- Address
    address_line1               VARCHAR(255),
    address_line2               VARCHAR(255),
    city                        VARCHAR(100),
    state_province              VARCHAR(100),
    postal_code                 VARCHAR(20),
    country_code                CHAR(2) DEFAULT 'US',

    -- Tenant Configuration
    subscription_tier           VARCHAR(50) NOT NULL DEFAULT 'starter',
    deployment_model            VARCHAR(50) NOT NULL DEFAULT 'shared',
    database_instance_id        UUID,
    schema_name                 VARCHAR(100) NOT NULL,

    -- Status Management
    status                      VARCHAR(50) NOT NULL DEFAULT 'pending_provisioning',
    status_reason               TEXT,
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID,

    -- Provisioning Tracking
    provisioning_status         VARCHAR(50) DEFAULT 'not_started',
    provisioning_started_at     TIMESTAMPTZ,
    provisioning_completed_at   TIMESTAMPTZ,
    provisioning_error          TEXT,
    provisioning_attempts       INTEGER DEFAULT 0,

    -- Trial Information
    trial_started_at            TIMESTAMPTZ,
    trial_ends_at               TIMESTAMPTZ,
    trial_extended_count        INTEGER DEFAULT 0,
    converted_from_trial_at     TIMESTAMPTZ,

    -- Suspension Information
    suspended_at                TIMESTAMPTZ,
    suspension_reason           TEXT,
    suspension_scheduled_end    TIMESTAMPTZ,

    -- Cancellation Information
    cancellation_requested_at   TIMESTAMPTZ,
    cancellation_requested_by   UUID,
    cancellation_reason         TEXT,
    cancellation_effective_at   TIMESTAMPTZ,
    data_deletion_scheduled_at  TIMESTAMPTZ,
    data_deleted_at             TIMESTAMPTZ,

    -- Regulatory & Compliance
    primary_regulator           VARCHAR(100),
    nmls_id                     VARCHAR(50),
    state_licenses              JSONB DEFAULT '[]'::jsonb,
    compliance_tier             VARCHAR(50) DEFAULT 'standard',

    -- Integration References
    stripe_customer_id          VARCHAR(255),
    stripe_subscription_id      VARCHAR(255),
    aws_account_id              VARCHAR(50),
    aws_resource_tags           JSONB DEFAULT '{}'::jsonb,

    -- Environment Identifiers
    environment                 VARCHAR(50) NOT NULL DEFAULT 'production',
    parent_tenant_id            UUID REFERENCES platform.tenants(id),
    is_sandbox                  BOOLEAN DEFAULT FALSE,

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
    CONSTRAINT chk_tenant_status CHECK (status IN (
        'pending_provisioning', 'provisioning', 'active', 'trial',
        'suspended', 'pending_cancellation', 'cancelled', 'archived'
    )),
    CONSTRAINT chk_subscription_tier CHECK (subscription_tier IN (
        'starter', 'professional', 'enterprise', 'enterprise_plus', 'custom'
    )),
    CONSTRAINT chk_deployment_model CHECK (deployment_model IN (
        'shared', 'dedicated_schema', 'dedicated_instance', 'hybrid'
    )),
    CONSTRAINT chk_provisioning_status CHECK (provisioning_status IN (
        'not_started', 'in_progress', 'completed', 'failed', 'rolling_back'
    )),
    CONSTRAINT chk_slug_format CHECK (slug ~ '^[a-z0-9][a-z0-9-]*[a-z0-9]$'),
    CONSTRAINT chk_company_type CHECK (company_type IN (
        'bank', 'credit_union', 'mortgage_company', 'fintech',
        'broker', 'correspondent', 'warehouse_lender', 'other'
    ))
);

-- Indexes
CREATE INDEX idx_tenants_status ON platform.tenants(status);
CREATE INDEX idx_tenants_subscription_tier ON platform.tenants(subscription_tier);
CREATE INDEX idx_tenants_deployment_model ON platform.tenants(deployment_model);
CREATE INDEX idx_tenants_stripe_customer_id ON platform.tenants(stripe_customer_id);
CREATE INDEX idx_tenants_created_at ON platform.tenants(created_at);
CREATE INDEX idx_tenants_trial_ends_at ON platform.tenants(trial_ends_at)
    WHERE status = 'trial';
CREATE INDEX idx_tenants_suspended_at ON platform.tenants(suspended_at)
    WHERE status = 'suspended';
CREATE INDEX idx_tenants_cancellation_effective ON platform.tenants(cancellation_effective_at)
    WHERE status = 'pending_cancellation';
CREATE INDEX idx_tenants_environment ON platform.tenants(environment);
CREATE INDEX idx_tenants_parent ON platform.tenants(parent_tenant_id)
    WHERE parent_tenant_id IS NOT NULL;
CREATE INDEX idx_tenants_tags ON platform.tenants USING GIN(tags);
CREATE INDEX idx_tenants_metadata ON platform.tenants USING GIN(metadata jsonb_path_ops);

-- Trigger for updated_at
CREATE TRIGGER trg_tenants_updated_at
    BEFORE UPDATE ON platform.tenants
    FOR EACH ROW
    EXECUTE FUNCTION platform.update_timestamp();

-- Trigger for version increment
CREATE TRIGGER trg_tenants_version
    BEFORE UPDATE ON platform.tenants
    FOR EACH ROW
    EXECUTE FUNCTION platform.increment_version();
```

### 2. tenant_settings

Stores configurable settings for each tenant.

```sql
CREATE TABLE platform.tenant_settings (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id) ON DELETE CASCADE,

    -- Setting Identification
    category                    VARCHAR(100) NOT NULL,
    setting_key                 VARCHAR(255) NOT NULL,

    -- Setting Value
    value_type                  VARCHAR(50) NOT NULL DEFAULT 'string',
    value_string                TEXT,
    value_integer               BIGINT,
    value_decimal               DECIMAL(19,4),
    value_boolean               BOOLEAN,
    value_json                  JSONB,
    value_encrypted             BYTEA,

    -- Setting Metadata
    display_name                VARCHAR(255),
    description                 TEXT,
    is_sensitive                BOOLEAN DEFAULT FALSE,
    is_readonly                 BOOLEAN DEFAULT FALSE,
    is_inherited                BOOLEAN DEFAULT FALSE,
    inherited_from              UUID REFERENCES platform.tenant_settings(id),

    -- Validation
    validation_rules            JSONB,
    allowed_values              JSONB,
    min_value                   DECIMAL(19,4),
    max_value                   DECIMAL(19,4),
    regex_pattern               VARCHAR(500),

    -- Override Tracking
    default_value               TEXT,
    is_default                  BOOLEAN DEFAULT TRUE,
    overridden_at               TIMESTAMPTZ,
    overridden_by               UUID,

    -- Effective Dates
    effective_from              TIMESTAMPTZ DEFAULT NOW(),
    effective_to                TIMESTAMPTZ,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_tenant_setting UNIQUE (tenant_id, category, setting_key, effective_from),
    CONSTRAINT chk_value_type CHECK (value_type IN (
        'string', 'integer', 'decimal', 'boolean', 'json',
        'encrypted', 'date', 'datetime', 'duration', 'url', 'email'
    )),
    CONSTRAINT chk_effective_dates CHECK (
        effective_to IS NULL OR effective_to > effective_from
    )
);

-- Indexes
CREATE INDEX idx_tenant_settings_tenant ON platform.tenant_settings(tenant_id);
CREATE INDEX idx_tenant_settings_category ON platform.tenant_settings(category);
CREATE INDEX idx_tenant_settings_key ON platform.tenant_settings(setting_key);
CREATE INDEX idx_tenant_settings_lookup ON platform.tenant_settings(tenant_id, category, setting_key);
CREATE INDEX idx_tenant_settings_effective ON platform.tenant_settings(effective_from, effective_to);
CREATE INDEX idx_tenant_settings_inherited ON platform.tenant_settings(inherited_from)
    WHERE inherited_from IS NOT NULL;

-- Partial index for current settings
CREATE INDEX idx_tenant_settings_current ON platform.tenant_settings(tenant_id, category, setting_key)
    WHERE effective_to IS NULL;

-- Trigger for updated_at
CREATE TRIGGER trg_tenant_settings_updated_at
    BEFORE UPDATE ON platform.tenant_settings
    FOR EACH ROW
    EXECUTE FUNCTION platform.update_timestamp();
```

### 3. tenant_features

Feature flags and entitlements per tenant.

```sql
CREATE TABLE platform.tenant_features (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id) ON DELETE CASCADE,

    -- Feature Identification
    feature_code                VARCHAR(100) NOT NULL,
    feature_name                VARCHAR(255) NOT NULL,
    feature_category            VARCHAR(100) NOT NULL,

    -- Feature State
    is_enabled                  BOOLEAN NOT NULL DEFAULT FALSE,
    enabled_at                  TIMESTAMPTZ,
    enabled_by                  UUID,
    disabled_at                 TIMESTAMPTZ,
    disabled_by                 UUID,

    -- Feature Configuration
    configuration               JSONB DEFAULT '{}'::jsonb,

    -- Entitlement Limits
    usage_limit                 BIGINT,
    usage_period                VARCHAR(50),
    current_usage               BIGINT DEFAULT 0,
    usage_reset_at              TIMESTAMPTZ,
    overage_allowed             BOOLEAN DEFAULT FALSE,
    overage_rate                DECIMAL(19,4),

    -- Inheritance
    is_inherited                BOOLEAN DEFAULT FALSE,
    inherited_from_tier         VARCHAR(50),
    is_override                 BOOLEAN DEFAULT FALSE,
    override_reason             TEXT,
    override_expires_at         TIMESTAMPTZ,

    -- Trial/Beta
    is_beta                     BOOLEAN DEFAULT FALSE,
    beta_enrolled_at            TIMESTAMPTZ,
    beta_feedback               JSONB,

    -- Effective Dates
    effective_from              TIMESTAMPTZ DEFAULT NOW(),
    effective_to                TIMESTAMPTZ,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_tenant_feature UNIQUE (tenant_id, feature_code),
    CONSTRAINT chk_usage_period CHECK (usage_period IS NULL OR usage_period IN (
        'hourly', 'daily', 'weekly', 'monthly', 'quarterly', 'yearly', 'lifetime'
    )),
    CONSTRAINT chk_feature_category CHECK (feature_category IN (
        'core', 'advanced', 'integration', 'compliance', 'reporting',
        'automation', 'api', 'support', 'storage', 'compute'
    ))
);

-- Indexes
CREATE INDEX idx_tenant_features_tenant ON platform.tenant_features(tenant_id);
CREATE INDEX idx_tenant_features_code ON platform.tenant_features(feature_code);
CREATE INDEX idx_tenant_features_enabled ON platform.tenant_features(tenant_id, is_enabled)
    WHERE is_enabled = TRUE;
CREATE INDEX idx_tenant_features_category ON platform.tenant_features(feature_category);
CREATE INDEX idx_tenant_features_beta ON platform.tenant_features(feature_code)
    WHERE is_beta = TRUE;
CREATE INDEX idx_tenant_features_override_expires ON platform.tenant_features(override_expires_at)
    WHERE override_expires_at IS NOT NULL;
CREATE INDEX idx_tenant_features_usage_reset ON platform.tenant_features(usage_reset_at)
    WHERE usage_limit IS NOT NULL;

-- Trigger for updated_at
CREATE TRIGGER trg_tenant_features_updated_at
    BEFORE UPDATE ON platform.tenant_features
    FOR EACH ROW
    EXECUTE FUNCTION platform.update_timestamp();
```

### 4. tenant_billing

Billing and subscription information for tenants.

```sql
CREATE TABLE platform.tenant_billing (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id) ON DELETE CASCADE,

    -- Subscription Information
    subscription_status         VARCHAR(50) NOT NULL DEFAULT 'inactive',
    billing_cycle               VARCHAR(50) NOT NULL DEFAULT 'monthly',
    billing_anchor_day          INTEGER CHECK (billing_anchor_day BETWEEN 1 AND 28),

    -- Plan Details
    plan_id                     VARCHAR(100) NOT NULL,
    plan_name                   VARCHAR(255) NOT NULL,
    base_price                  DECIMAL(19,4) NOT NULL,
    currency                    CHAR(3) NOT NULL DEFAULT 'USD',

    -- Pricing Model
    pricing_model               VARCHAR(50) NOT NULL DEFAULT 'flat',
    per_user_price              DECIMAL(19,4),
    per_loan_price              DECIMAL(19,4),
    included_users              INTEGER,
    included_loans_monthly      INTEGER,

    -- Current Billing Period
    current_period_start        TIMESTAMPTZ,
    current_period_end          TIMESTAMPTZ,

    -- Usage Tracking
    active_users_count          INTEGER DEFAULT 0,
    loans_this_period           INTEGER DEFAULT 0,
    storage_gb_used             DECIMAL(10,2) DEFAULT 0,
    api_calls_this_period       BIGINT DEFAULT 0,

    -- Stripe Integration
    stripe_subscription_id      VARCHAR(255),
    stripe_subscription_status  VARCHAR(50),
    stripe_price_id             VARCHAR(255),
    stripe_current_period_end   TIMESTAMPTZ,
    stripe_cancel_at_period_end BOOLEAN DEFAULT FALSE,

    -- Payment Information
    payment_method_type         VARCHAR(50),
    payment_method_last4        VARCHAR(4),
    payment_method_expiry       VARCHAR(7),

    -- Billing Contact Override
    billing_email               VARCHAR(255),
    billing_name                VARCHAR(255),
    billing_address             JSONB,

    -- Discounts
    discount_type               VARCHAR(50),
    discount_percent            DECIMAL(5,2),
    discount_amount             DECIMAL(19,4),
    discount_reason             TEXT,
    discount_expires_at         TIMESTAMPTZ,

    -- Contract Terms
    contract_start_date         DATE,
    contract_end_date           DATE,
    contract_value              DECIMAL(19,4),
    contract_document_id        UUID,
    auto_renew                  BOOLEAN DEFAULT TRUE,
    renewal_notice_days         INTEGER DEFAULT 30,

    -- Revenue Recognition
    mrr                         DECIMAL(19,4),
    arr                         DECIMAL(19,4),
    ltv_estimate                DECIMAL(19,4),

    -- Invoicing
    invoice_prefix              VARCHAR(20),
    next_invoice_sequence       INTEGER DEFAULT 1,
    tax_exempt                  BOOLEAN DEFAULT FALSE,
    tax_id                      VARCHAR(50),

    -- Payment Terms
    payment_terms_days          INTEGER DEFAULT 0,
    late_fee_percent            DECIMAL(5,2),
    grace_period_days           INTEGER DEFAULT 3,

    -- Dunning
    past_due_since              TIMESTAMPTZ,
    dunning_stage               INTEGER DEFAULT 0,
    last_dunning_at             TIMESTAMPTZ,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_tenant_billing UNIQUE (tenant_id),
    CONSTRAINT chk_subscription_status CHECK (subscription_status IN (
        'inactive', 'trialing', 'active', 'past_due', 'canceled',
        'unpaid', 'paused', 'incomplete'
    )),
    CONSTRAINT chk_billing_cycle CHECK (billing_cycle IN (
        'monthly', 'quarterly', 'semi_annual', 'annual', 'custom'
    )),
    CONSTRAINT chk_pricing_model CHECK (pricing_model IN (
        'flat', 'per_user', 'per_loan', 'tiered', 'usage_based', 'hybrid'
    )),
    CONSTRAINT chk_discount_type CHECK (discount_type IS NULL OR discount_type IN (
        'percent', 'fixed', 'promotional', 'volume', 'loyalty', 'partner'
    ))
);

-- Indexes
CREATE INDEX idx_tenant_billing_tenant ON platform.tenant_billing(tenant_id);
CREATE INDEX idx_tenant_billing_stripe_sub ON platform.tenant_billing(stripe_subscription_id);
CREATE INDEX idx_tenant_billing_status ON platform.tenant_billing(subscription_status);
CREATE INDEX idx_tenant_billing_period_end ON platform.tenant_billing(current_period_end);
CREATE INDEX idx_tenant_billing_contract_end ON platform.tenant_billing(contract_end_date)
    WHERE contract_end_date IS NOT NULL;
CREATE INDEX idx_tenant_billing_past_due ON platform.tenant_billing(past_due_since)
    WHERE past_due_since IS NOT NULL;
CREATE INDEX idx_tenant_billing_plan ON platform.tenant_billing(plan_id);

-- Trigger for updated_at
CREATE TRIGGER trg_tenant_billing_updated_at
    BEFORE UPDATE ON platform.tenant_billing
    FOR EACH ROW
    EXECUTE FUNCTION platform.update_timestamp();
```

### 5. tenant_domains

Custom domain configuration for tenant white-labeling.

```sql
CREATE TABLE platform.tenant_domains (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id) ON DELETE CASCADE,

    -- Domain Information
    domain_name                 VARCHAR(255) NOT NULL,
    domain_type                 VARCHAR(50) NOT NULL DEFAULT 'custom',
    is_primary                  BOOLEAN DEFAULT FALSE,

    -- Verification
    verification_status         VARCHAR(50) NOT NULL DEFAULT 'pending',
    verification_method         VARCHAR(50) NOT NULL DEFAULT 'dns_txt',
    verification_token          VARCHAR(255) NOT NULL,
    verification_value          TEXT,
    verification_started_at     TIMESTAMPTZ,
    verification_completed_at   TIMESTAMPTZ,
    verification_expires_at     TIMESTAMPTZ,
    verification_attempts       INTEGER DEFAULT 0,
    last_verification_error     TEXT,

    -- DNS Configuration
    dns_configured              BOOLEAN DEFAULT FALSE,
    dns_cname_target            VARCHAR(255),
    dns_a_record                INET,
    dns_last_checked_at         TIMESTAMPTZ,

    -- SSL/TLS
    ssl_status                  VARCHAR(50) DEFAULT 'pending',
    ssl_certificate_id          VARCHAR(255),
    ssl_issued_at               TIMESTAMPTZ,
    ssl_expires_at              TIMESTAMPTZ,
    ssl_auto_renew              BOOLEAN DEFAULT TRUE,

    -- Routing
    routing_enabled             BOOLEAN DEFAULT FALSE,
    routing_path_prefix         VARCHAR(100),
    routing_backend_url         VARCHAR(500),

    -- CDN Configuration
    cdn_enabled                 BOOLEAN DEFAULT FALSE,
    cdn_distribution_id         VARCHAR(100),
    cdn_status                  VARCHAR(50),

    -- Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'pending',
    activated_at                TIMESTAMPTZ,
    deactivated_at              TIMESTAMPTZ,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_domain_name UNIQUE (domain_name),
    CONSTRAINT chk_domain_type CHECK (domain_type IN (
        'platform', 'custom', 'subdomain', 'vanity'
    )),
    CONSTRAINT chk_verification_status CHECK (verification_status IN (
        'pending', 'in_progress', 'verified', 'failed', 'expired'
    )),
    CONSTRAINT chk_verification_method CHECK (verification_method IN (
        'dns_txt', 'dns_cname', 'http_file', 'email', 'manual'
    )),
    CONSTRAINT chk_ssl_status CHECK (ssl_status IN (
        'pending', 'issuing', 'active', 'expiring_soon', 'expired', 'failed'
    )),
    CONSTRAINT chk_domain_status CHECK (status IN (
        'pending', 'verifying', 'active', 'suspended', 'deactivated'
    ))
);

-- Indexes
CREATE INDEX idx_tenant_domains_tenant ON platform.tenant_domains(tenant_id);
CREATE INDEX idx_tenant_domains_name ON platform.tenant_domains(domain_name);
CREATE INDEX idx_tenant_domains_primary ON platform.tenant_domains(tenant_id, is_primary)
    WHERE is_primary = TRUE;
CREATE INDEX idx_tenant_domains_verification ON platform.tenant_domains(verification_status);
CREATE INDEX idx_tenant_domains_ssl_expires ON platform.tenant_domains(ssl_expires_at)
    WHERE ssl_status = 'active';
CREATE INDEX idx_tenant_domains_status ON platform.tenant_domains(status);

-- Partial index for active domains
CREATE INDEX idx_tenant_domains_active ON platform.tenant_domains(domain_name)
    WHERE status = 'active';

-- Trigger for updated_at
CREATE TRIGGER trg_tenant_domains_updated_at
    BEFORE UPDATE ON platform.tenant_domains
    FOR EACH ROW
    EXECUTE FUNCTION platform.update_timestamp();

-- Ensure only one primary domain per tenant
CREATE UNIQUE INDEX idx_tenant_domains_single_primary
    ON platform.tenant_domains(tenant_id)
    WHERE is_primary = TRUE;
```

### 6. tenant_branding

White-label branding configuration for each tenant.

```sql
CREATE TABLE platform.tenant_branding (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id) ON DELETE CASCADE,

    -- Brand Identity
    brand_name                  VARCHAR(255) NOT NULL,
    tagline                     VARCHAR(500),
    legal_entity_name           VARCHAR(255),

    -- Logo Assets
    logo_primary_url            VARCHAR(500),
    logo_primary_key            VARCHAR(255),
    logo_inverted_url           VARCHAR(500),
    logo_inverted_key           VARCHAR(255),
    logo_icon_url               VARCHAR(500),
    logo_icon_key               VARCHAR(255),
    favicon_url                 VARCHAR(500),
    favicon_key                 VARCHAR(255),

    -- Color Scheme
    color_primary               VARCHAR(7),
    color_primary_dark          VARCHAR(7),
    color_primary_light         VARCHAR(7),
    color_secondary             VARCHAR(7),
    color_accent                VARCHAR(7),
    color_success               VARCHAR(7),
    color_warning               VARCHAR(7),
    color_error                 VARCHAR(7),
    color_background            VARCHAR(7),
    color_surface               VARCHAR(7),
    color_text_primary          VARCHAR(7),
    color_text_secondary        VARCHAR(7),

    -- Typography
    font_family_primary         VARCHAR(255) DEFAULT 'Inter',
    font_family_secondary       VARCHAR(255),
    font_family_monospace       VARCHAR(255) DEFAULT 'JetBrains Mono',
    font_cdn_urls               JSONB DEFAULT '[]'::jsonb,

    -- Theme Settings
    theme_mode                  VARCHAR(20) DEFAULT 'light',
    theme_custom_css            TEXT,
    theme_custom_css_hash       VARCHAR(64),

    -- Email Branding
    email_header_html           TEXT,
    email_footer_html           TEXT,
    email_from_name             VARCHAR(255),
    email_from_address          VARCHAR(255),
    email_reply_to              VARCHAR(255),

    -- Document Branding
    document_header_html        TEXT,
    document_footer_html        TEXT,
    document_watermark_text     VARCHAR(255),
    document_letterhead_url     VARCHAR(500),

    -- Portal Customization
    portal_welcome_message      TEXT,
    portal_help_url             VARCHAR(500),
    portal_support_email        VARCHAR(255),
    portal_support_phone        VARCHAR(50),
    portal_custom_links         JSONB DEFAULT '[]'::jsonb,

    -- Login Page
    login_background_url        VARCHAR(500),
    login_background_key        VARCHAR(255),
    login_welcome_text          TEXT,
    login_custom_html           TEXT,

    -- Social & Links
    website_url                 VARCHAR(500),
    privacy_policy_url          VARCHAR(500),
    terms_of_service_url        VARCHAR(500),
    social_links                JSONB DEFAULT '{}'::jsonb,

    -- Compliance Badges
    compliance_badges           JSONB DEFAULT '[]'::jsonb,

    -- Localization
    default_locale              VARCHAR(10) DEFAULT 'en-US',
    supported_locales           VARCHAR(10)[] DEFAULT '{en-US}',
    date_format                 VARCHAR(50) DEFAULT 'MM/DD/YYYY',
    time_format                 VARCHAR(50) DEFAULT 'h:mm A',
    timezone                    VARCHAR(100) DEFAULT 'America/New_York',
    currency_format             VARCHAR(50) DEFAULT 'USD',

    -- Feature Flags
    show_powered_by             BOOLEAN DEFAULT TRUE,
    custom_login_enabled        BOOLEAN DEFAULT FALSE,
    custom_portal_enabled       BOOLEAN DEFAULT FALSE,

    -- Versioning
    published_version           INTEGER DEFAULT 0,
    draft_config                JSONB,
    last_published_at           TIMESTAMPTZ,
    last_published_by           UUID,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_tenant_branding UNIQUE (tenant_id),
    CONSTRAINT chk_theme_mode CHECK (theme_mode IN ('light', 'dark', 'system', 'custom')),
    CONSTRAINT chk_color_format CHECK (
        color_primary IS NULL OR color_primary ~ '^#[0-9A-Fa-f]{6}$'
    )
);

-- Indexes
CREATE INDEX idx_tenant_branding_tenant ON platform.tenant_branding(tenant_id);
CREATE INDEX idx_tenant_branding_locale ON platform.tenant_branding(default_locale);

-- Trigger for updated_at
CREATE TRIGGER trg_tenant_branding_updated_at
    BEFORE UPDATE ON platform.tenant_branding
    FOR EACH ROW
    EXECUTE FUNCTION platform.update_timestamp();
```

### 7. tenant_api_quotas

API rate limiting and quota management per tenant.

```sql
CREATE TABLE platform.tenant_api_quotas (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id) ON DELETE CASCADE,

    -- Quota Identification
    quota_type                  VARCHAR(50) NOT NULL,
    resource_type               VARCHAR(100),
    endpoint_pattern            VARCHAR(255),

    -- Rate Limits
    requests_per_second         INTEGER,
    requests_per_minute         INTEGER,
    requests_per_hour           INTEGER,
    requests_per_day            INTEGER,
    requests_per_month          BIGINT,

    -- Concurrent Limits
    max_concurrent_requests     INTEGER DEFAULT 100,
    max_connections             INTEGER DEFAULT 50,

    -- Payload Limits
    max_request_size_bytes      BIGINT DEFAULT 10485760,
    max_response_size_bytes     BIGINT DEFAULT 52428800,
    max_batch_size              INTEGER DEFAULT 100,

    -- Timeout Configuration
    request_timeout_ms          INTEGER DEFAULT 30000,
    connection_timeout_ms       INTEGER DEFAULT 5000,

    -- Current Usage (Updated by Rate Limiter)
    current_second_count        INTEGER DEFAULT 0,
    current_minute_count        INTEGER DEFAULT 0,
    current_hour_count          INTEGER DEFAULT 0,
    current_day_count           INTEGER DEFAULT 0,
    current_month_count         BIGINT DEFAULT 0,
    usage_reset_at              TIMESTAMPTZ,

    -- Burst Configuration
    burst_limit                 INTEGER,
    burst_window_seconds        INTEGER DEFAULT 1,

    -- Throttling Behavior
    throttle_strategy           VARCHAR(50) DEFAULT 'reject',
    throttle_retry_after        INTEGER DEFAULT 60,

    -- Overage Handling
    overage_allowed             BOOLEAN DEFAULT FALSE,
    overage_limit_percent       INTEGER DEFAULT 10,
    overage_rate_per_request    DECIMAL(10,6),
    overage_this_period         BIGINT DEFAULT 0,

    -- Priority
    priority_tier               INTEGER DEFAULT 5,

    -- Effective Dates
    effective_from              TIMESTAMPTZ DEFAULT NOW(),
    effective_to                TIMESTAMPTZ,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_tenant_api_quota UNIQUE (tenant_id, quota_type, resource_type, endpoint_pattern),
    CONSTRAINT chk_quota_type CHECK (quota_type IN (
        'global', 'endpoint', 'resource', 'operation', 'webhook', 'bulk', 'report'
    )),
    CONSTRAINT chk_throttle_strategy CHECK (throttle_strategy IN (
        'reject', 'queue', 'degrade', 'circuit_break'
    )),
    CONSTRAINT chk_priority_tier CHECK (priority_tier BETWEEN 1 AND 10)
);

-- Indexes
CREATE INDEX idx_tenant_api_quotas_tenant ON platform.tenant_api_quotas(tenant_id);
CREATE INDEX idx_tenant_api_quotas_type ON platform.tenant_api_quotas(quota_type);
CREATE INDEX idx_tenant_api_quotas_endpoint ON platform.tenant_api_quotas(endpoint_pattern)
    WHERE endpoint_pattern IS NOT NULL;
CREATE INDEX idx_tenant_api_quotas_effective ON platform.tenant_api_quotas(effective_from, effective_to);
CREATE INDEX idx_tenant_api_quotas_priority ON platform.tenant_api_quotas(priority_tier);

-- Trigger for updated_at
CREATE TRIGGER trg_tenant_api_quotas_updated_at
    BEFORE UPDATE ON platform.tenant_api_quotas
    FOR EACH ROW
    EXECUTE FUNCTION platform.update_timestamp();
```

### 8. tenant_audit_log

Comprehensive audit logging for tenant-level operations.

```sql
CREATE TABLE platform.tenant_audit_log (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID REFERENCES platform.tenants(id) ON DELETE SET NULL,

    -- Event Identification
    event_id                    VARCHAR(100) NOT NULL,
    event_type                  VARCHAR(100) NOT NULL,
    event_category              VARCHAR(50) NOT NULL,
    event_severity              VARCHAR(20) NOT NULL DEFAULT 'info',

    -- Actor Information
    actor_type                  VARCHAR(50) NOT NULL,
    actor_id                    UUID,
    actor_email                 VARCHAR(255),
    actor_name                  VARCHAR(255),
    actor_ip_address            INET,
    actor_user_agent            TEXT,
    actor_session_id            VARCHAR(255),

    -- Resource Information
    resource_type               VARCHAR(100) NOT NULL,
    resource_id                 UUID,
    resource_name               VARCHAR(255),
    resource_path               TEXT,

    -- Action Details
    action                      VARCHAR(100) NOT NULL,
    action_result               VARCHAR(50) NOT NULL,
    action_duration_ms          INTEGER,

    -- Change Tracking
    previous_state              JSONB,
    new_state                   JSONB,
    changed_fields              VARCHAR(255)[],
    change_summary              TEXT,

    -- Request Context
    request_id                  VARCHAR(100),
    correlation_id              VARCHAR(100),
    api_version                 VARCHAR(20),
    endpoint                    VARCHAR(500),
    http_method                 VARCHAR(10),
    http_status_code            INTEGER,

    -- Geographic Context
    geo_country                 CHAR(2),
    geo_region                  VARCHAR(100),
    geo_city                    VARCHAR(100),

    -- Additional Context
    context                     JSONB DEFAULT '{}'::jsonb,
    tags                        VARCHAR(100)[] DEFAULT '{}',

    -- Error Information
    error_code                  VARCHAR(50),
    error_message               TEXT,
    error_stack                 TEXT,

    -- Compliance
    compliance_relevant         BOOLEAN DEFAULT FALSE,
    retention_category          VARCHAR(50) DEFAULT 'standard',

    -- Timestamps
    occurred_at                 TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    processed_at                TIMESTAMPTZ,

    -- Constraints
    CONSTRAINT chk_event_category CHECK (event_category IN (
        'authentication', 'authorization', 'configuration', 'billing',
        'provisioning', 'data_access', 'admin', 'system', 'security', 'compliance'
    )),
    CONSTRAINT chk_event_severity CHECK (event_severity IN (
        'debug', 'info', 'notice', 'warning', 'error', 'critical', 'alert'
    )),
    CONSTRAINT chk_actor_type CHECK (actor_type IN (
        'user', 'admin', 'system', 'api_key', 'service_account',
        'webhook', 'scheduler', 'migration'
    )),
    CONSTRAINT chk_action_result CHECK (action_result IN (
        'success', 'failure', 'partial', 'pending', 'skipped', 'unauthorized'
    )),
    CONSTRAINT chk_retention_category CHECK (retention_category IN (
        'standard', 'extended', 'compliance', 'legal_hold', 'permanent'
    ))
) PARTITION BY RANGE (occurred_at);

-- Create partitions (monthly)
CREATE TABLE platform.tenant_audit_log_y2024m01 PARTITION OF platform.tenant_audit_log
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
CREATE TABLE platform.tenant_audit_log_y2024m02 PARTITION OF platform.tenant_audit_log
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');
-- Additional partitions created via automation

-- Indexes (created on each partition)
CREATE INDEX idx_tenant_audit_log_tenant ON platform.tenant_audit_log(tenant_id);
CREATE INDEX idx_tenant_audit_log_occurred ON platform.tenant_audit_log(occurred_at);
CREATE INDEX idx_tenant_audit_log_event_type ON platform.tenant_audit_log(event_type);
CREATE INDEX idx_tenant_audit_log_actor ON platform.tenant_audit_log(actor_id);
CREATE INDEX idx_tenant_audit_log_resource ON platform.tenant_audit_log(resource_type, resource_id);
CREATE INDEX idx_tenant_audit_log_action ON platform.tenant_audit_log(action, action_result);
CREATE INDEX idx_tenant_audit_log_correlation ON platform.tenant_audit_log(correlation_id)
    WHERE correlation_id IS NOT NULL;
CREATE INDEX idx_tenant_audit_log_compliance ON platform.tenant_audit_log(tenant_id, occurred_at)
    WHERE compliance_relevant = TRUE;
CREATE INDEX idx_tenant_audit_log_security ON platform.tenant_audit_log(event_category, occurred_at)
    WHERE event_category = 'security';
CREATE INDEX idx_tenant_audit_log_errors ON platform.tenant_audit_log(occurred_at)
    WHERE action_result IN ('failure', 'unauthorized');
CREATE INDEX idx_tenant_audit_log_tags ON platform.tenant_audit_log USING GIN(tags);
CREATE INDEX idx_tenant_audit_log_context ON platform.tenant_audit_log USING GIN(context jsonb_path_ops);
```

---

## Schema Management Tables

### 9. schema_registry

Tracks all tenant schemas and their versions.

```sql
CREATE TABLE platform.schema_registry (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id) ON DELETE CASCADE,

    -- Schema Information
    schema_name                 VARCHAR(100) NOT NULL,
    schema_version              INTEGER NOT NULL DEFAULT 1,
    database_host               VARCHAR(255) NOT NULL,
    database_port               INTEGER NOT NULL DEFAULT 5432,
    database_name               VARCHAR(100) NOT NULL,

    -- Connection Pool
    pool_min_connections        INTEGER DEFAULT 2,
    pool_max_connections        INTEGER DEFAULT 20,
    pool_idle_timeout_ms        INTEGER DEFAULT 30000,

    -- Schema State
    status                      VARCHAR(50) NOT NULL DEFAULT 'pending',
    size_bytes                  BIGINT DEFAULT 0,
    table_count                 INTEGER DEFAULT 0,
    last_size_check_at          TIMESTAMPTZ,

    -- Migration Tracking
    current_migration           VARCHAR(100),
    last_migration_at           TIMESTAMPTZ,
    pending_migrations          VARCHAR(100)[] DEFAULT '{}',
    failed_migrations           VARCHAR(100)[] DEFAULT '{}',

    -- Replication (for dedicated instances)
    replication_enabled         BOOLEAN DEFAULT FALSE,
    replication_lag_ms          INTEGER,
    last_replication_check_at   TIMESTAMPTZ,

    -- Backup Information
    last_backup_at              TIMESTAMPTZ,
    backup_retention_days       INTEGER DEFAULT 30,
    backup_location             VARCHAR(500),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_schema_registry UNIQUE (tenant_id),
    CONSTRAINT uq_schema_name UNIQUE (schema_name),
    CONSTRAINT chk_schema_status CHECK (status IN (
        'pending', 'creating', 'active', 'migrating', 'maintenance',
        'suspended', 'archiving', 'archived', 'deleting', 'deleted'
    ))
);

-- Indexes
CREATE INDEX idx_schema_registry_tenant ON platform.schema_registry(tenant_id);
CREATE INDEX idx_schema_registry_status ON platform.schema_registry(status);
CREATE INDEX idx_schema_registry_database ON platform.schema_registry(database_host, database_name);
CREATE INDEX idx_schema_registry_pending_migrations ON platform.schema_registry(id)
    WHERE array_length(pending_migrations, 1) > 0;

-- Trigger for updated_at
CREATE TRIGGER trg_schema_registry_updated_at
    BEFORE UPDATE ON platform.schema_registry
    FOR EACH ROW
    EXECUTE FUNCTION platform.update_timestamp();
```

### 10. schema_migrations

Tracks database migrations for tenant schemas.

```sql
CREATE TABLE platform.schema_migrations (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    schema_registry_id          UUID NOT NULL REFERENCES platform.schema_registry(id) ON DELETE CASCADE,

    -- Migration Identification
    migration_id                VARCHAR(100) NOT NULL,
    migration_name              VARCHAR(255) NOT NULL,
    migration_version           INTEGER NOT NULL,
    migration_checksum          VARCHAR(64) NOT NULL,

    -- Execution Details
    status                      VARCHAR(50) NOT NULL DEFAULT 'pending',
    started_at                  TIMESTAMPTZ,
    completed_at                TIMESTAMPTZ,
    duration_ms                 INTEGER,

    -- Script Content
    up_script                   TEXT NOT NULL,
    down_script                 TEXT,
    script_type                 VARCHAR(50) DEFAULT 'sql',

    -- Execution Attempts
    attempt_count               INTEGER DEFAULT 0,
    last_attempt_at             TIMESTAMPTZ,
    last_error                  TEXT,

    -- Rollback Information
    rolled_back_at              TIMESTAMPTZ,
    rolled_back_by              UUID,
    rollback_reason             TEXT,

    -- Dependencies
    depends_on                  VARCHAR(100)[] DEFAULT '{}',

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    applied_by                  UUID,

    -- Constraints
    CONSTRAINT uq_schema_migration UNIQUE (schema_registry_id, migration_id),
    CONSTRAINT chk_migration_status CHECK (status IN (
        'pending', 'running', 'completed', 'failed', 'rolled_back', 'skipped'
    )),
    CONSTRAINT chk_script_type CHECK (script_type IN ('sql', 'go', 'shell'))
);

-- Indexes
CREATE INDEX idx_schema_migrations_registry ON platform.schema_migrations(schema_registry_id);
CREATE INDEX idx_schema_migrations_status ON platform.schema_migrations(status);
CREATE INDEX idx_schema_migrations_version ON platform.schema_migrations(migration_version);
CREATE INDEX idx_schema_migrations_pending ON platform.schema_migrations(schema_registry_id)
    WHERE status = 'pending';
```

### 11. dedicated_instances

Configuration for enterprise customers with dedicated database instances.

```sql
CREATE TABLE platform.dedicated_instances (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL REFERENCES platform.tenants(id) ON DELETE CASCADE,

    -- Instance Identification
    instance_name               VARCHAR(100) NOT NULL,
    instance_type               VARCHAR(50) NOT NULL,

    -- AWS RDS Configuration
    aws_region                  VARCHAR(50) NOT NULL,
    aws_availability_zone       VARCHAR(50),
    aws_instance_class          VARCHAR(50) NOT NULL,
    aws_rds_identifier          VARCHAR(100),
    aws_rds_arn                 VARCHAR(500),
    aws_rds_endpoint            VARCHAR(255),
    aws_rds_port                INTEGER DEFAULT 5432,

    -- Storage Configuration
    storage_type                VARCHAR(50) DEFAULT 'gp3',
    storage_size_gb             INTEGER NOT NULL,
    storage_iops                INTEGER,
    storage_throughput_mbps     INTEGER,
    storage_encrypted           BOOLEAN DEFAULT TRUE,
    storage_kms_key_id          VARCHAR(500),

    -- Performance
    max_connections             INTEGER DEFAULT 1000,
    allocated_memory_gb         INTEGER,

    -- High Availability
    multi_az                    BOOLEAN DEFAULT TRUE,
    replica_count               INTEGER DEFAULT 0,
    read_replica_endpoints      JSONB DEFAULT '[]'::jsonb,

    -- Backup Configuration
    backup_retention_days       INTEGER DEFAULT 35,
    backup_window               VARCHAR(50),
    maintenance_window          VARCHAR(50),

    -- Security
    vpc_security_group_ids      VARCHAR(100)[] DEFAULT '{}',
    subnet_group_name           VARCHAR(100),
    publicly_accessible         BOOLEAN DEFAULT FALSE,
    iam_auth_enabled            BOOLEAN DEFAULT TRUE,

    -- SSL/TLS
    ssl_mode                    VARCHAR(50) DEFAULT 'require',
    ca_certificate_identifier   VARCHAR(100),

    -- Monitoring
    enhanced_monitoring         BOOLEAN DEFAULT TRUE,
    monitoring_interval         INTEGER DEFAULT 60,
    performance_insights        BOOLEAN DEFAULT TRUE,
    cloudwatch_log_exports      VARCHAR(50)[] DEFAULT '{postgresql,upgrade}',

    -- Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'pending',
    provisioning_started_at     TIMESTAMPTZ,
    provisioning_completed_at   TIMESTAMPTZ,
    last_health_check_at        TIMESTAMPTZ,
    health_status               VARCHAR(50),

    -- Cost Tracking
    estimated_monthly_cost_usd  DECIMAL(10,2),
    actual_monthly_cost_usd     DECIMAL(10,2),

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                  UUID,
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_by                  UUID,
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT uq_dedicated_instance_tenant UNIQUE (tenant_id),
    CONSTRAINT uq_dedicated_instance_rds UNIQUE (aws_rds_identifier),
    CONSTRAINT chk_instance_type CHECK (instance_type IN (
        'rds_postgresql', 'aurora_postgresql', 'aurora_serverless'
    )),
    CONSTRAINT chk_instance_status CHECK (status IN (
        'pending', 'provisioning', 'available', 'modifying',
        'maintenance', 'failed', 'deleting', 'deleted'
    )),
    CONSTRAINT chk_storage_type CHECK (storage_type IN (
        'gp2', 'gp3', 'io1', 'io2', 'aurora'
    )),
    CONSTRAINT chk_ssl_mode CHECK (ssl_mode IN (
        'disable', 'allow', 'prefer', 'require', 'verify-ca', 'verify-full'
    ))
);

-- Indexes
CREATE INDEX idx_dedicated_instances_tenant ON platform.dedicated_instances(tenant_id);
CREATE INDEX idx_dedicated_instances_status ON platform.dedicated_instances(status);
CREATE INDEX idx_dedicated_instances_region ON platform.dedicated_instances(aws_region);
CREATE INDEX idx_dedicated_instances_rds ON platform.dedicated_instances(aws_rds_identifier);

-- Trigger for updated_at
CREATE TRIGGER trg_dedicated_instances_updated_at
    BEFORE UPDATE ON platform.dedicated_instances
    FOR EACH ROW
    EXECUTE FUNCTION platform.update_timestamp();
```

---

## Supporting Tables

### 12. subscription_tiers

Defines the available subscription tiers and their default limits.

```sql
CREATE TABLE platform.subscription_tiers (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tier Identification
    tier_code                   VARCHAR(50) NOT NULL UNIQUE,
    tier_name                   VARCHAR(255) NOT NULL,
    tier_description            TEXT,
    display_order               INTEGER NOT NULL DEFAULT 0,

    -- Pricing
    base_price_monthly          DECIMAL(19,4) NOT NULL,
    base_price_annual           DECIMAL(19,4),
    currency                    CHAR(3) NOT NULL DEFAULT 'USD',

    -- User Limits
    included_users              INTEGER,
    max_users                   INTEGER,
    per_user_price              DECIMAL(19,4),

    -- Loan Limits
    included_loans_monthly      INTEGER,
    max_loans_monthly           INTEGER,
    per_loan_price              DECIMAL(19,4),

    -- Storage Limits
    included_storage_gb         INTEGER NOT NULL DEFAULT 10,
    max_storage_gb              INTEGER,
    per_gb_price                DECIMAL(19,4),

    -- API Limits
    api_requests_monthly        BIGINT NOT NULL DEFAULT 100000,
    api_rate_limit_per_minute   INTEGER NOT NULL DEFAULT 60,

    -- Features (JSONB array of feature codes)
    included_features           JSONB NOT NULL DEFAULT '[]'::jsonb,

    -- Deployment Options
    deployment_models_allowed   VARCHAR(50)[] DEFAULT '{shared}',
    dedicated_instance_allowed  BOOLEAN DEFAULT FALSE,

    -- Support
    support_level               VARCHAR(50) NOT NULL DEFAULT 'standard',
    sla_uptime_percent          DECIMAL(5,2) DEFAULT 99.5,

    -- Trial
    trial_days                  INTEGER DEFAULT 14,
    trial_features              JSONB,

    -- Status
    is_active                   BOOLEAN DEFAULT TRUE,
    is_public                   BOOLEAN DEFAULT TRUE,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_support_level CHECK (support_level IN (
        'community', 'standard', 'priority', 'premium', 'enterprise'
    ))
);

-- Indexes
CREATE INDEX idx_subscription_tiers_active ON platform.subscription_tiers(is_active, is_public);
CREATE INDEX idx_subscription_tiers_order ON platform.subscription_tiers(display_order);

-- Trigger for updated_at
CREATE TRIGGER trg_subscription_tiers_updated_at
    BEFORE UPDATE ON platform.subscription_tiers
    FOR EACH ROW
    EXECUTE FUNCTION platform.update_timestamp();
```

### 13. feature_catalog

Master catalog of all available features.

```sql
CREATE TABLE platform.feature_catalog (
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Feature Identification
    feature_code                VARCHAR(100) NOT NULL UNIQUE,
    feature_name                VARCHAR(255) NOT NULL,
    feature_description         TEXT,
    feature_category            VARCHAR(100) NOT NULL,

    -- Display
    display_name                VARCHAR(255),
    display_order               INTEGER DEFAULT 0,
    icon_name                   VARCHAR(100),

    -- Configuration Schema
    configuration_schema        JSONB,
    default_configuration       JSONB DEFAULT '{}'::jsonb,

    -- Availability
    minimum_tier                VARCHAR(50),
    is_addon                    BOOLEAN DEFAULT FALSE,
    addon_price_monthly         DECIMAL(19,4),

    -- Usage Tracking
    has_usage_limit             BOOLEAN DEFAULT FALSE,
    default_usage_limit         BIGINT,
    usage_period                VARCHAR(50),
    usage_metric_name           VARCHAR(100),

    -- Status
    status                      VARCHAR(50) NOT NULL DEFAULT 'active',
    is_beta                     BOOLEAN DEFAULT FALSE,
    beta_enrollment_open        BOOLEAN DEFAULT FALSE,
    deprecation_date            DATE,

    -- Dependencies
    requires_features           VARCHAR(100)[] DEFAULT '{}',
    conflicts_with_features     VARCHAR(100)[] DEFAULT '{}',

    -- Documentation
    documentation_url           VARCHAR(500),
    release_notes               TEXT,

    -- Audit Fields
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    version                     INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT chk_feature_status CHECK (status IN (
        'draft', 'active', 'deprecated', 'retired'
    )),
    CONSTRAINT chk_feature_category CHECK (feature_category IN (
        'core', 'advanced', 'integration', 'compliance', 'reporting',
        'automation', 'api', 'support', 'storage', 'compute'
    ))
);

-- Indexes
CREATE INDEX idx_feature_catalog_category ON platform.feature_catalog(feature_category);
CREATE INDEX idx_feature_catalog_status ON platform.feature_catalog(status);
CREATE INDEX idx_feature_catalog_tier ON platform.feature_catalog(minimum_tier);
CREATE INDEX idx_feature_catalog_addon ON platform.feature_catalog(is_addon) WHERE is_addon = TRUE;

-- Trigger for updated_at
CREATE TRIGGER trg_feature_catalog_updated_at
    BEFORE UPDATE ON platform.feature_catalog
    FOR EACH ROW
    EXECUTE FUNCTION platform.update_timestamp();
```

---

## Platform Functions

### Utility Functions

```sql
-- Update timestamp function
CREATE OR REPLACE FUNCTION platform.update_timestamp()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Version increment function
CREATE OR REPLACE FUNCTION platform.increment_version()
RETURNS TRIGGER AS $$
BEGIN
    NEW.version = OLD.version + 1;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Tenant context function
CREATE OR REPLACE FUNCTION platform.set_tenant_context(p_tenant_id UUID)
RETURNS VOID AS $$
DECLARE
    v_schema_name VARCHAR(100);
BEGIN
    SELECT schema_name INTO v_schema_name
    FROM platform.schema_registry
    WHERE tenant_id = p_tenant_id;

    IF v_schema_name IS NULL THEN
        RAISE EXCEPTION 'Tenant schema not found for tenant_id: %', p_tenant_id;
    END IF;

    PERFORM set_config('app.current_tenant_id', p_tenant_id::text, true);
    PERFORM set_config('app.current_schema', v_schema_name, true);
    EXECUTE format('SET search_path TO %I, platform, public', v_schema_name);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Get current tenant function
CREATE OR REPLACE FUNCTION platform.get_current_tenant_id()
RETURNS UUID AS $$
BEGIN
    RETURN current_setting('app.current_tenant_id', true)::UUID;
EXCEPTION
    WHEN OTHERS THEN
        RETURN NULL;
END;
$$ LANGUAGE plpgsql STABLE;

-- Tenant isolation check function
CREATE OR REPLACE FUNCTION platform.verify_tenant_access(p_tenant_id UUID)
RETURNS BOOLEAN AS $$
DECLARE
    v_current_tenant UUID;
BEGIN
    v_current_tenant := platform.get_current_tenant_id();

    IF v_current_tenant IS NULL THEN
        RETURN FALSE;
    END IF;

    RETURN v_current_tenant = p_tenant_id;
END;
$$ LANGUAGE plpgsql STABLE;
```

---

## Row-Level Security Policies

```sql
-- Enable RLS on tenant tables
ALTER TABLE platform.tenant_settings ENABLE ROW LEVEL SECURITY;
ALTER TABLE platform.tenant_features ENABLE ROW LEVEL SECURITY;
ALTER TABLE platform.tenant_billing ENABLE ROW LEVEL SECURITY;
ALTER TABLE platform.tenant_domains ENABLE ROW LEVEL SECURITY;
ALTER TABLE platform.tenant_branding ENABLE ROW LEVEL SECURITY;
ALTER TABLE platform.tenant_api_quotas ENABLE ROW LEVEL SECURITY;

-- RLS Policies for tenant_settings
CREATE POLICY tenant_settings_isolation ON platform.tenant_settings
    FOR ALL
    USING (tenant_id = platform.get_current_tenant_id() OR
           current_setting('app.is_platform_admin', true)::boolean = true);

-- RLS Policies for tenant_features
CREATE POLICY tenant_features_isolation ON platform.tenant_features
    FOR ALL
    USING (tenant_id = platform.get_current_tenant_id() OR
           current_setting('app.is_platform_admin', true)::boolean = true);

-- RLS Policies for tenant_billing
CREATE POLICY tenant_billing_isolation ON platform.tenant_billing
    FOR ALL
    USING (tenant_id = platform.get_current_tenant_id() OR
           current_setting('app.is_platform_admin', true)::boolean = true);

-- RLS Policies for tenant_domains
CREATE POLICY tenant_domains_isolation ON platform.tenant_domains
    FOR ALL
    USING (tenant_id = platform.get_current_tenant_id() OR
           current_setting('app.is_platform_admin', true)::boolean = true);

-- RLS Policies for tenant_branding
CREATE POLICY tenant_branding_isolation ON platform.tenant_branding
    FOR ALL
    USING (tenant_id = platform.get_current_tenant_id() OR
           current_setting('app.is_platform_admin', true)::boolean = true);

-- RLS Policies for tenant_api_quotas
CREATE POLICY tenant_api_quotas_isolation ON platform.tenant_api_quotas
    FOR ALL
    USING (tenant_id = platform.get_current_tenant_id() OR
           current_setting('app.is_platform_admin', true)::boolean = true);
```

---

## Data Model Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              PLATFORM SCHEMA                                      │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                   │
│  ┌─────────────────┐     ┌──────────────────┐     ┌─────────────────────┐        │
│  │     tenants     │────▶│ tenant_settings  │     │ subscription_tiers  │        │
│  │                 │     └──────────────────┘     └─────────────────────┘        │
│  │  - id (PK)      │                                        │                    │
│  │  - slug         │     ┌──────────────────┐               │                    │
│  │  - legal_name   │────▶│ tenant_features  │◀──────────────┘                    │
│  │  - status       │     └──────────────────┘                                    │
│  │  - tier         │                              ┌─────────────────────┐        │
│  │  - deployment   │     ┌──────────────────┐     │  feature_catalog    │        │
│  └────────┬────────┘────▶│  tenant_billing  │     └─────────────────────┘        │
│           │              └──────────────────┘               │                    │
│           │                                                 │                    │
│           │              ┌──────────────────┐               │                    │
│           ├─────────────▶│  tenant_domains  │               │                    │
│           │              └──────────────────┘               │                    │
│           │                                                 │                    │
│           │              ┌──────────────────┐               │                    │
│           ├─────────────▶│ tenant_branding  │               │                    │
│           │              └──────────────────┘               │                    │
│           │                                                 │                    │
│           │              ┌──────────────────┐               │                    │
│           ├─────────────▶│tenant_api_quotas │               │                    │
│           │              └──────────────────┘               │                    │
│           │                                                 │                    │
│           │              ┌──────────────────┐               │                    │
│           ├─────────────▶│tenant_audit_log  │               │                    │
│           │              └──────────────────┘               │                    │
│           │                                                 │                    │
│           │              ┌──────────────────┐     ┌─────────────────────┐        │
│           └─────────────▶│ schema_registry  │────▶│ schema_migrations   │        │
│                          └────────┬─────────┘     └─────────────────────┘        │
│                                   │                                              │
│                          ┌────────▼─────────┐                                    │
│                          │dedicated_instances│                                   │
│                          └──────────────────┘                                    │
│                                                                                   │
└─────────────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────────────┐
│                         TENANT SCHEMAS (per tenant)                              │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                   │
│  Schema: tenant_{uuid}                                                           │
│  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐     │
│  │applications│ │  borrowers │ │   loans    │ │ documents  │ │   users    │     │
│  └────────────┘ └────────────┘ └────────────┘ └────────────┘ └────────────┘     │
│  ... (all tenant-specific tables)                                                │
│                                                                                   │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## Index Summary

| Table | Index Name | Columns | Purpose |
|-------|------------|---------|---------|
| tenants | idx_tenants_status | status | Filter by status |
| tenants | idx_tenants_subscription_tier | subscription_tier | Filter by tier |
| tenants | idx_tenants_stripe_customer_id | stripe_customer_id | Stripe lookup |
| tenants | idx_tenants_trial_ends_at | trial_ends_at | Trial expiration queries |
| tenant_settings | idx_tenant_settings_lookup | tenant_id, category, setting_key | Fast setting retrieval |
| tenant_features | idx_tenant_features_enabled | tenant_id, is_enabled | Enabled features lookup |
| tenant_billing | idx_tenant_billing_stripe_sub | stripe_subscription_id | Webhook processing |
| tenant_domains | idx_tenant_domains_name | domain_name | Domain routing |
| tenant_audit_log | idx_tenant_audit_log_occurred | occurred_at | Time-range queries |
| schema_registry | idx_schema_registry_status | status | Schema health checks |

---

## Migration Notes

1. **Initial Setup**: Execute DDL in order - platform functions first, then tables
2. **Partitioning**: Set up automated partition creation for audit_log table
3. **Seed Data**: Populate subscription_tiers and feature_catalog before tenant creation
4. **Index Maintenance**: Schedule regular REINDEX operations for high-write tables
5. **Vacuum Schedule**: Configure aggressive autovacuum for audit_log partitions
