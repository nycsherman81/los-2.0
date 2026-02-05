# Module 07: Compliance Engine - API Contract Specification

## Document Control

| Field | Value |
|-------|-------|
| Module ID | LOS-MOD-07 |
| Module Name | Compliance Engine |
| Version | 1.0.0 |
| Last Updated | 2025-01-15 |
| Status | Draft |
| Author | Senior Architect |

---

## 1. Overview

This document defines the REST API contract for the Compliance Engine module. The APIs provide comprehensive compliance checking, violation management, TRID timing, fee tolerance tracking, HMDA reporting, QM/ATR calculations, and fair lending analysis capabilities.

### 1.1 Base URL

```
Production: https://api.los.company.com/v1/compliance
Staging: https://api-staging.los.company.com/v1/compliance
Development: https://api-dev.los.company.com/v1/compliance
```

### 1.2 Authentication

All endpoints require OAuth 2.0 Bearer token authentication.

```http
Authorization: Bearer <access_token>
```

### 1.3 Common Headers

```http
Content-Type: application/json
Accept: application/json
X-Request-ID: <uuid>
X-Correlation-ID: <uuid>
X-Client-Version: <version>
```

### 1.4 Rate Limits

| Endpoint Category | Rate Limit | Burst Limit |
|------------------|------------|-------------|
| Compliance Checks | 100/minute | 20 |
| Violation Management | 200/minute | 50 |
| HMDA Operations | 50/minute | 10 |
| Reporting | 30/minute | 5 |

---

## 2. Compliance Check APIs

### 2.1 Run Full Compliance Check

Execute comprehensive compliance check on a loan.

**Endpoint:** `POST /checks`

**Request:**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "check_type": "FULL_COMPLIANCE",
  "check_trigger": "MANUAL",
  "check_milestone": "PRE_CLOSING",
  "options": {
    "include_regulations": ["TRID", "RESPA", "ECOA", "HMDA", "QM_ATR", "FAIR_LENDING", "STATE"],
    "exclude_rules": [],
    "run_async": false,
    "notify_on_violation": true,
    "severity_threshold": "LOW",
    "include_advisory": true
  },
  "loan_snapshot_override": null
}
```

**Response (200 OK):**
```json
{
  "check_id": "660e8400-e29b-41d4-a716-446655440001",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "loan_number": "LN-2025-001234",
  "check_type": "FULL_COMPLIANCE",
  "check_trigger": "MANUAL",
  "check_milestone": "PRE_CLOSING",
  "check_started_at": "2025-01-15T10:30:00Z",
  "check_completed_at": "2025-01-15T10:30:05Z",
  "execution_duration_ms": 5234,
  "rules_checked_count": 247,
  "overall_status": "WARNING",
  "summary": {
    "critical_violations": 0,
    "high_violations": 1,
    "medium_violations": 2,
    "low_violations": 3,
    "warnings": 5,
    "total_violations": 6,
    "passed_rules": 241
  },
  "violations": [
    {
      "violation_id": "770e8400-e29b-41d4-a716-446655440002",
      "rule_id": "880e8400-e29b-41d4-a716-446655440003",
      "rule_code": "TRID-FEE-001",
      "rule_name": "Zero Tolerance Fee Increase",
      "violation_code": "FEE_TOLERANCE_EXCEEDED",
      "violation_description": "Origination fee increased from $1,500 to $1,600 (6.67% increase) exceeding 0% tolerance",
      "regulation_type": "TRID",
      "severity_level": "HIGH",
      "violation_type": "HARD_STOP",
      "expected_value": "$1,500.00",
      "actual_value": "$1,600.00",
      "variance_amount": 100.00,
      "variance_percentage": 6.67,
      "regulatory_citation": "12 CFR 1026.19(e)(3)(i)",
      "remediation_guidance": "Apply lender credit or reduce fee to cure tolerance violation",
      "requires_override": true,
      "override_level_required": "COMPLIANCE_OFFICER",
      "detected_at": "2025-01-15T10:30:03Z",
      "status": "OPEN"
    }
  ],
  "trid_status": {
    "le_compliant": true,
    "cd_compliant": true,
    "fee_tolerance_compliant": false,
    "waiting_period_compliant": true
  },
  "qm_status": {
    "is_qualified_mortgage": true,
    "qm_type": "GENERAL_QM",
    "safe_harbor": true,
    "points_and_fees_compliant": true,
    "dti_compliant": true
  },
  "state_status": {
    "state_code": "CA",
    "is_state_high_cost": false,
    "state_requirements_met": true
  },
  "fair_lending_status": {
    "risk_level": "LOW",
    "flags": []
  },
  "loan_snapshot": {
    "loan_amount": 350000.00,
    "interest_rate": 6.75,
    "loan_type": "CONVENTIONAL",
    "property_state": "CA",
    "dti_ratio": 38.5,
    "ltv_ratio": 80.0
  },
  "created_at": "2025-01-15T10:30:00Z",
  "created_by": "user-12345"
}
```

**Response (202 Accepted - Async):**
```json
{
  "check_id": "660e8400-e29b-41d4-a716-446655440001",
  "status": "IN_PROGRESS",
  "estimated_completion_seconds": 30,
  "status_url": "/v1/compliance/checks/660e8400-e29b-41d4-a716-446655440001/status",
  "webhook_configured": true
}
```

**Error Responses:**

```json
// 400 Bad Request - Invalid loan or check type
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Invalid check type specified",
    "details": {
      "field": "check_type",
      "provided": "INVALID_TYPE",
      "allowed": ["FULL_COMPLIANCE", "TRID_TIMING", "FEE_TOLERANCE", "QM_ATR", "STATE_SPECIFIC", "FAIR_LENDING", "HMDA_VALIDATION", "PRE_CLOSING", "POST_CLOSING", "SINGLE_RULE"]
    }
  }
}

// 404 Not Found - Loan not found
{
  "error": {
    "code": "LOAN_NOT_FOUND",
    "message": "Loan with ID 550e8400-e29b-41d4-a716-446655440000 not found"
  }
}
```

---

### 2.2 Run Specific Rule Check

Execute a single compliance rule against a loan.

**Endpoint:** `POST /checks/rule`

**Request:**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "rule_id": "880e8400-e29b-41d4-a716-446655440003",
  "check_trigger": "MANUAL",
  "include_context": true
}
```

**Alternative - By Rule Code:**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "rule_code": "QM-PF-001",
  "check_trigger": "API",
  "include_context": true
}
```

**Response (200 OK):**
```json
{
  "check_id": "660e8400-e29b-41d4-a716-446655440010",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "rule": {
    "rule_id": "880e8400-e29b-41d4-a716-446655440003",
    "rule_code": "QM-PF-001",
    "rule_name": "QM Points and Fees Limit",
    "regulation_type": "QM_ATR",
    "severity_level": "CRITICAL"
  },
  "result": {
    "passed": true,
    "expected_value": "3.0%",
    "actual_value": "2.85%",
    "threshold_used": "3.0%",
    "variance": -0.15,
    "message": "Points and fees (2.85%) are within the QM limit (3.0%)"
  },
  "context": {
    "loan_amount": 350000.00,
    "total_points_and_fees": 9975.00,
    "percentage": 2.85,
    "threshold_tier": "OVER_130787",
    "included_fees": [
      {"description": "Origination Fee", "amount": 3500.00},
      {"description": "Broker Compensation", "amount": 5250.00},
      {"description": "Discount Points", "amount": 1225.00}
    ],
    "excluded_fees": [
      {"description": "Appraisal Fee", "amount": 650.00, "reason": "Bona fide third-party charge"},
      {"description": "Title Insurance", "amount": 1200.00, "reason": "Bona fide third-party charge"}
    ]
  },
  "executed_at": "2025-01-15T10:35:00Z"
}
```

---

### 2.3 Get Compliance Check Status

Retrieve status and results of a compliance check.

**Endpoint:** `GET /checks/{check_id}`

**Response (200 OK):**
```json
{
  "check_id": "660e8400-e29b-41d4-a716-446655440001",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "loan_number": "LN-2025-001234",
  "check_type": "FULL_COMPLIANCE",
  "overall_status": "WARNING",
  "check_started_at": "2025-01-15T10:30:00Z",
  "check_completed_at": "2025-01-15T10:30:05Z",
  "summary": {
    "critical_violations": 0,
    "high_violations": 1,
    "medium_violations": 2,
    "low_violations": 3,
    "total_violations": 6,
    "rules_checked": 247,
    "rules_passed": 241
  },
  "has_unresolved_violations": true,
  "all_violations_overridden": false
}
```

---

### 2.4 Get Compliance Status for Loan

Get current overall compliance status for a loan.

**Endpoint:** `GET /loans/{loan_id}/status`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| include_violations | boolean | No | Include violation details (default: true) |
| include_history | boolean | No | Include check history (default: false) |
| regulation_filter | string | No | Filter by regulation type |

**Response (200 OK):**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "loan_number": "LN-2025-001234",
  "overall_compliance_status": "WARNING",
  "last_check": {
    "check_id": "660e8400-e29b-41d4-a716-446655440001",
    "check_type": "FULL_COMPLIANCE",
    "executed_at": "2025-01-15T10:30:00Z",
    "overall_status": "WARNING"
  },
  "active_violations": {
    "total": 3,
    "critical": 0,
    "high": 1,
    "medium": 1,
    "low": 1,
    "violations": [
      {
        "violation_id": "770e8400-e29b-41d4-a716-446655440002",
        "rule_code": "TRID-FEE-001",
        "severity_level": "HIGH",
        "status": "OPEN",
        "detected_at": "2025-01-15T10:30:03Z"
      }
    ]
  },
  "pending_overrides": 1,
  "compliance_by_regulation": {
    "TRID": {
      "status": "WARNING",
      "violations": 1,
      "last_checked": "2025-01-15T10:30:00Z"
    },
    "QM_ATR": {
      "status": "PASSED",
      "violations": 0,
      "last_checked": "2025-01-15T10:30:00Z"
    },
    "HMDA": {
      "status": "PASSED",
      "violations": 0,
      "last_checked": "2025-01-15T10:30:00Z"
    },
    "STATE": {
      "status": "PASSED",
      "violations": 0,
      "state_code": "CA",
      "last_checked": "2025-01-15T10:30:00Z"
    },
    "FAIR_LENDING": {
      "status": "PASSED",
      "risk_level": "LOW",
      "last_checked": "2025-01-15T10:30:00Z"
    }
  },
  "loan_eligible_to_close": false,
  "blocking_issues": [
    {
      "issue_type": "UNRESOLVED_VIOLATION",
      "violation_id": "770e8400-e29b-41d4-a716-446655440002",
      "description": "High severity fee tolerance violation requires override"
    }
  ]
}
```

