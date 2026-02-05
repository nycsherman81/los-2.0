# Module 01: Identity & Access Management (IAM) - Data Model

## Overview

This document defines the complete data model for the Identity & Access Management module of the Loan Origination System. The IAM module provides authentication, authorization, and user management capabilities in a multi-tenant environment using Auth0 Enterprise as the identity provider.

## Schema Strategy

The IAM module uses a **schema-per-tenant** approach for multi-tenancy:
- Each tenant has an isolated PostgreSQL schema (e.g., `tenant_acme`, `tenant_globex`)
- A shared `iam_shared` schema contains cross-tenant reference data
- Row Level Security (RLS) provides an additional layer of tenant isolation
- The `public` schema contains tenant registry and global configurations

---

## Table Definitions

### 1. users

Stores user account information. Auth0 is the source of truth for authentication; this table stores application-specific user data and maintains sync with Auth0.

```sql
CREATE TABLE users (
    -- Primary Key
    id                          UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Auth0 Integration
    auth0_user_id               VARCHAR(128) NOT NULL UNIQUE,
    auth0_connection            VARCHAR(64) NOT NULL DEFAULT 'Username-Password-Authentication',

    -- Tenant Association
    tenant_id                   UUID NOT NULL REFERENCES public.tenants(id),

    -- Identity Information
    email                       VARCHAR(255) NOT NULL,
    email_verified              BOOLEAN NOT NULL DEFAULT FALSE,
    email_verification_sent_at  TIMESTAMPTZ,

    -- Profile Information
    first_name                  VARCHAR(100) NOT NULL,
    middle_name                 VARCHAR(100),
    last_name                   VARCHAR(100) NOT NULL,
    display_name                VARCHAR(255) GENERATED ALWAYS AS (
                                    COALESCE(first_name || ' ' || last_name, email)
                                ) STORED,
    phone_number                VARCHAR(20),
    phone_verified              BOOLEAN NOT NULL DEFAULT FALSE,
    phone_verification_sent_at  TIMESTAMPTZ,

    -- Professional Information
    job_title                   VARCHAR(100),
    department                  VARCHAR(100),
    employee_id                 VARCHAR(50),
    manager_id                  UUID REFERENCES users(id),

    -- Avatar/Profile Picture
    avatar_url                  VARCHAR(512),

    -- Locale & Preferences
    timezone                    VARCHAR(50) NOT NULL DEFAULT 'America/New_York',
    locale                      VARCHAR(10) NOT NULL DEFAULT 'en-US',
    date_format                 VARCHAR(20) NOT NULL DEFAULT 'MM/DD/YYYY',

    -- Account Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'pending_activation'
                                    CHECK (status IN (
                                        'pending_activation',
                                        'active',
                                        'suspended',
                                        'locked',
                                        'deactivated'
                                    )),
    status_reason               VARCHAR(255),
    status_changed_at           TIMESTAMPTZ,
    status_changed_by           UUID REFERENCES users(id),

    -- Activation
    invited_by                  UUID REFERENCES users(id),
    invited_at                  TIMESTAMPTZ,
    activated_at                TIMESTAMPTZ,

    -- Security
    mfa_enabled                 BOOLEAN NOT NULL DEFAULT FALSE,
    mfa_methods                 JSONB DEFAULT '[]'::JSONB,
    failed_login_attempts       INTEGER NOT NULL DEFAULT 0,
    locked_at                   TIMESTAMPTZ,
    locked_until                TIMESTAMPTZ,
    last_password_change        TIMESTAMPTZ,
    force_password_change       BOOLEAN NOT NULL DEFAULT FALSE,

    -- Session Management
    last_login_at               TIMESTAMPTZ,
    last_login_ip               INET,
    last_login_user_agent       TEXT,
    last_activity_at            TIMESTAMPTZ,
    concurrent_session_limit    INTEGER NOT NULL DEFAULT 3,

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
    CONSTRAINT users_email_tenant_unique UNIQUE (tenant_id, email),
    CONSTRAINT users_employee_id_tenant_unique UNIQUE (tenant_id, employee_id),
    CONSTRAINT users_valid_email CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'),
    CONSTRAINT users_valid_phone CHECK (phone_number IS NULL OR phone_number ~* '^\+?[1-9]\d{1,14}$')
);

-- Indexes
CREATE INDEX idx_users_tenant_id ON users(tenant_id);
CREATE INDEX idx_users_auth0_user_id ON users(auth0_user_id);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_status ON users(status) WHERE deleted_at IS NULL;
CREATE INDEX idx_users_manager_id ON users(manager_id) WHERE manager_id IS NOT NULL;
CREATE INDEX idx_users_last_login ON users(last_login_at DESC NULLS LAST);
CREATE INDEX idx_users_created_at ON users(created_at);
CREATE INDEX idx_users_deleted_at ON users(deleted_at) WHERE deleted_at IS NOT NULL;
CREATE INDEX idx_users_search ON users USING gin(
    to_tsvector('english', coalesce(first_name, '') || ' ' || coalesce(last_name, '') || ' ' || email)
);

-- Trigger for updated_at
CREATE TRIGGER users_updated_at
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- Trigger for version increment
CREATE TRIGGER users_version_increment
    BEFORE UPDATE ON users
    FOR EACH ROW
    EXECUTE FUNCTION increment_version_column();
```

