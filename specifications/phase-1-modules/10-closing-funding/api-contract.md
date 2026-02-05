# Module 10: Closing & Funding - API Contract

## Overview

This document defines the REST API endpoints for the Closing & Funding module. These APIs handle closing package preparation, title/escrow integration, wire instruction management, funding operations, post-closing QC, and investor delivery.

**CRITICAL SECURITY NOTE**: Wire instruction and funding APIs require enhanced security controls including dual verification, fraud prevention checks, and comprehensive audit logging.

---

## Base URL

```
/api/v1/closing-funding
```

---

## Authentication & Authorization

All endpoints require:
- Valid JWT Bearer token
- Tenant context header: `X-Tenant-ID`
- Request tracing header: `X-Request-ID`

### Required Permissions by Endpoint Category

| Category | Required Permissions |
|----------|---------------------|
| Closing Packages | `closing:read`, `closing:write`, `closing:manage` |
| Title Orders | `title:read`, `title:write`, `title:manage` |
| Wire Instructions | `wire:read`, `wire:write`, `wire:verify`, `wire:approve` |
| Funding | `funding:read`, `funding:write`, `funding:approve` |
| Post-Closing QC | `qc:read`, `qc:write`, `qc:manage` |
| Investor Delivery | `delivery:read`, `delivery:write`, `delivery:manage` |

---

## API Endpoints

### 1. Closing Package Management

#### 1.1 Create Closing Package

```http
POST /api/v1/closing-funding/packages
```

**Description**: Creates a new closing package for a loan.

**Required Permission**: `closing:write`

**Request Body**:
```json
{
  "loanId": "uuid",
  "packageType": "initial_closing",
  "closingType": "wet_closing",
  "estimatedClosingDate": "2025-02-15",
  "closingLocationType": "title_company",
  "closingLocationName": "First American Title",
  "closingLocationAddress": {
    "line1": "123 Main St",
    "line2": "Suite 100",
    "city": "Los Angeles",
    "state": "CA",
    "zipCode": "90001"
  },
  "isEClosing": false,
  "notaryRequired": true,
  "qcRequired": true,
  "docPrepVendor": "docutech",
  "notes": "Rush closing requested"
}
```

**Response** `201 Created`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "packageNumber": "CP-2025-00001",
    "loanId": "uuid",
    "loanNumber": "LN-2025-12345",
    "packageType": "initial_closing",
    "closingType": "wet_closing",
    "ctcStatus": "pending",
    "status": "draft",
    "estimatedClosingDate": "2025-02-15",
    "totalDocuments": 0,
    "documentsComplete": 0,
    "documentsPending": 0,
    "createdAt": "2025-01-15T10:00:00Z",
    "createdBy": {
      "id": "uuid",
      "name": "John Closer"
    }
  },
  "meta": {
    "requestId": "uuid"
  }
}
```

#### 1.2 Get Closing Package

```http
GET /api/v1/closing-funding/packages/{packageId}
```

**Description**: Retrieves closing package details with related information.

**Required Permission**: `closing:read`

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `include` | string[] | Optional: documents, schedule, conditions, titleOrder |

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "packageNumber": "CP-2025-00001",
    "loanId": "uuid",
    "loanNumber": "LN-2025-12345",
    "borrowerNames": ["John Smith", "Jane Smith"],
    "propertyAddress": {
      "line1": "456 Oak Ave",
      "city": "Los Angeles",
      "state": "CA",
      "zipCode": "90002"
    },
    "packageType": "initial_closing",
    "closingType": "wet_closing",
    "ctcStatus": "ctc_approved",
    "ctcApprovedAt": "2025-02-10T14:00:00Z",
    "ctcApprovedBy": {
      "id": "uuid",
      "name": "Mary Underwriter"
    },
    "cdIssuedAt": "2025-02-08T09:00:00Z",
    "cdWaitingPeriodEnd": "2025-02-11T09:00:00Z",
    "status": "ready_for_closing",
    "scheduledClosingDatetime": "2025-02-15T14:00:00Z",
    "closingLocation": {
      "type": "title_company",
      "name": "First American Title",
      "address": {
        "line1": "123 Main St",
        "city": "Los Angeles",
        "state": "CA",
        "zipCode": "90001"
      }
    },
    "documentSummary": {
      "total": 45,
      "complete": 43,
      "pending": 2,
      "requiredForFunding": 12,
      "requiredForFundingComplete": 12
    },
    "conditions": {
      "total": 5,
      "satisfied": 5,
      "pending": 0,
      "blocking": 0
    },
    "documents": [...],
    "schedule": {...},
    "titleOrder": {...},
    "createdAt": "2025-01-15T10:00:00Z",
    "updatedAt": "2025-02-10T14:00:00Z"
  }
}
```

#### 1.3 List Closing Packages

```http
GET /api/v1/closing-funding/packages
```

**Description**: Lists closing packages with filtering and pagination.

**Required Permission**: `closing:read`

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string[] | Filter by status |
| `ctcStatus` | string[] | Filter by CTC status |
| `closingDateFrom` | date | Filter by closing date range start |
| `closingDateTo` | date | Filter by closing date range end |
| `assignedTo` | uuid | Filter by assigned user |
| `branchId` | uuid | Filter by branch |
| `search` | string | Search by loan number, borrower name |
| `page` | integer | Page number (default: 1) |
| `pageSize` | integer | Items per page (default: 20, max: 100) |
| `sortBy` | string | Sort field |
| `sortOrder` | string | asc or desc |

