# Module 01: Identity & Access Management (IAM) - API Contract

## Overview

This document defines the complete REST API contract for the Identity & Access Management module. All endpoints follow RESTful conventions and use JSON for request/response payloads.

## Base URL

```
Production:  https://api.los.example.com/v1
Staging:     https://api.staging.los.example.com/v1
Development: http://localhost:8080/v1
```

## Common Headers

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes* | Bearer token from Auth0 or API key |
| `X-Tenant-ID` | Yes | UUID of the tenant context |
| `X-Request-ID` | No | Client-generated UUID for request tracing |
| `X-Idempotency-Key` | No | UUID for idempotent POST/PUT/DELETE requests |
| `Content-Type` | Yes | `application/json` for request bodies |
| `Accept` | No | `application/json` (default) |

*Not required for authentication endpoints

### Response Headers

| Header | Description |
|--------|-------------|
| `X-Request-ID` | Server-generated or echoed request ID |
| `X-Correlation-ID` | Correlation ID for distributed tracing |
| `X-RateLimit-Limit` | Rate limit ceiling |
| `X-RateLimit-Remaining` | Remaining requests in current window |
| `X-RateLimit-Reset` | Unix timestamp when limit resets |
| `X-Pagination-Total` | Total count for paginated responses |
| `X-Pagination-Pages` | Total pages for paginated responses |

## Authentication

### Auth0 Bearer Token (Primary)

```
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

### API Key (Integrations)

```
Authorization: ApiKey los_abcd_32CharacterSecretString
```

## Rate Limiting

| Endpoint Category | Authenticated User | API Key (Standard) | API Key (Premium) |
|-------------------|-------------------|-------------------|-------------------|
| Read operations | 1000/min | 60/min | 300/min |
| Write operations | 100/min | 30/min | 150/min |
| Bulk operations | 10/min | 5/min | 25/min |
| Authentication | 10/min per IP | N/A | N/A |

## Error Response Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid parameters",
    "details": [
      {
        "field": "email",
        "code": "INVALID_FORMAT",
        "message": "Email must be a valid email address"
      }
    ],
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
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
| 401 | `TOKEN_EXPIRED` | Authentication token has expired |
| 403 | `FORBIDDEN` | Insufficient permissions |
| 403 | `MFA_REQUIRED` | Action requires MFA verification |
| 404 | `NOT_FOUND` | Resource not found |
| 409 | `CONFLICT` | Resource conflict (e.g., duplicate email) |
| 422 | `UNPROCESSABLE_ENTITY` | Business rule violation |
| 429 | `RATE_LIMITED` | Rate limit exceeded |
| 500 | `INTERNAL_ERROR` | Internal server error |
| 503 | `SERVICE_UNAVAILABLE` | Service temporarily unavailable |

---

## User Management Endpoints

### List Users

Retrieves a paginated list of users within the tenant.

```
GET /iam/users
```

**Authorization:** `users:read`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number (1-indexed) |
| `per_page` | integer | 20 | Items per page (max 100) |
| `sort` | string | `created_at` | Sort field |
| `order` | string | `desc` | Sort order (`asc`, `desc`) |
| `search` | string | | Search term (name, email) |
| `status` | string | | Filter by status |
| `role_id` | uuid | | Filter by role assignment |
| `department` | string | | Filter by department |
| `include` | string | | Include relations (`roles`, `manager`) |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440001",
      "email": "john.doe@example.com",
      "email_verified": true,
      "first_name": "John",
      "last_name": "Doe",
      "display_name": "John Doe",
      "phone_number": "+1-555-123-4567",
      "job_title": "Loan Officer",
      "department": "Originations",
      "status": "active",
      "mfa_enabled": true,
      "last_login_at": "2024-01-15T10:30:00Z",
      "created_at": "2023-06-01T08:00:00Z",
      "updated_at": "2024-01-15T10:30:00Z",
      "roles": [
        {
          "id": "role-uuid-1",
          "name": "Loan Officer",
          "slug": "loan_officer"
        }
      ]
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 150,
    "total_pages": 8
  }
}
```

