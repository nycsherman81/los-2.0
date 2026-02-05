# Module 05: Underwriting Workstation - API Contract

## Overview

This document defines the REST API contract for the Underwriting Workstation module. The API provides comprehensive endpoints for queue management, decision processing, condition management, exception workflows, and AI-assisted underwriting.

---

## Base URL

```
/api/v1/underwriting
```

## Authentication

All endpoints require JWT Bearer token authentication.

```
Authorization: Bearer <jwt_token>
```

## Standard Response Format

### Success Response
```json
{
  "success": true,
  "data": { },
  "meta": {
    "timestamp": "2025-01-15T10:30:00Z",
    "requestId": "req_abc123",
    "version": "1.0"
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "UW_ERR_001",
    "message": "Human readable error message",
    "details": { },
    "field": "optional_field_name"
  },
  "meta": {
    "timestamp": "2025-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}
```

---

## 1. Queue Management APIs

### 1.1 Get Underwriting Queue

Retrieve the underwriting queue with filtering and sorting.

**Endpoint:** `GET /queue`

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| status | string[] | No | Filter by queue status(es) |
| priority | string[] | No | Filter by priority level(s) |
| assignedTo | uuid | No | Filter by assigned underwriter |
| unassigned | boolean | No | Show only unassigned items |
| loanType | string[] | No | Filter by loan type |
| specialty | string[] | No | Filter by specialty required |
| dueBefore | date | No | Filter by due date |
| slaBreached | boolean | No | Filter for SLA breached items |
| lockExpiring | integer | No | Days until lock expiration |
| search | string | No | Search loan number/borrower |
| sortBy | string | No | Sort field (default: priority_score) |
| sortOrder | string | No | asc or desc (default: desc) |
| page | integer | No | Page number (default: 1) |
| pageSize | integer | No | Items per page (default: 25, max: 100) |

**Response:**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "uuid",
        "loanId": "uuid",
        "loanNumber": "2025-001234",
        "borrowerName": "John Smith",
        "queueStatus": "assigned",
        "queuePriority": "high",
        "priorityScore": 750,
        "assignmentType": "initial_underwrite",
        "reviewType": "full_review",
        "specialtyRequired": "conventional",
        "assignedUnderwriter": {
          "id": "uuid",
          "name": "Jane Underwriter",
          "email": "jane@company.com"
        },
        "receivedAt": "2025-01-14T08:00:00Z",
        "assignedAt": "2025-01-14T09:30:00Z",
        "dueAt": "2025-01-15T17:00:00Z",
        "slaDeadline": "2025-01-15T12:00:00Z",
        "slaStatus": "at_risk",
        "lockExpirationDate": "2025-01-20",
        "daysUntilLockExpiration": 5,
        "closingDate": "2025-01-25",
        "loanAmount": 450000.00,
        "loanType": "conventional",
        "propertyState": "CA",
        "propertyType": "single_family",
        "ltv": 80.000,
        "dti": 42.500,
        "creditScore": 720,
        "ausRecommendation": "approve_eligible",
        "riskRating": "medium",
        "touchCount": 2,
        "returnCount": 0,
        "requiresSecondReview": false,
        "requiresSupervisorReview": false,
        "queueNotes": "Rush - closing date",
        "createdAt": "2025-01-14T08:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 25,
      "totalItems": 156,
      "totalPages": 7
    },
    "summary": {
      "totalInQueue": 156,
      "pending": 45,
      "assigned": 78,
      "inReview": 25,
      "onHold": 8,
      "criticalCount": 12,
      "slaBreachedCount": 3,
      "lockExpiringCount": 18
    }
  }
}
```

---

### 1.2 Get Queue Item Details

Retrieve detailed information for a specific queue item.

**Endpoint:** `GET /queue/{queueItemId}`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "loanNumber": "2025-001234",
    "queueStatus": "in_review",
    "queuePriority": "high",
    "priorityScore": 750,
    "assignmentType": "initial_underwrite",
    "reviewType": "full_review",
    "specialtyRequired": "conventional",
    "assignedUnderwriter": {
      "id": "uuid",
      "name": "Jane Underwriter",
      "email": "jane@company.com",
      "phone": "555-1234"
    },
    "assignedBy": {
      "id": "uuid",
      "name": "Supervisor Name"
    },
    "previousUnderwriter": null,
    "timestamps": {
      "receivedAt": "2025-01-14T08:00:00Z",
      "assignedAt": "2025-01-14T09:30:00Z",
      "startedAt": "2025-01-14T10:00:00Z",
      "completedAt": null,
      "dueAt": "2025-01-15T17:00:00Z",
      "slaDeadline": "2025-01-15T12:00:00Z"
    },
    "timeTracking": {
      "totalActiveMinutes": 45,
      "idleMinutes": 15,
      "touchCount": 3
    },
    "priorityFactors": {
      "lockExpirationDate": "2025-01-20",
      "daysUntilLockExpiration": 5,
      "rateLockPriority": true,
      "closingDate": "2025-01-25",
      "daysUntilClosing": 10,
      "closingPriority": true,
      "borrowerVip": false,
      "loanOfficerPriority": 3
    },
    "loanSummary": {
      "loanAmount": 450000.00,
      "loanType": "conventional",
      "loanPurpose": "purchase",
      "propertyState": "CA",
      "propertyType": "single_family",
      "occupancyType": "primary",
      "ltv": 80.000,
      "cltv": 80.000,
      "dti": 42.500,
      "creditScore": 720
    },
    "ausInfo": {
      "recommendation": "approve_eligible",
      "findingsCount": 5,
      "riskAssessment": "accept"
    },
    "riskRating": "medium",
    "escalation": {
      "level": 0,
      "reason": null
    },
    "hold": {
      "reason": null,
      "until": null
    },
    "workflow": {
      "requiresSecondReview": false,
      "secondReviewerId": null,
      "requiresSupervisorReview": false,
      "supervisorReviewerId": null
    },
    "conditionsSummary": {
      "total": 8,
      "open": 5,
      "cleared": 3,
      "blocking": 2
    },
    "queueNotes": "Rush - closing date approaching",
    "activityLog": [
      {
        "action": "assigned",
        "performedBy": "Supervisor Name",
        "timestamp": "2025-01-14T09:30:00Z",
        "details": "Assigned to Jane Underwriter"
      }
    ]
  }
}
```

---

### 1.3 Assign Queue Item

Assign a queue item to an underwriter.

**Endpoint:** `POST /queue/{queueItemId}/assign`

**Request Body:**
```json
{
  "underwriterId": "uuid",
  "assignmentNotes": "High priority - lock expiring soon",
  "dueAt": "2025-01-15T17:00:00Z",
  "priority": "high"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "queueStatus": "assigned",
    "assignedUnderwriter": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "assignedAt": "2025-01-14T09:30:00Z",
    "assignedBy": {
      "id": "uuid",
      "name": "Supervisor Name"
    },
    "dueAt": "2025-01-15T17:00:00Z",
    "queuePriority": "high"
  }
}
```

---

### 1.4 Auto-Assign Queue Item

Automatically assign a queue item based on workload and specialty.

**Endpoint:** `POST /queue/{queueItemId}/auto-assign`

**Request Body:**
```json
{
  "preferredUnderwriterId": "uuid",
  "excludeUnderwriters": ["uuid1", "uuid2"],
  "urgency": "high"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "assignedUnderwriter": {
      "id": "uuid",
      "name": "Selected Underwriter",
      "currentQueueCount": 15,
      "specialties": ["conventional", "jumbo"]
    },
    "assignmentReason": "Lowest workload with required specialty",
    "assignedAt": "2025-01-14T09:30:00Z"
  }
}
```

---

### 1.5 Reassign Queue Item

Reassign a queue item to a different underwriter.

**Endpoint:** `POST /queue/{queueItemId}/reassign`

**Request Body:**
```json
{
  "newUnderwriterId": "uuid",
  "reassignmentReason": "Original underwriter on PTO",
  "preserveNotes": true,
  "notifyOriginalUnderwriter": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "previousUnderwriter": {
      "id": "uuid",
      "name": "Original Underwriter"
    },
    "newUnderwriter": {
      "id": "uuid",
      "name": "New Underwriter"
    },
    "reassignedAt": "2025-01-14T11:00:00Z",
    "reassignedBy": {
      "id": "uuid",
      "name": "Supervisor Name"
    },
    "reassignmentReason": "Original underwriter on PTO"
  }
}
```