---

### 2.5 List Compliance Checks

List compliance checks with filtering.

**Endpoint:** `GET /checks`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| loan_id | uuid | No | Filter by loan |
| check_type | string | No | Filter by check type |
| status | string | No | Filter by status |
| from_date | date | No | Filter by start date |
| to_date | date | No | Filter by end date |
| has_violations | boolean | No | Filter checks with violations |
| page | integer | No | Page number (default: 1) |
| page_size | integer | No | Items per page (default: 25, max: 100) |

**Response (200 OK):**
```json
{
  "data": [
    {
      "check_id": "660e8400-e29b-41d4-a716-446655440001",
      "loan_id": "550e8400-e29b-41d4-a716-446655440000",
      "loan_number": "LN-2025-001234",
      "check_type": "FULL_COMPLIANCE",
      "check_trigger": "MANUAL",
      "overall_status": "WARNING",
      "violations_count": 6,
      "check_started_at": "2025-01-15T10:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 25,
    "total_items": 156,
    "total_pages": 7
  }
}
```

---

## 3. Violation Management APIs

### 3.1 Get Violation Details

**Endpoint:** `GET /violations/{violation_id}`

**Response (200 OK):**
```json
{
  "violation_id": "770e8400-e29b-41d4-a716-446655440002",
  "check_id": "660e8400-e29b-41d4-a716-446655440001",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "loan_number": "LN-2025-001234",
  "rule": {
    "rule_id": "880e8400-e29b-41d4-a716-446655440003",
    "rule_code": "TRID-FEE-001",
    "rule_name": "Zero Tolerance Fee Increase",
    "regulation_type": "TRID",
    "regulatory_citation": "12 CFR 1026.19(e)(3)(i)"
  },
  "violation_code": "FEE_TOLERANCE_EXCEEDED",
  "violation_description": "Origination fee increased from $1,500 to $1,600 (6.67% increase) exceeding 0% tolerance",
  "severity_level": "HIGH",
  "violation_type": "HARD_STOP",
  "values": {
    "expected": "$1,500.00",
    "actual": "$1,600.00",
    "variance_amount": 100.00,
    "variance_percentage": 6.67,
    "threshold": "0%"
  },
  "context": {
    "field_name": "origination_fee",
    "initial_le_date": "2025-01-05",
    "initial_le_amount": 1500.00,
    "current_cd_date": "2025-01-15",
    "current_cd_amount": 1600.00,
    "changed_circumstances": [],
    "tolerance_category": "ZERO"
  },
  "status": "OPEN",
  "requires_override": true,
  "override_level_required": "COMPLIANCE_OFFICER",
  "remediation_options": [
    {
      "option": "LENDER_CREDIT",
      "description": "Apply $100 lender credit to cure tolerance violation",
      "auto_remediation_available": true
    },
    {
      "option": "FEE_REDUCTION",
      "description": "Reduce origination fee back to $1,500",
      "auto_remediation_available": false
    },
    {
      "option": "OVERRIDE",
      "description": "Request override with valid changed circumstance documentation",
      "auto_remediation_available": false
    }
  ],
  "risk_assessment": {
    "potential_penalty": 5000.00,
    "consumer_harm_indicator": true,
    "pattern_violation": false,
    "risk_score": 75
  },
  "detected_at": "2025-01-15T10:30:03Z",
  "created_by": "system",
  "updated_at": "2025-01-15T10:30:03Z"
}
```

---

### 3.2 List Violations

**Endpoint:** `GET /violations`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| loan_id | uuid | No | Filter by loan |
| check_id | uuid | No | Filter by check |
| status | string | No | Filter by status |
| severity | string | No | Filter by severity |
| regulation_type | string | No | Filter by regulation |
| from_date | date | No | Filter by detection date |
| requires_override | boolean | No | Filter pending overrides |
| page | integer | No | Page number |
| page_size | integer | No | Items per page |

**Response (200 OK):**
```json
{
  "data": [
    {
      "violation_id": "770e8400-e29b-41d4-a716-446655440002",
      "loan_id": "550e8400-e29b-41d4-a716-446655440000",
      "loan_number": "LN-2025-001234",
      "rule_code": "TRID-FEE-001",
      "violation_description": "Origination fee increased...",
      "severity_level": "HIGH",
      "status": "OPEN",
      "detected_at": "2025-01-15T10:30:03Z"
    }
  ],
  "summary": {
    "total_violations": 156,
    "by_severity": {
      "CRITICAL": 2,
      "HIGH": 15,
      "MEDIUM": 45,
      "LOW": 94
    },
    "by_status": {
      "OPEN": 50,
      "UNDER_REVIEW": 20,
      "OVERRIDE_REQUESTED": 15,
      "OVERRIDDEN": 40,
      "REMEDIATED": 31
    }
  },
  "pagination": {
    "page": 1,
    "page_size": 25,
    "total_items": 156,
    "total_pages": 7
  }
}
```

---

### 3.3 Update Violation Status

**Endpoint:** `PATCH /violations/{violation_id}/status`

**Request:**
```json
{
  "status": "UNDER_REVIEW",
  "notes": "Reviewing supporting documentation for potential override",
  "assigned_to": "user-67890"
}
```

**Response (200 OK):**
```json
{
  "violation_id": "770e8400-e29b-41d4-a716-446655440002",
  "previous_status": "OPEN",
  "new_status": "UNDER_REVIEW",
  "updated_at": "2025-01-15T11:00:00Z",
  "updated_by": "user-12345"
}
```

---

### 3.4 Apply Auto-Remediation

**Endpoint:** `POST /violations/{violation_id}/remediate`

**Request:**
```json
{
  "remediation_type": "LENDER_CREDIT",
  "remediation_amount": 100.00,
  "apply_to_disclosure": true,
  "notes": "Applying lender credit to cure fee tolerance violation"
}
```

**Response (200 OK):**
```json
{
  "violation_id": "770e8400-e29b-41d4-a716-446655440002",
  "remediation_applied": true,
  "remediation_type": "LENDER_CREDIT",
  "remediation_amount": 100.00,
  "new_violation_status": "REMEDIATED",
  "disclosure_updated": true,
  "disclosure_id": "990e8400-e29b-41d4-a716-446655440004",
  "remediated_at": "2025-01-15T11:15:00Z",
  "remediated_by": "user-12345"
}
```

---

## 4. Override Management APIs

### 4.1 Request Override

**Endpoint:** `POST /overrides`

**Request:**
```json
{
  "violation_id": "770e8400-e29b-41d4-a716-446655440002",
  "override_type": "CHANGED_CIRCUMSTANCE",
  "justification": "Borrower requested addition of solar panel financing after initial LE, which increased loan amount and associated fees. Documentation attached.",
  "supporting_documentation": [
    {
      "document_id": "doc-123",
      "document_type": "BORROWER_REQUEST",
      "description": "Email from borrower requesting solar financing"
    },
    {
      "document_id": "doc-124",
      "document_type": "CHANGED_CIRCUMSTANCE_FORM",
      "description": "Completed CC form"
    }
  ],
  "risk_acceptance_statement": "Fee increase is directly tied to documented borrower-requested change. No consumer harm."
}
```