### 2. roles

Defines roles available within a tenant. Includes both system-defined and custom roles.

```sql
CREATE TABLE roles (
    -- Primary Key
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id               UUID NOT NULL REFERENCES public.tenants(id),

    -- Role Definition
    name                    VARCHAR(100) NOT NULL,
    slug                    VARCHAR(100) NOT NULL,
    description             TEXT,

    -- Role Type
    role_type               VARCHAR(20) NOT NULL DEFAULT 'custom'
                                CHECK (role_type IN ('system', 'custom')),

    -- Hierarchy
    parent_role_id          UUID REFERENCES roles(id),
    hierarchy_level         INTEGER NOT NULL DEFAULT 0,

    -- Status
    is_active               BOOLEAN NOT NULL DEFAULT TRUE,

    -- System Role Flags
    is_super_admin          BOOLEAN NOT NULL DEFAULT FALSE,
    is_tenant_admin         BOOLEAN NOT NULL DEFAULT FALSE,
    is_default_role         BOOLEAN NOT NULL DEFAULT FALSE,

    -- Constraints
    max_users               INTEGER,

    -- Soft Delete
    deleted_at              TIMESTAMPTZ,
    deleted_by              UUID REFERENCES users(id),

    -- Audit Fields
    created_at              TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by              UUID REFERENCES users(id),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by              UUID REFERENCES users(id),
    version                 INTEGER NOT NULL DEFAULT 1,

    -- Constraints
    CONSTRAINT roles_name_tenant_unique UNIQUE (tenant_id, name),
    CONSTRAINT roles_slug_tenant_unique UNIQUE (tenant_id, slug),
    CONSTRAINT roles_slug_format CHECK (slug ~* '^[a-z][a-z0-9_-]*$'),
    CONSTRAINT roles_no_self_parent CHECK (id != parent_role_id),
    CONSTRAINT roles_single_super_admin UNIQUE (tenant_id, is_super_admin)
        WHERE is_super_admin = TRUE,
    CONSTRAINT roles_single_tenant_admin UNIQUE (tenant_id, is_tenant_admin)
        WHERE is_tenant_admin = TRUE
);

-- Indexes
CREATE INDEX idx_roles_tenant_id ON roles(tenant_id);
CREATE INDEX idx_roles_slug ON roles(tenant_id, slug);
CREATE INDEX idx_roles_parent_id ON roles(parent_role_id) WHERE parent_role_id IS NOT NULL;
CREATE INDEX idx_roles_active ON roles(tenant_id, is_active) WHERE deleted_at IS NULL;
CREATE INDEX idx_roles_type ON roles(tenant_id, role_type);
CREATE INDEX idx_roles_hierarchy ON roles(tenant_id, hierarchy_level);

-- Trigger for updated_at
CREATE TRIGGER roles_updated_at
    BEFORE UPDATE ON roles
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- Trigger for slug generation
CREATE TRIGGER roles_generate_slug
    BEFORE INSERT ON roles
    FOR EACH ROW
    EXECUTE FUNCTION generate_slug_from_name();
```

### 3. permissions

Defines granular permissions that can be assigned to roles.

```sql
CREATE TABLE permissions (
    -- Primary Key
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Permission Definition
    resource                VARCHAR(100) NOT NULL,
    action                  VARCHAR(50) NOT NULL,
    name                    VARCHAR(150) GENERATED ALWAYS AS (resource || ':' || action) STORED,
    description             TEXT,

    -- Categorization
    category                VARCHAR(50) NOT NULL,
    module                  VARCHAR(50) NOT NULL,

    -- Scope
    scope                   VARCHAR(20) NOT NULL DEFAULT 'tenant'
                                CHECK (scope IN ('global', 'tenant', 'own')),

    -- Constraints
    requires_mfa            BOOLEAN NOT NULL DEFAULT FALSE,
    requires_approval       BOOLEAN NOT NULL DEFAULT FALSE,

    -- Status
    is_active               BOOLEAN NOT NULL DEFAULT TRUE,
    is_sensitive            BOOLEAN NOT NULL DEFAULT FALSE,

    -- Audit Fields
    created_at              TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT permissions_unique UNIQUE (resource, action),
    CONSTRAINT permissions_resource_format CHECK (resource ~* '^[a-z][a-z0-9_]*$'),
    CONSTRAINT permissions_action_format CHECK (action ~* '^[a-z][a-z0-9_]*$')
);

-- Indexes
CREATE INDEX idx_permissions_resource ON permissions(resource);
CREATE INDEX idx_permissions_action ON permissions(action);
CREATE INDEX idx_permissions_category ON permissions(category);
CREATE INDEX idx_permissions_module ON permissions(module);
CREATE INDEX idx_permissions_active ON permissions(is_active) WHERE is_active = TRUE;

-- Trigger for updated_at
CREATE TRIGGER permissions_updated_at
    BEFORE UPDATE ON permissions
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();
```

