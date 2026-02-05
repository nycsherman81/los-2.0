# Module 08: Disclosure & Document Generation - Integrations

## Overview

This document defines all integration points for the Disclosure & Document Generation module, including data consumption from other LOS modules, external service integrations, and events published for downstream consumers.

---

## 1. Internal Module Integrations

### 1.1 Loan Data Consumption

#### Integration: LOAN-DATA-001
**Source Module**: Module 01 - Loan Application
**Integration Type**: Synchronous API / Event-driven
**Purpose**: Retrieve loan data for disclosure generation

**Data Elements Consumed**:

| Data Category | Fields | Usage |
|---------------|--------|-------|
| **Loan Identification** | loan_id, loan_number, application_date | Document identification |
| **Borrower Information** | names, SSN (masked), address, email, phone | Borrower sections |
| **Co-Borrower Information** | names, SSN (masked), address, email, phone | Co-borrower sections |
| **Property Information** | address, type, value, occupancy | Property sections |
| **Loan Terms** | amount, rate, term, type, purpose | Loan terms sections |
| **Employment** | employer, income, employment_dates | Income verification |
| **Assets** | bank accounts, investments | Asset documentation |

**API Endpoint**:
```http
GET /loans/{loan_id}/disclosure-data
Accept: application/json
X-Data-Purpose: disclosure_generation
```

**Response Structure**:
```json
{
  "loan": {
    "id": "uuid",
    "loan_number": "LN-2024-001234",
    "application_date": "2024-01-15",
    "loan_type": "conventional",
    "loan_purpose": "purchase",
    "loan_amount": 350000.00,
    "loan_term_months": 360,
    "amortization_type": "fixed"
  },
  "borrowers": [
    {
      "id": "uuid",
      "type": "primary",
      "first_name": "John",
      "middle_name": "Q",
      "last_name": "Borrower",
      "ssn_masked": "XXX-XX-1234",
      "email": "john@email.com",
      "phone": "555-123-4567",
      "current_address": { ... }
    }
  ],
  "property": {
    "address": { ... },
    "type": "single_family",
    "estimated_value": 437500.00,
    "occupancy_type": "primary_residence"
  },
  "data_as_of": "2024-01-15T10:30:00Z"
}
```

**Event Subscription**:
```yaml
event: loan.application.submitted
handler: disclosure.trigger.evaluate
```

### 1.2 Pricing Data Consumption

#### Integration: PRICING-DATA-001
**Source Module**: Module 05 - Pricing Engine
**Integration Type**: Synchronous API
**Purpose**: Retrieve pricing data for disclosure generation

**Data Elements Consumed**:

| Data Category | Fields | Usage |
|---------------|--------|-------|
| **Interest Rate** | base_rate, margin, final_rate | Loan terms, APR |
| **Rate Lock** | lock_date, expiration, is_locked | Rate disclosure |
| **Points** | discount_points, origination_points | Section A fees |
| **ARM Parameters** | index, margin, caps, adjustment_schedule | ARM disclosures |
| **Price Adjustments** | LLPAs, pricing adjustments | Fee calculations |
| **APR Calculation** | apr, finance_charge, amount_financed | Page 5 disclosures |

**API Endpoint**:
```http
GET /pricing/loans/{loan_id}/disclosure-pricing
Accept: application/json
```

**Response Structure**:
```json
{
  "pricing_id": "uuid",
  "loan_id": "uuid",
  "pricing_date": "2024-01-15T10:00:00Z",
  "rate_information": {
    "base_rate": 6.500,
    "rate_adjustments": -0.125,
    "final_rate": 6.375,
    "is_locked": true,
    "lock_date": "2024-01-15",
    "lock_expiration": "2024-02-14",
    "lock_period_days": 30
  },
  "points": {
    "discount_points": 1.000,
    "discount_points_amount": 3500.00,
    "origination_points": 0.500,
    "origination_points_amount": 1750.00
  },
  "arm_parameters": null,
  "apr_calculation": {
    "apr": 6.625,
    "finance_charge": 245678.90,
    "amount_financed": 348250.00,
    "total_of_payments": 593928.90
  },
  "price_adjustments": [
    {
      "type": "LLPA",
      "description": "LTV Adjustment",
      "rate_adjustment": 0.125,
      "price_adjustment": -0.375
    }
  ]
}
```

