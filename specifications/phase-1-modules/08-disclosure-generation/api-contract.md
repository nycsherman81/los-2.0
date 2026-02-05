# Module 08: Disclosure & Document Generation - API Contract

## Overview

This document defines the complete REST API contract for the Disclosure & Document Generation module. All endpoints support TRID-compliant disclosure generation, state-specific disclosures, and custom document management.

## Base URL

```
Production: https://api.los.example.com/v1
Staging: https://api.staging.los.example.com/v1
Development: https://api.dev.los.example.com/v1
```

## Authentication

All endpoints require OAuth 2.0 Bearer token authentication.

```http
Authorization: Bearer {access_token}
X-Tenant-ID: {tenant_id}
X-Correlation-ID: {correlation_id}
```

## Common Headers

| Header | Required | Description |
|--------|----------|-------------|
| Authorization | Yes | Bearer token |
| X-Tenant-ID | Yes | Tenant identifier |
| X-Correlation-ID | Yes | Request tracking ID |
| X-User-ID | Yes | Acting user ID |
| Content-Type | Yes | application/json |
| Accept | No | application/json (default) |
| X-Idempotency-Key | Conditional | Required for POST operations |

## API Versioning

API version is included in the URL path. Current version: `v1`

---

## Disclosure Package Endpoints

### Generate Initial Disclosure Package

Creates a new disclosure package (LE, CD, or state disclosures).

```http
POST /disclosures/packages
```

#### Request Body

```json
{
  "loan_id": "uuid",
  "disclosure_type": "loan_estimate",
  "trigger_event": "application_received",
  "trigger_date": "2024-01-15",
  "trigger_description": "Borrower submitted complete application",
  "options": {
    "include_state_disclosures": true,
    "auto_deliver": false,
    "delivery_method": "email",
    "recipients": [
      {
        "type": "borrower",
        "borrower_id": "uuid",
        "delivery_method": "email",
        "email": "borrower@email.com"
      },
      {
        "type": "co_borrower",
        "borrower_id": "uuid",
        "delivery_method": "email",
        "email": "coborrower@email.com"
      }
    ],
    "language": "en",
    "secondary_language": "es",
    "generate_async": true
  },
  "data_overrides": {
    "lender_contact_name": "John Smith",
    "lender_contact_phone": "555-123-4567"
  },
  "metadata": {
    "source_system": "loan_origination",
    "request_reference": "REQ-12345"
  }
}
```

#### Request Schema

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| loan_id | UUID | Yes | Loan identifier |
| disclosure_type | string | Yes | Type: loan_estimate, closing_disclosure, intent_to_proceed, state_disclosure_package |
| trigger_event | string | Yes | Event triggering disclosure |
| trigger_date | date | Yes | Date of trigger event |
| trigger_description | string | No | Description of trigger |
| options.include_state_disclosures | boolean | No | Include applicable state disclosures (default: true) |
| options.auto_deliver | boolean | No | Auto-deliver upon generation (default: false) |
| options.delivery_method | string | No | Default delivery method |
| options.recipients | array | No | Delivery recipients |
| options.language | string | No | Primary language (default: en) |
| options.secondary_language | string | No | Secondary language for bilingual |
| options.generate_async | boolean | No | Async generation (default: true) |
| data_overrides | object | No | Override loan data values |
| metadata | object | No | Custom metadata |

#### Response (201 Created)