**Response** `200 OK`:
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "packageNumber": "CP-2025-00001",
      "loanNumber": "LN-2025-12345",
      "borrowerNames": ["John Smith"],
      "propertyAddress": "456 Oak Ave, Los Angeles, CA 90002",
      "loanAmount": 450000.00,
      "status": "ready_for_closing",
      "ctcStatus": "ctc_approved",
      "scheduledClosingDatetime": "2025-02-15T14:00:00Z",
      "daysUntilClosing": 5
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 45,
    "totalPages": 3
  }
}
```

#### 1.4 Update Closing Package Status

```http
PATCH /api/v1/closing-funding/packages/{packageId}/status
```

**Description**: Updates the status of a closing package.

**Required Permission**: `closing:write`

**Request Body**:
```json
{
  "status": "ready_for_closing",
  "reason": "All conditions satisfied",
  "notes": "Ready for scheduled closing"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "packageNumber": "CP-2025-00001",
    "previousStatus": "approved",
    "status": "ready_for_closing",
    "statusChangedAt": "2025-02-10T14:00:00Z",
    "statusChangedBy": {
      "id": "uuid",
      "name": "John Closer"
    }
  }
}
```

#### 1.5 Request Clear to Close

```http
POST /api/v1/closing-funding/packages/{packageId}/ctc/request
```

**Description**: Requests Clear to Close approval for a package.

**Required Permission**: `closing:manage`

**Request Body**:
```json
{
  "notes": "All PTD conditions satisfied",
  "urgency": "normal",
  "requestedClosingDate": "2025-02-15"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "packageNumber": "CP-2025-00001",
    "ctcStatus": "ctc_requested",
    "ctcRequestedAt": "2025-02-08T10:00:00Z",
    "ctcRequestedBy": {
      "id": "uuid",
      "name": "John Closer"
    },
    "pendingConditions": [],
    "validationResults": {
      "passed": true,
      "warnings": [
        {
          "code": "CD_TIMING",
          "message": "CD waiting period ends 2025-02-11"
        }
      ],
      "errors": []
    }
  }
}
```

#### 1.6 Approve Clear to Close

```http
POST /api/v1/closing-funding/packages/{packageId}/ctc/approve
```

**Description**: Approves Clear to Close for a package.

**Required Permission**: `closing:manage`

**Request Body**:
```json
{
  "approvalNotes": "All conditions verified, approved for closing",
  "approvedClosingDate": "2025-02-15"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "packageNumber": "CP-2025-00001",
    "ctcStatus": "ctc_approved",
    "ctcApprovedAt": "2025-02-10T14:00:00Z",
    "ctcApprovedBy": {
      "id": "uuid",
      "name": "Mary Underwriter"
    },
    "approvedClosingDate": "2025-02-15"
  }
}
```

#### 1.7 Generate Closing Package Documents

```http
POST /api/v1/closing-funding/packages/{packageId}/generate
```

**Description**: Initiates document generation for the closing package.

**Required Permission**: `closing:write`

**Request Body**:
```json
{
  "documentTypes": ["all"],
  "vendor": "docutech",
  "closingDate": "2025-02-15",
  "closingTime": "14:00",
  "disbursementDate": "2025-02-15",
  "options": {
    "includeBlankPages": false,
    "includeInstructions": true,
    "format": "pdf"
  }
}
```

**Response** `202 Accepted`:
```json
{
  "success": true,
  "data": {
    "jobId": "uuid",
    "packageId": "uuid",
    "status": "processing",
    "estimatedCompletionTime": "2025-02-10T14:30:00Z",
    "documentCount": 45
  },
  "links": {
    "status": "/api/v1/closing-funding/packages/{packageId}/generate/{jobId}/status"
  }
}
```

---

### 2. Closing Schedule Management

#### 2.1 Schedule Closing

```http
POST /api/v1/closing-funding/packages/{packageId}/schedule
```

**Description**: Schedules a closing appointment.

**Required Permission**: `closing:write`

**Request Body**:
```json
{
  "scheduledDatetime": "2025-02-15T14:00:00Z",
  "timeZone": "America/Los_Angeles",
  "durationMinutes": 90,
  "locationType": "title_company",
  "locationName": "First American Title",
  "locationAddress": {
    "line1": "123 Main St",
    "city": "Los Angeles",
    "state": "CA",
    "zipCode": "90001"
  },
  "closingAgent": {
    "name": "Sarah Agent",
    "phone": "310-555-0100",
    "email": "sagent@firstam.com",
    "company": "First American Title"
  },
  "isRemote": false,
  "specialInstructions": "Bring valid photo ID",
  "documentsToBring": ["Photo ID", "Certified Funds"],
  "sendConfirmations": true
}
```

**Response** `201 Created`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "scheduleNumber": "CS-2025-00001",
    "packageId": "uuid",
    "scheduledDatetime": "2025-02-15T14:00:00Z",
    "status": "scheduled",
    "confirmationsSent": {
      "borrower": true,
      "titleCompany": true
    }
  }
}
```

#### 2.2 Reschedule Closing

```http
POST /api/v1/closing-funding/schedules/{scheduleId}/reschedule
```

**Description**: Reschedules an existing closing appointment.

**Required Permission**: `closing:write`

**Request Body**:
```json
{
  "newScheduledDatetime": "2025-02-18T10:00:00Z",
  "reason": "Borrower travel conflict",
  "notifyParties": true
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "scheduleNumber": "CS-2025-00002",
    "previousScheduleId": "uuid",
    "previousDatetime": "2025-02-15T14:00:00Z",
    "scheduledDatetime": "2025-02-18T10:00:00Z",
    "rescheduleCount": 1,
    "status": "scheduled",
    "notificationsSent": true
  }
}
```

#### 2.3 Confirm Closing Attendance

```http
POST /api/v1/closing-funding/schedules/{scheduleId}/confirm
```

**Description**: Records confirmation of closing attendance.

**Required Permission**: `closing:write`

**Request Body**:
```json
{
  "confirmationType": "borrower",
  "confirmed": true,
  "confirmedBy": "John Smith",
  "confirmationMethod": "phone",
  "notes": "Confirmed via phone call"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "borrowerConfirmed": true,
    "borrowerConfirmedAt": "2025-02-14T10:00:00Z",
    "coborrowerConfirmed": false,
    "titleConfirmed": true,
    "allConfirmed": false
  }
}
```

#### 2.4 Complete Closing

```http
POST /api/v1/closing-funding/schedules/{scheduleId}/complete
```

**Description**: Marks a closing as completed.

**Required Permission**: `closing:manage`

**Request Body**:
```json
{
  "actualStartDatetime": "2025-02-15T14:05:00Z",
  "actualEndDatetime": "2025-02-15T15:30:00Z",
  "completionNotes": "Closing completed successfully",
  "signaturesObtained": {
    "borrower": true,
    "coborrower": true,
    "notary": true
  },
  "documentsExecuted": ["uuid1", "uuid2", "uuid3"]
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "status": "completed",
    "completedAt": "2025-02-15T15:30:00Z",
    "packageStatus": "closed",
    "nextSteps": [
      "Submit for funding",
      "Send documents for recording"
    ]
  }
}
```

---

### 3. Title Order Management

#### 3.1 Create Title Order

```http
POST /api/v1/closing-funding/title-orders
```

**Description**: Creates a new title order with optional Qualia integration.

**Required Permission**: `title:write`