### 1.3 Fee Data Consumption

#### Integration: FEE-DATA-001
**Source Module**: Module 06 - Fee Management
**Integration Type**: Synchronous API
**Purpose**: Retrieve itemized fees for disclosure generation

**Data Elements Consumed**:

| Data Category | Fields | Usage |
|---------------|--------|-------|
| **Origination Fees** | Section A fees | Closing costs |
| **Third-Party Fees** | Section B/C fees | Closing costs |
| **Government Fees** | Section E fees | Recording/transfer taxes |
| **Prepaid Items** | Section F fees | Prepaid interest, insurance |
| **Escrow Items** | Section G fees | Initial escrow deposits |
| **Other Fees** | Section H fees | Miscellaneous fees |
| **Tolerance Category** | zero/10%/none | Tolerance tracking |
| **Service Providers** | provider names, can_shop flag | Shopping disclosures |

**API Endpoint**:
```http
GET /fees/loans/{loan_id}/disclosure-fees
Accept: application/json
X-Disclosure-Type: loan_estimate|closing_disclosure
```

**Response Structure**:
```json
{
  "loan_id": "uuid",
  "fee_calculation_date": "2024-01-15T10:00:00Z",
  "sections": {
    "A": {
      "name": "Origination Charges",
      "total": 5250.00,
      "fees": [
        {
          "fee_id": "uuid",
          "fee_code": "ORIGINATION",
          "fee_name": "Origination Fee (0.5%)",
          "amount": 1750.00,
          "tolerance_category": "zero_tolerance",
          "paid_by": "borrower",
          "paid_to": "Lender",
          "is_apr_fee": true
        },
        {
          "fee_id": "uuid",
          "fee_code": "DISCOUNT_POINTS",
          "fee_name": "Discount Points (1.0%)",
          "amount": 3500.00,
          "tolerance_category": "zero_tolerance",
          "paid_by": "borrower",
          "paid_to": "Lender",
          "is_apr_fee": true
        }
      ]
    },
    "B": {
      "name": "Services You Cannot Shop For",
      "total": 1150.00,
      "fees": [
        {
          "fee_id": "uuid",
          "fee_code": "APPRAISAL",
          "fee_name": "Appraisal Fee",
          "amount": 550.00,
          "provider_name": "ABC Appraisal Co",
          "tolerance_category": "zero_tolerance",
          "paid_by": "borrower"
        }
      ]
    },
    "C": {
      "name": "Services You Can Shop For",
      "total": 1800.00,
      "can_shop": true,
      "shopping_list_provided": true,
      "fees": [...]
    },
    "E": { ... },
    "F": { ... },
    "G": { ... },
    "H": { ... }
  },
  "totals": {
    "total_loan_costs": 8200.00,
    "total_other_costs": 4300.00,
    "total_closing_costs": 12500.00,
    "lender_credits": 0.00,
    "cash_to_close": 42500.00
  },
  "tolerance_summary": {
    "zero_tolerance_total": 6400.00,
    "ten_percent_tolerance_total": 2100.00,
    "no_tolerance_total": 4000.00
  }
}
```

### 1.4 Borrower/Party Data Consumption

#### Integration: BORROWER-DATA-001
**Source Module**: Module 02 - Borrower Management
**Integration Type**: Synchronous API
**Purpose**: Retrieve borrower details for disclosures and delivery

**Data Elements Consumed**:

| Data Category | Fields | Usage |
|---------------|--------|-------|
| **Contact Info** | email, phone, address | Delivery, form completion |
| **E-SIGN Consent** | consent_status, consent_date | Delivery method eligibility |
| **Communication Preferences** | preferred_language, delivery_preference | Delivery options |
| **Identity Verification** | verification_status, verification_method | eSignature |

