# Module 06: Document Management System (DMS) - API Contract

## Overview

This document defines the complete REST API contract for the Document Management System module. All endpoints follow RESTful conventions and use JSON for request/response payloads.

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
| `Authorization` | Yes | Bearer token from Auth0 or API key |
| `X-Tenant-ID` | Yes | UUID of the tenant context |
| `X-Request-ID` | No | Client-generated UUID for request tracing |
| `X-Idempotency-Key` | No | UUID for idempotent POST/PUT/DELETE requests |
| `Content-Type` | Yes | `application/json` or `multipart/form-data` for uploads |
| `Accept` | No | `application/json` (default) |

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

## Rate Limiting

| Endpoint Category | Authenticated User | API Key (Standard) | API Key (Premium) |
|-------------------|-------------------|-------------------|-------------------|
| Read operations | 1000/min | 60/min | 300/min |
| Upload operations | 50/min | 20/min | 100/min |
| Download operations | 200/min | 30/min | 150/min |
| Classification | 100/min | 20/min | 100/min |
| eSignature operations | 50/min | 10/min | 50/min |

## Error Response Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid parameters",
    "details": [
      {
        "field": "file_size",
        "code": "FILE_TOO_LARGE",
        "message": "File size exceeds maximum allowed (25MB)"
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
| 400 | `INVALID_FILE_TYPE` | File type not allowed |
| 400 | `FILE_TOO_LARGE` | File exceeds size limit |
| 401 | `UNAUTHORIZED` | Missing or invalid authentication |
| 403 | `FORBIDDEN` | Insufficient permissions |
| 404 | `NOT_FOUND` | Resource not found |
| 409 | `CONFLICT` | Resource conflict |
| 413 | `PAYLOAD_TOO_LARGE` | Request body too large |
| 422 | `UNPROCESSABLE_ENTITY` | Business rule violation |
| 423 | `DOCUMENT_LOCKED` | Document is locked for editing |
| 429 | `RATE_LIMITED` | Rate limit exceeded |
| 500 | `INTERNAL_ERROR` | Internal server error |
| 503 | `SERVICE_UNAVAILABLE` | Service temporarily unavailable |

---

## Document Management Endpoints

### Upload Document (Pre-Signed URL)

Initiates a document upload by generating a pre-signed S3 URL.

```
POST /dms/documents/upload-url
```

**Authorization:** `documents:create`

**Request Body:**

```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440001",
  "borrower_id": "550e8400-e29b-41d4-a716-446655440002",
  "document_type_id": "550e8400-e29b-41d4-a716-446655440003",
  "file_name": "paystub_january_2025.pdf",
  "mime_type": "application/pdf",
  "file_size_bytes": 125000,
  "title": "January 2025 Pay Stub",
  "description": "Pay stub for period ending 01/15/2025",
  "document_date": "2025-01-15",
  "source": "upload",
  "metadata": {
    "uploaded_from": "web_app"
  }
}
```

**Validation Rules:**

| Field | Rules |
|-------|-------|
| `loan_id` | Optional, valid UUID, must exist |
| `borrower_id` | Optional, valid UUID, must exist |
| `document_type_id` | Optional, valid UUID, must exist |
| `file_name` | Required, 1-255 characters |
| `mime_type` | Required, must be in allowed types |
| `file_size_bytes` | Required, positive integer, max 25MB default |
| `title` | Optional, max 255 characters |
| `document_date` | Optional, valid date |

**Response: 201 Created**

```json
{
  "data": {
    "document_id": "550e8400-e29b-41d4-a716-446655440004",
    "document_number": "DOC-2025-000123",
    "upload": {
      "url": "https://los-documents.s3.amazonaws.com/tenant_xxx/...",
      "method": "PUT",
      "headers": {
        "Content-Type": "application/pdf",
        "x-amz-meta-document-id": "550e8400-e29b-41d4-a716-446655440004"
      },
      "expires_at": "2025-01-15T16:00:00Z"
    },
    "status": "uploading",
    "created_at": "2025-01-15T15:00:00Z"
  }
}
```

### Complete Document Upload

Confirms upload completion and triggers processing.

```
POST /dms/documents/{document_id}/complete-upload
```

**Authorization:** `documents:create`

**Request Body:**

```json
{
  "s3_etag": "\"d41d8cd98f00b204e9800998ecf8427e\"",
  "trigger_classification": true,
  "trigger_virus_scan": true
}
```

**Response: 200 OK**

```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440004",
    "document_number": "DOC-2025-000123",
    "status": "processing",
    "virus_scan_status": "pending",
    "classification_status": "processing",
    "processing_jobs": [
      {
        "job_type": "virus_scan",
        "job_id": "job-uuid-1",
        "status": "queued"
      },
      {
        "job_type": "classification",
        "job_id": "job-uuid-2",
        "status": "queued"
      }
    ]
  }
}
```

### Direct Document Upload

Uploads document directly via multipart form data (for smaller files).

```
POST /dms/documents
```

**Authorization:** `documents:create`

**Content-Type:** `multipart/form-data`

**Form Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `file` | File | Yes | The document file |
| `loan_id` | UUID | No | Associated loan |
| `borrower_id` | UUID | No | Associated borrower |
| `document_type_id` | UUID | No | Document type |
| `title` | String | No | Document title |
| `description` | String | No | Description |
| `document_date` | Date | No | Date of document |
| `metadata` | JSON | No | Additional metadata |

**Response: 201 Created**

```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440004",
    "document_number": "DOC-2025-000123",
    "file_name": "paystub_january_2025.pdf",
    "original_file_name": "paystub_january_2025.pdf",
    "file_size_bytes": 125000,
    "mime_type": "application/pdf",
    "status": "processing",
    "virus_scan_status": "pending",
    "classification_status": "pending",
    "created_at": "2025-01-15T15:00:00Z"
  }
}
```

### List Documents

Retrieves paginated list of documents.

```
GET /dms/documents
```

**Authorization:** `documents:read`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number |
| `per_page` | integer | 20 | Items per page (max 100) |
| `sort` | string | `created_at` | Sort field |
| `order` | string | `desc` | Sort order |
| `loan_id` | uuid | | Filter by loan |
| `borrower_id` | uuid | | Filter by borrower |
| `document_type_id` | uuid | | Filter by type |
| `category_id` | uuid | | Filter by category |
| `status` | string | | Filter by status |
| `classification_status` | string | | Filter by classification status |
| `review_status` | string | | Filter by review status |
| `search` | string | | Search in title, filename |
| `created_after` | datetime | | Filter by creation date |
| `created_before` | datetime | | Filter by creation date |
| `expiring_before` | date | | Documents expiring before date |
| `tag` | string | | Filter by tag slug |
| `include` | string | | Include relations |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440004",
      "document_number": "DOC-2025-000123",
      "title": "January 2025 Pay Stub",
      "file_name": "paystub_january_2025.pdf",
      "original_file_name": "paystub_january_2025.pdf",
      "file_size_bytes": 125000,
      "mime_type": "application/pdf",
      "page_count": 2,
      "document_type": {
        "id": "550e8400-e29b-41d4-a716-446655440003",
        "name": "Pay Stub",
        "category": {
          "id": "cat-uuid",
          "name": "Income Documentation"
        }
      },
      "loan_id": "550e8400-e29b-41d4-a716-446655440001",
      "borrower_id": "550e8400-e29b-41d4-a716-446655440002",
      "status": "active",
      "classification_status": "classified",
      "classification_confidence": 0.95,
      "extraction_status": "completed",
      "review_status": "approved",
      "document_date": "2025-01-15",
      "expiration_date": "2025-02-14",
      "source": "upload",
      "created_at": "2025-01-15T15:00:00Z",
      "updated_at": "2025-01-15T15:30:00Z",
      "tags": [
        {"id": "tag-uuid", "name": "Verified", "color": "#10B981"}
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

### Get Document

Retrieves a single document by ID.

```
GET /dms/documents/{document_id}
```

**Authorization:** `documents:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `include` | string | Include relations (`versions`, `classifications`, `extractions`, `tags`, `review_history`) |

**Response: 200 OK**

```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440004",
    "document_number": "DOC-2025-000123",
    "title": "January 2025 Pay Stub",
    "description": "Pay stub for period ending 01/15/2025",
    "file_name": "paystub_january_2025.pdf",
    "original_file_name": "paystub_january_2025.pdf",
    "file_size_bytes": 125000,
    "mime_type": "application/pdf",
    "page_count": 2,
    "current_version_number": 1,
    "document_type": {
      "id": "550e8400-e29b-41d4-a716-446655440003",
      "name": "Pay Stub",
      "slug": "paystub",
      "category": {
        "id": "cat-uuid",
        "name": "Income Documentation",
        "slug": "income"
      }
    },
    "loan_id": "550e8400-e29b-41d4-a716-446655440001",
    "borrower_id": "550e8400-e29b-41d4-a716-446655440002",
    "status": "active",
    "classification_status": "classified",
    "classification_confidence": 0.95,
    "classification_method": "ai_auto",
    "classified_at": "2025-01-15T15:05:00Z",
    "extraction_status": "completed",
    "extracted_at": "2025-01-15T15:10:00Z",
    "virus_scan_status": "clean",
    "virus_scan_at": "2025-01-15T15:02:00Z",
    "review_status": "approved",
    "reviewed_at": "2025-01-15T16:00:00Z",
    "reviewed_by": {
      "id": "user-uuid",
      "display_name": "Jane Processor"
    },
    "document_date": "2025-01-15",
    "effective_date": "2025-01-15",
    "expiration_date": "2025-02-14",
    "source": "upload",
    "source_details": {},
    "uploaded_by_type": "user",
    "esign_envelope_id": null,
    "document_request_id": null,
    "stacking_position": 5,
    "retention_until": "2032-01-15T15:00:00Z",
    "retention_policy": "standard_7_year",
    "created_at": "2025-01-15T15:00:00Z",
    "created_by": {
      "id": "user-uuid",
      "display_name": "John Processor"
    },
    "updated_at": "2025-01-15T16:00:00Z",
    "version": 3,
    "versions": [
      {
        "id": "version-uuid-1",
        "version_number": 1,
        "file_name": "paystub_january_2025.pdf",
        "file_size_bytes": 125000,
        "page_count": 2,
        "change_type": "initial",
        "created_at": "2025-01-15T15:00:00Z"
      }
    ],
    "extractions": {
      "employer_name": {
        "value": "ABC Corporation",
        "confidence": 0.97
      },
      "employee_name": {
        "value": "John Smith",
        "confidence": 0.98
      },
      "pay_period_end": {
        "value": "2025-01-15",
        "confidence": 0.95
      },
      "gross_pay": {
        "value": 4250.00,
        "confidence": 0.96
      },
      "ytd_gross": {
        "value": 4250.00,
        "confidence": 0.94
      }
    },
    "tags": [
      {"id": "tag-uuid", "name": "Verified", "slug": "verified", "color": "#10B981"}
    ]
  }
}
```

### Update Document

Updates document metadata.

```
PUT /dms/documents/{document_id}
```

**Authorization:** `documents:update`

**Request Body:**

```json
{
  "title": "Updated Title",
  "description": "Updated description",
  "document_type_id": "new-type-uuid",
  "document_date": "2025-01-15",
  "effective_date": "2025-01-15",
  "stacking_position": 10,
  "version": 3
}
```

**Response: 200 OK**

```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440004",
    "title": "Updated Title",
    "updated_at": "2025-01-15T17:00:00Z",
    "version": 4
  }
}
```

### Delete Document

Soft-deletes a document.

```
DELETE /dms/documents/{document_id}
```

**Authorization:** `documents:delete`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `reason` | string | Reason for deletion (required) |
| `permanent` | boolean | Hard delete (requires elevated permission) |

**Response: 204 No Content**

### Download Document

Generates a pre-signed URL for document download.

```
GET /dms/documents/{document_id}/download
```

**Authorization:** `documents:download`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `version` | integer | current | Specific version to download |
| `disposition` | string | attachment | `attachment` or `inline` |
| `expires_in` | integer | 3600 | URL expiration in seconds (max 86400) |

**Response: 200 OK**

```json
{
  "data": {
    "download_url": "https://los-documents.s3.amazonaws.com/...",
    "file_name": "paystub_january_2025.pdf",
    "mime_type": "application/pdf",
    "file_size_bytes": 125000,
    "expires_at": "2025-01-15T16:00:00Z"
  }
}
```

### Get Document Thumbnail

Retrieves document thumbnail/preview.

```
GET /dms/documents/{document_id}/thumbnail
```

**Authorization:** `documents:read`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number for multi-page docs |
| `width` | integer | 200 | Thumbnail width |
| `height` | integer | 200 | Thumbnail height |

**Response: 200 OK**

```json
{
  "data": {
    "thumbnail_url": "https://los-thumbnails.s3.amazonaws.com/...",
    "width": 200,
    "height": 200,
    "page": 1,
    "total_pages": 2,
    "expires_at": "2025-01-15T16:00:00Z"
  }
}
```

---

## Document Version Endpoints

### Upload New Version

Uploads a new version of an existing document.

```
POST /dms/documents/{document_id}/versions
```

**Authorization:** `documents:update`

**Content-Type:** `multipart/form-data`

**Form Fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `file` | File | Yes | The new version file |
| `change_summary` | String | No | Description of changes |
| `change_type` | String | Yes | Type: `replacement`, `annotation`, `correction`, `signed`, `redacted` |

**Response: 201 Created**

```json
{
  "data": {
    "id": "version-uuid-2",
    "document_id": "550e8400-e29b-41d4-a716-446655440004",
    "version_number": 2,
    "file_name": "paystub_january_2025_v2.pdf",
    "file_size_bytes": 130000,
    "page_count": 2,
    "change_type": "correction",
    "change_summary": "Corrected employer name",
    "previous_version_id": "version-uuid-1",
    "created_at": "2025-01-15T18:00:00Z"
  }
}
```

### List Document Versions

Retrieves all versions of a document.

```
GET /dms/documents/{document_id}/versions
```

**Authorization:** `documents:read`

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "version-uuid-2",
      "version_number": 2,
      "version_label": null,
      "file_name": "paystub_january_2025_v2.pdf",
      "file_size_bytes": 130000,
      "page_count": 2,
      "change_type": "correction",
      "change_summary": "Corrected employer name",
      "previous_version_id": "version-uuid-1",
      "status": "active",
      "virus_scan_status": "clean",
      "created_at": "2025-01-15T18:00:00Z",
      "created_by": {
        "id": "user-uuid",
        "display_name": "Jane Processor"
      }
    },
    {
      "id": "version-uuid-1",
      "version_number": 1,
      "file_name": "paystub_january_2025.pdf",
      "file_size_bytes": 125000,
      "page_count": 2,
      "change_type": "initial",
      "change_summary": null,
      "previous_version_id": null,
      "status": "archived",
      "virus_scan_status": "clean",
      "created_at": "2025-01-15T15:00:00Z",
      "created_by": {
        "id": "user-uuid",
        "display_name": "John Processor"
      }
    }
  ]
}
```