**Request Body**:
```json
{
  "loanId": "uuid",
  "closingPackageId": "uuid",
  "titleCompanyId": "uuid",
  "orderType": "full_title",
  "transactionType": "purchase",
  "property": {
    "address": {
      "line1": "456 Oak Ave",
      "city": "Los Angeles",
      "state": "CA",
      "zipCode": "90002"
    },
    "county": "Los Angeles",
    "legalDescription": "Lot 5, Block 2, Tract 12345",
    "parcelNumber": "1234-567-890"
  },
  "purchasePrice": 550000.00,
  "loanAmount": 440000.00,
  "buyerNames": ["John Smith", "Jane Smith"],
  "sellerNames": ["Robert Seller"],
  "vestingInformation": "John Smith and Jane Smith, as joint tenants",
  "commitmentDueDate": "2025-02-01",
  "closingScheduledDate": "2025-02-15",
  "submitToQualia": true,
  "notes": "Rush order requested"
}
```

**Response** `201 Created`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "orderNumber": "TO-2025-00001",
    "titleCompanyName": "First American Title",
    "status": "ordered",
    "qualia": {
      "orderId": "Q-123456",
      "fileNumber": "FA-2025-001234",
      "syncEnabled": true,
      "status": "submitted"
    },
    "commitmentDueDate": "2025-02-01",
    "orderedAt": "2025-01-20T10:00:00Z"
  }
}
```

#### 3.2 Get Title Order

```http
GET /api/v1/closing-funding/title-orders/{orderId}
```

**Description**: Retrieves title order details.

**Required Permission**: `title:read`

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `include` | string[] | Optional: documents, requirements, exceptions |

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "orderNumber": "TO-2025-00001",
    "loanId": "uuid",
    "loanNumber": "LN-2025-12345",
    "titleCompany": {
      "id": "uuid",
      "name": "First American Title",
      "branch": "Downtown LA",
      "phone": "213-555-0100"
    },
    "titleOfficer": {
      "name": "Tom Title",
      "phone": "213-555-0101",
      "email": "ttitle@firstam.com"
    },
    "escrowOfficer": {
      "name": "Emma Escrow",
      "phone": "213-555-0102",
      "email": "eescrow@firstam.com"
    },
    "status": "commitment_approved",
    "orderType": "full_title",
    "commitment": {
      "number": "CMT-2025-001234",
      "effectiveDate": "2025-01-25",
      "expirationDate": "2025-04-25",
      "receivedDate": "2025-01-27"
    },
    "requirements": [
      {
        "id": "uuid",
        "number": 1,
        "description": "Pay off existing mortgage",
        "status": "pending",
        "dueDate": "2025-02-15"
      }
    ],
    "exceptions": [
      {
        "id": "uuid",
        "number": 1,
        "description": "Easement for utilities",
        "type": "standard",
        "status": "accepted"
      }
    ],
    "fees": {
      "titleSearchFee": 250.00,
      "closingFee": 450.00,
      "ownersPolicyPremium": 1250.00,
      "lendersPolicyPremium": 850.00,
      "totalTitleFees": 3200.00
    },
    "qualia": {
      "orderId": "Q-123456",
      "fileNumber": "FA-2025-001234",
      "workflowStatus": "title_cleared",
      "lastSyncAt": "2025-02-10T08:00:00Z"
    }
  }
}
```

#### 3.3 Sync with Qualia

```http
POST /api/v1/closing-funding/title-orders/{orderId}/qualia/sync
```

**Description**: Triggers a manual sync with Qualia for the title order.

**Required Permission**: `title:write`

**Request Body**:
```json
{
  "syncType": "full",
  "pullDocuments": true
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "qualiaOrderId": "Q-123456",
    "syncStatus": "completed",
    "syncedAt": "2025-02-10T10:00:00Z",
    "changes": {
      "statusUpdated": true,
      "previousStatus": "in_progress",
      "newStatus": "commitment_issued",
      "documentsReceived": 3,
      "requirementsUpdated": 2
    }
  }
}
```

#### 3.4 Approve Title Commitment

```http
POST /api/v1/closing-funding/title-orders/{orderId}/commitment/approve
```

**Description**: Approves the title commitment after review.

**Required Permission**: `title:manage`

**Request Body**:
```json
{
  "approvalNotes": "All requirements reviewed and acceptable",
  "acceptedExceptions": ["uuid1", "uuid2"],
  "pendingRequirements": ["uuid3"]
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "orderNumber": "TO-2025-00001",
    "status": "commitment_approved",
    "approvedAt": "2025-02-01T14:00:00Z",
    "approvedBy": {
      "id": "uuid",
      "name": "Jane Reviewer"
    }
  }
}
```

---

### 4. Wire Instruction Management

#### 4.1 Create Wire Instructions

```http
POST /api/v1/closing-funding/wire-instructions
```

**Description**: Creates new wire instructions. Requires verification before use.

**Required Permission**: `wire:write`

**Request Body**:
```json
{
  "loanId": "uuid",
  "escrowAccountId": "uuid",
  "instructionType": "closing_funds",
  "direction": "outgoing",
  "beneficiary": {
    "name": "First American Title Insurance Company",
    "addressLine1": "123 Main St",
    "addressLine2": "Suite 100",
    "city": "Los Angeles",
    "state": "CA",
    "zipCode": "90001"
  },
  "beneficiaryBank": {
    "name": "Wells Fargo Bank NA",
    "address": "420 Montgomery St",
    "city": "San Francisco",
    "state": "CA",
    "abaRouting": "121000248",
    "accountNumber": "1234567890",
    "accountType": "checking"
  },
  "wireAmount": 445000.00,
  "referenceNumber": "LN-2025-12345",
  "additionalInstructions": "For closing of John Smith property",
  "forFurtherCredit": "File: FA-2025-001234",
  "validFrom": "2025-02-14",
  "validUntil": "2025-02-16",
  "sourceDocumentId": "uuid"
}
```

**Response** `201 Created`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "instructionNumber": "WI-2025-00001",
    "status": "draft",
    "verificationStatus": "unverified",
    "requiresDualVerification": true,
    "instructionHash": "sha256-hash",
    "validFrom": "2025-02-14",
    "validUntil": "2025-02-16",
    "createdAt": "2025-02-10T10:00:00Z",
    "warnings": [
      {
        "code": "NEW_BENEFICIARY",
        "message": "This beneficiary has not been used before",
        "severity": "warning"
      }
    ],
    "nextSteps": [
      "Verify wire instructions via callback",
      "Obtain secondary verification"
    ]
  }
}
```

#### 4.2 Get Wire Instructions

```http
GET /api/v1/closing-funding/wire-instructions/{instructionId}
```

**Description**: Retrieves wire instruction details.

**Required Permission**: `wire:read`

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "instructionNumber": "WI-2025-00001",
    "loanId": "uuid",
    "loanNumber": "LN-2025-12345",
    "instructionType": "closing_funds",
    "direction": "outgoing",
    "beneficiary": {
      "name": "First American Title Insurance Company",
      "address": "123 Main St, Suite 100, Los Angeles, CA 90001"
    },
    "beneficiaryBank": {
      "name": "Wells Fargo Bank NA",
      "abaRouting": "121000248",
      "accountNumberMasked": "****7890",
      "accountType": "checking"
    },
    "wireAmount": 445000.00,
    "referenceNumber": "LN-2025-12345",
    "status": "verified",
    "verificationStatus": "verified",
    "verification": {
      "primaryVerification": {
        "verifiedAt": "2025-02-10T11:00:00Z",
        "verifiedBy": {
          "id": "uuid",
          "name": "John Closer"
        },
        "method": "phone_callback",
        "contactName": "Sarah Agent",
        "phoneNumber": "213-555-0100"
      },
      "secondaryVerification": {
        "verifiedAt": "2025-02-10T11:30:00Z",
        "verifiedBy": {
          "id": "uuid",
          "name": "Mary Manager"
        }
      }
    },
    "fraudCheckStatus": "passed",
    "validFrom": "2025-02-14",
    "validUntil": "2025-02-16",
    "isExpired": false
  }
}
```