**API Endpoint**:
```http
GET /borrowers/{borrower_id}/disclosure-profile
Accept: application/json
```

### 1.5 Property Data Consumption

#### Integration: PROPERTY-DATA-001
**Source Module**: Module 03 - Property Management
**Integration Type**: Synchronous API
**Purpose**: Retrieve property details for disclosures

**Data Elements Consumed**:

| Data Category | Fields | Usage |
|---------------|--------|-------|
| **Property Address** | full address components | LE/CD Page 1 |
| **Property Value** | appraised_value, estimated_value | LTV calculations |
| **Property Type** | type, units | State disclosure triggers |
| **Tax Information** | annual_taxes, tax_proration | Prepaid/escrow sections |
| **HOA Information** | monthly_dues, transfer_fee | Fee sections |
| **Insurance Estimates** | hazard_premium, flood_premium | Prepaid sections |

**API Endpoint**:
```http
GET /properties/{property_id}/disclosure-data
Accept: application/json
```

---

## 2. External Service Integrations

### 2.1 eSignature Integration

#### Integration: ESIGN-001
**Service**: DocuSign / Adobe Sign / Other eSignature Vendor
**Integration Type**: REST API
**Purpose**: Electronic delivery and signature capture

**Capabilities**:
- Envelope creation for disclosure packages
- Electronic consent capture
- Signature collection
- Audit trail generation
- KBA (Knowledge-Based Authentication)

**API Operations**:

**Create Envelope**:
```http
POST /esign/envelopes
Content-Type: application/json

{
  "template_id": "uuid",
  "documents": [
    {
      "document_id": "uuid",
      "name": "Loan Estimate",
      "file_content_base64": "...",
      "content_type": "application/pdf"
    }
  ],
  "recipients": [
    {
      "type": "signer",
      "name": "John Borrower",
      "email": "john@email.com",
      "routing_order": 1,
      "tabs": {
        "signature_tabs": [...],
        "date_tabs": [...],
        "initial_tabs": [...]
      },
      "authentication": {
        "method": "email",
        "access_code": null
      }
    }
  ],
  "email_subject": "Your Loan Estimate - Action Required",
  "email_body": "Please review and sign your Loan Estimate...",
  "callback_url": "https://api.los.example.com/webhooks/esign",
  "expire_after_days": 30
}
```

**Response**:
```json
{
  "envelope_id": "ENV-12345",
  "status": "sent",
  "recipients": [
    {
      "recipient_id": "RCP-001",
      "name": "John Borrower",
      "status": "sent",
      "signing_url": "https://esign.vendor.com/sign/abc123"
    }
  ],
  "created_at": "2024-01-15T10:30:00Z"
}
```

**Webhook Events**:
```yaml
events:
  - envelope.sent
  - envelope.delivered
  - envelope.viewed
  - envelope.signed
  - envelope.completed
  - envelope.declined
  - envelope.voided
```

**Webhook Payload**:
```json
{
  "event_type": "envelope.signed",
  "envelope_id": "ENV-12345",
  "timestamp": "2024-01-15T14:30:00Z",
  "recipient": {
    "recipient_id": "RCP-001",
    "name": "John Borrower",
    "email": "john@email.com",
    "signed_at": "2024-01-15T14:30:00Z",
    "ip_address": "192.168.1.100",
    "signature_type": "electronic"
  },
  "audit_trail": {
    "url": "https://esign.vendor.com/audit/abc123"
  }
}
```

### 2.2 Email Delivery Integration

#### Integration: EMAIL-001
**Service**: SendGrid / Amazon SES / Mailgun
**Integration Type**: REST API
**Purpose**: Email delivery of disclosures

**API Operations**:

**Send Email with Attachment**:
```http
POST /email/send
Content-Type: application/json

{
  "to": [
    {
      "email": "borrower@email.com",
      "name": "John Borrower"
    }
  ],
  "from": {
    "email": "disclosures@lender.com",
    "name": "Example Mortgage"
  },
  "reply_to": {
    "email": "loans@lender.com",
    "name": "Loan Department"
  },
  "subject": "Your Loan Estimate for 789 Dream Home Lane",
  "template_id": "DISC-LE-001",
  "template_data": {
    "borrower_first_name": "John",
    "property_address": "789 Dream Home Lane, Los Angeles, CA 90001",
    "disclosure_type": "Loan Estimate",
    "expiration_date": "2024-01-25"
  },
  "attachments": [
    {
      "filename": "Loan-Estimate-LN-2024-001234.pdf",
      "content_base64": "...",
      "content_type": "application/pdf"
    }
  ],
  "tracking": {
    "click_tracking": true,
    "open_tracking": true
  },
  "custom_args": {
    "loan_id": "uuid",
    "package_id": "uuid",
    "delivery_id": "uuid"
  }
}
```

**Response**:
```json
{
  "message_id": "MSG-abc123",
  "status": "queued",
  "accepted_at": "2024-01-15T10:30:00Z"
}
```

**Webhook Events**:
```yaml
events:
  - email.delivered
  - email.opened
  - email.clicked
  - email.bounced
  - email.spam_reported
  - email.unsubscribed
```

### 2.3 Secure Portal Integration

#### Integration: PORTAL-001
**Service**: Borrower Portal / Document Portal
**Integration Type**: REST API
**Purpose**: Secure portal delivery of disclosures

**API Operations**:

**Publish to Portal**:
```http
POST /portal/documents
Content-Type: application/json

{
  "loan_id": "uuid",
  "borrower_id": "uuid",
  "package_id": "uuid",
  "documents": [
    {
      "document_id": "uuid",
      "document_name": "Loan Estimate",
      "document_type": "disclosure",
      "category": "loan_estimate",
      "file_content_base64": "...",
      "requires_acknowledgment": true,
      "requires_signature": false
    }
  ],
  "access_settings": {
    "expires_at": "2024-02-14T23:59:59Z",
    "access_code_required": false,
    "download_enabled": true,
    "print_enabled": true
  },
  "notification": {
    "send_email": true,
    "send_sms": false,
    "email_template": "portal_document_available"
  }
}
```

**Response**:
```json
{
  "portal_session_id": "uuid",
  "access_url": "https://portal.lender.com/docs/abc123",
  "access_code": null,
  "expires_at": "2024-02-14T23:59:59Z",
  "documents_published": 1
}
```

### 2.4 Print/Mail Service Integration

#### Integration: PRINT-001
**Service**: Print/Mail Vendor (Lob, Click2Mail)
**Integration Type**: REST API
**Purpose**: Physical mail delivery of disclosures

**API Operations**:

**Create Mail Piece**:
```http
POST /mail/letters
Content-Type: application/json

{
  "description": "Loan Estimate - LN-2024-001234",
  "to": {
    "name": "John Q. Borrower",
    "address_line1": "123 Current Address St",
    "address_line2": "Apt 4B",
    "city": "Los Angeles",
    "state": "CA",
    "zip": "90001"
  },
  "from": {
    "name": "Example Mortgage Company",
    "address_line1": "456 Lender Way",
    "city": "San Francisco",
    "state": "CA",
    "zip": "94102"
  },
  "file": {
    "content_base64": "...",
    "content_type": "application/pdf"
  },
  "mail_type": "usps_first_class",
  "double_sided": true,
  "color": false,
  "address_placement": "top_first_page",
  "return_envelope": false,
  "send_date": "2024-01-16",
  "metadata": {
    "loan_id": "uuid",
    "package_id": "uuid",
    "delivery_id": "uuid"
  }
}
```

**Response**:
```json
{
  "mail_id": "MAIL-abc123",
  "status": "pending",
  "expected_delivery_date": "2024-01-19",
  "tracking_number": null,
  "cost": 0.78,
  "thumbnails": [
    "https://mail.vendor.com/preview/abc123/1.png"
  ]
}
```

**Webhook Events**:
```yaml
events:
  - letter.created
  - letter.rendered
  - letter.in_transit
  - letter.in_local_area
  - letter.delivered
  - letter.returned
```

