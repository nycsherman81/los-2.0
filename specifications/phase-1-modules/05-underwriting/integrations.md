# Module 05: Underwriting Workstation - Integrations

## Overview

This document defines all integration points for the Underwriting Workstation module, including connections to automated underwriting systems (AUS), document management, compliance engines, pricing systems, and AI/ML platforms.

---

## 1. Automated Underwriting System (AUS) Integration

### 1.1 Desktop Underwriter (DU) Integration

#### Overview
Integration with Fannie Mae's Desktop Underwriter for automated credit risk assessment.

#### Inbound Data (DU to LOS)

**Event**: `aus.du.findings.received`

**Data Mapping**:

| DU Field | LOS Field | Description |
|----------|-----------|-------------|
| CaseFileID | aus_case_id | DU case identifier |
| SubmissionNumber | aus_submission_number | Submission sequence |
| LoanCasefileStatusType | aus_recommendation | Overall recommendation |
| RiskAssessmentType | risk_assessment | Risk level |
| TotalScorecard | risk_score | Numeric score |
| Message[] | aus_findings | Array of findings |
| EligibilityProductType | eligible_products | Eligible products |
| ConditionMessage[] | suggested_conditions | Condition requirements |

**Finding Transformation**:

```json
{
  "finding": {
    "findingId": "DU001234",
    "messageId": "0001",
    "messageType": "Condition",
    "messageCategory": "Assets",
    "messageText": "Verify deposit of $15,000 on bank statement",
    "severity": "Warning",
    "findingStatus": "Active",
    "mappedConditionCode": "CONV-PTD-ASSET-001"
  }
}
```

**DU Recommendation Mapping**:

| DU Recommendation | LOS Recommendation | Auto-Actions |
|-------------------|-------------------|--------------|
| Approve/Eligible | approve_eligible | Generate approval checklist |
| Approve/Ineligible | approve_ineligible | Flag for manual review |
| Refer with Caution | refer_with_caution | Require senior review |
| Refer | refer | Require manual underwrite |
| Out of Scope | out_of_scope | Flag reason, manual UW |
| Error | error | Resolve errors, resubmit |

**Auto-Generated Conditions**:

DU messages automatically create conditions:
- Message Type "Condition" → PTD condition
- Message Type "Document" → Document request
- Message Type "Verification" → Verification task

#### Outbound Data (LOS to DU)

**Trigger**: Manual submission or automated resubmission

**Data Package**:
- MISMO 3.4 loan data
- Updated document status
- Cleared condition status
- Corrected data elements

### 1.2 Loan Product Advisor (LPA) Integration

#### Overview
Integration with Freddie Mac's Loan Product Advisor for automated underwriting.

#### Inbound Data (LPA to LOS)

**Event**: `aus.lpa.findings.received`

**Data Mapping**:

| LPA Field | LOS Field | Description |
|-----------|-----------|-------------|
| LoanProspectorKeyNumber | aus_case_id | LPA case identifier |
| AssessmentType | aus_recommendation | Risk assessment |
| FeedbackMessages | aus_findings | Finding messages |
| CreditRiskClassType | risk_classification | Risk class |
| AcceptPlusEligibility | accept_plus | Accept Plus status |
| DocumentationWaiver | doc_waivers | Eligible waivers |

**LPA Recommendation Mapping**:

| LPA Assessment | LOS Recommendation | Auto-Actions |
|----------------|-------------------|--------------|
| Accept | accept | Generate approval checklist |
| Caution | caution | Enhanced review required |
| Accept (Limited Review) | accept_limited | Apply limited review checklist |
| Ineligible | ineligible | Manual review required |
| Unable to Assess | unable | Data correction needed |

**Documentation Waivers**:

LPA waivers automatically adjust conditions:
- Income waiver → Reduce income documentation
- Asset waiver → Reduce asset documentation
- Employment waiver → Reduce VOE requirements

#### Collateral Assessment

**ACE (Automated Collateral Evaluation)**:

| ACE Result | LOS Action |
|------------|------------|
| ACE Eligible | Waive appraisal condition |
| ACE Eligible (with conditions) | Add ACE conditions |
| ACE Ineligible | Require full appraisal |