### Restore Previous Version

Restores a previous version as the current version.

```
POST /dms/documents/{document_id}/versions/{version_id}/restore
```

**Authorization:** `documents:update`

**Request Body:**

```json
{
  "reason": "Reverting to correct version"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "id": "version-uuid-3",
    "version_number": 3,
    "change_type": "replacement",
    "change_summary": "Restored from version 1: Reverting to correct version",
    "created_at": "2025-01-15T19:00:00Z"
  }
}
```

---

## Document Classification Endpoints

### Classify Document

Triggers AI classification for a document.

```
POST /dms/documents/{document_id}/classify
```

**Authorization:** `documents:classify`

**Request Body:**

```json
{
  "force_reclassify": false,
  "classification_options": {
    "use_enhanced_model": true,
    "include_alternatives": true,
    "min_confidence_threshold": 0.70
  }
}
```

**Response: 202 Accepted**

```json
{
  "data": {
    "job_id": "classification-job-uuid",
    "document_id": "550e8400-e29b-41d4-a716-446655440004",
    "status": "processing",
    "estimated_completion_seconds": 10
  }
}
```

### Get Classification Result

Retrieves classification results.

```
GET /dms/documents/{document_id}/classification
```

**Authorization:** `documents:read`

**Response: 200 OK**

```json
{
  "data": {
    "id": "classification-uuid",
    "document_id": "550e8400-e29b-41d4-a716-446655440004",
    "predicted_type": {
      "id": "type-uuid",
      "name": "Pay Stub",
      "category": "Income Documentation"
    },
    "confidence_score": 0.95,
    "alternative_classifications": [
      {
        "type_id": "type-uuid-2",
        "type_name": "Earnings Statement",
        "confidence": 0.78
      }
    ],
    "classification_model": "document_classifier_v3",
    "model_version": "3.2.1",
    "processing_time_ms": 1250,
    "features_extracted": {
      "keywords_found": ["Pay Period", "Gross Pay", "Net Pay", "Employer"],
      "form_type_detected": "pay_stub"
    },
    "human_review_required": false,
    "human_confirmed": null,
    "status": "active",
    "created_at": "2025-01-15T15:05:00Z"
  }
}
```