```json
{
  "success": true,
  "data": {
    "package": {
      "id": "uuid",
      "loan_id": "uuid",
      "package_number": "LN-2024-001234-LE-001",
      "disclosure_type": "loan_estimate",
      "sequence_number": 1,
      "is_initial": true,
      "status": "generating",
      "compliance_status": "pending",
      "trigger_event": "application_received",
      "trigger_date": "2024-01-15",
      "disclosure_due_date": "2024-01-18",
      "waiting_period_end_date": "2024-01-22",
      "financial_summary": {
        "loan_amount": 350000.00,
        "interest_rate": 6.875,
        "apr": 7.125,
        "total_interest_cost": 456789.12,
        "total_closing_costs": 12500.00,
        "cash_to_close": 42500.00,
        "monthly_payment": 2298.45
      },
      "documents": [
        {
          "id": "uuid",
          "document_type": "loan_estimate",
          "document_code": "LE-CFPB",
          "status": "generating",
          "generation_status": "in_progress"
        }
      ],
      "state_disclosures": [
        {
          "id": "uuid",
          "state_code": "CA",
          "disclosure_name": "California Finance Lenders Law Disclosure",
          "status": "pending"
        }
      ],
      "created_at": "2024-01-15T10:30:00Z",
      "created_by": "uuid"
    },
    "generation_job": {
      "job_id": "uuid",
      "status": "processing",
      "estimated_completion_seconds": 30
    }
  },
  "metadata": {
    "request_id": "uuid",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

### Generate Revised Disclosure

Creates a revised disclosure package with changed circumstance tracking.

```http
POST /disclosures/packages/{package_id}/revise
```

#### Request Body

```json
{
  "change_reason": {
    "change_category": "changed_circumstance",
    "change_type": "rate_lock_extension",
    "trigger_event": "rate_lock_expired",
    "trigger_date": "2024-01-25",
    "trigger_description": "Original rate lock expired, borrower requested extension at higher rate",
    "borrower_requested": false,
    "documentation_references": ["doc-uuid-1", "doc-uuid-2"]
  },
  "changed_values": {
    "interest_rate": {
      "original": 6.875,
      "new": 7.125
    },
    "fees": {
      "lock_extension_fee": {
        "original": 0,
        "new": 750.00
      }
    }
  },
  "options": {
    "auto_approve": false,
    "auto_deliver": false,
    "delivery_method": "email",
    "recipients": [
      {
        "type": "borrower",
        "borrower_id": "uuid",
        "email": "borrower@email.com"
      }
    ]
  },
  "notes": "Rate lock extended for additional 15 days"
}
```

#### Response (201 Created)

```json
{
  "success": true,
  "data": {
    "revised_package": {
      "id": "uuid",
      "loan_id": "uuid",
      "package_number": "LN-2024-001234-LE-002",
      "disclosure_type": "loan_estimate",
      "sequence_number": 2,
      "is_initial": false,
      "revision_type": "changed_circumstance",
      "original_package_id": "uuid",
      "status": "pending_review",
      "change_reason": {
        "id": "uuid",
        "change_category": "changed_circumstance",
        "change_type": "rate_lock_extension",
        "is_valid_change_circumstance": true,
        "regulatory_category": "rate_lock_expired",
        "trigger_date": "2024-01-25",
        "redisclosure_deadline": "2024-01-28",
        "documentation_required": true,
        "documentation_provided": true
      },
      "disclosure_due_date": "2024-01-28",
      "tolerance_impact": {
        "category_impacted": "zero_tolerance",
        "impact_amount": 750.00,
        "cure_required": false
      },
      "comparison": {
        "original_values": {
          "interest_rate": 6.875,
          "apr": 7.125,
          "monthly_payment": 2298.45,
          "total_closing_costs": 12500.00
        },
        "new_values": {
          "interest_rate": 7.125,
          "apr": 7.385,
          "monthly_payment": 2358.12,
          "total_closing_costs": 13250.00
        }
      }
    },
    "requires_approval": true,
    "approval_reasons": [
      "Fee increase exceeds standard threshold",
      "Rate change requires compliance review"
    ]
  }
}
```

### Generate Closing Disclosure

Creates Closing Disclosure package.

```http
POST /disclosures/packages/closing-disclosure
```

#### Request Body

```json
{
  "loan_id": "uuid",
  "closing_date": "2024-02-15",
  "disbursement_date": "2024-02-15",
  "settlement_agent": {
    "name": "ABC Title Company",
    "address": {
      "line1": "123 Title Street",
      "city": "Los Angeles",
      "state": "CA",
      "zip": "90001"
    },
    "contact_name": "Jane Doe",
    "contact_email": "jane@abctitle.com",
    "contact_phone": "555-987-6543"
  },
  "seller_information": {
    "name": "John and Mary Seller",
    "address": {
      "line1": "456 Seller Ave",
      "city": "Los Angeles",
      "state": "CA",
      "zip": "90002"
    }
  },
  "actual_fees": [
    {
      "fee_code": "APPRAISAL",
      "actual_amount": 550.00,
      "paid_by": "borrower",
      "paid_to": "ABC Appraisal Co",
      "paid_at": "closing"
    }
  ],
  "prorations": {
    "property_taxes": {
      "annual_amount": 4500.00,
      "proration_date": "2024-02-15",
      "days_seller_responsible": 46,
      "days_buyer_responsible": 319
    },
    "hoa_dues": {
      "monthly_amount": 350.00,
      "proration_date": "2024-02-15",
      "prepaid_through": "2024-02-28"
    }
  },
  "options": {
    "include_seller_cd": true,
    "auto_deliver": false,
    "delivery_method": "email"
  }
}
```

#### Response (201 Created)

```json
{
  "success": true,
  "data": {
    "package": {
      "id": "uuid",
      "loan_id": "uuid",
      "package_number": "LN-2024-001234-CD-001",
      "disclosure_type": "closing_disclosure",
      "sequence_number": 1,
      "is_initial": true,
      "status": "generating",
      "closing_date": "2024-02-15",
      "disbursement_date": "2024-02-15",
      "disclosure_due_date": "2024-02-12",
      "waiting_period_end_date": "2024-02-15",
      "documents": [
        {
          "id": "uuid",
          "document_type": "closing_disclosure_borrower",
          "document_code": "CD-BORROWER",
          "status": "generating"
        },
        {
          "id": "uuid",
          "document_type": "closing_disclosure_seller",
          "document_code": "CD-SELLER",
          "status": "generating"
        }
      ],
      "tolerance_summary": {
        "zero_tolerance": {
          "le_total": 2500.00,
          "cd_total": 2500.00,
          "variance": 0.00,
          "compliant": true
        },
        "ten_percent_tolerance": {
          "le_total": 3500.00,
          "cd_total": 3650.00,
          "allowed_increase": 350.00,
          "variance": 150.00,
          "compliant": true
        },
        "overall_compliant": true,
        "cure_amount": 0.00
      },
      "cash_to_close": {
        "le_amount": 42500.00,
        "cd_amount": 42750.00,
        "variance": 250.00
      }
    }
  }
}
```

### Get Disclosure Package

Retrieves disclosure package details.

```http
GET /disclosures/packages/{package_id}
```

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| include_documents | boolean | Include document details (default: true) |
| include_deliveries | boolean | Include delivery history |
| include_acknowledgments | boolean | Include acknowledgment status |
| include_change_reasons | boolean | Include change reason details |
| include_tolerance | boolean | Include tolerance calculations |

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "package": {
      "id": "uuid",
      "loan_id": "uuid",
      "package_number": "LN-2024-001234-LE-001",
      "disclosure_type": "loan_estimate",
      "sequence_number": 1,
      "is_initial": true,
      "status": "delivered",
      "compliance_status": "compliant",
      "delivery_status": "delivered",
      "acknowledgment_status": "acknowledged",
      "trigger_event": "application_received",
      "trigger_date": "2024-01-15",
      "disclosure_due_date": "2024-01-18",
      "disclosure_issued_date": "2024-01-15T14:30:00Z",
      "disclosure_received_date": "2024-01-15T14:32:15Z",
      "waiting_period_end_date": "2024-01-22",
      "financial_summary": {
        "loan_amount": 350000.00,
        "interest_rate": 6.875,
        "apr": 7.125,
        "total_interest_cost": 456789.12,
        "total_closing_costs": 12500.00,
        "cash_to_close": 42500.00,
        "monthly_payment": 2298.45
      },
      "borrower_info": {
        "primary_borrower_name": "John Q. Borrower",
        "co_borrower_names": ["Jane M. Borrower"],
        "borrower_count": 2
      },
      "property_info": {
        "address_line1": "789 Dream Home Lane",
        "city": "Los Angeles",
        "state": "CA",
        "zip": "90001",
        "property_type": "single_family"
      },
      "lender_info": {
        "name": "Example Mortgage Company",
        "nmls_id": "123456",
        "loan_officer_name": "Sarah Johnson",
        "loan_officer_nmls_id": "789012",
        "loan_officer_email": "sarah@examplemortgage.com"
      },
      "documents": [
        {
          "id": "uuid",
          "document_number": "DOC-2024-001234-LE-001",
          "document_type": "loan_estimate",
          "document_code": "LE-CFPB",
          "form_number": "CFPB-LE-2015",
          "version_number": 1,
          "is_current_version": true,
          "status": "delivered",
          "generation_status": "completed",
          "delivery_status": "delivered",
          "signature_status": "not_required",
          "document_format": "pdf",
          "page_count": 3,
          "storage_url": "/documents/uuid/download",
          "generated_at": "2024-01-15T14:25:00Z"
        }
      ],
      "deliveries": [
        {
          "id": "uuid",
          "delivery_number": "DEL-2024-001234-001",
          "recipient_name": "John Q. Borrower",
          "recipient_type": "borrower",
          "delivery_method": "email",
          "status": "delivered",
          "delivery_completed_at": "2024-01-15T14:30:00Z",
          "receipt_confirmed": true,
          "email_opened": true,
          "email_opened_at": "2024-01-15T14:32:15Z"
        }
      ],
      "acknowledgments": [
        {
          "id": "uuid",
          "acknowledgment_number": "ACK-2024-001234-001",
          "acknowledger_name": "John Q. Borrower",
          "acknowledger_type": "borrower",
          "acknowledgment_method": "electronic_signature",
          "acknowledged_at": "2024-01-15T15:45:00Z",
          "status": "acknowledged",
          "is_intent_to_proceed": false
        }
      ],
      "created_at": "2024-01-15T10:30:00Z",
      "created_by": "uuid",
      "updated_at": "2024-01-15T15:45:00Z"
    }
  }
}
```