**Response (201 Created):**
```json
{
  "override_id": "aa0e8400-e29b-41d4-a716-446655440005",
  "violation_id": "770e8400-e29b-41d4-a716-446655440002",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "override_type": "CHANGED_CIRCUMSTANCE",
  "approval_status": "PENDING",
  "required_approval_level": "COMPLIANCE_OFFICER",
  "current_approval_level": "COMPLIANCE_ANALYST",
  "approval_chain": [
    {
      "level": 1,
      "role": "COMPLIANCE_ANALYST",
      "approver_id": null,
      "decision": null,
      "status": "PENDING"
    },
    {
      "level": 2,
      "role": "COMPLIANCE_OFFICER",
      "approver_id": null,
      "decision": null,
      "status": "PENDING"
    }
  ],
  "requested_at": "2025-01-15T11:30:00Z",
  "requested_by": "user-12345"
}
```

---

### 4.2 Approve/Deny Override

**Endpoint:** `POST /overrides/{override_id}/decision`

**Request (Approve):**
```json
{
  "decision": "APPROVED",
  "comments": "Documentation supports changed circumstance. Borrower request clearly dated before revised LE.",
  "conditions": [
    "Ensure borrower acknowledgment is documented",
    "Must close within 7 days of this approval"
  ],
  "expiration_date": "2025-01-30"
}
```

**Request (Deny):**
```json
{
  "decision": "DENIED",
  "comments": "Changed circumstance documentation does not clearly support the fee increase. Borrower request was verbal only.",
  "denial_reason": "INSUFFICIENT_DOCUMENTATION"
}
```

**Response (200 OK):**
```json
{
  "override_id": "aa0e8400-e29b-41d4-a716-446655440005",
  "decision": "APPROVED",
  "decision_level": 2,
  "decision_role": "COMPLIANCE_OFFICER",
  "approval_status": "APPROVED",
  "final_decision": true,
  "conditions": [
    "Ensure borrower acknowledgment is documented",
    "Must close within 7 days of this approval"
  ],
  "expiration_date": "2025-01-30",
  "violation_status_updated": true,
  "new_violation_status": "OVERRIDDEN",
  "decided_at": "2025-01-15T14:00:00Z",
  "decided_by": "user-compliance-officer"
}
```

---

### 4.3 Get Override Details

**Endpoint:** `GET /overrides/{override_id}`

**Response (200 OK):**
```json
{
  "override_id": "aa0e8400-e29b-41d4-a716-446655440005",
  "violation_id": "770e8400-e29b-41d4-a716-446655440002",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "loan_number": "LN-2025-001234",
  "rule": {
    "rule_code": "TRID-FEE-001",
    "rule_name": "Zero Tolerance Fee Increase"
  },
  "override_type": "CHANGED_CIRCUMSTANCE",
  "request": {
    "justification": "Borrower requested addition of solar panel financing...",
    "supporting_documentation": [...],
    "risk_acceptance_statement": "...",
    "requested_at": "2025-01-15T11:30:00Z",
    "requested_by": {
      "user_id": "user-12345",
      "name": "John Processor",
      "role": "PROCESSOR"
    }
  },
  "approval_status": "APPROVED",
  "approval_chain": [
    {
      "level": 1,
      "role": "COMPLIANCE_ANALYST",
      "approver": {
        "user_id": "user-analyst",
        "name": "Jane Analyst"
      },
      "decision": "APPROVED",
      "decision_date": "2025-01-15T12:00:00Z",
      "comments": "Documentation verified"
    },
    {
      "level": 2,
      "role": "COMPLIANCE_OFFICER",
      "approver": {
        "user_id": "user-compliance-officer",
        "name": "Bob Officer"
      },
      "decision": "APPROVED",
      "decision_date": "2025-01-15T14:00:00Z",
      "comments": "Approved with conditions"
    }
  ],
  "conditions": [...],
  "conditions_met": false,
  "expiration_date": "2025-01-30",
  "is_expired": false
}
```

---

### 4.4 List Overrides

**Endpoint:** `GET /overrides`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| loan_id | uuid | No | Filter by loan |
| status | string | No | Filter by approval status |
| override_type | string | No | Filter by type |
| pending_my_approval | boolean | No | Get items pending current user's approval |
| page | integer | No | Page number |
| page_size | integer | No | Items per page |

**Response (200 OK):**
```json
{
  "data": [...],
  "summary": {
    "total": 45,
    "pending": 12,
    "approved": 28,
    "denied": 5
  },
  "pagination": {...}
}
```

---

## 5. TRID Timeline APIs

### 5.1 Get TRID Timeline

**Endpoint:** `GET /loans/{loan_id}/trid/timeline`

**Response (200 OK):**
```json
{
  "timeline_id": "bb0e8400-e29b-41d4-a716-446655440006",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "loan_number": "LN-2025-001234",
  "timeline_status": "IN_PROGRESS",
  "application": {
    "application_date": "2025-01-05",
    "application_receipt_timestamp": "2025-01-05T14:30:00Z",
    "application_complete": true,
    "application_complete_date": "2025-01-05"
  },
  "loan_estimate": {
    "required_by_date": "2025-01-08",
    "initial_le": {
      "issued_date": "2025-01-06",
      "issued_timestamp": "2025-01-06T10:00:00Z",
      "delivery_method": "EMAIL",
      "delivery_date": "2025-01-06",
      "presumed_receipt_date": "2025-01-06",
      "compliant": true,
      "document_id": "doc-le-001"
    },
    "revisions": [
      {
        "version": 2,
        "issued_date": "2025-01-10",
        "reason": "RATE_LOCK",
        "changed_circumstance_id": "cc-001",
        "document_id": "doc-le-002"
      }
    ],
    "current_version": 2,
    "compliant": true
  },
  "intent_to_proceed": {
    "received": true,
    "date": "2025-01-07",
    "timestamp": "2025-01-07T09:15:00Z",
    "method": "ELECTRONIC",
    "documented": true
  },
  "rate_lock": {
    "locked": true,
    "lock_date": "2025-01-10",
    "expiration_date": "2025-02-10",
    "extended": false
  },
  "closing_disclosure": {
    "scheduled_closing_date": "2025-01-25",
    "required_by_date": "2025-01-22",
    "initial_cd": {
      "issued_date": "2025-01-20",
      "issued_timestamp": "2025-01-20T11:00:00Z",
      "delivery_method": "EMAIL",
      "delivery_date": "2025-01-20",
      "presumed_receipt_date": "2025-01-20",
      "earliest_closing_date": "2025-01-23",
      "compliant": true,
      "document_id": "doc-cd-001"
    },
    "revisions": [],
    "current_version": 1,
    "waiting_period_waived": false,
    "compliant": true
  },
  "closing": {
    "scheduled_date": "2025-01-25",
    "earliest_allowed_date": "2025-01-23",
    "can_close_on_schedule": true
  },
  "rescission": {
    "applies": false,
    "is_refinance": false
  },
  "compliance_summary": {
    "total_violations": 0,
    "critical_violations": 0,
    "all_requirements_met": true
  },
  "business_day_config": {
    "federal_holidays_observed": ["2025-01-20"],
    "saturday_is_business_day": false
  },
  "updated_at": "2025-01-20T11:00:00Z"
}
```

---

### 5.2 Calculate TRID Deadlines

**Endpoint:** `POST /trid/calculate-deadlines`

**Request:**
```json
{
  "application_date": "2025-01-15",
  "scheduled_closing_date": "2025-02-15",
  "delivery_method": "EMAIL",
  "is_refinance": true,
  "state_code": "CA",
  "custom_holidays": []
}
```

**Response (200 OK):**
```json
{
  "loan_estimate": {
    "required_by_date": "2025-01-21",
    "business_days_from_application": 3,
    "deadline_calculation": {
      "start_date": "2025-01-15",
      "business_days": ["2025-01-16", "2025-01-17", "2025-01-21"],
      "weekends_skipped": ["2025-01-18", "2025-01-19"],
      "holidays_skipped": ["2025-01-20"]
    }
  },
  "closing_disclosure": {
    "required_by_date": "2025-02-11",
    "business_days_before_closing": 3,
    "presumed_receipt_rules": {
      "email": "Same day",
      "mail": "3 business days after mailing"
    },
    "earliest_closing_date_if_issued_today": "2025-01-21"
  },
  "rescission": {
    "applies": true,
    "period_length_days": 3,
    "period_end_date": "2025-02-19",
    "funds_disbursement_date": "2025-02-19"
  },
  "key_milestones": [
    {
      "milestone": "LE_DEADLINE",
      "date": "2025-01-21",
      "days_from_now": 6
    },
    {
      "milestone": "CD_DEADLINE",
      "date": "2025-02-11",
      "days_from_now": 27
    },
    {
      "milestone": "EARLIEST_CLOSING",
      "date": "2025-02-14",
      "days_from_now": 30
    },
    {
      "milestone": "SCHEDULED_CLOSING",
      "date": "2025-02-15",
      "days_from_now": 31
    },
    {
      "milestone": "RESCISSION_ENDS",
      "date": "2025-02-19",
      "days_from_now": 35
    }
  ]
}
```