### Confirm Classification

Manually confirms or corrects AI classification.

```
POST /dms/documents/{document_id}/classification/confirm
```

**Authorization:** `documents:classify`

**Request Body:**

```json
{
  "confirmed_type_id": "type-uuid",
  "notes": "Confirmed as pay stub - company logo matches employer"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "id": "classification-uuid",
    "predicted_type_id": "original-type-uuid",
    "confirmed_type_id": "type-uuid",
    "human_confirmed": true,
    "confirmed_by": {
      "id": "user-uuid",
      "display_name": "Jane Processor"
    },
    "confirmed_at": "2025-01-15T16:00:00Z",
    "confirmation_notes": "Confirmed as pay stub - company logo matches employer"
  }
}
```

---

## Document Extraction Endpoints

### Extract Data from Document

Triggers OCR data extraction.

```
POST /dms/documents/{document_id}/extract
```

**Authorization:** `documents:extract`

**Request Body:**

```json
{
  "extraction_template_id": "paystub_template_v2",
  "extraction_options": {
    "fields": ["employer_name", "employee_name", "gross_pay", "net_pay", "pay_period"],
    "include_raw_text": false,
    "confidence_threshold": 0.80
  }
}
```

**Response: 202 Accepted**

```json
{
  "data": {
    "job_id": "extraction-job-uuid",
    "document_id": "550e8400-e29b-41d4-a716-446655440004",
    "status": "processing",
    "estimated_completion_seconds": 15
  }
}
```