### Get User

Retrieves a single user by ID.

```
GET /iam/users/{user_id}
```

**Authorization:** `users:read` or `users:read_own` (for self)

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | uuid | User ID or `me` for current user |

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `include` | string | Include relations (`roles`, `permissions`, `manager`, `direct_reports`, `sessions`) |

**Response: 200 OK**

```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440001",
    "auth0_user_id": "auth0|507f1f77bcf86cd799439011",
    "email": "john.doe@example.com",
    "email_verified": true,
    "first_name": "John",
    "middle_name": "Robert",
    "last_name": "Doe",
    "display_name": "John Doe",
    "phone_number": "+1-555-123-4567",
    "phone_verified": true,
    "avatar_url": "https://cdn.los.example.com/avatars/user-123.jpg",
    "job_title": "Senior Loan Officer",
    "department": "Originations",
    "employee_id": "EMP-001234",
    "manager_id": "550e8400-e29b-41d4-a716-446655440002",
    "timezone": "America/New_York",
    "locale": "en-US",
    "date_format": "MM/DD/YYYY",
    "status": "active",
    "mfa_enabled": true,
    "mfa_methods": ["totp", "sms"],
    "last_login_at": "2024-01-15T10:30:00Z",
    "last_login_ip": "192.168.1.100",
    "last_activity_at": "2024-01-15T14:45:00Z",
    "invited_by": "550e8400-e29b-41d4-a716-446655440003",
    "invited_at": "2023-05-28T12:00:00Z",
    "activated_at": "2023-06-01T08:00:00Z",
    "created_at": "2023-06-01T08:00:00Z",
    "updated_at": "2024-01-15T10:30:00Z",
    "version": 15,
    "roles": [
      {
        "id": "role-uuid-1",
        "name": "Senior Loan Officer",
        "slug": "senior_loan_officer",
        "assigned_at": "2023-06-01T08:00:00Z"
      }
    ],
    "permissions": [
      "loans:create",
      "loans:read",
      "loans:update",
      "applications:read"
    ],
    "manager": {
      "id": "550e8400-e29b-41d4-a716-446655440002",
      "display_name": "Jane Smith",
      "email": "jane.smith@example.com"
    }
  }
}
```

### Create User

Creates a new user. This initiates the invitation flow.

```
POST /iam/users
```

**Authorization:** `users:create`

**Request Body:**

```json
{
  "email": "new.user@example.com",
  "first_name": "New",
  "last_name": "User",
  "phone_number": "+1-555-987-6543",
  "job_title": "Loan Processor",
  "department": "Processing",
  "employee_id": "EMP-001235",
  "manager_id": "550e8400-e29b-41d4-a716-446655440002",
  "timezone": "America/Los_Angeles",
  "locale": "en-US",
  "role_ids": ["role-uuid-1", "role-uuid-2"],
  "send_invitation": true,
  "invitation_message": "Welcome to ACME Lending! Please complete your account setup."
}
```

**Validation Rules:**

| Field | Rules |
|-------|-------|
| `email` | Required, valid email format, unique per tenant |
| `first_name` | Required, 1-100 characters |
| `last_name` | Required, 1-100 characters |
| `phone_number` | Optional, E.164 format |
| `job_title` | Optional, max 100 characters |
| `department` | Optional, max 100 characters |
| `employee_id` | Optional, unique per tenant, max 50 characters |
| `manager_id` | Optional, must exist in same tenant |
| `role_ids` | Required, at least one valid role |
| `send_invitation` | Optional, default true |

**Response: 201 Created**

```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440004",
    "email": "new.user@example.com",
    "first_name": "New",
    "last_name": "User",
    "status": "pending_activation",
    "invitation_sent_at": "2024-01-15T15:00:00Z",
    "invitation_expires_at": "2024-01-22T15:00:00Z",
    "created_at": "2024-01-15T15:00:00Z"
  }
}
```

### Update User

Updates an existing user.