### 1.3 AUS Comparison Logic

**BR-AUS-001**: When both DU and LPA available:
- Display both recommendations
- Flag discrepancies
- Use most conservative for conditions
- Allow underwriter selection of primary

---

## 2. Document Management System Integration

### 2.1 Document Repository Connection

#### Document Retrieval

**Endpoint**: `GET /dms/documents/{loanId}`

**Use Cases**:
- Pull documents for underwriting review
- Access supporting documentation for conditions
- View historical documents

**Request**:
```json
{
  "loanId": "uuid",
  "documentTypes": ["paystub", "bank_statement", "tax_return"],
  "dateRange": {
    "from": "2024-01-01",
    "to": "2025-01-15"
  },
  "includeMetadata": true
}
```

**Response**:
```json
{
  "documents": [
    {
      "documentId": "uuid",
      "documentType": "paystub",
      "documentName": "Paystub_Jan2025.pdf",
      "uploadDate": "2025-01-10T14:30:00Z",
      "uploadedBy": "processor@company.com",
      "fileSize": 125000,
      "pageCount": 2,
      "status": "indexed",
      "extractedData": {
        "employerName": "ABC Corporation",
        "payPeriodEnd": "2025-01-15",
        "grossPay": 4250.00,
        "ytdGross": 4250.00
      },
      "ocrConfidence": 0.94,
      "downloadUrl": "https://dms.company.com/docs/uuid"
    }
  ]
}
```

### 2.2 Document Classification

**Inbound Event**: `document.classified`

**Payload**:
```json
{
  "eventType": "document.classified",
  "documentId": "uuid",
  "loanId": "uuid",
  "classification": {
    "documentType": "paystub",
    "confidence": 0.95,
    "alternativeTypes": [
      {"type": "earning_statement", "confidence": 0.85}
    ]
  },
  "extraction": {
    "employer": "ABC Corporation",
    "employee": "John Smith",
    "payPeriod": "2025-01-01 to 2025-01-15",
    "grossPay": 4250.00,
    "netPay": 3150.00,
    "ytdGross": 4250.00,
    "ytdNet": 3150.00
  },
  "timestamp": "2025-01-15T10:30:00Z"
}
```

**Auto-Actions on Classification**:
- Match to open conditions by document type
- Trigger condition review workflow
- Update condition status to "in_review"
- Notify assigned underwriter

### 2.3 Document-Condition Linking

**Workflow**:
1. Document uploaded to DMS
2. DMS classifies and extracts data
3. DMS publishes `document.classified` event
4. Underwriting module:
   - Finds matching open conditions
   - Creates `condition_documents` record
   - Updates condition to "in_review"
   - Adds to underwriter task queue

### 2.4 Document Request Workflow

**Outbound Event**: `document.requested`

**Payload**:
```json
{
  "eventType": "document.requested",
  "loanId": "uuid",
  "requestId": "uuid",
  "conditionId": "uuid",
  "requestedDocuments": [
    {
      "documentType": "paystub",
      "description": "Most recent paystub within 30 days of closing",
      "requirements": {
        "maxAge": 30,
        "mustShow": ["employer", "ytdEarnings", "payPeriod"]
      },
      "priority": "high",
      "dueDate": "2025-01-20"
    }
  ],
  "requestedFrom": "borrower",
  "borrowerEmail": "john@email.com",
  "timestamp": "2025-01-15T11:00:00Z"
}
```

---

## 3. Compliance Engine Integration

### 3.1 QM/ATR Check Integration

#### Pre-Decision Compliance Check

**Trigger**: Before underwriting decision is finalized

**Request**:
```json
{
  "loanId": "uuid",
  "checkTypes": ["qm", "atr", "hoepa", "state_compliance"],
  "loanData": {
    "loanAmount": 450000.00,
    "apr": 6.95,
    "interestRate": 6.875,
    "loanTerm": 360,
    "fees": {
      "originationFee": 4500.00,
      "discountPoints": 0,
      "thirdPartyFees": 3500.00
    },
    "dti": 42.5,
    "borrowerIncome": 8500.00,
    "propertyState": "CA"
  }
}
```

