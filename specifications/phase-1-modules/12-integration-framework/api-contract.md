# Module 12: Integration Framework - API Contract Specification

## Overview

This document defines the complete REST API contract for the Integration Framework module, providing enterprise-grade API management, webhook systems, connector marketplace, and AI-powered integration building capabilities.

## Base URLs

```
Production:     https://api.los.example.com/v1
Staging:        https://api.staging.los.example.com/v1
Sandbox:        https://sandbox.api.los.example.com/v1
Development:    http://localhost:8080/v1
```

## API Versioning

The API uses URL path versioning (`/v1`, `/v2`). Breaking changes result in new versions. Non-breaking changes (new fields, new endpoints) do not change the version.

```
Current Version: v1
Deprecation Policy: 12 months notice before sunset
```

---

## Common Headers

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes | Bearer token or API key (`Bearer {token}` or `ApiKey {key}`) |
| `X-Tenant-ID` | Yes | UUID of the tenant context |
| `X-Request-ID` | No | Client-generated UUID for request tracing |
| `X-Idempotency-Key` | No | UUID for idempotent operations (POST/PUT/DELETE) |
| `X-Api-Version` | No | Explicit API version override |
| `Content-Type` | Yes* | `application/json` for request bodies |
| `Accept` | No | `application/json` (default), `application/xml` |
| `Accept-Encoding` | No | `gzip`, `deflate` |

### Response Headers

| Header | Description |
|--------|-------------|
| `X-Request-ID` | Server-generated or echoed request ID |
| `X-Correlation-ID` | Correlation ID for distributed tracing |
| `X-RateLimit-Limit` | Rate limit ceiling for current window |
| `X-RateLimit-Remaining` | Remaining requests in current window |
| `X-RateLimit-Reset` | Unix timestamp when limit resets |
| `X-RateLimit-Retry-After` | Seconds until retry allowed (when limited) |
| `X-Api-Version` | Actual API version used |
| `X-Deprecation-Notice` | Deprecation warning (if applicable) |

---

## Authentication Methods

### 1. OAuth 2.0 Bearer Token

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

### 2. API Key

```http
Authorization: ApiKey los_p7k8m2n3__a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0
```

### 3. OAuth 2.0 Client Credentials Flow

```http
POST /oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&client_id={id}&client_secret={secret}&scope={scopes}
```

---

## Error Response Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid parameters",
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T10:30:00Z",
    "details": [
      {
        "field": "target_url",
        "code": "INVALID_URL",
        "message": "Must be a valid HTTPS URL"
      }
    ],
    "documentation_url": "https://docs.los.example.com/errors/VALIDATION_ERROR"
  }
}
```

### Error Codes

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | `VALIDATION_ERROR` | Request validation failed |
| 400 | `INVALID_REQUEST` | Malformed request |
| 401 | `UNAUTHORIZED` | Missing or invalid authentication |
| 401 | `TOKEN_EXPIRED` | Access token has expired |
| 401 | `INVALID_API_KEY` | API key is invalid or revoked |
| 403 | `FORBIDDEN` | Insufficient permissions/scopes |
| 403 | `SCOPE_REQUIRED` | Specific scope required for operation |
| 403 | `IP_NOT_ALLOWED` | Request IP not in allowlist |
| 404 | `NOT_FOUND` | Resource not found |
| 409 | `CONFLICT` | Resource conflict |
| 422 | `UNPROCESSABLE_ENTITY` | Business rule violation |
| 429 | `RATE_LIMITED` | Rate limit exceeded |
| 500 | `INTERNAL_ERROR` | Internal server error |
| 502 | `CONNECTOR_ERROR` | External connector error |
| 503 | `SERVICE_UNAVAILABLE` | Service temporarily unavailable |
| 504 | `GATEWAY_TIMEOUT` | External service timeout |

---

## API Client Management

### List API Clients

Retrieves all registered API clients for the tenant.

```http
GET /integrations/clients
```

**Required Scope:** `integrations:clients.read`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number |
| `per_page` | integer | 20 | Items per page (max 100) |
| `status` | string | | Filter by status |
| `client_type` | string | | Filter by type |
| `access_tier` | string | | Filter by access tier |
| `search` | string | | Search by name, organization |
| `sort` | string | `created_at` | Sort field |
| `order` | string | `desc` | Sort order |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440001",
      "client_name": "CRM Integration",
      "client_slug": "crm-integration",
      "client_type": "third_party",
      "organization_name": "Salesforce Inc",
      "contact_email": "integrations@salesforce.com",
      "oauth_client_id": "los_client_a1b2c3d4e5f6g7h8",
      "access_tier": "professional",
      "status": "active",
      "production_enabled": true,
      "sandbox_enabled": true,
      "total_api_calls": 1500000,
      "last_api_call_at": "2024-01-15T10:30:00Z",
      "created_at": "2023-06-01T00:00:00Z",
      "updated_at": "2024-01-15T10:30:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 15,
    "total_pages": 1
  }
}
```

### Get API Client

```http
GET /integrations/clients/{client_id}
```