### 4. role_permissions

Junction table linking roles to permissions.

```sql
CREATE TABLE role_permissions (
    -- Primary Key
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    role_id                 UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id           UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,

    -- Conditional Grant
    conditions              JSONB DEFAULT '{}'::JSONB,

    -- Audit Fields
    granted_at              TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    granted_by              UUID REFERENCES users(id),

    -- Constraints
    CONSTRAINT role_permissions_unique UNIQUE (role_id, permission_id)
);

-- Indexes
CREATE INDEX idx_role_permissions_role_id ON role_permissions(role_id);
CREATE INDEX idx_role_permissions_permission_id ON role_permissions(permission_id);

-- Conditions JSONB Schema:
-- {
--   "field_restrictions": ["field1", "field2"],
--   "record_filter": {"status": ["active", "pending"]},
--   "time_restrictions": {"days": [1,2,3,4,5], "hours": {"start": "09:00", "end": "17:00"}},
--   "ip_restrictions": ["10.0.0.0/8", "192.168.0.0/16"],
--   "require_reason": true
-- }
```

### 5. user_role_assignments

Links users to roles with optional time-based and conditional constraints.

```sql
CREATE TABLE user_role_assignments (
    -- Primary Key
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Foreign Keys
    user_id                 UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role_id                 UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,

    -- Assignment Type
    assignment_type         VARCHAR(20) NOT NULL DEFAULT 'permanent'
                                CHECK (assignment_type IN ('permanent', 'temporary', 'delegated')),

    -- Time Constraints
    effective_from          TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    effective_until         TIMESTAMPTZ,

    -- Delegation (if delegated)
    delegated_by            UUID REFERENCES users(id),
    delegation_reason       TEXT,

    -- Status
    is_active               BOOLEAN NOT NULL DEFAULT TRUE,

    -- Audit Fields
    assigned_at             TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    assigned_by             UUID REFERENCES users(id),
    revoked_at              TIMESTAMPTZ,
    revoked_by              UUID REFERENCES users(id),
    revoke_reason           TEXT,

    -- Constraints
    CONSTRAINT user_role_assignments_unique UNIQUE (user_id, role_id)
        WHERE revoked_at IS NULL,
    CONSTRAINT user_role_assignments_time_valid CHECK (
        effective_until IS NULL OR effective_until > effective_from
    ),
    CONSTRAINT user_role_assignments_delegation_valid CHECK (
        assignment_type != 'delegated' OR delegated_by IS NOT NULL
    )
);

-- Indexes
CREATE INDEX idx_user_role_assignments_user_id ON user_role_assignments(user_id);
CREATE INDEX idx_user_role_assignments_role_id ON user_role_assignments(role_id);
CREATE INDEX idx_user_role_assignments_active ON user_role_assignments(user_id, is_active)
    WHERE is_active = TRUE AND revoked_at IS NULL;
CREATE INDEX idx_user_role_assignments_effective ON user_role_assignments(effective_from, effective_until);
CREATE INDEX idx_user_role_assignments_delegated_by ON user_role_assignments(delegated_by)
    WHERE delegated_by IS NOT NULL;
```

### 6. api_keys

API keys for integration partners and service accounts.