```
PUT /iam/users/{user_id}
```

**Authorization:** `users:update` or `users:update_own` (for self, limited fields)

**Request Body:**

```json
{
  "first_name": "Updated",
  "last_name": "Name",
  "phone_number": "+1-555-111-2222",
  "job_title": "Senior Loan Processor",
  "department": "Processing",
  "manager_id": "550e8400-e29b-41d4-a716-446655440005",
  "timezone": "America/Chicago",
  "locale": "es-US",
  "version": 15
}
```

**Self-Update Allowed Fields:**
- `first_name`, `last_name`, `phone_number`, `timezone`, `locale`, `date_format`, `avatar_url`

**Response: 200 OK**

```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440001",
    "first_name": "Updated",
    "last_name": "Name",
    "updated_at": "2024-01-15T16:00:00Z",
    "version": 16
  }
}
```

### Delete User (Deactivate)

Soft-deletes a user by deactivating their account.

```
DELETE /iam/users/{user_id}
```

**Authorization:** `users:delete`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `reason` | string | Reason for deactivation |
| `revoke_sessions` | boolean | Immediately revoke all sessions (default: true) |

**Response: 204 No Content**

### Update User Status

Updates user account status.

```
POST /iam/users/{user_id}/status
```

**Authorization:** `users:update`

**Request Body:**

```json
{
  "status": "suspended",
  "reason": "Compliance review pending",
  "revoke_sessions": true
}
```

**Valid Status Transitions:**

| From | To | Notes |
|------|----|-------|
| `pending_activation` | `active` | On invitation acceptance |
| `active` | `suspended` | Temporary suspension |
| `active` | `locked` | Security lockout |
| `active` | `deactivated` | Permanent deactivation |
| `suspended` | `active` | Reactivation |
| `locked` | `active` | Unlock |

**Response: 200 OK**

### Resend Invitation

Resends the invitation email to a pending user.

```
POST /iam/users/{user_id}/resend-invitation
```

**Authorization:** `users:invite`

**Response: 200 OK**

```json
{
  "data": {
    "invitation_sent_at": "2024-01-15T16:30:00Z",
    "invitation_expires_at": "2024-01-22T16:30:00Z",
    "resend_count": 2
  }
}
```

### Unlock User

Unlocks a locked user account.

```
POST /iam/users/{user_id}/unlock
```

**Authorization:** `users:update`

**Response: 200 OK**

### Force Password Reset

Forces a user to reset their password on next login.

```
POST /iam/users/{user_id}/force-password-reset
```

**Authorization:** `users:update`

**Response: 200 OK**

---

## Role Management Endpoints

### List Roles

Retrieves all roles within the tenant.

```
GET /iam/roles
```

**Authorization:** `roles:read`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number |
| `per_page` | integer | 20 | Items per page |
| `include_inactive` | boolean | false | Include inactive roles |
| `include` | string | | Include relations (`permissions`, `users`, `user_count`) |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "role-uuid-1",
      "name": "Loan Officer",
      "slug": "loan_officer",
      "description": "Can create and manage loan applications",
      "role_type": "custom",
      "parent_role_id": null,
      "hierarchy_level": 2,
      "is_active": true,
      "is_super_admin": false,
      "is_tenant_admin": false,
      "is_default_role": true,
      "user_count": 45,
      "created_at": "2023-01-01T00:00:00Z",
      "updated_at": "2024-01-10T12:00:00Z"
    },
    {
      "id": "role-uuid-2",
      "name": "Tenant Administrator",
      "slug": "tenant_admin",
      "description": "Full administrative access within tenant",
      "role_type": "system",
      "hierarchy_level": 1,
      "is_active": true,
      "is_super_admin": false,
      "is_tenant_admin": true,
      "user_count": 3,
      "created_at": "2023-01-01T00:00:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 12,
    "total_pages": 1
  }
}
```

### Get Role

Retrieves a single role with details.

```
GET /iam/roles/{role_id}
```

**Authorization:** `roles:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `include` | string | Include relations (`permissions`, `users`) |