**Required Scope:** `integrations:clients.read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `include` | string | Related resources: `keys`, `webhooks`, `usage_stats` |

**Response: 200 OK**

```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440001",
    "client_name": "CRM Integration",
    "client_slug": "crm-integration",
    "client_description": "Salesforce CRM integration for lead sync",
    "client_type": "third_party",
    "organization_name": "Salesforce Inc",
    "organization_website": "https://salesforce.com",
    "contact_name": "John Smith",
    "contact_email": "integrations@salesforce.com",
    "contact_phone": "+1-555-123-4567",
    "technical_contact_email": "tech@salesforce.com",
    "oauth_client_id": "los_client_a1b2c3d4e5f6g7h8",
    "oauth_grant_types": ["client_credentials", "authorization_code"],
    "oauth_redirect_uris": ["https://salesforce.com/callback"],
    "oauth_pkce_required": true,
    "access_tier": "professional",
    "rate_limit_tier": "professional",
    "allowed_ip_ranges": ["10.0.0.0/8", "192.168.1.0/24"],
    "allowed_origins": ["https://salesforce.com"],
    "status": "active",
    "approved_at": "2023-06-05T10:00:00Z",
    "production_enabled": true,
    "sandbox_enabled": true,
    "total_api_calls": 1500000,
    "api_calls_this_month": 50000,
    "last_api_call_at": "2024-01-15T10:30:00Z",
    "terms_accepted_at": "2023-06-01T00:00:00Z",
    "metadata": {
      "salesforce_org_id": "00D000000000001"
    },
    "tags": ["crm", "salesforce", "production"],
    "created_at": "2023-06-01T00:00:00Z",
    "updated_at": "2024-01-15T10:30:00Z",
    "version": 5,
    "keys": [
      {
        "id": "key-uuid-1",
        "key_name": "Production API Key",
        "key_prefix": "los_p7k8m2n3",
        "environment": "production",
        "status": "active",
        "last_used_at": "2024-01-15T10:30:00Z"
      }
    ]
  }
}
```

### Register API Client

```http
POST /integrations/clients
```

**Required Scope:** `integrations:clients.create`

**Request Body:**

```json
{
  "client_name": "New Integration Partner",
  "client_slug": "new-partner",
  "client_description": "Integration for loan status sync",
  "client_type": "partner",
  "organization_name": "Partner Corp",
  "organization_website": "https://partner.com",
  "contact_name": "Jane Doe",
  "contact_email": "jane@partner.com",
  "contact_phone": "+1-555-987-6543",
  "technical_contact_email": "tech@partner.com",
  "oauth_grant_types": ["client_credentials"],
  "oauth_redirect_uris": [],
  "oauth_pkce_required": false,
  "access_tier": "standard",
  "allowed_ip_ranges": ["203.0.113.0/24"],
  "allowed_origins": ["https://partner.com"],
  "require_ip_allowlist": true,
  "webhook_url": "https://partner.com/webhooks/los",
  "webhook_events_subscribed": [
    "loan.application.submitted",
    "loan.status.changed"
  ],
  "metadata": {
    "partner_id": "PART-001"
  },
  "tags": ["partner", "loan-sync"]
}
```

**Validation Rules:**

| Field | Rules |
|-------|-------|
| `client_name` | Required, 3-255 characters |
| `client_slug` | Required, lowercase alphanumeric with hyphens, unique per tenant |
| `client_type` | Required, valid type enum |
| `contact_email` | Required, valid email |
| `oauth_grant_types` | Required, non-empty array of valid grant types |
| `access_tier` | Required, valid tier |
| `allowed_ip_ranges` | Valid CIDR notation |
| `webhook_url` | Valid HTTPS URL |

**Response: 201 Created**

```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440002",
    "client_name": "New Integration Partner",
    "client_slug": "new-partner",
    "oauth_client_id": "los_client_x9y8z7w6v5u4t3s2",
    "oauth_client_secret": "los_secret_abcdefghijklmnopqrstuvwxyz123456",
    "status": "pending_approval",
    "webhook_secret": "whsec_a1b2c3d4e5f6g7h8i9j0",
    "created_at": "2024-01-15T12:00:00Z"
  },
  "warnings": [
    "Store the oauth_client_secret and webhook_secret securely. They will not be shown again."
  ]
}
```

### Update API Client

```http
PUT /integrations/clients/{client_id}
```

**Required Scope:** `integrations:clients.update`

**Request Body:**

```json
{
  "client_name": "Updated Partner Name",
  "client_description": "Updated description",
  "contact_email": "new-contact@partner.com",
  "allowed_ip_ranges": ["203.0.113.0/24", "198.51.100.0/24"],
  "webhook_url": "https://partner.com/webhooks/v2/los",
  "version": 5
}
```

**Response: 200 OK**

### Update Client Status

```http
POST /integrations/clients/{client_id}/status
```

**Required Scope:** `integrations:clients.admin`

**Request Body:**

```json
{
  "status": "suspended",
  "reason": "Compliance review required"
}
```

**Response: 200 OK**

### Rotate Client Credentials

```http
POST /integrations/clients/{client_id}/rotate-credentials
```

**Required Scope:** `integrations:clients.admin`

**Request Body:**

```json
{
  "rotate_oauth_secret": true,
  "rotate_webhook_secret": true,
  "grace_period_hours": 24
}
```

**Response: 200 OK**

```json
{
  "data": {
    "new_oauth_client_secret": "los_secret_newabcdefghijklmnop123456",
    "old_secret_expires_at": "2024-01-16T12:00:00Z",
    "new_webhook_secret": "whsec_newx9y8z7w6v5u4t3s2r1",
    "old_webhook_secret_expires_at": "2024-01-16T12:00:00Z"
  },
  "warnings": [
    "Store these secrets securely. They will not be shown again."
  ]
}
```

### Delete API Client

```http
DELETE /integrations/clients/{client_id}
```

**Required Scope:** `integrations:clients.delete`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `reason` | string | Reason for deletion (required) |
| `revoke_keys` | boolean | Revoke all API keys (default: true) |

**Response: 204 No Content**

---

## API Key Management

### List API Keys

```http
GET /integrations/keys
```

**Required Scope:** `integrations:keys.read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `api_client_id` | uuid | Filter by client |
| `environment` | string | Filter by environment |
| `status` | string | Filter by status |
| `key_type` | string | Filter by key type |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "key-uuid-1",
      "api_client_id": "client-uuid-1",
      "key_name": "Production API Key",
      "key_prefix": "los_p7k8m2n3",
      "key_type": "standard",
      "environment": "production",
      "granted_scopes": [
        "loans:applications.read",
        "loans:applications.write"
      ],
      "status": "active",
      "expires_at": "2025-01-15T00:00:00Z",
      "last_used_at": "2024-01-15T10:30:00Z",
      "total_usage_count": 50000,
      "created_at": "2024-01-01T00:00:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 5
  }
}
```

### Create API Key

```http
POST /integrations/keys
```

**Required Scope:** `integrations:keys.create`

**Request Body:**

```json
{
  "api_client_id": "client-uuid-1",
  "key_name": "Production API Key",
  "key_description": "Primary key for production API access",
  "key_type": "standard",
  "environment": "production",
  "granted_scopes": [
    "loans:applications.read",
    "loans:applications.write",
    "borrowers:profiles.read"
  ],
  "allowed_ip_ranges": ["10.0.0.0/8"],
  "rate_limit_per_minute": 100,
  "rate_limit_per_day": 10000,
  "expires_at": "2025-01-15T00:00:00Z",
  "metadata": {
    "purpose": "CRM sync"
  }
}
```

**Response: 201 Created**

```json
{
  "data": {
    "id": "key-uuid-2",
    "key_name": "Production API Key",
    "key_prefix": "los_p8m9n0k1",
    "api_key": "los_p8m9n0k1__a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4",
    "key_fingerprint": "sha256:a1b2c3d4e5f6g7h8i9j0",
    "environment": "production",
    "status": "active",
    "expires_at": "2025-01-15T00:00:00Z",
    "created_at": "2024-01-15T12:00:00Z"
  },
  "warnings": [
    "Store the api_key securely. It will only be shown once."
  ]
}
```

### Get API Key Details

```http
GET /integrations/keys/{key_id}
```

**Required Scope:** `integrations:keys.read`

**Response: 200 OK**

```json
{
  "data": {
    "id": "key-uuid-1",
    "api_client_id": "client-uuid-1",
    "key_name": "Production API Key",
    "key_description": "Primary key for production API access",
    "key_prefix": "los_p7k8m2n3",
    "key_fingerprint": "sha256:x9y8z7w6v5u4t3s2",
    "key_type": "standard",
    "environment": "production",
    "granted_scopes": [
      "loans:applications.read",
      "loans:applications.write"
    ],
    "allowed_ip_ranges": ["10.0.0.0/8"],
    "rate_limit_per_minute": 100,
    "rate_limit_per_day": 10000,
    "status": "active",
    "expires_at": "2025-01-15T00:00:00Z",
    "last_used_at": "2024-01-15T10:30:00Z",
    "last_used_ip": "10.0.1.50",
    "last_used_endpoint": "/v1/loans/applications",
    "total_usage_count": 50000,
    "usage_count_today": 1500,
    "usage_count_this_month": 45000,
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

### Update API Key

```http
PUT /integrations/keys/{key_id}
```

**Required Scope:** `integrations:keys.update`

**Request Body:**

```json
{
  "key_name": "Updated Key Name",
  "granted_scopes": [
    "loans:applications.read"
  ],
  "rate_limit_per_minute": 200,
  "allowed_ip_ranges": ["10.0.0.0/8", "192.168.0.0/16"]
}
```

**Response: 200 OK**

### Rotate API Key

```http
POST /integrations/keys/{key_id}/rotate
```

**Required Scope:** `integrations:keys.rotate`

**Request Body:**

```json
{
  "grace_period_hours": 24,
  "reason": "Scheduled rotation"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "id": "key-uuid-1",
    "new_key_prefix": "los_p9n0k1m2",
    "api_key": "los_p9n0k1m2__newkey1234567890abcdefghijklmnopqrstuvwx",
    "old_key_expires_at": "2024-01-16T12:00:00Z",
    "rotated_at": "2024-01-15T12:00:00Z"
  },
  "warnings": [
    "Store the new api_key securely. It will only be shown once."
  ]
}
```

### Revoke API Key

```http
DELETE /integrations/keys/{key_id}
```

**Required Scope:** `integrations:keys.revoke`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `reason` | string | Reason for revocation |

**Response: 204 No Content**

---

## Scope Management

### List Available Scopes

```http
GET /integrations/scopes
```

**Required Scope:** `integrations:scopes.read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `module` | string | Filter by module |
| `category` | string | Filter by category |
| `search` | string | Search by name/description |
| `include_deprecated` | boolean | Include deprecated scopes |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "scope-uuid-1",
      "scope_name": "loans:applications.read",
      "scope_slug": "loans:applications.read",
      "scope_description": "Read access to loan applications",
      "scope_category": "read",
      "module_name": "loans",
      "resource_type": "applications",
      "allowed_actions": ["read", "list", "search"],
      "minimum_access_tier": "standard",
      "requires_approval": false,
      "data_sensitivity_level": "standard",
      "pii_access": true,
      "status": "active",
      "documentation_url": "https://docs.los.example.com/scopes/loans-applications-read"
    }
  ],
  "meta": {
    "grouped_by_module": {
      "loans": {
        "read": ["loans:applications.read", "loans:documents.read"],
        "write": ["loans:applications.write"]
      },
      "borrowers": {
        "read": ["borrowers:profiles.read"]
      }
    }
  }
}
```

### Get Scope Details

```http
GET /integrations/scopes/{scope_id}
```

**Required Scope:** `integrations:scopes.read`

**Response: 200 OK**

```json
{
  "data": {
    "id": "scope-uuid-1",
    "scope_name": "loans:applications.read",
    "scope_slug": "loans:applications.read",
    "scope_description": "Read access to loan applications including borrower information",
    "scope_category": "read",
    "module_name": "loans",
    "resource_type": "applications",
    "allowed_actions": ["read", "list", "search"],
    "allowed_fields": null,
    "restricted_fields": ["ssn", "credit_score"],
    "parent_scope_id": null,
    "hierarchy_level": 0,
    "minimum_access_tier": "standard",
    "requires_approval": false,
    "requires_mfa": false,
    "rate_limit_multiplier": 1.0,
    "data_sensitivity_level": "standard",
    "pii_access": true,
    "financial_data_access": true,
    "compliance_tags": ["SOC2", "GDPR"],
    "audit_all_access": true,
    "status": "active",
    "documentation_url": "https://docs.los.example.com/scopes/loans-applications-read",
    "example_usage": "GET /v1/loans/applications/{id}",
    "created_at": "2023-01-01T00:00:00Z"
  }
}
```

---

## Webhook Management

### List Webhook Subscriptions

```http
GET /integrations/webhooks
```

**Required Scope:** `integrations:webhooks.read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `api_client_id` | uuid | Filter by client |
| `status` | string | Filter by status |
| `health_status` | string | Filter by health |
| `event_type` | string | Filter by subscribed event |
| `environment` | string | Filter by environment |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "webhook-uuid-1",
      "api_client_id": "client-uuid-1",
      "subscription_name": "Loan Status Updates",
      "target_url": "https://partner.com/webhooks/los",
      "event_types": [
        "loan.application.submitted",
        "loan.status.changed",
        "loan.funded"
      ],
      "status": "active",
      "health_status": "healthy",
      "total_deliveries": 15000,
      "successful_deliveries": 14950,
      "failed_deliveries": 50,
      "last_delivery_at": "2024-01-15T10:30:00Z",
      "environment": "production",
      "created_at": "2023-06-01T00:00:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 5
  }
}
```

### Create Webhook Subscription

```http
POST /integrations/webhooks
```

**Required Scope:** `integrations:webhooks.create`

**Request Body:**

```json
{
  "api_client_id": "client-uuid-1",
  "subscription_name": "Loan Status Notifications",
  "subscription_description": "Receive notifications for loan status changes",
  "target_url": "https://partner.com/webhooks/los/v2",
  "target_method": "POST",
  "event_types": [
    "loan.application.submitted",
    "loan.application.updated",
    "loan.status.changed",
    "loan.approved",
    "loan.denied",
    "loan.funded"
  ],
  "event_filters": {
    "loan_type": ["conventional", "fha"],
    "amount_min": 100000
  },
  "auth_type": "hmac_sha256",
  "custom_headers": {
    "X-Partner-ID": "PART-001"
  },
  "payload_format": "json",
  "payload_version": "v2",
  "include_full_resource": true,
  "include_previous_state": true,
  "max_retries": 5,
  "retry_strategy": "exponential",
  "initial_retry_delay_seconds": 30,
  "timeout_seconds": 30,
  "batch_enabled": false,
  "rate_limit_per_minute": 100,
  "circuit_breaker_enabled": true,
  "circuit_breaker_threshold": 10,
  "environment": "production"
}
```

**Response: 201 Created**

```json
{
  "data": {
    "id": "webhook-uuid-2",
    "subscription_name": "Loan Status Notifications",
    "target_url": "https://partner.com/webhooks/los/v2",
    "auth_secret": "whsec_a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
    "status": "active",
    "health_status": "unknown",
    "created_at": "2024-01-15T12:00:00Z"
  },
  "warnings": [
    "Store the auth_secret securely for signature verification. It will only be shown once."
  ]
}
```

### Get Webhook Subscription

```http
GET /integrations/webhooks/{webhook_id}
```

**Required Scope:** `integrations:webhooks.read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `include` | string | Related resources: `recent_deliveries`, `event_stats` |

**Response: 200 OK**

```json
{
  "data": {
    "id": "webhook-uuid-1",
    "api_client_id": "client-uuid-1",
    "subscription_name": "Loan Status Updates",
    "subscription_description": "Production webhook for loan events",
    "target_url": "https://partner.com/webhooks/los",
    "target_method": "POST",
    "event_types": [
      "loan.application.submitted",
      "loan.status.changed"
    ],
    "event_filters": {},
    "auth_type": "hmac_sha256",
    "auth_header_name": "X-Webhook-Signature",
    "custom_headers": {
      "X-Partner-ID": "PART-001"
    },
    "payload_format": "json",
    "payload_version": "v1",
    "include_full_resource": true,
    "max_retries": 5,
    "retry_strategy": "exponential",
    "timeout_seconds": 30,
    "status": "active",
    "health_status": "healthy",
    "consecutive_failures": 0,
    "circuit_breaker_enabled": true,
    "circuit_breaker_threshold": 10,
    "total_deliveries": 15000,
    "successful_deliveries": 14950,
    "failed_deliveries": 50,
    "last_delivery_at": "2024-01-15T10:30:00Z",
    "last_successful_delivery_at": "2024-01-15T10:30:00Z",
    "avg_delivery_time_ms": 250,
    "environment": "production",
    "created_at": "2023-06-01T00:00:00Z",
    "updated_at": "2024-01-15T10:30:00Z",
    "recent_deliveries": [
      {
        "id": "delivery-uuid-1",
        "event_id": "event-uuid-1",
        "event_type": "loan.status.changed",
        "delivery_status": "delivered",
        "response_status_code": 200,
        "duration_ms": 180,
        "delivered_at": "2024-01-15T10:30:00Z"
      }
    ]
  }
}
```

### Update Webhook Subscription

```http
PUT /integrations/webhooks/{webhook_id}
```

**Required Scope:** `integrations:webhooks.update`

**Request Body:**

```json
{
  "subscription_name": "Updated Webhook Name",
  "target_url": "https://partner.com/webhooks/los/v3",
  "event_types": [
    "loan.application.submitted",
    "loan.status.changed",
    "loan.funded"
  ],
  "max_retries": 10,
  "version": 3
}
```

**Response: 200 OK**

### Pause/Resume Webhook

```http
POST /integrations/webhooks/{webhook_id}/pause
```

```http
POST /integrations/webhooks/{webhook_id}/resume
```

**Required Scope:** `integrations:webhooks.update`

**Response: 200 OK**

### Rotate Webhook Secret

```http
POST /integrations/webhooks/{webhook_id}/rotate-secret
```

**Required Scope:** `integrations:webhooks.admin`

**Request Body:**

```json
{
  "grace_period_hours": 24
}
```

**Response: 200 OK**

```json
{
  "data": {
    "new_auth_secret": "whsec_newx9y8z7w6v5u4t3s2r1q0p9o8",
    "old_secret_expires_at": "2024-01-16T12:00:00Z"
  }
}
```

### Test Webhook

```http
POST /integrations/webhooks/{webhook_id}/test
```

**Required Scope:** `integrations:webhooks.test`

**Request Body:**

```json
{
  "event_type": "loan.application.submitted",
  "test_payload": {
    "loan_id": "test-loan-123",
    "application_id": "test-app-456"
  }
}
```

**Response: 200 OK**

```json
{
  "data": {
    "test_delivery_id": "test-delivery-uuid-1",
    "delivery_status": "delivered",
    "response_status_code": 200,
    "response_body": "{\"received\": true}",
    "duration_ms": 250,
    "request_headers_sent": {
      "X-Webhook-Signature": "sha256=...",
      "X-Webhook-ID": "test-delivery-uuid-1",
      "X-Webhook-Timestamp": "1705319400"
    }
  }
}
```

### List Webhook Deliveries

```http
GET /integrations/webhooks/{webhook_id}/deliveries
```

**Required Scope:** `integrations:webhooks.read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string | Filter by delivery status |
| `event_type` | string | Filter by event type |
| `start_date` | datetime | Start of date range |
| `end_date` | datetime | End of date range |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "delivery-uuid-1",
      "event_id": "event-uuid-1",
      "event_type": "loan.status.changed",
      "attempt_number": 1,
      "request_url": "https://partner.com/webhooks/los",
      "response_status_code": 200,
      "delivery_status": "delivered",
      "duration_ms": 180,
      "delivered_at": "2024-01-15T10:30:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 50,
    "total": 15000
  }
}
```

### Retry Webhook Delivery

```http
POST /integrations/webhooks/{webhook_id}/deliveries/{delivery_id}/retry
```

**Required Scope:** `integrations:webhooks.admin`

**Response: 200 OK**

### Delete Webhook Subscription

```http
DELETE /integrations/webhooks/{webhook_id}
```

**Required Scope:** `integrations:webhooks.delete`

**Response: 204 No Content**

---

## Connector Marketplace

### List Available Connectors

```http
GET /integrations/connectors
```

**Required Scope:** `integrations:connectors.read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `category` | string | Filter by category |
| `type` | string | Filter by connector type |
| `search` | string | Search by name, provider |
| `certified` | boolean | Filter certified connectors |
| `status` | string | Filter by status |
| `sort` | string | Sort field: `name`, `rating`, `popularity` |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "connector-uuid-1",
      "connector_name": "Equifax Credit Check",
      "connector_slug": "equifax-credit-check",
      "connector_version": "2.1.0",
      "short_description": "Pull credit reports from Equifax",
      "connector_type": "credit_bureau",
      "connector_category": "credit_services",
      "provider_name": "Equifax",
      "provider_logo_url": "https://cdn.los.example.com/connectors/equifax-logo.png",
      "api_style": "rest",
      "auth_type": "oauth2_client_credentials",
      "certified": true,
      "certification_level": "enterprise",
      "status": "published",
      "installation_count": 500,
      "avg_rating": 4.7,
      "rating_count": 125,
      "icon_url": "https://cdn.los.example.com/connectors/equifax-icon.png"
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 50,
    "categories": [
      {"name": "credit_services", "count": 8},
      {"name": "verification_services", "count": 12}
    ]
  }
}
```

### Get Connector Details

```http
GET /integrations/connectors/{connector_id}
```

**Required Scope:** `integrations:connectors.read`

**Response: 200 OK**

```json
{
  "data": {
    "id": "connector-uuid-1",
    "connector_name": "Equifax Credit Check",
    "connector_slug": "equifax-credit-check",
    "connector_version": "2.1.0",
    "connector_description": "Full integration with Equifax credit bureau for pulling credit reports, scores, and monitoring.",
    "short_description": "Pull credit reports from Equifax",
    "connector_type": "credit_bureau",
    "connector_category": "credit_services",
    "owner_type": "platform",
    "visibility": "marketplace",
    "provider_name": "Equifax",
    "provider_logo_url": "https://cdn.los.example.com/connectors/equifax-logo.png",
    "provider_website": "https://www.equifax.com",
    "provider_documentation_url": "https://developer.equifax.com/docs",
    "base_url_production": "https://api.equifax.com/v2",
    "base_url_sandbox": "https://sandbox-api.equifax.com/v2",
    "api_version": "v2",
    "api_style": "rest",
    "auth_type": "oauth2_client_credentials",
    "auth_config_schema": {
      "type": "object",
      "required": ["client_id", "client_secret", "scope"],
      "properties": {
        "client_id": {"type": "string", "description": "OAuth Client ID"},
        "client_secret": {"type": "string", "description": "OAuth Client Secret"},
        "scope": {"type": "string", "default": "credit_report"}
      }
    },
    "supported_operations": [
      "pull_credit_report",
      "pull_credit_score",
      "verify_identity",
      "fraud_check"
    ],
    "supported_resources": [
      "credit_report",
      "credit_score",
      "identity",
      "fraud_alert"
    ],
    "config_schema": {
      "type": "object",
      "properties": {
        "default_product": {
          "type": "string",
          "enum": ["merge", "soft_pull", "hard_pull"],
          "default": "merge"
        },
        "include_fraud_alerts": {
          "type": "boolean",
          "default": true
        }
      }
    },
    "default_field_mappings": {
      "borrower.ssn": "applicant.socialSecurityNumber",
      "borrower.first_name": "applicant.firstName"
    },
    "rate_limit_requests_per_min": 60,
    "certified": true,
    "certified_at": "2023-12-01T00:00:00Z",
    "certification_level": "enterprise",
    "certification_expires_at": "2024-12-01T00:00:00Z",
    "status": "published",
    "installation_count": 500,
    "active_installation_count": 450,
    "avg_rating": 4.7,
    "rating_count": 125,
    "compliance_certifications": ["SOC2", "PCI-DSS"],
    "documentation": "# Equifax Credit Check Connector\n\n## Overview\n...",
    "setup_instructions": "1. Register for an Equifax developer account...",
    "icon_url": "https://cdn.los.example.com/connectors/equifax-icon.png",
    "screenshots": [
      "https://cdn.los.example.com/connectors/equifax-screen1.png"
    ],
    "tags": ["credit", "equifax", "credit-bureau"],
    "created_at": "2023-01-15T00:00:00Z",
    "updated_at": "2024-01-10T00:00:00Z"
  }
}
```

### Install Connector (Create Configuration)

```http
POST /integrations/connectors/{connector_id}/install
```

**Required Scope:** `integrations:connectors.install`

**Request Body:**

```json
{
  "config_name": "Equifax Production",
  "config_description": "Production Equifax integration",
  "environment": "production",
  "credentials": {
    "client_id": "equifax-client-id",
    "client_secret": "equifax-client-secret",
    "scope": "credit_report identity"
  },
  "connection_config": {
    "default_product": "merge",
    "include_fraud_alerts": true
  },
  "field_mappings": {
    "borrower.ssn": "applicant.socialSecurityNumber",
    "borrower.first_name": "applicant.firstName",
    "borrower.last_name": "applicant.lastName"
  },
  "is_primary": true
}
```

**Response: 201 Created**

```json
{
  "data": {
    "id": "config-uuid-1",
    "connector_id": "connector-uuid-1",
    "config_name": "Equifax Production",
    "environment": "production",
    "status": "testing",
    "health_status": "unknown",
    "is_primary": true,
    "created_at": "2024-01-15T12:00:00Z"
  },
  "next_steps": [
    "Test the configuration using POST /connectors/{id}/configurations/{config_id}/test",
    "Activate the configuration using POST /connectors/{id}/configurations/{config_id}/activate"
  ]
}
```

---

## Connector Configuration

### List Connector Configurations

```http
GET /integrations/connectors/{connector_id}/configurations
```

**Required Scope:** `integrations:connectors.read`

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "config-uuid-1",
      "connector_id": "connector-uuid-1",
      "config_name": "Equifax Production",
      "environment": "production",
      "status": "active",
      "health_status": "healthy",
      "is_primary": true,
      "total_requests": 50000,
      "successful_requests": 49500,
      "last_request_at": "2024-01-15T10:30:00Z",
      "created_at": "2023-06-01T00:00:00Z"
    }
  ]
}
```