### 2.5 Document Generation Vendor Integration

#### Integration: DOCGEN-001
**Service**: Document Generation Vendor (DocMagic, Ellie Mae Doc Services)
**Integration Type**: REST API
**Purpose**: Generate regulatory-compliant disclosure documents

**API Operations**:

**Generate Disclosure Package**:
```http
POST /docgen/disclosures/generate
Content-Type: application/json

{
  "request_id": "uuid",
  "disclosure_type": "loan_estimate",
  "version": "2023.10",
  "loan_data": {
    "mismo_version": "3.4",
    "loan_xml": "..."
  },
  "documents_requested": [
    "LOAN_ESTIMATE",
    "STATE_DISCLOSURES"
  ],
  "output_format": "pdf",
  "options": {
    "include_audit_trail": true,
    "include_calculation_log": true,
    "language": "en",
    "secondary_language": "es"
  },
  "callback_url": "https://api.los.example.com/webhooks/docgen"
}
```

**Response**:
```json
{
  "job_id": "JOB-abc123",
  "status": "processing",
  "estimated_completion_seconds": 30
}
```

**Callback Payload**:
```json
{
  "job_id": "JOB-abc123",
  "status": "completed",
  "documents": [
    {
      "document_type": "LOAN_ESTIMATE",
      "document_id": "DOC-001",
      "file_url": "https://docgen.vendor.com/download/abc123/le.pdf",
      "page_count": 3,
      "file_size_bytes": 245678,
      "hash": "sha256:abc123..."
    }
  ],
  "calculations": {
    "apr": 6.625,
    "finance_charge": 245678.90,
    "amount_financed": 348250.00,
    "total_of_payments": 593928.90,
    "calculation_log_url": "https://docgen.vendor.com/audit/abc123"
  },
  "audit_trail": {
    "audit_log_url": "https://docgen.vendor.com/audit/abc123"
  }
}
```

### 2.6 Storage Service Integration

#### Integration: STORAGE-001
**Service**: AWS S3 / Azure Blob / Google Cloud Storage
**Integration Type**: SDK
**Purpose**: Store generated disclosure documents

**Operations**:

**Store Document**:
```python
# Configuration
storage_config = {
    "bucket": "los-disclosures-prod",
    "region": "us-west-2",
    "encryption": "AES256",
    "storage_class": "STANDARD"
}

# Upload
upload_params = {
    "bucket": "los-disclosures-prod",
    "key": f"disclosures/{loan_id}/{package_id}/{document_id}.pdf",
    "body": document_bytes,
    "content_type": "application/pdf",
    "metadata": {
        "loan_id": loan_id,
        "package_id": package_id,
        "document_type": "loan_estimate",
        "generated_at": "2024-01-15T10:30:00Z"
    },
    "server_side_encryption": "AES256"
}
```

**Storage Path Convention**:
```
s3://los-disclosures-{env}/
  disclosures/
    {loan_id}/
      {package_id}/
        {document_id}.pdf
        {document_id}_signed.pdf
        audit_trail.json
```

---

## 3. Events Published

### 3.1 Disclosure Package Events

#### Event: disclosure.package.created
**Trigger**: New disclosure package created
**Consumers**: Workflow Engine, Compliance Monitoring, Audit Log

```json
{
  "event_type": "disclosure.package.created",
  "event_id": "uuid",
  "timestamp": "2024-01-15T10:30:00Z",
  "correlation_id": "uuid",
  "data": {
    "package_id": "uuid",
    "loan_id": "uuid",
    "loan_number": "LN-2024-001234",
    "package_number": "LN-2024-001234-LE-001",
    "disclosure_type": "loan_estimate",
    "is_initial": true,
    "sequence_number": 1,
    "trigger_event": "application_received",
    "status": "generating",
    "disclosure_due_date": "2024-01-18",
    "created_by": "uuid"
  }
}
```

#### Event: disclosure.package.generated
**Trigger**: Disclosure documents successfully generated
**Consumers**: Delivery Service, Workflow Engine, Quality Control

