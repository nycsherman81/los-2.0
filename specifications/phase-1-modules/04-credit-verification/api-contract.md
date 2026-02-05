# Module 04: Credit & Verification Services - API Contract

## Document Control
- **Version**: 1.0.0
- **Last Updated**: 2025-01-15
- **Author**: Senior Software Architect
- **Status**: Draft
- **API Version**: v1
- **Base Path**: `/api/v1/credit-verification`

---

## Table of Contents
1. [Overview](#overview)
2. [Authentication & Authorization](#authentication--authorization)
3. [Credit Report APIs](#credit-report-apis)
4. [Credit Supplement APIs](#credit-supplement-apis)
5. [Verification of Employment APIs](#verification-of-employment-apis)
6. [Verification of Income APIs](#verification-of-income-apis)
7. [Verification of Assets APIs](#verification-of-assets-apis)
8. [AUS Submission APIs](#aus-submission-apis)
9. [Tax Transcript APIs](#tax-transcript-apis)
10. [Fraud Alert APIs](#fraud-alert-apis)
11. [Webhooks](#webhooks)
12. [Error Handling](#error-handling)
13. [MISMO Data Formats](#mismo-data-formats)

---

## Overview

### API Design Principles
- RESTful architecture with resource-oriented URLs
- JSON request/response bodies (MISMO XML for integrations)
- OAuth 2.0 authentication with JWT tokens
- Comprehensive audit logging for FCRA compliance
- Idempotent operations where applicable
- Rate limiting to prevent abuse

### Base URL Structure
```
Production:  https://api.los.example.com/api/v1/credit-verification
Staging:     https://api.staging.los.example.com/api/v1/credit-verification
Development: https://api.dev.los.example.com/api/v1/credit-verification
```

### Common Headers
```http
Authorization: Bearer {jwt_token}
Content-Type: application/json
Accept: application/json
X-Request-ID: {uuid}
X-Tenant-ID: {tenant_id}
X-Correlation-ID: {correlation_id}
X-Idempotency-Key: {idempotency_key}  # For POST/PUT operations
```

### Common Response Headers
```http
X-Request-ID: {uuid}
X-Correlation-ID: {correlation_id}
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```

---

## Authentication & Authorization

### Required Permissions

| Endpoint Pattern | Required Permission |
|------------------|---------------------|
| `POST /credit-reports` | `credit:order` |
| `GET /credit-reports/*` | `credit:read` |
| `POST /credit-supplements` | `credit:supplement` |
| `POST /verifications/employment` | `verification:order` |
| `POST /verifications/income` | `verification:order` |
| `POST /verifications/assets` | `verification:order` |
| `GET /verifications/*` | `verification:read` |
| `POST /aus/submissions` | `aus:submit` |
| `GET /aus/*` | `aus:read` |
| `POST /tax-transcripts` | `tax:order` |
| `GET /tax-transcripts/*` | `tax:read` |
| `GET /fraud-alerts/*` | `fraud:read` |
| `PUT /fraud-alerts/*` | `fraud:manage` |

### Permissible Purpose Validation
All credit-related endpoints require valid FCRA permissible purpose documentation.

---

## Credit Report APIs

### Order Credit Report

Creates a new credit report order with CoreLogic Credco.

**Endpoint:** `POST /credit-reports`

**Required Permission:** `credit:order`

**Request Headers:**
```http
Authorization: Bearer {jwt_token}
Content-Type: application/json
X-Idempotency-Key: {uuid}
```

**Request Body:**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "borrower_id": "660e8400-e29b-41d4-a716-446655440001",
  "report_type": "TRI_MERGE",
  "pull_type": "HARD",
  "permissible_purpose": {
    "code": "PP02",
    "description": "Credit transaction initiated by consumer",
    "authorization": {
      "method": "ELECTRONIC_SIGNATURE",
      "document_id": "770e8400-e29b-41d4-a716-446655440002",
      "timestamp": "2024-01-15T10:30:00Z",
      "ip_address": "192.168.1.100"
    }
  },
  "borrower": {
    "ssn": "123-45-6789",
    "first_name": "John",
    "middle_name": "William",
    "last_name": "Smith",
    "suffix": null,
    "date_of_birth": "1985-06-15",
    "current_address": {
      "street_address": "123 Main Street",
      "unit": "Apt 4B",
      "city": "Springfield",
      "state": "IL",
      "zip_code": "62701"
    },
    "previous_addresses": [
      {
        "street_address": "456 Oak Avenue",
        "city": "Chicago",
        "state": "IL",
        "zip_code": "60601",
        "years_at_address": 3
      }
    ]
  },
  "request_options": {
    "include_equifax": true,
    "include_experian": true,
    "include_transunion": true,
    "score_model": "FICO_MORTGAGE",
    "include_fraud_alerts": true,
    "include_ofac_search": true
  },
  "callback_url": "https://los.example.com/webhooks/credit-complete"
}
```

**Response (202 Accepted):**
```json
{
  "status": "success",
  "data": {
    "credit_report_id": "880e8400-e29b-41d4-a716-446655440003",
    "request_id": "CR-2024-001-ABC123",
    "status": "ORDERED",
    "estimated_completion": "2024-01-15T10:35:00Z",
    "created_at": "2024-01-15T10:30:05Z"
  },
  "links": {
    "self": "/api/v1/credit-verification/credit-reports/880e8400-e29b-41d4-a716-446655440003",
    "status": "/api/v1/credit-verification/credit-reports/880e8400-e29b-41d4-a716-446655440003/status"
  }
}
```

**Error Responses:**

*400 Bad Request - Missing Authorization:*
```json
{
  "status": "error",
  "error": {
    "code": "MISSING_AUTHORIZATION",
    "message": "Credit pull authorization is required",
    "details": {
      "field": "permissible_purpose.authorization",
      "requirement": "Valid signed authorization document required for hard pull"
    }
  }
}
```

*400 Bad Request - Invalid SSN:*
```json
{
  "status": "error",
  "error": {
    "code": "INVALID_SSN",
    "message": "SSN validation failed",
    "details": {
      "reason": "SSN fails checksum validation or is in blocked range"
    }
  }
}
```

*409 Conflict - Duplicate Request:*
```json
{
  "status": "error",
  "error": {
    "code": "DUPLICATE_REQUEST",
    "message": "A credit report was recently ordered for this borrower",
    "details": {
      "existing_report_id": "770e8400-e29b-41d4-a716-446655440004",
      "ordered_at": "2024-01-15T10:00:00Z",
      "expires_at": "2024-05-15T10:00:00Z"
    }
  }
}
```

---

### Get Credit Report

Retrieves a credit report with full details.

**Endpoint:** `GET /credit-reports/{credit_report_id}`

**Required Permission:** `credit:read`

**Path Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| `credit_report_id` | UUID | Credit report identifier |

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `include_tradelines` | boolean | true | Include tradeline details |
| `include_inquiries` | boolean | true | Include inquiry details |
| `include_public_records` | boolean | true | Include public records |
| `include_scores` | boolean | true | Include all scores |
| `mask_sensitive` | boolean | true | Mask SSN and account numbers |

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "credit_report_id": "880e8400-e29b-41d4-a716-446655440003",
    "request_id": "CR-2024-001-ABC123",
    "loan_id": "550e8400-e29b-41d4-a716-446655440000",
    "borrower_id": "660e8400-e29b-41d4-a716-446655440001",
    "report_type": "TRI_MERGE",
    "pull_type": "HARD",
    "status": "PARSED",
    "report_date": "2024-01-15",
    "report_effective_date": "2024-01-15",
    "report_expiration_date": "2024-05-14",
    "borrower": {
      "ssn_masked": "XXX-XX-6789",
      "first_name": "John",
      "middle_name": "William",
      "last_name": "Smith",
      "date_of_birth_masked": "XXXX-XX-15"
    },
    "scores": {
      "representative_score": 745,
      "score_model": "FICO_MORTGAGE",
      "equifax": {
        "score": 748,
        "model": "FICO Score 5",
        "factors": [
          {
            "code": "14",
            "description": "Length of time accounts have been established"
          },
          {
            "code": "18",
            "description": "Number of accounts with delinquency"
          }
        ]
      },
      "experian": {
        "score": 745,
        "model": "FICO Score 2",
        "factors": [
          {
            "code": "14",
            "description": "Length of time accounts have been established"
          },
          {
            "code": "40",
            "description": "Derogatory public record or collection filed"
          }
        ]
      },
      "transunion": {
        "score": 742,
        "model": "FICO Score 4",
        "factors": [
          {
            "code": "14",
            "description": "Length of time accounts have been established"
          },
          {
            "code": "10",
            "description": "Proportion of balances to credit limits too high"
          }
        ]
      }
    },
    "summary": {
      "total_tradelines": 15,
      "open_tradelines": 8,
      "derogatory_count": 0,
      "public_record_count": 0,
      "inquiry_count_30_days": 2,
      "inquiry_count_90_days": 3,
      "inquiry_count_12_months": 5,
      "total_monthly_payments": 2850.00,
      "mortgage_payment_total": 1800.00,
      "installment_payment_total": 450.00,
      "revolving_payment_total": 600.00,
      "total_revolving_balance": 12500.00,
      "total_revolving_limit": 45000.00,
      "revolving_utilization_pct": 27.78
    },
    "alerts": {
      "has_fraud_alert": false,
      "has_security_freeze": false,
      "has_active_military": false,
      "has_deceased_indicator": false,
      "has_ssn_mismatch": false,
      "has_address_discrepancy": false
    },
    "tradelines": [
      {
        "id": "990e8400-e29b-41d4-a716-446655440005",
        "creditor_name": "CHASE BANK USA",
        "account_type": "REVOLVING",
        "account_type_description": "Credit Card",
        "ownership_type": "INDIVIDUAL",
        "account_number_masked": "****1234",
        "account_status": "OPEN",
        "is_open": true,
        "is_derogatory": false,
        "date_opened": "2018-03-15",
        "date_reported": "2024-01-01",
        "credit_limit": 15000.00,
        "current_balance": 3500.00,
        "monthly_payment": 150.00,
        "times_30_days_late": 0,
        "times_60_days_late": 0,
        "times_90_days_late": 0,
        "payment_pattern": "CCCCCCCCCCCCCCCCCCCCCCCC",
        "include_in_dti": true,
        "dti_monthly_payment": 150.00,
        "reporting_bureaus": ["EQUIFAX", "EXPERIAN", "TRANSUNION"]
      }
    ],
    "inquiries": [
      {
        "id": "aa0e8400-e29b-41d4-a716-446655440006",
        "inquiry_date": "2024-01-10",
        "subscriber_name": "ABC MORTGAGE CO",
        "industry_description": "Mortgage Companies",
        "inquiry_type": "HARD",
        "is_mortgage_related": true,
        "reporting_bureau": "EQUIFAX"
      }
    ],
    "public_records": [],
    "created_at": "2024-01-15T10:30:05Z",
    "updated_at": "2024-01-15T10:32:15Z"
  },
  "meta": {
    "accessed_at": "2024-01-15T14:00:00Z",
    "accessed_by": "user@example.com",
    "access_logged": true
  }
}
```

---

### Get Credit Report Status

Retrieves just the status of a credit report order.

**Endpoint:** `GET /credit-reports/{credit_report_id}/status`

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "credit_report_id": "880e8400-e29b-41d4-a716-446655440003",
    "request_id": "CR-2024-001-ABC123",
    "status": "PARSED",
    "status_description": "Credit report received and parsed successfully",
    "ordered_at": "2024-01-15T10:30:05Z",
    "received_at": "2024-01-15T10:31:45Z",
    "parsed_at": "2024-01-15T10:32:15Z",
    "processing_time_ms": 130000
  }
}
```

---

### List Credit Reports for Loan

Retrieves all credit reports associated with a loan.

**Endpoint:** `GET /loans/{loan_id}/credit-reports`

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `status` | string | all | Filter by status |
| `borrower_id` | UUID | all | Filter by borrower |
| `include_expired` | boolean | false | Include expired reports |
| `page` | integer | 1 | Page number |
| `page_size` | integer | 20 | Results per page |

**Response (200 OK):**
```json
{
  "status": "success",
  "data": [
    {
      "credit_report_id": "880e8400-e29b-41d4-a716-446655440003",
      "borrower_id": "660e8400-e29b-41d4-a716-446655440001",
      "borrower_name": "John Smith",
      "report_type": "TRI_MERGE",
      "pull_type": "HARD",
      "status": "PARSED",
      "report_date": "2024-01-15",
      "report_expiration_date": "2024-05-14",
      "is_expired": false,
      "representative_score": 745,
      "created_at": "2024-01-15T10:30:05Z"
    }
  ],
  "meta": {
    "pagination": {
      "current_page": 1,
      "page_size": 20,
      "total_items": 1,
      "total_pages": 1
    }
  }
}
```

---

### Get Credit Report Tradelines

Retrieves tradelines with filtering and sorting.

**Endpoint:** `GET /credit-reports/{credit_report_id}/tradelines`

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `account_type` | string | all | Filter by type (REVOLVING, INSTALLMENT, MORTGAGE) |
| `is_open` | boolean | all | Filter by open/closed status |
| `is_derogatory` | boolean | all | Filter by derogatory status |
| `include_in_dti` | boolean | all | Filter by DTI inclusion |
| `sort_by` | string | date_opened | Sort field |
| `sort_order` | string | desc | Sort order (asc/desc) |

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "tradelines": [
      {
        "id": "990e8400-e29b-41d4-a716-446655440005",
        "creditor_name": "CHASE BANK USA",
        "account_type": "REVOLVING",
        "account_type_description": "Credit Card",
        "ownership_type": "INDIVIDUAL",
        "account_number_masked": "****1234",
        "account_status": "OPEN",
        "is_open": true,
        "is_derogatory": false,
        "date_opened": "2018-03-15",
        "date_reported": "2024-01-01",
        "credit_limit": 15000.00,
        "high_credit": 15000.00,
        "current_balance": 3500.00,
        "monthly_payment": 150.00,
        "past_due_amount": 0.00,
        "payment_history": {
          "times_30_days_late": 0,
          "times_60_days_late": 0,
          "times_90_days_late": 0,
          "times_120_plus_late": 0,
          "payment_pattern": "CCCCCCCCCCCCCCCCCCCCCCCC",
          "worst_rating": null,
          "worst_rating_date": null
        },
        "dti_treatment": {
          "include_in_dti": true,
          "dti_monthly_payment": 150.00,
          "exclusion_reason": null
        },
        "bureaus_reporting": ["EQUIFAX", "EXPERIAN", "TRANSUNION"]
      }
    ],
    "summary": {
      "total_count": 15,
      "open_count": 8,
      "closed_count": 7,
      "derogatory_count": 0,
      "total_balance": 125000.00,
      "total_monthly_payment": 2850.00,
      "included_in_dti_count": 12
    }
  }
}
```

---

### Download Credit Report PDF

Downloads the credit report as a PDF.

**Endpoint:** `GET /credit-reports/{credit_report_id}/pdf`

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `format` | string | summary | Report format (summary, full) |
| `mask_sensitive` | boolean | true | Mask SSN and account numbers |

**Response (200 OK):**
```http
Content-Type: application/pdf
Content-Disposition: attachment; filename="credit-report-880e8400-summary.pdf"
X-Document-Hash: sha256:abc123...
```

---

## Credit Supplement APIs

### Order Credit Supplement

Orders a credit supplement or rapid rescore.

**Endpoint:** `POST /credit-supplements`

**Required Permission:** `credit:supplement`

**Request Body:**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "original_credit_report_id": "880e8400-e29b-41d4-a716-446655440003",
  "supplement_type": "TRADELINE_UPDATE",
  "tradeline_id": "990e8400-e29b-41d4-a716-446655440005",
  "change_request": {
    "description": "Update balance and payment from recent statement",
    "creditor_name": "CHASE BANK USA",
    "account_number_last_4": "1234",
    "current_value": {
      "balance": 3500.00,
      "monthly_payment": 150.00
    },
    "requested_value": {
      "balance": 1200.00,
      "monthly_payment": 50.00
    }
  },
  "supporting_documents": [
    {
      "document_id": "bb0e8400-e29b-41d4-a716-446655440007",
      "document_type": "RECENT_STATEMENT",
      "description": "January 2024 credit card statement"
    }
  ],
  "creditor_contact": {
    "name": "Chase Credit Services",
    "phone": "1-800-555-0100",
    "fax": "1-800-555-0101"
  },
  "expected_score_improvement": 15,
  "callback_url": "https://los.example.com/webhooks/supplement-complete"
}
```

**Response (202 Accepted):**
```json
{
  "status": "success",
  "data": {
    "supplement_id": "cc0e8400-e29b-41d4-a716-446655440008",
    "request_id": "SUP-2024-001-DEF456",
    "status": "PENDING_DOCUMENTATION",
    "supplement_type": "TRADELINE_UPDATE",
    "estimated_completion_date": "2024-01-18",
    "cost_estimate": 35.00,
    "created_at": "2024-01-15T15:00:00Z"
  }
}
```

---

### Get Credit Supplement Status

**Endpoint:** `GET /credit-supplements/{supplement_id}`

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "supplement_id": "cc0e8400-e29b-41d4-a716-446655440008",
    "request_id": "SUP-2024-001-DEF456",
    "status": "COMPLETED",
    "supplement_type": "TRADELINE_UPDATE",
    "original_credit_report_id": "880e8400-e29b-41d4-a716-446655440003",
    "updated_credit_report_id": "dd0e8400-e29b-41d4-a716-446655440009",
    "change_request": {
      "creditor_name": "CHASE BANK USA",
      "field_changed": "balance",
      "old_value": 3500.00,
      "new_value": 1200.00,
      "verified": true
    },
    "score_impact": {
      "original_score": 745,
      "new_score": 758,
      "change": 13
    },
    "creditor_response": {
      "received_at": "2024-01-17T14:30:00Z",
      "verified": true,
      "notes": "Balance update confirmed per January statement"
    },
    "cost": {
      "amount": 35.00,
      "billed": true
    },
    "timeline": {
      "requested_at": "2024-01-15T15:00:00Z",
      "submitted_at": "2024-01-15T15:05:00Z",
      "creditor_contacted_at": "2024-01-16T09:00:00Z",
      "completed_at": "2024-01-17T14:45:00Z"
    }
  }
}
```

---

## Verification of Employment APIs

### Order VOE

Orders employment verification through The Work Number or manual process.

**Endpoint:** `POST /verifications/employment`

**Required Permission:** `verification:order`

**Request Body:**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "borrower_id": "660e8400-e29b-41d4-a716-446655440001",
  "employment_id": "ee0e8400-e29b-41d4-a716-446655440010",
  "vendor_preference": "THE_WORK_NUMBER",
  "verification_type": "AUTOMATED",
  "employee": {
    "ssn": "123-45-6789",
    "first_name": "John",
    "last_name": "Smith",
    "claimed_start_date": "2019-06-01",
    "claimed_title": "Software Engineer",
    "claimed_annual_salary": 95000.00
  },
  "employer": {
    "name": "Acme Technology Corporation",
    "ein": "12-3456789",
    "address": {
      "street": "100 Tech Drive",
      "city": "San Francisco",
      "state": "CA",
      "zip": "94105"
    },
    "phone": "415-555-0100",
    "hr_contact": {
      "name": "Sarah Johnson",
      "email": "hr@acmetech.com",
      "phone": "415-555-0101"
    }
  },
  "request_options": {
    "include_income": true,
    "include_historical": true,
    "include_probability": true,
    "historical_months": 24
  },
  "callback_url": "https://los.example.com/webhooks/voe-complete"
}
```

**Response (202 Accepted):**
```json
{
  "status": "success",
  "data": {
    "voe_request_id": "ff0e8400-e29b-41d4-a716-446655440011",
    "request_id": "VOE-2024-001-GHI789",
    "status": "ORDERED",
    "vendor_code": "THE_WORK_NUMBER",
    "verification_type": "AUTOMATED",
    "estimated_completion": "2024-01-15T16:00:00Z",
    "created_at": "2024-01-15T15:30:00Z"
  }
}
```

---

### Get VOE Results

**Endpoint:** `GET /verifications/employment/{voe_request_id}`

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "voe_request_id": "ff0e8400-e29b-41d4-a716-446655440011",
    "request_id": "VOE-2024-001-GHI789",
    "status": "COMPLETED",
    "result_status": "VERIFIED",
    "vendor_code": "THE_WORK_NUMBER",
    "verification_type": "AUTOMATED",
    "employer": {
      "name": "Acme Technology Corporation",
      "ein_masked": "XX-XXX6789",
      "verified": true
    },
    "employment": {
      "verified": true,
      "status": "ACTIVE",
      "start_date": "2019-06-03",
      "is_currently_employed": true,
      "job_title": "Senior Software Engineer",
      "department": "Engineering",
      "employment_type": "FULL_TIME"
    },
    "income": {
      "verified": true,
      "pay_frequency": "BI_WEEKLY",
      "base_pay": {
        "amount": 3653.85,
        "period": "BI_WEEKLY",
        "annual_equivalent": 95000.00
      },
      "ytd_gross": {
        "amount": 7307.70,
        "as_of_date": "2024-01-15"
      },
      "prior_year_income": {
        "year": 2023,
        "total": 93500.00
      },
      "total_annual_income": 95000.00
    },
    "probability_of_continued_employment": {
      "score": 95.5,
      "description": "HIGH - Strong indicators of continued employment"
    },
    "discrepancies": {
      "has_discrepancy": false,
      "details": []
    },
    "responder": {
      "source": "THE_WORK_NUMBER",
      "response_date": "2024-01-15"
    },
    "timeline": {
      "ordered_at": "2024-01-15T15:30:00Z",
      "completed_at": "2024-01-15T15:32:45Z",
      "processing_time_ms": 165000
    },
    "expires_at": "2024-04-15"
  }
}
```

---

## Verification of Income APIs

### Order VOI

Orders income verification through payroll or bank data.

**Endpoint:** `POST /verifications/income`

**Request Body:**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "borrower_id": "660e8400-e29b-41d4-a716-446655440001",
  "vendor_preference": "PLAID",
  "verification_type": "PAYROLL_DIRECT",
  "borrower": {
    "ssn": "123-45-6789",
    "first_name": "John",
    "last_name": "Smith",
    "email": "john.smith@email.com"
  },
  "request_options": {
    "income_period_months": 24,
    "include_ytd": true,
    "include_w2": true,
    "include_paystubs": true,
    "source_types": ["PAYROLL", "BANK"]
  },
  "consumer_authorization": {
    "send_invite": true,
    "invite_method": "EMAIL",
    "expiration_hours": 72
  },
  "callback_url": "https://los.example.com/webhooks/voi-complete"
}
```

**Response (202 Accepted):**
```json
{
  "status": "success",
  "data": {
    "voi_request_id": "110e8400-e29b-41d4-a716-446655440012",
    "request_id": "VOI-2024-001-JKL012",
    "status": "AWAITING_CONSUMER",
    "vendor_code": "PLAID",
    "consumer_authorization": {
      "required": true,
      "invite_sent": true,
      "invite_sent_at": "2024-01-15T16:00:00Z",
      "invite_expires_at": "2024-01-18T16:00:00Z",
      "consumer_portal_url": "https://link.plaid.com/auth/abc123"
    },
    "created_at": "2024-01-15T16:00:00Z"
  }
}
```

---

### Get VOI Results

**Endpoint:** `GET /verifications/income/{voi_request_id}`

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "voi_request_id": "110e8400-e29b-41d4-a716-446655440012",
    "request_id": "VOI-2024-001-JKL012",
    "status": "COMPLETED",
    "result_status": "VERIFIED",
    "confidence": {
      "score": 92.5,
      "level": "HIGH"
    },
    "income_summary": {
      "verified_monthly_income": 7916.67,
      "verified_annual_income": 95000.00,
      "income_trend": "STABLE",
      "income_stability_score": 94.0
    },
    "income_breakdown": {
      "base_income_monthly": 7916.67,
      "overtime_income_monthly": 0.00,
      "bonus_income_monthly": 0.00,
      "commission_income_monthly": 0.00,
      "other_income_monthly": 0.00
    },
    "income_sources": [
      {
        "source_type": "PAYROLL",
        "employer_name": "Acme Technology Corporation",
        "pay_frequency": "BI_WEEKLY",
        "monthly_income": 7916.67,
        "most_recent_pay_date": "2024-01-12",
        "most_recent_pay_amount": 3653.85,
        "is_current": true
      }
    ],
    "year_over_year": {
      "current_year": {
        "year": 2024,
        "ytd_income": 7307.70,
        "projected_annual": 95000.00
      },
      "prior_year": {
        "year": 2023,
        "total_income": 93500.00
      },
      "two_years_prior": {
        "year": 2022,
        "total_income": 88000.00
      }
    },
    "documents_verified": {
      "w2_verified": true,
      "w2_years": [2022, 2023],
      "paystubs_verified": true,
      "paystub_count": 4,
      "paystub_period": {
        "start": "2023-11-15",
        "end": "2024-01-12"
      }
    },
    "discrepancies": {
      "has_discrepancy": false,
      "stated_income": 95000.00,
      "variance_pct": 0.0
    },
    "timeline": {
      "ordered_at": "2024-01-15T16:00:00Z",
      "consumer_authorized_at": "2024-01-15T18:30:00Z",
      "completed_at": "2024-01-15T18:35:00Z"
    },
    "expires_at": "2024-04-15"
  }
}
```

---

## Verification of Assets APIs

### Order VOA

Orders asset verification through Plaid or Finicity.

**Endpoint:** `POST /verifications/assets`

**Request Body:**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "borrower_id": "660e8400-e29b-41d4-a716-446655440001",
  "vendor_preference": "PLAID",
  "borrower": {
    "first_name": "John",
    "last_name": "Smith",
    "email": "john.smith@email.com"
  },
  "request_options": {
    "statement_period_days": 60,
    "include_checking": true,
    "include_savings": true,
    "include_investments": true,
    "include_retirement": true
  },
  "consumer_authorization": {
    "send_invite": true,
    "invite_method": "EMAIL",
    "expiration_hours": 48
  },
  "callback_url": "https://los.example.com/webhooks/voa-complete"
}
```

**Response (202 Accepted):**
```json
{
  "status": "success",
  "data": {
    "voa_request_id": "220e8400-e29b-41d4-a716-446655440013",
    "request_id": "VOA-2024-001-MNO345",
    "status": "AWAITING_CONSUMER",
    "vendor_code": "PLAID",
    "consumer_authorization": {
      "required": true,
      "plaid_link_url": "https://link.plaid.com/auth/def456",
      "invite_sent": true,
      "invite_expires_at": "2024-01-17T16:30:00Z"
    },
    "created_at": "2024-01-15T16:30:00Z"
  }
}
```

---

### Get VOA Results

**Endpoint:** `GET /verifications/assets/{voa_request_id}`

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "voa_request_id": "220e8400-e29b-41d4-a716-446655440013",
    "request_id": "VOA-2024-001-MNO345",
    "status": "COMPLETED",
    "result_status": "VERIFIED",
    "asset_summary": {
      "total_verified_assets": 185000.00,
      "total_liquid_assets": 85000.00,
      "total_retirement_assets": 75000.00,
      "total_investment_assets": 25000.00
    },
    "account_summary": {
      "accounts_verified": 5,
      "checking_accounts": 2,
      "savings_accounts": 1,
      "investment_accounts": 1,
      "retirement_accounts": 1
    },
    "verified_accounts": [
      {
        "institution_name": "Chase Bank",
        "account_type": "CHECKING",
        "account_mask": "****5678",
        "current_balance": 15000.00,
        "available_balance": 14500.00,
        "average_balance_60_day": 12500.00,
        "is_owner_verified": true,
        "owner_name_matched": true
      },
      {
        "institution_name": "Chase Bank",
        "account_type": "SAVINGS",
        "account_mask": "****9012",
        "current_balance": 45000.00,
        "available_balance": 45000.00,
        "average_balance_60_day": 43000.00,
        "is_owner_verified": true,
        "owner_name_matched": true
      },
      {
        "institution_name": "Fidelity",
        "account_type": "BROKERAGE",
        "account_mask": "****3456",
        "current_balance": 25000.00,
        "is_owner_verified": true,
        "owner_name_matched": true
      },
      {
        "institution_name": "Fidelity",
        "account_type": "401K",
        "account_mask": "****7890",
        "current_balance": 75000.00,
        "is_owner_verified": true,
        "owner_name_matched": true,
        "is_retirement": true
      },
      {
        "institution_name": "Chase Bank",
        "account_type": "CHECKING",
        "account_mask": "****1111",
        "current_balance": 25000.00,
        "available_balance": 25000.00,
        "average_balance_60_day": 24000.00,
        "is_owner_verified": true,
        "owner_name_matched": true
      }
    ],
    "large_deposit_analysis": {
      "large_deposits_detected": 2,
      "large_deposit_total": 12000.00,
      "large_deposits": [
        {
          "date": "2024-01-05",
          "amount": 7000.00,
          "description": "ACH DEPOSIT - ACME TECH PAYROLL",
          "classification": "PAYROLL",
          "explanation_needed": false
        },
        {
          "date": "2023-12-20",
          "amount": 5000.00,
          "description": "WIRE TRANSFER",
          "classification": "UNKNOWN",
          "explanation_needed": true
        }
      ]
    },
    "transaction_analysis": {
      "average_monthly_deposits": 8500.00,
      "average_monthly_withdrawals": 6200.00,
      "nsf_overdraft_count": 0,
      "nsf_last_occurrence": null
    },
    "fraud_indicators": {
      "risk_score": 5.2,
      "risk_level": "LOW",
      "identity_match_score": 98.5,
      "flags": []
    },
    "statement_period": {
      "start": "2023-11-15",
      "end": "2024-01-15",
      "days_of_history": 62
    },
    "timeline": {
      "ordered_at": "2024-01-15T16:30:00Z",
      "consumer_authorized_at": "2024-01-15T19:00:00Z",
      "institutions_linked": 2,
      "completed_at": "2024-01-15T19:05:00Z"
    },
    "expires_at": "2024-04-15"
  }
}
```

---

## AUS Submission APIs

### Submit to AUS (DU/LPA)

Submits loan data to Desktop Underwriter or Loan Product Advisor.

**Endpoint:** `POST /aus/submissions`

**Required Permission:** `aus:submit`

**Request Body:**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "aus_system": "DU",
  "submission_type": "INITIAL",
  "credit_report_id": "880e8400-e29b-41d4-a716-446655440003",
  "loan_data": {
    "mismo_version": "3.4",
    "loan_purpose": "PURCHASE",
    "loan_amount": 400000.00,
    "property_value": 500000.00,
    "property_type": "SINGLE_FAMILY",
    "property_usage": "PRIMARY_RESIDENCE",
    "property_address": {
      "street": "789 New Home Lane",
      "city": "Springfield",
      "state": "IL",
      "zip": "62702"
    },
    "loan_terms": {
      "loan_type": "CONVENTIONAL",
      "amortization_type": "FIXED",
      "term_months": 360,
      "interest_rate": 6.75,
      "ltv": 80.00,
      "cltv": 80.00
    }
  },
  "borrowers": [
    {
      "borrower_id": "660e8400-e29b-41d4-a716-446655440001",
      "position": "PRIMARY",
      "include_income": true,
      "include_assets": true
    }
  ],
  "du_specific": {
    "lender_id": "LENDER123",
    "case_file_id": null,
    "refi_plus_eligible": false
  },
  "submission_options": {
    "include_pricing": true,
    "include_relief_refinance": false
  },
  "callback_url": "https://los.example.com/webhooks/aus-complete"
}
```

**Response (202 Accepted):**
```json
{
  "status": "success",
  "data": {
    "submission_id": "330e8400-e29b-41d4-a716-446655440014",
    "aus_system": "DU",
    "submission_type": "INITIAL",
    "submission_number": 1,
    "status": "SUBMITTED",
    "du_case_file_id": "1234567890",
    "estimated_completion": "2024-01-15T17:02:00Z",
    "pre_submission_warnings": [
      {
        "code": "W001",
        "message": "Borrower employment less than 2 years - additional documentation may be required"
      }
    ],
    "created_at": "2024-01-15T17:00:00Z"
  }
}
```

---

### Get AUS Results

**Endpoint:** `GET /aus/submissions/{submission_id}/results`

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "submission_id": "330e8400-e29b-41d4-a716-446655440014",
    "result_id": "DU-RESULT-ABC123",
    "aus_system": "DU",
    "submission_number": 1,
    "recommendation": "APPROVE_ELIGIBLE",
    "recommendation_description": "Approve/Eligible - The loan is eligible for delivery to Fannie Mae",
    "risk_assessment": {
      "risk_class": "ACCEPT",
      "description": "Low risk loan with strong credit profile"
    },
    "eligibility": {
      "fannie_eligible": true,
      "freddie_eligible": null,
      "ineligibility_reasons": []
    },
    "evaluated_ratios": {
      "ltv": 80.00,
      "cltv": 80.00,
      "front_end_dti": 28.50,
      "back_end_dti": 36.25,
      "credit_score": 745,
      "reserves_months": 6.5
    },
    "income_analysis": {
      "total_qualifying_income": 7916.67,
      "income_sources": [
        {
          "type": "BASE_EMPLOYMENT",
          "employer": "Acme Technology Corporation",
          "monthly_amount": 7916.67,
          "used_for_qualifying": true
        }
      ]
    },
    "documentation_requirements": {
      "documentation_level": "DU_FINDINGS",
      "waivers": [
        {
          "type": "INCOME",
          "description": "Income documentation waiver eligible based on risk assessment"
        }
      ]
    },
    "collateral_assessment": {
      "rep_warranty_level": "STANDARD",
      "appraisal_waiver_eligible": true,
      "appraisal_waiver_type": "VALUE_ACCEPTANCE",
      "appraisal_waiver_message": "Property eligible for Value Acceptance (Appraisal Waiver)"
    },
    "findings_summary": {
      "total_findings": 8,
      "critical_findings": 0,
      "conditions_prior_to_doc": 3,
      "conditions_prior_to_funding": 2,
      "messages": 3
    },
    "timeline": {
      "submitted_at": "2024-01-15T17:00:00Z",
      "completed_at": "2024-01-15T17:01:45Z",
      "processing_time_ms": 105000
    }
  }
}
```

---

### Get AUS Findings

**Endpoint:** `GET /aus/submissions/{submission_id}/findings`

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `severity` | string | all | Filter by severity |
| `finding_type` | string | all | Filter by type |
| `is_cleared` | boolean | all | Filter by cleared status |
| `category` | string | all | Filter by category |

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "submission_id": "330e8400-e29b-41d4-a716-446655440014",
    "findings": [
      {
        "id": "440e8400-e29b-41d4-a716-446655440015",
        "finding_code": "0028",
        "finding_type": "CONDITION",
        "severity": "MEDIUM",
        "category": "INCOME",
        "description": "Provide evidence of receipt of income from Base Employment income.",
        "detail": "Paystub covering the most recent 30-day period showing year-to-date earnings.",
        "timing": {
          "is_prior_to_doc": true,
          "is_prior_to_funding": false,
          "is_prior_to_purchase": false
        },
        "associated_borrower_id": "660e8400-e29b-41d4-a716-446655440001",
        "resolution": {
          "is_cleared": false,
          "cleared_at": null,
          "cleared_by": null,
          "notes": null
        },
        "display_order": 1
      },
      {
        "id": "550e8400-e29b-41d4-a716-446655440016",
        "finding_code": "0035",
        "finding_type": "CONDITION",
        "severity": "MEDIUM",
        "category": "ASSETS",
        "description": "Verify sufficient funds to close.",
        "detail": "Bank statements for the most recent 2 months for all accounts used for funds to close.",
        "timing": {
          "is_prior_to_doc": true,
          "is_prior_to_funding": false,
          "is_prior_to_purchase": false
        },
        "resolution": {
          "is_cleared": false
        },
        "display_order": 2
      },
      {
        "id": "660e8400-e29b-41d4-a716-446655440017",
        "finding_code": "0199",
        "finding_type": "MESSAGE",
        "severity": "INFO",
        "category": "COLLATERAL",
        "description": "Appraisal Waiver Offered",
        "detail": "This loan is eligible for an appraisal waiver through DU Property Inspection Waiver (PIW).",
        "timing": {
          "is_prior_to_doc": false,
          "is_prior_to_funding": false,
          "is_prior_to_purchase": false
        },
        "display_order": 6
      }
    ],
    "summary": {
      "total": 8,
      "by_severity": {
        "CRITICAL": 0,
        "HIGH": 0,
        "MEDIUM": 5,
        "LOW": 0,
        "INFO": 3
      },
      "by_type": {
        "CONDITION": 5,
        "MESSAGE": 3,
        "WARNING": 0
      },
      "cleared": 0,
      "uncleared": 5
    }
  }
}
```

---

### Clear AUS Finding

Marks a finding as cleared with documentation.

**Endpoint:** `PUT /aus/findings/{finding_id}/clear`

**Request Body:**
```json
{
  "cleared_notes": "Paystub received and verified, covers 30-day period with YTD earnings",
  "clearing_document_ids": [
    "770e8400-e29b-41d4-a716-446655440018"
  ]
}
```

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "finding_id": "440e8400-e29b-41d4-a716-446655440015",
    "is_cleared": true,
    "cleared_at": "2024-01-16T10:00:00Z",
    "cleared_by": "user@example.com",
    "cleared_notes": "Paystub received and verified, covers 30-day period with YTD earnings"
  }
}
```

---

## Tax Transcript APIs

### Order Tax Transcripts

Orders IRS tax transcripts via 4506-C.

**Endpoint:** `POST /tax-transcripts`

**Required Permission:** `tax:order`

**Request Body:**
```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440000",
  "borrower_id": "660e8400-e29b-41d4-a716-446655440001",
  "vendor_preference": "CORELOGIC",
  "transcript_type": "RETURN_TRANSCRIPT",
  "tax_years": [2022, 2023],
  "taxpayer": {
    "ssn": "123-45-6789",
    "first_name": "John",
    "last_name": "Smith",
    "current_address": {
      "street": "123 Main Street",
      "city": "Springfield",
      "state": "IL",
      "zip": "62701"
    },
    "filing_address": {
      "street": "123 Main Street",
      "city": "Springfield",
      "state": "IL",
      "zip": "62701"
    }
  },
  "is_joint_return": false,
  "form_4506c": {
    "signature_required": true,
    "signature_method": "ELECTRONIC"
  },
  "callback_url": "https://los.example.com/webhooks/tax-complete"
}
```

**Response (202 Accepted):**
```json
{
  "status": "success",
  "data": {
    "request_id": "880e8400-e29b-41d4-a716-446655440019",
    "tracking_id": "TAX-2024-001-PQR678",
    "status": "PENDING_SIGNATURE",
    "transcript_type": "RETURN_TRANSCRIPT",
    "tax_years_requested": [2022, 2023],
    "form_4506c": {
      "signature_required": true,
      "signature_url": "https://esign.example.com/sign/abc123",
      "signature_expires_at": "2024-01-22T17:00:00Z"
    },
    "estimated_completion_date": "2024-01-25",
    "created_at": "2024-01-15T17:00:00Z"
  }
}
```

---

### Get Tax Transcript Results

**Endpoint:** `GET /tax-transcripts/{request_id}`

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "request_id": "880e8400-e29b-41d4-a716-446655440019",
    "tracking_id": "TAX-2024-001-PQR678",
    "status": "COMPLETED",
    "transcript_type": "RETURN_TRANSCRIPT",
    "taxpayer": {
      "ssn_masked": "XXX-XX-6789",
      "name": "John Smith"
    },
    "tax_years": [
      {
        "year": 2023,
        "result_status": "RECEIVED",
        "transcript_date": "2024-01-20",
        "filing_status": "SINGLE",
        "income": {
          "wages_salaries_tips": 93500.00,
          "taxable_interest": 450.00,
          "ordinary_dividends": 200.00,
          "total_income": 94150.00,
          "adjusted_gross_income": 91650.00,
          "taxable_income": 77650.00
        },
        "w2_employers": [
          {
            "employer_name": "ACME TECHNOLOGY CORP",
            "wages": 93500.00
          }
        ],
        "comparison": {
          "application_income": 95000.00,
          "variance": -1500.00,
          "variance_pct": -1.58,
          "income_matches": true
        },
        "flags": {
          "has_amended_return": false,
          "has_balance_due": false
        }
      },
      {
        "year": 2022,
        "result_status": "RECEIVED",
        "transcript_date": "2024-01-20",
        "filing_status": "SINGLE",
        "income": {
          "wages_salaries_tips": 88000.00,
          "taxable_interest": 380.00,
          "total_income": 88380.00,
          "adjusted_gross_income": 85880.00,
          "taxable_income": 71880.00
        },
        "comparison": {
          "income_matches": true
        },
        "flags": {
          "has_amended_return": false,
          "has_balance_due": false
        }
      }
    ],
    "analysis": {
      "income_trend": "INCREASING",
      "average_annual_income": 90765.00,
      "all_years_consistent": true
    },
    "timeline": {
      "ordered_at": "2024-01-15T17:00:00Z",
      "4506c_signed_at": "2024-01-16T09:00:00Z",
      "submitted_to_irs_at": "2024-01-16T09:15:00Z",
      "completed_at": "2024-01-20T14:00:00Z"
    },
    "expires_at": "2024-07-20"
  }
}
```

---

## Fraud Alert APIs

### List Fraud Alerts

**Endpoint:** `GET /loans/{loan_id}/fraud-alerts`

**Query Parameters:**
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `status` | string | all | Filter by status |
| `severity` | string | all | Filter by severity |
| `alert_type` | string | all | Filter by alert type |

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "alerts": [
      {
        "id": "990e8400-e29b-41d4-a716-446655440020",
        "loan_id": "550e8400-e29b-41d4-a716-446655440000",
        "borrower_id": "660e8400-e29b-41d4-a716-446655440001",
        "source_type": "VOA",
        "alert_type": "UNDISCLOSED_DEPOSITS",
        "severity": "MEDIUM",
        "status": "NEW",
        "alert_title": "Large Unexplained Deposit Detected",
        "alert_description": "A deposit of $5,000.00 was detected on 2023-12-20 that does not match known income sources",
        "details": {
          "deposit_date": "2023-12-20",
          "deposit_amount": 5000.00,
          "account": "Chase Checking ****5678",
          "description": "WIRE TRANSFER"
        },
        "created_at": "2024-01-15T19:05:00Z"
      }
    ],
    "summary": {
      "total_alerts": 1,
      "by_severity": {
        "CRITICAL": 0,
        "HIGH": 0,
        "MEDIUM": 1,
        "LOW": 0,
        "INFO": 0
      },
      "unresolved": 1
    }
  }
}
```

---

### Update Fraud Alert

**Endpoint:** `PUT /fraud-alerts/{alert_id}`

**Request Body:**
```json
{
  "status": "CLEARED",
  "resolution_notes": "Deposit verified as gift from parents. Gift letter obtained and documented.",
  "resolution_document_ids": [
    "aa0e8400-e29b-41d4-a716-446655440021"
  ]
}
```

**Response (200 OK):**
```json
{
  "status": "success",
  "data": {
    "id": "990e8400-e29b-41d4-a716-446655440020",
    "status": "CLEARED",
    "resolution_notes": "Deposit verified as gift from parents. Gift letter obtained and documented.",
    "resolved_at": "2024-01-16T11:00:00Z",
    "resolved_by": "user@example.com"
  }
}
```

---

## Webhooks

### Webhook Events

| Event | Description |
|-------|-------------|
| `credit_report.completed` | Credit report received and parsed |
| `credit_report.failed` | Credit report order failed |
| `credit_supplement.completed` | Credit supplement completed |
| `voe.completed` | VOE verification completed |
| `voi.completed` | VOI verification completed |
| `voi.consumer_authorized` | Consumer completed VOI authorization |
| `voa.completed` | VOA verification completed |
| `voa.consumer_authorized` | Consumer completed VOA authorization |
| `aus.completed` | AUS submission completed |
| `aus.error` | AUS submission error |
| `tax_transcript.completed` | Tax transcript received |
| `tax_transcript.4506c_signed` | 4506-C form signed |
| `fraud_alert.created` | New fraud alert detected |

### Webhook Payload Structure

```json
{
  "event_type": "credit_report.completed",
  "event_id": "evt_abc123",
  "timestamp": "2024-01-15T10:32:15Z",
  "data": {
    "credit_report_id": "880e8400-e29b-41d4-a716-446655440003",
    "loan_id": "550e8400-e29b-41d4-a716-446655440000",
    "borrower_id": "660e8400-e29b-41d4-a716-446655440001",
    "status": "PARSED",
    "representative_score": 745
  },
  "links": {
    "resource": "/api/v1/credit-verification/credit-reports/880e8400-e29b-41d4-a716-446655440003"
  }
}
```

### Webhook Security

- HMAC-SHA256 signature in `X-Webhook-Signature` header
- Timestamp validation to prevent replay attacks
- TLS 1.2+ required for webhook endpoints
- Retry with exponential backoff (1, 2, 4, 8, 16 minutes)

---

## Error Handling

### Error Response Format

```json
{
  "status": "error",
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      "field": "field_name",
      "reason": "Specific reason for error"
    },
    "request_id": "req_abc123",
    "documentation_url": "https://docs.los.example.com/errors/ERROR_CODE"
  }
}
```

### Common Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `INVALID_REQUEST` | 400 | Malformed request body |
| `MISSING_REQUIRED_FIELD` | 400 | Required field not provided |
| `INVALID_SSN` | 400 | SSN validation failed |
| `MISSING_AUTHORIZATION` | 400 | Credit authorization not provided |
| `UNAUTHORIZED` | 401 | Invalid or expired token |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `RESOURCE_NOT_FOUND` | 404 | Requested resource not found |
| `DUPLICATE_REQUEST` | 409 | Duplicate operation detected |
| `CREDIT_REPORT_EXPIRED` | 410 | Credit report has expired |
| `VENDOR_ERROR` | 502 | External vendor returned error |
| `VENDOR_TIMEOUT` | 504 | External vendor timeout |
| `RATE_LIMIT_EXCEEDED` | 429 | Too many requests |

---

## MISMO Data Formats

### Credit Report MISMO 3.4 Request

```xml
<?xml version="1.0" encoding="UTF-8"?>
<MESSAGE xmlns="http://www.mismo.org/residential/2009/schemas">
  <ABOUT_VERSIONS>
    <ABOUT_VERSION>
      <DataVersionIdentifier>3.4</DataVersionIdentifier>
    </ABOUT_VERSION>
  </ABOUT_VERSIONS>
  <DEAL_SETS>
    <DEAL_SET>
      <DEALS>
        <DEAL>
          <PARTIES>
            <PARTY SequenceNumber="1">
              <INDIVIDUAL>
                <NAME>
                  <FirstName>John</FirstName>
                  <MiddleName>William</MiddleName>
                  <LastName>Smith</LastName>
                </NAME>
              </INDIVIDUAL>
              <ROLES>
                <ROLE>
                  <BORROWER>
                    <BORROWER_DETAIL>
                      <BorrowerBirthDate>1985-06-15</BorrowerBirthDate>
                    </BORROWER_DETAIL>
                  </BORROWER>
                  <ROLE_DETAIL>
                    <PartyRoleType>Borrower</PartyRoleType>
                  </ROLE_DETAIL>
                </ROLE>
              </ROLES>
              <TAXPAYER_IDENTIFIERS>
                <TAXPAYER_IDENTIFIER>
                  <TaxpayerIdentifierType>SocialSecurityNumber</TaxpayerIdentifierType>
                  <TaxpayerIdentifierValue>123456789</TaxpayerIdentifierValue>
                </TAXPAYER_IDENTIFIER>
              </TAXPAYER_IDENTIFIERS>
              <ADDRESSES>
                <ADDRESS>
                  <AddressLineText>123 Main Street Apt 4B</AddressLineText>
                  <CityName>Springfield</CityName>
                  <StateCode>IL</StateCode>
                  <PostalCode>62701</PostalCode>
                  <AddressType>Current</AddressType>
                </ADDRESS>
              </ADDRESSES>
            </PARTY>
          </PARTIES>
          <SERVICES>
            <SERVICE>
              <CREDIT>
                <CREDIT_REQUEST>
                  <CREDIT_REQUEST_DATAS>
                    <CREDIT_REQUEST_DATA>
                      <CREDIT_REPOSITORY_INCLUDED>
                        <CreditRepositoryIncludedEquifaxIndicator>true</CreditRepositoryIncludedEquifaxIndicator>
                        <CreditRepositoryIncludedExperianIndicator>true</CreditRepositoryIncludedExperianIndicator>
                        <CreditRepositoryIncludedTransUnionIndicator>true</CreditRepositoryIncludedTransUnionIndicator>
                      </CREDIT_REPOSITORY_INCLUDED>
                      <CreditReportRequestActionType>Submit</CreditReportRequestActionType>
                      <CreditRequestType>Individual</CreditRequestType>
                    </CREDIT_REQUEST_DATA>
                  </CREDIT_REQUEST_DATAS>
                </CREDIT_REQUEST>
              </CREDIT>
              <SERVICE_PRODUCT>
                <SERVICE_PRODUCT_REQUEST>
                  <SERVICE_PRODUCT_DETAIL>
                    <ServiceProductDescription>Merge</ServiceProductDescription>
                  </SERVICE_PRODUCT_DETAIL>
                </SERVICE_PRODUCT_REQUEST>
              </SERVICE_PRODUCT>
            </SERVICE>
          </SERVICES>
        </DEAL>
      </DEALS>
    </DEAL_SET>
  </DEAL_SETS>
</MESSAGE>
```

### DU Submission MISMO 3.4 (Excerpt)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<MESSAGE xmlns="http://www.mismo.org/residential/2009/schemas"
         xmlns:DU="http://www.fanniemae.com/xmlschemas/du">
  <ABOUT_VERSIONS>
    <ABOUT_VERSION>
      <DataVersionIdentifier>3.4</DataVersionIdentifier>
    </ABOUT_VERSION>
  </ABOUT_VERSIONS>
  <DEAL_SETS>
    <DEAL_SET>
      <DEALS>
        <DEAL>
          <LOANS>
            <LOAN>
              <LOAN_DETAIL>
                <LoanPurposeType>Purchase</LoanPurposeType>
              </LOAN_DETAIL>
              <TERMS_OF_LOAN>
                <BaseLoanAmount>400000.00</BaseLoanAmount>
                <LoanAmortizationType>Fixed</LoanAmortizationType>
                <LoanAmortizationPeriodCount>360</LoanAmortizationPeriodCount>
                <NoteRatePercent>6.750</NoteRatePercent>
              </TERMS_OF_LOAN>
              <LOAN_PRODUCT>
                <LOAN_PRODUCT_DETAIL>
                  <LoanProductType>Conventional</LoanProductType>
                </LOAN_PRODUCT_DETAIL>
              </LOAN_PRODUCT>
            </LOAN>
          </LOANS>
          <COLLATERALS>
            <COLLATERAL>
              <SUBJECT_PROPERTY>
                <ADDRESS>
                  <AddressLineText>789 New Home Lane</AddressLineText>
                  <CityName>Springfield</CityName>
                  <StateCode>IL</StateCode>
                  <PostalCode>62702</PostalCode>
                </ADDRESS>
                <PROPERTY_DETAIL>
                  <PropertyEstimatedValueAmount>500000.00</PropertyEstimatedValueAmount>
                  <PropertyUsageType>PrimaryResidence</PropertyUsageType>
                </PROPERTY_DETAIL>
              </SUBJECT_PROPERTY>
            </COLLATERAL>
          </COLLATERALS>
          <!-- Additional elements omitted for brevity -->
        </DEAL>
      </DEALS>
    </DEAL_SET>
  </DEAL_SETS>
</MESSAGE>
```

---

## Rate Limits

| Endpoint Category | Rate Limit | Window |
|-------------------|------------|--------|
| Credit Report Orders | 100/hour | Per tenant |
| Credit Report Reads | 1000/hour | Per tenant |
| Verification Orders | 200/hour | Per tenant |
| AUS Submissions | 100/hour | Per tenant |
| Tax Transcript Orders | 50/hour | Per tenant |
| General Read APIs | 5000/hour | Per tenant |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025-01-15 | Initial API specification |