### Get Configuration Details

```http
GET /integrations/connectors/{connector_id}/configurations/{config_id}
```

**Required Scope:** `integrations:connectors.read`

**Response: 200 OK**

### Update Configuration

```http
PUT /integrations/connectors/{connector_id}/configurations/{config_id}
```

**Required Scope:** `integrations:connectors.update`

**Request Body:**

```json
{
  "config_name": "Equifax Production - Updated",
  "connection_config": {
    "default_product": "hard_pull",
    "include_fraud_alerts": true
  },
  "field_mappings": {
    "borrower.ssn": "applicant.ssn",
    "borrower.dob": "applicant.dateOfBirth"
  },
  "version": 3
}
```

**Response: 200 OK**

### Test Configuration

```http
POST /integrations/connectors/{connector_id}/configurations/{config_id}/test
```

**Required Scope:** `integrations:connectors.test`

**Request Body:**

```json
{
  "test_type": "connection",
  "test_data": {
    "borrower": {
      "ssn": "000-00-0000",
      "first_name": "Test",
      "last_name": "User"
    }
  }
}
```

**Response: 200 OK**

```json
{
  "data": {
    "test_id": "test-uuid-1",
    "test_type": "connection",
    "status": "passed",
    "duration_ms": 1500,
    "results": {
      "connection": "success",
      "authentication": "success",
      "sample_request": "success"
    },
    "details": {
      "latency_ms": 450,
      "response_size_bytes": 2048
    },
    "tested_at": "2024-01-15T12:00:00Z"
  }
}
```