### List Disclosure Packages

Lists disclosure packages with filtering.

```http
GET /disclosures/packages
```

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| loan_id | UUID | Filter by loan |
| disclosure_type | string | Filter by type |
| status | string | Filter by status |
| compliance_status | string | Filter by compliance status |
| from_date | date | Created after date |
| to_date | date | Created before date |
| due_date_from | date | Due date from |
| due_date_to | date | Due date to |
| page | integer | Page number (default: 1) |
| page_size | integer | Items per page (default: 20, max: 100) |
| sort_by | string | Sort field |
| sort_order | string | asc or desc |

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "packages": [
      {
        "id": "uuid",
        "loan_id": "uuid",
        "package_number": "LN-2024-001234-LE-001",
        "disclosure_type": "loan_estimate",
        "sequence_number": 1,
        "is_initial": true,
        "status": "acknowledged",
        "compliance_status": "compliant",
        "disclosure_due_date": "2024-01-18",
        "disclosure_issued_date": "2024-01-15T14:30:00Z",
        "borrower_name": "John Q. Borrower",
        "loan_amount": 350000.00,
        "created_at": "2024-01-15T10:30:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 156,
      "total_pages": 8
    }
  }
}
```

### Approve Disclosure Package

Approves a disclosure package for delivery.

```http
POST /disclosures/packages/{package_id}/approve
```

#### Request Body

```json
{
  "approval_notes": "Reviewed and approved for delivery",
  "override_warnings": false,
  "auto_deliver": true,
  "delivery_options": {
    "method": "email",
    "recipients": [
      {
        "type": "borrower",
        "borrower_id": "uuid"
      }
    ]
  }
}
```

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "package_id": "uuid",
    "status": "approved",
    "approved_at": "2024-01-15T16:00:00Z",
    "approved_by": "uuid",
    "delivery_initiated": true,
    "delivery_id": "uuid"
  }
}
```

### Void Disclosure Package

Voids a disclosure package.

```http
POST /disclosures/packages/{package_id}/void
```

#### Request Body

```json
{
  "void_reason": "Generated in error - incorrect loan data",
  "notify_recipients": false
}
```

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "package_id": "uuid",
    "status": "voided",
    "voided_at": "2024-01-15T16:30:00Z",
    "voided_by": "uuid",
    "void_reason": "Generated in error - incorrect loan data"
  }
}
```

---

## Document Preview and Download

### Preview Disclosure

Generates a preview of disclosure without creating package.

```http
POST /disclosures/preview
```

#### Request Body

```json
{
  "loan_id": "uuid",
  "disclosure_type": "loan_estimate",
  "format": "pdf",
  "preview_options": {
    "watermark": true,
    "watermark_text": "PREVIEW - NOT FOR DELIVERY",
    "include_state_disclosures": false,
    "data_overrides": {}
  }
}
```

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "preview_id": "uuid",
    "disclosure_type": "loan_estimate",
    "format": "pdf",
    "download_url": "/disclosures/preview/uuid/download",
    "download_expires_at": "2024-01-15T17:00:00Z",
    "page_count": 3,
    "file_size_bytes": 245678,
    "validation_results": {
      "valid": true,
      "warnings": [
        {
          "field": "loan_officer_nmls",
          "message": "NMLS ID not verified against NMLS database"
        }
      ],
      "errors": []
    },
    "compliance_check": {
      "timing_compliant": true,
      "content_compliant": true,
      "issues": []
    }
  }
}
```

### Download Disclosure Document

Downloads generated disclosure document.

```http
GET /disclosures/documents/{document_id}/download
```

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| format | string | Output format (pdf, pdf_a, html) |
| disposition | string | inline or attachment |

#### Response (200 OK)

Returns binary document with appropriate headers:

```http
Content-Type: application/pdf
Content-Disposition: attachment; filename="LE-2024-001234.pdf"
Content-Length: 245678
X-Document-Hash: sha256:abc123...
```

---

## Disclosure Delivery

### Deliver Disclosure Package

Initiates disclosure delivery.

```http
POST /disclosures/packages/{package_id}/deliver
```

#### Request Body

```json
{
  "delivery_method": "email",
  "recipients": [
    {
      "type": "borrower",
      "borrower_id": "uuid",
      "name": "John Q. Borrower",
      "email": "john@email.com",
      "delivery_method": "email"
    },
    {
      "type": "co_borrower",
      "borrower_id": "uuid",
      "name": "Jane M. Borrower",
      "email": "jane@email.com",
      "delivery_method": "email"
    }
  ],
  "email_options": {
    "template_id": "uuid",
    "subject": "Your Loan Estimate for 789 Dream Home Lane",
    "custom_message": "Please review the attached Loan Estimate...",
    "reply_to": "loans@examplemortgage.com",
    "cc": ["processor@examplemortgage.com"]
  },
  "portal_options": {
    "require_authentication": true,
    "access_expiration_days": 30,
    "allow_download": true,
    "allow_print": true
  },
  "tracking_options": {
    "track_opens": true,
    "track_clicks": true,
    "request_read_receipt": true
  },
  "schedule_delivery": false,
  "scheduled_delivery_time": null
}
```