### Get Extraction Results

Retrieves extraction results.

```
GET /dms/documents/{document_id}/extraction
```

**Authorization:** `documents:read`

**Response: 200 OK**

```json
{
  "data": {
    "id": "extraction-uuid",
    "document_id": "550e8400-e29b-41d4-a716-446655440004",
    "extraction_template_id": "paystub_template_v2",
    "extraction_status": "completed",
    "overall_confidence": 0.94,
    "fields_extracted": 8,
    "fields_validated": 8,
    "fields_failed": 0,
    "extracted_data": {
      "employer_name": {
        "value": "ABC Corporation",
        "raw_value": "ABC CORPORATION",
        "confidence": 0.97,
        "page": 1,
        "validation_status": "valid"
      },
      "employee_name": {
        "value": "John Smith",
        "raw_value": "JOHN SMITH",
        "confidence": 0.98,
        "page": 1,
        "validation_status": "valid"
      },
      "pay_period_start": {
        "value": "2025-01-01",
        "raw_value": "01/01/2025",
        "confidence": 0.92,
        "page": 1,
        "validation_status": "valid"
      },
      "pay_period_end": {
        "value": "2025-01-15",
        "raw_value": "01/15/2025",
        "confidence": 0.93,
        "page": 1,
        "validation_status": "valid"
      },
      "gross_pay": {
        "value": 4250.00,
        "raw_value": "$4,250.00",
        "confidence": 0.96,
        "page": 1,
        "validation_status": "valid"
      },
      "net_pay": {
        "value": 3150.00,
        "raw_value": "$3,150.00",
        "confidence": 0.95,
        "page": 1,
        "validation_status": "valid"
      },
      "ytd_gross": {
        "value": 4250.00,
        "raw_value": "$4,250.00",
        "confidence": 0.94,
        "page": 1,
        "validation_status": "valid"
      },
      "ytd_net": {
        "value": 3150.00,
        "raw_value": "$3,150.00",
        "confidence": 0.93,
        "page": 1,
        "validation_status": "valid"
      }
    },
    "requires_review": false,
    "reviewed": true,
    "reviewed_by": {
      "id": "user-uuid",
      "display_name": "Jane Processor"
    },
    "reviewed_at": "2025-01-15T16:00:00Z",
    "ocr_engine": "textract",
    "processing_time_ms": 2500,
    "created_at": "2025-01-15T15:10:00Z"
  }
}
```

### Correct Extraction Field

Corrects an extracted field value.

```
PUT /dms/documents/{document_id}/extraction/fields/{field_name}
```

**Authorization:** `documents:extract`

**Request Body:**

```json
{
  "corrected_value": "ABC Corporation Inc.",
  "reason": "Corrected company legal name"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "field_name": "employer_name",
    "original_value": "ABC Corporation",
    "corrected_value": "ABC Corporation Inc.",
    "was_corrected": true,
    "corrected_by": {
      "id": "user-uuid",
      "display_name": "Jane Processor"
    },
    "corrected_at": "2025-01-15T17:00:00Z",
    "correction_reason": "Corrected company legal name"
  }
}
```

---

## eSignature Endpoints

### Create eSignature Envelope

Creates a new DocuSign envelope.

```
POST /dms/esign/envelopes
```

**Authorization:** `esign:create`

**Request Body:**

```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440001",
  "envelope_name": "Initial Disclosure Package",
  "email_subject": "Please Sign: Initial Disclosures for Your Loan",
  "email_body": "Dear {{recipient_name}},\n\nPlease review and sign the attached documents...",
  "signing_order_type": "sequential",
  "expiration_days": 30,
  "reminder_enabled": true,
  "reminder_frequency_days": 3,
  "recipients": [
    {
      "borrower_id": "borrower-uuid-1",
      "recipient_type": "signer",
      "role_name": "Primary Borrower",
      "routing_order": 1,
      "authentication_method": "sms",
      "phone_number": "+15551234567"
    },
    {
      "borrower_id": "borrower-uuid-2",
      "recipient_type": "signer",
      "role_name": "Co-Borrower",
      "routing_order": 2,
      "authentication_method": "none"
    },
    {
      "email": "processor@lender.com",
      "name": "Loan Processor",
      "recipient_type": "carbon_copy",
      "routing_order": 3
    }
  ],
  "documents": [
    {
      "source_document_id": "doc-uuid-1",
      "document_name": "Loan Estimate",
      "document_order": 1
    },
    {
      "source_document_id": "doc-uuid-2",
      "document_name": "Intent to Proceed",
      "document_order": 2
    }
  ]
}
```

**Response: 201 Created**

```json
{
  "data": {
    "id": "envelope-uuid",
    "docusign_envelope_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "envelope_name": "Initial Disclosure Package",
    "status": "created",
    "loan_id": "550e8400-e29b-41d4-a716-446655440001",
    "signing_order_type": "sequential",
    "expiration_date": "2025-02-14T15:00:00Z",
    "recipients": [
      {
        "id": "recipient-uuid-1",
        "name": "John Borrower",
        "email": "john@email.com",
        "recipient_type": "signer",
        "routing_order": 1,
        "status": "created"
      },
      {
        "id": "recipient-uuid-2",
        "name": "Jane Borrower",
        "email": "jane@email.com",
        "recipient_type": "signer",
        "routing_order": 2,
        "status": "created"
      }
    ],
    "documents": [
      {
        "id": "esign-doc-uuid-1",
        "document_name": "Loan Estimate",
        "document_order": 1,
        "status": "pending"
      },
      {
        "id": "esign-doc-uuid-2",
        "document_name": "Intent to Proceed",
        "document_order": 2,
        "status": "pending"
      }
    ],
    "created_at": "2025-01-15T15:00:00Z"
  }
}
```

### Send Envelope

Sends an envelope for signing.

```
POST /dms/esign/envelopes/{envelope_id}/send
```

**Authorization:** `esign:send`

**Response: 200 OK**

```json
{
  "data": {
    "id": "envelope-uuid",
    "docusign_envelope_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "status": "sent",
    "sent_at": "2025-01-15T15:30:00Z"
  }
}
```

### Get Envelope Status

Retrieves envelope status and details.

