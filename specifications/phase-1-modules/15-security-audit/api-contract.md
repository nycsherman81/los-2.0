# Module 15: Security & Audit - API Contract

## Overview

This document defines the REST API contract for the Security & Audit module. These APIs provide enterprise-grade security functionality including audit log management, security event handling, data classification, retention policies, and compliance evidence collection.

## Base URL

```
Production:  https://api.los.example.com/v1/security
Staging:     https://api.staging.los.example.com/v1/security
```

## Authentication

All endpoints require authentication via OAuth 2.0 Bearer tokens with appropriate scopes.

```http
Authorization: Bearer <access_token>
```

### Required Scopes by Endpoint Category

| Category | Required Scope |
|----------|---------------|
| Audit Logs | `security:audit:read`, `security:audit:admin` |
| Security Events | `security:events:read`, `security:events:write` |
| Data Classification | `security:classification:read`, `security:classification:write` |
| Retention Policies | `security:retention:read`, `security:retention:write` |
| Compliance | `security:compliance:read`, `security:compliance:write` |
| Metrics | `security:metrics:read` |

## Common Headers

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes | Bearer token |
| `Content-Type` | Yes (POST/PUT) | `application/json` |
| `X-Request-ID` | Recommended | UUID for request tracing |
| `X-Idempotency-Key` | Recommended (POST) | UUID for idempotent operations |
| `Accept` | No | `application/json` (default) |

### Response Headers

| Header | Description |
|--------|-------------|
| `X-Request-ID` | Echoed request ID or generated UUID |
| `X-RateLimit-Limit` | Maximum requests per window |
| `X-RateLimit-Remaining` | Remaining requests in window |
| `X-RateLimit-Reset` | Unix timestamp when window resets |

## Rate Limiting

| Endpoint Category | Rate Limit | Window |
|-------------------|------------|--------|
| Audit Log Queries | 100 requests | 1 minute |
| Security Events | 500 requests | 1 minute |
| Bulk Operations | 10 requests | 1 minute |
| Metrics | 200 requests | 1 minute |

---

## API Endpoints

### 1. Audit Logs

#### 1.1 Query Audit Logs

Retrieves audit log entries with filtering and pagination.

```http
GET /audit-logs
```

**Required Scope:** `security:audit:read`

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `start_time` | ISO 8601 | Yes | Start of time range |
| `end_time` | ISO 8601 | Yes | End of time range |
| `actor_id` | UUID | No | Filter by actor |
| `actor_email` | string | No | Filter by actor email |
| `resource_type` | string | No | Filter by resource type |
| `resource_id` | UUID | No | Filter by resource ID |
| `event_type` | string | No | Filter by event type |
| `event_category` | string | No | Filter by category |
| `action` | string | No | Filter by action |
| `action_status` | string | No | Filter by status |
| `severity` | string | No | Filter by severity |
| `contains_pii` | boolean | No | Filter PII events |
| `request_id` | UUID | No | Filter by request ID |
| `trace_id` | string | No | Filter by trace ID |
| `page` | integer | No | Page number (default: 1) |
| `page_size` | integer | No | Page size (default: 50, max: 1000) |
| `sort` | string | No | Sort field (default: event_timestamp) |
| `order` | string | No | Sort order: asc, desc (default: desc) |

**Request Example:**

```http
GET /audit-logs?start_time=2024-01-01T00:00:00Z&end_time=2024-01-31T23:59:59Z&event_type=LOGIN&action_status=FAILURE&page=1&page_size=50
Authorization: Bearer <token>
X-Request-ID: 550e8400-e29b-41d4-a716-446655440000
```

**Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "log_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
        "sequence_number": 1234567890,
        "checksum": "abc123def456...",
        "event_type": "LOGIN",
        "event_category": "AUTHENTICATION",
        "severity": "WARN",
        "actor": {
          "type": "USER",
          "id": "user-uuid",
          "email": "john.doe@example.com",
          "ip_address": "192.168.1.100",
          "user_agent": "Mozilla/5.0...",
          "role": "loan_officer",
          "department": "Origination"
        },
        "resource": {
          "type": "SESSION",
          "id": null,
          "name": "User Session"
        },
        "action": "AUTHENTICATE",
        "action_status": "FAILURE",
        "failure_reason": "Invalid password",
        "failure_code": "AUTH_001",
        "source": {
          "system": "LOS",
          "component": "auth-service",
          "version": "2.1.0",
          "environment": "PRODUCTION"
        },
        "geo": {
          "country": "USA",
          "region": "California",
          "city": "San Francisco"
        },
        "event_timestamp": "2024-01-15T10:30:00.000Z",
        "contains_pii": false,
        "request_id": "req-uuid",
        "trace_id": "trace-123"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 50,
      "total_items": 1234,
      "total_pages": 25,
      "has_next": true,
      "has_previous": false
    },
    "query_metadata": {
      "time_range": {
        "start": "2024-01-01T00:00:00Z",
        "end": "2024-01-31T23:59:59Z"
      },
      "filters_applied": ["event_type", "action_status"],
      "execution_time_ms": 45
    }
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

**Response Codes:**

| Code | Description |
|------|-------------|
| 200 | Success |
| 400 | Invalid query parameters |
| 401 | Unauthorized |
| 403 | Forbidden - insufficient scope |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

---

#### 1.2 Get Audit Log by ID

Retrieves a specific audit log entry.

```http
GET /audit-logs/{log_id}
```

**Required Scope:** `security:audit:read`

**Path Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `log_id` | UUID | Audit log ID |

**Response:**