#### Response (202 Accepted)

```json
{
  "success": true,
  "data": {
    "delivery_batch_id": "uuid",
    "package_id": "uuid",
    "deliveries": [
      {
        "delivery_id": "uuid",
        "delivery_number": "DEL-2024-001234-001",
        "recipient_name": "John Q. Borrower",
        "recipient_type": "borrower",
        "delivery_method": "email",
        "email_to": "john@email.com",
        "status": "queued",
        "estimated_delivery_time": "2024-01-15T17:05:00Z"
      },
      {
        "delivery_id": "uuid",
        "delivery_number": "DEL-2024-001234-002",
        "recipient_name": "Jane M. Borrower",
        "recipient_type": "co_borrower",
        "delivery_method": "email",
        "email_to": "jane@email.com",
        "status": "queued",
        "estimated_delivery_time": "2024-01-15T17:05:00Z"
      }
    ],
    "compliance_info": {
      "disclosure_issued_date": "2024-01-15T17:00:00Z",
      "presumed_receipt_date": "2024-01-15",
      "waiting_period_end_date": "2024-01-22",
      "three_day_mail_rule_applied": false
    }
  }
}
```

### Get Delivery Status

Retrieves delivery status.

```http
GET /disclosures/deliveries/{delivery_id}
```

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "delivery": {
      "id": "uuid",
      "delivery_number": "DEL-2024-001234-001",
      "package_id": "uuid",
      "document_id": "uuid",
      "recipient": {
        "type": "borrower",
        "name": "John Q. Borrower",
        "email": "john@email.com"
      },
      "delivery_method": "email",
      "status": "delivered",
      "status_history": [
        {
          "status": "queued",
          "timestamp": "2024-01-15T17:00:00Z"
        },
        {
          "status": "sending",
          "timestamp": "2024-01-15T17:00:30Z"
        },
        {
          "status": "sent",
          "timestamp": "2024-01-15T17:00:35Z"
        },
        {
          "status": "delivered",
          "timestamp": "2024-01-15T17:00:45Z"
        }
      ],
      "delivery_details": {
        "email_message_id": "msg-abc123",
        "email_provider": "sendgrid",
        "delivered_at": "2024-01-15T17:00:45Z"
      },
      "tracking": {
        "email_opened": true,
        "email_opened_at": "2024-01-15T17:15:00Z",
        "email_clicked": true,
        "email_clicked_at": "2024-01-15T17:15:30Z",
        "open_count": 3,
        "click_count": 2
      },
      "receipt_confirmation": {
        "confirmed": true,
        "confirmed_at": "2024-01-15T17:00:45Z",
        "method": "delivery_receipt",
        "presumed_receipt_date": "2024-01-15"
      }
    }
  }
}
```

### Resend Delivery

Resends failed or bounced delivery.

```http
POST /disclosures/deliveries/{delivery_id}/resend
```

#### Request Body

```json
{
  "update_recipient": true,
  "new_email": "john.new@email.com",
  "resend_reason": "Original email bounced - updated address provided"
}
```

#### Response (202 Accepted)

```json
{
  "success": true,
  "data": {
    "new_delivery_id": "uuid",
    "original_delivery_id": "uuid",
    "status": "queued",
    "recipient_email": "john.new@email.com"
  }
}
```

---

## Acknowledgment Tracking

### Record Acknowledgment

Records borrower acknowledgment of disclosure.

```http
POST /disclosures/acknowledgments
```

#### Request Body

```json
{
  "package_id": "uuid",
  "document_id": "uuid",
  "acknowledger": {
    "type": "borrower",
    "id": "uuid",
    "name": "John Q. Borrower",
    "email": "john@email.com"
  },
  "acknowledgment_method": "electronic_signature",
  "acknowledgment_details": {
    "ip_address": "192.168.1.100",
    "user_agent": "Mozilla/5.0...",
    "device_fingerprint": "fp-abc123",
    "esign_session_id": "session-xyz",
    "esign_provider": "docusign"
  },
  "is_intent_to_proceed": true,
  "itp_details": {
    "fee_amount": 500.00,
    "fee_collected": true,
    "collection_method": "credit_card"
  },
  "consent_version": "2024.1"
}
```

#### Response (201 Created)

```json
{
  "success": true,
  "data": {
    "acknowledgment": {
      "id": "uuid",
      "acknowledgment_number": "ACK-2024-001234-001",
      "package_id": "uuid",
      "acknowledger_name": "John Q. Borrower",
      "acknowledger_type": "borrower",
      "acknowledgment_method": "electronic_signature",
      "acknowledged_at": "2024-01-15T18:30:00Z",
      "status": "acknowledged",
      "is_intent_to_proceed": true,
      "itp_fee_amount": 500.00,
      "itp_fee_collected": true,
      "compliance": {
        "tila_respa_compliant": true,
        "esign_act_compliant": true,
        "state_compliant": true
      },
      "evidence_package_url": "/disclosures/acknowledgments/uuid/evidence"
    },
    "package_status_update": {
      "package_id": "uuid",
      "acknowledgment_status": "acknowledged",
      "all_borrowers_acknowledged": true,
      "itp_received": true
    }
  }
}
```

### Get Acknowledgment Status

Retrieves acknowledgment details.

```http
GET /disclosures/acknowledgments/{acknowledgment_id}
```

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "acknowledgment": {
      "id": "uuid",
      "acknowledgment_number": "ACK-2024-001234-001",
      "package_id": "uuid",
      "document_id": "uuid",
      "delivery_id": "uuid",
      "acknowledger": {
        "type": "borrower",
        "id": "uuid",
        "name": "John Q. Borrower",
        "email": "john@email.com"
      },
      "acknowledgment_method": "electronic_signature",
      "acknowledged_at": "2024-01-15T18:30:00Z",
      "status": "acknowledged",
      "is_valid": true,
      "verification": {
        "identity_verified": true,
        "identity_verification_method": "kba",
        "kba_passed": true,
        "kba_session_id": "kba-session-123"
      },
      "esign_details": {
        "session_id": "session-xyz",
        "envelope_id": "env-abc",
        "provider": "docusign",
        "certificate_url": "/disclosures/acknowledgments/uuid/certificate"
      },
      "compliance": {
        "tila_respa_compliant": true,
        "esign_act_compliant": true,
        "state_compliant": true,
        "notes": null
      },
      "evidence_package": {
        "url": "/disclosures/acknowledgments/uuid/evidence",
        "generated_at": "2024-01-15T18:30:15Z",
        "hash": "sha256:def456..."
      }
    }
  }
}
```