---

### 1.6 Update Queue Item Status

Update the status of a queue item.

**Endpoint:** `PATCH /queue/{queueItemId}/status`

**Request Body:**
```json
{
  "status": "on_hold",
  "reason": "Waiting for additional income documentation",
  "holdUntil": "2025-01-20T17:00:00Z"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "previousStatus": "in_review",
    "newStatus": "on_hold",
    "reason": "Waiting for additional income documentation",
    "holdUntil": "2025-01-20T17:00:00Z",
    "updatedAt": "2025-01-14T14:00:00Z",
    "updatedBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    }
  }
}
```

---

### 1.7 Escalate Queue Item

Escalate a queue item to a supervisor.

**Endpoint:** `POST /queue/{queueItemId}/escalate`

**Request Body:**
```json
{
  "escalationReason": "Exception exceeds delegated authority",
  "escalateToId": "uuid",
  "urgency": "high",
  "preserveAssignment": true,
  "notes": "Need supervisor approval for LTV exception"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "escalationLevel": 1,
    "escalatedTo": {
      "id": "uuid",
      "name": "Supervisor Name"
    },
    "escalatedAt": "2025-01-14T15:00:00Z",
    "escalationReason": "Exception exceeds delegated authority"
  }
}
```

---

### 1.8 Return Queue Item

Return a queue item to the pool or processor.

**Endpoint:** `POST /queue/{queueItemId}/return`

**Request Body:**
```json
{
  "returnReason": "Missing required documentation",
  "returnTo": "processor",
  "returnToUserId": "uuid",
  "itemsNeeded": [
    {
      "description": "2 most recent bank statements",
      "category": "assets"
    },
    {
      "description": "VOE from current employer",
      "category": "employment"
    }
  ],
  "returnNotes": "Please obtain these items before resubmitting"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "queueStatus": "returned",
    "returnCount": 1,
    "returnedTo": {
      "id": "uuid",
      "name": "Processor Name",
      "role": "processor"
    },
    "returnedAt": "2025-01-14T16:00:00Z",
    "returnReason": "Missing required documentation",
    "itemsNeeded": [
      {
        "description": "2 most recent bank statements",
        "category": "assets"
      }
    ]
  }
}
```

---

### 1.9 Get My Queue

Get the current user's assigned queue items.

**Endpoint:** `GET /queue/my-queue`

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| status | string[] | No | Filter by status |
| priority | string[] | No | Filter by priority |
| sortBy | string | No | Sort field |
| sortOrder | string | No | asc or desc |

**Response:**
```json
{
  "success": true,
  "data": {
    "items": [ ],
    "summary": {
      "totalAssigned": 18,
      "inReview": 3,
      "onHold": 2,
      "dueToday": 5,
      "overdue": 1,
      "criticalPriority": 2
    },
    "workloadMetrics": {
      "averageTimePerLoan": 45,
      "completedToday": 4,
      "targetCompletions": 6
    }
  }
}
```

---

### 1.10 Get Queue Statistics

Get queue statistics and metrics.

**Endpoint:** `GET /queue/statistics`

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| period | string | No | today, week, month (default: today) |
| groupBy | string | No | underwriter, specialty, loanType |

**Response:**
```json
{
  "success": true,
  "data": {
    "overview": {
      "totalInQueue": 156,
      "avgWaitTime": 4.5,
      "avgProcessingTime": 2.3,
      "slaComplianceRate": 94.5
    },
    "byStatus": {
      "pending": 45,
      "assigned": 78,
      "inReview": 25,
      "onHold": 8
    },
    "byPriority": {
      "critical": 12,
      "high": 34,
      "normal": 95,
      "low": 15
    },
    "bySpecialty": {
      "conventional": 89,
      "fha": 32,
      "va": 18,
      "jumbo": 12,
      "nonQm": 5
    },
    "throughput": {
      "receivedToday": 25,
      "completedToday": 22,
      "avgTurnaroundHours": 18.5
    },
    "slaMetrics": {
      "withinSla": 147,
      "atRisk": 6,
      "breached": 3
    },
    "underwriterMetrics": [
      {
        "underwriterId": "uuid",
        "name": "Jane Underwriter",
        "assigned": 18,
        "completed": 4,
        "avgDecisionTime": 35,
        "slaCompliance": 100
      }
    ]
  }
}
```

---

## 2. Decision Management APIs

### 2.1 Create Underwriting Decision

Create a new underwriting decision.

**Endpoint:** `POST /loans/{loanId}/decisions`

**Request Body:**
```json
{
  "decisionType": "conditional_approve",
  "queueItemId": "uuid",
  "approvalType": "conditional_approval",
  "approvedLoanAmount": 450000.00,
  "approvedInterestRate": 6.875,
  "approvedLoanTerm": 360,
  "approvedLtv": 80.000,
  "approvedCltv": 80.000,
  "approvedDti": 42.500,
  "decisionSummary": "Loan approved with conditions based on strong credit profile and stable employment history.",
  "detailedAnalysis": "Borrower demonstrates strong credit history with 720 FICO...",
  "riskAssessment": "Medium risk profile with adequate compensating factors.",
  "compensatingFactors": [
    {
      "factor": "Strong credit history",
      "description": "No late payments in 24 months",
      "weight": "significant"
    },
    {
      "factor": "Substantial reserves",
      "description": "12 months PITI in liquid assets",
      "weight": "moderate"
    }
  ],
  "programCode": "CONV30",
  "investorCode": "FNMA",
  "conditions": [
    {
      "conditionCode": "PTD001",
      "conditionType": "prior_to_docs",
      "conditionName": "Final Paystub",
      "conditionDescription": "Provide most recent paystub within 30 days of closing"
    },
    {
      "conditionCode": "PTF001",
      "conditionType": "prior_to_funding",
      "conditionName": "Final Title",
      "conditionDescription": "Final title policy with no exceptions"
    }
  ],
  "ausRecommendationFollowed": true,
  "decisionAuthorityLevel": "standard",
  "requiresSecondReview": false
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "decisionType": "conditional_approve",
    "decisionStatus": "active",
    "decisionDate": "2025-01-14T16:30:00Z",
    "effectiveDate": "2025-01-14",
    "expirationDate": "2025-02-14",
    "approvedTerms": {
      "loanAmount": 450000.00,
      "interestRate": 6.875,
      "loanTerm": 360,
      "ltv": 80.000,
      "cltv": 80.000,
      "dti": 42.500
    },
    "underwriter": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "conditionsCreated": [
      {
        "id": "uuid",
        "conditionCode": "PTD001",
        "conditionName": "Final Paystub",
        "conditionType": "prior_to_docs"
      }
    ],
    "decisionAuthorityLevel": "standard",
    "withinDelegatedAuthority": true
  }
}
```

---

### 2.2 Create Denial Decision

Create a denial decision.

**Endpoint:** `POST /loans/{loanId}/decisions/deny`

**Request Body:**
```json
{
  "queueItemId": "uuid",
  "denialReasons": [
    {
      "code": "CREDIT_SCORE",
      "description": "Credit score below minimum requirement",
      "category": "credit"
    },
    {
      "code": "DTI_EXCEEDED",
      "description": "Debt-to-income ratio exceeds maximum",
      "category": "income"
    }
  ],
  "decisionSummary": "Loan denied due to credit score below program minimum and DTI exceeding guidelines.",
  "detailedAnalysis": "Borrower's credit score of 580 is below the minimum requirement of 620...",
  "riskAssessment": "High risk profile without adequate compensating factors.",
  "adverseActionRequired": true,
  "appealInstructions": "Borrower may appeal within 30 days by providing additional documentation."
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "decisionType": "deny",
    "decisionStatus": "active",
    "decisionDate": "2025-01-14T16:30:00Z",
    "denialReasons": [
      {
        "code": "CREDIT_SCORE",
        "description": "Credit score below minimum requirement",
        "category": "credit"
      }
    ],
    "adverseAction": {
      "required": true,
      "deadline": "2025-01-21",
      "status": "pending"
    },
    "underwriter": {
      "id": "uuid",
      "name": "Jane Underwriter"
    }
  }
}
```

---

### 2.3 Create Suspension Decision

Create a suspension decision.

**Endpoint:** `POST /loans/{loanId}/decisions/suspend`

