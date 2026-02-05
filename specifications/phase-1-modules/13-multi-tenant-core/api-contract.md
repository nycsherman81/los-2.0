# Module 13: Multi-Tenant Core - API Contract Specification

## Overview

This document defines the complete REST API contract for the Multi-Tenant Core module. All APIs are versioned under `/api/v1/platform/` and require platform administrator authentication unless otherwise specified.

## Base URL

```
Production: https://api.loanorigination.io/api/v1/platform
Staging:    https://api.staging.loanorigination.io/api/v1/platform
```

## Authentication

Platform APIs use JWT Bearer tokens with platform administrator scope:

```http
Authorization: Bearer <platform_admin_jwt>
```

Required JWT claims:
- `sub`: Platform admin user ID
- `scope`: Must include `platform:admin`
- `iat`, `exp`: Standard JWT timestamps

---

## API Endpoints

### 1. Tenant Management

#### 1.1 List Tenants

Retrieves a paginated list of all tenants.

```http
GET /tenants
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| page | integer | No | Page number (default: 1) |
| page_size | integer | No | Items per page (default: 20, max: 100) |
| status | string | No | Filter by status |
| subscription_tier | string | No | Filter by subscription tier |
| deployment_model | string | No | Filter by deployment model |
| search | string | No | Search by name, slug, or email |
| sort_by | string | No | Field to sort by (default: created_at) |
| sort_order | string | No | asc or desc (default: desc) |
| created_after | datetime | No | Filter by creation date |
| created_before | datetime | No | Filter by creation date |

**Response:**

```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "external_id": "TENANT-001",
      "slug": "acme-lending",
      "legal_name": "Acme Lending Corporation",
      "dba_name": "Acme Loans",
      "company_type": "mortgage_company",
      "primary_contact": {
        "name": "John Smith",
        "email": "john.smith@acmelending.com",
        "phone": "+1-555-123-4567"
      },
      "address": {
        "line1": "123 Main Street",
        "line2": "Suite 400",
        "city": "New York",
        "state_province": "NY",
        "postal_code": "10001",
        "country_code": "US"
      },
      "subscription_tier": "professional",
      "deployment_model": "shared",
      "status": "active",
      "provisioning_status": "completed",
      "trial_info": {
        "is_trial": false,
        "trial_ends_at": null,
        "converted_at": "2024-02-15T10:30:00Z"
      },
      "billing": {
        "plan_name": "Professional Monthly",
        "subscription_status": "active",
        "mrr": 499.00,
        "currency": "USD"
      },
      "stats": {
        "active_users": 15,
        "loans_this_month": 127,
        "storage_gb_used": 2.4
      },
      "created_at": "2024-01-15T08:00:00Z",
      "updated_at": "2024-03-01T14:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total_items": 156,
    "total_pages": 8,
    "has_next": true,
    "has_previous": false
  },
  "meta": {
    "request_id": "req_abc123",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 1.2 Get Tenant

Retrieves detailed information for a specific tenant.

```http
GET /tenants/{tenant_id}
```

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| tenant_id | UUID | Tenant identifier |

**Response:**

```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "external_id": "TENANT-001",
    "slug": "acme-lending",
    "legal_name": "Acme Lending Corporation",
    "dba_name": "Acme Loans",
    "company_type": "mortgage_company",
    "tax_id_last4": "5678",
    "primary_contact": {
      "name": "John Smith",
      "email": "john.smith@acmelending.com",
      "phone": "+1-555-123-4567"
    },
    "billing_contact": {
      "name": "Jane Doe",
      "email": "billing@acmelending.com"
    },
    "technical_contact": {
      "name": "Bob Wilson",
      "email": "tech@acmelending.com"
    },
    "address": {
      "line1": "123 Main Street",
      "line2": "Suite 400",
      "city": "New York",
      "state_province": "NY",
      "postal_code": "10001",
      "country_code": "US"
    },
    "subscription_tier": "professional",
    "deployment_model": "shared",
    "status": "active",
    "status_history": [
      {
        "status": "active",
        "changed_at": "2024-02-15T10:30:00Z",
        "reason": "Trial converted to paid"
      },
      {
        "status": "trial",
        "changed_at": "2024-01-15T08:00:00Z",
        "reason": "Initial signup"
      }
    ],
    "provisioning": {
      "status": "completed",
      "started_at": "2024-01-15T08:00:05Z",
      "completed_at": "2024-01-15T08:02:30Z",
      "schema_name": "tenant_550e8400_e29b_41d4_a716_446655440000"
    },
    "regulatory": {
      "primary_regulator": "State Banking Department",
      "nmls_id": "12345",
      "state_licenses": [
        {"state": "NY", "license_number": "ML-12345", "expires_at": "2025-12-31"},
        {"state": "NJ", "license_number": "ML-67890", "expires_at": "2025-06-30"}
      ],
      "compliance_tier": "standard"
    },
    "integrations": {
      "stripe_customer_id": "cus_abc123",
      "stripe_subscription_id": "sub_xyz789"
    },
    "environment": "production",
    "is_sandbox": false,
    "metadata": {
      "sales_rep": "Mike Johnson",
      "lead_source": "Website"
    },
    "tags": ["enterprise-pilot", "high-priority"],
    "created_at": "2024-01-15T08:00:00Z",
    "created_by": "admin_user_123",
    "updated_at": "2024-03-01T14:30:00Z",
    "updated_by": "admin_user_456",
    "version": 5
  },
  "meta": {
    "request_id": "req_abc123",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 1.3 Create Tenant

Creates a new tenant and initiates the provisioning workflow.

```http
POST /tenants
```

**Request Body:**

```json
{
  "external_id": "TENANT-002",
  "slug": "stellar-mortgage",
  "legal_name": "Stellar Mortgage Inc.",
  "dba_name": "Stellar Home Loans",
  "company_type": "mortgage_company",
  "tax_id": "12-3456789",
  "primary_contact": {
    "name": "Sarah Johnson",
    "email": "sarah@stellarmortgage.com",
    "phone": "+1-555-987-6543"
  },
  "billing_contact": {
    "name": "Finance Team",
    "email": "finance@stellarmortgage.com"
  },
  "technical_contact": {
    "name": "IT Department",
    "email": "it@stellarmortgage.com"
  },
  "address": {
    "line1": "456 Oak Avenue",
    "city": "Los Angeles",
    "state_province": "CA",
    "postal_code": "90001",
    "country_code": "US"
  },
  "subscription_tier": "professional",
  "deployment_model": "shared",
  "regulatory": {
    "primary_regulator": "DFPI",
    "nmls_id": "54321",
    "compliance_tier": "standard"
  },
  "trial_days": 14,
  "metadata": {
    "sales_rep": "Emily Brown",
    "lead_source": "Partner Referral"
  },
  "tags": ["q1-2024-signup"]
}
```

**Response (201 Created):**

```json
{
  "data": {
    "id": "661f9511-f30c-52e5-b827-557766551111",
    "external_id": "TENANT-002",
    "slug": "stellar-mortgage",
    "legal_name": "Stellar Mortgage Inc.",
    "status": "pending_provisioning",
    "provisioning_status": "in_progress",
    "provisioning_tracking": {
      "workflow_id": "wf_prov_abc123",
      "estimated_completion": "2024-03-15T10:05:00Z",
      "steps": [
        {"name": "create_schema", "status": "completed"},
        {"name": "seed_data", "status": "in_progress"},
        {"name": "configure_features", "status": "pending"},
        {"name": "setup_billing", "status": "pending"},
        {"name": "create_admin_user", "status": "pending"}
      ]
    },
    "created_at": "2024-03-15T10:00:00Z"
  },
  "meta": {
    "request_id": "req_def456",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 1.4 Update Tenant

Updates tenant information.

```http
PATCH /tenants/{tenant_id}
```

**Request Body:**

```json
{
  "dba_name": "Stellar Premier Loans",
  "primary_contact": {
    "name": "Sarah Johnson-Miller",
    "phone": "+1-555-111-2222"
  },
  "subscription_tier": "enterprise",
  "metadata": {
    "account_manager": "David Lee"
  },
  "tags": ["q1-2024-signup", "upgraded"]
}
```

**Response:**

```json
{
  "data": {
    "id": "661f9511-f30c-52e5-b827-557766551111",
    "external_id": "TENANT-002",
    "slug": "stellar-mortgage",
    "dba_name": "Stellar Premier Loans",
    "subscription_tier": "enterprise",
    "status": "active",
    "updated_at": "2024-03-15T11:00:00Z",
    "version": 2
  },
  "meta": {
    "request_id": "req_ghi789",
    "timestamp": "2024-03-15T11:00:00Z"
  }
}
```

#### 1.5 Delete Tenant

Initiates tenant cancellation and data deletion workflow.

```http
DELETE /tenants/{tenant_id}
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| immediate | boolean | No | Skip grace period (default: false) |
| retain_data_days | integer | No | Override data retention (default: 30) |

**Request Body (optional):**

```json
{
  "reason": "Customer requested cancellation",
  "feedback": "Moving to in-house solution",
  "retain_anonymized_data": true
}
```

**Response (202 Accepted):**

```json
{
  "data": {
    "id": "661f9511-f30c-52e5-b827-557766551111",
    "status": "pending_cancellation",
    "cancellation": {
      "requested_at": "2024-03-15T12:00:00Z",
      "effective_at": "2024-04-14T12:00:00Z",
      "data_deletion_at": "2024-05-14T12:00:00Z",
      "reason": "Customer requested cancellation"
    }
  },
  "meta": {
    "request_id": "req_jkl012",
    "timestamp": "2024-03-15T12:00:00Z"
  }
}
```

#### 1.6 Suspend Tenant

Suspends a tenant's access.

```http
POST /tenants/{tenant_id}/suspend
```

**Request Body:**

```json
{
  "reason": "Payment overdue - 60 days",
  "scheduled_end": "2024-04-15T00:00:00Z",
  "notify_users": true,
  "notification_message": "Your account has been suspended due to payment issues. Please contact billing@loanorigination.io"
}
```

**Response:**

```json
{
  "data": {
    "id": "661f9511-f30c-52e5-b827-557766551111",
    "status": "suspended",
    "suspension": {
      "suspended_at": "2024-03-15T12:00:00Z",
      "reason": "Payment overdue - 60 days",
      "scheduled_end": "2024-04-15T00:00:00Z"
    }
  },
  "meta": {
    "request_id": "req_mno345",
    "timestamp": "2024-03-15T12:00:00Z"
  }
}
```

#### 1.7 Reactivate Tenant

Reactivates a suspended tenant.

```http
POST /tenants/{tenant_id}/reactivate
```

**Request Body:**

```json
{
  "reason": "Payment received",
  "notify_users": true
}
```

**Response:**

```json
{
  "data": {
    "id": "661f9511-f30c-52e5-b827-557766551111",
    "status": "active",
    "reactivated_at": "2024-03-16T09:00:00Z"
  },
  "meta": {
    "request_id": "req_pqr678",
    "timestamp": "2024-03-16T09:00:00Z"
  }
}
```

---

### 2. Tenant Settings Management

#### 2.1 List Tenant Settings

```http
GET /tenants/{tenant_id}/settings
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| category | string | No | Filter by category |
| include_defaults | boolean | No | Include default values (default: true) |
| include_inherited | boolean | No | Include inherited settings (default: true) |

**Response:**

```json
{
  "data": {
    "categories": {
      "general": {
        "timezone": {
          "id": "set_001",
          "key": "timezone",
          "value": "America/Los_Angeles",
          "value_type": "string",
          "is_default": false,
          "display_name": "Default Timezone",
          "description": "Default timezone for the tenant"
        },
        "date_format": {
          "id": "set_002",
          "key": "date_format",
          "value": "MM/DD/YYYY",
          "value_type": "string",
          "is_default": true,
          "display_name": "Date Format",
          "description": "Default date display format"
        }
      },
      "loan_processing": {
        "auto_assign_processor": {
          "id": "set_010",
          "key": "auto_assign_processor",
          "value": true,
          "value_type": "boolean",
          "is_default": false,
          "display_name": "Auto-assign Processor",
          "description": "Automatically assign processor to new applications"
        },
        "default_loan_program": {
          "id": "set_011",
          "key": "default_loan_program",
          "value": "conventional_30yr",
          "value_type": "string",
          "is_default": true,
          "display_name": "Default Loan Program"
        }
      },
      "notifications": {
        "email_notifications_enabled": {
          "id": "set_020",
          "key": "email_notifications_enabled",
          "value": true,
          "value_type": "boolean",
          "is_default": true
        },
        "sms_notifications_enabled": {
          "id": "set_021",
          "key": "sms_notifications_enabled",
          "value": false,
          "value_type": "boolean",
          "is_default": false
        }
      },
      "security": {
        "password_min_length": {
          "id": "set_030",
          "key": "password_min_length",
          "value": 12,
          "value_type": "integer",
          "is_default": false,
          "is_readonly": false,
          "validation": {
            "min": 8,
            "max": 128
          }
        },
        "session_timeout_minutes": {
          "id": "set_031",
          "key": "session_timeout_minutes",
          "value": 30,
          "value_type": "integer",
          "is_default": true
        },
        "mfa_required": {
          "id": "set_032",
          "key": "mfa_required",
          "value": true,
          "value_type": "boolean",
          "is_default": false,
          "is_readonly": true,
          "is_inherited": true,
          "inherited_from_tier": "enterprise"
        }
      }
    }
  },
  "meta": {
    "request_id": "req_stu901",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 2.2 Get Setting

```http
GET /tenants/{tenant_id}/settings/{category}/{key}
```

**Response:**

```json
{
  "data": {
    "id": "set_030",
    "tenant_id": "661f9511-f30c-52e5-b827-557766551111",
    "category": "security",
    "key": "password_min_length",
    "value": 12,
    "value_type": "integer",
    "display_name": "Minimum Password Length",
    "description": "Minimum number of characters required for user passwords",
    "is_sensitive": false,
    "is_readonly": false,
    "is_default": false,
    "default_value": 8,
    "validation": {
      "min": 8,
      "max": 128
    },
    "effective_from": "2024-02-01T00:00:00Z",
    "effective_to": null,
    "overridden_at": "2024-02-01T10:30:00Z",
    "overridden_by": "admin_user_123",
    "created_at": "2024-01-15T08:00:00Z",
    "updated_at": "2024-02-01T10:30:00Z"
  },
  "meta": {
    "request_id": "req_vwx234",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 2.3 Update Setting

```http
PUT /tenants/{tenant_id}/settings/{category}/{key}
```

**Request Body:**

```json
{
  "value": 14,
  "effective_from": "2024-04-01T00:00:00Z"
}
```

**Response:**

```json
{
  "data": {
    "id": "set_030",
    "category": "security",
    "key": "password_min_length",
    "value": 14,
    "previous_value": 12,
    "effective_from": "2024-04-01T00:00:00Z",
    "updated_at": "2024-03-15T10:30:00Z"
  },
  "meta": {
    "request_id": "req_yz0567",
    "timestamp": "2024-03-15T10:30:00Z"
  }
}
```

#### 2.4 Bulk Update Settings

```http
PATCH /tenants/{tenant_id}/settings
```

**Request Body:**

```json
{
  "settings": [
    {
      "category": "security",
      "key": "password_min_length",
      "value": 14
    },
    {
      "category": "security",
      "key": "session_timeout_minutes",
      "value": 45
    },
    {
      "category": "notifications",
      "key": "sms_notifications_enabled",
      "value": true
    }
  ]
}
```

**Response:**

```json
{
  "data": {
    "updated": 3,
    "failed": 0,
    "results": [
      {
        "category": "security",
        "key": "password_min_length",
        "status": "updated"
      },
      {
        "category": "security",
        "key": "session_timeout_minutes",
        "status": "updated"
      },
      {
        "category": "notifications",
        "key": "sms_notifications_enabled",
        "status": "updated"
      }
    ]
  },
  "meta": {
    "request_id": "req_abc890",
    "timestamp": "2024-03-15T10:30:00Z"
  }
}
```

#### 2.5 Reset Setting to Default

```http
DELETE /tenants/{tenant_id}/settings/{category}/{key}
```

**Response:**

```json
{
  "data": {
    "category": "security",
    "key": "password_min_length",
    "value": 8,
    "reset_to_default": true,
    "previous_value": 14
  },
  "meta": {
    "request_id": "req_def123",
    "timestamp": "2024-03-15T10:30:00Z"
  }
}
```

---

### 3. Feature Flag Management

#### 3.1 List Tenant Features

```http
GET /tenants/{tenant_id}/features
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| category | string | No | Filter by category |
| enabled_only | boolean | No | Only return enabled features |
| include_usage | boolean | No | Include usage statistics |

**Response:**

```json
{
  "data": {
    "features": [
      {
        "id": "feat_001",
        "feature_code": "AUTOMATED_UNDERWRITING",
        "feature_name": "Automated Underwriting System",
        "category": "automation",
        "is_enabled": true,
        "enabled_at": "2024-01-15T08:00:00Z",
        "configuration": {
          "auto_approve_threshold": 720,
          "auto_deny_threshold": 580,
          "manual_review_required_above": 500000
        },
        "usage": {
          "limit": 1000,
          "period": "monthly",
          "current_usage": 456,
          "percentage_used": 45.6,
          "reset_at": "2024-04-01T00:00:00Z"
        },
        "is_inherited": true,
        "inherited_from_tier": "professional"
      },
      {
        "id": "feat_002",
        "feature_code": "DOCUMENT_OCR",
        "feature_name": "Document OCR Processing",
        "category": "automation",
        "is_enabled": true,
        "enabled_at": "2024-02-01T00:00:00Z",
        "configuration": {
          "supported_document_types": ["paystub", "w2", "bank_statement", "tax_return"]
        },
        "usage": {
          "limit": 5000,
          "period": "monthly",
          "current_usage": 1234,
          "percentage_used": 24.7
        },
        "is_override": true,
        "override_reason": "Extended trial for evaluation",
        "override_expires_at": "2024-06-01T00:00:00Z"
      },
      {
        "id": "feat_003",
        "feature_code": "CREDIT_BUREAU_INTEGRATION",
        "feature_name": "Credit Bureau Integration",
        "category": "integration",
        "is_enabled": true,
        "configuration": {
          "default_bureau": "equifax",
          "tri_merge_enabled": true,
          "soft_pull_enabled": true
        }
      },
      {
        "id": "feat_004",
        "feature_code": "ADVANCED_ANALYTICS",
        "feature_name": "Advanced Analytics Dashboard",
        "category": "reporting",
        "is_enabled": false,
        "disabled_reason": "Not included in current tier",
        "required_tier": "enterprise"
      },
      {
        "id": "feat_005",
        "feature_code": "AI_FRAUD_DETECTION",
        "feature_name": "AI-Powered Fraud Detection",
        "category": "compliance",
        "is_enabled": true,
        "is_beta": true,
        "beta_enrolled_at": "2024-03-01T00:00:00Z"
      }
    ],
    "summary": {
      "total_features": 25,
      "enabled_features": 18,
      "inherited_features": 12,
      "overridden_features": 2,
      "beta_features": 1
    }
  },
  "meta": {
    "request_id": "req_ghi456",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 3.2 Get Feature

```http
GET /tenants/{tenant_id}/features/{feature_code}
```

**Response:**

```json
{
  "data": {
    "id": "feat_001",
    "tenant_id": "661f9511-f30c-52e5-b827-557766551111",
    "feature_code": "AUTOMATED_UNDERWRITING",
    "feature_name": "Automated Underwriting System",
    "category": "automation",
    "description": "AI-powered automated loan underwriting with configurable thresholds",
    "is_enabled": true,
    "enabled_at": "2024-01-15T08:00:00Z",
    "enabled_by": "system",
    "configuration": {
      "auto_approve_threshold": 720,
      "auto_deny_threshold": 580,
      "manual_review_required_above": 500000,
      "income_verification_required": true,
      "employment_verification_required": true
    },
    "configuration_schema": {
      "type": "object",
      "properties": {
        "auto_approve_threshold": {
          "type": "integer",
          "minimum": 300,
          "maximum": 850,
          "description": "Minimum credit score for auto-approval"
        },
        "auto_deny_threshold": {
          "type": "integer",
          "minimum": 300,
          "maximum": 850,
          "description": "Maximum credit score for auto-denial"
        }
      }
    },
    "usage": {
      "limit": 1000,
      "period": "monthly",
      "current_usage": 456,
      "usage_history": [
        {"period": "2024-02", "usage": 892},
        {"period": "2024-01", "usage": 743}
      ]
    },
    "overage": {
      "allowed": true,
      "limit_percent": 10,
      "rate_per_request": 0.50,
      "current_overage": 0
    },
    "is_inherited": true,
    "inherited_from_tier": "professional",
    "created_at": "2024-01-15T08:00:00Z",
    "updated_at": "2024-03-01T09:00:00Z"
  },
  "meta": {
    "request_id": "req_jkl789",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 3.3 Enable Feature

```http
POST /tenants/{tenant_id}/features/{feature_code}/enable
```

**Request Body:**

```json
{
  "configuration": {
    "auto_approve_threshold": 740,
    "auto_deny_threshold": 600
  },
  "effective_from": "2024-04-01T00:00:00Z",
  "reason": "Upgraded to professional tier"
}
```

**Response:**

```json
{
  "data": {
    "feature_code": "AUTOMATED_UNDERWRITING",
    "is_enabled": true,
    "enabled_at": "2024-03-15T10:00:00Z",
    "effective_from": "2024-04-01T00:00:00Z",
    "configuration": {
      "auto_approve_threshold": 740,
      "auto_deny_threshold": 600
    }
  },
  "meta": {
    "request_id": "req_mno012",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 3.4 Disable Feature

```http
POST /tenants/{tenant_id}/features/{feature_code}/disable
```

**Request Body:**

```json
{
  "reason": "Subscription downgraded",
  "effective_from": "2024-04-01T00:00:00Z"
}
```

**Response:**

```json
{
  "data": {
    "feature_code": "AUTOMATED_UNDERWRITING",
    "is_enabled": false,
    "disabled_at": "2024-03-15T10:00:00Z",
    "effective_from": "2024-04-01T00:00:00Z",
    "reason": "Subscription downgraded"
  },
  "meta": {
    "request_id": "req_pqr345",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 3.5 Update Feature Configuration

```http
PATCH /tenants/{tenant_id}/features/{feature_code}/configuration
```

**Request Body:**

```json
{
  "configuration": {
    "auto_approve_threshold": 700,
    "manual_review_required_above": 750000
  }
}
```

**Response:**

```json
{
  "data": {
    "feature_code": "AUTOMATED_UNDERWRITING",
    "configuration": {
      "auto_approve_threshold": 700,
      "auto_deny_threshold": 580,
      "manual_review_required_above": 750000,
      "income_verification_required": true,
      "employment_verification_required": true
    },
    "previous_configuration": {
      "auto_approve_threshold": 720,
      "manual_review_required_above": 500000
    },
    "updated_at": "2024-03-15T10:30:00Z"
  },
  "meta": {
    "request_id": "req_stu678",
    "timestamp": "2024-03-15T10:30:00Z"
  }
}
```

#### 3.6 Create Feature Override

```http
POST /tenants/{tenant_id}/features/{feature_code}/override
```

**Request Body:**

```json
{
  "usage_limit": 2000,
  "expires_at": "2024-06-01T00:00:00Z",
  "reason": "Enterprise pilot program",
  "approved_by": "admin_user_123"
}
```

**Response:**

```json
{
  "data": {
    "feature_code": "AUTOMATED_UNDERWRITING",
    "is_override": true,
    "override": {
      "usage_limit": 2000,
      "previous_limit": 1000,
      "created_at": "2024-03-15T10:00:00Z",
      "expires_at": "2024-06-01T00:00:00Z",
      "reason": "Enterprise pilot program",
      "approved_by": "admin_user_123"
    }
  },
  "meta": {
    "request_id": "req_vwx901",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

---

### 4. Billing and Subscription Management

#### 4.1 Get Tenant Billing

```http
GET /tenants/{tenant_id}/billing
```

**Response:**

```json
{
  "data": {
    "id": "bill_001",
    "tenant_id": "661f9511-f30c-52e5-b827-557766551111",
    "subscription": {
      "status": "active",
      "plan_id": "professional_monthly",
      "plan_name": "Professional Monthly",
      "billing_cycle": "monthly",
      "current_period": {
        "start": "2024-03-01T00:00:00Z",
        "end": "2024-03-31T23:59:59Z"
      }
    },
    "pricing": {
      "base_price": 499.00,
      "currency": "USD",
      "pricing_model": "hybrid",
      "included_users": 10,
      "per_user_price": 25.00,
      "included_loans_monthly": 500,
      "per_loan_price": 2.50
    },
    "current_usage": {
      "active_users": 15,
      "additional_users": 5,
      "additional_users_charge": 125.00,
      "loans_this_period": 623,
      "additional_loans": 123,
      "additional_loans_charge": 307.50,
      "storage_gb_used": 2.4,
      "api_calls_this_period": 45678
    },
    "estimated_invoice": {
      "base_charge": 499.00,
      "usage_charges": 432.50,
      "subtotal": 931.50,
      "discount": 0,
      "tax": 74.52,
      "total": 1006.02
    },
    "payment_method": {
      "type": "card",
      "last4": "4242",
      "expiry": "12/25",
      "brand": "visa"
    },
    "billing_contact": {
      "email": "billing@stellarmortgage.com",
      "name": "Finance Team"
    },
    "stripe": {
      "customer_id": "cus_abc123",
      "subscription_id": "sub_xyz789",
      "subscription_status": "active"
    },
    "contract": {
      "start_date": "2024-01-15",
      "end_date": null,
      "auto_renew": true
    },
    "revenue_metrics": {
      "mrr": 931.50,
      "arr": 11178.00
    }
  },
  "meta": {
    "request_id": "req_yza234",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 4.2 Update Billing Plan

```http
PUT /tenants/{tenant_id}/billing/plan
```

**Request Body:**

```json
{
  "plan_id": "enterprise_annual",
  "effective_date": "2024-04-01",
  "prorate": true,
  "preserve_overrides": true
}
```

**Response:**

```json
{
  "data": {
    "change_id": "chg_001",
    "from_plan": {
      "id": "professional_monthly",
      "name": "Professional Monthly",
      "price": 499.00
    },
    "to_plan": {
      "id": "enterprise_annual",
      "name": "Enterprise Annual",
      "price": 9999.00
    },
    "effective_date": "2024-04-01",
    "proration": {
      "credit": 166.33,
      "description": "Unused time on Professional Monthly"
    },
    "requires_payment": true,
    "amount_due": 9832.67,
    "status": "pending_payment"
  },
  "meta": {
    "request_id": "req_bcd567",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 4.3 Apply Discount

```http
POST /tenants/{tenant_id}/billing/discounts
```

**Request Body:**

```json
{
  "discount_type": "percent",
  "discount_percent": 15,
  "reason": "Annual commitment discount",
  "expires_at": "2025-04-01T00:00:00Z",
  "applies_to": "all"
}
```

**Response:**

```json
{
  "data": {
    "discount_id": "disc_001",
    "discount_type": "percent",
    "discount_percent": 15,
    "reason": "Annual commitment discount",
    "expires_at": "2025-04-01T00:00:00Z",
    "applied_at": "2024-03-15T10:00:00Z",
    "applied_by": "admin_user_123"
  },
  "meta": {
    "request_id": "req_efg890",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 4.4 Get Invoices

```http
GET /tenants/{tenant_id}/billing/invoices
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Filter by status (paid, pending, overdue) |
| from_date | date | Start date range |
| to_date | date | End date range |
| page | integer | Page number |
| page_size | integer | Items per page |

**Response:**

```json
{
  "data": {
    "invoices": [
      {
        "id": "inv_001",
        "invoice_number": "INV-SM-2024-003",
        "status": "paid",
        "period": {
          "start": "2024-02-01",
          "end": "2024-02-29"
        },
        "amounts": {
          "subtotal": 856.25,
          "discount": 0,
          "tax": 68.50,
          "total": 924.75
        },
        "currency": "USD",
        "issued_at": "2024-03-01T00:00:00Z",
        "due_at": "2024-03-01T00:00:00Z",
        "paid_at": "2024-03-01T08:15:00Z",
        "payment_method": "card_4242",
        "pdf_url": "https://invoices.loanorigination.io/inv_001.pdf",
        "stripe_invoice_id": "in_abc123"
      },
      {
        "id": "inv_002",
        "invoice_number": "INV-SM-2024-004",
        "status": "pending",
        "period": {
          "start": "2024-03-01",
          "end": "2024-03-31"
        },
        "amounts": {
          "subtotal": 931.50,
          "discount": 0,
          "tax": 74.52,
          "total": 1006.02
        },
        "currency": "USD",
        "issued_at": null,
        "due_at": "2024-04-01T00:00:00Z"
      }
    ]
  },
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total_items": 3,
    "total_pages": 1
  },
  "meta": {
    "request_id": "req_hij123",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 4.5 Record Manual Payment

```http
POST /tenants/{tenant_id}/billing/payments
```

**Request Body:**

```json
{
  "amount": 1006.02,
  "currency": "USD",
  "payment_method": "wire_transfer",
  "reference_number": "WT-20240315-001",
  "invoice_id": "inv_002",
  "notes": "Wire transfer received from Stellar Mortgage"
}
```

**Response:**

```json
{
  "data": {
    "payment_id": "pay_001",
    "amount": 1006.02,
    "currency": "USD",
    "status": "completed",
    "invoice_id": "inv_002",
    "invoice_status": "paid",
    "recorded_at": "2024-03-15T10:00:00Z",
    "recorded_by": "admin_user_123"
  },
  "meta": {
    "request_id": "req_klm456",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

---

### 5. Domain Configuration

#### 5.1 List Tenant Domains

```http
GET /tenants/{tenant_id}/domains
```

**Response:**

```json
{
  "data": {
    "domains": [
      {
        "id": "dom_001",
        "domain_name": "stellar-mortgage.loanorigination.io",
        "domain_type": "subdomain",
        "is_primary": false,
        "verification_status": "verified",
        "ssl_status": "active",
        "status": "active"
      },
      {
        "id": "dom_002",
        "domain_name": "loans.stellarmortgage.com",
        "domain_type": "custom",
        "is_primary": true,
        "verification_status": "verified",
        "ssl_status": "active",
        "status": "active",
        "dns_configuration": {
          "type": "CNAME",
          "target": "custom.loanorigination.io"
        }
      },
      {
        "id": "dom_003",
        "domain_name": "apply.stellarhomes.com",
        "domain_type": "custom",
        "is_primary": false,
        "verification_status": "pending",
        "verification": {
          "method": "dns_txt",
          "token": "los-verify-abc123xyz",
          "instructions": "Add TXT record: _los-verify.apply.stellarhomes.com = los-verify-abc123xyz"
        },
        "status": "pending"
      }
    ],
    "platform_domain": "stellar-mortgage.loanorigination.io"
  },
  "meta": {
    "request_id": "req_nop789",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 5.2 Add Domain

```http
POST /tenants/{tenant_id}/domains
```

**Request Body:**

```json
{
  "domain_name": "apply.stellarhomes.com",
  "domain_type": "custom",
  "is_primary": false,
  "verification_method": "dns_txt"
}
```

**Response (201 Created):**

```json
{
  "data": {
    "id": "dom_003",
    "domain_name": "apply.stellarhomes.com",
    "domain_type": "custom",
    "verification_status": "pending",
    "verification": {
      "method": "dns_txt",
      "token": "los-verify-abc123xyz",
      "record_name": "_los-verify.apply.stellarhomes.com",
      "record_value": "los-verify-abc123xyz",
      "instructions": "Add a TXT record to your DNS:\n  Name: _los-verify\n  Value: los-verify-abc123xyz",
      "expires_at": "2024-03-22T10:00:00Z"
    },
    "dns_configuration": {
      "pending_records": [
        {
          "type": "CNAME",
          "name": "apply.stellarhomes.com",
          "value": "custom.loanorigination.io",
          "required": true
        }
      ]
    },
    "status": "pending",
    "created_at": "2024-03-15T10:00:00Z"
  },
  "meta": {
    "request_id": "req_qrs012",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 5.3 Verify Domain

```http
POST /tenants/{tenant_id}/domains/{domain_id}/verify
```

**Response:**

```json
{
  "data": {
    "id": "dom_003",
    "domain_name": "apply.stellarhomes.com",
    "verification_status": "verified",
    "verification": {
      "verified_at": "2024-03-15T11:00:00Z",
      "method": "dns_txt",
      "dns_records_found": [
        {
          "type": "TXT",
          "name": "_los-verify.apply.stellarhomes.com",
          "value": "los-verify-abc123xyz"
        }
      ]
    },
    "next_steps": {
      "configure_dns": true,
      "pending_records": [
        {
          "type": "CNAME",
          "name": "apply.stellarhomes.com",
          "value": "custom.loanorigination.io"
        }
      ]
    }
  },
  "meta": {
    "request_id": "req_tuv345",
    "timestamp": "2024-03-15T11:00:00Z"
  }
}
```

#### 5.4 Set Primary Domain

```http
POST /tenants/{tenant_id}/domains/{domain_id}/set-primary
```

**Response:**

```json
{
  "data": {
    "id": "dom_003",
    "domain_name": "apply.stellarhomes.com",
    "is_primary": true,
    "previous_primary": {
      "id": "dom_002",
      "domain_name": "loans.stellarmortgage.com"
    }
  },
  "meta": {
    "request_id": "req_wxy678",
    "timestamp": "2024-03-15T11:00:00Z"
  }
}
```

#### 5.5 Delete Domain

```http
DELETE /tenants/{tenant_id}/domains/{domain_id}
```

**Response (204 No Content)**

---

### 6. Branding Configuration

#### 6.1 Get Tenant Branding

```http
GET /tenants/{tenant_id}/branding
```

**Response:**

```json
{
  "data": {
    "id": "brand_001",
    "tenant_id": "661f9511-f30c-52e5-b827-557766551111",
    "brand_identity": {
      "brand_name": "Stellar Home Loans",
      "tagline": "Your Path to Homeownership",
      "legal_entity_name": "Stellar Mortgage Inc."
    },
    "logos": {
      "primary": {
        "url": "https://cdn.loanorigination.io/tenants/stellar/logo-primary.svg",
        "width": 200,
        "height": 60
      },
      "inverted": {
        "url": "https://cdn.loanorigination.io/tenants/stellar/logo-inverted.svg"
      },
      "icon": {
        "url": "https://cdn.loanorigination.io/tenants/stellar/icon.svg"
      },
      "favicon": {
        "url": "https://cdn.loanorigination.io/tenants/stellar/favicon.ico"
      }
    },
    "colors": {
      "primary": "#2563EB",
      "primary_dark": "#1D4ED8",
      "primary_light": "#3B82F6",
      "secondary": "#10B981",
      "accent": "#F59E0B",
      "success": "#22C55E",
      "warning": "#EAB308",
      "error": "#EF4444",
      "background": "#FFFFFF",
      "surface": "#F8FAFC",
      "text_primary": "#1E293B",
      "text_secondary": "#64748B"
    },
    "typography": {
      "font_family_primary": "Inter",
      "font_family_secondary": "Merriweather",
      "font_family_monospace": "JetBrains Mono",
      "font_cdn_urls": [
        "https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap"
      ]
    },
    "theme": {
      "mode": "light",
      "custom_css": null
    },
    "email": {
      "from_name": "Stellar Home Loans",
      "from_address": "noreply@stellarmortgage.com",
      "reply_to": "support@stellarmortgage.com",
      "header_html": "<div style='background:#2563EB;padding:20px;text-align:center;'><img src='{{logo_url}}' alt='Stellar Home Loans' /></div>",
      "footer_html": "<div style='padding:20px;text-align:center;color:#64748B;'>Stellar Mortgage Inc. | NMLS #54321</div>"
    },
    "portal": {
      "welcome_message": "Welcome to Stellar Home Loans! We're here to help you find the perfect mortgage.",
      "help_url": "https://help.stellarmortgage.com",
      "support_email": "support@stellarmortgage.com",
      "support_phone": "+1-800-555-0123",
      "custom_links": [
        {"label": "About Us", "url": "https://stellarmortgage.com/about"},
        {"label": "Contact", "url": "https://stellarmortgage.com/contact"}
      ]
    },
    "login": {
      "background_url": "https://cdn.loanorigination.io/tenants/stellar/login-bg.jpg",
      "welcome_text": "Sign in to manage your loan application"
    },
    "social_links": {
      "website": "https://stellarmortgage.com",
      "linkedin": "https://linkedin.com/company/stellar-mortgage",
      "twitter": "https://twitter.com/stellarmortgage"
    },
    "legal": {
      "privacy_policy_url": "https://stellarmortgage.com/privacy",
      "terms_of_service_url": "https://stellarmortgage.com/terms"
    },
    "compliance_badges": [
      {"name": "Equal Housing Lender", "image_url": "https://cdn.loanorigination.io/badges/ehl.png"},
      {"name": "NMLS", "image_url": "https://cdn.loanorigination.io/badges/nmls.png"}
    ],
    "localization": {
      "default_locale": "en-US",
      "supported_locales": ["en-US", "es-US"],
      "date_format": "MM/DD/YYYY",
      "time_format": "h:mm A",
      "timezone": "America/Los_Angeles",
      "currency_format": "USD"
    },
    "feature_flags": {
      "show_powered_by": false,
      "custom_login_enabled": true,
      "custom_portal_enabled": true
    },
    "versioning": {
      "published_version": 3,
      "has_draft": true,
      "last_published_at": "2024-03-01T10:00:00Z"
    }
  },
  "meta": {
    "request_id": "req_zab901",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 6.2 Update Branding

```http
PATCH /tenants/{tenant_id}/branding
```

**Request Body:**

```json
{
  "brand_identity": {
    "tagline": "Making Homeownership Simple"
  },
  "colors": {
    "primary": "#1E40AF",
    "primary_dark": "#1E3A8A"
  },
  "portal": {
    "welcome_message": "Welcome! Let's find your perfect home loan."
  }
}
```

**Response:**

```json
{
  "data": {
    "id": "brand_001",
    "draft": true,
    "changes": [
      {"path": "brand_identity.tagline", "from": "Your Path to Homeownership", "to": "Making Homeownership Simple"},
      {"path": "colors.primary", "from": "#2563EB", "to": "#1E40AF"},
      {"path": "colors.primary_dark", "from": "#1D4ED8", "to": "#1E3A8A"},
      {"path": "portal.welcome_message", "from": "Welcome to Stellar Home Loans!...", "to": "Welcome! Let's find your perfect home loan."}
    ],
    "updated_at": "2024-03-15T10:30:00Z"
  },
  "meta": {
    "request_id": "req_cde234",
    "timestamp": "2024-03-15T10:30:00Z"
  }
}
```

#### 6.3 Upload Branding Asset

```http
POST /tenants/{tenant_id}/branding/assets
Content-Type: multipart/form-data
```

**Form Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| file | file | Yes | Image file (PNG, SVG, ICO) |
| asset_type | string | Yes | logo_primary, logo_inverted, logo_icon, favicon, login_background |

**Response:**

```json
{
  "data": {
    "asset_type": "logo_primary",
    "url": "https://cdn.loanorigination.io/tenants/stellar/logo-primary-v2.svg",
    "key": "tenants/stellar/logo-primary-v2.svg",
    "size_bytes": 4532,
    "dimensions": {
      "width": 200,
      "height": 60
    },
    "uploaded_at": "2024-03-15T10:30:00Z"
  },
  "meta": {
    "request_id": "req_fgh567",
    "timestamp": "2024-03-15T10:30:00Z"
  }
}
```

#### 6.4 Publish Branding

```http
POST /tenants/{tenant_id}/branding/publish
```

**Request Body:**

```json
{
  "invalidate_cdn": true,
  "notes": "Updated color scheme and tagline"
}
```

**Response:**

```json
{
  "data": {
    "published_version": 4,
    "published_at": "2024-03-15T11:00:00Z",
    "published_by": "admin_user_123",
    "cdn_invalidation": {
      "status": "in_progress",
      "invalidation_id": "inv_abc123",
      "estimated_completion": "2024-03-15T11:05:00Z"
    }
  },
  "meta": {
    "request_id": "req_ijk890",
    "timestamp": "2024-03-15T11:00:00Z"
  }
}
```

#### 6.5 Preview Branding

```http
GET /tenants/{tenant_id}/branding/preview
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| component | string | login, portal, email, document |
| version | string | draft, published, or version number |

**Response:**

```json
{
  "data": {
    "preview_url": "https://preview.loanorigination.io/branding/661f9511/draft?token=abc123&expires=1710500400",
    "expires_at": "2024-03-15T12:00:00Z",
    "component": "portal",
    "version": "draft"
  },
  "meta": {
    "request_id": "req_lmn123",
    "timestamp": "2024-03-15T11:00:00Z"
  }
}
```

---

### 7. Tenant Provisioning Workflow API

#### 7.1 Get Provisioning Status

```http
GET /tenants/{tenant_id}/provisioning
```

**Response:**

```json
{
  "data": {
    "tenant_id": "661f9511-f30c-52e5-b827-557766551111",
    "status": "completed",
    "workflow_id": "wf_prov_abc123",
    "started_at": "2024-01-15T08:00:05Z",
    "completed_at": "2024-01-15T08:02:30Z",
    "duration_seconds": 145,
    "steps": [
      {
        "name": "validate_input",
        "status": "completed",
        "started_at": "2024-01-15T08:00:05Z",
        "completed_at": "2024-01-15T08:00:06Z",
        "duration_ms": 1200
      },
      {
        "name": "create_schema",
        "status": "completed",
        "started_at": "2024-01-15T08:00:06Z",
        "completed_at": "2024-01-15T08:00:45Z",
        "duration_ms": 39000,
        "details": {
          "schema_name": "tenant_661f9511_f30c_52e5_b827_557766551111",
          "tables_created": 47
        }
      },
      {
        "name": "run_migrations",
        "status": "completed",
        "started_at": "2024-01-15T08:00:45Z",
        "completed_at": "2024-01-15T08:01:30Z",
        "duration_ms": 45000,
        "details": {
          "migrations_applied": 23
        }
      },
      {
        "name": "seed_data",
        "status": "completed",
        "started_at": "2024-01-15T08:01:30Z",
        "completed_at": "2024-01-15T08:01:45Z",
        "duration_ms": 15000,
        "details": {
          "seed_files_executed": 8
        }
      },
      {
        "name": "configure_features",
        "status": "completed",
        "started_at": "2024-01-15T08:01:45Z",
        "completed_at": "2024-01-15T08:01:50Z",
        "duration_ms": 5000,
        "details": {
          "features_enabled": 18
        }
      },
      {
        "name": "setup_billing",
        "status": "completed",
        "started_at": "2024-01-15T08:01:50Z",
        "completed_at": "2024-01-15T08:02:00Z",
        "duration_ms": 10000,
        "details": {
          "stripe_customer_created": true,
          "trial_configured": true
        }
      },
      {
        "name": "create_admin_user",
        "status": "completed",
        "started_at": "2024-01-15T08:02:00Z",
        "completed_at": "2024-01-15T08:02:20Z",
        "duration_ms": 20000,
        "details": {
          "admin_email": "sarah@stellarmortgage.com",
          "invitation_sent": true
        }
      },
      {
        "name": "configure_domain",
        "status": "completed",
        "started_at": "2024-01-15T08:02:20Z",
        "completed_at": "2024-01-15T08:02:30Z",
        "duration_ms": 10000,
        "details": {
          "subdomain": "stellar-mortgage.loanorigination.io"
        }
      }
    ],
    "schema": {
      "name": "tenant_661f9511_f30c_52e5_b827_557766551111",
      "database": "los_production",
      "host": "db-primary.loanorigination.io"
    }
  },
  "meta": {
    "request_id": "req_opq456",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 7.2 Retry Provisioning

```http
POST /tenants/{tenant_id}/provisioning/retry
```

**Request Body:**

```json
{
  "from_step": "create_admin_user",
  "force": false
}
```

**Response:**

```json
{
  "data": {
    "tenant_id": "661f9511-f30c-52e5-b827-557766551111",
    "status": "in_progress",
    "workflow_id": "wf_prov_def456",
    "retry_count": 1,
    "from_step": "create_admin_user",
    "started_at": "2024-03-15T10:00:00Z"
  },
  "meta": {
    "request_id": "req_rst789",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 7.3 Rollback Provisioning

```http
POST /tenants/{tenant_id}/provisioning/rollback
```

**Request Body:**

```json
{
  "reason": "Customer cancelled during provisioning",
  "delete_data": true
}
```

**Response:**

```json
{
  "data": {
    "tenant_id": "661f9511-f30c-52e5-b827-557766551111",
    "status": "rolling_back",
    "rollback_workflow_id": "wf_rollback_abc123",
    "steps_to_rollback": [
      "configure_domain",
      "create_admin_user",
      "setup_billing",
      "configure_features",
      "seed_data",
      "run_migrations",
      "create_schema"
    ]
  },
  "meta": {
    "request_id": "req_uvw012",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

---

### 8. API Quota Management

#### 8.1 Get Tenant API Quotas

```http
GET /tenants/{tenant_id}/api-quotas
```

**Response:**

```json
{
  "data": {
    "tenant_id": "661f9511-f30c-52e5-b827-557766551111",
    "quotas": {
      "global": {
        "id": "quota_001",
        "quota_type": "global",
        "limits": {
          "requests_per_minute": 600,
          "requests_per_hour": 10000,
          "requests_per_day": 100000,
          "requests_per_month": 2000000
        },
        "concurrent": {
          "max_concurrent_requests": 100,
          "max_connections": 50
        },
        "current_usage": {
          "minute": 45,
          "hour": 1234,
          "day": 15678,
          "month": 456789
        },
        "percentage_used": {
          "minute": 7.5,
          "hour": 12.3,
          "day": 15.7,
          "month": 22.8
        }
      },
      "endpoints": [
        {
          "id": "quota_002",
          "quota_type": "endpoint",
          "endpoint_pattern": "/api/v1/loans/*",
          "limits": {
            "requests_per_minute": 100,
            "requests_per_hour": 2000
          },
          "current_usage": {
            "minute": 12,
            "hour": 345
          }
        },
        {
          "id": "quota_003",
          "quota_type": "endpoint",
          "endpoint_pattern": "/api/v1/credit-reports/*",
          "limits": {
            "requests_per_minute": 20,
            "requests_per_day": 500
          },
          "current_usage": {
            "minute": 2,
            "day": 89
          }
        }
      ],
      "webhooks": {
        "id": "quota_004",
        "quota_type": "webhook",
        "limits": {
          "requests_per_minute": 1000,
          "max_payload_size_bytes": 1048576
        }
      }
    },
    "throttle_config": {
      "strategy": "reject",
      "retry_after_seconds": 60
    },
    "overage": {
      "allowed": true,
      "limit_percent": 10,
      "rate_per_request": 0.001,
      "current_overage_count": 0,
      "current_overage_cost": 0
    }
  },
  "meta": {
    "request_id": "req_xyz345",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

#### 8.2 Update API Quota

```http
PUT /tenants/{tenant_id}/api-quotas/{quota_id}
```

**Request Body:**

```json
{
  "limits": {
    "requests_per_minute": 1000,
    "requests_per_hour": 20000
  },
  "effective_from": "2024-04-01T00:00:00Z"
}
```

**Response:**

```json
{
  "data": {
    "id": "quota_001",
    "quota_type": "global",
    "limits": {
      "requests_per_minute": 1000,
      "requests_per_hour": 20000,
      "requests_per_day": 100000,
      "requests_per_month": 2000000
    },
    "effective_from": "2024-04-01T00:00:00Z",
    "updated_at": "2024-03-15T10:00:00Z"
  },
  "meta": {
    "request_id": "req_abc678",
    "timestamp": "2024-03-15T10:00:00Z"
  }
}
```

---

### 9. Tenant Audit Log

#### 9.1 Query Audit Log

```http
GET /tenants/{tenant_id}/audit-log
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| from_date | datetime | Start date (required) |
| to_date | datetime | End date (required) |
| event_type | string | Filter by event type |
| event_category | string | Filter by category |
| actor_id | UUID | Filter by actor |
| resource_type | string | Filter by resource type |
| resource_id | UUID | Filter by resource ID |
| action_result | string | success, failure, unauthorized |
| severity | string | Filter by severity |
| page | integer | Page number |
| page_size | integer | Items per page (max: 1000) |

**Response:**

```json
{
  "data": {
    "events": [
      {
        "id": "evt_001",
        "event_id": "tenant.settings.updated",
        "event_type": "SETTING_UPDATED",
        "event_category": "configuration",
        "event_severity": "info",
        "actor": {
          "type": "user",
          "id": "user_123",
          "email": "admin@stellarmortgage.com",
          "name": "Sarah Johnson"
        },
        "resource": {
          "type": "tenant_setting",
          "id": "set_030",
          "name": "security.password_min_length"
        },
        "action": "update",
        "action_result": "success",
        "changes": {
          "previous_value": 12,
          "new_value": 14
        },
        "request": {
          "id": "req_abc123",
          "ip_address": "192.168.1.100",
          "user_agent": "Mozilla/5.0..."
        },
        "occurred_at": "2024-03-15T10:30:00Z"
      },
      {
        "id": "evt_002",
        "event_id": "tenant.feature.enabled",
        "event_type": "FEATURE_ENABLED",
        "event_category": "configuration",
        "event_severity": "notice",
        "actor": {
          "type": "admin",
          "id": "admin_456",
          "email": "platform@loanorigination.io"
        },
        "resource": {
          "type": "tenant_feature",
          "id": "feat_005",
          "name": "AI_FRAUD_DETECTION"
        },
        "action": "enable",
        "action_result": "success",
        "context": {
          "reason": "Beta enrollment approved"
        },
        "occurred_at": "2024-03-15T09:00:00Z"
      }
    ]
  },
  "pagination": {
    "page": 1,
    "page_size": 100,
    "total_items": 1547,
    "total_pages": 16
  },
  "meta": {
    "request_id": "req_def901",
    "timestamp": "2024-03-15T11:00:00Z"
  }
}
```

#### 9.2 Export Audit Log

```http
POST /tenants/{tenant_id}/audit-log/export
```

**Request Body:**

```json
{
  "from_date": "2024-01-01T00:00:00Z",
  "to_date": "2024-03-31T23:59:59Z",
  "format": "csv",
  "filters": {
    "event_category": ["security", "compliance"]
  },
  "delivery": {
    "method": "email",
    "recipients": ["compliance@stellarmortgage.com"]
  }
}
```

**Response (202 Accepted):**

```json
{
  "data": {
    "export_id": "exp_001",
    "status": "processing",
    "estimated_records": 5432,
    "estimated_completion": "2024-03-15T11:05:00Z"
  },
  "meta": {
    "request_id": "req_ghi234",
    "timestamp": "2024-03-15T11:00:00Z"
  }
}
```

---

## Error Responses

### Standard Error Format

```json
{
  "error": {
    "code": "TENANT_NOT_FOUND",
    "message": "Tenant with ID 661f9511-f30c-52e5-b827-557766551111 not found",
    "details": {
      "tenant_id": "661f9511-f30c-52e5-b827-557766551111"
    },
    "request_id": "req_xyz789",
    "timestamp": "2024-03-15T10:00:00Z",
    "documentation_url": "https://docs.loanorigination.io/errors/TENANT_NOT_FOUND"
  }
}
```

### Error Codes

| HTTP Status | Code | Description |
|-------------|------|-------------|
| 400 | INVALID_REQUEST | Request body validation failed |
| 400 | INVALID_SLUG | Slug format is invalid or already taken |
| 401 | UNAUTHORIZED | Missing or invalid authentication |
| 403 | FORBIDDEN | Insufficient permissions |
| 404 | TENANT_NOT_FOUND | Tenant does not exist |
| 404 | SETTING_NOT_FOUND | Setting does not exist |
| 404 | FEATURE_NOT_FOUND | Feature does not exist |
| 404 | DOMAIN_NOT_FOUND | Domain does not exist |
| 409 | TENANT_ALREADY_EXISTS | Tenant with this slug/external_id exists |
| 409 | DOMAIN_ALREADY_EXISTS | Domain is already registered |
| 409 | PROVISIONING_IN_PROGRESS | Tenant provisioning is already running |
| 422 | SETTING_READONLY | Setting cannot be modified |
| 422 | FEATURE_NOT_AVAILABLE | Feature not available for tier |
| 422 | DOMAIN_VERIFICATION_FAILED | Domain verification failed |
| 429 | RATE_LIMIT_EXCEEDED | API rate limit exceeded |
| 500 | INTERNAL_ERROR | Internal server error |
| 503 | SERVICE_UNAVAILABLE | Service temporarily unavailable |

---

## Webhooks

The platform publishes webhook events for tenant lifecycle changes:

```json
{
  "id": "whk_evt_001",
  "type": "tenant.created",
  "created_at": "2024-03-15T10:00:00Z",
  "data": {
    "tenant_id": "661f9511-f30c-52e5-b827-557766551111",
    "slug": "stellar-mortgage",
    "status": "pending_provisioning"
  }
}
```

See [integrations.md](./integrations.md) for complete webhook documentation.