### List Pending Acknowledgments

Lists disclosures awaiting acknowledgment.

```http
GET /disclosures/acknowledgments/pending
```

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| loan_id | UUID | Filter by loan |
| borrower_id | UUID | Filter by borrower |
| disclosure_type | string | Filter by disclosure type |
| days_outstanding | integer | Days since delivery |
| page | integer | Page number |
| page_size | integer | Items per page |

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "pending_acknowledgments": [
      {
        "package_id": "uuid",
        "package_number": "LN-2024-001235-LE-001",
        "disclosure_type": "loan_estimate",
        "loan_id": "uuid",
        "borrower_name": "Alice Smith",
        "delivered_at": "2024-01-14T10:00:00Z",
        "days_since_delivery": 1,
        "acknowledgment_due_by": "2024-01-17T10:00:00Z",
        "pending_borrowers": [
          {
            "borrower_id": "uuid",
            "name": "Alice Smith",
            "type": "borrower"
          }
        ]
      }
    ],
    "summary": {
      "total_pending": 25,
      "overdue": 3,
      "due_today": 5
    },
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 25,
      "total_pages": 2
    }
  }
}
```

---

## Template Management

### Create Template

Creates a new document template.

```http
POST /disclosures/templates
```

#### Request Body

```json
{
  "template_code": "CA-DRE-DISCLOSURE",
  "template_name": "California DRE Consumer Protection Disclosure",
  "description": "Required California DRE disclosure for consumer protection",
  "category": "state_disclosure",
  "document_type": "state_disclosure",
  "is_regulatory": true,
  "regulation_reference": "California Civil Code Section 2923.5",
  "regulatory_body": "California Department of Real Estate",
  "owner_type": "system",
  "applicable_loan_types": ["conventional", "fha", "va"],
  "applicable_property_types": ["single_family", "condo", "townhouse"],
  "applicable_states": ["CA"],
  "source_type": "custom_built",
  "output_formats": ["pdf", "html"],
  "available_languages": ["en", "es"],
  "requires_acknowledgment": true,
  "requires_signature": false,
  "generation_engine": "internal",
  "tags": ["california", "dre", "consumer_protection"]
}
```

#### Response (201 Created)

```json
{
  "success": true,
  "data": {
    "template": {
      "id": "uuid",
      "template_code": "CA-DRE-DISCLOSURE",
      "template_name": "California DRE Consumer Protection Disclosure",
      "status": "draft",
      "is_active": false,
      "current_version_id": null,
      "created_at": "2024-01-15T10:00:00Z",
      "created_by": "uuid"
    }
  }
}
```

### Upload Template Version

Uploads a new version of a template.

```http
POST /disclosures/templates/{template_id}/versions
```

#### Request Body (multipart/form-data)

```
Content-Type: multipart/form-data; boundary=----FormBoundary

------FormBoundary
Content-Disposition: form-data; name="version_number"

1.0.0
------FormBoundary
Content-Disposition: form-data; name="version_label"

Initial Release
------FormBoundary
Content-Disposition: form-data; name="change_summary"

Initial template creation
------FormBoundary
Content-Disposition: form-data; name="effective_date"

2024-02-01
------FormBoundary
Content-Disposition: form-data; name="template_file"; filename="ca-dre-disclosure.pdf"
Content-Type: application/pdf

[Binary PDF content]
------FormBoundary--
```

#### Response (201 Created)

```json
{
  "success": true,
  "data": {
    "version": {
      "id": "uuid",
      "template_id": "uuid",
      "version_number": "1.0.0",
      "major_version": 1,
      "minor_version": 0,
      "patch_version": 0,
      "version_label": "Initial Release",
      "status": "draft",
      "is_current": false,
      "is_published": false,
      "template_content_hash": "sha256:abc123...",
      "effective_date": "2024-02-01",
      "created_at": "2024-01-15T11:00:00Z"
    },
    "upload_summary": {
      "file_name": "ca-dre-disclosure.pdf",
      "file_size_bytes": 125678,
      "page_count": 2,
      "detected_fields": 15
    }
  }
}
```

### List Templates

Lists available templates.

```http
GET /disclosures/templates
```

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| category | string | Filter by category |
| document_type | string | Filter by document type |
| is_regulatory | boolean | Filter regulatory templates |
| state | string | Filter by applicable state |
| loan_type | string | Filter by loan type |
| status | string | Filter by status |
| is_active | boolean | Filter active templates |
| search | string | Search template name/code |
| page | integer | Page number |
| page_size | integer | Items per page |

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "templates": [
      {
        "id": "uuid",
        "template_code": "LE-CFPB",
        "template_name": "Loan Estimate - CFPB Form",
        "category": "regulatory_disclosure",
        "document_type": "loan_estimate",
        "is_regulatory": true,
        "regulation_reference": "12 CFR Part 1026 (Regulation Z)",
        "status": "active",
        "is_active": true,
        "current_version": {
          "version_number": "2.1.0",
          "effective_date": "2023-10-01"
        },
        "applicable_states": ["*"],
        "available_languages": ["en", "es"],
        "requires_acknowledgment": true
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total_items": 85,
      "total_pages": 5
    }
  }
}
```

### Get Template Details

Retrieves template with fields and conditions.