**Request Body:**
```json
{
  "queueItemId": "uuid",
  "suspendReasons": [
    {
      "code": "MISSING_DOCS",
      "description": "Missing required income documentation",
      "itemsNeeded": [
        "Complete 2 years tax returns",
        "YTD profit and loss statement"
      ]
    }
  ],
  "decisionSummary": "Loan suspended pending receipt of complete income documentation for self-employed borrower.",
  "suspensionExpiration": "2025-02-14",
  "requiredItems": [
    {
      "item": "2022 and 2023 complete tax returns with all schedules",
      "category": "income",
      "dueDate": "2025-01-28"
    },
    {
      "item": "YTD profit and loss statement",
      "category": "income",
      "dueDate": "2025-01-28"
    }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "decisionType": "suspend",
    "decisionStatus": "active",
    "decisionDate": "2025-01-14T16:30:00Z",
    "suspensionExpiration": "2025-02-14",
    "suspendReasons": [ ],
    "requiredItems": [ ],
    "underwriter": {
      "id": "uuid",
      "name": "Jane Underwriter"
    }
  }
}
```

---

### 2.4 Create Counter Offer

Create a counter offer decision.

**Endpoint:** `POST /loans/{loanId}/decisions/counter-offer`

**Request Body:**
```json
{
  "queueItemId": "uuid",
  "originalTerms": {
    "loanAmount": 500000.00,
    "interestRate": 6.500,
    "loanTerm": 360,
    "ltv": 90.000
  },
  "counterOfferTerms": {
    "loanAmount": 450000.00,
    "interestRate": 6.750,
    "loanTerm": 360,
    "ltv": 80.000,
    "requiredDownPayment": 50000.00,
    "conditions": [
      "Borrower must provide additional $50,000 down payment",
      "Gift letter required if down payment is gifted"
    ]
  },
  "counterOfferReason": "LTV of 90% exceeds program maximum for investment property. Counter offering at 80% LTV.",
  "decisionSummary": "Counter offer provided to reduce LTV to program maximum.",
  "counterOfferExpiration": "2025-01-21",
  "acceptanceDeadline": "2025-01-21T17:00:00Z"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "decisionType": "counter_offer",
    "decisionStatus": "active",
    "decisionDate": "2025-01-14T16:30:00Z",
    "counterOfferTerms": {
      "loanAmount": 450000.00,
      "interestRate": 6.750,
      "loanTerm": 360,
      "ltv": 80.000,
      "requiredDownPayment": 50000.00
    },
    "counterOfferExpiration": "2025-01-21",
    "counterOfferStatus": "pending_response",
    "underwriter": {
      "id": "uuid",
      "name": "Jane Underwriter"
    }
  }
}
```

---

### 2.5 Respond to Counter Offer

Record borrower response to counter offer.

**Endpoint:** `POST /loans/{loanId}/decisions/{decisionId}/counter-offer-response`

**Request Body:**
```json
{
  "response": "accepted",
  "responseNotes": "Borrower agreed to increase down payment",
  "responseDate": "2025-01-16T10:00:00Z",
  "modifiedTerms": null
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "counterOfferResponse": "accepted",
    "responseDate": "2025-01-16T10:00:00Z",
    "nextSteps": "Proceed with loan processing at counter offer terms"
  }
}
```

---

### 2.6 Get Loan Decisions

Get all decisions for a loan.

**Endpoint:** `GET /loans/{loanId}/decisions`

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| status | string[] | No | Filter by decision status |
| type | string[] | No | Filter by decision type |
| includeSuperseded | boolean | No | Include superseded decisions |

**Response:**
```json
{
  "success": true,
  "data": {
    "currentDecision": {
      "id": "uuid",
      "decisionType": "conditional_approve",
      "decisionStatus": "active",
      "decisionDate": "2025-01-14T16:30:00Z"
    },
    "decisions": [
      {
        "id": "uuid",
        "decisionType": "conditional_approve",
        "decisionStatus": "active",
        "decisionDate": "2025-01-14T16:30:00Z",
        "underwriter": {
          "id": "uuid",
          "name": "Jane Underwriter"
        },
        "summary": "Loan approved with 8 conditions"
      },
      {
        "id": "uuid",
        "decisionType": "suspend",
        "decisionStatus": "superseded",
        "decisionDate": "2025-01-10T14:00:00Z",
        "underwriter": {
          "id": "uuid",
          "name": "Jane Underwriter"
        },
        "summary": "Suspended for missing documentation"
      }
    ]
  }
}
```

---

### 2.7 Get Decision Details

Get detailed information for a specific decision.

**Endpoint:** `GET /loans/{loanId}/decisions/{decisionId}`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "decisionType": "conditional_approve",
    "decisionStatus": "active",
    "decisionDate": "2025-01-14T16:30:00Z",
    "effectiveDate": "2025-01-14",
    "expirationDate": "2025-02-14",
    "approvalType": "conditional_approval",
    "approvedTerms": {
      "loanAmount": 450000.00,
      "interestRate": 6.875,
      "loanTerm": 360,
      "ltv": 80.000,
      "cltv": 80.000,
      "dti": 42.500
    },
    "decisionSummary": "Loan approved with conditions based on strong credit profile...",
    "detailedAnalysis": "...",
    "riskAssessment": "Medium risk profile with adequate compensating factors.",
    "compensatingFactors": [ ],
    "programCode": "CONV30",
    "investorCode": "FNMA",
    "ausReference": {
      "recommendation": "approve_eligible",
      "followed": true,
      "deviationReason": null
    },
    "qualityMetrics": {
      "incomeVerified": true,
      "employmentVerified": true,
      "assetsVerified": true,
      "creditVerified": true,
      "propertyVerified": true
    },
    "riskScores": {
      "decisionRiskScore": 650,
      "fraudRiskScore": 850,
      "complianceRiskScore": 920
    },
    "decisionAuthority": {
      "level": "standard",
      "withinDelegatedAuthority": true,
      "exceptionReason": null
    },
    "reviewChain": {
      "requiresSecondReview": false,
      "secondReviewer": null,
      "requiresSupervisorReview": false,
      "supervisor": null
    },
    "fairLending": {
      "reviewDone": true,
      "flags": []
    },
    "underwriter": {
      "id": "uuid",
      "name": "Jane Underwriter",
      "authorityLevel": "sr_underwriter"
    },
    "creditMemo": {
      "id": "uuid",
      "memoNumber": "CM-2025-001234"
    },
    "conditions": [ ],
    "createdAt": "2025-01-14T16:30:00Z"
  }
}
```

---

### 2.8 Request Second Review

Request a second review on a decision.

**Endpoint:** `POST /loans/{loanId}/decisions/{decisionId}/request-second-review`

**Request Body:**
```json
{
  "secondReviewerId": "uuid",
  "reviewReason": "Complex income calculation requires verification",
  "reviewPriority": "high",
  "reviewNotes": "Please verify self-employment income calculation"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "decisionId": "uuid",
    "requiresSecondReview": true,
    "secondReviewer": {
      "id": "uuid",
      "name": "Senior Underwriter"
    },
    "reviewRequestedAt": "2025-01-14T17:00:00Z"
  }
}
```

---

### 2.9 Submit Second Review

Submit second review decision.

**Endpoint:** `POST /loans/{loanId}/decisions/{decisionId}/second-review`

**Request Body:**
```json
{
  "decision": "concur",
  "comments": "Income calculation verified. Agree with conditional approval.",
  "modifications": null
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "decisionId": "uuid",
    "secondReviewDecision": "concur",
    "secondReviewDate": "2025-01-14T18:00:00Z",
    "secondReviewer": {
      "id": "uuid",
      "name": "Senior Underwriter"
    },
    "comments": "Income calculation verified. Agree with conditional approval."
  }
}
```

---

## 3. Condition Management APIs

### 3.1 Create Condition

Create a new condition.

**Endpoint:** `POST /loans/{loanId}/conditions`

**Request Body:**
```json
{
  "standardConditionId": "uuid",
  "conditionCode": "PTD-INC-001",
  "conditionCategory": "income",
  "conditionType": "prior_to_docs",
  "conditionName": "Final Paystub",
  "conditionDescription": "Provide most recent paystub dated within 30 days of closing, showing YTD earnings.",
  "detailedRequirements": "Paystub must show: employer name, pay period dates, gross and net pay, YTD earnings, deductions",
  "severity": "standard",
  "isBlocking": true,
  "blocksMilestone": "docs",
  "dueDate": "2025-01-25",
  "responsiblePartyType": "borrower",
  "responsiblePartyName": "John Smith",
  "conditionSource": "underwriter",
  "borrowerVisible": true,
  "borrowerMessage": "Please provide your most recent paystub."
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "conditionCode": "PTD-INC-001",
    "conditionCategory": "income",
    "conditionType": "prior_to_docs",
    "conditionName": "Final Paystub",
    "conditionStatus": "open",
    "severity": "standard",
    "isBlocking": true,
    "blocksMilestone": "docs",
    "dueDate": "2025-01-25",
    "createdDate": "2025-01-14",
    "createdBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    }
  }
}
```

---

### 3.2 Get Loan Conditions

Get all conditions for a loan.

**Endpoint:** `GET /loans/{loanId}/conditions`

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| status | string[] | No | Filter by condition status |
| type | string[] | No | Filter by condition type |
| category | string[] | No | Filter by category |
| blocking | boolean | No | Filter for blocking conditions |
| assignedTo | uuid | No | Filter by assigned user |
| overdue | boolean | No | Filter for overdue conditions |

**Response:**
```json
{
  "success": true,
  "data": {
    "conditions": [
      {
        "id": "uuid",
        "conditionCode": "PTD-INC-001",
        "conditionCategory": "income",
        "conditionType": "prior_to_docs",
        "conditionName": "Final Paystub",
        "conditionStatus": "open",
        "severity": "standard",
        "isBlocking": true,
        "dueDate": "2025-01-25",
        "daysOutstanding": 3,
        "documents": []
      }
    ],
    "summary": {
      "total": 8,
      "byStatus": {
        "open": 5,
        "inReview": 1,
        "cleared": 2,
        "waived": 0
      },
      "byType": {
        "priorToDocs": 4,
        "priorToFunding": 3,
        "postClosing": 1
      },
      "blocking": 3,
      "overdue": 1
    }
  }
}
```

---

### 3.3 Get Condition Details

Get detailed information for a condition.

**Endpoint:** `GET /loans/{loanId}/conditions/{conditionId}`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "decisionId": "uuid",
    "conditionCode": "PTD-INC-001",
    "conditionCategory": "income",
    "conditionType": "prior_to_docs",
    "conditionName": "Final Paystub",
    "conditionDescription": "Provide most recent paystub dated within 30 days of closing.",
    "detailedRequirements": "Paystub must show: employer name, pay period dates...",
    "severity": "standard",
    "isBlocking": true,
    "blocksMilestone": "docs",
    "conditionStatus": "open",
    "dates": {
      "created": "2025-01-14",
      "due": "2025-01-25",
      "reminder": "2025-01-23",
      "received": null,
      "cleared": null
    },
    "responsibleParty": {
      "type": "borrower",
      "name": "John Smith",
      "contact": "john@email.com"
    },
    "followUp": {
      "count": 1,
      "lastFollowUp": "2025-01-16",
      "nextFollowUp": "2025-01-20",
      "notes": "Called borrower, will send by Friday"
    },
    "documents": [
      {
        "id": "uuid",
        "documentId": "uuid",
        "documentName": "Paystub_Jan2025.pdf",
        "uploadedAt": "2025-01-17T10:00:00Z",
        "reviewStatus": "pending_review"
      }
    ],
    "history": [
      {
        "changeType": "created",
        "changedAt": "2025-01-14T16:30:00Z",
        "changedBy": "Jane Underwriter"
      }
    ],
    "borrowerVisible": true,
    "borrowerMessage": "Please provide your most recent paystub.",
    "internalNotes": "Borrower works for XYZ Corp",
    "daysOutstanding": 3,
    "createdBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    }
  }
}
```