---

### 5.3 Record Intent to Proceed

**Endpoint:** `POST /loans/{loan_id}/trid/intent-to-proceed`

**Request:**
```json
{
  "received_date": "2025-01-07",
  "received_timestamp": "2025-01-07T09:15:00Z",
  "method": "ELECTRONIC",
  "documentation": {
    "document_id": "doc-itp-001",
    "document_type": "E_CONSENT_ACKNOWLEDGMENT"
  },
  "notes": "Borrower provided electronic acknowledgment via portal"
}
```

**Response (200 OK):**
```json
{
  "timeline_id": "bb0e8400-e29b-41d4-a716-446655440006",
  "intent_to_proceed_recorded": true,
  "received_date": "2025-01-07",
  "method": "ELECTRONIC",
  "documentation_attached": true,
  "fees_collection_allowed": true,
  "updated_at": "2025-01-07T09:15:00Z"
}
```

---

### 5.4 Record Changed Circumstance

**Endpoint:** `POST /loans/{loan_id}/trid/changed-circumstances`

**Request:**
```json
{
  "type": "BORROWER_REQUESTED",
  "date": "2025-01-12",
  "description": "Borrower requested to add solar panel financing to the loan",
  "affected_fees": [
    {
      "fee_code": "ORIG001",
      "original_amount": 1500.00,
      "new_amount": 1600.00,
      "reason": "Loan amount increased"
    }
  ],
  "triggers_revised_le": true,
  "documentation": [
    {
      "document_id": "doc-cc-001",
      "document_type": "BORROWER_REQUEST"
    }
  ]
}
```

**Response (201 Created):**
```json
{
  "changed_circumstance_id": "cc-002",
  "type": "BORROWER_REQUESTED",
  "date": "2025-01-12",
  "revised_le_required": true,
  "revised_le_deadline": "2025-01-16",
  "tolerance_baseline_reset": true,
  "fees_affected": [...],
  "created_at": "2025-01-12T10:00:00Z"
}
```

---

## 6. Fee Tolerance APIs

### 6.1 Check Fee Tolerance

**Endpoint:** `GET /loans/{loan_id}/fee-tolerance`

**Response (200 OK):**
```json
{
  "tracking_id": "cc0e8400-e29b-41d4-a716-446655440007",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "loan_number": "LN-2025-001234",
  "comparison": {
    "initial_le_date": "2025-01-06",
    "initial_le_id": "doc-le-001",
    "comparison_cd_date": "2025-01-20",
    "comparison_cd_id": "doc-cd-001"
  },
  "overall_compliant": false,
  "cure_required": true,
  "cure_amount": 100.00,
  "tolerance_categories": {
    "zero_tolerance": {
      "description": "Fees that cannot increase (0% tolerance)",
      "le_total": 5500.00,
      "cd_total": 5600.00,
      "variance": 100.00,
      "compliant": false,
      "items": [
        {
          "fee_code": "ORIG001",
          "description": "Origination Fee",
          "le_amount": 1500.00,
          "cd_amount": 1600.00,
          "variance": 100.00,
          "compliant": false,
          "category": "A - Origination Charges"
        },
        {
          "fee_code": "DISC001",
          "description": "Discount Points",
          "le_amount": 1000.00,
          "cd_amount": 1000.00,
          "variance": 0.00,
          "compliant": true,
          "category": "A - Origination Charges"
        },
        {
          "fee_code": "APPR001",
          "description": "Appraisal Fee (lender selected)",
          "le_amount": 650.00,
          "cd_amount": 650.00,
          "variance": 0.00,
          "compliant": true,
          "category": "B - Services Borrower Cannot Shop"
        }
      ]
    },
    "ten_percent_tolerance": {
      "description": "Fees that cannot increase more than 10% in aggregate",
      "le_total": 2500.00,
      "cd_total": 2650.00,
      "variance": 150.00,
      "variance_percentage": 6.0,
      "threshold_percentage": 10.0,
      "compliant": true,
      "items": [
        {
          "fee_code": "REC001",
          "description": "Recording Fees",
          "le_amount": 250.00,
          "cd_amount": 275.00,
          "variance": 25.00,
          "category": "E - Recording"
        },
        {
          "fee_code": "TRANS001",
          "description": "Transfer Tax",
          "le_amount": 2250.00,
          "cd_amount": 2375.00,
          "variance": 125.00,
          "category": "E - Transfer Taxes"
        }
      ]
    },
    "unlimited_tolerance": {
      "description": "Fees with no tolerance limits",
      "le_total": 4500.00,
      "cd_total": 4800.00,
      "variance": 300.00,
      "note": "These fees can change without tolerance limits",
      "items": [
        {
          "fee_code": "INS001",
          "description": "Homeowners Insurance",
          "le_amount": 1500.00,
          "cd_amount": 1650.00,
          "variance": 150.00,
          "category": "F - Prepaids"
        },
        {
          "fee_code": "TITLE001",
          "description": "Title Services (borrower selected)",
          "le_amount": 3000.00,
          "cd_amount": 3150.00,
          "variance": 150.00,
          "category": "C - Services Borrower Can Shop"
        }
      ]
    }
  },
  "changed_circumstances_applied": [
    {
      "id": "cc-001",
      "type": "RATE_LOCK",
      "date": "2025-01-10",
      "baseline_reset": false
    }
  ],
  "cure_options": [
    {
      "method": "LENDER_CREDIT",
      "amount": 100.00,
      "description": "Apply $100 lender credit on Closing Disclosure"
    },
    {
      "method": "FEE_REDUCTION",
      "amount": 100.00,
      "description": "Reduce origination fee to $1,500"
    }
  ],
  "calculated_at": "2025-01-20T11:30:00Z"
}
```

---

### 6.2 Apply Tolerance Cure

**Endpoint:** `POST /loans/{loan_id}/fee-tolerance/cure`

**Request:**
```json
{
  "cure_method": "LENDER_CREDIT",
  "cure_amount": 100.00,
  "apply_to_cd": true,
  "notes": "Applying cure for zero tolerance violation on origination fee"
}
```

**Response (200 OK):**
```json
{
  "tracking_id": "cc0e8400-e29b-41d4-a716-446655440007",
  "cure_applied": true,
  "cure_method": "LENDER_CREDIT",
  "cure_amount": 100.00,
  "new_compliance_status": true,
  "cd_updated": true,
  "new_cd_version": 2,
  "lender_credit_line_added": {
    "description": "Lender Credit - Tolerance Cure",
    "amount": -100.00,
    "cd_section": "J"
  },
  "applied_at": "2025-01-20T12:00:00Z",
  "applied_by": "user-12345"
}
```

---

### 6.3 Compare LE to CD

**Endpoint:** `POST /loans/{loan_id}/fee-tolerance/compare`

**Request:**
```json
{
  "le_disclosure_id": "doc-le-001",
  "cd_disclosure_id": "doc-cd-001",
  "include_changed_circumstances": true
}
```

**Response (200 OK):**
```json
{
  "comparison_id": "cmp-001",
  "le_disclosure": {
    "disclosure_id": "doc-le-001",
    "version": 1,
    "issued_date": "2025-01-06"
  },
  "cd_disclosure": {
    "disclosure_id": "doc-cd-001",
    "version": 1,
    "issued_date": "2025-01-20"
  },
  "fee_comparison": [...],
  "overall_compliant": false,
  "tolerance_cure_required": true,
  "cure_amount": 100.00,
  "changed_circumstances_considered": [...],
  "compared_at": "2025-01-20T11:30:00Z"
}
```

---

## 7. HMDA APIs

### 7.1 Get HMDA Data

**Endpoint:** `GET /loans/{loan_id}/hmda`