```http
GET /disclosures/templates/{template_id}
```

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| include_fields | boolean | Include merge fields |
| include_conditions | boolean | Include conditional rules |
| include_versions | boolean | Include version history |
| version_id | UUID | Get specific version |

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "template": {
      "id": "uuid",
      "template_code": "CA-DRE-DISCLOSURE",
      "template_name": "California DRE Consumer Protection Disclosure",
      "description": "Required California DRE disclosure for consumer protection",
      "category": "state_disclosure",
      "document_type": "state_disclosure",
      "is_regulatory": true,
      "regulation_reference": "California Civil Code Section 2923.5",
      "owner_type": "system",
      "applicable_loan_types": ["conventional", "fha", "va"],
      "applicable_states": ["CA"],
      "source_type": "custom_built",
      "current_version": {
        "id": "uuid",
        "version_number": "1.0.0",
        "status": "published",
        "is_current": true,
        "effective_date": "2024-02-01"
      },
      "output_formats": ["pdf", "html"],
      "available_languages": ["en", "es"],
      "requires_acknowledgment": true,
      "requires_signature": false,
      "status": "active",
      "is_active": true
    },
    "fields": [
      {
        "id": "uuid",
        "field_code": "borrower_name",
        "field_name": "Borrower Full Name",
        "field_category": "borrower",
        "source_type": "loan_data",
        "source_path": "borrower.full_name",
        "data_type": "string",
        "is_required": true,
        "max_length": 200
      },
      {
        "id": "uuid",
        "field_code": "loan_amount",
        "field_name": "Loan Amount",
        "field_category": "loan",
        "source_type": "loan_data",
        "source_path": "loan.amount",
        "data_type": "currency",
        "is_required": true,
        "display_format": "$#,##0.00"
      }
    ],
    "conditions": [
      {
        "id": "uuid",
        "condition_code": "show_hoepa_warning",
        "condition_name": "Show HOEPA Warning Section",
        "condition_type": "section_visibility",
        "condition_expression": "loan.is_hoepa == true",
        "true_action": "show",
        "false_action": "hide",
        "affected_elements": {
          "sections": ["hoepa_warning"]
        }
      }
    ],
    "versions": [
      {
        "id": "uuid",
        "version_number": "1.0.0",
        "status": "published",
        "is_current": true,
        "effective_date": "2024-02-01",
        "published_at": "2024-01-20T12:00:00Z"
      }
    ]
  }
}
```

### Update Template

Updates template metadata.

```http
PUT /disclosures/templates/{template_id}
```

#### Request Body

```json
{
  "template_name": "California DRE Consumer Protection Disclosure (Updated)",
  "description": "Updated description",
  "applicable_loan_types": ["conventional", "fha", "va", "usda"],
  "tags": ["california", "dre", "consumer_protection", "updated"]
}
```

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "template": {
      "id": "uuid",
      "template_code": "CA-DRE-DISCLOSURE",
      "template_name": "California DRE Consumer Protection Disclosure (Updated)",
      "updated_at": "2024-01-15T14:00:00Z",
      "updated_by": "uuid"
    }
  }
}
```

### Publish Template Version

Publishes a template version.

```http
POST /disclosures/templates/{template_id}/versions/{version_id}/publish
```

#### Request Body

```json
{
  "set_as_current": true,
  "effective_date": "2024-02-01",
  "deprecate_previous": false,
  "publish_notes": "Production release after QA approval"
}
```

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "version": {
      "id": "uuid",
      "version_number": "1.0.0",
      "status": "published",
      "is_current": true,
      "is_published": true,
      "published_at": "2024-01-15T15:00:00Z",
      "published_by": "uuid",
      "effective_date": "2024-02-01"
    }
  }
}
```

### Add Template Field

Adds a merge field to template.

```http
POST /disclosures/templates/{template_id}/fields
```

#### Request Body

```json
{
  "field_code": "property_address",
  "field_name": "Property Address",
  "field_label": "Subject Property Address",
  "field_category": "property",
  "source_type": "loan_data",
  "source_path": "property.address.full_address",
  "data_type": "address",
  "is_required": true,
  "format_pattern": "{line1}, {city}, {state} {zip}",
  "text_transform": "uppercase",
  "page_number": 1,
  "x_position": 1.5,
  "y_position": 3.25,
  "font_name": "Arial",
  "font_size": 10
}
```

#### Response (201 Created)

```json
{
  "success": true,
  "data": {
    "field": {
      "id": "uuid",
      "template_id": "uuid",
      "field_code": "property_address",
      "field_name": "Property Address",
      "created_at": "2024-01-15T16:00:00Z"
    }
  }
}
```

### Add Template Condition

Adds a conditional rule to template.

```http
POST /disclosures/templates/{template_id}/conditions
```

#### Request Body

```json
{
  "condition_code": "show_va_section",
  "condition_name": "Show VA Loan Section",
  "condition_type": "section_visibility",
  "condition_expression": "loan.loan_type == 'va'",
  "true_action": "show",
  "true_template_section": "va_disclosure",
  "false_action": "hide",
  "applicable_loan_types": ["va"],
  "evaluation_order": 10
}
```

#### Response (201 Created)

```json
{
  "success": true,
  "data": {
    "condition": {
      "id": "uuid",
      "template_id": "uuid",
      "condition_code": "show_va_section",
      "condition_name": "Show VA Loan Section",
      "created_at": "2024-01-15T16:30:00Z"
    }
  }
}
```

---

## Custom Document Generation

### Generate Custom Document

Generates a custom document from template.

```http
POST /disclosures/documents/generate
```

#### Request Body

```json
{
  "loan_id": "uuid",
  "template_id": "uuid",
  "template_version_id": "uuid",
  "document_name": "Custom Welcome Letter",
  "output_format": "pdf",
  "merge_data": {
    "custom_field_1": "Custom Value 1",
    "custom_greeting": "Welcome to Example Mortgage!"
  },
  "options": {
    "include_in_package": false,
    "watermark": false,
    "digital_signature": false,
    "store_document": true
  }
}
```

#### Response (201 Created)

```json
{
  "success": true,
  "data": {
    "document": {
      "id": "uuid",
      "document_guid": "DOC-2024-GEN-001234",
      "document_type": "custom",
      "document_name": "Custom Welcome Letter",
      "template_id": "uuid",
      "status": "completed",
      "generation_method": "template_merge",
      "output_format": "pdf",
      "file_name": "welcome-letter-2024-001234.pdf",
      "file_size_bytes": 85432,
      "page_count": 1,
      "document_hash": "sha256:ghi789...",
      "download_url": "/disclosures/documents/uuid/download",
      "generated_at": "2024-01-15T17:00:00Z"
    }
  }
}
```

### Batch Generate Documents

Generates multiple documents in batch.

```http
POST /disclosures/documents/generate/batch
```

#### Request Body

```json
{
  "loan_id": "uuid",
  "documents": [
    {
      "template_id": "uuid",
      "document_name": "Borrower Authorization",
      "output_format": "pdf"
    },
    {
      "template_id": "uuid",
      "document_name": "Credit Pull Consent",
      "output_format": "pdf"
    },
    {
      "template_id": "uuid",
      "document_name": "Privacy Notice",
      "output_format": "pdf"
    }
  ],
  "options": {
    "combine_into_single_pdf": true,
    "combined_document_name": "Initial Disclosure Package",
    "generate_async": true
  }
}
```

#### Response (202 Accepted)

```json
{
  "success": true,
  "data": {
    "batch_id": "uuid",
    "status": "processing",
    "document_count": 3,
    "documents": [
      {
        "document_id": "uuid",
        "template_id": "uuid",
        "document_name": "Borrower Authorization",
        "status": "queued"
      },
      {
        "document_id": "uuid",
        "template_id": "uuid",
        "document_name": "Credit Pull Consent",
        "status": "queued"
      },
      {
        "document_id": "uuid",
        "template_id": "uuid",
        "document_name": "Privacy Notice",
        "status": "queued"
      }
    ],
    "combined_document": {
      "document_id": "uuid",
      "document_name": "Initial Disclosure Package",
      "status": "pending_combination"
    },
    "estimated_completion_seconds": 45
  }
}
```

---

## State Disclosure Management

### Get State Disclosure Requirements

Retrieves state-specific disclosure requirements.

```http
GET /disclosures/states/{state_code}/requirements
```

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| loan_type | string | Filter by loan type |
| property_type | string | Filter by property type |
| transaction_type | string | Filter by transaction type |
| loan_amount | decimal | Filter by loan amount |
| effective_date | date | Get requirements as of date |

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "state_code": "CA",
    "state_name": "California",
    "requirements": [
      {
        "id": "uuid",
        "disclosure_code": "CA-MLDS",
        "disclosure_name": "California Mortgage Loan Disclosure Statement",
        "statute_reference": "California Civil Code Section 2923.1",
        "timing_requirement": "before_closing",
        "days_before_closing": 3,
        "delivery_methods_allowed": ["email", "mail", "in_person"],
        "electronic_delivery_allowed": true,
        "acknowledgment_required": true,
        "template_id": "uuid",
        "form_number": "RE 882",
        "effective_date": "2023-01-01",
        "compliance_priority": "required"
      },
      {
        "id": "uuid",
        "disclosure_code": "CA-FLL",
        "disclosure_name": "California Finance Lenders Law Disclosure",
        "statute_reference": "California Financial Code Section 22159",
        "timing_requirement": "at_application",
        "delivery_methods_allowed": ["email", "mail", "in_person"],
        "electronic_delivery_allowed": true,
        "acknowledgment_required": false,
        "template_id": "uuid",
        "effective_date": "2022-07-01",
        "compliance_priority": "required"
      }
    ],
    "additional_requirements": [
      {
        "id": "uuid",
        "requirement_code": "CA-FONT-SIZE",
        "requirement_name": "Minimum Font Size Requirement",
        "requirement_type": "format",
        "description": "All disclosures must use minimum 10pt font",
        "legal_citation": "California Civil Code Section 1632"
      }
    ]
  }
}
```