### Activate Configuration

```http
POST /integrations/connectors/{connector_id}/configurations/{config_id}/activate
```

**Required Scope:** `integrations:connectors.admin`

**Response: 200 OK**

### Deactivate Configuration

```http
POST /integrations/connectors/{connector_id}/configurations/{config_id}/deactivate
```

**Required Scope:** `integrations:connectors.admin`

**Response: 200 OK**

### Rotate Credentials

```http
POST /integrations/connectors/{connector_id}/configurations/{config_id}/rotate-credentials
```

**Required Scope:** `integrations:connectors.admin`

**Request Body:**

```json
{
  "new_credentials": {
    "client_id": "new-client-id",
    "client_secret": "new-client-secret"
  }
}
```

**Response: 200 OK**

---

## Field Mapping UI Support

### Get Mapping Schema

```http
GET /integrations/connectors/{connector_id}/mapping-schema
```

**Required Scope:** `integrations:connectors.read`

**Response: 200 OK**

```json
{
  "data": {
    "source_schema": {
      "borrower": {
        "type": "object",
        "properties": {
          "ssn": {"type": "string", "description": "Social Security Number"},
          "first_name": {"type": "string"},
          "last_name": {"type": "string"},
          "dob": {"type": "string", "format": "date"},
          "address": {
            "type": "object",
            "properties": {
              "street": {"type": "string"},
              "city": {"type": "string"},
              "state": {"type": "string"},
              "zip": {"type": "string"}
            }
          }
        }
      }
    },
    "target_schema": {
      "applicant": {
        "type": "object",
        "required": ["socialSecurityNumber", "firstName", "lastName"],
        "properties": {
          "socialSecurityNumber": {"type": "string"},
          "firstName": {"type": "string"},
          "lastName": {"type": "string"},
          "dateOfBirth": {"type": "string", "format": "date"},
          "currentAddress": {
            "type": "object",
            "properties": {
              "addressLine1": {"type": "string"},
              "city": {"type": "string"},
              "stateCode": {"type": "string"},
              "postalCode": {"type": "string"}
            }
          }
        }
      }
    },
    "suggested_mappings": [
      {
        "source": "borrower.ssn",
        "target": "applicant.socialSecurityNumber",
        "confidence": 0.98,
        "transform": null
      },
      {
        "source": "borrower.first_name",
        "target": "applicant.firstName",
        "confidence": 0.95,
        "transform": null
      },
      {
        "source": "borrower.dob",
        "target": "applicant.dateOfBirth",
        "confidence": 0.90,
        "transform": "date_format"
      }
    ],
    "available_transforms": [
      {"name": "uppercase", "description": "Convert to uppercase"},
      {"name": "lowercase", "description": "Convert to lowercase"},
      {"name": "date_format", "description": "Convert date format"},
      {"name": "phone_format", "description": "Format phone number"},
      {"name": "ssn_format", "description": "Format SSN"}
    ]
  }
}
```