```json
{
  "event_type": "disclosure.package.generated",
  "event_id": "uuid",
  "timestamp": "2024-01-15T10:31:00Z",
  "correlation_id": "uuid",
  "data": {
    "package_id": "uuid",
    "loan_id": "uuid",
    "disclosure_type": "loan_estimate",
    "status": "generated",
    "documents": [
      {
        "document_id": "uuid",
        "document_type": "loan_estimate",
        "page_count": 3,
        "file_size_bytes": 245678
      }
    ],
    "financial_summary": {
      "loan_amount": 350000.00,
      "interest_rate": 6.875,
      "apr": 7.125,
      "total_closing_costs": 12500.00,
      "cash_to_close": 42500.00
    },
    "generation_duration_ms": 2500
  }
}
```

#### Event: disclosure.package.approved
**Trigger**: Disclosure package approved for delivery
**Consumers**: Delivery Service, Compliance Monitoring

```json
{
  "event_type": "disclosure.package.approved",
  "event_id": "uuid",
  "timestamp": "2024-01-15T11:00:00Z",
  "correlation_id": "uuid",
  "data": {
    "package_id": "uuid",
    "loan_id": "uuid",
    "disclosure_type": "loan_estimate",
    "approved_by": "uuid",
    "approval_notes": "Reviewed and approved",
    "auto_delivery_scheduled": true
  }
}
```

#### Event: disclosure.package.delivered
**Trigger**: Disclosure successfully delivered to recipient
**Consumers**: Compliance Monitoring, Loan Workflow, Audit Log

```json
{
  "event_type": "disclosure.package.delivered",
  "event_id": "uuid",
  "timestamp": "2024-01-15T11:05:00Z",
  "correlation_id": "uuid",
  "data": {
    "package_id": "uuid",
    "loan_id": "uuid",
    "delivery_id": "uuid",
    "disclosure_type": "loan_estimate",
    "recipient": {
      "type": "borrower",
      "id": "uuid",
      "name": "John Q. Borrower",
      "email": "john@email.com"
    },
    "delivery_method": "email",
    "delivered_at": "2024-01-15T11:05:00Z",
    "compliance": {
      "disclosure_issued_date": "2024-01-15",
      "presumed_receipt_date": "2024-01-15",
      "waiting_period_end_date": "2024-01-22",
      "three_day_mail_rule_applied": false
    }
  }
}
```

#### Event: disclosure.package.acknowledged
**Trigger**: Borrower acknowledges receipt of disclosure
**Consumers**: Compliance Monitoring, Loan Workflow, Milestone Tracking

```json
{
  "event_type": "disclosure.package.acknowledged",
  "event_id": "uuid",
  "timestamp": "2024-01-15T15:45:00Z",
  "correlation_id": "uuid",
  "data": {
    "package_id": "uuid",
    "loan_id": "uuid",
    "acknowledgment_id": "uuid",
    "disclosure_type": "loan_estimate",
    "acknowledger": {
      "type": "borrower",
      "id": "uuid",
      "name": "John Q. Borrower"
    },
    "acknowledgment_method": "electronic_signature",
    "acknowledged_at": "2024-01-15T15:45:00Z",
    "is_intent_to_proceed": true,
    "itp_details": {
      "fee_amount": 500.00,
      "fee_collected": true
    },
    "all_borrowers_acknowledged": true
  }
}
```

#### Event: disclosure.package.revised
**Trigger**: Revised disclosure package created
**Consumers**: Compliance Monitoring, Tolerance Tracking, Audit Log

```json
{
  "event_type": "disclosure.package.revised",
  "event_id": "uuid",
  "timestamp": "2024-01-20T10:00:00Z",
  "correlation_id": "uuid",
  "data": {
    "package_id": "uuid",
    "original_package_id": "uuid",
    "loan_id": "uuid",
    "disclosure_type": "loan_estimate",
    "sequence_number": 2,
    "change_reason": {
      "category": "changed_circumstance",
      "type": "rate_lock_extension",
      "is_valid": true,
      "description": "Rate lock expired, borrower requested extension"
    },
    "changes": {
      "interest_rate": {
        "original": 6.875,
        "new": 7.125
      },
      "fees_changed": true,
      "total_change_amount": 750.00
    },
    "redisclosure_deadline": "2024-01-23"
  }
}
```