#### 4.3 Verify Wire Instructions (Primary)

```http
POST /api/v1/closing-funding/wire-instructions/{instructionId}/verify
```

**Description**: Records primary verification of wire instructions via callback.

**Required Permission**: `wire:verify`

**Request Body**:
```json
{
  "verificationMethod": "phone_callback",
  "phoneNumber": "213-555-0100",
  "contactName": "Sarah Agent",
  "contactTitle": "Escrow Officer",
  "verificationDetails": {
    "callbackCompleted": true,
    "accountConfirmed": true,
    "routingConfirmed": true,
    "amountConfirmed": true
  },
  "notes": "Verified all wire details via callback to known title company number"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "instructionNumber": "WI-2025-00001",
    "verificationStatus": "callback_completed",
    "verification": {
      "verifiedAt": "2025-02-10T11:00:00Z",
      "verifiedBy": {
        "id": "uuid",
        "name": "John Closer"
      },
      "method": "phone_callback"
    },
    "nextSteps": [
      "Secondary verification required before wire can be sent"
    ]
  }
}
```

#### 4.4 Secondary Verification

```http
POST /api/v1/closing-funding/wire-instructions/{instructionId}/verify/secondary
```

**Description**: Records secondary (dual control) verification of wire instructions.

**Required Permission**: `wire:verify`

**Request Body**:
```json
{
  "verificationConfirmed": true,
  "notes": "Secondary verification completed - all details confirmed"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "instructionNumber": "WI-2025-00001",
    "verificationStatus": "verified",
    "status": "verified",
    "secondaryVerification": {
      "verifiedAt": "2025-02-10T11:30:00Z",
      "verifiedBy": {
        "id": "uuid",
        "name": "Mary Manager"
      }
    },
    "readyForApproval": true
  }
}
```

#### 4.5 Approve Wire Instructions

```http
POST /api/v1/closing-funding/wire-instructions/{instructionId}/approve
```

**Description**: Approves verified wire instructions for use.

**Required Permission**: `wire:approve`

**Request Body**:
```json
{
  "approvalNotes": "Approved for funding wire"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "instructionNumber": "WI-2025-00001",
    "status": "approved",
    "approvedAt": "2025-02-10T12:00:00Z",
    "approvedBy": {
      "id": "uuid",
      "name": "Senior Approver"
    }
  }
}
```

#### 4.6 Detect Wire Instruction Changes

```http
POST /api/v1/closing-funding/wire-instructions/{instructionId}/detect-changes
```

**Description**: Compares wire instructions against previous versions to detect changes.

**Required Permission**: `wire:read`

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "hasChanges": true,
    "changeType": "account_change",
    "changes": [
      {
        "field": "beneficiaryAccountNumber",
        "previousValue": "****5678",
        "currentValue": "****7890",
        "severity": "critical"
      }
    ],
    "riskAssessment": {
      "riskLevel": "high",
      "flags": [
        "ACCOUNT_NUMBER_CHANGE",
        "LAST_MINUTE_CHANGE"
      ],
      "recommendation": "Re-verify wire instructions via callback before proceeding"
    },
    "requiresReVerification": true
  }
}
```

---

### 5. Wire Transfer Execution

#### 5.1 Initiate Wire Transfer

```http
POST /api/v1/closing-funding/wire-transfers
```

**Description**: Initiates a wire transfer based on approved instructions.

**Required Permission**: `funding:write`

**Request Body**:
```json
{
  "wireInstructionId": "uuid",
  "transferAmount": 445000.00,
  "requestedValueDate": "2025-02-15",
  "expedite": false,
  "notes": "Funding wire for closing"
}
```

**Response** `202 Accepted`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "transferNumber": "WT-2025-00001",
    "wireInstructionId": "uuid",
    "transferAmount": 445000.00,
    "status": "initiated",
    "initiatedAt": "2025-02-15T09:00:00Z",
    "initiatedBy": {
      "id": "uuid",
      "name": "Wire Operator"
    },
    "expectedCompletionDate": "2025-02-15"
  }
}
```

#### 5.2 Get Wire Transfer Status

```http
GET /api/v1/closing-funding/wire-transfers/{transferId}
```

**Description**: Retrieves wire transfer status and details.

**Required Permission**: `funding:read`

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "transferNumber": "WT-2025-00001",
    "wireInstructionId": "uuid",
    "loanId": "uuid",
    "loanNumber": "LN-2025-12345",
    "transferAmount": 445000.00,
    "status": "completed",
    "fedReferenceNumber": "20250215MMQFMP0A000001",
    "bankReferenceNumber": "WF-2025-123456",
    "timeline": {
      "initiatedAt": "2025-02-15T09:00:00Z",
      "sentAt": "2025-02-15T09:15:00Z",
      "completedAt": "2025-02-15T10:30:00Z"
    },
    "sender": {
      "bankName": "Warehouse Bank",
      "accountMasked": "****1234"
    },
    "beneficiary": {
      "name": "First American Title Insurance Company",
      "bankName": "Wells Fargo Bank NA",
      "accountMasked": "****7890"
    }
  }
}
```

---

### 6. Funding Operations

#### 6.1 Create Funding Request

```http
POST /api/v1/closing-funding/funding-requests
```

**Description**: Creates a funding request for a closed loan.

**Required Permission**: `funding:write`

**Request Body**:
```json
{
  "loanId": "uuid",
  "closingPackageId": "uuid",
  "fundingType": "warehouse_funding",
  "requestedAmount": 445000.00,
  "requestedFundingDate": "2025-02-15",
  "fundingSource": "warehouse_line",
  "warehouseBankId": "uuid",
  "wireInstructionId": "uuid",
  "checklist": {
    "allConditionsSatisfied": true,
    "documentsExecuted": true,
    "titleClear": true,
    "insuranceVerified": true,
    "complianceCleared": true
  },
  "notes": "Standard funding request"
}
```

**Response** `201 Created`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "requestNumber": "FR-2025-00001",
    "loanId": "uuid",
    "loanNumber": "LN-2025-12345",
    "status": "conditions_cleared",
    "requestedAmount": 445000.00,
    "requestedFundingDate": "2025-02-15",
    "fundingCutoffTime": "14:00:00",
    "validationResults": {
      "conditionsVerified": true,
      "documentsVerified": true,
      "wireInstructionsApproved": true,
      "readyForSubmission": true
    },
    "createdAt": "2025-02-15T08:00:00Z"
  }
}
```