**Response**:
```json
{
  "complianceResults": {
    "qmStatus": {
      "status": "QM_SAFE_HARBOR",
      "details": {
        "feesAndPointsTest": "PASS",
        "maxTermTest": "PASS",
        "negativeAmortizationTest": "PASS",
        "interestOnlyTest": "PASS",
        "balloonTest": "PASS",
        "pointsAndFeesPercent": 2.18,
        "maxAllowedPercent": 3.00
      }
    },
    "atrStatus": {
      "status": "COMPLIANT",
      "factors": [
        {"factor": "income_verified", "status": "PASS"},
        {"factor": "employment_verified", "status": "PASS"},
        {"factor": "assets_verified", "status": "PASS"},
        {"factor": "debt_obligations_verified", "status": "PASS"},
        {"factor": "monthly_payment_calculated", "status": "PASS"},
        {"factor": "dti_calculated", "status": "PASS"},
        {"factor": "credit_history_considered", "status": "PASS"},
        {"factor": "property_value_verified", "status": "PASS"}
      ]
    },
    "hoepsStatus": {
      "status": "NOT_HOEPA",
      "aprThreshold": 8.50,
      "actualApr": 6.95,
      "pointsFeesThreshold": 13500.00,
      "actualPointsFees": 8000.00
    },
    "stateCompliance": {
      "state": "CA",
      "status": "COMPLIANT",
      "requirements": [
        {"requirement": "CA_MLO_License", "status": "VERIFIED"},
        {"requirement": "CA_Disclosure", "status": "REQUIRED"}
      ]
    },
    "overallStatus": "COMPLIANT",
    "warnings": [],
    "errors": []
  },
  "checkTimestamp": "2025-01-15T12:00:00Z"
}
```

### 3.2 HMDA Data Collection

**Integration Point**: Decision capture for HMDA reporting

**Data Captured**:
```json
{
  "loanId": "uuid",
  "actionTaken": "1",
  "actionDate": "2025-01-15",
  "loanPurpose": "1",
  "preapprovalStatus": "2",
  "loanType": "1",
  "loanAmount": 450000,
  "interestRate": 6.875,
  "rateLockDate": "2025-01-10",
  "hoepaStatus": "2",
  "qmStatus": "1",
  "denialReasons": null,
  "ethnicity": "from_application",
  "race": "from_application",
  "sex": "from_application",
  "propertyLocation": {
    "state": "CA",
    "county": "San Diego",
    "censusTract": "06073000100"
  }
}
```

### 3.3 Fair Lending Analysis

**Pre-Decision Check**:

**Request**:
```json
{
  "loanId": "uuid",
  "decisionType": "deny",
  "proposedReasons": ["credit_score", "dti_exceeded"],
  "loanCharacteristics": {
    "creditScore": 615,
    "dti": 52,
    "ltv": 85,
    "loanAmount": 350000
  },
  "borrowerDemographics": {
    "censusTract": "06073000100",
    "tractMinorityPercent": 45
  }
}
```

**Response**:
```json
{
  "fairLendingAnalysis": {
    "riskFlags": [],
    "peerComparison": {
      "similarLoansApproved": 12,
      "similarLoansDenied": 8,
      "approvalRate": 60,
      "portfolioApprovalRate": 72
    },
    "recommendations": [
      "Document all decision factors thoroughly",
      "Ensure consistent application of credit policy"
    ],
    "requiresReview": false
  }
}
```

### 3.4 Compliance Conditions Auto-Generation

When compliance check identifies requirements:

```json
{
  "autoGeneratedConditions": [
    {
      "type": "prior_to_docs",
      "category": "compliance",
      "code": "COMP-TRID-001",
      "name": "TRID Timing Compliance",
      "description": "Ensure 3-day waiting period after LE issuance",
      "blocking": true,
      "blocksMilestone": "docs"
    }
  ]
}
```

---

## 4. Pricing Engine Integration

### 4.1 Pricing Re-Validation

#### Trigger Points
- Decision approval
- Counter-offer creation
- Exception approval with pricing impact
- Lock extension