---

### 3.4 Update Condition

Update a condition.

**Endpoint:** `PATCH /loans/{loanId}/conditions/{conditionId}`

**Request Body:**
```json
{
  "conditionDescription": "Updated description...",
  "dueDate": "2025-01-28",
  "severity": "high",
  "assignedToId": "uuid",
  "internalNotes": "Added note about update reason"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "conditionStatus": "open",
    "dueDate": "2025-01-28",
    "severity": "high",
    "updatedAt": "2025-01-17T11:00:00Z",
    "updatedBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    }
  }
}
```

---

### 3.5 Clear Condition

Clear/satisfy a condition.

**Endpoint:** `POST /loans/{loanId}/conditions/{conditionId}/clear`

**Request Body:**
```json
{
  "clearingMethod": "document_received",
  "clearingNotes": "Paystub received and verified. YTD earnings consistent with application.",
  "documentIds": ["uuid1", "uuid2"],
  "verificationDetails": {
    "verifiedEmployer": "XYZ Corporation",
    "verifiedIncome": 8500.00,
    "payPeriod": "01/01/2025 - 01/15/2025"
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "conditionStatus": "cleared",
    "clearedDate": "2025-01-17",
    "clearedBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "clearingMethod": "document_received",
    "clearingNotes": "Paystub received and verified."
  }
}
```

---

### 3.6 Waive Condition

Waive a condition.

**Endpoint:** `POST /loans/{loanId}/conditions/{conditionId}/waive`

**Request Body:**
```json
{
  "waiverReason": "Alternative documentation accepted per guideline section 5.2.3",
  "waiverAuthorityLevel": "sr_underwriter",
  "waiverRequiresApproval": false,
  "alternativeDocumentation": "Accepted CPA letter in lieu of tax returns per self-employed guidelines",
  "riskAssessment": "Low risk - CPA letter provides sufficient income verification"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "conditionStatus": "waived",
    "waivedDate": "2025-01-17",
    "waivedBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "waiverReason": "Alternative documentation accepted per guideline section 5.2.3",
    "waiverAuthorityLevel": "sr_underwriter"
  }
}
```

---

### 3.7 Add Condition Document

Link a document to a condition.

**Endpoint:** `POST /loans/{loanId}/conditions/{conditionId}/documents`

**Request Body:**
```json
{
  "documentId": "uuid",
  "associationType": "submitted",
  "notes": "Paystub uploaded by borrower"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "conditionId": "uuid",
    "documentId": "uuid",
    "associationType": "submitted",
    "reviewStatus": "pending_review",
    "submittedDate": "2025-01-17T10:00:00Z"
  }
}
```

---

### 3.8 Review Condition Document

Review a document submitted for a condition.

**Endpoint:** `POST /loans/{loanId}/conditions/{conditionId}/documents/{conditionDocId}/review`

**Request Body:**
```json
{
  "reviewStatus": "accepted",
  "satisfiesCondition": true,
  "documentQuality": "good",
  "legibilityOk": true,
  "completenessOk": true,
  "authenticityVerified": true,
  "acceptanceNotes": "Document verified and acceptable",
  "autoClearCondition": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "reviewStatus": "accepted",
    "reviewDate": "2025-01-17T14:00:00Z",
    "reviewedBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "satisfiesCondition": true,
    "conditionCleared": true
  }
}
```

---

### 3.9 Bulk Add Conditions

Add multiple conditions at once.

**Endpoint:** `POST /loans/{loanId}/conditions/bulk`

**Request Body:**
```json
{
  "conditions": [
    {
      "conditionCode": "PTD-INC-001",
      "conditionCategory": "income",
      "conditionType": "prior_to_docs",
      "conditionName": "Final Paystub",
      "conditionDescription": "Provide most recent paystub"
    },
    {
      "conditionCode": "PTF-TITLE-001",
      "conditionCategory": "title",
      "conditionType": "prior_to_funding",
      "conditionName": "Final Title Policy",
      "conditionDescription": "Final title policy with no exceptions"
    }
  ],
  "decisionId": "uuid"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "conditionsCreated": [
      {
        "id": "uuid",
        "conditionCode": "PTD-INC-001",
        "conditionName": "Final Paystub"
      },
      {
        "id": "uuid",
        "conditionCode": "PTF-TITLE-001",
        "conditionName": "Final Title Policy"
      }
    ],
    "totalCreated": 2
  }
}
```

---

### 3.10 Get Standard Conditions Library

Get available standard conditions.

**Endpoint:** `GET /conditions/library`

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| category | string[] | No | Filter by category |
| type | string[] | No | Filter by condition type |
| loanType | string | No | Filter by applicable loan type |
| search | string | No | Search condition name/description |
| page | integer | No | Page number |
| pageSize | integer | No | Items per page |