#### 6.2 Submit Funding Request

```http
POST /api/v1/closing-funding/funding-requests/{requestId}/submit
```

**Description**: Submits funding request for approval.

**Required Permission**: `funding:write`

**Request Body**:
```json
{
  "urgency": "standard",
  "submissionNotes": "All conditions verified"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "requestNumber": "FR-2025-00001",
    "status": "submitted",
    "submittedAt": "2025-02-15T09:00:00Z",
    "submittedBy": {
      "id": "uuid",
      "name": "Funding Coordinator"
    },
    "approvalRequired": true,
    "approvers": [
      {
        "id": "uuid",
        "name": "Funding Manager",
        "role": "funding_approver"
      }
    ]
  }
}
```

#### 6.3 Approve Funding Request

```http
POST /api/v1/closing-funding/funding-requests/{requestId}/approve
```

**Description**: Approves a funding request.

**Required Permission**: `funding:approve`

**Request Body**:
```json
{
  "approvedAmount": 445000.00,
  "approvalNotes": "Approved for same-day funding"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "requestNumber": "FR-2025-00001",
    "status": "approved",
    "approvedAmount": 445000.00,
    "approvedAt": "2025-02-15T09:30:00Z",
    "approvedBy": {
      "id": "uuid",
      "name": "Funding Manager"
    },
    "readyForFunding": true,
    "nextSteps": [
      "Execute funding wire"
    ]
  }
}
```

#### 6.4 Execute Funding

```http
POST /api/v1/closing-funding/funding-requests/{requestId}/fund
```

**Description**: Executes the funding for an approved request.

**Required Permission**: `funding:approve`

**Request Body**:
```json
{
  "fundingNotes": "Funding executed per approval"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "requestNumber": "FR-2025-00001",
    "status": "funded",
    "fundedAmount": 445000.00,
    "fundedAt": "2025-02-15T10:00:00Z",
    "fundedBy": {
      "id": "uuid",
      "name": "Wire Operator"
    },
    "wireTransfer": {
      "id": "uuid",
      "transferNumber": "WT-2025-00001",
      "status": "initiated"
    },
    "loanStatus": "funded"
  }
}
```

#### 6.5 Confirm Funding

```http
POST /api/v1/closing-funding/funding-requests/{requestId}/confirm
```

**Description**: Records funding confirmation after wire completion.

**Required Permission**: `funding:write`

**Request Body**:
```json
{
  "wireTransferId": "uuid",
  "confirmedAmount": 445000.00,
  "fundingDate": "2025-02-15",
  "valueDate": "2025-02-15",
  "fedReferenceNumber": "20250215MMQFMP0A000001",
  "bankReferenceNumber": "WF-2025-123456",
  "confirmationSource": "wire_confirmation",
  "confirmationDocumentId": "uuid"
}
```

**Response** `201 Created`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "confirmationNumber": "FC-2025-00001",
    "fundingRequestId": "uuid",
    "fundedAmount": 445000.00,
    "fundingDate": "2025-02-15",
    "status": "confirmed",
    "hasVariance": false
  }
}
```

---

### 7. Funding Conditions

#### 7.1 List Funding Conditions

```http
GET /api/v1/closing-funding/loans/{loanId}/funding-conditions
```

**Description**: Lists all funding conditions for a loan.

**Required Permission**: `funding:read`

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string[] | Filter by status |
| `conditionType` | string[] | Filter by type (prior_to_funding, etc.) |
| `isBlocking` | boolean | Filter blocking conditions |
| `responsibleParty` | string | Filter by responsible party |

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "summary": {
      "total": 8,
      "satisfied": 6,
      "pending": 2,
      "blocking": 1,
      "waived": 0
    },
    "conditions": [
      {
        "id": "uuid",
        "conditionNumber": "FC-001",
        "conditionName": "Final Title Policy",
        "category": "title",
        "conditionType": "prior_to_funding",
        "status": "pending",
        "priority": "high",
        "isBlocking": true,
        "responsibleParty": "title_company",
        "dueDate": "2025-02-15",
        "isOverdue": false
      },
      {
        "id": "uuid",
        "conditionNumber": "FC-002",
        "conditionName": "Proof of Insurance",
        "category": "insurance",
        "conditionType": "prior_to_funding",
        "status": "satisfied",
        "satisfiedAt": "2025-02-14T10:00:00Z",
        "satisfactionDocumentId": "uuid"
      }
    ]
  }
}
```

#### 7.2 Satisfy Funding Condition

```http
POST /api/v1/closing-funding/funding-conditions/{conditionId}/satisfy
```

**Description**: Marks a funding condition as satisfied.

**Required Permission**: `funding:write`

**Request Body**:
```json
{
  "satisfactionDocumentId": "uuid",
  "notes": "Final title policy received and reviewed"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "conditionNumber": "FC-001",
    "status": "satisfied",
    "satisfiedAt": "2025-02-15T08:00:00Z",
    "satisfiedBy": {
      "id": "uuid",
      "name": "Funding Coordinator"
    },
    "remainingBlockingConditions": 0,
    "loanClearForFunding": true
  }
}
```

#### 7.3 Waive Funding Condition

```http
POST /api/v1/closing-funding/funding-conditions/{conditionId}/waive
```

**Description**: Waives a funding condition with appropriate approval.

**Required Permission**: `funding:manage`

**Request Body**:
```json
{
  "waiverReason": "Document to follow within 24 hours per investor agreement",
  "requiresApproval": true
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "conditionNumber": "FC-003",
    "status": "waived",
    "waivedAt": "2025-02-15T09:00:00Z",
    "waivedBy": {
      "id": "uuid",
      "name": "Funding Manager"
    },
    "waiverReason": "Document to follow within 24 hours per investor agreement",
    "waiverApprovalRequired": true,
    "waiverApprovalStatus": "pending"
  }
}
```