### 3.2 Tolerance Events

#### Event: disclosure.tolerance.calculated
**Trigger**: Tolerance calculated between LE and CD
**Consumers**: Compliance Monitoring, Quality Control

```json
{
  "event_type": "disclosure.tolerance.calculated",
  "event_id": "uuid",
  "timestamp": "2024-02-10T10:00:00Z",
  "correlation_id": "uuid",
  "data": {
    "loan_id": "uuid",
    "le_package_id": "uuid",
    "cd_package_id": "uuid",
    "calculation_date": "2024-02-10",
    "tolerance_results": {
      "zero_tolerance": {
        "le_total": 6400.00,
        "cd_total": 6400.00,
        "variance": 0.00,
        "compliant": true
      },
      "ten_percent_tolerance": {
        "le_total": 3500.00,
        "cd_total": 3650.00,
        "variance": 150.00,
        "allowed": 350.00,
        "compliant": true
      }
    },
    "overall_compliant": true,
    "cure_required": false,
    "cure_amount": 0.00
  }
}
```

#### Event: disclosure.tolerance.violation
**Trigger**: Tolerance violation detected
**Consumers**: Compliance Monitoring, Quality Control, Management Alerts

```json
{
  "event_type": "disclosure.tolerance.violation",
  "event_id": "uuid",
  "timestamp": "2024-02-10T10:00:00Z",
  "correlation_id": "uuid",
  "severity": "high",
  "data": {
    "loan_id": "uuid",
    "loan_number": "LN-2024-001234",
    "le_package_id": "uuid",
    "cd_package_id": "uuid",
    "violation_details": {
      "category": "zero_tolerance",
      "le_total": 6400.00,
      "cd_total": 6650.00,
      "variance": 250.00,
      "allowed_variance": 0.00,
      "excess_amount": 250.00
    },
    "cure_required": true,
    "cure_amount": 250.00,
    "cure_deadline": "2024-04-10",
    "responsible_party": "lender"
  }
}
```

### 3.3 Document Events

#### Event: disclosure.document.generated
**Trigger**: Individual disclosure document generated
**Consumers**: Document Management, Storage Service

```json
{
  "event_type": "disclosure.document.generated",
  "event_id": "uuid",
  "timestamp": "2024-01-15T10:31:00Z",
  "correlation_id": "uuid",
  "data": {
    "document_id": "uuid",
    "package_id": "uuid",
    "loan_id": "uuid",
    "document_type": "loan_estimate",
    "template_id": "uuid",
    "template_version": "1.0.0",
    "output_format": "pdf",
    "file_size_bytes": 245678,
    "page_count": 3,
    "document_hash": "sha256:abc123...",
    "storage_location": "s3://los-disclosures/...",
    "generated_at": "2024-01-15T10:31:00Z"
  }
}
```

#### Event: disclosure.document.signed
**Trigger**: Document electronically signed
**Consumers**: Document Management, Workflow Engine

```json
{
  "event_type": "disclosure.document.signed",
  "event_id": "uuid",
  "timestamp": "2024-01-15T16:00:00Z",
  "correlation_id": "uuid",
  "data": {
    "document_id": "uuid",
    "package_id": "uuid",
    "loan_id": "uuid",
    "signer": {
      "type": "borrower",
      "id": "uuid",
      "name": "John Q. Borrower"
    },
    "signature_method": "electronic",
    "esign_envelope_id": "ENV-12345",
    "signed_at": "2024-01-15T16:00:00Z",
    "certificate_url": "/documents/uuid/certificate"
  }
}
```

### 3.4 Compliance Events

#### Event: disclosure.compliance.warning
**Trigger**: Compliance warning detected
**Consumers**: Compliance Monitoring, Alert System