```
GET /dms/esign/envelopes/{envelope_id}
```

**Authorization:** `esign:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `include` | string | Include relations (`recipients`, `documents`, `events`) |

**Response: 200 OK**

```json
{
  "data": {
    "id": "envelope-uuid",
    "docusign_envelope_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "envelope_name": "Initial Disclosure Package",
    "status": "signed",
    "loan_id": "550e8400-e29b-41d4-a716-446655440001",
    "signing_order_type": "sequential",
    "sent_at": "2025-01-15T15:30:00Z",
    "delivered_at": "2025-01-15T15:31:00Z",
    "signed_at": "2025-01-15T16:45:00Z",
    "completed_at": null,
    "expiration_date": "2025-02-14T15:00:00Z",
    "recipients": [
      {
        "id": "recipient-uuid-1",
        "name": "John Borrower",
        "email": "john@email.com",
        "recipient_type": "signer",
        "routing_order": 1,
        "status": "signed",
        "sent_at": "2025-01-15T15:30:00Z",
        "delivered_at": "2025-01-15T15:31:00Z",
        "signed_at": "2025-01-15T16:15:00Z"
      },
      {
        "id": "recipient-uuid-2",
        "name": "Jane Borrower",
        "email": "jane@email.com",
        "recipient_type": "signer",
        "routing_order": 2,
        "status": "signed",
        "sent_at": "2025-01-15T16:15:00Z",
        "delivered_at": "2025-01-15T16:16:00Z",
        "signed_at": "2025-01-15T16:45:00Z"
      }
    ],
    "documents": [
      {
        "id": "esign-doc-uuid-1",
        "document_name": "Loan Estimate",
        "status": "signed",
        "signed_document_id": "signed-doc-uuid-1"
      }
    ],
    "created_at": "2025-01-15T15:00:00Z",
    "updated_at": "2025-01-15T16:45:00Z"
  }
}
```

### List Envelopes

Lists eSignature envelopes.

```
GET /dms/esign/envelopes
```

**Authorization:** `esign:read`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number |
| `per_page` | integer | 20 | Items per page |
| `loan_id` | uuid | | Filter by loan |
| `status` | string | | Filter by status |
| `created_after` | datetime | | Filter by creation date |
| `created_before` | datetime | | Filter by creation date |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "envelope-uuid",
      "docusign_envelope_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "envelope_name": "Initial Disclosure Package",
      "status": "signed",
      "loan_id": "550e8400-e29b-41d4-a716-446655440001",
      "sent_at": "2025-01-15T15:30:00Z",
      "signed_at": "2025-01-15T16:45:00Z",
      "recipient_count": 2,
      "document_count": 2,
      "created_at": "2025-01-15T15:00:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 25
  }
}
```

### Void Envelope

Voids an envelope (cancels signing).

```
POST /dms/esign/envelopes/{envelope_id}/void
```

**Authorization:** `esign:void`

**Request Body:**

```json
{
  "reason": "Document correction required"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "id": "envelope-uuid",
    "status": "voided",
    "voided_at": "2025-01-15T17:00:00Z",
    "void_reason": "Document correction required"
  }
}
```

### Resend Envelope

Resends envelope to pending recipients.

```
POST /dms/esign/envelopes/{envelope_id}/resend
```

**Authorization:** `esign:send`

**Request Body:**

```json
{
  "recipient_ids": ["recipient-uuid-2"]
}
```

**Response: 200 OK**

```json
{
  "data": {
    "resent_to": [
      {
        "id": "recipient-uuid-2",
        "name": "Jane Borrower",
        "email": "jane@email.com"
      }
    ],
    "resent_at": "2025-01-15T18:00:00Z"
  }
}
```

### Get Embedded Signing URL

Generates URL for embedded signing experience.

```
POST /dms/esign/envelopes/{envelope_id}/recipients/{recipient_id}/signing-url
```

**Authorization:** `esign:sign`

**Request Body:**

```json
{
  "return_url": "https://app.lender.com/loan/123/documents?signed=true",
  "authentication_method": "none"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "signing_url": "https://app.docusign.com/signing/...",
    "expires_at": "2025-01-15T16:00:00Z"
  }
}
```

### Download Signed Documents

Downloads completed signed documents.

```
GET /dms/esign/envelopes/{envelope_id}/download
```

**Authorization:** `esign:download`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `include_certificate` | boolean | Include certificate of completion |
| `document_id` | uuid | Specific document only |

**Response: 200 OK**

```json
{
  "data": {
    "download_url": "https://los-documents.s3.amazonaws.com/...",
    "file_name": "signed_documents.zip",
    "file_size_bytes": 500000,
    "expires_at": "2025-01-15T16:00:00Z",
    "documents": [
      {
        "id": "esign-doc-uuid-1",
        "document_name": "Loan Estimate - Signed",
        "file_size_bytes": 250000
      },
      {
        "id": "certificate",
        "document_name": "Certificate of Completion",
        "file_size_bytes": 50000
      }
    ]
  }
}
```

---

## Document Request Endpoints

### Create Document Request

Creates a new document request for borrowers.

```
POST /dms/requests
```

**Authorization:** `document_requests:create`

**Request Body:**

```json
{
  "loan_id": "550e8400-e29b-41d4-a716-446655440001",
  "borrower_id": "borrower-uuid-1",
  "title": "Additional Income Documentation Needed",
  "message": "Please upload the following documents to continue processing your loan application.",
  "due_date": "2025-01-22",
  "delivery_method": "both",
  "delivery_email": "john@email.com",
  "delivery_phone": "+15551234567",
  "priority": "high",
  "reminder_enabled": true,
  "reminder_frequency_days": 2,
  "max_reminders": 5,
  "condition_id": "condition-uuid",
  "items": [
    {
      "document_type_id": "type-uuid-1",
      "item_name": "Most Recent Pay Stub",
      "description": "Pay stub dated within the last 30 days",
      "instructions": "Please ensure the document shows your name, employer name, pay period dates, and year-to-date earnings.",
      "is_required": true,
      "min_files": 1,
      "max_files": 2
    },
    {
      "document_type_id": "type-uuid-2",
      "item_name": "Bank Statements (2 months)",
      "description": "Most recent 2 months of bank statements",
      "instructions": "All pages required, including blank pages.",
      "is_required": true,
      "min_files": 2,
      "max_files": 4
    }
  ]
}
```