#### Request

```json
{
  "loanId": "uuid",
  "pricingScenario": "approval_validation",
  "loanData": {
    "loanAmount": 450000.00,
    "propertyType": "single_family",
    "occupancy": "primary",
    "loanPurpose": "purchase",
    "ltv": 80.00,
    "cltv": 80.00,
    "fico": 720,
    "dti": 42.5,
    "loanType": "conventional",
    "propertyState": "CA",
    "county": "San Diego",
    "waiveEscrows": false,
    "units": 1
  },
  "exceptions": [
    {
      "type": "dti",
      "variance": 3,
      "pricingImpact": true
    }
  ],
  "requestedLock": {
    "term": 30,
    "rate": 6.875,
    "lockDate": "2025-01-10",
    "expirationDate": "2025-02-09"
  }
}
```

#### Response

```json
{
  "pricingValidation": {
    "status": "VALID",
    "currentPrice": {
      "rate": 6.875,
      "price": 100.125,
      "apr": 6.95,
      "monthlyPayment": 2953.27
    },
    "adjustments": [
      {
        "type": "LLPA",
        "factor": "LTV 80%",
        "adjustment": -0.125
      },
      {
        "type": "LLPA",
        "factor": "FICO 720",
        "adjustment": -0.250
      },
      {
        "type": "LLPA",
        "factor": "DTI Exception",
        "adjustment": -0.250
      }
    ],
    "totalAdjustments": -0.625,
    "netPrice": 99.500,
    "lockStatus": "ACTIVE",
    "lockExpiration": "2025-02-09",
    "rateSheetDate": "2025-01-10"
  }
}
```

### 4.2 Exception Pricing Impact

**Integration**: When exception approved with pricing impact

```json
{
  "exceptionId": "uuid",
  "pricingAdjustment": {
    "type": "LLPA",
    "adjustment": -0.250,
    "reason": "DTI Exception 3% over guideline",
    "appliedToPrice": true,
    "newPrice": 99.500,
    "previousPrice": 99.750
  }
}
```

### 4.3 Rate Lock Monitoring

**Inbound Event**: `ratelock.expiring`

**Payload**:
```json
{
  "eventType": "ratelock.expiring",
  "loanId": "uuid",
  "lockDetails": {
    "lockDate": "2025-01-10",
    "expirationDate": "2025-02-09",
    "daysRemaining": 5,
    "rate": 6.875,
    "lockStatus": "ACTIVE"
  },
  "urgency": "high"
}
```

**Auto-Action**: Increase queue priority score for loan

---

## 5. AI/ML Platform Integration

### 5.1 Risk Assessment Model

#### Request

```json
{
  "modelName": "risk_assessment_v3",
  "modelVersion": "3.2.1",
  "loanId": "uuid",
  "features": {
    "creditFeatures": {
      "ficoScore": 720,
      "derogatoriesCount": 0,
      "accountsCount": 12,
      "utilizationRatio": 0.28,
      "ageOfOldestAccount": 96,
      "recentInquiries": 2
    },
    "incomeFeatures": {
      "monthlyIncome": 8500,
      "incomeType": "salary",
      "employmentTenure": 60,
      "incomeStability": 0.95
    },
    "assetFeatures": {
      "totalAssets": 150000,
      "liquidAssets": 75000,
      "reservesMonths": 12,
      "downPaymentSource": "savings"
    },
    "loanFeatures": {
      "loanAmount": 450000,
      "ltv": 80,
      "cltv": 80,
      "dti": 42.5,
      "loanPurpose": "purchase",
      "occupancy": "primary"
    },
    "propertyFeatures": {
      "propertyType": "single_family",
      "propertyState": "CA",
      "propertyValue": 562500,
      "propertyAge": 15
    }
  }
}
```

#### Response