**Response (200 OK):**
```json
{
  "hmda_id": "dd0e8400-e29b-41d4-a716-446655440008",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "loan_number": "LN-2025-001234",
  "hmda_reportable": true,
  "uli": "10BXXX1234567890123456789012345678901234XX",
  "lei": "10BXXX1234567890123",
  "reporting_status": {
    "status": "PENDING",
    "validation_status": "VALID",
    "submission_id": null,
    "last_validated": "2025-01-20T10:00:00Z"
  },
  "loan_data": {
    "action_taken": 1,
    "action_taken_description": "Loan Originated",
    "action_taken_date": "2025-01-25",
    "loan_type": 1,
    "loan_type_description": "Conventional",
    "loan_purpose": 1,
    "loan_purpose_description": "Home Purchase",
    "preapproval": 2,
    "loan_amount": 350000,
    "interest_rate": 6.75,
    "rate_spread": 1.5,
    "hoepa_status": 2,
    "lien_status": 1,
    "loan_term": 360
  },
  "property_data": {
    "property_type": 1,
    "total_units": 1,
    "state_code": "CA",
    "county_code": "037",
    "census_tract": "06037123456"
  },
  "applicant_demographics": {
    "applicant": {
      "ethnicity": [1],
      "race": [5],
      "sex": 1,
      "age": 35,
      "credit_score": 720,
      "credit_score_type": 1
    },
    "co_applicant": {
      "ethnicity": [1],
      "race": [5],
      "sex": 2,
      "age": 33,
      "credit_score": 710,
      "credit_score_type": 1
    }
  },
  "income": 150,
  "debt_to_income_ratio": "38",
  "combined_ltv": 80.0,
  "automated_underwriting": {
    "aus_systems": [1],
    "aus_results": [1]
  },
  "pricing": {
    "total_loan_costs": 8500.00,
    "total_points_and_fees": 5500.00,
    "origination_charges": 3500.00,
    "discount_points": 1000.00,
    "lender_credits": 500.00
  },
  "validation_results": {
    "status": "VALID",
    "syntax_errors": [],
    "validity_errors": [],
    "quality_warnings": [
      {
        "edit_id": "Q645",
        "description": "Rate spread is unusually high",
        "field": "rate_spread",
        "value": "1.5"
      }
    ]
  },
  "updated_at": "2025-01-25T15:00:00Z"
}
```

---

### 7.2 Validate HMDA Data

**Endpoint:** `POST /loans/{loan_id}/hmda/validate`

**Request:**
```json
{
  "validation_type": "FULL",
  "include_quality_edits": true
}
```

**Response (200 OK):**
```json
{
  "hmda_id": "dd0e8400-e29b-41d4-a716-446655440008",
  "validation_status": "VALID",
  "validation_timestamp": "2025-01-25T15:30:00Z",
  "results": {
    "syntax_valid": true,
    "syntax_errors": [],
    "validity_valid": true,
    "validity_errors": [],
    "quality_edits": [
      {
        "edit_id": "Q645",
        "edit_type": "QUALITY",
        "description": "Rate spread is higher than expected for this loan type",
        "field": "rate_spread",
        "actual_value": "1.5",
        "expected_range": "0.5-1.2",
        "action_required": "VERIFY",
        "justification_required": true
      }
    ],
    "macro_edits": []
  },
  "ready_for_submission": true,
  "requires_justification": true
}
```

---

### 7.3 Generate HMDA LAR

**Endpoint:** `POST /hmda/lar/generate`

**Request:**
```json
{
  "reporting_year": 2025,
  "reporting_quarter": null,
  "lei": "10BXXX1234567890123",
  "filters": {
    "action_taken_from_date": "2025-01-01",
    "action_taken_to_date": "2025-12-31",
    "action_taken": [1, 2, 3, 4, 5, 6],
    "exclude_previously_submitted": true
  },
  "format": "PIPE_DELIMITED",
  "include_transmittal_sheet": true
}
```

**Response (200 OK):**
```json
{
  "lar_generation_id": "lar-001",
  "lei": "10BXXX1234567890123",
  "reporting_year": 2025,
  "reporting_quarter": null,
  "generation_status": "COMPLETED",
  "file_info": {
    "file_name": "HMDA_LAR_10BXXX1234567890123_2025.txt",
    "file_size_bytes": 1548672,
    "record_count": 1247,
    "file_hash": "sha256:abc123...",
    "download_url": "/v1/compliance/hmda/lar/lar-001/download",
    "download_expires_at": "2025-01-26T15:00:00Z"
  },
  "summary": {
    "total_records": 1247,
    "by_action_taken": {
      "1_originated": 987,
      "2_approved_not_accepted": 45,
      "3_denied": 156,
      "4_withdrawn": 42,
      "5_incomplete": 17
    },
    "by_loan_type": {
      "1_conventional": 756,
      "2_fha": 312,
      "3_va": 145,
      "4_usda": 34
    }
  },
  "validation_summary": {
    "syntax_errors": 0,
    "validity_errors": 0,
    "quality_edits": 23,
    "ready_for_submission": true
  },
  "generated_at": "2025-01-25T16:00:00Z"
}
```

---

### 7.4 Submit HMDA to CFPB

**Endpoint:** `POST /hmda/submissions`

**Request:**
```json
{
  "lar_generation_id": "lar-001",
  "reporting_year": 2025,
  "reporting_quarter": null,
  "submission_type": "ANNUAL",
  "contact_info": {
    "name": "Jane Compliance",
    "phone": "555-123-4567",
    "email": "jane.compliance@company.com"
  },
  "quality_edit_justifications": [
    {
      "edit_id": "Q645",
      "loan_id": "550e8400-e29b-41d4-a716-446655440000",
      "justification": "Rate spread verified correct - borrower has non-QM loan characteristics"
    }
  ]
}
```

**Response (202 Accepted):**
```json
{
  "submission_id": "ee0e8400-e29b-41d4-a716-446655440009",
  "lei": "10BXXX1234567890123",
  "reporting_year": 2025,
  "submission_type": "ANNUAL",
  "submission_status": "SUBMITTED",
  "cfpb_submission_id": "HMDA-2025-001234",
  "submitted_at": "2025-01-25T17:00:00Z",
  "submitted_by": "user-12345",
  "next_steps": {
    "expected_response_time": "24-48 hours",
    "status_check_url": "/v1/compliance/hmda/submissions/ee0e8400-e29b-41d4-a716-446655440009/status"
  },
  "files_submitted": {
    "lar_file": "HMDA_LAR_10BXXX1234567890123_2025.txt",
    "record_count": 1247
  }
}
```

---

### 7.5 Get HMDA Submission Status

**Endpoint:** `GET /hmda/submissions/{submission_id}/status`

**Response (200 OK):**
```json
{
  "submission_id": "ee0e8400-e29b-41d4-a716-446655440009",
  "cfpb_submission_id": "HMDA-2025-001234",
  "submission_status": "ACCEPTED",
  "cfpb_status": {
    "status": "ACCEPTED",
    "status_message": "File accepted - ready for certification",
    "received_at": "2025-01-25T17:00:00Z",
    "processed_at": "2025-01-26T10:00:00Z"
  },
  "validation_results": {
    "syntax_valid": true,
    "validity_valid": true,
    "quality_edits_verified": true,
    "macro_edits_verified": true
  },
  "certification": {
    "status": "PENDING_SIGNATURE",
    "certification_url": "https://ffiec.cfpb.gov/filing/2025/HMDA-2025-001234/sign",
    "deadline": "2025-03-01"
  },
  "irs_receipt": {
    "status": "PENDING",
    "expected_date": "2025-03-15"
  },
  "history": [
    {
      "status": "SUBMITTED",
      "timestamp": "2025-01-25T17:00:00Z"
    },
    {
      "status": "PROCESSING",
      "timestamp": "2025-01-26T08:00:00Z"
    },
    {
      "status": "ACCEPTED",
      "timestamp": "2025-01-26T10:00:00Z",
      "message": "File accepted - ready for certification"
    }
  ]
}
```

---

### 7.6 List HMDA Submissions

**Endpoint:** `GET /hmda/submissions`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| reporting_year | integer | No | Filter by year |
| status | string | No | Filter by status |
| lei | string | No | Filter by LEI |
| page | integer | No | Page number |
| page_size | integer | No | Items per page |

**Response (200 OK):**
```json
{
  "data": [...],
  "summary": {
    "total_submissions": 5,
    "by_status": {
      "SIGNED": 3,
      "ACCEPTED": 1,
      "SUBMITTED": 1
    },
    "by_year": {
      "2025": 2,
      "2024": 3
    }
  },
  "pagination": {...}
}
```

---

## 8. QM/ATR APIs

### 8.1 Calculate QM/ATR

**Endpoint:** `POST /loans/{loan_id}/qm/calculate`

**Request:**
```json
{
  "calculation_type": "FULL",
  "include_hpml_check": true,
  "include_hoepa_check": true,
  "force_recalculation": false
}
```