**Response: 200 OK**

```json
{
  "data": {
    "id": "role-uuid-1",
    "name": "Loan Officer",
    "slug": "loan_officer",
    "description": "Can create and manage loan applications",
    "role_type": "custom",
    "parent_role_id": "role-uuid-parent",
    "hierarchy_level": 2,
    "is_active": true,
    "is_super_admin": false,
    "is_tenant_admin": false,
    "is_default_role": true,
    "max_users": null,
    "created_at": "2023-01-01T00:00:00Z",
    "created_by": "user-uuid-1",
    "updated_at": "2024-01-10T12:00:00Z",
    "version": 5,
    "permissions": [
      {
        "id": "perm-uuid-1",
        "name": "loans:create",
        "description": "Create new loan applications",
        "conditions": null
      },
      {
        "id": "perm-uuid-2",
        "name": "loans:read",
        "description": "View loan applications",
        "conditions": {
          "field_restrictions": ["ssn", "credit_score"]
        }
      }
    ],
    "inherited_permissions": [
      {
        "id": "perm-uuid-3",
        "name": "applications:read",
        "from_role": {
          "id": "role-uuid-parent",
          "name": "Base User"
        }
      }
    ]
  }
}
```

### Create Role

Creates a new custom role.

```
POST /iam/roles
```

**Authorization:** `roles:create`

**Request Body:**

```json
{
  "name": "Senior Loan Officer",
  "description": "Senior loan officers with elevated permissions",
  "parent_role_id": "role-uuid-1",
  "permission_ids": [
    "perm-uuid-1",
    "perm-uuid-2",
    "perm-uuid-3"
  ],
  "is_default_role": false,
  "max_users": 10
}
```

**Validation Rules:**

| Field | Rules |
|-------|-------|
| `name` | Required, 1-100 characters, unique per tenant |
| `description` | Optional, max 1000 characters |
| `parent_role_id` | Optional, must exist, no circular references |
| `permission_ids` | Optional, valid permission IDs |
| `max_users` | Optional, positive integer |

**Response: 201 Created**

### Update Role

Updates an existing role.

```
PUT /iam/roles/{role_id}
```

**Authorization:** `roles:update`

**Request Body:**

```json
{
  "name": "Senior Loan Officer",
  "description": "Updated description",
  "permission_ids": ["perm-uuid-1", "perm-uuid-2"],
  "is_active": true,
  "version": 5
}
```

**Note:** System roles (`role_type: 'system'`) cannot be modified except for `is_active`.

**Response: 200 OK**

### Delete Role

Deletes a custom role.

```
DELETE /iam/roles/{role_id}
```

**Authorization:** `roles:delete`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `reassign_to` | uuid | Role to reassign users to (required if role has users) |

**Response: 204 No Content**

**Error: 422 Unprocessable Entity** (if role has users and no reassignment specified)

### Assign Role to User

Assigns a role to a user.

```
POST /iam/roles/{role_id}/assignments
```

**Authorization:** `roles:assign`

**Request Body:**

```json
{
  "user_id": "user-uuid-1",
  "assignment_type": "permanent",
  "effective_from": "2024-01-15T00:00:00Z",
  "effective_until": null
}
```

**Validation:**
- User cannot have the same role assigned twice (active)
- User must belong to the same tenant
- Assigner must have higher or equal hierarchy level

**Response: 201 Created**

### Revoke Role from User

Revokes a role assignment.

```
DELETE /iam/roles/{role_id}/assignments/{user_id}
```

**Authorization:** `roles:revoke`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `reason` | string | Reason for revocation |

**Response: 204 No Content**

### Get Role Hierarchy

Returns the complete role hierarchy tree.

```
GET /iam/roles/hierarchy
```

**Authorization:** `roles:read`

**Response: 200 OK**