**Response:**
```json
{
  "success": true,
  "data": {
    "conditions": [
      {
        "id": "uuid",
        "conditionCode": "STD-INC-001",
        "conditionName": "Final Paystub",
        "conditionCategory": "income",
        "conditionType": "prior_to_docs",
        "conditionTemplate": "Provide most recent paystub dated within {days} days of closing",
        "applicableLoanTypes": ["conventional", "fha", "va"],
        "requiredDocumentTypes": ["paystub"],
        "defaultDueDays": 30,
        "isBlocking": true,
        "blocksMilestone": "docs"
      }
    ],
    "pagination": {
      "page": 1,
      "pageSize": 25,
      "totalItems": 156,
      "totalPages": 7
    }
  }
}
```

---

### 3.11 Add Condition Follow-Up

Record a follow-up on a condition.

**Endpoint:** `POST /loans/{loanId}/conditions/{conditionId}/follow-up`

**Request Body:**
```json
{
  "followUpMethod": "phone",
  "contactedParty": "borrower",
  "notes": "Called borrower, will provide documents by Friday",
  "nextFollowUpDate": "2025-01-20",
  "outcome": "pending_response"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "conditionId": "uuid",
    "followUpCount": 2,
    "lastFollowUp": "2025-01-17",
    "nextFollowUp": "2025-01-20",
    "notes": "Called borrower, will provide documents by Friday"
  }
}
```

---

## 4. Checklist Management APIs

### 4.1 Create Checklist

Create a new checklist for a loan.

**Endpoint:** `POST /loans/{loanId}/checklists`

**Request Body:**
```json
{
  "checklistTemplateId": "uuid",
  "checklistType": "full_underwrite",
  "checklistName": "Conventional Full Underwrite Checklist",
  "assignedToId": "uuid",
  "decisionId": "uuid"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "checklistName": "Conventional Full Underwrite Checklist",
    "checklistType": "full_underwrite",
    "checklistStatus": "not_started",
    "totalItems": 45,
    "completedItems": 0,
    "assignedTo": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "createdAt": "2025-01-14T08:00:00Z"
  }
}
```

---

### 4.2 Get Loan Checklists

Get all checklists for a loan.

**Endpoint:** `GET /loans/{loanId}/checklists`

**Response:**
```json
{
  "success": true,
  "data": {
    "checklists": [
      {
        "id": "uuid",
        "checklistName": "Conventional Full Underwrite Checklist",
        "checklistType": "full_underwrite",
        "checklistStatus": "in_progress",
        "totalItems": 45,
        "completedItems": 32,
        "passedItems": 30,
        "failedItems": 2,
        "completionPercentage": 71.11,
        "hasExceptions": true,
        "hasFailures": true,
        "assignedTo": {
          "id": "uuid",
          "name": "Jane Underwriter"
        }
      }
    ]
  }
}
```

---

### 4.3 Get Checklist Details

Get detailed checklist with all items.

**Endpoint:** `GET /loans/{loanId}/checklists/{checklistId}`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "checklistName": "Conventional Full Underwrite Checklist",
    "checklistType": "full_underwrite",
    "checklistStatus": "in_progress",
    "progress": {
      "totalItems": 45,
      "completedItems": 32,
      "passedItems": 30,
      "failedItems": 2,
      "naItems": 0,
      "completionPercentage": 71.11
    },
    "sections": [
      {
        "sectionName": "Credit Analysis",
        "items": [
          {
            "id": "uuid",
            "itemSequence": 1,
            "itemDescription": "Verify credit score meets minimum requirement",
            "itemType": "verification",
            "responseType": "pass_fail",
            "itemResult": "pass",
            "responseValue": "Pass",
            "evidenceRequired": false,
            "isRequired": true,
            "isCritical": true,
            "completedAt": "2025-01-14T09:00:00Z",
            "completedBy": "Jane Underwriter"
          },
          {
            "id": "uuid",
            "itemSequence": 2,
            "itemDescription": "Verify no bankruptcies within 4 years",
            "itemType": "verification",
            "responseType": "pass_fail",
            "itemResult": "fail",
            "responseValue": "Fail",
            "reviewerNotes": "Chapter 7 discharged 3 years ago",
            "exceptionRequested": true,
            "exceptionId": "uuid"
          }
        ]
      }
    ],
    "assignedTo": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "startedAt": "2025-01-14T08:30:00Z"
  }
}
```

---

### 4.4 Update Checklist Item

Update a checklist item response.

**Endpoint:** `PATCH /loans/{loanId}/checklists/{checklistId}/items/{itemId}`

**Request Body:**
```json
{
  "itemResult": "pass",
  "responseValue": "Verified",
  "numericValue": 720,
  "reviewerNotes": "Credit score of 720 meets 620 minimum",
  "evidenceDocumentId": "uuid"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "itemResult": "pass",
    "responseValue": "Verified",
    "completedAt": "2025-01-14T09:15:00Z",
    "completedBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "checklistProgress": {
      "completedItems": 33,
      "completionPercentage": 73.33
    }
  }
}
```

---

### 4.5 Complete Checklist

Mark a checklist as complete.

**Endpoint:** `POST /loans/{loanId}/checklists/{checklistId}/complete`

**Request Body:**
```json
{
  "completionNotes": "Checklist completed. 2 exceptions documented.",
  "acknowledgeFailures": true,
  "exceptionIds": ["uuid1", "uuid2"]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "checklistStatus": "completed",
    "completedAt": "2025-01-14T16:00:00Z",
    "completedBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "finalProgress": {
      "totalItems": 45,
      "passedItems": 43,
      "failedItems": 2,
      "completionPercentage": 100
    },
    "requiresSupervisorReview": true
  }
}
```

---

## 5. Exception Management APIs

### 5.1 Create Exception Request

Request a guideline exception.

**Endpoint:** `POST /loans/{loanId}/exceptions`

**Request Body:**
```json
{
  "exceptionType": "dti",
  "exceptionCode": "DTI-EXCEED-001",
  "exceptionName": "DTI Above Maximum",
  "exceptionDescription": "Requesting exception for DTI of 48% against maximum of 45%",
  "guidelineCategory": "income",
  "guidelineReference": "FNMA Selling Guide B3-6-02",
  "guidelineRequirement": "Maximum DTI of 45% for conforming loans",
  "actualValue": "48%",
  "requiredValue": "45%",
  "variancePercentage": 6.67,
  "businessJustification": "Borrower has exceptional credit history and substantial reserves that offset the elevated DTI.",
  "compensatingFactors": [
    {
      "factor": "Excellent credit history",
      "description": "760 FICO with no late payments in 7 years",
      "supportingEvidence": "Credit report"
    },
    {
      "factor": "Substantial reserves",
      "description": "18 months PITI in liquid reserves",
      "supportingEvidence": "Bank statements"
    },
    {
      "factor": "Stable employment",
      "description": "12 years with same employer",
      "supportingEvidence": "VOE"
    }
  ],
  "riskAssessment": "Low default risk due to strong compensating factors",
  "supportingDocumentIds": ["uuid1", "uuid2"],
  "decisionId": "uuid"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "exceptionCode": "DTI-EXCEED-001",
    "exceptionType": "dti",
    "exceptionName": "DTI Above Maximum",
    "exceptionStatus": "pending",
    "requiredApprovalLevel": "supervisor",
    "requestedDate": "2025-01-14",
    "requestedBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "approvalWorkflow": [
      {
        "level": "supervisor",
        "status": "pending",
        "approver": null
      }
    ]
  }
}
```

---

### 5.2 Get Loan Exceptions

Get all exceptions for a loan.

**Endpoint:** `GET /loans/{loanId}/exceptions`

**Response:**
```json
{
  "success": true,
  "data": {
    "exceptions": [
      {
        "id": "uuid",
        "exceptionCode": "DTI-EXCEED-001",
        "exceptionType": "dti",
        "exceptionName": "DTI Above Maximum",
        "exceptionStatus": "approved",
        "requiredApprovalLevel": "supervisor",
        "currentApprovalLevel": "supervisor",
        "requestedDate": "2025-01-14",
        "decisionDate": "2025-01-15",
        "requestedBy": {
          "id": "uuid",
          "name": "Jane Underwriter"
        },
        "decidedBy": {
          "id": "uuid",
          "name": "Supervisor Name"
        }
      }
    ],
    "summary": {
      "total": 2,
      "pending": 0,
      "approved": 2,
      "denied": 0
    }
  }
}
```

---

### 5.3 Get Exception Details

Get detailed exception information.

**Endpoint:** `GET /loans/{loanId}/exceptions/{exceptionId}`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "exceptionCode": "DTI-EXCEED-001",
    "exceptionType": "dti",
    "exceptionName": "DTI Above Maximum",
    "exceptionDescription": "Requesting exception for DTI of 48% against maximum of 45%",
    "guidelineReference": {
      "category": "income",
      "reference": "FNMA Selling Guide B3-6-02",
      "requirement": "Maximum DTI of 45% for conforming loans"
    },
    "variance": {
      "actualValue": "48%",
      "requiredValue": "45%",
      "amount": "3%",
      "percentage": 6.67
    },
    "businessJustification": "Borrower has exceptional credit history...",
    "compensatingFactors": [ ],
    "riskAssessment": "Low default risk due to strong compensating factors",
    "exceptionStatus": "approved",
    "approvalDetails": {
      "requiredLevel": "supervisor",
      "finalDecision": "approved",
      "decisionDate": "2025-01-15",
      "decisionBy": {
        "id": "uuid",
        "name": "Supervisor Name"
      },
      "decisionComments": "Approved based on strong compensating factors"
    },
    "approvalConditions": [
      "Additional reserve verification at closing",
      "Post-close audit"
    ],
    "pricingImpact": {
      "llpaAdjustment": 0.25,
      "rateAdjustment": null,
      "feeAdjustment": null
    },
    "supportingDocuments": [ ],
    "precedent": {
      "hasPrecedent": true,
      "precedentLoanIds": ["uuid"],
      "notes": "Similar exception approved for loan 2024-045678"
    },
    "approvalChain": [
      {
        "approvalLevel": "supervisor",
        "approvalSequence": 1,
        "approver": {
          "id": "uuid",
          "name": "Supervisor Name"
        },
        "approvalDecision": "approved",
        "decisionDate": "2025-01-15T10:00:00Z",
        "comments": "Approved based on strong compensating factors"
      }
    ],
    "requestedBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "requestedDate": "2025-01-14"
  }
}
```