**Response (200 OK):**
```json
{
  "qm_id": "ff0e8400-e29b-41d4-a716-446655440010",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "loan_number": "LN-2025-001234",
  "calculation_date": "2025-01-25T18:00:00Z",
  "qm_determination": {
    "is_qualified_mortgage": true,
    "qm_type": "GENERAL_QM",
    "qm_status": "QM_SAFE_HARBOR",
    "safe_harbor_eligible": true,
    "rebuttable_presumption": false
  },
  "safe_harbor_analysis": {
    "eligible": true,
    "apr_at_consummation": 6.75,
    "apor_at_consummation": 5.50,
    "rate_spread": 1.25,
    "threshold": 1.50,
    "within_threshold": true,
    "determination": "Rate spread (1.25%) is at or below threshold (1.50%) - Safe Harbor"
  },
  "points_and_fees": {
    "compliant": true,
    "loan_amount": 350000.00,
    "total_points_and_fees": 9975.00,
    "percentage": 2.85,
    "threshold_percentage": 3.00,
    "threshold_tier": "OVER_130787",
    "within_limit": true,
    "breakdown": {
      "included": [
        {"description": "Origination Fee", "amount": 3500.00, "category": "ORIGINATION"},
        {"description": "Broker Compensation", "amount": 5250.00, "category": "BROKER"},
        {"description": "Discount Points", "amount": 1225.00, "category": "POINTS"}
      ],
      "excluded": [
        {"description": "Appraisal", "amount": 650.00, "reason": "Bona fide third-party"},
        {"description": "Credit Report", "amount": 50.00, "reason": "Bona fide third-party"}
      ],
      "bona_fide_discount_exclusion": {
        "applied": false,
        "amount": 0.00,
        "reason": "Rate not reduced below APOR"
      }
    }
  },
  "loan_features": {
    "prohibited_features": {
      "negative_amortization": false,
      "interest_only": false,
      "balloon_payment": false,
      "term_exceeds_30_years": false,
      "prepayment_penalty_non_compliant": false
    },
    "all_compliant": true
  },
  "prepayment_penalty": {
    "has_penalty": false,
    "compliant": true,
    "details": null
  },
  "atr_documentation": {
    "documented": true,
    "eight_factors": {
      "current_income": {
        "verified": true,
        "amount": 12500.00,
        "documentation": ["W-2", "Pay Stubs", "Tax Returns"]
      },
      "current_employment": {
        "verified": true,
        "employer": "ABC Corporation",
        "years": 5,
        "documentation": ["VOE"]
      },
      "monthly_mortgage_payment": {
        "verified": true,
        "amount": 2345.67,
        "calculation": "FULLY_AMORTIZING_MAXIMUM_RATE"
      },
      "monthly_payment_other_loans": {
        "verified": true,
        "amount": 450.00
      },
      "monthly_mortgage_related_obligations": {
        "verified": true,
        "taxes": 350.00,
        "insurance": 125.00,
        "hoa": 50.00,
        "total": 525.00
      },
      "current_debt_obligations": {
        "verified": true,
        "amount": 1200.00,
        "credit_report_date": "2025-01-10"
      },
      "monthly_dti": {
        "verified": true,
        "ratio": 38.5,
        "front_end": 23.0,
        "back_end": 38.5
      },
      "credit_history": {
        "verified": true,
        "credit_score": 720,
        "credit_report_date": "2025-01-10"
      }
    },
    "all_factors_verified": true
  },
  "dti_analysis": {
    "dti_ratio": 38.5,
    "threshold": 43.0,
    "compliant": true,
    "calculation": {
      "monthly_debt": 4820.67,
      "monthly_income": 12500.00,
      "ratio": 38.57
    }
  },
  "hpml_determination": {
    "is_hpml": false,
    "rate_spread": 1.25,
    "threshold": 1.50,
    "escrow_required": false,
    "appraisal_requirements": null
  },
  "hoepa_determination": {
    "is_hoepa": false,
    "triggers": {
      "apr_trigger": {
        "triggered": false,
        "apr": 6.75,
        "threshold": 8.50
      },
      "points_fees_trigger": {
        "triggered": false,
        "amount": 9975.00,
        "threshold": 17500.00
      },
      "prepayment_penalty_trigger": {
        "triggered": false
      }
    }
  },
  "qm_failures": [],
  "recommendations": [],
  "calculated_by": "system",
  "calculation_version": 1
}
```

---

### 8.2 Get QM Status

**Endpoint:** `GET /loans/{loan_id}/qm`

**Response (200 OK):**
```json
{
  "qm_id": "ff0e8400-e29b-41d4-a716-446655440010",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "is_qualified_mortgage": true,
  "qm_type": "GENERAL_QM",
  "qm_status": "QM_SAFE_HARBOR",
  "points_and_fees_compliant": true,
  "points_and_fees_percentage": 2.85,
  "dti_compliant": true,
  "dti_ratio": 38.5,
  "atr_documented": true,
  "is_hpml": false,
  "is_hoepa": false,
  "calculation_date": "2025-01-25T18:00:00Z",
  "last_updated": "2025-01-25T18:00:00Z"
}
```

---

### 8.3 Calculate Points and Fees

**Endpoint:** `POST /loans/{loan_id}/qm/points-and-fees`

**Request:**
```json
{
  "include_breakdown": true,
  "apply_exclusions": true
}
```

**Response (200 OK):**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "loan_amount": 350000.00,
  "total_points_and_fees": 9975.00,
  "percentage": 2.85,
  "threshold": {
    "percentage": 3.00,
    "tier": "OVER_130787",
    "calculation": "3% of loan amount for loans >= $130,787"
  },
  "compliant": true,
  "breakdown": {
    "origination_charges": {
      "total": 3500.00,
      "items": [
        {"description": "Origination Fee", "amount": 1500.00, "included": true},
        {"description": "Processing Fee", "amount": 500.00, "included": true},
        {"description": "Underwriting Fee", "amount": 500.00, "included": true},
        {"description": "Administration Fee", "amount": 1000.00, "included": true}
      ]
    },
    "broker_compensation": {
      "total": 5250.00,
      "items": [
        {"description": "Broker Fee", "amount": 5250.00, "included": true}
      ],
      "note": "All broker compensation from any source included"
    },
    "affiliate_charges": {
      "total": 0.00,
      "items": [],
      "note": "Amounts above reasonable market value from affiliates"
    },
    "discount_points": {
      "total": 1225.00,
      "items": [
        {"description": "Discount Points (0.35 points)", "amount": 1225.00, "included": true}
      ],
      "bona_fide_exclusion": {
        "applied": false,
        "reason": "Rate not reduced below APOR"
      }
    },
    "mortgage_insurance_premiums": {
      "total": 0.00,
      "note": "Payable at or before consummation - none applicable"
    },
    "excluded_fees": [
      {"description": "Appraisal Fee", "amount": 650.00, "reason": "Bona fide third-party charge"},
      {"description": "Credit Report", "amount": 50.00, "reason": "Bona fide third-party charge"},
      {"description": "Title Insurance", "amount": 1200.00, "reason": "Bona fide third-party charge"},
      {"description": "Recording Fees", "amount": 250.00, "reason": "Bona fide third-party charge"}
    ]
  },
  "calculated_at": "2025-01-25T18:30:00Z"
}
```

---

## 9. State Requirements APIs

### 9.1 Check State Requirements

**Endpoint:** `GET /loans/{loan_id}/state-requirements`

**Response (200 OK):**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "loan_number": "LN-2025-001234",
  "state_code": "CA",
  "state_name": "California",
  "overall_compliant": true,
  "is_state_high_cost": false,
  "requirements": [
    {
      "requirement_id": "req-001",
      "requirement_code": "CA-MLDS",
      "requirement_name": "Mortgage Loan Disclosure Statement",
      "requirement_type": "DISCLOSURE",
      "applies_to_loan": true,
      "is_compliant": true,
      "status": "COMPLETED",
      "details": {
        "required_timing": "AT_APPLICATION",
        "document_id": "doc-mlds-001",
        "issued_date": "2025-01-05",
        "signed_date": "2025-01-05"
      },
      "statute_reference": "California Civil Code 2956-2957"
    },
    {
      "requirement_id": "req-002",
      "requirement_code": "CA-HCML",
      "requirement_name": "California High-Cost Mortgage Loan",
      "requirement_type": "HIGH_COST",
      "applies_to_loan": false,
      "is_compliant": true,
      "status": "NOT_APPLICABLE",
      "details": {
        "apr_threshold": 8.0,
        "actual_apr": 6.75,
        "points_fees_threshold": 5.0,
        "actual_points_fees_percentage": 2.85
      },
      "statute_reference": "California Financial Code 4970"
    },
    {
      "requirement_id": "req-003",
      "requirement_code": "CA-MLO-LICENSE",
      "requirement_name": "MLO Licensing Verification",
      "requirement_type": "LICENSING",
      "applies_to_loan": true,
      "is_compliant": true,
      "status": "VERIFIED",
      "details": {
        "nmls_id": "123456",
        "license_number": "CA-DOC-123456",
        "license_verified": true,
        "verification_date": "2025-01-05"
      },
      "statute_reference": "California SAFE Act"
    }
  ],
  "high_cost_determination": {
    "is_high_cost": false,
    "triggers_evaluated": {
      "apr_trigger": {
        "threshold": 8.0,
        "actual": 6.75,
        "triggered": false
      },
      "points_fees_trigger": {
        "threshold_percentage": 5.0,
        "actual_percentage": 2.85,
        "triggered": false
      },
      "prepayment_penalty_trigger": {
        "triggered": false
      }
    }
  },
  "counseling_requirements": {
    "required": false,
    "reason": "Not a high-cost loan"
  },
  "fee_restrictions": {
    "max_late_fee_percentage": 6.0,
    "actual_late_fee_percentage": 5.0,
    "compliant": true
  },
  "last_checked": "2025-01-25T19:00:00Z"
}
```