### Validate Mapping

```http
POST /integrations/connectors/{connector_id}/configurations/{config_id}/validate-mapping
```

**Required Scope:** `integrations:connectors.update`

**Request Body:**

```json
{
  "field_mappings": {
    "borrower.ssn": "applicant.socialSecurityNumber",
    "borrower.first_name": "applicant.firstName",
    "invalid.field": "target.field"
  }
}
```

**Response: 200 OK**

```json
{
  "data": {
    "valid": false,
    "errors": [
      {
        "source_path": "invalid.field",
        "error_code": "SOURCE_NOT_FOUND",
        "message": "Source field 'invalid.field' does not exist"
      }
    ],
    "warnings": [
      {
        "target_path": "applicant.dateOfBirth",
        "warning_code": "REQUIRED_NOT_MAPPED",
        "message": "Required target field 'dateOfBirth' is not mapped"
      }
    ],
    "coverage": {
      "required_fields_mapped": 2,
      "required_fields_total": 3,
      "optional_fields_mapped": 0,
      "optional_fields_total": 5
    }
  }
}
```

---

## AI Connector Generation

### Generate Connector from API Docs

```http
POST /integrations/ai/generate-connector
```

**Required Scope:** `integrations:ai.generate`

**Request Body:**

```json
{
  "connector_name": "Custom Partner API",
  "provider_name": "Partner Corp",
  "sources": {
    "api_documentation_url": "https://partner.com/api/docs",
    "openapi_spec_url": "https://partner.com/api/openapi.json",
    "additional_context": "This API requires OAuth2 authentication with scope 'loans:read'"
  },
  "target_operations": [
    "fetch_loan_status",
    "update_loan",
    "create_document"
  ],
  "auto_generate_mappings": true,
  "auto_test": true
}
```