---

### 8. Post-Closing QC

#### 8.1 Create Post-Closing QC Review

```http
POST /api/v1/closing-funding/qc-reviews
```

**Description**: Creates a new post-closing QC review.

**Required Permission**: `qc:write`

**Request Body**:
```json
{
  "loanId": "uuid",
  "closingPackageId": "uuid",
  "qcType": "post_closing",
  "selectionMethod": "random",
  "assignedTo": "uuid",
  "dueDate": "2025-02-22",
  "qcVendorId": "uuid",
  "notes": "Standard post-closing QC"
}
```

**Response** `201 Created`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "qcNumber": "QC-2025-00001",
    "loanId": "uuid",
    "loanNumber": "LN-2025-12345",
    "qcType": "post_closing",
    "status": "pending",
    "assignedTo": {
      "id": "uuid",
      "name": "QC Reviewer"
    },
    "dueDate": "2025-02-22",
    "checklistItemsTotal": 85,
    "createdAt": "2025-02-15T12:00:00Z"
  }
}
```

#### 8.2 Get QC Review Details

```http
GET /api/v1/closing-funding/qc-reviews/{reviewId}
```

**Description**: Retrieves QC review details with findings.

**Required Permission**: `qc:read`

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `include` | string[] | Optional: findings, checklist, documents |

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "qcNumber": "QC-2025-00001",
    "loanId": "uuid",
    "loanNumber": "LN-2025-12345",
    "borrowerNames": ["John Smith", "Jane Smith"],
    "loanAmount": 445000.00,
    "qcType": "post_closing",
    "selectionMethod": "random",
    "status": "in_progress",
    "assignedTo": {
      "id": "uuid",
      "name": "QC Reviewer"
    },
    "progress": {
      "checklistItemsTotal": 85,
      "checklistItemsComplete": 60,
      "checklistItemsFailed": 3,
      "percentComplete": 70.6
    },
    "findingsSummary": {
      "total": 5,
      "critical": 0,
      "major": 2,
      "minor": 3,
      "resolved": 1,
      "open": 4
    },
    "findings": [...],
    "calculationsVerified": true,
    "complianceVerified": true,
    "dataIntegrityVerified": false,
    "startedAt": "2025-02-16T09:00:00Z",
    "dueDate": "2025-02-22"
  }
}
```

#### 8.3 Add QC Finding

```http
POST /api/v1/closing-funding/qc-reviews/{reviewId}/findings
```

**Description**: Adds a finding to a QC review.

**Required Permission**: `qc:write`

**Request Body**:
```json
{
  "category": "documentation",
  "subcategory": "signature",
  "severity": "major",
  "findingCode": "DOC-001",
  "findingTitle": "Missing Borrower Signature",
  "findingDescription": "Borrower signature missing on page 3 of the Note",
  "affectedDocumentId": "uuid",
  "affectedField": "borrower_signature_page_3",
  "investorImpact": true,
  "complianceImpact": false,
  "repurchaseRisk": true,
  "responseDueDate": "2025-02-19",
  "responsibleParty": "closer",
  "notes": "Needs correction before investor delivery"
}
```

**Response** `201 Created`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "findingNumber": "F-001",
    "qcReviewId": "uuid",
    "category": "documentation",
    "severity": "major",
    "findingTitle": "Missing Borrower Signature",
    "status": "open",
    "investorImpact": true,
    "repurchaseRisk": true,
    "responseDueDate": "2025-02-19",
    "createdAt": "2025-02-16T10:00:00Z"
  }
}
```

#### 8.4 Resolve QC Finding

```http
POST /api/v1/closing-funding/qc-findings/{findingId}/resolve
```

**Description**: Resolves a QC finding.

**Required Permission**: `qc:write`

**Request Body**:
```json
{
  "resolutionType": "corrected",
  "resolutionNotes": "Corrected signature page obtained and replaced",
  "resolutionDocumentId": "uuid",
  "rootCause": "human_error",
  "rootCauseNotes": "Closing agent missed signature during execution"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "findingNumber": "F-001",
    "status": "resolved",
    "resolutionType": "corrected",
    "resolvedAt": "2025-02-17T14:00:00Z",
    "resolvedBy": {
      "id": "uuid",
      "name": "Closer"
    }
  }
}
```

#### 8.5 Complete QC Review

```http
POST /api/v1/closing-funding/qc-reviews/{reviewId}/complete
```

**Description**: Completes the QC review with final grade.

**Required Permission**: `qc:manage`

**Request Body**:
```json
{
  "overallGrade": "pass_with_conditions",
  "qcNotes": "Minor issues identified and corrected",
  "investorEligible": true,
  "repurchaseRiskFlag": false,
  "managerReviewRequired": false
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "qcNumber": "QC-2025-00001",
    "status": "completed",
    "overallGrade": "pass_with_conditions",
    "completedAt": "2025-02-18T16:00:00Z",
    "completedBy": {
      "id": "uuid",
      "name": "QC Reviewer"
    },
    "findingsSummary": {
      "total": 5,
      "resolved": 5,
      "open": 0
    },
    "investorEligible": true,
    "repurchaseRiskFlag": false,
    "reportDocumentId": "uuid"
  }
}
```

---

### 9. Investor Delivery

#### 9.1 Create Investor Delivery

```http
POST /api/v1/closing-funding/investor-deliveries
```

**Description**: Creates an investor delivery record.

**Required Permission**: `delivery:write`

**Request Body**:
```json
{
  "loanId": "uuid",
  "closingPackageId": "uuid",
  "investorId": "uuid",
  "investorLoanNumber": "INV-2025-001234",
  "commitmentNumber": "CMT-2025-5678",
  "deliveryType": "whole_loan",
  "deliveryMethod": "physical",
  "custodianId": "uuid",
  "scheduledDeliveryDate": "2025-02-20",
  "purchasePricePercent": 100.25,
  "srpAmount": 2500.00
}
```

**Response** `201 Created`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "deliveryNumber": "ID-2025-00001",
    "loanId": "uuid",
    "loanNumber": "LN-2025-12345",
    "investor": {
      "id": "uuid",
      "name": "Fannie Mae"
    },
    "investorLoanNumber": "INV-2025-001234",
    "deliveryType": "whole_loan",
    "deliveryMethod": "physical",
    "status": "pending",
    "scheduledDeliveryDate": "2025-02-20",
    "documentRequirements": {
      "required": 15,
      "delivered": 0,
      "trailing": 3
    },
    "createdAt": "2025-02-15T14:00:00Z"
  }
}
```

#### 9.2 Get Investor Delivery Status

```http
GET /api/v1/closing-funding/investor-deliveries/{deliveryId}
```