```json
{
  "modelName": "risk_assessment_v3",
  "modelVersion": "3.2.1",
  "predictions": {
    "defaultProbability": 0.012,
    "expectedLoss": 0.0042,
    "riskScore": 680,
    "riskGrade": "B+",
    "riskRating": "moderate"
  },
  "featureImportance": [
    {"feature": "ficoScore", "importance": 0.28, "impact": "positive"},
    {"feature": "dti", "importance": 0.22, "impact": "negative"},
    {"feature": "reservesMonths", "importance": 0.15, "impact": "positive"},
    {"feature": "ltv", "importance": 0.12, "impact": "neutral"},
    {"feature": "employmentTenure", "importance": 0.10, "impact": "positive"}
  ],
  "confidence": 0.87,
  "explainability": {
    "positiveFactors": [
      "Credit score of 720 indicates strong credit management",
      "12 months reserves provide significant cushion",
      "5 year employment tenure indicates stability"
    ],
    "negativeFactors": [
      "DTI of 42.5% is elevated but within acceptable range"
    ],
    "recommendations": [
      "Document compensating factors for elevated DTI",
      "Verify reserves remain at closing"
    ]
  },
  "modelMetrics": {
    "auroc": 0.89,
    "gini": 0.78,
    "ks": 0.65,
    "validationDate": "2024-12-01"
  },
  "processingTime": 245
}
```

### 5.2 Fraud Detection Model

#### Request

```json
{
  "modelName": "fraud_detection_v2",
  "loanId": "uuid",
  "analysisType": "comprehensive",
  "dataPoints": {
    "applicationData": {
      "borrowerName": "John Smith",
      "ssn": "hash_xxxxx1234",
      "employer": "ABC Corporation",
      "statedIncome": 8500
    },
    "verificationData": {
      "creditReportName": "John A Smith",
      "employerVerified": "ABC Corporation Inc",
      "incomeVerified": 8450
    },
    "documentData": {
      "paystubEmployer": "ABC Corporation",
      "w2Employer": "ABC Corporation Inc",
      "taxReturnIncome": 102000
    },
    "propertyData": {
      "address": "123 Main St, San Diego, CA 92101",
      "listedPrice": 562500,
      "appraisedValue": 565000
    }
  }
}
```

#### Response

```json
{
  "modelName": "fraud_detection_v2",
  "fraudAssessment": {
    "overallRiskScore": 850,
    "riskLevel": "low",
    "fraudProbability": 0.02
  },
  "riskIndicators": [
    {
      "indicator": "identity_consistency",
      "score": 950,
      "status": "pass",
      "details": "SSN, name, and address are consistent across all sources"
    },
    {
      "indicator": "income_consistency",
      "score": 920,
      "status": "pass",
      "details": "Stated income matches verified income within 1%"
    },
    {
      "indicator": "employment_consistency",
      "score": 900,
      "status": "pass",
      "details": "Employer name variations are common abbreviations"
    },
    {
      "indicator": "property_valuation",
      "score": 880,
      "status": "pass",
      "details": "Appraisal within 1% of purchase price"
    }
  ],
  "alerts": [],
  "recommendations": [],
  "requiresManualReview": false,
  "processingTime": 312
}
```

### 5.3 Decision Recommendation Model

#### Request

```json
{
  "modelName": "decision_assist_v3",
  "loanId": "uuid",
  "analysisScope": "full",
  "inputData": {
    "ausResults": {
      "duRecommendation": "approve_eligible",
      "duRiskScore": 3,
      "lpaRecommendation": "accept",
      "findings": [...]
    },
    "riskAssessment": {
      "riskScore": 680,
      "fraudScore": 850
    },
    "loanProfile": {...},
    "borrowerProfile": {...},
    "propertyProfile": {...}
  },
  "includeConditionSuggestions": true,
  "includePeerComparison": true
}
```

#### Response