**Response: 202 Accepted**

```json
{
  "data": {
    "generation_id": "gen-uuid-1",
    "status": "analyzing",
    "estimated_completion_seconds": 120,
    "progress_url": "/integrations/ai/generations/gen-uuid-1"
  }
}
```

### Get Generation Status

```http
GET /integrations/ai/generations/{generation_id}
```

**Required Scope:** `integrations:ai.read`

**Response: 200 OK**

```json
{
  "data": {
    "id": "gen-uuid-1",
    "connector_name": "Custom Partner API",
    "generation_status": "completed",
    "current_stage": "validation",
    "stage_progress_percent": 100,
    "stages_completed": [
      "analyzing",
      "generating",
      "validating"
    ],
    "ai_model": "claude-3-opus",
    "source_analysis": {
      "detected_auth_type": "oauth2_client_credentials",
      "detected_endpoints_count": 15,
      "detected_resources": ["loans", "documents", "borrowers"]
    },
    "generated_connector_config": {
      "connector_name": "Custom Partner API",
      "auth_type": "oauth2_client_credentials",
      "base_url": "https://api.partner.com/v1"
    },
    "generated_endpoints": [
      {
        "name": "fetch_loan_status",
        "method": "GET",
        "path": "/loans/{loan_id}/status",
        "confidence": 0.92
      }
    ],
    "generated_mappings": [
      {
        "source": "loan.id",
        "target": "loanIdentifier",
        "confidence": 0.95
      }
    ],
    "overall_confidence": 0.89,
    "validation_results": [
      {
        "check": "endpoint_accessibility",
        "status": "passed"
      },
      {
        "check": "schema_validation",
        "status": "passed"
      }
    ],
    "review_status": "pending_review",
    "ai_tokens_used": 15000,
    "generation_started_at": "2024-01-15T12:00:00Z",
    "generation_completed_at": "2024-01-15T12:02:30Z"
  }
}
```

### Approve Generated Connector

```http
POST /integrations/ai/generations/{generation_id}/approve
```

**Required Scope:** `integrations:ai.approve`

**Request Body:**

```json
{
  "review_notes": "Approved after testing",
  "adjustments": [
    {
      "field": "generated_endpoints[0].path",
      "old_value": "/loans/{loan_id}/status",
      "new_value": "/loans/{loanId}/status"
    }
  ]
}
```

**Response: 200 OK**

```json
{
  "data": {
    "connector_id": "connector-uuid-new",
    "connector_slug": "custom-partner-api",
    "status": "draft",
    "message": "Connector created and ready for configuration"
  }
}
```

### Reject Generated Connector

```http
POST /integrations/ai/generations/{generation_id}/reject
```

**Required Scope:** `integrations:ai.approve`

**Request Body:**

```json
{
  "rejection_reason": "API documentation was incomplete",
  "feedback": "Missing authentication endpoint documentation"
}
```

**Response: 200 OK**

---

## Sandbox Management

### List Sandbox Environments

```http
GET /integrations/sandboxes
```