---

### 5.4 Approve Exception

Approve an exception request.

**Endpoint:** `POST /loans/{loanId}/exceptions/{exceptionId}/approve`

**Request Body:**
```json
{
  "decision": "approved",
  "comments": "Approved based on strong compensating factors including excellent credit history and substantial reserves.",
  "conditionsAdded": [
    "Additional reserve verification at closing"
  ],
  "riskAssessment": "acceptable",
  "riskNotes": "Compensating factors adequately mitigate elevated DTI risk"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "exceptionStatus": "approved",
    "finalDecision": "approved",
    "decisionDate": "2025-01-15T10:00:00Z",
    "approvedBy": {
      "id": "uuid",
      "name": "Supervisor Name"
    },
    "conditionsAdded": [
      "Additional reserve verification at closing"
    ]
  }
}
```

---

### 5.5 Deny Exception

Deny an exception request.

**Endpoint:** `POST /loans/{loanId}/exceptions/{exceptionId}/deny`

**Request Body:**
```json
{
  "decision": "denied",
  "comments": "Compensating factors insufficient to offset risk",
  "riskAssessment": "unacceptable",
  "alternativeOptions": "Consider reducing loan amount or obtaining co-signer"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "exceptionStatus": "denied",
    "finalDecision": "denied",
    "decisionDate": "2025-01-15T10:00:00Z",
    "deniedBy": {
      "id": "uuid",
      "name": "Supervisor Name"
    },
    "denialReason": "Compensating factors insufficient to offset risk"
  }
}
```

---

### 5.6 Escalate Exception

Escalate an exception to higher authority.

**Endpoint:** `POST /loans/{loanId}/exceptions/{exceptionId}/escalate`

**Request Body:**
```json
{
  "escalateToLevel": "manager",
  "escalateToUserId": "uuid",
  "escalationReason": "Exception amount exceeds supervisor authority",
  "escalationNotes": "Requires manager approval for variance > 5%"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "exceptionStatus": "under_review",
    "currentApprovalLevel": "manager",
    "escalatedTo": {
      "id": "uuid",
      "name": "Manager Name"
    },
    "escalationCount": 1,
    "escalatedAt": "2025-01-15T11:00:00Z"
  }
}
```

---

### 5.7 Get Pending Exception Approvals

Get exceptions pending approval for current user.

**Endpoint:** `GET /exceptions/pending-approval`

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| exceptionType | string[] | No | Filter by exception type |
| urgency | string | No | Filter by urgency |
| page | integer | No | Page number |
| pageSize | integer | No | Items per page |

**Response:**
```json
{
  "success": true,
  "data": {
    "exceptions": [
      {
        "id": "uuid",
        "loanId": "uuid",
        "loanNumber": "2025-001234",
        "borrowerName": "John Smith",
        "exceptionType": "dti",
        "exceptionName": "DTI Above Maximum",
        "requestedBy": "Jane Underwriter",
        "requestedDate": "2025-01-14",
        "daysOutstanding": 1,
        "urgency": "normal"
      }
    ],
    "pagination": {
      "page": 1,
      "totalItems": 5
    }
  }
}
```

---

## 6. Credit Memo APIs

### 6.1 Create Credit Memo

Create a new credit memo.

**Endpoint:** `POST /loans/{loanId}/credit-memos`

**Request Body:**
```json
{
  "memoType": "conditional_approval",
  "templateId": "uuid",
  "decisionId": "uuid",
  "memoTitle": "Credit Memo - Conditional Approval",
  "executiveSummary": "Loan recommended for conditional approval based on...",
  "loanSummary": {
    "loanAmount": 450000.00,
    "term": 360,
    "rate": 6.875,
    "ltv": 80.0,
    "cltv": 80.0,
    "dti": 42.5,
    "loanPurpose": "Purchase",
    "propertyInfo": "Single family residence in San Diego, CA"
  },
  "borrowerAnalysis": {
    "creditSummary": "Primary borrower FICO 720, no derogatory credit...",
    "incomeAnalysis": "Combined qualifying income of $8,500/month...",
    "employmentHistory": "Primary borrower employed 5 years with ABC Corp...",
    "assetsAnalysis": "Total verified assets of $150,000...",
    "liabilitiesAnalysis": "Total monthly obligations of $1,200..."
  },
  "creditHistorySummary": "Strong credit profile with no late payments...",
  "incomeAnalysis": "Stable salaried income verified via paystubs...",
  "employmentAnalysis": "Long tenure with current employer...",
  "assetAnalysis": "Sufficient assets for down payment and reserves...",
  "debtAnalysis": "Manageable debt load with good payment history...",
  "propertyAnalysis": {
    "propertyDescription": "3BR/2BA single family home built in 2010...",
    "valueAnalysis": "Appraisal supports purchase price of $562,500...",
    "condition": "Good condition, no deferred maintenance...",
    "marketability": "Active market with good days on market..."
  },
  "collateralAnalysis": "Property adequately secures the loan...",
  "appraisalReview": "Appraisal reviewed and found reasonable...",
  "riskAnalysis": {
    "overallRisk": "Medium",
    "riskFactors": ["Elevated DTI"],
    "mitigants": ["Strong credit", "Substantial reserves"]
  },
  "riskSummary": "Medium risk profile with adequate compensating factors...",
  "compensatingFactors": "Strong credit history, substantial reserves...",
  "ausSummary": {
    "system": "DU",
    "recommendation": "Approve/Eligible",
    "findings": ["Verbal VOE required", "Asset verification required"],
    "deviations": []
  },
  "auseFindingsAnalysis": "DU findings addressed through conditions...",
  "complianceSummary": {
    "qmStatus": "QM Safe Harbor",
    "atrStatus": "ATR compliant",
    "hoepsStatus": "Not HOEPA",
    "hmdaData": "Reported"
  },
  "complianceAnalysis": "Loan meets all QM and compliance requirements...",
  "conditionsSummary": {
    "ptdConditions": 5,
    "ptfConditions": 3,
    "postClosing": 0
  },
  "exceptionsSummary": [
    {
      "type": "DTI Exception",
      "approved": true,
      "approver": "Supervisor Name"
    }
  ],
  "recommendation": "conditional_approve",
  "recommendationRationale": "Based on the analysis above, this loan is recommended for conditional approval with the conditions outlined.",
  "decisionTerms": {
    "approvedAmount": 450000.00,
    "approvedRate": 6.875,
    "approvedTerm": 360,
    "conditions": 8
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "memoNumber": "CM-2025-001234",
    "loanId": "uuid",
    "memoType": "conditional_approval",
    "memoStatus": "draft",
    "memoTitle": "Credit Memo - Conditional Approval",
    "createdAt": "2025-01-14T16:30:00Z",
    "createdBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    }
  }
}
```