**Description**: Retrieves investor delivery status and details.

**Required Permission**: `delivery:read`

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `include` | string[] | Optional: documents, shipping, trailing |

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "deliveryNumber": "ID-2025-00001",
    "loanId": "uuid",
    "loanNumber": "LN-2025-12345",
    "investor": {
      "id": "uuid",
      "name": "Fannie Mae",
      "loanNumber": "INV-2025-001234"
    },
    "commitmentNumber": "CMT-2025-5678",
    "deliveryType": "whole_loan",
    "deliveryMethod": "physical",
    "custodian": {
      "id": "uuid",
      "name": "Document Custodian Corp",
      "accountNumber": "DC-001234"
    },
    "status": "shipped",
    "statusHistory": [
      {
        "status": "pending",
        "changedAt": "2025-02-15T14:00:00Z"
      },
      {
        "status": "preparing",
        "changedAt": "2025-02-18T09:00:00Z"
      },
      {
        "status": "shipped",
        "changedAt": "2025-02-19T10:00:00Z"
      }
    ],
    "documents": {
      "required": 15,
      "delivered": 12,
      "trailing": 3,
      "complete": false
    },
    "collateralFile": {
      "complete": true,
      "noteDelivered": true,
      "noteDeliveryDate": "2025-02-19",
      "securityInstrumentDelivered": true
    },
    "shipping": {
      "trackingNumber": "1Z999AA10123456784",
      "carrier": "ups",
      "status": "in_transit",
      "estimatedDeliveryDate": "2025-02-20"
    },
    "purchaseDetails": {
      "purchasePrice": 446112.50,
      "purchasePricePercent": 100.25,
      "srpAmount": 2500.00,
      "netFundingAmount": 448612.50
    },
    "scheduledDeliveryDate": "2025-02-20",
    "baileeLetter": {
      "id": "uuid",
      "letterNumber": "BL-2025-00001",
      "status": "executed"
    }
  }
}
```

#### 9.3 Ship to Custodian

```http
POST /api/v1/closing-funding/investor-deliveries/{deliveryId}/ship
```

**Description**: Records shipment of collateral file to custodian.

**Required Permission**: `delivery:write`

**Request Body**:
```json
{
  "carrier": "ups",
  "trackingNumber": "1Z999AA10123456784",
  "serviceType": "next_day_air",
  "shipDate": "2025-02-19",
  "packageCount": 1,
  "destination": {
    "name": "Document Custodian Corp",
    "attention": "Collateral Dept",
    "addressLine1": "100 Custodian Way",
    "city": "Dallas",
    "state": "TX",
    "zipCode": "75201"
  },
  "declaredValue": 446112.50,
  "isInsured": true,
  "containsOriginalNote": true,
  "contentsDescription": "Original Note, Recorded Security Instrument, Assignment"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "deliveryNumber": "ID-2025-00001",
    "status": "shipped",
    "shipping": {
      "id": "uuid",
      "trackingNumber": "1Z999AA10123456784",
      "carrier": "ups",
      "status": "label_created",
      "estimatedDeliveryDate": "2025-02-20"
    },
    "shippedAt": "2025-02-19T10:00:00Z"
  }
}
```

#### 9.4 Record Investor Purchase

```http
POST /api/v1/closing-funding/investor-deliveries/{deliveryId}/purchase
```

**Description**: Records investor purchase of the loan.

**Required Permission**: `delivery:manage`

**Request Body**:
```json
{
  "purchaseDate": "2025-02-22",
  "purchasePrice": 446112.50,
  "purchasePricePercent": 100.25,
  "srpAmount": 2500.00,
  "netFundingAmount": 448612.50,
  "purchaseAdviceDocumentId": "uuid",
  "notes": "Loan purchased per commitment"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "deliveryNumber": "ID-2025-00001",
    "status": "purchased",
    "purchaseDate": "2025-02-22",
    "purchasePrice": 446112.50,
    "netFundingAmount": 448612.50,
    "purchaseAdviceReceived": true,
    "loanStatus": "sold"
  }
}
```

---

### 10. Trailing Documents

#### 10.1 List Trailing Documents

```http
GET /api/v1/closing-funding/loans/{loanId}/trailing-documents
```

**Description**: Lists trailing documents for a loan.

**Required Permission**: `delivery:read`

**Query Parameters**:
| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string[] | Filter by status |
| `isOverdue` | boolean | Filter overdue documents |
| `documentType` | string[] | Filter by document type |

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "summary": {
      "total": 5,
      "expected": 2,
      "received": 2,
      "deliveredToInvestor": 1,
      "overdue": 1
    },
    "documents": [
      {
        "id": "uuid",
        "documentName": "Recorded Deed of Trust",
        "documentType": "recorded_mortgage",
        "status": "received",
        "responsibleParty": "county_recorder",
        "expectedDate": "2025-03-01",
        "receivedDate": "2025-02-28",
        "dueDate": "2025-03-15",
        "investorDueDate": "2025-03-20",
        "isOverdue": false,
        "recordingNumber": "2025-012345",
        "recordingDate": "2025-02-20"
      },
      {
        "id": "uuid",
        "documentName": "Final Title Policy",
        "documentType": "final_title_policy",
        "status": "expected",
        "responsibleParty": "title_company",
        "expectedDate": "2025-03-10",
        "dueDate": "2025-03-15",
        "investorDueDate": "2025-03-20",
        "isOverdue": false,
        "vendorName": "First American Title",
        "reminderSentCount": 1
      }
    ]
  }
}
```

#### 10.2 Receive Trailing Document

```http
POST /api/v1/closing-funding/trailing-documents/{trailingId}/receive
```

**Description**: Records receipt of a trailing document.

**Required Permission**: `delivery:write`

**Request Body**:
```json
{
  "documentId": "uuid",
  "receivedDate": "2025-02-28",
  "recordingNumber": "2025-012345",
  "recordingDate": "2025-02-20",
  "notes": "Received via electronic recording"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "documentName": "Recorded Deed of Trust",
    "status": "received",
    "receivedDate": "2025-02-28",
    "documentId": "uuid",
    "recordingNumber": "2025-012345"
  }
}
```

---

### 11. Bailee Letters

#### 11.1 Create Bailee Letter

```http
POST /api/v1/closing-funding/bailee-letters
```

**Description**: Creates a bailee letter for custodial arrangement.

**Required Permission**: `delivery:write`