**Required Scope:** `integrations:sandboxes.read`

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "sandbox-uuid-1",
      "sandbox_name": "Integration Testing",
      "sandbox_slug": "integration-testing",
      "base_url": "https://sandbox-abc123.api.los.example.com/v1",
      "data_mode": "synthetic",
      "status": "active",
      "api_calls_today": 500,
      "expires_at": "2024-02-15T00:00:00Z",
      "created_at": "2024-01-01T00:00:00Z"
    }
  ]
}
```

### Create Sandbox Environment

```http
POST /integrations/sandboxes
```

**Required Scope:** `integrations:sandboxes.create`

**Request Body:**

```json
{
  "sandbox_name": "Partner Integration Testing",
  "sandbox_slug": "partner-testing",
  "sandbox_description": "Sandbox for testing partner API integration",
  "api_client_id": "client-uuid-1",
  "data_mode": "synthetic",
  "synthetic_config": {
    "borrower_count": 100,
    "loan_count": 50,
    "include_edge_cases": true
  },
  "enabled_modules": ["loans", "borrowers", "documents"],
  "rate_limit_per_minute": 200,
  "max_api_calls_per_day": 50000,
  "webhook_capture_enabled": true,
  "request_recording_enabled": true,
  "expires_in_days": 30
}
```

**Response: 201 Created**

```json
{
  "data": {
    "id": "sandbox-uuid-2",
    "sandbox_name": "Partner Integration Testing",
    "sandbox_slug": "partner-testing",
    "base_url": "https://sandbox-xyz789.api.los.example.com/v1",
    "sandbox_api_key": "los_s1a2b3c4__sandbox_key_abcdefghijklmnopqrstuvwxyz",
    "data_mode": "synthetic",
    "status": "provisioning",
    "provisioning_status": "in_progress",
    "expires_at": "2024-02-14T12:00:00Z",
    "created_at": "2024-01-15T12:00:00Z"
  },
  "warnings": [
    "Store the sandbox_api_key securely. It will only be shown once."
  ]
}
```

### Get Sandbox Details

```http
GET /integrations/sandboxes/{sandbox_id}
```

**Required Scope:** `integrations:sandboxes.read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `include` | string | Related data: `captured_webhooks`, `recorded_requests`, `stats` |

**Response: 200 OK**

```json
{
  "data": {
    "id": "sandbox-uuid-1",
    "sandbox_name": "Integration Testing",
    "sandbox_slug": "integration-testing",
    "sandbox_description": "Main testing sandbox",
    "base_url": "https://sandbox-abc123.api.los.example.com/v1",
    "api_version": "v1",
    "data_mode": "synthetic",
    "synthetic_config": {
      "borrower_count": 100,
      "loan_count": 50
    },
    "synthetic_borrower_count": 100,
    "synthetic_loan_count": 50,
    "enabled_modules": ["loans", "borrowers", "documents"],
    "rate_limit_per_minute": 200,
    "max_api_calls_per_day": 50000,
    "api_calls_today": 500,
    "api_calls_total": 15000,
    "storage_used_mb": 25,
    "webhook_capture_enabled": true,
    "request_recording_enabled": true,
    "error_simulation_enabled": false,
    "latency_simulation_enabled": false,
    "status": "active",
    "provisioning_status": "completed",
    "expires_at": "2024-02-15T00:00:00Z",
    "auto_extend": true,
    "created_at": "2024-01-01T00:00:00Z",
    "stats": {
      "total_requests": 15000,
      "successful_requests": 14800,
      "error_requests": 200,
      "avg_response_time_ms": 150,
      "unique_endpoints_called": 25
    }
  }
}
```

### Reset Sandbox Data

```http
POST /integrations/sandboxes/{sandbox_id}/reset
```

**Required Scope:** `integrations:sandboxes.admin`

**Request Body:**

```json
{
  "reset_type": "full",
  "preserve_configuration": true,
  "new_seed": 12345
}
```

**Response: 200 OK**

### Get Captured Webhooks

```http
GET /integrations/sandboxes/{sandbox_id}/webhooks
```

**Required Scope:** `integrations:sandboxes.read`

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "captured-webhook-1",
      "event_type": "loan.status.changed",
      "payload": {
        "loan_id": "loan-123",
        "old_status": "processing",
        "new_status": "approved"
      },
      "delivery_attempted_at": "2024-01-15T10:30:00Z",
      "delivery_status": "captured"
    }
  ]
}
```

### Get Recorded Requests

```http
GET /integrations/sandboxes/{sandbox_id}/requests
```

**Required Scope:** `integrations:sandboxes.read`

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "request-1",
      "method": "GET",
      "path": "/v1/loans/loan-123",
      "query_params": {},
      "request_headers": {
        "Authorization": "ApiKey [REDACTED]"
      },
      "response_status": 200,
      "response_time_ms": 150,
      "recorded_at": "2024-01-15T10:30:00Z"
    }
  ]
}
```

### Configure Error Simulation

```http
POST /integrations/sandboxes/{sandbox_id}/simulate-errors
```

**Required Scope:** `integrations:sandboxes.admin`

**Request Body:**

```json
{
  "enabled": true,
  "error_config": {
    "endpoints": {
      "/v1/loans/*": {
        "error_rate_percent": 10,
        "error_codes": [500, 503],
        "latency_ms": 5000
      }
    },
    "global_error_rate_percent": 5
  }
}
```

**Response: 200 OK**

### Extend Sandbox

```http
POST /integrations/sandboxes/{sandbox_id}/extend
```

**Required Scope:** `integrations:sandboxes.admin`

**Request Body:**

```json
{
  "extend_days": 30
}
```

**Response: 200 OK**

### Delete Sandbox

```http
DELETE /integrations/sandboxes/{sandbox_id}
```

**Required Scope:** `integrations:sandboxes.delete`

**Response: 204 No Content**

---

## Usage & Analytics

### Get API Usage Statistics

```http
GET /integrations/analytics/usage
```

**Required Scope:** `integrations:analytics.read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `start_date` | datetime | Start of date range |
| `end_date` | datetime | End of date range |
| `granularity` | string | `hour`, `day`, `week`, `month` |
| `api_client_id` | uuid | Filter by client |
| `api_key_id` | uuid | Filter by key |
| `environment` | string | Filter by environment |

**Response: 200 OK**

```json
{
  "data": {
    "summary": {
      "total_requests": 1500000,
      "successful_requests": 1485000,
      "failed_requests": 15000,
      "avg_response_time_ms": 250,
      "p95_response_time_ms": 500,
      "p99_response_time_ms": 1200,
      "unique_endpoints": 45,
      "unique_clients": 15
    },
    "time_series": [
      {
        "timestamp": "2024-01-15T00:00:00Z",
        "requests": 50000,
        "errors": 500,
        "avg_response_time_ms": 245
      }
    ],
    "by_endpoint": [
      {
        "endpoint": "/v1/loans/applications",
        "method": "GET",
        "requests": 500000,
        "avg_response_time_ms": 200
      }
    ],
    "by_status_code": {
      "200": 1400000,
      "201": 80000,
      "400": 10000,
      "401": 2000,
      "500": 3000
    },
    "by_client": [
      {
        "api_client_id": "client-uuid-1",
        "client_name": "CRM Integration",
        "requests": 500000
      }
    ]
  }
}
```

### Get Rate Limit Status

```http
GET /integrations/analytics/rate-limits
```

**Required Scope:** `integrations:analytics.read`

**Response: 200 OK**

```json
{
  "data": {
    "current_limits": {
      "tier": "professional",
      "requests_per_minute": 1000,
      "requests_per_hour": 10000,
      "requests_per_day": 100000
    },
    "current_usage": {
      "minute": {
        "used": 450,
        "remaining": 550,
        "reset_at": "2024-01-15T10:31:00Z"
      },
      "hour": {
        "used": 5000,
        "remaining": 5000,
        "reset_at": "2024-01-15T11:00:00Z"
      },
      "day": {
        "used": 45000,
        "remaining": 55000,
        "reset_at": "2024-01-16T00:00:00Z"
      }
    },
    "rate_limit_events_24h": 5,
    "throttle_events_24h": 2
  }
}
```

### Get Connector Execution Stats

```http
GET /integrations/analytics/connectors
```

**Required Scope:** `integrations:analytics.read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `connector_id` | uuid | Filter by connector |
| `config_id` | uuid | Filter by configuration |
| `start_date` | datetime | Start of date range |
| `end_date` | datetime | End of date range |