---

### 6.2 Get Loan Credit Memos

Get all credit memos for a loan.

**Endpoint:** `GET /loans/{loanId}/credit-memos`

**Response:**
```json
{
  "success": true,
  "data": {
    "memos": [
      {
        "id": "uuid",
        "memoNumber": "CM-2025-001234",
        "memoType": "conditional_approval",
        "memoStatus": "finalized",
        "memoTitle": "Credit Memo - Conditional Approval",
        "recommendation": "conditional_approve",
        "createdAt": "2025-01-14T16:30:00Z",
        "finalizedAt": "2025-01-14T17:00:00Z",
        "author": {
          "id": "uuid",
          "name": "Jane Underwriter"
        }
      }
    ]
  }
}
```

---

### 6.3 Get Credit Memo Details

Get detailed credit memo.

**Endpoint:** `GET /loans/{loanId}/credit-memos/{memoId}`

**Response:** Full credit memo object with all sections.

---

### 6.4 Update Credit Memo

Update a credit memo (only in draft status).

**Endpoint:** `PATCH /loans/{loanId}/credit-memos/{memoId}`

**Request Body:** Partial update of any memo fields.

---

### 6.5 Submit Credit Memo for Review

Submit credit memo for review.

**Endpoint:** `POST /loans/{loanId}/credit-memos/{memoId}/submit-for-review`

**Request Body:**
```json
{
  "reviewerId": "uuid",
  "reviewNotes": "Please review and approve"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "memoStatus": "pending_review",
    "submittedAt": "2025-01-14T16:45:00Z",
    "reviewer": {
      "id": "uuid",
      "name": "Senior Underwriter"
    }
  }
}
```

---

### 6.6 Approve/Finalize Credit Memo

Approve and finalize a credit memo.

**Endpoint:** `POST /loans/{loanId}/credit-memos/{memoId}/finalize`

**Request Body:**
```json
{
  "approvalComments": "Memo reviewed and approved",
  "generateDocument": true
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "memoStatus": "finalized",
    "finalizedAt": "2025-01-14T17:00:00Z",
    "approvedBy": {
      "id": "uuid",
      "name": "Senior Underwriter"
    },
    "generatedDocument": {
      "id": "uuid",
      "documentName": "CM-2025-001234.pdf"
    }
  }
}
```

---

## 7. AI Recommendation APIs

### 7.1 Request AI Recommendation

Request an AI-generated underwriting recommendation.

**Endpoint:** `POST /loans/{loanId}/ai-recommendations`

**Request Body:**
```json
{
  "recommendationType": "approval_recommendation",
  "analysisScope": "full",
  "includeConditionSuggestions": true,
  "includePeerComparison": true,
  "modelPreference": "latest"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "recommendationType": "approval_recommendation",
    "status": "processing",
    "requestedAt": "2025-01-14T10:00:00Z",
    "estimatedCompletionSeconds": 30
  }
}
```

---

### 7.2 Get AI Recommendation

Get AI recommendation results.