**Request Body**:
```json
{
  "loanId": "uuid",
  "baileeType": "warehouse_bank",
  "baileeName": "ABC Warehouse Bank",
  "baileeAddress": {
    "line1": "500 Finance Street",
    "city": "New York",
    "state": "NY",
    "zipCode": "10001"
  },
  "baileeContactName": "John Bailee",
  "baileeContactPhone": "212-555-0100",
  "baileeContactEmail": "jbailee@abcwarehouse.com",
  "bailorName": "ABC Mortgage Company",
  "letterDate": "2025-02-15",
  "effectiveDate": "2025-02-15",
  "expirationDate": "2025-03-15",
  "includesOriginalNote": true,
  "includesSecurityInstrument": true,
  "releaseConditions": "Release upon receipt of funding confirmation"
}
```

**Response** `201 Created`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "letterNumber": "BL-2025-00001",
    "loanId": "uuid",
    "loanNumber": "LN-2025-12345",
    "baileeType": "warehouse_bank",
    "baileeName": "ABC Warehouse Bank",
    "status": "draft",
    "effectiveDate": "2025-02-15",
    "expirationDate": "2025-03-15",
    "createdAt": "2025-02-15T10:00:00Z"
  }
}
```

#### 11.2 Execute Bailee Letter

```http
POST /api/v1/closing-funding/bailee-letters/{letterId}/execute
```

**Description**: Executes (signs) a bailee letter.

**Required Permission**: `delivery:manage`

**Request Body**:
```json
{
  "signatoryName": "Jane Executive",
  "signatoryTitle": "Vice President",
  "letterDocumentId": "uuid"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "letterNumber": "BL-2025-00001",
    "status": "executed",
    "signedAt": "2025-02-15T11:00:00Z",
    "signatoryName": "Jane Executive",
    "signatoryTitle": "Vice President",
    "letterDocumentId": "uuid"
  }
}
```

#### 11.3 Request Bailee Release

```http
POST /api/v1/closing-funding/bailee-letters/{letterId}/release
```

**Description**: Requests release of documents from bailee.

**Required Permission**: `delivery:write`

**Request Body**:
```json
{
  "releaseTo": "Document Custodian Corp",
  "releaseReason": "Loan sold to investor",
  "releaseTrackingNumber": "1Z999AA10123456785"
}
```

**Response** `200 OK`:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "letterNumber": "BL-2025-00001",
    "status": "released",
    "releaseRequestedAt": "2025-02-20T10:00:00Z",
    "releasedTo": "Document Custodian Corp",
    "releaseTrackingNumber": "1Z999AA10123456785"
  }
}
```

---

## Webhook Events

### Published Events

The Closing & Funding module publishes the following events:

| Event | Description |
|-------|-------------|
| `closing.package.created` | Closing package created |
| `closing.package.status_changed` | Package status updated |
| `closing.ctc.requested` | Clear to close requested |
| `closing.ctc.approved` | Clear to close approved |
| `closing.scheduled` | Closing appointment scheduled |
| `closing.completed` | Closing completed |
| `title.order.created` | Title order placed |
| `title.order.status_changed` | Title order status updated |
| `title.commitment.received` | Title commitment received |
| `wire.instruction.created` | Wire instructions created |
| `wire.instruction.verified` | Wire instructions verified |
| `wire.instruction.change_detected` | Wire instruction change detected |
| `wire.transfer.initiated` | Wire transfer initiated |
| `wire.transfer.completed` | Wire transfer completed |
| `wire.transfer.failed` | Wire transfer failed |
| `funding.request.submitted` | Funding request submitted |
| `funding.request.approved` | Funding request approved |
| `funding.completed` | Loan funded |
| `funding.confirmed` | Funding confirmed |
| `qc.review.created` | QC review created |
| `qc.review.completed` | QC review completed |
| `qc.finding.created` | QC finding added |
| `qc.finding.resolved` | QC finding resolved |
| `delivery.created` | Investor delivery created |
| `delivery.shipped` | Collateral shipped |
| `delivery.received` | Collateral received by custodian |
| `delivery.purchased` | Loan purchased by investor |
| `trailing.document.received` | Trailing document received |
| `trailing.document.overdue` | Trailing document overdue |

### Event Payload Example

```json
{
  "eventId": "uuid",
  "eventType": "funding.completed",
  "timestamp": "2025-02-15T10:30:00Z",
  "tenantId": "uuid",
  "data": {
    "fundingRequestId": "uuid",
    "loanId": "uuid",
    "loanNumber": "LN-2025-12345",
    "fundedAmount": 445000.00,
    "fundingDate": "2025-02-15",
    "wireTransferId": "uuid",
    "fedReferenceNumber": "20250215MMQFMP0A000001"
  },
  "metadata": {
    "source": "closing-funding-service",
    "version": "1.0"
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
    "code": "WIRE_VERIFICATION_REQUIRED",
    "message": "Wire instructions must be verified before approval",
    "details": {
      "instructionId": "uuid",
      "currentStatus": "unverified",
      "requiredStatus": "verified"
    }
  },
  "meta": {
    "requestId": "uuid",
    "timestamp": "2025-02-10T10:00:00Z"
  }
}
```

### Module-Specific Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `CTC_CONDITIONS_OUTSTANDING` | 400 | Cannot approve CTC with outstanding conditions |
| `CD_WAITING_PERIOD` | 400 | CD waiting period has not elapsed |
| `WIRE_VERIFICATION_REQUIRED` | 400 | Wire instructions not verified |
| `WIRE_DUAL_VERIFICATION_REQUIRED` | 400 | Secondary verification required |
| `WIRE_EXPIRED` | 400 | Wire instructions have expired |
| `WIRE_FRAUD_DETECTED` | 403 | Potential wire fraud detected |
| `WIRE_CHANGE_REQUIRES_REVERIFICATION` | 400 | Wire change requires re-verification |
| `FUNDING_CONDITIONS_NOT_SATISFIED` | 400 | Outstanding funding conditions |
| `FUNDING_CUTOFF_MISSED` | 400 | Funding cutoff time missed |
| `FUNDING_NOT_APPROVED` | 400 | Funding request not approved |
| `QC_REVIEW_INCOMPLETE` | 400 | QC review not complete |
| `QC_FINDINGS_UNRESOLVED` | 400 | Unresolved QC findings exist |
| `DELIVERY_DOCUMENTS_INCOMPLETE` | 400 | Required documents not complete |
| `TRAILING_DOCUMENTS_OVERDUE` | 400 | Trailing documents overdue |
| `BAILEE_LETTER_NOT_EXECUTED` | 400 | Bailee letter not executed |

---

## Rate Limits

| Endpoint Category | Rate Limit |
|-------------------|------------|
| Read operations | 1000 requests/minute |
| Write operations | 100 requests/minute |
| Wire operations | 20 requests/minute |
| Funding operations | 20 requests/minute |
| Bulk operations | 10 requests/minute |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