```json
{
  "data": {
    "tree": [
      {
        "id": "role-super-admin",
        "name": "Super Administrator",
        "hierarchy_level": 0,
        "children": [
          {
            "id": "role-tenant-admin",
            "name": "Tenant Administrator",
            "hierarchy_level": 1,
            "children": [
              {
                "id": "role-manager",
                "name": "Manager",
                "hierarchy_level": 2,
                "children": []
              }
            ]
          }
        ]
      }
    ]
  }
}
```

---

## Permission Management Endpoints

### List Permissions

Retrieves all available permissions.

```
GET /iam/permissions
```

**Authorization:** `permissions:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `module` | string | Filter by module |
| `category` | string | Filter by category |
| `search` | string | Search by name or description |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "perm-uuid-1",
      "resource": "loans",
      "action": "create",
      "name": "loans:create",
      "description": "Create new loan applications",
      "category": "Loan Management",
      "module": "loans",
      "scope": "tenant",
      "requires_mfa": false,
      "requires_approval": false,
      "is_sensitive": false
    }
  ],
  "meta": {
    "grouped_by_module": {
      "iam": {
        "User Management": ["users:create", "users:read", "users:update"],
        "Role Management": ["roles:create", "roles:read"]
      },
      "loans": {
        "Loan Management": ["loans:create", "loans:read", "loans:update"]
      }
    }
  }
}
```

### Get Permission

Retrieves a single permission.

```
GET /iam/permissions/{permission_id}
```

**Authorization:** `permissions:read`

**Response: 200 OK**

### Check Permission

Checks if current user has a specific permission.

```
GET /iam/permissions/check
```

**Authorization:** Any authenticated user

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `permission` | string | Permission name (e.g., `loans:create`) |
| `resource_id` | uuid | Optional resource ID for resource-level checks |

**Response: 200 OK**

```json
{
  "data": {
    "permission": "loans:create",
    "granted": true,
    "conditions": {
      "field_restrictions": ["ssn"]
    },
    "via_role": {
      "id": "role-uuid-1",
      "name": "Loan Officer"
    }
  }
}
```

### Bulk Check Permissions

Checks multiple permissions at once.

```
POST /iam/permissions/check-bulk
```

**Authorization:** Any authenticated user

**Request Body:**

```json
{
  "permissions": [
    "loans:create",
    "loans:update",
    "loans:delete",
    "applications:read"
  ]
}
```

**Response: 200 OK**

```json
{
  "data": {
    "loans:create": true,
    "loans:update": true,
    "loans:delete": false,
    "applications:read": true
  }
}
```

---

## API Key Management Endpoints

### List API Keys

Retrieves API keys for the tenant.

```
GET /iam/api-keys
```

**Authorization:** `api_keys:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string | Filter by status (`active`, `revoked`, `expired`) |
| `type` | string | Filter by type |
| `user_id` | uuid | Filter by associated user |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "apikey-uuid-1",
      "name": "Integration - CRM Sync",
      "description": "API key for CRM integration",
      "key_prefix": "los_crm1",
      "key_type": "integration",
      "user_id": null,
      "scopes": ["loans:read", "applications:read"],
      "allowed_ips": ["10.0.0.0/8"],
      "rate_limit_per_minute": 100,
      "rate_limit_per_day": 50000,
      "status": "active",
      "expires_at": "2025-01-01T00:00:00Z",
      "last_used_at": "2024-01-15T10:30:00Z",
      "usage_count": 15234,
      "created_at": "2024-01-01T00:00:00Z",
      "created_by": "user-uuid-1"
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 5
  }
}
```

### Get API Key

Retrieves details for a single API key.

```
GET /iam/api-keys/{api_key_id}
```

**Authorization:** `api_keys:read` or `api_keys:read_own`

**Response: 200 OK**

### Create API Key

Creates a new API key.

```
POST /iam/api-keys
```

**Authorization:** `api_keys:create`

**Request Body:**

```json
{
  "name": "Integration - CRM Sync",
  "description": "API key for CRM integration",
  "key_type": "integration",
  "user_id": null,
  "scopes": ["loans:read", "applications:read"],
  "allowed_ips": ["10.0.0.0/8", "192.168.1.100"],
  "allowed_origins": ["https://crm.example.com"],
  "rate_limit_per_minute": 100,
  "rate_limit_per_day": 50000,
  "expires_at": "2025-01-01T00:00:00Z"
}
```