```sql
CREATE TABLE api_keys (
    -- Primary Key
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id               UUID NOT NULL REFERENCES public.tenants(id),

    -- Key Identity
    name                    VARCHAR(100) NOT NULL,
    description             TEXT,
    key_prefix              VARCHAR(8) NOT NULL,
    key_hash                VARCHAR(64) NOT NULL,

    -- Key Type
    key_type                VARCHAR(20) NOT NULL DEFAULT 'integration'
                                CHECK (key_type IN ('integration', 'service', 'webhook', 'readonly')),

    -- Associated User (optional - for user-bound API keys)
    user_id                 UUID REFERENCES users(id),

    -- Scoping
    scopes                  TEXT[] NOT NULL DEFAULT '{}',
    allowed_ips             INET[],
    allowed_origins         TEXT[],

    -- Rate Limiting
    rate_limit_per_minute   INTEGER NOT NULL DEFAULT 60,
    rate_limit_per_day      INTEGER NOT NULL DEFAULT 10000,

    -- Validity
    expires_at              TIMESTAMPTZ,
    last_used_at            TIMESTAMPTZ,
    last_used_ip            INET,
    usage_count             BIGINT NOT NULL DEFAULT 0,

    -- Status
    status                  VARCHAR(20) NOT NULL DEFAULT 'active'
                                CHECK (status IN ('active', 'revoked', 'expired')),
    revoked_at              TIMESTAMPTZ,
    revoked_by              UUID REFERENCES users(id),
    revoke_reason           TEXT,

    -- Audit Fields
    created_at              TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by              UUID REFERENCES users(id),
    updated_at              TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by              UUID REFERENCES users(id),

    -- Constraints
    CONSTRAINT api_keys_name_tenant_unique UNIQUE (tenant_id, name),
    CONSTRAINT api_keys_prefix_unique UNIQUE (key_prefix),
    CONSTRAINT api_keys_hash_unique UNIQUE (key_hash),
    CONSTRAINT api_keys_prefix_format CHECK (key_prefix ~* '^los_[a-z]{4}$')
);

-- Indexes
CREATE INDEX idx_api_keys_tenant_id ON api_keys(tenant_id);
CREATE INDEX idx_api_keys_user_id ON api_keys(user_id) WHERE user_id IS NOT NULL;
CREATE INDEX idx_api_keys_key_prefix ON api_keys(key_prefix);
CREATE INDEX idx_api_keys_key_hash ON api_keys(key_hash);
CREATE INDEX idx_api_keys_status ON api_keys(status) WHERE status = 'active';
CREATE INDEX idx_api_keys_expires_at ON api_keys(expires_at) WHERE expires_at IS NOT NULL;
CREATE INDEX idx_api_keys_last_used ON api_keys(last_used_at DESC NULLS LAST);
CREATE INDEX idx_api_keys_scopes ON api_keys USING gin(scopes);

-- Trigger for updated_at
CREATE TRIGGER api_keys_updated_at
    BEFORE UPDATE ON api_keys
    FOR EACH ROW
    EXECUTE FUNCTION update_updated_at_column();

-- API Key Format:
-- Full key: los_xxxx_32CharacterRandomString
-- key_prefix: los_xxxx (first 8 chars, stored)
-- key_hash: SHA-256 hash of full key (stored)
-- Full key shown only once at creation
```

### 7. sessions

Tracks active user sessions for session management and security.

```sql
CREATE TABLE sessions (
    -- Primary Key
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Session Identity
    session_token_hash      VARCHAR(64) NOT NULL UNIQUE,

    -- User Association
    user_id                 UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,

    -- Auth0 Session
    auth0_session_id        VARCHAR(128),

    -- Device Information
    device_id               VARCHAR(64),
    device_type             VARCHAR(20) CHECK (device_type IN ('web', 'mobile', 'tablet', 'desktop', 'api')),
    device_name             VARCHAR(100),
    browser_name            VARCHAR(50),
    browser_version         VARCHAR(20),
    os_name                 VARCHAR(50),
    os_version              VARCHAR(20),
    user_agent              TEXT,

    -- Location Information
    ip_address              INET NOT NULL,
    country_code            VARCHAR(2),
    region                  VARCHAR(100),
    city                    VARCHAR(100),

    -- Session Timing
    started_at              TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at              TIMESTAMPTZ NOT NULL,
    last_activity_at        TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    idle_timeout_minutes    INTEGER NOT NULL DEFAULT 30,
    absolute_timeout_hours  INTEGER NOT NULL DEFAULT 24,

    -- Session Status
    status                  VARCHAR(20) NOT NULL DEFAULT 'active'
                                CHECK (status IN ('active', 'expired', 'revoked', 'superseded')),
    ended_at                TIMESTAMPTZ,
    end_reason              VARCHAR(50),

    -- MFA Status
    mfa_verified            BOOLEAN NOT NULL DEFAULT FALSE,
    mfa_verified_at         TIMESTAMPTZ,
    mfa_method_used         VARCHAR(20),

    -- Risk Assessment
    risk_score              DECIMAL(3,2) DEFAULT 0.00,
    risk_factors            JSONB DEFAULT '[]'::JSONB,

    -- Audit Fields
    created_at              TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_sessions_user_id ON sessions(user_id);
CREATE INDEX idx_sessions_token_hash ON sessions(session_token_hash);
CREATE INDEX idx_sessions_status ON sessions(status) WHERE status = 'active';
CREATE INDEX idx_sessions_expires_at ON sessions(expires_at);
CREATE INDEX idx_sessions_ip_address ON sessions(ip_address);
CREATE INDEX idx_sessions_device_id ON sessions(device_id) WHERE device_id IS NOT NULL;
CREATE INDEX idx_sessions_started_at ON sessions(started_at DESC);
CREATE INDEX idx_sessions_auth0_session ON sessions(auth0_session_id) WHERE auth0_session_id IS NOT NULL;

-- Partition by month for performance (optional, for high-volume deployments)
-- CREATE TABLE sessions (
--     ...
-- ) PARTITION BY RANGE (started_at);

-- Risk Factors JSONB Schema:
-- [
--   {"factor": "new_device", "weight": 0.2},
--   {"factor": "new_location", "weight": 0.3},
--   {"factor": "unusual_time", "weight": 0.1}
-- ]
```