```json
{
  "recommendation": {
    "action": "conditional_approve",
    "confidence": 0.87,
    "confidenceLevel": "high"
  },
  "rationale": {
    "summary": "Loan recommended for conditional approval based on strong credit profile and DU Approve/Eligible recommendation",
    "positiveFactors": [
      "DU Approve/Eligible with Risk Class 3",
      "Credit score of 720 exceeds minimum",
      "12 months reserves exceeds requirement",
      "Stable employment history"
    ],
    "concernFactors": [
      "DTI of 42.5% is approaching upper limit",
      "Recent credit inquiries noted"
    ],
    "mitigatingFactors": [
      "Strong reserves offset DTI concern",
      "Inquiries are mortgage-related"
    ]
  },
  "suggestedConditions": [
    {
      "code": "PTD-INC-001",
      "name": "Final Paystub",
      "reason": "Standard income verification",
      "priority": "standard"
    },
    {
      "code": "PTD-RES-001",
      "name": "Verify Reserves at Closing",
      "reason": "Confirm compensating factor",
      "priority": "high"
    }
  ],
  "peerComparison": {
    "similarLoansCount": 1250,
    "approvalRate": 89,
    "averageRiskScore": 665,
    "percentileRank": 72
  },
  "alternativeRecommendations": [
    {
      "action": "approve",
      "confidence": 0.72,
      "condition": "If DTI reduced to 41% or below"
    }
  ],
  "processingTime": 1250
}
```

### 5.4 Model Feedback Loop

**Outbound Event**: `ai.feedback.submitted`

```json
{
  "eventType": "ai.feedback.submitted",
  "recommendationId": "uuid",
  "modelName": "decision_assist_v3",
  "modelVersion": "3.2.1",
  "feedback": {
    "humanDecision": "accepted",
    "humanDecisionBy": "uuid",
    "agreementWithModel": true,
    "feedbackScore": 4,
    "feedbackComments": "Recommendation aligned with analysis",
    "outcomeTracking": true
  },
  "timestamp": "2025-01-15T14:00:00Z"
}
```

### 5.5 Model Performance Monitoring

**Inbound Event**: `ai.model.performance.update`

```json
{
  "eventType": "ai.model.performance.update",
  "modelName": "decision_assist_v3",
  "performanceMetrics": {
    "period": "2025-01",
    "totalRecommendations": 5420,
    "acceptanceRate": 0.78,
    "overrideRate": 0.22,
    "accuracyRate": 0.89,
    "falsePositiveRate": 0.03,
    "falseNegativeRate": 0.08
  },
  "alertStatus": "normal",
  "timestamp": "2025-02-01T00:00:00Z"
}
```

---

## 6. Events Published

### 6.1 Queue Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `underwriting.queue.item.created` | New item in queue | Queue item details |
| `underwriting.queue.item.assigned` | Item assigned | Assignment details |
| `underwriting.queue.item.reassigned` | Item reassigned | Reassignment details |
| `underwriting.queue.item.completed` | Item completed | Completion details |
| `underwriting.queue.item.returned` | Item returned | Return details |
| `underwriting.queue.item.escalated` | Item escalated | Escalation details |
| `underwriting.queue.sla.breach` | SLA breached | Breach details |

### 6.2 Decision Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `underwriting.decision.created` | Decision recorded | Decision details |
| `underwriting.decision.approved` | Loan approved | Approval details |
| `underwriting.decision.conditional` | Conditional approval | Conditions summary |
| `underwriting.decision.denied` | Loan denied | Denial reasons |
| `underwriting.decision.suspended` | Loan suspended | Suspension details |
| `underwriting.decision.counter_offer` | Counter offer made | Counter terms |
| `underwriting.decision.second_review.requested` | Second review needed | Review request |
| `underwriting.decision.second_review.completed` | Second review done | Review result |

### 6.3 Condition Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `underwriting.condition.created` | Condition added | Condition details |
| `underwriting.condition.updated` | Condition modified | Change details |
| `underwriting.condition.document.received` | Doc for condition | Document info |
| `underwriting.condition.cleared` | Condition cleared | Clearing details |
| `underwriting.condition.waived` | Condition waived | Waiver details |
| `underwriting.condition.overdue` | Condition past due | Overdue details |

### 6.4 Exception Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `underwriting.exception.requested` | Exception requested | Request details |
| `underwriting.exception.approved` | Exception approved | Approval details |
| `underwriting.exception.denied` | Exception denied | Denial reason |
| `underwriting.exception.escalated` | Exception escalated | Escalation details |

### 6.5 AI Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `underwriting.ai.recommendation.ready` | AI result available | Recommendation |
| `underwriting.ai.recommendation.accepted` | Human accepted AI | Decision details |
| `underwriting.ai.recommendation.overridden` | Human overrode AI | Override reason |