### Check State Compliance

Checks loan compliance with state disclosure requirements.

```http
POST /disclosures/states/{state_code}/compliance-check
```

#### Request Body

```json
{
  "loan_id": "uuid",
  "check_date": "2024-01-15",
  "include_recommendations": true
}
```

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "loan_id": "uuid",
    "state_code": "CA",
    "check_date": "2024-01-15",
    "overall_compliant": false,
    "compliance_items": [
      {
        "disclosure_code": "CA-MLDS",
        "disclosure_name": "California Mortgage Loan Disclosure Statement",
        "status": "compliant",
        "required": true,
        "issued": true,
        "issued_date": "2024-01-10",
        "timing_compliant": true
      },
      {
        "disclosure_code": "CA-FLL",
        "disclosure_name": "California Finance Lenders Law Disclosure",
        "status": "non_compliant",
        "required": true,
        "issued": false,
        "issue_deadline": "2024-01-05",
        "days_overdue": 10,
        "recommendation": "Generate and deliver CA-FLL disclosure immediately"
      }
    ],
    "action_required": [
      {
        "disclosure_code": "CA-FLL",
        "action": "generate_and_deliver",
        "priority": "urgent",
        "deadline_passed": true
      }
    ]
  }
}
```

---

## Tolerance and Compliance

### Calculate Tolerance

Calculates fee tolerance between LE and CD.

```http
POST /disclosures/tolerance/calculate
```

#### Request Body

```json
{
  "loan_id": "uuid",
  "le_package_id": "uuid",
  "cd_package_id": "uuid",
  "include_itemized_breakdown": true
}
```

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "loan_id": "uuid",
    "calculation_date": "2024-02-10T10:00:00Z",
    "le_package": {
      "id": "uuid",
      "package_number": "LN-2024-001234-LE-001",
      "issued_date": "2024-01-15"
    },
    "cd_package": {
      "id": "uuid",
      "package_number": "LN-2024-001234-CD-001",
      "issued_date": "2024-02-10"
    },
    "tolerance_summary": {
      "zero_tolerance": {
        "le_total": 2500.00,
        "cd_total": 2500.00,
        "variance": 0.00,
        "allowed_variance": 0.00,
        "compliant": true,
        "items": [
          {
            "fee_code": "APPRAISAL",
            "fee_name": "Appraisal Fee",
            "le_amount": 500.00,
            "cd_amount": 500.00,
            "variance": 0.00,
            "compliant": true
          },
          {
            "fee_code": "CREDIT_REPORT",
            "fee_name": "Credit Report",
            "le_amount": 50.00,
            "cd_amount": 50.00,
            "variance": 0.00,
            "compliant": true
          }
        ]
      },
      "ten_percent_tolerance": {
        "le_total": 3500.00,
        "cd_total": 3650.00,
        "variance": 150.00,
        "allowed_variance": 350.00,
        "compliant": true,
        "items": [
          {
            "fee_code": "TITLE_SEARCH",
            "fee_name": "Title Search",
            "le_amount": 250.00,
            "cd_amount": 275.00,
            "variance": 25.00
          },
          {
            "fee_code": "RECORDING",
            "fee_name": "Recording Fee",
            "le_amount": 150.00,
            "cd_amount": 175.00,
            "variance": 25.00
          }
        ]
      },
      "no_tolerance": {
        "le_total": 4500.00,
        "cd_total": 4800.00,
        "variance": 300.00,
        "note": "No tolerance limit applies",
        "items": [
          {
            "fee_code": "INSURANCE",
            "fee_name": "Homeowners Insurance",
            "le_amount": 1200.00,
            "cd_amount": 1350.00,
            "variance": 150.00
          }
        ]
      }
    },
    "overall_compliant": true,
    "cure_required": false,
    "cure_amount": 0.00,
    "valid_increases": [
      {
        "change_reason_id": "uuid",
        "category": "borrower_requested",
        "amount": 100.00,
        "description": "Borrower requested additional inspection"
      }
    ]
  }
}
```