### 8. login_history

Comprehensive login attempt history for security monitoring and compliance.

```sql
CREATE TABLE login_history (
    -- Primary Key
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id               UUID REFERENCES public.tenants(id),

    -- User Association (NULL for failed attempts with unknown user)
    user_id                 UUID REFERENCES users(id),

    -- Attempt Details
    email_attempted         VARCHAR(255) NOT NULL,
    auth0_connection        VARCHAR(64),

    -- Result
    status                  VARCHAR(20) NOT NULL
                                CHECK (status IN (
                                    'success',
                                    'failed_credentials',
                                    'failed_mfa',
                                    'failed_locked',
                                    'failed_suspended',
                                    'failed_deactivated',
                                    'failed_unknown_user',
                                    'failed_rate_limited',
                                    'failed_ip_blocked'
                                )),
    failure_reason          TEXT,

    -- Client Information
    ip_address              INET NOT NULL,
    user_agent              TEXT,
    client_id               VARCHAR(100),

    -- Location (GeoIP)
    country_code            VARCHAR(2),
    region                  VARCHAR(100),
    city                    VARCHAR(100),
    latitude                DECIMAL(9,6),
    longitude               DECIMAL(9,6),

    -- Session Created (if successful)
    session_id              UUID REFERENCES sessions(id),

    -- MFA Details
    mfa_required            BOOLEAN NOT NULL DEFAULT FALSE,
    mfa_method              VARCHAR(20),
    mfa_success             BOOLEAN,

    -- Timing
    attempted_at            TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    auth_duration_ms        INTEGER,

    -- Risk Assessment
    risk_score              DECIMAL(3,2) DEFAULT 0.00,
    risk_factors            JSONB DEFAULT '[]'::JSONB,

    -- Auth0 Event Correlation
    auth0_event_id          VARCHAR(128),
    auth0_log_id            VARCHAR(128)
);

-- Indexes
CREATE INDEX idx_login_history_tenant_id ON login_history(tenant_id);
CREATE INDEX idx_login_history_user_id ON login_history(user_id) WHERE user_id IS NOT NULL;
CREATE INDEX idx_login_history_email ON login_history(email_attempted);
CREATE INDEX idx_login_history_status ON login_history(status);
CREATE INDEX idx_login_history_ip ON login_history(ip_address);
CREATE INDEX idx_login_history_attempted_at ON login_history(attempted_at DESC);
CREATE INDEX idx_login_history_failed ON login_history(ip_address, attempted_at)
    WHERE status LIKE 'failed_%';
CREATE INDEX idx_login_history_user_recent ON login_history(user_id, attempted_at DESC)
    WHERE user_id IS NOT NULL;

-- Partition by month for performance
-- Recommended for production with high volume
```

### 9. password_reset_tokens

Tracks password reset requests and their status. Auth0 handles the actual reset; this table provides audit trail and rate limiting.

```sql
CREATE TABLE password_reset_tokens (
    -- Primary Key
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- User Association
    user_id                 UUID NOT NULL REFERENCES users(id),

    -- Request Details
    email                   VARCHAR(255) NOT NULL,
    token_hash              VARCHAR(64) NOT NULL UNIQUE,

    -- Request Context
    requested_ip            INET NOT NULL,
    requested_user_agent    TEXT,

    -- Timing
    requested_at            TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at              TIMESTAMPTZ NOT NULL,

    -- Status
    status                  VARCHAR(20) NOT NULL DEFAULT 'pending'
                                CHECK (status IN ('pending', 'used', 'expired', 'invalidated')),

    -- Completion
    used_at                 TIMESTAMPTZ,
    used_ip                 INET,
    used_user_agent         TEXT,

    -- Auth0 Correlation
    auth0_ticket_id         VARCHAR(128)
);

-- Indexes
CREATE INDEX idx_password_reset_tokens_user_id ON password_reset_tokens(user_id);
CREATE INDEX idx_password_reset_tokens_email ON password_reset_tokens(email);
CREATE INDEX idx_password_reset_tokens_token_hash ON password_reset_tokens(token_hash);
CREATE INDEX idx_password_reset_tokens_status ON password_reset_tokens(status)
    WHERE status = 'pending';
CREATE INDEX idx_password_reset_tokens_expires ON password_reset_tokens(expires_at);
CREATE INDEX idx_password_reset_tokens_requested ON password_reset_tokens(user_id, requested_at DESC);
```

### 10. user_invitations