---

## 7. Event Payloads

### 7.1 Decision Approved Event

```json
{
  "eventType": "underwriting.decision.approved",
  "eventId": "uuid",
  "timestamp": "2025-01-15T16:30:00Z",
  "payload": {
    "loanId": "uuid",
    "loanNumber": "2025-001234",
    "decisionId": "uuid",
    "decisionType": "conditional_approve",
    "approvalType": "conditional_approval",
    "approvedTerms": {
      "loanAmount": 450000.00,
      "interestRate": 6.875,
      "loanTerm": 360,
      "ltv": 80.000,
      "dti": 42.500
    },
    "conditions": {
      "priorToDocs": 5,
      "priorToFunding": 3,
      "postClosing": 0,
      "total": 8
    },
    "underwriter": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "decisionDate": "2025-01-15",
    "expirationDate": "2025-02-14",
    "ausRecommendation": "approve_eligible"
  },
  "metadata": {
    "source": "underwriting_module",
    "version": "1.0"
  }
}
```

### 7.2 Condition Cleared Event

```json
{
  "eventType": "underwriting.condition.cleared",
  "eventId": "uuid",
  "timestamp": "2025-01-17T14:00:00Z",
  "payload": {
    "loanId": "uuid",
    "loanNumber": "2025-001234",
    "conditionId": "uuid",
    "conditionCode": "PTD-INC-001",
    "conditionName": "Final Paystub",
    "conditionType": "prior_to_docs",
    "clearingMethod": "document_received",
    "clearedBy": {
      "id": "uuid",
      "name": "Jane Underwriter"
    },
    "clearedDate": "2025-01-17",
    "documentId": "uuid",
    "remainingConditions": {
      "priorToDocs": 4,
      "priorToFunding": 3,
      "total": 7
    }
  }
}
```

---

## 8. Integration Error Handling

### 8.1 AUS Integration Errors

| Error Code | Description | Retry | Fallback |
|------------|-------------|-------|----------|
| AUS_TIMEOUT | DU/LPA timeout | 3x | Manual submission |
| AUS_INVALID_DATA | Data validation error | No | Fix data, resubmit |
| AUS_UNAVAILABLE | System unavailable | 5x with backoff | Queue for later |
| AUS_RESPONSE_ERROR | Invalid response | 2x | Manual review |

### 8.2 DMS Integration Errors

| Error Code | Description | Retry | Fallback |
|------------|-------------|-------|----------|
| DMS_DOC_NOT_FOUND | Document not found | No | Alert user |
| DMS_ACCESS_DENIED | Permission denied | No | Request access |
| DMS_TIMEOUT | Service timeout | 3x | Partial results |

### 8.3 AI Platform Errors

| Error Code | Description | Retry | Fallback |
|------------|-------------|-------|----------|
| AI_TIMEOUT | Model timeout | 2x | Manual analysis |
| AI_MODEL_ERROR | Model failure | No | Manual analysis |
| AI_LOW_CONFIDENCE | Unreliable result | No | Flag for review |

---

## 9. Integration Monitoring

### 9.1 Health Checks

| Integration | Endpoint | Frequency | Timeout |
|-------------|----------|-----------|---------|
| DU | `/health/du` | 1 min | 5s |
| LPA | `/health/lpa` | 1 min | 5s |
| DMS | `/health/dms` | 30s | 3s |
| Compliance | `/health/compliance` | 30s | 3s |
| Pricing | `/health/pricing` | 30s | 3s |
| AI Platform | `/health/ai` | 1 min | 10s |

### 9.2 Metrics Tracked

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| `aus.latency` | AUS response time | > 30s |
| `aus.error_rate` | AUS error percentage | > 5% |
| `dms.latency` | DMS response time | > 5s |
| `ai.latency` | AI response time | > 60s |
| `ai.confidence_avg` | Avg confidence | < 0.6 |
| `event.publish_latency` | Event publish time | > 500ms |
| `event.consume_lag` | Event processing lag | > 60s |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