---

### 9.2 Get State High-Cost Thresholds

**Endpoint:** `GET /state-requirements/thresholds`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| state_code | string | No | Filter by state |
| loan_type | string | No | Filter by loan type |

**Response (200 OK):**
```json
{
  "data": [
    {
      "state_code": "CA",
      "state_name": "California",
      "thresholds": {
        "apr_threshold": {
          "first_lien": 8.0,
          "subordinate_lien": 10.0,
          "comparison_base": "TREASURY_RATE"
        },
        "points_fees_threshold": {
          "percentage": 5.0,
          "dollar_cap": null
        },
        "prepayment_penalty": {
          "max_term_months": 36,
          "prohibited_on_high_cost": true
        }
      },
      "effective_date": "2024-01-01",
      "statute_reference": "California Financial Code 4970"
    },
    {
      "state_code": "NY",
      "state_name": "New York",
      "thresholds": {
        "apr_threshold": {
          "first_lien": 8.0,
          "subordinate_lien": 9.5,
          "comparison_base": "TREASURY_RATE"
        },
        "points_fees_threshold": {
          "percentage": 5.0,
          "dollar_cap": null
        }
      },
      "effective_date": "2024-01-01",
      "statute_reference": "NY Banking Law Section 6-l"
    }
  ],
  "total_states": 50
}
```

---

### 9.3 Check State Licensing

**Endpoint:** `POST /state-requirements/verify-license`

**Request:**
```json
{
  "nmls_id": "123456",
  "state_code": "CA",
  "license_type": "MLO",
  "as_of_date": "2025-01-25"
}
```

**Response (200 OK):**
```json
{
  "nmls_id": "123456",
  "state_code": "CA",
  "license_type": "MLO",
  "verification_status": "VERIFIED",
  "license_details": {
    "license_number": "CA-DOC-123456",
    "status": "APPROVED",
    "issue_date": "2020-03-15",
    "expiration_date": "2025-12-31",
    "name": "John Smith",
    "employer": "ABC Mortgage Company"
  },
  "is_valid": true,
  "verified_at": "2025-01-25T19:30:00Z"
}
```

---

## 10. Fair Lending APIs

### 10.1 Run Fair Lending Analysis

**Endpoint:** `POST /fair-lending/analyze`

**Request (Individual Loan):**
```json
{
  "analysis_type": "INDIVIDUAL_LOAN",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "analysis_options": {
    "include_pricing_analysis": true,
    "include_comparative_analysis": true,
    "include_underwriting_analysis": true,
    "protected_classes": ["RACE", "ETHNICITY", "SEX", "AGE"]
  }
}
```

**Request (Portfolio Analysis):**
```json
{
  "analysis_type": "STATISTICAL",
  "analysis_scope": "PORTFOLIO",
  "analysis_period": {
    "start_date": "2024-01-01",
    "end_date": "2024-12-31"
  },
  "analysis_options": {
    "methodology": "REGRESSION",
    "control_variables": ["credit_score", "dti", "ltv", "loan_amount", "loan_type"],
    "protected_classes": ["RACE", "ETHNICITY", "SEX"],
    "minimum_sample_size": 30
  }
}
```

**Response (200 OK - Individual):**
```json
{
  "analysis_id": "fla-001",
  "analysis_type": "INDIVIDUAL_LOAN",
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "loan_number": "LN-2025-001234",
  "risk_level": "LOW",
  "risk_score": 15,
  "findings": [],
  "pricing_analysis": {
    "interest_rate": {
      "subject_rate": 6.75,
      "control_group": {
        "average_rate": 6.65,
        "median_rate": 6.625,
        "std_deviation": 0.25,
        "sample_size": 150
      },
      "variance": 0.10,
      "z_score": 0.40,
      "within_normal_range": true,
      "statistically_significant": false
    },
    "origination_fees": {
      "subject_fees": 3500.00,
      "control_group_average": 3400.00,
      "variance": 100.00,
      "within_normal_range": true
    },
    "overall_pricing_assessment": "WITHIN_NORMAL_RANGE"
  },
  "comparative_analysis": {
    "control_group_criteria": {
      "credit_score_range": [710, 730],
      "dti_range": [36, 41],
      "ltv_range": [78, 82],
      "loan_amount_range": [330000, 370000],
      "property_type": "SFR",
      "loan_purpose": "PURCHASE"
    },
    "control_group_size": 150,
    "subject_loan_comparison": {
      "rate_percentile": 65,
      "fee_percentile": 58,
      "overall_assessment": "CONSISTENT"
    }
  },
  "underwriting_analysis": {
    "decision": "APPROVED",
    "control_group_approval_rate": 0.87,
    "decision_consistent": true,
    "conditions_count": 5,
    "average_conditions_count": 4.8,
    "exceptions_granted": false
  },
  "protected_class_flags": [],
  "actions_required": [],
  "analyzed_at": "2025-01-25T20:00:00Z"
}
```

**Response (200 OK - Portfolio):**
```json
{
  "analysis_id": "fla-002",
  "analysis_type": "STATISTICAL",
  "analysis_scope": "PORTFOLIO",
  "analysis_period": {
    "start_date": "2024-01-01",
    "end_date": "2024-12-31"
  },
  "risk_level": "LOW",
  "sample_size": 5247,
  "statistical_results": {
    "methodology": "REGRESSION",
    "model_fit": {
      "r_squared": 0.847,
      "adjusted_r_squared": 0.845
    },
    "protected_class_coefficients": {
      "race": {
        "african_american": {
          "coefficient": -0.018,
          "std_error": 0.012,
          "t_statistic": -1.50,
          "p_value": 0.134,
          "significant_at_05": false,
          "significant_at_01": false
        },
        "hispanic": {
          "coefficient": -0.008,
          "std_error": 0.010,
          "t_statistic": -0.80,
          "p_value": 0.424,
          "significant_at_05": false,
          "significant_at_01": false
        },
        "asian": {
          "coefficient": 0.005,
          "std_error": 0.011,
          "t_statistic": 0.45,
          "p_value": 0.653,
          "significant_at_05": false,
          "significant_at_01": false
        }
      },
      "sex": {
        "female": {
          "coefficient": -0.003,
          "std_error": 0.008,
          "t_statistic": -0.38,
          "p_value": 0.704,
          "significant_at_05": false,
          "significant_at_01": false
        }
      }
    },
    "control_variables": {
      "credit_score": {"coefficient": -0.0045, "p_value": 0.000, "significant": true},
      "dti": {"coefficient": 0.0089, "p_value": 0.000, "significant": true},
      "ltv": {"coefficient": 0.0067, "p_value": 0.000, "significant": true},
      "loan_amount": {"coefficient": 0.0000001, "p_value": 0.012, "significant": true}
    }
  },
  "approval_rate_analysis": {
    "overall_approval_rate": 0.82,
    "by_race": {
      "white": 0.85,
      "african_american": 0.76,
      "hispanic": 0.79,
      "asian": 0.84
    },
    "disparities_detected": false,
    "disparity_ratios": {
      "african_american_to_white": 0.894,
      "hispanic_to_white": 0.929,
      "asian_to_white": 0.988
    },
    "eighty_percent_rule_violations": false
  },
  "findings": [],
  "recommendations": [
    {
      "type": "MONITORING",
      "description": "Continue quarterly monitoring of approval rates by demographic groups"
    }
  ],
  "analyzed_at": "2025-01-25T21:00:00Z"
}
```

---

### 10.2 Get Fair Lending Dashboard

**Endpoint:** `GET /fair-lending/dashboard`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| period | string | No | Analysis period (default: 90d) |