**Response: 201 Created**

```json
{
  "data": {
    "id": "request-uuid",
    "request_number": "REQ-2025-000456",
    "loan_id": "550e8400-e29b-41d4-a716-446655440001",
    "borrower_id": "borrower-uuid-1",
    "title": "Additional Income Documentation Needed",
    "status": "draft",
    "due_date": "2025-01-22",
    "delivery_method": "both",
    "priority": "high",
    "portal_link": "https://portal.lender.com/upload/xxxxxxxx",
    "portal_access_code": "ABC123",
    "items": [
      {
        "id": "item-uuid-1",
        "item_name": "Most Recent Pay Stub",
        "status": "pending",
        "is_required": true
      },
      {
        "id": "item-uuid-2",
        "item_name": "Bank Statements (2 months)",
        "status": "pending",
        "is_required": true
      }
    ],
    "created_at": "2025-01-15T15:00:00Z"
  }
}
```

### Send Document Request

Sends a document request to the borrower.

```
POST /dms/requests/{request_id}/send
```

**Authorization:** `document_requests:send`

**Response: 200 OK**

```json
{
  "data": {
    "id": "request-uuid",
    "status": "sent",
    "sent_at": "2025-01-15T15:30:00Z",
    "delivery_methods_used": ["email", "sms"],
    "next_reminder_at": "2025-01-17T15:30:00Z"
  }
}
```

### Get Document Request

Retrieves document request details.

```
GET /dms/requests/{request_id}
```

**Authorization:** `document_requests:read`

**Response: 200 OK**

```json
{
  "data": {
    "id": "request-uuid",
    "request_number": "REQ-2025-000456",
    "loan_id": "550e8400-e29b-41d4-a716-446655440001",
    "borrower": {
      "id": "borrower-uuid-1",
      "name": "John Smith",
      "email": "john@email.com"
    },
    "title": "Additional Income Documentation Needed",
    "message": "Please upload the following documents...",
    "status": "partially_received",
    "due_date": "2025-01-22",
    "sent_at": "2025-01-15T15:30:00Z",
    "priority": "high",
    "reminder_count": 1,
    "last_reminder_sent_at": "2025-01-17T15:30:00Z",
    "items": [
      {
        "id": "item-uuid-1",
        "item_name": "Most Recent Pay Stub",
        "status": "received",
        "is_required": true,
        "documents_received": [
          {
            "id": "doc-uuid-1",
            "file_name": "paystub_jan.pdf",
            "received_at": "2025-01-16T10:00:00Z"
          }
        ]
      },
      {
        "id": "item-uuid-2",
        "item_name": "Bank Statements (2 months)",
        "status": "pending",
        "is_required": true,
        "documents_received": []
      }
    ],
    "created_at": "2025-01-15T15:00:00Z"
  }
}
```

### List Document Requests

Lists document requests.

```
GET /dms/requests
```

**Authorization:** `document_requests:read`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number |
| `per_page` | integer | 20 | Items per page |
| `loan_id` | uuid | | Filter by loan |
| `borrower_id` | uuid | | Filter by borrower |
| `status` | string | | Filter by status |
| `priority` | string | | Filter by priority |
| `due_before` | date | | Due before date |
| `overdue` | boolean | | Only overdue requests |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "request-uuid",
      "request_number": "REQ-2025-000456",
      "title": "Additional Income Documentation Needed",
      "status": "partially_received",
      "due_date": "2025-01-22",
      "priority": "high",
      "items_count": 2,
      "items_received": 1,
      "loan_number": "2025-001234",
      "borrower_name": "John Smith",
      "created_at": "2025-01-15T15:00:00Z"
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 45
  }
}
```

### Send Reminder

Sends a reminder for pending document request.

```
POST /dms/requests/{request_id}/remind
```

**Authorization:** `document_requests:send`

**Response: 200 OK**

```json
{
  "data": {
    "reminder_sent": true,
    "reminder_count": 2,
    "sent_at": "2025-01-17T15:30:00Z",
    "next_reminder_at": "2025-01-19T15:30:00Z"
  }
}
```

### Cancel Document Request

Cancels a document request.

```
POST /dms/requests/{request_id}/cancel
```

**Authorization:** `document_requests:update`

**Request Body:**

```json
{
  "reason": "Documents obtained from alternate source"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "id": "request-uuid",
    "status": "cancelled",
    "cancelled_at": "2025-01-18T10:00:00Z"
  }
}
```

---

## Stacking Order Endpoints

### List Stacking Order Templates

Lists available stacking order templates.

```
GET /dms/stacking-orders
```

**Authorization:** `stacking_orders:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `investor_id` | uuid | Filter by investor |
| `is_active` | boolean | Filter by active status |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "stacking-uuid-1",
      "name": "Fannie Mae Standard",
      "code": "FNMA-STD",
      "investor_name": "Fannie Mae",
      "product_types": ["Conventional"],
      "is_active": true,
      "is_default": false,
      "item_count": 45,
      "created_at": "2024-01-01T00:00:00Z"
    },
    {
      "id": "stacking-uuid-2",
      "name": "FHA Stacking Order",
      "code": "FHA-STD",
      "investor_name": "FHA",
      "product_types": ["FHA"],
      "is_active": true,
      "is_default": false,
      "item_count": 52,
      "created_at": "2024-01-01T00:00:00Z"
    }
  ]
}
```

### Get Stacking Order Template

Retrieves a stacking order template with items.

```
GET /dms/stacking-orders/{stacking_order_id}
```

**Authorization:** `stacking_orders:read`

**Response: 200 OK**

```json
{
  "data": {
    "id": "stacking-uuid-1",
    "name": "Fannie Mae Standard",
    "code": "FNMA-STD",
    "description": "Standard stacking order for Fannie Mae conventional loans",
    "investor_name": "Fannie Mae",
    "product_types": ["Conventional"],
    "loan_purposes": ["Purchase", "Refinance"],
    "effective_from": "2024-01-01",
    "effective_until": null,
    "is_active": true,
    "is_default": false,
    "template_version": 3,
    "items": [
      {
        "id": "item-uuid-1",
        "position": 1,
        "section": "Application",
        "item_name": "Uniform Residential Loan Application (1003)",
        "document_type_id": "type-uuid-1",
        "is_required": true,
        "required_condition": "always",
        "allow_multiple": false
      },
      {
        "id": "item-uuid-2",
        "position": 2,
        "section": "Application",
        "item_name": "Transmittal Summary (1008)",
        "document_type_id": "type-uuid-2",
        "is_required": true,
        "required_condition": "always",
        "allow_multiple": false
      },
      {
        "id": "item-uuid-3",
        "position": 3,
        "section": "Credit",
        "item_name": "Credit Report",
        "document_type_id": "type-uuid-3",
        "is_required": true,
        "required_condition": "always",
        "allow_multiple": true
      }
    ],
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2025-01-10T00:00:00Z"
  }
}
```

### Apply Stacking Order to Loan

Applies a stacking order template to a loan.

```
POST /dms/loans/{loan_id}/stacking-order
```

**Authorization:** `stacking_orders:apply`

**Request Body:**

```json
{
  "stacking_order_id": "stacking-uuid-1",
  "auto_match_documents": true
}
```

**Response: 201 Created**

```json
{
  "data": {
    "loan_id": "550e8400-e29b-41d4-a716-446655440001",
    "stacking_order_id": "stacking-uuid-1",
    "total_items": 45,
    "matched_documents": 12,
    "items": [
      {
        "id": "loan-stacking-uuid-1",
        "position": 1,
        "section": "Application",
        "item_name": "Uniform Residential Loan Application (1003)",
        "status": "received",
        "document_id": "doc-uuid-1"
      },
      {
        "id": "loan-stacking-uuid-2",
        "position": 2,
        "section": "Application",
        "item_name": "Transmittal Summary (1008)",
        "status": "required",
        "document_id": null
      }
    ]
  }
}
```

### Get Loan Stacking Order

Retrieves the stacking order for a specific loan.

```
GET /dms/loans/{loan_id}/stacking-order
```

**Authorization:** `stacking_orders:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `include_documents` | boolean | Include document details |
| `section` | string | Filter by section |