```json
{
  "event_type": "disclosure.compliance.warning",
  "event_id": "uuid",
  "timestamp": "2024-01-17T08:00:00Z",
  "correlation_id": "uuid",
  "severity": "medium",
  "data": {
    "loan_id": "uuid",
    "loan_number": "LN-2024-001234",
    "warning_type": "le_deadline_approaching",
    "warning_details": {
      "application_date": "2024-01-15",
      "le_due_date": "2024-01-18",
      "hours_remaining": 24,
      "le_generated": false,
      "le_delivered": false
    },
    "recommended_action": "Generate and deliver LE immediately"
  }
}
```

#### Event: disclosure.compliance.violation
**Trigger**: Compliance violation detected
**Consumers**: Compliance Monitoring, Management Alerts, Audit Log

```json
{
  "event_type": "disclosure.compliance.violation",
  "event_id": "uuid",
  "timestamp": "2024-01-19T08:00:00Z",
  "correlation_id": "uuid",
  "severity": "critical",
  "data": {
    "loan_id": "uuid",
    "loan_number": "LN-2024-001234",
    "violation_type": "le_timing_violation",
    "violation_details": {
      "requirement": "LE must be delivered within 3 business days",
      "application_date": "2024-01-15",
      "le_due_date": "2024-01-18",
      "le_delivered_date": null,
      "days_overdue": 1
    },
    "remediation_required": true,
    "regulatory_reference": "12 CFR 1026.19(e)(1)(iii)"
  }
}
```

---

## 4. Integration Error Handling

### 4.1 Retry Policies

| Integration | Max Retries | Initial Delay | Backoff | Max Delay |
|-------------|-------------|---------------|---------|-----------|
| eSignature | 5 | 5s | Exponential (2x) | 5m |
| Email | 3 | 10s | Exponential (2x) | 2m |
| Portal | 3 | 5s | Linear (+5s) | 30s |
| Print/Mail | 3 | 1m | Exponential (2x) | 15m |
| Doc Vendor | 5 | 30s | Exponential (2x) | 10m |
| Storage | 3 | 1s | Exponential (2x) | 30s |

### 4.2 Circuit Breaker Settings

```yaml
circuit_breakers:
  esign_service:
    failure_threshold: 5
    success_threshold: 3
    timeout: 30s
    half_open_requests: 3

  email_service:
    failure_threshold: 10
    success_threshold: 5
    timeout: 60s
    half_open_requests: 5

  docgen_service:
    failure_threshold: 3
    success_threshold: 2
    timeout: 120s
    half_open_requests: 2
```

### 4.3 Fallback Strategies

| Integration | Primary | Fallback | Manual Fallback |
|-------------|---------|----------|-----------------|
| eSignature | DocuSign | Adobe Sign | Portal + wet signature |
| Email | SendGrid | Amazon SES | USPS mail |
| Doc Generation | Vendor API | Internal engine | Manual generation |
| Storage | S3 Primary | S3 Replica | Local storage |

---

## 5. Integration Monitoring

### 5.1 Health Check Endpoints

```yaml
health_checks:
  - name: esign_health
    endpoint: /health/esign
    interval: 30s
    timeout: 10s
    failure_threshold: 3

  - name: email_health
    endpoint: /health/email
    interval: 60s
    timeout: 15s
    failure_threshold: 3

  - name: docgen_health
    endpoint: /health/docgen
    interval: 60s
    timeout: 30s
    failure_threshold: 2
```

### 5.2 Metrics Collected

| Metric | Type | Labels |
|--------|------|--------|
| integration_request_total | Counter | integration, operation, status |
| integration_request_duration_seconds | Histogram | integration, operation |
| integration_errors_total | Counter | integration, error_type |
| integration_circuit_breaker_state | Gauge | integration |
| integration_retry_total | Counter | integration, attempt |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-01-15 | Integration Team | Initial integration specification |
| 1.1 | 2024-02-01 | Integration Team | Added DocGen vendor integration |
| 1.2 | 2024-02-15 | Integration Team | Enhanced event payloads |