**Validation Rules:**

| Field | Rules |
|-------|-------|
| `name` | Required, 1-100 characters, unique per tenant |
| `key_type` | Required, one of: `integration`, `service`, `webhook`, `readonly` |
| `scopes` | Required, valid permission names |
| `allowed_ips` | Optional, valid CIDR notation |
| `expires_at` | Optional, must be future date, max 1 year |

**Response: 201 Created**

```json
{
  "data": {
    "id": "apikey-uuid-2",
    "name": "Integration - CRM Sync",
    "key_prefix": "los_xyz1",
    "api_key": "los_xyz1_a3b8c9d0e1f2g3h4i5j6k7l8m9n0o1p2",
    "scopes": ["loans:read", "applications:read"],
    "created_at": "2024-01-15T12:00:00Z"
  },
  "warning": "Store this API key securely. It will not be shown again."
}
```

**Note:** The full `api_key` is only returned once at creation.

### Update API Key

Updates API key settings (not the key itself).

```
PUT /iam/api-keys/{api_key_id}
```

**Authorization:** `api_keys:update`

**Request Body:**

```json
{
  "name": "Updated Name",
  "description": "Updated description",
  "scopes": ["loans:read"],
  "allowed_ips": ["10.0.0.0/8"],
  "rate_limit_per_minute": 200
}
```

**Response: 200 OK**

### Revoke API Key

Revokes an API key.

```
DELETE /iam/api-keys/{api_key_id}
```

**Authorization:** `api_keys:revoke`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `reason` | string | Reason for revocation |

**Response: 204 No Content**

### Rotate API Key

Generates a new key while keeping the same configuration.

```
POST /iam/api-keys/{api_key_id}/rotate
```

**Authorization:** `api_keys:update`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `grace_period_hours` | integer | Hours to keep old key active (default: 24, max: 168) |

**Response: 200 OK**

```json
{
  "data": {
    "id": "apikey-uuid-1",
    "new_key_prefix": "los_abc2",
    "api_key": "los_abc2_x1y2z3a4b5c6d7e8f9g0h1i2j3k4l5m6",
    "old_key_expires_at": "2024-01-16T12:00:00Z"
  },
  "warning": "Store this API key securely. It will not be shown again."
}
```

---

## Session Management Endpoints

### List Sessions

Lists active sessions for a user.

```
GET /iam/sessions
```