### Get Compliance Dashboard

Retrieves compliance metrics for disclosure operations.

```http
GET /disclosures/compliance/dashboard
```

#### Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| from_date | date | Start date |
| to_date | date | End date |
| branch_id | UUID | Filter by branch |
| loan_officer_id | UUID | Filter by loan officer |

#### Response (200 OK)

```json
{
  "success": true,
  "data": {
    "period": {
      "from_date": "2024-01-01",
      "to_date": "2024-01-31"
    },
    "summary": {
      "total_packages_generated": 450,
      "total_packages_delivered": 445,
      "total_packages_acknowledged": 430,
      "avg_delivery_time_hours": 2.5,
      "avg_acknowledgment_time_hours": 18.3
    },
    "timing_compliance": {
      "le_on_time": 445,
      "le_late": 5,
      "le_compliance_rate": 98.89,
      "cd_on_time": 120,
      "cd_late": 2,
      "cd_compliance_rate": 98.36
    },
    "tolerance_compliance": {
      "total_cd_packages": 122,
      "compliant": 118,
      "non_compliant": 4,
      "cured": 3,
      "pending_cure": 1,
      "compliance_rate": 96.72,
      "total_cure_amount": 1250.00
    },
    "state_disclosure_compliance": {
      "compliant_loans": 440,
      "non_compliant_loans": 10,
      "missing_disclosures": 15,
      "compliance_rate": 97.78
    },
    "alerts": [
      {
        "type": "overdue_le",
        "count": 3,
        "severity": "high",
        "message": "3 loans have LE due today"
      },
      {
        "type": "pending_acknowledgment",
        "count": 15,
        "severity": "medium",
        "message": "15 disclosures awaiting borrower acknowledgment"
      }
    ]
  }
}
```

---

## Webhooks

### Disclosure Events

Events published for disclosure operations:

#### disclosure.package.created

```json
{
  "event_type": "disclosure.package.created",
  "event_id": "uuid",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "package_id": "uuid",
    "loan_id": "uuid",
    "package_number": "LN-2024-001234-LE-001",
    "disclosure_type": "loan_estimate",
    "is_initial": true,
    "status": "generating",
    "disclosure_due_date": "2024-01-18"
  }
}
```

#### disclosure.package.generated

```json
{
  "event_type": "disclosure.package.generated",
  "event_id": "uuid",
  "timestamp": "2024-01-15T10:31:00Z",
  "data": {
    "package_id": "uuid",
    "loan_id": "uuid",
    "disclosure_type": "loan_estimate",
    "status": "generated",
    "document_count": 3,
    "total_pages": 8
  }
}
```

#### disclosure.package.delivered

```json
{
  "event_type": "disclosure.package.delivered",
  "event_id": "uuid",
  "timestamp": "2024-01-15T10:35:00Z",
  "data": {
    "package_id": "uuid",
    "loan_id": "uuid",
    "disclosure_type": "loan_estimate",
    "delivery_id": "uuid",
    "delivery_method": "email",
    "recipient_type": "borrower",
    "presumed_receipt_date": "2024-01-15",
    "waiting_period_end_date": "2024-01-22"
  }
}
```

#### disclosure.package.acknowledged

```json
{
  "event_type": "disclosure.package.acknowledged",
  "event_id": "uuid",
  "timestamp": "2024-01-15T15:45:00Z",
  "data": {
    "package_id": "uuid",
    "loan_id": "uuid",
    "disclosure_type": "loan_estimate",
    "acknowledgment_id": "uuid",
    "acknowledger_type": "borrower",
    "is_intent_to_proceed": true,
    "all_borrowers_acknowledged": true
  }
}
```

#### disclosure.tolerance.violation

```json
{
  "event_type": "disclosure.tolerance.violation",
  "event_id": "uuid",
  "timestamp": "2024-02-10T14:00:00Z",
  "data": {
    "loan_id": "uuid",
    "le_package_id": "uuid",
    "cd_package_id": "uuid",
    "tolerance_category": "zero_tolerance",
    "variance_amount": 250.00,
    "cure_required": true,
    "cure_amount": 250.00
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
    "code": "DISCLOSURE_ERROR_CODE",
    "message": "Human-readable error message",
    "details": {
      "field": "field_name",
      "reason": "Specific reason for error"
    },
    "request_id": "uuid",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| DISCLOSURE_NOT_FOUND | 404 | Disclosure package not found |
| DOCUMENT_NOT_FOUND | 404 | Document not found |
| TEMPLATE_NOT_FOUND | 404 | Template not found |
| INVALID_DISCLOSURE_TYPE | 400 | Invalid disclosure type specified |
| INVALID_CHANGE_REASON | 400 | Change reason not valid for revision |
| LOAN_DATA_INCOMPLETE | 400 | Loan data insufficient for disclosure |
| GENERATION_FAILED | 500 | Document generation failed |
| DELIVERY_FAILED | 500 | Delivery attempt failed |
| TOLERANCE_VIOLATION | 409 | Fee tolerance violated |
| TIMING_VIOLATION | 409 | Disclosure timing requirement not met |
| MISSING_STATE_DISCLOSURE | 400 | Required state disclosure missing |
| TEMPLATE_VERSION_EXPIRED | 400 | Template version no longer valid |
| ACKNOWLEDGMENT_INVALID | 400 | Acknowledgment validation failed |
| ESIGN_ERROR | 500 | eSignature service error |

---

## Rate Limits

| Endpoint Category | Rate Limit | Window |
|-------------------|------------|--------|
| Package Generation | 100 | Per minute |
| Document Download | 500 | Per minute |
| Delivery Operations | 200 | Per minute |
| Template Operations | 50 | Per minute |
| Preview Generation | 200 | Per minute |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-01-15 | Initial API release |
| 1.1 | 2024-02-01 | Added batch generation |
| 1.2 | 2024-02-15 | Added state compliance endpoints |