**Response: 200 OK**

```json
{
  "data": {
    "loan_id": "550e8400-e29b-41d4-a716-446655440001",
    "stacking_order": {
      "id": "stacking-uuid-1",
      "name": "Fannie Mae Standard",
      "code": "FNMA-STD"
    },
    "summary": {
      "total_items": 45,
      "received": 30,
      "approved": 25,
      "required_missing": 5,
      "optional_missing": 10,
      "completion_percentage": 66.7
    },
    "sections": [
      {
        "name": "Application",
        "items": [
          {
            "id": "loan-stacking-uuid-1",
            "position": 1,
            "item_name": "Uniform Residential Loan Application (1003)",
            "status": "approved",
            "document": {
              "id": "doc-uuid-1",
              "file_name": "1003_application.pdf",
              "review_status": "approved"
            }
          },
          {
            "id": "loan-stacking-uuid-2",
            "position": 2,
            "item_name": "Transmittal Summary (1008)",
            "status": "required",
            "document": null
          }
        ],
        "completion_percentage": 50
      }
    ]
  }
}
```

### Update Loan Stacking Order Item

Updates a stacking order item for a loan.

```
PUT /dms/loans/{loan_id}/stacking-order/{item_id}
```

**Authorization:** `stacking_orders:update`

**Request Body:**

```json
{
  "document_id": "doc-uuid-5",
  "status": "received",
  "notes": "Linked correct document"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "id": "loan-stacking-uuid-2",
    "status": "received",
    "document_id": "doc-uuid-5",
    "updated_at": "2025-01-15T16:00:00Z"
  }
}
```

### Waive Stacking Order Item

Marks a stacking order item as waived.

```
POST /dms/loans/{loan_id}/stacking-order/{item_id}/waive
```

**Authorization:** `stacking_orders:waive`

**Request Body:**

```json
{
  "reason": "Document not applicable - self-employed borrower"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "id": "loan-stacking-uuid-3",
    "status": "waived",
    "status_reason": "Document not applicable - self-employed borrower",
    "waived_by": {
      "id": "user-uuid",
      "display_name": "Jane Underwriter"
    },
    "waived_at": "2025-01-15T16:30:00Z"
  }
}
```

---

## Review Queue Endpoints

### List Review Queue

Lists documents in review queue.

```
GET /dms/review-queue
```

**Authorization:** `review_queue:read`

**Query Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `page` | integer | 1 | Page number |
| `per_page` | integer | 20 | Items per page |
| `queue_type` | string | | Filter by queue type |
| `status` | string | | Filter by status |
| `assigned_to` | uuid | | Filter by assignee |
| `assigned_to_me` | boolean | | Only my assignments |
| `priority_min` | integer | | Minimum priority |
| `sla_breached` | boolean | | Only SLA breached |
| `sort` | string | `priority` | Sort field |
| `order` | string | `desc` | Sort order |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "queue-uuid-1",
      "queue_type": "classification_review",
      "priority": 80,
      "priority_reason": "Low confidence classification",
      "document": {
        "id": "doc-uuid-1",
        "document_number": "DOC-2025-000123",
        "title": "Unknown Document",
        "file_name": "scan_001.pdf"
      },
      "loan": {
        "id": "loan-uuid-1",
        "loan_number": "2025-001234"
      },
      "status": "pending",
      "queued_at": "2025-01-15T15:00:00Z",
      "due_at": "2025-01-15T17:00:00Z",
      "sla_target_minutes": 120,
      "sla_breached": false,
      "assigned_to": null
    }
  ],
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 35,
    "stats": {
      "pending": 25,
      "assigned": 8,
      "in_progress": 2,
      "sla_breached": 3
    }
  }
}
```

### Assign Review Queue Item

Assigns a review queue item to a user.

```
POST /dms/review-queue/{queue_item_id}/assign
```

**Authorization:** `review_queue:assign`

**Request Body:**

```json
{
  "assigned_to": "user-uuid-1"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "id": "queue-uuid-1",
    "status": "assigned",
    "assigned_to": {
      "id": "user-uuid-1",
      "display_name": "Jane Processor"
    },
    "assigned_at": "2025-01-15T15:30:00Z"
  }
}
```

### Claim Review Queue Item

Claims a review queue item for self.

```
POST /dms/review-queue/{queue_item_id}/claim
```

**Authorization:** `review_queue:claim`

**Response: 200 OK**

```json
{
  "data": {
    "id": "queue-uuid-1",
    "status": "in_progress",
    "assigned_to": {
      "id": "current-user-uuid",
      "display_name": "Current User"
    },
    "started_at": "2025-01-15T15:35:00Z"
  }
}
```

### Complete Review

Completes a review queue item.

```
POST /dms/review-queue/{queue_item_id}/complete
```

**Authorization:** `review_queue:complete`

**Request Body:**

```json
{
  "review_action": "approved",
  "review_notes": "Document classification confirmed as W-2 form"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "id": "queue-uuid-1",
    "status": "completed",
    "review_action": "approved",
    "review_notes": "Document classification confirmed as W-2 form",
    "completed_at": "2025-01-15T15:45:00Z",
    "processing_time_minutes": 10
  }
}
```

### Escalate Review

Escalates a review to another user.

```
POST /dms/review-queue/{queue_item_id}/escalate
```

**Authorization:** `review_queue:escalate`

**Request Body:**

```json
{
  "escalate_to": "supervisor-uuid",
  "reason": "Unable to determine document type - requires senior review"
}
```

**Response: 200 OK**

```json
{
  "data": {
    "id": "queue-uuid-1",
    "status": "escalated",
    "escalated_to": {
      "id": "supervisor-uuid",
      "display_name": "Senior Processor"
    },
    "escalated_at": "2025-01-15T16:00:00Z",
    "escalation_reason": "Unable to determine document type - requires senior review"
  }
}
```

---

## Document Type & Category Endpoints

### List Document Categories

```
GET /dms/categories
```

**Authorization:** `document_types:read`

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "cat-uuid-1",
      "name": "Income Documentation",
      "slug": "income",
      "description": "Income verification documents",
      "display_order": 1,
      "is_active": true,
      "document_type_count": 12
    }
  ]
}
```