**Authorization:** `sessions:read` or `sessions:read_own`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | uuid | Filter by user (requires `sessions:read`) |
| `status` | string | Filter by status |
| `device_type` | string | Filter by device type |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "session-uuid-1",
      "user_id": "user-uuid-1",
      "device_type": "web",
      "device_name": "Chrome on Windows",
      "browser_name": "Chrome",
      "browser_version": "120.0",
      "os_name": "Windows",
      "os_version": "11",
      "ip_address": "192.168.1.100",
      "country_code": "US",
      "city": "New York",
      "started_at": "2024-01-15T08:00:00Z",
      "last_activity_at": "2024-01-15T14:30:00Z",
      "expires_at": "2024-01-16T08:00:00Z",
      "status": "active",
      "mfa_verified": true,
      "is_current": true
    }
  ],
  "meta": {
    "total": 2,
    "max_concurrent": 3
  }
}
```

### Get Current Session

Gets the current session details.

```
GET /iam/sessions/current
```

**Authorization:** Any authenticated user

**Response: 200 OK**

### Revoke Session

Revokes a specific session.

```
DELETE /iam/sessions/{session_id}
```

**Authorization:** `sessions:revoke` or `sessions:revoke_own`

**Response: 204 No Content**

### Revoke All Sessions

Revokes all sessions for a user (except current).

```
POST /iam/sessions/revoke-all
```

**Authorization:** `sessions:revoke_own`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `include_current` | boolean | Also revoke current session (default: false) |

**Response: 200 OK**

```json
{
  "data": {
    "revoked_count": 3
  }
}
```

### Extend Session

Extends the current session expiration.

```
POST /iam/sessions/current/extend
```

**Authorization:** Any authenticated user

**Response: 200 OK**

```json
{
  "data": {
    "expires_at": "2024-01-16T15:00:00Z"
  }
}
```

---

## Authentication Endpoints

### Login (Auth0 Callback)

Handles Auth0 callback after authentication.

```
POST /iam/auth/callback
```

**Authorization:** None (public endpoint with Auth0 validation)

**Request Body:**

```json
{
  "code": "auth0_authorization_code",
  "state": "csrf_state_value",
  "redirect_uri": "https://app.los.example.com/callback"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "v1.refresh_token_here",
    "token_type": "Bearer",
    "expires_in": 86400,
    "user": {
      "id": "user-uuid-1",
      "email": "user@example.com",
      "display_name": "John Doe",
      "tenant_id": "tenant-uuid-1"
    },
    "session": {
      "id": "session-uuid-1",
      "expires_at": "2024-01-16T08:00:00Z"
    },
    "mfa_required": false
  }
}
```

### Refresh Token

Refreshes an access token.

```
POST /iam/auth/refresh
```

**Authorization:** None (refresh token in body)

**Request Body:**

```json
{
  "refresh_token": "v1.refresh_token_here"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "Bearer",
    "expires_in": 86400
  }
}
```

### Logout

Logs out the user and revokes the session.

```
POST /iam/auth/logout
```

**Authorization:** Any authenticated user

**Request Body:**

```json
{
  "refresh_token": "v1.refresh_token_here"
}
```

**Response: 204 No Content**

### Initiate MFA Challenge

Initiates an MFA challenge for step-up authentication.

```
POST /iam/auth/mfa/challenge
```

**Authorization:** Any authenticated user

**Request Body:**

```json
{
  "mfa_method": "totp"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "challenge_id": "challenge-uuid-1",
    "mfa_method": "totp",
    "expires_in": 300
  }
}
```

### Verify MFA

Verifies an MFA code.

```
POST /iam/auth/mfa/verify
```

**Authorization:** Any authenticated user

**Request Body:**

```json
{
  "challenge_id": "challenge-uuid-1",
  "code": "123456"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "verified": true,
    "session_id": "session-uuid-1"
  }
}
```

---

## User Invitation Endpoints

### List Pending Invitations

Lists pending user invitations.

```
GET /iam/invitations
```

**Authorization:** `users:invite`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string | Filter by status |
| `invited_by` | uuid | Filter by inviter |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "invitation-uuid-1",
      "email": "pending.user@example.com",
      "first_name": "Pending",
      "last_name": "User",
      "status": "pending",
      "invited_at": "2024-01-14T10:00:00Z",
      "expires_at": "2024-01-21T10:00:00Z",
      "invited_by": {
        "id": "user-uuid-1",
        "display_name": "Admin User"
      },
      "roles": [
        {
          "id": "role-uuid-1",
          "name": "Loan Officer"
        }
      ],
      "resend_count": 1
    }
  ]
}
```

### Revoke Invitation

Revokes a pending invitation.

```
DELETE /iam/invitations/{invitation_id}
```

**Authorization:** `users:invite`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `reason` | string | Reason for revocation |

**Response: 204 No Content**

### Accept Invitation

Accepts an invitation (public endpoint).

```
POST /iam/invitations/accept
```

**Authorization:** None (token-based)

**Request Body:**

```json
{
  "token": "invitation_token_from_email"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "redirect_url": "https://auth0.los.example.com/authorize?...",
    "email": "pending.user@example.com",
    "tenant_name": "ACME Lending"
  }
}
```

---

## Login History Endpoints

### Get Login History

Retrieves login history for audit purposes.

```
GET /iam/login-history
```