**Endpoint:** `GET /loans/{loanId}/ai-recommendations/{recommendationId}`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "aiModel": {
      "name": "UW-Assist-v3",
      "version": "3.2.1",
      "type": "decision_support"
    },
    "recommendationType": "approval_recommendation",
    "recommendationCode": "AI-REC-001",
    "recommendationTitle": "Conditional Approval Recommended",
    "recommendationDescription": "Based on analysis of loan data, AI recommends conditional approval with specified conditions.",
    "primaryAction": "conditional_approve",
    "confidence": {
      "score": 0.87,
      "level": "high",
      "factors": [
        {
          "factor": "Credit profile strength",
          "contribution": 0.25
        },
        {
          "factor": "Income stability",
          "contribution": 0.20
        },
        {
          "factor": "Property value support",
          "contribution": 0.18
        }
      ]
    },
    "riskAssessment": {
      "predictedRiskScore": 680,
      "predictedRiskRating": "moderate",
      "predictedDefaultProbability": 0.012,
      "predictedLossSeverity": 0.35
    },
    "keyFactors": [
      {
        "factorName": "Credit Score",
        "value": "720",
        "weight": 0.25,
        "impact": "positive",
        "explanation": "Credit score of 720 indicates strong credit management"
      },
      {
        "factorName": "DTI Ratio",
        "value": "48%",
        "weight": 0.20,
        "impact": "negative",
        "explanation": "DTI of 48% exceeds typical guideline of 45%"
      }
    ],
    "positiveIndicators": [
      {
        "indicator": "No derogatory credit",
        "significance": "high"
      },
      {
        "indicator": "12 months reserves",
        "significance": "high"
      }
    ],
    "negativeIndicators": [
      {
        "indicator": "Elevated DTI",
        "significance": "medium",
        "mitigation": "Strong reserves and credit history"
      }
    ],
    "suggestedConditions": [
      {
        "conditionCode": "PTD-INC-001",
        "conditionText": "Provide final paystub within 30 days of closing",
        "reason": "Verify income continuity"
      },
      {
        "conditionCode": "PTF-RESERVE-001",
        "conditionText": "Verify reserves at closing",
        "reason": "Confirm compensating factor"
      }
    ],
    "alternativeRecommendations": [
      {
        "action": "approve",
        "confidence": 0.72,
        "rationale": "Could approve if DTI reduced to 45%"
      }
    ],
    "similarLoansAnalysis": {
      "count": 1250,
      "avgPerformance": "97.2% performing",
      "similarityScore": 0.85
    },
    "dataQuality": {
      "score": 0.92,
      "missingData": ["VOE completion date"],
      "dataIssues": []
    },
    "explainability": {
      "summary": "Recommendation based on analysis of credit, income, assets, and collateral factors...",
      "protectedClassImpact": "No disparate impact detected"
    },
    "humanDecision": null,
    "feedbackProvided": false,
    "requestTimestamp": "2025-01-14T10:00:00Z",
    "responseTimestamp": "2025-01-14T10:00:28Z",
    "processingTimeMs": 28000
  }
}
```

---

### 7.3 Record Human Decision on AI Recommendation

Record how the underwriter responded to the AI recommendation.

**Endpoint:** `POST /loans/{loanId}/ai-recommendations/{recommendationId}/human-decision`

**Request Body:**
```json
{
  "decision": "accepted",
  "overrideReason": null,
  "modifications": null,
  "comments": "AI recommendation aligns with my analysis"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "humanDecision": "accepted",
    "humanDecisionDate": "2025-01-14T10:30:00Z",
    "humanDecisionBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "agreementWithHuman": true
  }
}
```

---

### 7.4 Provide Feedback on AI Recommendation

Provide feedback to improve AI models.

**Endpoint:** `POST /loans/{loanId}/ai-recommendations/{recommendationId}/feedback`

**Request Body:**
```json
{
  "feedbackScore": 4,
  "feedbackComments": "Recommendation was helpful, condition suggestions were accurate",
  "accuracyRating": "accurate",
  "helpfulnessRating": "very_helpful"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "feedbackProvided": true,
    "feedbackScore": 4,
    "feedbackDate": "2025-01-14T10:35:00Z"
  }
}
```

---

### 7.5 Get AI Recommendation History

Get all AI recommendations for a loan.

**Endpoint:** `GET /loans/{loanId}/ai-recommendations`

**Response:**
```json
{
  "success": true,
  "data": {
    "recommendations": [
      {
        "id": "uuid",
        "recommendationType": "approval_recommendation",
        "primaryAction": "conditional_approve",
        "confidenceScore": 0.87,
        "humanDecision": "accepted",
        "requestedAt": "2025-01-14T10:00:00Z"
      }
    ],
    "summary": {
      "totalRecommendations": 3,
      "acceptedCount": 2,
      "overriddenCount": 1,
      "averageConfidence": 0.82
    }
  }
}
```

---

## 8. Loan Comparison APIs

### 8.1 Generate Loan Comparison

Generate a comparison with similar loans.

**Endpoint:** `POST /loans/{loanId}/comparisons`

**Request Body:**
```json
{
  "comparisonType": "peer_loans",
  "comparisonPurpose": "decision_support",
  "comparisonCriteria": {
    "loanType": "conventional",
    "propertyType": "single_family",
    "ltvRange": [75, 85],
    "dtiRange": [40, 50],
    "creditRange": [700, 750],
    "propertyState": "CA",
    "timePeriod": "12_months"
  },
  "maxComparisons": 50
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "comparisonType": "peer_loans",
    "status": "completed",
    "totalLoansCompared": 1250,
    "matchingCriteriaCount": 48,
    "subjectLoanMetrics": {
      "ltv": 80.0,
      "dti": 48.0,
      "creditScore": 720,
      "loanAmount": 450000
    },
    "statisticalSummary": {
      "ltv": {
        "mean": 79.5,
        "median": 80.0,
        "stdDev": 3.2,
        "min": 75.0,
        "max": 85.0
      },
      "dti": {
        "mean": 43.2,
        "median": 43.0,
        "stdDev": 4.1,
        "min": 40.0,
        "max": 50.0
      }
    },
    "subjectPercentileRank": {
      "ltv": 52,
      "dti": 85,
      "creditScore": 68
    },
    "performanceComparison": {
      "defaultRate": 0.008,
      "prepaymentRate": 0.12,
      "delinquencyRate30": 0.02,
      "averageLossSeverity": 0.32
    },
    "keyFindings": [
      {
        "finding": "Subject DTI is in 85th percentile",
        "significance": "elevated_risk",
        "recommendation": "Document compensating factors"
      }
    ],
    "confidenceScore": 0.88,
    "dataQualityScore": 0.95,
    "generatedAt": "2025-01-14T10:00:00Z"
  }
}
```

---

### 8.2 Get Loan Comparisons

Get existing comparisons for a loan.

**Endpoint:** `GET /loans/{loanId}/comparisons`

---

## 9. Underwriter Notes APIs

### 9.1 Add Note

Add a note to a loan.

**Endpoint:** `POST /loans/{loanId}/notes`

**Request Body:**
```json
{
  "noteType": "analysis",
  "noteCategory": "income",
  "subject": "Self-Employment Income Analysis",
  "noteContent": "Reviewed 2 years tax returns. Business income trending upward...",
  "visibility": "internal",
  "importance": "normal",
  "relatedConditionId": null,
  "actionRequired": false
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "loanId": "uuid",
    "noteType": "analysis",
    "noteCategory": "income",
    "subject": "Self-Employment Income Analysis",
    "noteStatus": "active",
    "author": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "createdAt": "2025-01-14T11:00:00Z"
  }
}
```

---

### 9.2 Get Loan Notes

Get all notes for a loan.

**Endpoint:** `GET /loans/{loanId}/notes`

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| noteType | string[] | No | Filter by note type |
| category | string[] | No | Filter by category |
| visibility | string | No | Filter by visibility |
| actionRequired | boolean | No | Filter for action items |
| pinned | boolean | No | Filter pinned notes |

**Response:**
```json
{
  "success": true,
  "data": {
    "notes": [
      {
        "id": "uuid",
        "noteType": "analysis",
        "noteCategory": "income",
        "subject": "Self-Employment Income Analysis",
        "noteContent": "Reviewed 2 years tax returns...",
        "visibility": "internal",
        "importance": "normal",
        "isPinned": false,
        "actionRequired": false,
        "replyCount": 2,
        "author": {
          "id": "uuid",
          "name": "Jane Underwriter"
        },
        "createdAt": "2025-01-14T11:00:00Z"
      }
    ],
    "summary": {
      "total": 12,
      "byType": {
        "analysis": 5,
        "general": 4,
        "risk_assessment": 2,
        "condition_note": 1
      },
      "actionItems": 2
    }
  }
}
```

---

### 9.3 Reply to Note

Add a reply to a note.

**Endpoint:** `POST /loans/{loanId}/notes/{noteId}/replies`

**Request Body:**
```json
{
  "noteContent": "Agree with the income analysis. Recommend approval.",
  "visibility": "internal"
}
```

---

### 9.4 Pin/Unpin Note

Pin or unpin a note.

**Endpoint:** `POST /loans/{loanId}/notes/{noteId}/pin`

**Request Body:**
```json
{
  "pinned": true
}
```

---

## 10. Underwriter Authority APIs

### 10.1 Get Underwriter Authority

Get underwriter's delegated authority.

**Endpoint:** `GET /underwriters/{underwriterId}/authority`

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "userId": "uuid",
    "authorityLevel": "sr_underwriter",
    "loanTypeAuthorities": {
      "conventional": true,
      "fha": true,
      "va": true,
      "usda": false,
      "jumbo": true,
      "nonQm": false,
      "commercial": false,
      "renovation": false
    },
    "amountLimits": {
      "maxLoanAmount": 1500000,
      "maxLtv": 97.0,
      "maxCltv": 105.0,
      "minCreditScore": 580,
      "maxDti": 50.0
    },
    "exceptionAuthority": {
      "level": "standard",
      "maxExceptionAmount": 25000,
      "maxLtvException": 2.0,
      "maxDtiException": 3.0
    },
    "decisionTypes": {
      "canApprove": true,
      "canDeny": true,
      "canSuspend": true,
      "canCounterOffer": true,
      "canClearConditions": true,
      "canWaiveConditions": true,
      "canApproveExceptions": true
    },
    "queueManagement": {
      "maxQueueCapacity": 50,
      "dailyDecisionTarget": 8
    },
    "effectiveDate": "2024-01-01",
    "expirationDate": null,
    "isActive": true,
    "certifications": [
      {
        "type": "Conventional Underwriting",
        "date": "2023-06-15",
        "expiration": "2025-06-15"
      }
    ]
  }
}
```

---

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| UW_ERR_001 | 404 | Queue item not found |
| UW_ERR_002 | 400 | Invalid queue status transition |
| UW_ERR_003 | 403 | Insufficient authority for decision |
| UW_ERR_004 | 400 | Loan already has active decision |
| UW_ERR_005 | 404 | Condition not found |
| UW_ERR_006 | 400 | Condition cannot be cleared |
| UW_ERR_007 | 400 | Condition cannot be waived |
| UW_ERR_008 | 404 | Exception not found |
| UW_ERR_009 | 403 | Not authorized to approve exception |
| UW_ERR_010 | 400 | Exception already decided |
| UW_ERR_011 | 404 | Credit memo not found |
| UW_ERR_012 | 400 | Credit memo not in draft status |
| UW_ERR_013 | 400 | Checklist not found |
| UW_ERR_014 | 400 | Checklist already completed |
| UW_ERR_015 | 400 | AI recommendation failed |
| UW_ERR_016 | 400 | Underwriter capacity exceeded |
| UW_ERR_017 | 400 | Decision requires second review |
| UW_ERR_018 | 400 | Missing required conditions |
| UW_ERR_019 | 400 | Counter offer expired |
| UW_ERR_020 | 400 | Invalid decision for loan status |

---

## Webhook Events

The underwriting module publishes the following events:

| Event | Trigger |
|-------|---------|
| `queue.item.created` | New item added to queue |
| `queue.item.assigned` | Queue item assigned |
| `queue.item.reassigned` | Queue item reassigned |
| `queue.item.completed` | Queue item completed |
| `queue.item.returned` | Queue item returned |
| `decision.created` | New decision created |
| `decision.approval` | Loan approved |
| `decision.denial` | Loan denied |
| `decision.suspension` | Loan suspended |
| `decision.counter_offer` | Counter offer created |
| `condition.created` | Condition created |
| `condition.cleared` | Condition cleared |
| `condition.waived` | Condition waived |
| `exception.requested` | Exception requested |
| `exception.approved` | Exception approved |
| `exception.denied` | Exception denied |
| `credit_memo.finalized` | Credit memo finalized |
| `ai.recommendation.ready` | AI recommendation available |

---

## Rate Limits

| Endpoint Category | Limit |
|-------------------|-------|
| Queue queries | 100/minute |
| Decision writes | 30/minute |
| Condition updates | 60/minute |
| AI recommendations | 10/minute |
| Bulk operations | 5/minute |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2025-01-15 | Initial API specification |