**Response (200 OK):**
```json
{
  "period": "90_DAYS",
  "period_start": "2024-10-27",
  "period_end": "2025-01-25",
  "risk_summary": {
    "overall_risk_level": "LOW",
    "risk_score": 22,
    "trend": "STABLE"
  },
  "analysis_summary": {
    "total_analyses": 156,
    "by_type": {
      "INDIVIDUAL_LOAN": 145,
      "STATISTICAL": 8,
      "PATTERN": 3
    },
    "by_risk_level": {
      "LOW": 148,
      "MODERATE": 6,
      "ELEVATED": 2,
      "HIGH": 0,
      "CRITICAL": 0
    }
  },
  "active_investigations": 2,
  "recent_findings": [
    {
      "finding_id": "find-001",
      "date": "2025-01-20",
      "type": "PRICING_VARIANCE",
      "severity": "LOW",
      "status": "UNDER_REVIEW"
    }
  ],
  "key_metrics": {
    "approval_rate_disparity": {
      "max_disparity": 0.09,
      "affected_group": "AFRICAN_AMERICAN",
      "within_tolerance": true
    },
    "pricing_variance": {
      "average_variance": 0.08,
      "max_variance": 0.25,
      "within_tolerance": true
    }
  },
  "compliance_status": "COMPLIANT",
  "next_scheduled_analysis": "2025-02-01"
}
```

---

## 11. Rules Management APIs

### 11.1 List Compliance Rules

**Endpoint:** `GET /rules`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| regulation_type | string | No | Filter by regulation |
| severity_level | string | No | Filter by severity |
| category | string | No | Filter by category |
| state_code | string | No | Filter by state |
| is_active | boolean | No | Filter active rules |
| page | integer | No | Page number |
| page_size | integer | No | Items per page |

**Response (200 OK):**
```json
{
  "data": [
    {
      "rule_id": "880e8400-e29b-41d4-a716-446655440003",
      "rule_code": "TRID-FEE-001",
      "rule_name": "Zero Tolerance Fee Increase",
      "regulation_type": "TRID",
      "rule_category": "FEE_TOLERANCE",
      "severity_level": "HIGH",
      "violation_type": "HARD_STOP",
      "is_active": true,
      "effective_date": "2015-10-03"
    }
  ],
  "summary": {
    "total_rules": 247,
    "by_regulation": {
      "TRID": 45,
      "RESPA": 23,
      "ECOA": 18,
      "HMDA": 52,
      "QM_ATR": 35,
      "FAIR_LENDING": 28,
      "STATE": 46
    },
    "active_rules": 240,
    "inactive_rules": 7
  },
  "pagination": {...}
}
```

---

### 11.2 Get Rule Details

**Endpoint:** `GET /rules/{rule_id}`

**Response (200 OK):**
```json
{
  "rule_id": "880e8400-e29b-41d4-a716-446655440003",
  "rule_code": "TRID-FEE-001",
  "rule_name": "Zero Tolerance Fee Increase",
  "rule_description": "Certain fees disclosed on the Loan Estimate cannot increase from the LE to the CD. These include all lender charges in Section A and services in Section B where the lender selects the provider.",
  "regulation_type": "TRID",
  "regulation_section": "1026.19(e)(3)(i)",
  "rule_category": "FEE_TOLERANCE",
  "rule_logic": {
    "type": "COMPARISON",
    "fields": ["initial_le_zero_tolerance_total", "final_cd_zero_tolerance_total"],
    "operator": "<=",
    "tolerance": 0
  },
  "parameters": {
    "applicable_loan_types": ["ALL"],
    "applicable_property_types": ["ALL"],
    "applicable_purposes": ["PURCHASE", "REFINANCE"],
    "excluded_states": []
  },
  "severity_level": "HIGH",
  "violation_type": "HARD_STOP",
  "auto_fail_loan": false,
  "requires_override": true,
  "override_level_required": "COMPLIANCE_OFFICER",
  "potential_penalty": {
    "amount": 5000.00,
    "type": "PER_VIOLATION"
  },
  "regulatory_citation": "12 CFR 1026.19(e)(3)(i)",
  "cfpb_exam_manual_reference": "TRID Examination Procedures, Page 45",
  "remediation_guidance": "1. Apply lender credit to cure the tolerance violation\n2. Reduce the fee to match the LE amount\n3. Document valid changed circumstance if applicable",
  "auto_remediation_available": true,
  "auto_remediation_action": "APPLY_LENDER_CREDIT",
  "is_active": true,
  "effective_date": "2015-10-03",
  "version_number": 3,
  "created_at": "2015-10-03T00:00:00Z",
  "updated_at": "2024-01-15T10:00:00Z"
}
```

---

## 12. Reporting APIs

### 12.1 Generate Compliance Report

**Endpoint:** `POST /reports/generate`

**Request:**
```json
{
  "report_type": "COMPLIANCE_SUMMARY",
  "parameters": {
    "date_range": {
      "start_date": "2025-01-01",
      "end_date": "2025-01-31"
    },
    "include_sections": [
      "EXECUTIVE_SUMMARY",
      "VIOLATIONS_DETAIL",
      "TRID_METRICS",
      "QM_METRICS",
      "HMDA_STATUS",
      "FAIR_LENDING_SUMMARY"
    ],
    "grouping": "BRANCH",
    "format": "PDF"
  }
}
```

**Response (202 Accepted):**
```json
{
  "report_id": "rpt-001",
  "report_type": "COMPLIANCE_SUMMARY",
  "status": "GENERATING",
  "estimated_completion": "2025-01-25T22:05:00Z",
  "download_url": null,
  "webhook_url": null
}
```

---

### 12.2 Get Compliance Metrics

**Endpoint:** `GET /reports/metrics`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| period | string | No | Period (7d, 30d, 90d, ytd) |
| metric_type | string | No | Filter by metric type |

**Response (200 OK):**
```json
{
  "period": "30_DAYS",
  "period_start": "2024-12-26",
  "period_end": "2025-01-25",
  "compliance_rate": 94.5,
  "metrics": {
    "checks_performed": 1247,
    "loans_checked": 856,
    "violations_detected": 89,
    "violations_resolved": 72,
    "overrides_approved": 15,
    "overrides_denied": 2
  },
  "by_regulation": {
    "TRID": {
      "checks": 856,
      "violations": 23,
      "compliance_rate": 97.3
    },
    "QM_ATR": {
      "checks": 856,
      "violations": 5,
      "compliance_rate": 99.4
    },
    "HMDA": {
      "records_validated": 856,
      "validation_errors": 12,
      "validation_rate": 98.6
    }
  },
  "trends": {
    "compliance_rate_trend": "+1.2%",
    "violations_trend": "-8.5%",
    "resolution_time_trend": "-15%"
  }
}
```

---

## 13. Webhook Events

### 13.1 Event Types

| Event Type | Description |
|------------|-------------|
| `compliance.check.completed` | Compliance check finished |
| `compliance.violation.detected` | New violation found |
| `compliance.violation.resolved` | Violation resolved |
| `compliance.override.requested` | Override request submitted |
| `compliance.override.approved` | Override approved |
| `compliance.override.denied` | Override denied |
| `hmda.submission.accepted` | HMDA submission accepted |
| `hmda.submission.rejected` | HMDA submission rejected |
| `trid.deadline.approaching` | TRID deadline within 24 hours |
| `trid.deadline.missed` | TRID deadline missed |
| `fair_lending.risk_elevated` | Fair lending risk level increased |

### 13.2 Webhook Payload Format

```json
{
  "event_id": "evt-001",
  "event_type": "compliance.violation.detected",
  "timestamp": "2025-01-25T10:30:03Z",
  "data": {
    "violation_id": "770e8400-e29b-41d4-a716-446655440002",
    "loan_id": "550e8400-e29b-41d4-a716-446655440000",
    "loan_number": "LN-2025-001234",
    "rule_code": "TRID-FEE-001",
    "severity_level": "HIGH",
    "violation_description": "Origination fee increased...",
    "requires_action": true
  },
  "metadata": {
    "correlation_id": "corr-001",
    "source": "COMPLIANCE_ENGINE"
  }
}
```

---

## 14. Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `LOAN_NOT_FOUND` | 404 | Loan ID not found |
| `RULE_NOT_FOUND` | 404 | Rule ID not found |
| `VIOLATION_NOT_FOUND` | 404 | Violation ID not found |
| `OVERRIDE_NOT_FOUND` | 404 | Override ID not found |
| `INVALID_CHECK_TYPE` | 400 | Invalid compliance check type |
| `INVALID_DATE_RANGE` | 400 | Invalid date range specified |
| `CALCULATION_ERROR` | 500 | Error during calculation |
| `HMDA_VALIDATION_FAILED` | 422 | HMDA data validation failed |
| `OVERRIDE_NOT_PERMITTED` | 403 | User cannot approve override |
| `RULE_EXPIRED` | 422 | Rule is expired |
| `SUBMISSION_FAILED` | 502 | External submission failed |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |

---

## 15. Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | Senior Architect | Initial specification |