Tracks user invitations sent by administrators.

```sql
CREATE TABLE user_invitations (
    -- Primary Key
    id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Tenant Association
    tenant_id               UUID NOT NULL REFERENCES public.tenants(id),

    -- Invitation Target
    email                   VARCHAR(255) NOT NULL,
    first_name              VARCHAR(100),
    last_name               VARCHAR(100),

    -- Invitation Token
    token_hash              VARCHAR(64) NOT NULL UNIQUE,

    -- Role Assignment on Accept
    role_ids                UUID[] NOT NULL,

    -- Invitation Context
    message                 TEXT,

    -- Status
    status                  VARCHAR(20) NOT NULL DEFAULT 'pending'
                                CHECK (status IN ('pending', 'accepted', 'expired', 'revoked')),

    -- Timing
    invited_at              TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    expires_at              TIMESTAMPTZ NOT NULL,

    -- Result
    accepted_at             TIMESTAMPTZ,
    accepted_user_id        UUID REFERENCES users(id),
    revoked_at              TIMESTAMPTZ,
    revoked_by              UUID REFERENCES users(id),
    revoke_reason           TEXT,

    -- Resend Tracking
    resend_count            INTEGER NOT NULL DEFAULT 0,
    last_resent_at          TIMESTAMPTZ,

    -- Audit Fields
    invited_by              UUID NOT NULL REFERENCES users(id),

    -- Constraints
    CONSTRAINT user_invitations_email_tenant_unique UNIQUE (tenant_id, email)
        WHERE status = 'pending'
);

-- Indexes
CREATE INDEX idx_user_invitations_tenant_id ON user_invitations(tenant_id);
CREATE INDEX idx_user_invitations_email ON user_invitations(email);
CREATE INDEX idx_user_invitations_token_hash ON user_invitations(token_hash);
CREATE INDEX idx_user_invitations_status ON user_invitations(status);
CREATE INDEX idx_user_invitations_expires ON user_invitations(expires_at)
    WHERE status = 'pending';
CREATE INDEX idx_user_invitations_invited_by ON user_invitations(invited_by);
```

### 11. audit_log (IAM-specific)

Dedicated audit log for IAM-related events with immutable, append-only design.

```sql
CREATE TABLE iam_audit_log (
    -- Primary Key
    id                      BIGSERIAL PRIMARY KEY,

    -- Event Identity
    event_id                UUID NOT NULL DEFAULT gen_random_uuid(),
    event_type              VARCHAR(50) NOT NULL,
    event_category          VARCHAR(30) NOT NULL
                                CHECK (event_category IN (
                                    'authentication',
                                    'authorization',
                                    'user_management',
                                    'role_management',
                                    'permission_management',
                                    'api_key_management',
                                    'session_management',
                                    'security'
                                )),

    -- Tenant Association
    tenant_id               UUID REFERENCES public.tenants(id),

    -- Actor
    actor_id                UUID,
    actor_type              VARCHAR(20) NOT NULL
                                CHECK (actor_type IN ('user', 'system', 'api_key', 'webhook')),
    actor_email             VARCHAR(255),
    actor_ip                INET,
    actor_user_agent        TEXT,

    -- Target
    target_type             VARCHAR(50),
    target_id               UUID,
    target_identifier       VARCHAR(255),

    -- Event Details
    action                  VARCHAR(50) NOT NULL,
    result                  VARCHAR(20) NOT NULL
                                CHECK (result IN ('success', 'failure', 'partial')),
    result_reason           TEXT,

    -- Change Tracking
    previous_state          JSONB,
    new_state               JSONB,
    changes                 JSONB,

    -- Context
    request_id              UUID,
    session_id              UUID,
    correlation_id          UUID,

    -- Metadata
    metadata                JSONB DEFAULT '{}'::JSONB,

    -- Timing
    occurred_at             TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Retention
    retention_until         TIMESTAMPTZ NOT NULL DEFAULT (CURRENT_TIMESTAMP + INTERVAL '7 years')
);

-- Indexes
CREATE INDEX idx_iam_audit_log_event_id ON iam_audit_log(event_id);
CREATE INDEX idx_iam_audit_log_event_type ON iam_audit_log(event_type);
CREATE INDEX idx_iam_audit_log_category ON iam_audit_log(event_category);
CREATE INDEX idx_iam_audit_log_tenant_id ON iam_audit_log(tenant_id);
CREATE INDEX idx_iam_audit_log_actor_id ON iam_audit_log(actor_id) WHERE actor_id IS NOT NULL;
CREATE INDEX idx_iam_audit_log_target ON iam_audit_log(target_type, target_id);
CREATE INDEX idx_iam_audit_log_occurred_at ON iam_audit_log(occurred_at DESC);
CREATE INDEX idx_iam_audit_log_retention ON iam_audit_log(retention_until);
CREATE INDEX idx_iam_audit_log_request_id ON iam_audit_log(request_id) WHERE request_id IS NOT NULL;

-- Partition by month for performance
-- CREATE TABLE iam_audit_log (...) PARTITION BY RANGE (occurred_at);

-- Prevent updates and deletes
CREATE RULE iam_audit_log_no_update AS ON UPDATE TO iam_audit_log DO INSTEAD NOTHING;
CREATE RULE iam_audit_log_no_delete AS ON DELETE TO iam_audit_log DO INSTEAD NOTHING;
```