### List Document Types

```
GET /dms/document-types
```

**Authorization:** `document_types:read`

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `category_id` | uuid | Filter by category |
| `borrower_uploadable` | boolean | Types borrowers can upload |
| `extraction_enabled` | boolean | Types with extraction |
| `search` | string | Search by name |

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "type-uuid-1",
      "name": "Pay Stub",
      "slug": "paystub",
      "category": {
        "id": "cat-uuid-1",
        "name": "Income Documentation"
      },
      "mismo_document_type": "PayStub",
      "expires": true,
      "expiration_days": 30,
      "ai_classification_enabled": true,
      "extraction_enabled": true,
      "borrower_can_upload": true,
      "borrower_display_name": "Recent Pay Stub",
      "is_active": true
    }
  ]
}
```

### Get Document Type

```
GET /dms/document-types/{document_type_id}
```

**Authorization:** `document_types:read`

**Response: 200 OK**

```json
{
  "data": {
    "id": "type-uuid-1",
    "name": "Pay Stub",
    "slug": "paystub",
    "description": "Employee pay stub showing earnings",
    "category": {
      "id": "cat-uuid-1",
      "name": "Income Documentation",
      "slug": "income"
    },
    "mismo_document_type": "PayStub",
    "expires": true,
    "expiration_days": 30,
    "expiration_type": "from_document_date",
    "expiration_warning_days": 7,
    "ai_classification_enabled": true,
    "min_confidence_threshold": 0.85,
    "extraction_enabled": true,
    "extraction_template_id": "paystub_v2",
    "extraction_fields": [
      {"fieldName": "employer_name", "fieldType": "string", "required": true},
      {"fieldName": "employee_name", "fieldType": "string", "required": true},
      {"fieldName": "gross_pay", "fieldType": "currency", "required": true},
      {"fieldName": "pay_period_start", "fieldType": "date", "required": true},
      {"fieldName": "pay_period_end", "fieldType": "date", "required": true}
    ],
    "validation_rules": {
      "requireDate": true,
      "dateNotOlderThan": 30
    },
    "allowed_mime_types": ["application/pdf", "image/jpeg", "image/png"],
    "max_file_size_mb": 10,
    "borrower_can_upload": true,
    "borrower_display_name": "Recent Pay Stub",
    "borrower_instructions": "Please upload your most recent pay stub dated within the last 30 days.",
    "is_active": true,
    "is_system": true
  }
}
```

---

## Document Tags Endpoints

### List Tags

```
GET /dms/tags
```

**Authorization:** `documents:read`

**Response: 200 OK**

```json
{
  "data": [
    {
      "id": "tag-uuid-1",
      "name": "Urgent Review",
      "slug": "urgent-review",
      "color": "#EF4444",
      "tag_type": "system",
      "is_active": true
    },
    {
      "id": "tag-uuid-2",
      "name": "Verified",
      "slug": "verified",
      "color": "#10B981",
      "tag_type": "system",
      "is_active": true
    }
  ]
}
```

### Add Tag to Document

```
POST /dms/documents/{document_id}/tags
```

**Authorization:** `documents:update`

**Request Body:**

```json
{
  "tag_id": "tag-uuid-1"
}
```

**Response: 201 Created**

### Remove Tag from Document

```
DELETE /dms/documents/{document_id}/tags/{tag_id}
```

**Authorization:** `documents:update`

**Response: 204 No Content**

---

## Webhook Endpoints

### DocuSign Webhook (Connect)

Receives webhook events from DocuSign Connect.

```
POST /dms/webhooks/docusign
```

**Authorization:** Signature verification

**Request Headers:**

| Header | Description |
|--------|-------------|
| `x-docusign-signature-1` | HMAC signature |

**Response: 200 OK**

```json
{
  "status": "received",
  "event_id": "event-uuid"
}
```

---

## Health Check

```
GET /dms/health
```

**Authorization:** None (public)

**Response: 200 OK**

```json
{
  "status": "healthy",
  "version": "1.0.0",
  "timestamp": "2025-01-15T12:00:00Z",
  "checks": {
    "database": "healthy",
    "s3": "healthy",
    "docusign": "healthy",
    "classification_service": "healthy",
    "extraction_service": "healthy"
  }
}
```

---

## Pagination

All list endpoints support cursor-based pagination:

**Request:**

```
GET /dms/documents?cursor=eyJpZCI6Ijk5OSJ9&per_page=50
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

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