**Response: 200 OK**

```json
{
  "data": {
    "summary": {
      "total_executions": 50000,
      "successful_executions": 49000,
      "failed_executions": 1000,
      "avg_execution_time_ms": 1500,
      "total_cost_usd": 250.00
    },
    "by_connector": [
      {
        "connector_id": "connector-uuid-1",
        "connector_name": "Equifax Credit Check",
        "executions": 25000,
        "success_rate": 0.98,
        "avg_execution_time_ms": 1200,
        "cost_usd": 125.00
      }
    ],
    "by_operation": [
      {
        "operation": "pull_credit_report",
        "executions": 20000,
        "success_rate": 0.99
      }
    ],
    "error_breakdown": [
      {
        "error_type": "timeout",
        "count": 500,
        "percentage": 50
      },
      {
        "error_type": "authentication",
        "count": 200,
        "percentage": 20
      }
    ]
  }
}
```

### Get Webhook Delivery Stats

```http
GET /integrations/analytics/webhooks
```

**Required Scope:** `integrations:analytics.read`

**Response: 200 OK**

```json
{
  "data": {
    "summary": {
      "total_events": 100000,
      "delivered": 98000,
      "failed": 1500,
      "pending": 500,
      "avg_delivery_time_ms": 300,
      "retry_rate": 0.02
    },
    "by_subscription": [
      {
        "subscription_id": "webhook-uuid-1",
        "subscription_name": "Loan Status Updates",
        "events": 50000,
        "success_rate": 0.99,
        "avg_delivery_time_ms": 250
      }
    ],
    "by_event_type": [
      {
        "event_type": "loan.status.changed",
        "count": 30000,
        "success_rate": 0.98
      }
    ],
    "delivery_time_distribution": {
      "0-100ms": 30000,
      "100-500ms": 50000,
      "500-1000ms": 15000,
      "1000ms+": 5000
    }
  }
}
```

---

## OpenAPI Specification Export

### Export OpenAPI Spec

```http
GET /integrations/openapi
```

**Required Scope:** None (public for spec retrieval)

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `format` | string | `json` or `yaml` |
| `version` | string | API version |
| `include` | string | Sections to include: `all`, `core`, `webhooks` |

**Response: 200 OK**

Returns the complete OpenAPI 3.0 specification.

---

## GraphQL Endpoint (Reporting)

```http
POST /integrations/graphql
```

**Required Scope:** `integrations:graphql.query`

**Request Body:**

```graphql
query {
  apiUsage(startDate: "2024-01-01", endDate: "2024-01-15") {
    totalRequests
    successRate
    avgResponseTime
    byEndpoint {
      endpoint
      requests
      avgResponseTime
    }
  }
  connectorStats {
    connector {
      name
      category
    }
    executions
    successRate
  }
}
```

**Response: 200 OK**

```json
{
  "data": {
    "apiUsage": {
      "totalRequests": 1500000,
      "successRate": 0.99,
      "avgResponseTime": 250,
      "byEndpoint": [
        {
          "endpoint": "/v1/loans/applications",
          "requests": 500000,
          "avgResponseTime": 200
        }
      ]
    },
    "connectorStats": [
      {
        "connector": {
          "name": "Equifax Credit Check",
          "category": "credit_services"
        },
        "executions": 50000,
        "successRate": 0.98
      }
    ]
  }
}
```

---

## Health Check

```http
GET /integrations/health
```

**Authorization:** None (public)

**Response: 200 OK**

```json
{
  "status": "healthy",
  "version": "1.0.0",
  "timestamp": "2024-01-15T10:30:00Z",
  "checks": {
    "database": "healthy",
    "redis": "healthy",
    "webhook_processor": "healthy",
    "connector_gateway": "healthy",
    "ai_service": "healthy"
  }
}
```

---

## Webhook Payload Format

### Standard Webhook Payload

```json
{
  "id": "evt_550e8400e29b41d4a716446655440000",
  "type": "loan.status.changed",
  "version": "v1",
  "created_at": "2024-01-15T10:30:00Z",
  "tenant_id": "tenant-uuid-1",
  "data": {
    "loan_id": "loan-uuid-1",
    "application_id": "app-uuid-1",
    "old_status": "processing",
    "new_status": "approved",
    "changed_at": "2024-01-15T10:29:55Z",
    "changed_by": "user-uuid-1"
  },
  "resource": {
    "type": "loan",
    "id": "loan-uuid-1",
    "url": "https://api.los.example.com/v1/loans/loan-uuid-1"
  },
  "metadata": {
    "correlation_id": "corr-uuid-1",
    "idempotency_key": "idem-key-1"
  }
}
```

### Webhook Signature Verification

```
X-Webhook-ID: evt_550e8400e29b41d4a716446655440000
X-Webhook-Timestamp: 1705319400
X-Webhook-Signature: sha256=a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6

Signature = HMAC-SHA256(
  key = webhook_secret,
  message = timestamp + "." + raw_body
)
```

---

## Pagination

All list endpoints support both offset-based and cursor-based pagination.

### Offset-Based (Default)

```http
GET /integrations/clients?page=2&per_page=50
```

### Cursor-Based

```http
GET /integrations/clients?cursor=eyJpZCI6IjEyMzQifQ&limit=50
```

**Response:**

```json
{
  "data": [...],
  "meta": {
    "pagination_type": "cursor",
    "has_more": true,
    "next_cursor": "eyJpZCI6IjU2NzgifQ",
    "prev_cursor": "eyJpZCI6IjEwMDAifQ"
  }
}
```

---

## Rate Limit Response

When rate limited:

**Response: 429 Too Many Requests**

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Rate limit exceeded. Please retry after 45 seconds.",
    "retry_after": 45,
    "limit": 1000,
    "remaining": 0,
    "reset_at": "2024-01-15T10:31:00Z"
  }
}
```

**Headers:**

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1705319460
Retry-After: 45
```