---

## Row Level Security (RLS) Policies

### Enable RLS on all tables

```sql
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE roles ENABLE ROW LEVEL SECURITY;
ALTER TABLE role_permissions ENABLE ROW LEVEL SECURITY;
ALTER TABLE user_role_assignments ENABLE ROW LEVEL SECURITY;
ALTER TABLE api_keys ENABLE ROW LEVEL SECURITY;
ALTER TABLE sessions ENABLE ROW LEVEL SECURITY;
ALTER TABLE login_history ENABLE ROW LEVEL SECURITY;
ALTER TABLE password_reset_tokens ENABLE ROW LEVEL SECURITY;
ALTER TABLE user_invitations ENABLE ROW LEVEL SECURITY;
ALTER TABLE iam_audit_log ENABLE ROW LEVEL SECURITY;
```

### Users Table RLS Policies

```sql
-- Tenant isolation policy
CREATE POLICY users_tenant_isolation ON users
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Users can view their own record
CREATE POLICY users_self_select ON users
    FOR SELECT
    USING (id = current_setting('app.current_user_id')::UUID);

-- Managers can view their direct reports
CREATE POLICY users_manager_select ON users
    FOR SELECT
    USING (manager_id = current_setting('app.current_user_id')::UUID);

-- Service account bypass (for system operations)
CREATE POLICY users_service_bypass ON users
    FOR ALL
    USING (current_setting('app.is_service_account', TRUE)::BOOLEAN = TRUE);
```

### Roles Table RLS Policies

```sql
-- Tenant isolation policy
CREATE POLICY roles_tenant_isolation ON roles
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Service account bypass
CREATE POLICY roles_service_bypass ON roles
    FOR ALL
    USING (current_setting('app.is_service_account', TRUE)::BOOLEAN = TRUE);
```

### API Keys Table RLS Policies

```sql
-- Tenant isolation policy
CREATE POLICY api_keys_tenant_isolation ON api_keys
    FOR ALL
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Users can only view their own API keys (if user-bound)
CREATE POLICY api_keys_user_select ON api_keys
    FOR SELECT
    USING (
        user_id IS NULL OR
        user_id = current_setting('app.current_user_id')::UUID OR
        current_setting('app.has_permission_api_keys_read_all', TRUE)::BOOLEAN = TRUE
    );

-- Service account bypass
CREATE POLICY api_keys_service_bypass ON api_keys
    FOR ALL
    USING (current_setting('app.is_service_account', TRUE)::BOOLEAN = TRUE);
```

### Sessions Table RLS Policies

```sql
-- Users can only view their own sessions
CREATE POLICY sessions_user_isolation ON sessions
    FOR SELECT
    USING (
        user_id = current_setting('app.current_user_id')::UUID OR
        current_setting('app.has_permission_sessions_read_all', TRUE)::BOOLEAN = TRUE
    );

-- Users can only delete (revoke) their own sessions
CREATE POLICY sessions_user_delete ON sessions
    FOR UPDATE
    USING (
        user_id = current_setting('app.current_user_id')::UUID OR
        current_setting('app.has_permission_sessions_revoke_all', TRUE)::BOOLEAN = TRUE
    );

-- Service account bypass
CREATE POLICY sessions_service_bypass ON sessions
    FOR ALL
    USING (current_setting('app.is_service_account', TRUE)::BOOLEAN = TRUE);
```

### Audit Log RLS Policies

```sql
-- Tenant isolation for audit log viewing
CREATE POLICY iam_audit_log_tenant_isolation ON iam_audit_log
    FOR SELECT
    USING (
        tenant_id = current_setting('app.current_tenant_id')::UUID OR
        tenant_id IS NULL
    );

-- Only service accounts can insert
CREATE POLICY iam_audit_log_insert ON iam_audit_log
    FOR INSERT
    WITH CHECK (current_setting('app.is_service_account', TRUE)::BOOLEAN = TRUE);
```

---

## Shared Functions

### Update Timestamp Trigger

```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### Version Increment Trigger

```sql
CREATE OR REPLACE FUNCTION increment_version_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.version = OLD.version + 1;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### Slug Generation Trigger