**Authorization:** `audit_log:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `user_id` | uuid | Filter by user |
| `status` | string | Filter by status |
| `ip_address` | string | Filter by IP address |
| `start_date` | datetime | Start of date range |
| `end_date` | datetime | End of date range |
| `page` | integer | Page number |
| `per_page` | integer | Items per page (max 100) |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "login-uuid-1",
      "user_id": "user-uuid-1",
      "email_attempted": "user@example.com",
      "status": "success",
      "ip_address": "192.168.1.100",
      "country_code": "US",
      "city": "New York",
      "user_agent": "Mozilla/5.0...",
      "mfa_required": true,
      "mfa_method": "totp",
      "mfa_success": true,
      "attempted_at": "2024-01-15T08:00:00Z",
      "risk_score": 0.15,
      "risk_factors": ["new_device"]
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 50,
    "total": 1250
  }
}
```

### Export Login History

Exports login history as CSV.

```
GET /iam/login-history/export
```

**Authorization:** `audit_log:export`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `format` | string | Export format (`csv`, `json`) |
| `start_date` | datetime | Start of date range (required) |
| `end_date` | datetime | End of date range (required) |

**Response: 200 OK** (with file download headers)

---

## Audit Log Endpoints

### Get IAM Audit Log

Retrieves IAM-specific audit log entries.

```
GET /iam/audit-log
```

**Authorization:** `audit_log:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `event_type` | string | Filter by event type |
| `event_category` | string | Filter by category |
| `actor_id` | uuid | Filter by actor |
| `target_type` | string | Filter by target type |
| `target_id` | uuid | Filter by target |
| `result` | string | Filter by result |
| `start_date` | datetime | Start of date range |
| `end_date` | datetime | End of date range |
| `page` | integer | Page number |
| `per_page` | integer | Items per page (max 100) |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": 12345,
      "event_id": "event-uuid-1",
      "event_type": "user.role_assigned",
      "event_category": "role_management",
      "actor_id": "user-uuid-1",
      "actor_type": "user",
      "actor_email": "admin@example.com",
      "target_type": "user",
      "target_id": "user-uuid-2",
      "target_identifier": "john.doe@example.com",
      "action": "assign_role",
      "result": "success",
      "changes": {
        "role_id": "role-uuid-1",
        "role_name": "Loan Officer"
      },
      "occurred_at": "2024-01-15T10:30:00Z",
      "request_id": "req-uuid-1"
    }
  ]
}
```

---

## Webhook Signatures

All webhook requests include the following headers:

| Header | Description |
|--------|-------------|
| `X-LOS-Webhook-ID` | Unique identifier for the webhook delivery |
| `X-LOS-Webhook-Timestamp` | Unix timestamp of delivery attempt |
| `X-LOS-Webhook-Signature` | HMAC-SHA256 signature |

**Signature Verification:**

```
signature = HMAC-SHA256(
  key = webhook_secret,
  message = timestamp + "." + request_body
)
```

---

## Rate Limit Response

When rate limited:

**Response: 429 Too Many Requests**

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Rate limit exceeded. Please retry after 60 seconds.",
    "retry_after": 60
  }
}
```

**Headers:**

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1705330800
Retry-After: 60
```

---

## Pagination

All list endpoints support cursor-based pagination for large datasets:

**Request:**

```
GET /iam/users?cursor=eyJpZCI6Ijk5OSJ9&per_page=50
```

**Response:**

```json
{
  "data": [...],
  "meta": {
    "per_page": 50,
    "has_more": true,
    "next_cursor": "eyJpZCI6IjEwNDkifQ==",
    "prev_cursor": "eyJpZCI6Ijk1MCJ9"
  }
}
```

---

## Health Check

```
GET /iam/health
```

**Authorization:** None (public)

**Response: 200 OK**

```json
{
  "status": "healthy",
  "version": "1.0.0",
  "timestamp": "2024-01-15T12:00:00Z",
  "checks": {
    "database": "healthy",
    "auth0": "healthy",
    "cache": "healthy"
  }
}
```