```json
{
  "success": true,
  "data": {
    "log_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "sequence_number": 1234567890,
    "checksum": "abc123def456789...",
    "previous_checksum": "xyz789abc123...",
    "chain_id": "chain-uuid",
    "event_type": "LOAN_APPLICATION_SUBMITTED",
    "event_category": "LOAN_LIFECYCLE",
    "event_subcategory": "SUBMISSION",
    "severity": "INFO",
    "actor": {
      "type": "USER",
      "id": "user-uuid",
      "email": "john.doe@example.com",
      "ip_address": "192.168.1.100",
      "user_agent": "Mozilla/5.0...",
      "session_id": "session-uuid",
      "role": "loan_officer",
      "department": "Origination"
    },
    "impersonation": null,
    "resource": {
      "type": "LOAN_APPLICATION",
      "id": "loan-uuid",
      "identifier": "LA-2024-001234",
      "name": "Smith Residence Purchase",
      "owner_id": "owner-uuid"
    },
    "action": "CREATE",
    "action_status": "SUCCESS",
    "changes": {
      "summary": {
        "fields_added": 45,
        "fields_modified": 0
      },
      "fields_modified": [],
      "old_values_hash": null,
      "new_values_hash": "hash123..."
    },
    "context": {
      "request_id": "req-uuid",
      "trace_id": "trace-123",
      "span_id": "span-456",
      "parent_span_id": null
    },
    "source": {
      "system": "LOS",
      "component": "application-service",
      "version": "2.1.0",
      "environment": "PRODUCTION"
    },
    "geo": {
      "country": "USA",
      "region": "California",
      "city": "San Francisco",
      "coordinates": {
        "latitude": 37.7749,
        "longitude": -122.4194
      },
      "jurisdiction": "US-CA"
    },
    "client": {
      "type": "WEB",
      "version": "3.0.0",
      "device_fingerprint": "fingerprint-hash"
    },
    "timing": {
      "event_timestamp": "2024-01-15T10:30:00.000Z",
      "event_timestamp_ms": 1705315800000,
      "server_timestamp": "2024-01-15T10:30:00.050Z",
      "processing_time_ms": 50
    },
    "compliance": {
      "contains_pii": true,
      "contains_phi": false,
      "contains_financial": true,
      "regulatory_relevant": true,
      "retention_category": "LOAN_ORIGINATION"
    },
    "tags": ["loan-submission", "borrower-john-smith"],
    "custom_attributes": {
      "loan_type": "CONVENTIONAL",
      "loan_amount": 450000
    }
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 1.3 Verify Audit Chain Integrity

Verifies the cryptographic integrity of the audit log chain.

```http
POST /audit-logs/verify-integrity
```

**Required Scope:** `security:audit:admin`

**Request Body:**

```json
{
  "chain_id": "chain-uuid",
  "start_sequence": 1000000,
  "end_sequence": 1000100,
  "include_details": true
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "chain_id": "chain-uuid",
    "verification_result": "VALID",
    "records_verified": 101,
    "start_sequence": 1000000,
    "end_sequence": 1000100,
    "verification_timestamp": "2024-01-15T12:00:00.000Z",
    "details": [
      {
        "sequence_number": 1000000,
        "valid": true,
        "checksum": "abc123...",
        "previous_checksum": "xyz789..."
      }
    ],
    "invalid_records": [],
    "merkle_root": "merkle-root-hash"
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 1.4 Export Audit Logs

Exports audit logs to a file for compliance/audit purposes.

```http
POST /audit-logs/export
```

**Required Scope:** `security:audit:admin`

**Request Body:**

```json
{
  "start_time": "2024-01-01T00:00:00Z",
  "end_time": "2024-01-31T23:59:59Z",
  "filters": {
    "event_types": ["LOGIN", "LOGOUT", "DATA_ACCESS"],
    "severity": ["WARN", "ERROR", "CRITICAL"],
    "contains_pii": true
  },
  "format": "CSV",
  "encryption": {
    "enabled": true,
    "algorithm": "AES-256-GCM"
  },
  "delivery": {
    "method": "S3",
    "bucket": "audit-exports",
    "prefix": "exports/2024/01/"
  },
  "notification": {
    "email": "security@example.com"
  }
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "export_id": "export-uuid",
    "status": "PROCESSING",
    "estimated_records": 50000,
    "estimated_completion": "2024-01-15T12:30:00.000Z",
    "status_url": "/audit-logs/export/export-uuid/status"
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

### 2. Security Events

#### 2.1 List Security Events

Retrieves security events with filtering.

```http
GET /security-events
```

**Required Scope:** `security:events:read`

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `start_time` | ISO 8601 | Yes | Start of time range |
| `end_time` | ISO 8601 | Yes | End of time range |
| `severity` | string | No | LOW, MEDIUM, HIGH, CRITICAL |
| `status` | string | No | Event status |
| `event_type` | string | No | Event type filter |
| `event_category` | string | No | Category filter |
| `assigned_to` | UUID | No | Assigned user |
| `incident_id` | UUID | No | Related incident |
| `source_ip` | string | No | Source IP filter |
| `user_id` | UUID | No | Related user |
| `page` | integer | No | Page number |
| `page_size` | integer | No | Page size (max: 500) |

**Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "event_id": "event-uuid",
        "event_number": 12345,
        "event_type": "BRUTE_FORCE_ATTEMPT",
        "event_category": "AUTHENTICATION",
        "severity": "HIGH",
        "priority": "HIGH",
        "detection": {
          "method": "RULE",
          "source": "auth-monitor",
          "rule_id": "RULE-001",
          "rule_name": "Brute Force Detection",
          "confidence_score": 0.95
        },
        "title": "Multiple failed login attempts detected",
        "description": "15 failed login attempts from single IP within 5 minutes",
        "threat_info": {
          "type": "CREDENTIAL_STUFFING",
          "mitre_attack_ids": ["T1110.001"],
          "mitre_tactics": ["CREDENTIAL_ACCESS"]
        },
        "affected": {
          "resource_type": "USER_ACCOUNT",
          "user_ids": ["user-uuid"],
          "data_classes": ["PII"]
        },
        "source": {
          "ip": "192.168.1.100",
          "port": 54321,
          "geo_country": "USA",
          "geo_city": "New York"
        },
        "status": "INVESTIGATING",
        "assignment": {
          "assigned_to": "analyst-uuid",
          "assigned_team": "Security Operations"
        },
        "event_timestamp": "2024-01-15T10:30:00.000Z",
        "detected_at": "2024-01-15T10:30:05.000Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 50,
      "total_items": 234,
      "total_pages": 5
    },
    "summary": {
      "total_events": 234,
      "by_severity": {
        "CRITICAL": 5,
        "HIGH": 45,
        "MEDIUM": 120,
        "LOW": 64
      },
      "by_status": {
        "NEW": 50,
        "INVESTIGATING": 30,
        "RESOLVED": 154
      }
    }
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 2.2 Get Security Event by ID

```http
GET /security-events/{event_id}
```

**Required Scope:** `security:events:read`

**Response:**

```json
{
  "success": true,
  "data": {
    "event_id": "event-uuid",
    "event_number": 12345,
    "event_type": "BRUTE_FORCE_ATTEMPT",
    "event_category": "AUTHENTICATION",
    "severity": "HIGH",
    "priority": "HIGH",
    "detection": {
      "method": "RULE",
      "source": "auth-monitor",
      "rule_id": "RULE-001",
      "rule_name": "Brute Force Detection",
      "confidence_score": 0.95
    },
    "title": "Multiple failed login attempts detected",
    "description": "15 failed login attempts from single IP within 5 minutes targeting user account john.doe@example.com",
    "raw_event_data": {
      "attempts": 15,
      "timeframe_seconds": 300,
      "unique_passwords_tried": 12
    },
    "threat_info": {
      "type": "CREDENTIAL_STUFFING",
      "attack_vector": "NETWORK",
      "mitre_attack_ids": ["T1110.001"],
      "mitre_tactics": ["CREDENTIAL_ACCESS"],
      "ioc_type": "IP_ADDRESS",
      "ioc_value": "192.168.1.100",
      "ioc_confidence": "HIGH"
    },
    "affected": {
      "resource_type": "USER_ACCOUNT",
      "resource_id": "user-uuid",
      "resource_name": "john.doe@example.com",
      "user_ids": ["user-uuid"],
      "data_classes": ["PII"]
    },
    "source": {
      "ip": "192.168.1.100",
      "port": 54321,
      "hostname": "unknown",
      "geo_country": "USA",
      "geo_city": "New York",
      "asn": "AS12345",
      "isp": "Example ISP"
    },
    "user_context": {
      "user_id": "user-uuid",
      "user_email": "john.doe@example.com",
      "user_role": "loan_officer"
    },
    "status": "INVESTIGATING",
    "triage_status": "CONFIRMED_THREAT",
    "assignment": {
      "assigned_to": "analyst-uuid",
      "assigned_team": "Security Operations",
      "escalation_level": 1
    },
    "timeline": {
      "acknowledged_at": "2024-01-15T10:35:00.000Z",
      "acknowledged_by": "analyst-uuid"
    },
    "related_events": ["event-uuid-2", "event-uuid-3"],
    "incident_id": null,
    "correlation": {
      "correlation_id": "corr-uuid",
      "correlation_rule": "Failed Login Aggregation",
      "event_count": 15,
      "first_seen": "2024-01-15T10:25:00.000Z",
      "last_seen": "2024-01-15T10:30:00.000Z"
    },
    "compliance": {
      "requires_notification": false,
      "regulatory_impact": ["SOC2"]
    },
    "event_timestamp": "2024-01-15T10:30:00.000Z",
    "detected_at": "2024-01-15T10:30:05.000Z",
    "created_at": "2024-01-15T10:30:05.000Z",
    "updated_at": "2024-01-15T10:45:00.000Z",
    "tags": ["brute-force", "authentication"],
    "custom_fields": {}
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 2.3 Update Security Event

Updates security event status and assignment.

```http
PATCH /security-events/{event_id}
```

**Required Scope:** `security:events:write`

**Request Body:**

```json
{
  "status": "INVESTIGATING",
  "triage_status": "CONFIRMED_THREAT",
  "assigned_to": "analyst-uuid",
  "assigned_team": "Security Operations",
  "priority": "CRITICAL",
  "notes": "Escalating due to pattern matching known APT behavior",
  "tags": ["apt", "priority-investigation"]
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "event_id": "event-uuid",
    "status": "INVESTIGATING",
    "triage_status": "CONFIRMED_THREAT",
    "assigned_to": "analyst-uuid",
    "updated_at": "2024-01-15T12:00:00.000Z"
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 2.4 Create Security Incident from Event

Escalates a security event to an incident.

```http
POST /security-events/{event_id}/escalate-to-incident
```

**Required Scope:** `security:events:write`

**Request Body:**

```json
{
  "incident_type": "UNAUTHORIZED_ACCESS_ATTEMPT",
  "severity": "HIGH",
  "priority": "P2",
  "title": "Coordinated brute force attack targeting multiple accounts",
  "description": "Multiple related brute force attempts detected targeting loan officer accounts",
  "related_event_ids": ["event-uuid-1", "event-uuid-2", "event-uuid-3"],
  "assigned_team": "Incident Response",
  "incident_commander": "commander-uuid"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "incident_id": "incident-uuid",
    "incident_number": "INC-2024-00045",
    "status": "NEW",
    "linked_events": 4
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

### 3. Data Classification

#### 3.1 List Data Classifications

```http
GET /data-classifications
```

**Required Scope:** `security:classification:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `category` | string | Filter by category |
| `level` | integer | Filter by level (1-5) |
| `status` | string | Filter by status |

**Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "classification_id": "class-uuid",
        "classification_code": "PII_SENSITIVE",
        "classification_name": "Sensitive Personally Identifiable Information",
        "level": 4,
        "category": "PII",
        "description": "Sensitive PII including SSN, financial account numbers, and biometric data",
        "encryption": {
          "required": true,
          "at_rest": true,
          "in_transit": true,
          "algorithm": "AES-256-GCM",
          "minimum_key_length": 256
        },
        "access_control": {
          "default_level": "RESTRICTED",
          "requires_approval": true,
          "allowed_roles": ["compliance_officer", "underwriter_senior"],
          "break_glass_enabled": true
        },
        "masking": {
          "required": true,
          "type": "PARTIAL",
          "pattern": "***-**-{last4}"
        },
        "retention": {
          "period_days": 2555,
          "policy_id": "retention-uuid"
        },
        "regulatory_frameworks": ["GLBA", "CCPA", "GDPR"],
        "status": "ACTIVE",
        "version": 2
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 50,
      "total_items": 12,
      "total_pages": 1
    }
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 3.2 Get Data Classification by ID

```http
GET /data-classifications/{classification_id}
```

**Required Scope:** `security:classification:read`

**Response:**

```json
{
  "success": true,
  "data": {
    "classification_id": "class-uuid",
    "classification_code": "PII_SENSITIVE",
    "classification_name": "Sensitive Personally Identifiable Information",
    "level": 4,
    "category": "PII",
    "subcategory": "FINANCIAL_IDENTIFIER",
    "description": "Sensitive PII including SSN, financial account numbers, and biometric data",
    "examples": [
      "Social Security Number",
      "Bank Account Number",
      "Credit Card Number",
      "Biometric Data"
    ],
    "non_examples": [
      "Name (when not combined with other PII)",
      "Business Phone Number"
    ],
    "data_elements": {
      "ssn": {
        "type": "string",
        "pattern": "^\\d{3}-\\d{2}-\\d{4}$",
        "masking": "***-**-{last4}"
      },
      "bank_account_number": {
        "type": "string",
        "masking": "*****{last4}"
      }
    },
    "regex_patterns": [
      "\\b\\d{3}-\\d{2}-\\d{4}\\b",
      "\\b\\d{9}\\b"
    ],
    "encryption": {
      "required": true,
      "at_rest": true,
      "in_transit": true,
      "algorithm": "AES-256-GCM",
      "minimum_key_length": 256
    },
    "access_control": {
      "default_level": "RESTRICTED",
      "requires_approval": true,
      "approval_workflow_id": "workflow-uuid",
      "allowed_roles": ["compliance_officer", "underwriter_senior"],
      "denied_roles": ["readonly_user"],
      "break_glass_enabled": true
    },
    "masking": {
      "required": true,
      "type": "PARTIAL",
      "pattern": "***-**-{last4}",
      "display_format": "XXX-XX-{last4}"
    },
    "retention": {
      "period_days": 2555,
      "policy_id": "retention-uuid",
      "destruction_method": "CRYPTO_ERASE",
      "legal_hold_eligible": true
    },
    "compliance": {
      "regulatory_frameworks": ["GLBA", "CCPA", "GDPR"],
      "requires_consent": true,
      "consent_type": "EXPLICIT",
      "cross_border_restricted": true,
      "allowed_jurisdictions": ["USA", "CAN"]
    },
    "handling": {
      "printing_allowed": false,
      "export_allowed": true,
      "export_requires_approval": true,
      "email_allowed": false,
      "logging_level": "DETAILED"
    },
    "audit": {
      "audit_all_access": true,
      "audit_retention_days": 2555,
      "access_review_frequency": "QUARTERLY"
    },
    "status": "ACTIVE",
    "effective_date": "2024-01-01",
    "version": 2,
    "owner": {
      "id": "owner-uuid",
      "department": "Compliance"
    },
    "review": {
      "last_reviewed_at": "2024-01-01T00:00:00.000Z",
      "last_reviewed_by": "reviewer-uuid"
    },
    "created_at": "2023-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 3.3 Create Data Classification

```http
POST /data-classifications
```

**Required Scope:** `security:classification:write`

**Request Body:**

```json
{
  "classification_code": "LOAN_FINANCIAL_DETAILS",
  "classification_name": "Loan Financial Details",
  "level": 3,
  "category": "FINANCIAL",
  "subcategory": "LOAN_DATA",
  "description": "Financial details related to loan applications including income, assets, and liabilities",
  "examples": ["Annual Income", "Monthly Debt Payments", "Asset Values"],
  "data_elements": {
    "annual_income": {
      "type": "decimal",
      "masking": null
    },
    "monthly_debt": {
      "type": "decimal",
      "masking": null
    }
  },
  "encryption": {
    "required": true,
    "at_rest": true,
    "in_transit": true,
    "algorithm": "AES-256-GCM"
  },
  "access_control": {
    "default_level": "CONFIDENTIAL",
    "requires_approval": false,
    "allowed_roles": ["loan_officer", "underwriter", "compliance_officer"]
  },
  "retention": {
    "period_days": 2555,
    "destruction_method": "CRYPTO_ERASE"
  },
  "regulatory_frameworks": ["GLBA", "ECOA"],
  "owner_id": "owner-uuid"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "classification_id": "new-class-uuid",
    "classification_code": "LOAN_FINANCIAL_DETAILS",
    "status": "ACTIVE",
    "version": 1,
    "created_at": "2024-01-15T12:00:00.000Z"
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 3.4 Update Data Classification

```http
PUT /data-classifications/{classification_id}
```

**Required Scope:** `security:classification:write`

**Request Body:** Same structure as create, with all fields.

---

#### 3.5 Classify Data Element

Analyzes and classifies a data element.

```http
POST /data-classifications/classify
```

**Required Scope:** `security:classification:read`

**Request Body:**

```json
{
  "table_name": "borrowers",
  "column_name": "ssn",
  "sample_values_hash": "hash-of-samples",
  "data_type": "VARCHAR(11)",
  "existing_classification": null
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "recommended_classification": {
      "classification_id": "class-uuid",
      "classification_code": "PII_SENSITIVE",
      "confidence": 0.98
    },
    "alternative_classifications": [
      {
        "classification_id": "class-uuid-2",
        "classification_code": "PII_STANDARD",
        "confidence": 0.45
      }
    ],
    "detection_method": "PATTERN_MATCH",
    "patterns_matched": ["SSN_FORMAT"],
    "requires_encryption": true,
    "requires_masking": true
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

### 4. Retention Policies

#### 4.1 List Retention Policies

```http
GET /retention-policies
```

**Required Scope:** `security:retention:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `data_type` | string | Filter by data type |
| `status` | string | Filter by status |

**Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "policy_id": "policy-uuid",
        "policy_code": "LOAN_APPLICATION_RETENTION",
        "policy_name": "Loan Application Data Retention",
        "data_type": "LOAN_APPLICATION",
        "retention": {
          "period_days": 2555,
          "period_type": "FROM_CLOSURE",
          "minimum_days": 2555,
          "maximum_days": 3650
        },
        "regulatory_basis": ["GLBA", "ECOA", "FCRA"],
        "archive": {
          "enabled": true,
          "after_days": 365,
          "location": "s3://archive-bucket/loans/"
        },
        "destruction": {
          "method": "CRYPTO_ERASE",
          "verification": true,
          "certificate": true
        },
        "status": "ACTIVE",
        "effective_date": "2024-01-01"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 50,
      "total_items": 8,
      "total_pages": 1
    }
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 4.2 Get Retention Policy by ID

```http
GET /retention-policies/{policy_id}
```

**Required Scope:** `security:retention:read`

**Response:**

```json
{
  "success": true,
  "data": {
    "policy_id": "policy-uuid",
    "policy_code": "LOAN_APPLICATION_RETENTION",
    "policy_name": "Loan Application Data Retention",
    "data_type": "LOAN_APPLICATION",
    "data_classification": "CONFIDENTIAL",
    "applies_to": {
      "tables": ["loan_applications", "loan_documents", "borrower_financials"],
      "documents": ["application_pdf", "disclosure_forms"]
    },
    "retention": {
      "period_days": 2555,
      "period_type": "FROM_CLOSURE",
      "minimum_days": 2555,
      "maximum_days": 3650
    },
    "legal_hold": {
      "override": true,
      "extension_days": 1825
    },
    "regulatory": {
      "basis": ["GLBA", "ECOA", "FCRA"],
      "citations": {
        "GLBA": "12 CFR 1016.6",
        "ECOA": "12 CFR 1002.12",
        "FCRA": "15 U.S.C. 1681c"
      },
      "jurisdiction": ["US"]
    },
    "archive": {
      "enabled": true,
      "after_days": 365,
      "location": "s3://archive-bucket/loans/",
      "format": "PARQUET",
      "compression": "GZIP",
      "encryption": true
    },
    "destruction": {
      "method": "CRYPTO_ERASE",
      "verification": true,
      "certificate": true,
      "witness": false
    },
    "exceptions": {
      "conditions": [
        {
          "type": "LEGAL_HOLD",
          "action": "SUSPEND_RETENTION"
        },
        {
          "type": "ACTIVE_LITIGATION",
          "action": "EXTEND_INDEFINITELY"
        }
      ],
      "approval_required": true,
      "approver_roles": ["compliance_officer", "legal_counsel"]
    },
    "notifications": {
      "before_days": [90, 30, 7],
      "recipients": ["data-retention@example.com"],
      "template": "retention_expiry_notice"
    },
    "review": {
      "frequency": "ANNUAL",
      "last_reviewed_at": "2024-01-01T00:00:00.000Z",
      "last_reviewed_by": "reviewer-uuid",
      "next_review_at": "2025-01-01"
    },
    "status": "ACTIVE",
    "effective_date": "2024-01-01",
    "version": 3,
    "description": "Retains loan application data for 7 years after loan closure per regulatory requirements",
    "rationale": "GLBA requires retention for duration of relationship plus 5 years; ECOA requires 25 months minimum",
    "owner": {
      "id": "owner-uuid",
      "department": "Compliance"
    },
    "created_at": "2023-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 4.3 Create Retention Policy

```http
POST /retention-policies
```

**Required Scope:** `security:retention:write`

**Request Body:**

```json
{
  "policy_code": "AUDIT_LOG_RETENTION",
  "policy_name": "Audit Log Retention",
  "data_type": "AUDIT_LOG",
  "data_classification": "INTERNAL",
  "applies_to_tables": ["audit_logs", "access_logs"],
  "retention_period_days": 2555,
  "retention_period_type": "FROM_CREATION",
  "regulatory_basis": ["SOC2", "GLBA"],
  "archive_enabled": true,
  "archive_after_days": 90,
  "archive_location": "s3://archive-bucket/audit-logs/",
  "destruction_method": "SECURE_DELETE",
  "owner_id": "owner-uuid"
}
```

---

#### 4.4 Get Retention Tracking Status

```http
GET /retention-policies/{policy_id}/tracking
```

**Required Scope:** `security:retention:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string | ACTIVE, ARCHIVED, PENDING_DESTRUCTION |
| `expiring_within_days` | integer | Filter by expiration window |
| `page` | integer | Page number |
| `page_size` | integer | Page size |

**Response:**

```json
{
  "success": true,
  "data": {
    "policy_id": "policy-uuid",
    "policy_code": "LOAN_APPLICATION_RETENTION",
    "summary": {
      "total_records": 125000,
      "active": 100000,
      "archived": 20000,
      "pending_destruction": 5000,
      "legal_hold": 150
    },
    "expiring_soon": {
      "30_days": 1200,
      "90_days": 5000,
      "365_days": 15000
    },
    "items": [
      {
        "tracking_id": "tracking-uuid",
        "table_name": "loan_applications",
        "record_id": "loan-uuid",
        "record_identifier": "LA-2017-001234",
        "status": "ACTIVE",
        "retention_start_date": "2017-06-15",
        "retention_end_date": "2024-06-15",
        "days_until_expiry": 152,
        "legal_hold_active": false
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 50,
      "total_items": 5000,
      "total_pages": 100
    }
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 4.5 Apply Legal Hold

```http
POST /retention-policies/legal-hold
```

**Required Scope:** `security:retention:write`

**Request Body:**

```json
{
  "legal_hold_id": "hold-uuid",
  "hold_name": "Smith v. ABC Lending - Document Preservation",
  "matter_reference": "LEGAL-2024-001",
  "reason": "Litigation hold for pending lawsuit",
  "scope": {
    "record_type": "LOAN_APPLICATION",
    "record_ids": ["loan-uuid-1", "loan-uuid-2"],
    "borrower_ids": ["borrower-uuid"],
    "date_range": {
      "start": "2020-01-01",
      "end": "2022-12-31"
    }
  },
  "hold_start_date": "2024-01-15",
  "custodian_id": "legal-counsel-uuid",
  "notification_recipients": ["legal@example.com", "compliance@example.com"]
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "legal_hold_id": "hold-uuid",
    "records_affected": 245,
    "records_by_type": {
      "loan_applications": 2,
      "loan_documents": 180,
      "communications": 63
    },
    "original_retention_dates_preserved": true,
    "hold_applied_at": "2024-01-15T12:00:00.000Z"
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

### 5. Compliance Evidence

#### 5.1 List Compliance Evidence

```http
GET /compliance/evidence
```

**Required Scope:** `security:compliance:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `control_id` | UUID | Filter by control |
| `control_code` | string | Filter by control code |
| `evidence_type` | string | Filter by type |
| `audit_id` | UUID | Filter by audit |
| `period_start` | date | Evidence period start |
| `period_end` | date | Evidence period end |
| `review_status` | string | Filter by review status |
| `page` | integer | Page number |
| `page_size` | integer | Page size |

**Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "evidence_id": "evidence-uuid",
        "evidence_number": "EVD-2024-00123",
        "control": {
          "control_id": "control-uuid",
          "control_code": "CC6.1",
          "control_name": "Logical Access Security"
        },
        "evidence_type": "LOG_EXPORT",
        "evidence_category": "AUTOMATED",
        "title": "Access Control Log Export - January 2024",
        "description": "Automated export of access control logs demonstrating enforcement of logical access policies",
        "period": {
          "start": "2024-01-01",
          "end": "2024-01-31"
        },
        "storage": {
          "type": "S3",
          "location": "s3://compliance-evidence/2024/01/EVD-2024-00123/",
          "file_name": "access_logs_2024_01.csv.enc",
          "file_size_bytes": 15678432,
          "encrypted": true
        },
        "integrity": {
          "file_hash": "sha256:abc123...",
          "verified": true,
          "verified_at": "2024-02-01T00:00:00.000Z"
        },
        "review": {
          "status": "APPROVED",
          "reviewed_by": "auditor-uuid",
          "reviewed_at": "2024-02-05T10:00:00.000Z",
          "demonstrates_effectiveness": true
        },
        "frameworks_covered": ["SOC2"],
        "soc2_criteria": ["CC6.1", "CC6.2"],
        "collection_timestamp": "2024-02-01T00:00:00.000Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 50,
      "total_items": 234,
      "total_pages": 5
    }
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 5.2 Upload Compliance Evidence

```http
POST /compliance/evidence
```

**Required Scope:** `security:compliance:write`

**Request Body (multipart/form-data):**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `file` | file | Yes | Evidence file |
| `metadata` | JSON | Yes | Evidence metadata |

**Metadata Schema:**

```json
{
  "control_id": "control-uuid",
  "evidence_type": "SCREENSHOT",
  "evidence_category": "MANUAL",
  "title": "MFA Configuration Screenshot",
  "description": "Screenshot showing MFA enforcement settings in identity provider",
  "period_start": "2024-01-01",
  "period_end": "2024-01-31",
  "collection_method": "MANUAL_CAPTURE",
  "source_system": "Okta Admin Console",
  "audit_id": "audit-uuid",
  "frameworks_covered": ["SOC2"],
  "soc2_criteria": ["CC6.1"]
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "evidence_id": "evidence-uuid",
    "evidence_number": "EVD-2024-00456",
    "storage": {
      "location": "s3://compliance-evidence/2024/01/EVD-2024-00456/",
      "file_hash": "sha256:def456..."
    },
    "review_status": "PENDING",
    "created_at": "2024-01-15T12:00:00.000Z"
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 5.3 Review Compliance Evidence

```http
POST /compliance/evidence/{evidence_id}/review
```

**Required Scope:** `security:compliance:write`

**Request Body:**

```json
{
  "review_result": "APPROVED",
  "demonstrates_effectiveness": true,
  "effectiveness_notes": "Evidence clearly demonstrates MFA is enforced for all user logins",
  "gaps_identified": null,
  "review_notes": "Verified against CC6.1 control requirements"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "evidence_id": "evidence-uuid",
    "review_status": "APPROVED",
    "reviewed_by": "auditor-uuid",
    "reviewed_at": "2024-01-15T12:00:00.000Z"
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

### 6. Compliance Controls

#### 6.1 List Compliance Controls

```http
GET /compliance/controls
```

**Required Scope:** `security:compliance:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `control_family` | string | Filter by family |
| `soc2_criteria` | string | Filter by SOC 2 criteria |
| `implementation_status` | string | Filter by implementation status |
| `status` | string | Filter by status |
| `gap_identified` | boolean | Filter controls with gaps |
| `test_overdue` | boolean | Filter overdue tests |

**Response:**

```json
{
  "success": true,
  "data": {
    "items": [
      {
        "control_id": "control-uuid",
        "control_code": "SEC-001",
        "control_family": "Access Control",
        "control_name": "Multi-Factor Authentication",
        "control_description": "MFA is required for all user authentication to production systems",
        "control_type": "PREVENTIVE",
        "control_category": "TECHNICAL",
        "automation_level": "FULLY_AUTOMATED",
        "framework_mappings": {
          "soc2_criteria": ["CC6.1"],
          "soc2_trust_principles": ["Security"],
          "nist_csf": ["PR.AC-7"],
          "iso27001": ["A.9.4.2"]
        },
        "implementation": {
          "status": "IMPLEMENTED",
          "date": "2023-06-01",
          "responsible_party": "Security Team"
        },
        "testing": {
          "frequency": "QUARTERLY",
          "last_tested_at": "2024-01-01T00:00:00.000Z",
          "last_test_result": "PASS",
          "next_test_due": "2024-04-01"
        },
        "effectiveness": {
          "rating": "EFFECTIVE",
          "maturity_level": 4,
          "gap_identified": false
        },
        "status": "ACTIVE"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 50,
      "total_items": 156,
      "total_pages": 4
    },
    "summary": {
      "total_controls": 156,
      "by_implementation_status": {
        "IMPLEMENTED": 140,
        "VERIFIED": 130,
        "IN_PROGRESS": 10,
        "NEEDS_REMEDIATION": 6
      },
      "by_test_result": {
        "PASS": 125,
        "FAIL": 5,
        "NOT_TESTED": 26
      },
      "tests_overdue": 8,
      "with_gaps": 12
    }
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 6.2 Get Control by ID

```http
GET /compliance/controls/{control_id}
```

**Required Scope:** `security:compliance:read`

**Response:**

```json
{
  "success": true,
  "data": {
    "control_id": "control-uuid",
    "control_code": "SEC-001",
    "control_family": "Access Control",
    "control_name": "Multi-Factor Authentication",
    "control_description": "Multi-factor authentication is required for all user authentication to production systems and sensitive applications",
    "control_objective": "Ensure that access to systems containing sensitive data requires multiple forms of authentication to prevent unauthorized access",
    "control_type": "PREVENTIVE",
    "control_category": "TECHNICAL",
    "automation_level": "FULLY_AUTOMATED",
    "framework_mappings": {
      "soc2_criteria": ["CC6.1"],
      "soc2_trust_principles": ["Security"],
      "nist_csf": ["PR.AC-7"],
      "iso27001": ["A.9.4.2"],
      "pci_dss": ["8.3"],
      "cis_controls": ["6.5"]
    },
    "implementation": {
      "status": "VERIFIED",
      "date": "2023-06-01",
      "details": "MFA enforced via Okta for all production system access. Hardware tokens required for admin access.",
      "responsible_party": "Security Engineering",
      "responsible_team": "Platform Security"
    },
    "testing": {
      "frequency": "QUARTERLY",
      "last_tested_at": "2024-01-01T00:00:00.000Z",
      "last_tested_by": "auditor-uuid",
      "last_test_result": "PASS",
      "next_test_due": "2024-04-01",
      "test_procedure": "1. Attempt login without MFA - verify denial\n2. Verify MFA prompt appears\n3. Complete MFA and verify access granted\n4. Review access logs for MFA events",
      "evidence_required": ["Screenshot of MFA prompt", "Access logs showing MFA events", "Configuration export"]
    },
    "effectiveness": {
      "rating": "EFFECTIVE",
      "maturity_level": 4,
      "gap_identified": false
    },
    "risk": {
      "if_failed": "HIGH",
      "compensating_controls": [],
      "dependencies": ["control-uuid-2"]
    },
    "documentation": {
      "policy_references": [
        {
          "id": "policy-uuid",
          "name": "Access Control Policy",
          "section": "4.2"
        }
      ],
      "procedure_references": [
        {
          "id": "proc-uuid",
          "name": "MFA Enrollment Procedure"
        }
      ],
      "evidence_locations": [
        {
          "type": "S3",
          "path": "s3://compliance-evidence/controls/SEC-001/"
        }
      ]
    },
    "review": {
      "frequency": "ANNUAL",
      "last_reviewed_at": "2024-01-01T00:00:00.000Z",
      "last_reviewed_by": "reviewer-uuid",
      "next_review_due": "2025-01-01"
    },
    "status": "ACTIVE",
    "effective_date": "2023-06-01",
    "version": 2,
    "owner": {
      "id": "owner-uuid",
      "name": "Jane Smith",
      "email": "jane.smith@example.com"
    },
    "created_at": "2023-01-01T00:00:00.000Z",
    "updated_at": "2024-01-01T00:00:00.000Z"
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 6.3 Record Control Test Result

```http
POST /compliance/controls/{control_id}/test-results
```

**Required Scope:** `security:compliance:write`

**Request Body:**

```json
{
  "test_date": "2024-01-15",
  "test_result": "PASS",
  "test_type": "PERIODIC",
  "tester_id": "tester-uuid",
  "test_procedure_followed": "SEC-001-TEST-PROC-V2",
  "observations": "MFA successfully enforced for all test scenarios",
  "evidence_collected": [
    {
      "evidence_type": "SCREENSHOT",
      "description": "MFA prompt screenshot",
      "file_id": "file-uuid-1"
    },
    {
      "evidence_type": "LOG_EXPORT",
      "description": "Access logs showing MFA events",
      "file_id": "file-uuid-2"
    }
  ],
  "exceptions_noted": [],
  "recommendations": []
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "test_result_id": "result-uuid",
    "control_id": "control-uuid",
    "test_result": "PASS",
    "next_test_due": "2024-04-15",
    "evidence_linked": 2
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

### 7. Security Metrics & Dashboard

#### 7.1 Get Security Dashboard

```http
GET /metrics/dashboard
```

**Required Scope:** `security:metrics:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `period` | string | TODAY, WEEK, MONTH, QUARTER, YEAR |
| `comparison` | boolean | Include period comparison |

**Response:**

```json
{
  "success": true,
  "data": {
    "period": {
      "start": "2024-01-01T00:00:00.000Z",
      "end": "2024-01-31T23:59:59.000Z",
      "type": "MONTH"
    },
    "security_posture": {
      "overall_score": 87,
      "trend": "IMPROVING",
      "change": 3,
      "rating": "GOOD"
    },
    "authentication": {
      "total_logins": 45678,
      "successful_logins": 44500,
      "failed_logins": 1178,
      "failure_rate": 2.58,
      "mfa_adoption": 99.2,
      "unique_users": 1234,
      "suspicious_logins": 23,
      "blocked_logins": 15
    },
    "security_events": {
      "total_events": 567,
      "by_severity": {
        "CRITICAL": 2,
        "HIGH": 15,
        "MEDIUM": 150,
        "LOW": 400
      },
      "open_events": 45,
      "mean_time_to_detect_hours": 0.5,
      "mean_time_to_respond_hours": 2.3,
      "mean_time_to_resolve_hours": 24.5
    },
    "incidents": {
      "total_incidents": 3,
      "open_incidents": 1,
      "by_severity": {
        "CRITICAL": 0,
        "HIGH": 1,
        "MEDIUM": 2,
        "LOW": 0
      },
      "data_breaches": 0,
      "mean_time_to_contain_hours": 4.2
    },
    "vulnerabilities": {
      "total_open": 45,
      "by_severity": {
        "CRITICAL": 0,
        "HIGH": 5,
        "MEDIUM": 20,
        "LOW": 20
      },
      "overdue_remediation": 3,
      "mean_time_to_remediate_days": 12,
      "patch_compliance": 98.5
    },
    "data_access": {
      "pii_access_events": 12345,
      "unique_pii_accessors": 89,
      "anomalous_access": 12,
      "break_glass_uses": 2,
      "export_requests": 45
    },
    "compliance": {
      "control_effectiveness": 94,
      "controls_tested": 145,
      "controls_passed": 140,
      "controls_with_gaps": 12,
      "evidence_collected": 234,
      "overdue_reviews": 5
    },
    "top_risks": [
      {
        "risk_type": "VULNERABILITY",
        "description": "5 high-severity vulnerabilities pending remediation",
        "severity": "HIGH",
        "action_required": "Expedite patching for affected systems"
      },
      {
        "risk_type": "COMPLIANCE",
        "description": "12 controls with identified gaps",
        "severity": "MEDIUM",
        "action_required": "Review remediation plans"
      }
    ]
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z",
    "cache_hit": false,
    "data_freshness": "2024-01-15T11:55:00.000Z"
  }
}
```

---

#### 7.2 Get Authentication Metrics

```http
GET /metrics/authentication
```

**Required Scope:** `security:metrics:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `start_time` | ISO 8601 | Start of period |
| `end_time` | ISO 8601 | End of period |
| `granularity` | string | HOUR, DAY, WEEK, MONTH |

**Response:**

```json
{
  "success": true,
  "data": {
    "period": {
      "start": "2024-01-01T00:00:00.000Z",
      "end": "2024-01-31T23:59:59.000Z"
    },
    "summary": {
      "total_attempts": 50000,
      "successful": 48500,
      "failed": 1500,
      "success_rate": 97.0,
      "unique_users": 1500,
      "unique_ips": 3200
    },
    "mfa_stats": {
      "mfa_challenges": 48500,
      "mfa_successes": 48200,
      "mfa_failures": 300,
      "mfa_bypass_attempts": 15,
      "by_factor_type": {
        "TOTP": 35000,
        "PUSH": 10000,
        "SMS": 2500,
        "HARDWARE_TOKEN": 1000
      }
    },
    "failure_analysis": {
      "by_reason": {
        "INVALID_PASSWORD": 800,
        "ACCOUNT_LOCKED": 200,
        "MFA_FAILED": 300,
        "EXPIRED_PASSWORD": 150,
        "UNKNOWN_USER": 50
      },
      "by_time_of_day": {
        "00-06": 50,
        "06-12": 400,
        "12-18": 700,
        "18-24": 350
      }
    },
    "geographic_distribution": {
      "by_country": {
        "USA": 45000,
        "CAN": 3000,
        "GBR": 1500,
        "OTHER": 500
      },
      "suspicious_locations": 25
    },
    "time_series": [
      {
        "timestamp": "2024-01-01T00:00:00.000Z",
        "total": 1500,
        "successful": 1450,
        "failed": 50
      }
    ],
    "top_failed_users": [
      {
        "user_email": "user@example.com",
        "failure_count": 15,
        "last_failure": "2024-01-15T10:00:00.000Z",
        "account_status": "ACTIVE"
      }
    ],
    "top_failed_ips": [
      {
        "ip": "192.168.1.100",
        "failure_count": 50,
        "unique_users_targeted": 10,
        "geo_country": "USA",
        "blocked": true
      }
    ]
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 7.3 Get Compliance Metrics

```http
GET /metrics/compliance
```

**Required Scope:** `security:metrics:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `framework` | string | SOC2, ISO27001, PCI_DSS, etc. |

**Response:**

```json
{
  "success": true,
  "data": {
    "framework": "SOC2",
    "assessment_period": {
      "start": "2024-01-01",
      "end": "2024-12-31"
    },
    "overall_compliance": {
      "score": 94.5,
      "rating": "COMPLIANT",
      "trend": "STABLE"
    },
    "by_trust_principle": {
      "Security": {
        "total_controls": 45,
        "implemented": 44,
        "verified": 42,
        "with_gaps": 3,
        "compliance_rate": 93.3
      },
      "Availability": {
        "total_controls": 20,
        "implemented": 20,
        "verified": 19,
        "with_gaps": 1,
        "compliance_rate": 95.0
      },
      "Processing Integrity": {
        "total_controls": 15,
        "implemented": 15,
        "verified": 15,
        "with_gaps": 0,
        "compliance_rate": 100.0
      },
      "Confidentiality": {
        "total_controls": 25,
        "implemented": 24,
        "verified": 23,
        "with_gaps": 2,
        "compliance_rate": 92.0
      },
      "Privacy": {
        "total_controls": 30,
        "implemented": 29,
        "verified": 28,
        "with_gaps": 2,
        "compliance_rate": 93.3
      }
    },
    "control_testing": {
      "tests_completed": 135,
      "tests_scheduled": 145,
      "pass_rate": 96.3,
      "tests_overdue": 3
    },
    "evidence_collection": {
      "evidence_collected": 450,
      "evidence_pending_review": 25,
      "evidence_approved": 400,
      "evidence_rejected": 15,
      "coverage_rate": 98.5
    },
    "gaps_and_findings": {
      "total_gaps": 8,
      "critical": 0,
      "high": 2,
      "medium": 4,
      "low": 2,
      "remediation_in_progress": 6,
      "remediation_overdue": 1
    },
    "audit_readiness": {
      "score": 92,
      "rating": "READY",
      "outstanding_items": 12,
      "estimated_completion": "2024-02-15"
    }
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

#### 7.4 Get Data Access Metrics

```http
GET /metrics/data-access
```

**Required Scope:** `security:metrics:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `start_time` | ISO 8601 | Start of period |
| `end_time` | ISO 8601 | End of period |
| `data_classification` | string | Filter by classification |

**Response:**

```json
{
  "success": true,
  "data": {
    "period": {
      "start": "2024-01-01T00:00:00.000Z",
      "end": "2024-01-31T23:59:59.000Z"
    },
    "summary": {
      "total_access_events": 125000,
      "unique_accessors": 450,
      "unique_data_subjects": 15000,
      "anomalous_access": 45
    },
    "by_classification": {
      "PII": {
        "access_count": 45000,
        "unique_accessors": 200,
        "exports": 150,
        "anomalies": 20
      },
      "PHI": {
        "access_count": 5000,
        "unique_accessors": 25,
        "exports": 10,
        "anomalies": 5
      },
      "FINANCIAL": {
        "access_count": 35000,
        "unique_accessors": 150,
        "exports": 80,
        "anomalies": 15
      },
      "CONFIDENTIAL": {
        "access_count": 30000,
        "unique_accessors": 300,
        "exports": 50,
        "anomalies": 5
      }
    },
    "by_access_type": {
      "VIEW": 100000,
      "EXPORT": 290,
      "PRINT": 50,
      "API_READ": 24000,
      "REPORT": 660
    },
    "break_glass_usage": {
      "total_uses": 5,
      "by_user": [
        {
          "user_id": "user-uuid",
          "user_email": "admin@example.com",
          "uses": 3,
          "reasons": ["Emergency investigation", "Audit request", "Legal discovery"]
        }
      ]
    },
    "export_activity": {
      "total_exports": 290,
      "approved": 280,
      "pending_approval": 10,
      "by_format": {
        "CSV": 150,
        "PDF": 100,
        "XLSX": 40
      }
    },
    "anomaly_detection": {
      "total_anomalies": 45,
      "by_type": {
        "UNUSUAL_VOLUME": 20,
        "OFF_HOURS_ACCESS": 15,
        "NEW_DATA_TYPE": 5,
        "GEOGRAPHIC_ANOMALY": 5
      },
      "investigated": 40,
      "confirmed_threats": 2
    },
    "top_accessors": [
      {
        "user_id": "user-uuid",
        "user_email": "analyst@example.com",
        "role": "data_analyst",
        "access_count": 5000,
        "pii_access_count": 2000
      }
    ]
  },
  "metadata": {
    "request_id": "550e8400-e29b-41d4-a716-446655440000",
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

---

## Error Responses

### Standard Error Format

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": [
      {
        "field": "start_time",
        "message": "start_time must be before end_time"
      }
    ],
    "request_id": "550e8400-e29b-41d4-a716-446655440000"
  },
  "metadata": {
    "timestamp": "2024-01-15T12:00:00.000Z"
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `VALIDATION_ERROR` | 400 | Invalid request parameters |
| `UNAUTHORIZED` | 401 | Missing or invalid authentication |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `CONFLICT` | 409 | Resource conflict |
| `RATE_LIMITED` | 429 | Rate limit exceeded |
| `INTERNAL_ERROR` | 500 | Internal server error |
| `SERVICE_UNAVAILABLE` | 503 | Service temporarily unavailable |

---

## Webhooks

### Security Event Webhook

```json
{
  "event_type": "security.event.created",
  "event_id": "webhook-event-uuid",
  "timestamp": "2024-01-15T12:00:00.000Z",
  "data": {
    "event_id": "security-event-uuid",
    "event_type": "BRUTE_FORCE_ATTEMPT",
    "severity": "HIGH",
    "title": "Multiple failed login attempts detected",
    "source_ip": "192.168.1.100"
  },
  "signature": "sha256=abc123..."
}
```

### Compliance Alert Webhook

```json
{
  "event_type": "compliance.control.failed",
  "event_id": "webhook-event-uuid",
  "timestamp": "2024-01-15T12:00:00.000Z",
  "data": {
    "control_id": "control-uuid",
    "control_code": "SEC-001",
    "test_result": "FAIL",
    "gap_description": "MFA not enforced for service accounts"
  },
  "signature": "sha256=def456..."
}
```

---

## API Version

| Attribute | Value |
|-----------|-------|
| Version | 1.0.0 |
| Last Updated | 2024-01-15 |
| Authors | LOS Security Architecture Team |
| Status | Draft |