```sql
CREATE OR REPLACE FUNCTION generate_slug_from_name()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.slug IS NULL OR NEW.slug = '' THEN
        NEW.slug = lower(regexp_replace(NEW.name, '[^a-zA-Z0-9]+', '_', 'g'));
        NEW.slug = regexp_replace(NEW.slug, '^_|_$', '', 'g');
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## Default Data Seeding

### System Permissions

```sql
INSERT INTO permissions (resource, action, description, category, module, scope, is_sensitive) VALUES
-- User Management
('users', 'create', 'Create new users', 'User Management', 'iam', 'tenant', FALSE),
('users', 'read', 'View user details', 'User Management', 'iam', 'tenant', FALSE),
('users', 'read_own', 'View own user details', 'User Management', 'iam', 'own', FALSE),
('users', 'update', 'Update user details', 'User Management', 'iam', 'tenant', FALSE),
('users', 'update_own', 'Update own profile', 'User Management', 'iam', 'own', FALSE),
('users', 'delete', 'Deactivate users', 'User Management', 'iam', 'tenant', TRUE),
('users', 'invite', 'Invite new users', 'User Management', 'iam', 'tenant', FALSE),
('users', 'impersonate', 'Impersonate other users', 'User Management', 'iam', 'tenant', TRUE),

-- Role Management
('roles', 'create', 'Create new roles', 'Role Management', 'iam', 'tenant', FALSE),
('roles', 'read', 'View role details', 'Role Management', 'iam', 'tenant', FALSE),
('roles', 'update', 'Update role details', 'Role Management', 'iam', 'tenant', FALSE),
('roles', 'delete', 'Delete roles', 'Role Management', 'iam', 'tenant', TRUE),
('roles', 'assign', 'Assign roles to users', 'Role Management', 'iam', 'tenant', FALSE),
('roles', 'revoke', 'Revoke roles from users', 'Role Management', 'iam', 'tenant', FALSE),

-- Permission Management
('permissions', 'read', 'View permissions', 'Permission Management', 'iam', 'tenant', FALSE),
('permissions', 'assign', 'Assign permissions to roles', 'Permission Management', 'iam', 'tenant', TRUE),
('permissions', 'revoke', 'Revoke permissions from roles', 'Permission Management', 'iam', 'tenant', TRUE),

-- API Key Management
('api_keys', 'create', 'Create API keys', 'API Key Management', 'iam', 'tenant', FALSE),
('api_keys', 'read', 'View API key details', 'API Key Management', 'iam', 'tenant', FALSE),
('api_keys', 'read_own', 'View own API keys', 'API Key Management', 'iam', 'own', FALSE),
('api_keys', 'update', 'Update API keys', 'API Key Management', 'iam', 'tenant', FALSE),
('api_keys', 'revoke', 'Revoke API keys', 'API Key Management', 'iam', 'tenant', TRUE),

-- Session Management
('sessions', 'read', 'View all sessions', 'Session Management', 'iam', 'tenant', FALSE),
('sessions', 'read_own', 'View own sessions', 'Session Management', 'iam', 'own', FALSE),
('sessions', 'revoke', 'Revoke any session', 'Session Management', 'iam', 'tenant', TRUE),
('sessions', 'revoke_own', 'Revoke own sessions', 'Session Management', 'iam', 'own', FALSE),

-- Audit
('audit_log', 'read', 'View audit logs', 'Audit', 'iam', 'tenant', FALSE),
('audit_log', 'export', 'Export audit logs', 'Audit', 'iam', 'tenant', TRUE);
```

---

## Entity Relationship Diagram (Mermaid)

```mermaid
erDiagram
    TENANTS ||--o{ USERS : "has"
    TENANTS ||--o{ ROLES : "has"
    TENANTS ||--o{ API_KEYS : "has"
    TENANTS ||--o{ USER_INVITATIONS : "has"

    USERS ||--o{ USER_ROLE_ASSIGNMENTS : "has"
    USERS ||--o{ SESSIONS : "has"
    USERS ||--o{ LOGIN_HISTORY : "has"
    USERS ||--o{ PASSWORD_RESET_TOKENS : "has"
    USERS ||--o{ API_KEYS : "owns"
    USERS ||--o{ USERS : "manages"

    ROLES ||--o{ USER_ROLE_ASSIGNMENTS : "assigned_via"
    ROLES ||--o{ ROLE_PERMISSIONS : "has"
    ROLES ||--o{ ROLES : "parent_of"

    PERMISSIONS ||--o{ ROLE_PERMISSIONS : "granted_via"

    SESSIONS ||--o| LOGIN_HISTORY : "created_by"

    USER_INVITATIONS ||--o| USERS : "creates"
```

---

## Migration Strategy

1. **Initial Migration**: Create all tables with constraints
2. **Index Migration**: Create indexes (can be concurrent)
3. **RLS Migration**: Enable RLS and create policies
4. **Seed Migration**: Insert system permissions
5. **Trigger Migration**: Create all triggers

Each migration should be idempotent and reversible.
