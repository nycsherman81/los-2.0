# Module 14: AI/ML Platform - API Contract Specification

## Overview

This document defines the complete REST API contract for the AI/ML Platform module. The API provides endpoints for model management, document AI (classification and extraction), underwriting recommendations, fraud detection, chatbot conversations, knowledge base management, and RAG queries.

## Base URL

```
Production: https://api.los.example.com/v1/ai
Staging: https://api-staging.los.example.com/v1/ai
Development: https://api-dev.los.example.com/v1/ai
```

## API Versioning

All endpoints are versioned via URL path (e.g., `/v1/ai/`). Breaking changes will result in a new version (`/v2/ai/`).

## Common Headers

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes | Bearer token (JWT) |
| `X-Request-ID` | Yes | Unique request identifier (UUID) |
| `X-Correlation-ID` | No | Correlation ID for distributed tracing |
| `X-Client-Version` | No | Client application version |
| `Content-Type` | Yes | `application/json` |
| `Accept` | No | `application/json` (default) |

### Response Headers

| Header | Description |
|--------|-------------|
| `X-Request-ID` | Echo of request ID |
| `X-Correlation-ID` | Correlation ID for tracing |
| `X-RateLimit-Limit` | Rate limit ceiling |
| `X-RateLimit-Remaining` | Remaining requests |
| `X-RateLimit-Reset` | Rate limit reset timestamp |
| `X-Processing-Time-Ms` | Server processing time |

## Authentication

All endpoints require Bearer token authentication via OAuth 2.0 / JWT.

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...
```

## Common Response Formats

### Success Response

```json
{
  "success": true,
  "data": { },
  "meta": {
    "requestId": "uuid",
    "timestamp": "2024-01-15T10:30:00Z",
    "processingTimeMs": 125,
    "version": "1.0"
  }
}
```

### Paginated Response

```json
{
  "success": true,
  "data": [ ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "totalItems": 150,
    "totalPages": 8,
    "hasNextPage": true,
    "hasPreviousPage": false
  },
  "meta": {
    "requestId": "uuid",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request parameters",
    "details": [
      {
        "field": "confidence_threshold",
        "message": "Must be between 0 and 1"
      }
    ],
    "traceId": "abc123"
  },
  "meta": {
    "requestId": "uuid",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `VALIDATION_ERROR` | 400 | Invalid request parameters |
| `UNAUTHORIZED` | 401 | Invalid or missing authentication |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `CONFLICT` | 409 | Resource conflict |
| `RATE_LIMITED` | 429 | Rate limit exceeded |
| `MODEL_NOT_AVAILABLE` | 503 | Model endpoint unavailable |
| `PREDICTION_TIMEOUT` | 504 | Prediction timed out |
| `INTERNAL_ERROR` | 500 | Internal server error |

---

## 1. Model Management API

### 1.1 List Models

Retrieve a list of registered ML models.

```http
GET /v1/ai/models
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `page` | integer | No | Page number (default: 1) |
| `pageSize` | integer | No | Items per page (default: 20, max: 100) |
| `status` | string | No | Filter by status (draft, approved, deprecated) |
| `category` | string | No | Filter by model category |
| `type` | string | No | Filter by model type |
| `useCase` | string | No | Filter by use case |
| `riskTier` | string | No | Filter by risk tier |
| `search` | string | No | Search by name or description |

**Response:**

```json
{
  "success": true,
  "data": [
    {
      "modelId": "550e8400-e29b-41d4-a716-446655440000",
      "modelName": "Document Classifier v3",
      "modelSlug": "document-classifier-v3",
      "modelType": "classification",
      "modelCategory": "document_classification",
      "description": "Classifies mortgage documents into 50+ categories",
      "framework": "pytorch",
      "useCase": "document_intake",
      "status": "approved",
      "riskTier": "medium",
      "requiresHumanReview": false,
      "confidenceThreshold": 0.85,
      "latestVersion": {
        "versionId": "660e8400-e29b-41d4-a716-446655440001",
        "versionNumber": "3.2.1",
        "accuracy": 0.9650,
        "f1Score": 0.9580,
        "status": "deployed"
      },
      "activeDeployments": 2,
      "createdAt": "2024-01-10T08:00:00Z",
      "updatedAt": "2024-01-15T10:30:00Z"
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

### 1.2 Get Model Details

Retrieve detailed information about a specific model.

```http
GET /v1/ai/models/{modelId}
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `modelId` | UUID | Yes | Model identifier |

**Response:**

```json
{
  "success": true,
  "data": {
    "modelId": "550e8400-e29b-41d4-a716-446655440000",
    "modelName": "Document Classifier v3",
    "modelSlug": "document-classifier-v3",
    "modelType": "classification",
    "modelCategory": "document_classification",
    "description": "Classifies mortgage documents into 50+ categories with high accuracy",
    "framework": "pytorch",
    "algorithm": "transformer_encoder",
    "hyperparameters": {
      "learningRate": 0.0001,
      "batchSize": 32,
      "epochs": 50,
      "hiddenDim": 768,
      "numLayers": 6
    },
    "inputSchema": {
      "type": "object",
      "properties": {
        "documentContent": {
          "type": "string",
          "description": "OCR text content of document"
        },
        "documentMetadata": {
          "type": "object",
          "properties": {
            "pageCount": { "type": "integer" },
            "fileType": { "type": "string" }
          }
        }
      },
      "required": ["documentContent"]
    },
    "outputSchema": {
      "type": "object",
      "properties": {
        "predictedClass": { "type": "string" },
        "confidence": { "type": "number" },
        "allProbabilities": {
          "type": "object",
          "additionalProperties": { "type": "number" }
        }
      }
    },
    "useCase": "document_intake",
    "businessOwner": "Document Processing Team",
    "technicalOwner": "ML Engineering",
    "retrainingSchedule": "monthly",
    "lastRetrainedAt": "2024-01-01T00:00:00Z",
    "performanceThresholds": {
      "minAccuracy": 0.9500,
      "minPrecision": 0.9400,
      "minRecall": 0.9400,
      "minF1": 0.9400,
      "maxLatencyMs": 500
    },
    "confidenceThreshold": 0.85,
    "riskTier": "medium",
    "requiresHumanReview": false,
    "explainabilityRequired": true,
    "biasMonitoringEnabled": true,
    "complianceTags": ["fair_lending", "ecoa"],
    "status": "approved",
    "approvedBy": "770e8400-e29b-41d4-a716-446655440002",
    "approvedAt": "2024-01-08T14:00:00Z",
    "versions": [
      {
        "versionId": "660e8400-e29b-41d4-a716-446655440001",
        "versionNumber": "3.2.1",
        "semanticVersion": "3.2.1",
        "isLatest": true,
        "accuracy": 0.9650,
        "f1Score": 0.9580,
        "status": "deployed",
        "createdAt": "2024-01-05T10:00:00Z"
      },
      {
        "versionId": "660e8400-e29b-41d4-a716-446655440000",
        "versionNumber": "3.2.0",
        "semanticVersion": "3.2.0",
        "isLatest": false,
        "accuracy": 0.9620,
        "f1Score": 0.9550,
        "status": "deprecated",
        "createdAt": "2023-12-01T10:00:00Z"
      }
    ],
    "activeDeployments": [
      {
        "deploymentId": "880e8400-e29b-41d4-a716-446655440003",
        "environment": "production",
        "status": "active",
        "healthStatus": "healthy",
        "endpointUrl": "https://ml.los.example.com/models/doc-classifier/v3"
      }
    ],
    "createdAt": "2024-01-10T08:00:00Z",
    "createdBy": "990e8400-e29b-41d4-a716-446655440004",
    "updatedAt": "2024-01-15T10:30:00Z"
  }
}
```

### 1.3 Create Model

Register a new ML model.

```http
POST /v1/ai/models
```

**Request Body:**

```json
{
  "modelName": "Income Verification Model",
  "modelSlug": "income-verification-v1",
  "modelType": "classification",
  "modelCategory": "income_verification",
  "description": "Verifies income documentation and detects discrepancies",
  "framework": "xgboost",
  "algorithm": "gradient_boosted_trees",
  "hyperparameters": {
    "maxDepth": 8,
    "learningRate": 0.1,
    "numEstimators": 500
  },
  "inputSchema": {
    "type": "object",
    "properties": {
      "documentedIncome": { "type": "number" },
      "employmentType": { "type": "string" },
      "taxReturnData": { "type": "object" }
    },
    "required": ["documentedIncome", "employmentType"]
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "verified": { "type": "boolean" },
      "confidence": { "type": "number" },
      "flags": { "type": "array" }
    }
  },
  "useCase": "income_verification",
  "businessOwner": "Underwriting Team",
  "technicalOwner": "ML Engineering",
  "performanceThresholds": {
    "minAccuracy": 0.9200,
    "minF1": 0.9000,
    "maxLatencyMs": 200
  },
  "confidenceThreshold": 0.80,
  "riskTier": "high",
  "requiresHumanReview": true,
  "explainabilityRequired": true,
  "biasMonitoringEnabled": true
}
```

**Response (201 Created):**

```json
{
  "success": true,
  "data": {
    "modelId": "aa0e8400-e29b-41d4-a716-446655440005",
    "modelName": "Income Verification Model",
    "modelSlug": "income-verification-v1",
    "status": "draft",
    "createdAt": "2024-01-15T11:00:00Z"
  }
}
```

### 1.4 Update Model

Update model configuration.

```http
PUT /v1/ai/models/{modelId}
```

**Request Body:**

```json
{
  "description": "Updated description",
  "confidenceThreshold": 0.85,
  "performanceThresholds": {
    "minAccuracy": 0.9300
  },
  "requiresHumanReview": false
}
```

### 1.5 Submit Model for Approval

Submit a model for approval workflow.

```http
POST /v1/ai/models/{modelId}/submit-for-approval
```

**Request Body:**

```json
{
  "notes": "Model ready for production review",
  "testEvidence": {
    "testReportUrl": "s3://reports/model-test-report.pdf",
    "validationMetrics": {
      "accuracy": 0.9650,
      "f1Score": 0.9580
    }
  }
}
```

### 1.6 Approve/Reject Model

Approve or reject a model (requires approver role).

```http
POST /v1/ai/models/{modelId}/approve
```

```json
{
  "decision": "approved",
  "notes": "Model meets all requirements for production deployment"
}
```

---

## 2. Model Versions API

### 2.1 List Model Versions

```http
GET /v1/ai/models/{modelId}/versions
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `status` | string | Filter by version status |
| `approvedForProduction` | boolean | Filter production-approved versions |

**Response:**

```json
{
  "success": true,
  "data": [
    {
      "versionId": "bb0e8400-e29b-41d4-a716-446655440006",
      "versionNumber": "2.1.0",
      "semanticVersion": "2.1.0",
      "isLatest": true,
      "artifactUri": "s3://ml-models/income-verification/v2.1.0/model.pkl",
      "validationMetrics": {
        "accuracy": 0.9680,
        "precision": 0.9650,
        "recall": 0.9620,
        "f1Score": 0.9635,
        "aucRoc": 0.9890
      },
      "testMetrics": {
        "accuracy": 0.9550,
        "f1Score": 0.9500
      },
      "performanceBenchmarks": {
        "avgInferenceTimeMs": 45.2,
        "p95InferenceTimeMs": 78.5,
        "p99InferenceTimeMs": 125.3
      },
      "biasReport": {
        "biasDetected": false,
        "demographicParityRatio": 0.98,
        "equalizedOddsRatio": 0.97
      },
      "status": "deployed",
      "approvedForProduction": true,
      "approvedAt": "2024-01-10T09:00:00Z",
      "createdAt": "2024-01-08T14:00:00Z"
    }
  ]
}
```

### 2.2 Create Model Version

Upload a new model version.

```http
POST /v1/ai/models/{modelId}/versions
```

**Request Body:**

```json
{
  "versionNumber": "2.2.0",
  "artifactUri": "s3://ml-models/income-verification/v2.2.0/model.pkl",
  "artifactHash": "sha256:a1b2c3d4e5f6...",
  "modelFormat": "pickle",
  "trainingParameters": {
    "epochs": 100,
    "learningRate": 0.01,
    "batchSize": 64
  },
  "trainingDatasetUri": "s3://ml-datasets/income-verification/train_v5.parquet",
  "trainingDatasetSize": 250000,
  "validationDatasetUri": "s3://ml-datasets/income-verification/val_v5.parquet",
  "validationDatasetSize": 50000,
  "validationMetrics": {
    "accuracy": 0.9720,
    "precision": 0.9680,
    "recall": 0.9650,
    "f1Score": 0.9665,
    "aucRoc": 0.9910
  },
  "releaseNotes": "Improved accuracy on self-employment income verification"
}
```

### 2.3 Get Version Details

```http
GET /v1/ai/models/{modelId}/versions/{versionId}
```

### 2.4 Submit Version for Review

```http
POST /v1/ai/models/{modelId}/versions/{versionId}/submit-for-review
```

### 2.5 Approve Version

```http
POST /v1/ai/models/{modelId}/versions/{versionId}/approve
```

---

## 3. Model Deployments API

### 3.1 List Deployments

```http
GET /v1/ai/deployments
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `modelId` | UUID | Filter by model |
| `environment` | string | Filter by environment |
| `status` | string | Filter by status |

### 3.2 Create Deployment

```http
POST /v1/ai/deployments
```

**Request Body:**

```json
{
  "versionId": "bb0e8400-e29b-41d4-a716-446655440006",
  "deploymentName": "income-verification-prod",
  "environment": "production",
  "deploymentType": "real_time",
  "instanceType": "ml.m5.xlarge",
  "instanceCount": 2,
  "minInstances": 2,
  "maxInstances": 10,
  "autoScalingEnabled": true,
  "autoScalingConfig": {
    "targetCpuUtilization": 70,
    "scaleInCooldown": 300,
    "scaleOutCooldown": 60
  },
  "timeoutMs": 30000,
  "maxConcurrentRequests": 100,
  "monitoringEnabled": true,
  "driftMonitoringEnabled": true,
  "driftThreshold": 0.10
}
```

**Response (201 Created):**

```json
{
  "success": true,
  "data": {
    "deploymentId": "cc0e8400-e29b-41d4-a716-446655440007",
    "status": "deploying",
    "endpointUrl": null,
    "estimatedCompletionTime": "2024-01-15T12:00:00Z"
  }
}
```

### 3.3 Get Deployment Status

```http
GET /v1/ai/deployments/{deploymentId}
```

### 3.4 Update Deployment

```http
PUT /v1/ai/deployments/{deploymentId}
```

### 3.5 Stop Deployment

```http
POST /v1/ai/deployments/{deploymentId}/stop
```

### 3.6 Rollback Deployment

```http
POST /v1/ai/deployments/{deploymentId}/rollback
```

**Request Body:**

```json
{
  "targetVersionId": "bb0e8400-e29b-41d4-a716-446655440005",
  "reason": "Performance degradation detected"
}
```

---

## 4. Document Classification API

### 4.1 Classify Document

Classify a document using Document AI.

```http
POST /v1/ai/document/classify
```

**Request Body:**

```json
{
  "documentId": "dd0e8400-e29b-41d4-a716-446655440008",
  "applicationId": "ee0e8400-e29b-41d4-a716-446655440009",
  "storageLocation": "s3://documents/applications/ee0e8400/doc1.pdf",
  "fileName": "W2_2023.pdf",
  "fileType": "application/pdf",
  "options": {
    "confidenceThreshold": 0.85,
    "returnTopK": 3,
    "includePageClassifications": true,
    "performOcr": true,
    "ocrEngine": "textract"
  }
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "classificationId": "ff0e8400-e29b-41d4-a716-446655440010",
    "documentId": "dd0e8400-e29b-41d4-a716-446655440008",
    "primaryClassification": "W2_WAGE_TAX_STATEMENT",
    "primaryConfidence": 0.9750,
    "secondaryClassification": "TAX_FORM",
    "secondaryConfidence": 0.0180,
    "documentCategory": "income",
    "documentSubcategory": "tax_documents",
    "documentType": "w2",
    "allClassifications": [
      {
        "classification": "W2_WAGE_TAX_STATEMENT",
        "confidence": 0.9750
      },
      {
        "classification": "TAX_FORM",
        "confidence": 0.0180
      },
      {
        "classification": "1099_MISC",
        "confidence": 0.0070
      }
    ],
    "meetsConfidenceThreshold": true,
    "qualityScore": 0.92,
    "pageCount": 2,
    "pageClassifications": [
      {
        "pageNumber": 1,
        "classification": "W2_WAGE_TAX_STATEMENT",
        "confidence": 0.9820
      },
      {
        "pageNumber": 2,
        "classification": "W2_WAGE_TAX_STATEMENT",
        "confidence": 0.9680
      }
    ],
    "mixedDocument": false,
    "ocrPerformed": true,
    "ocrConfidence": 0.9850,
    "requiresHumanReview": false,
    "finalClassification": "W2_WAGE_TAX_STATEMENT",
    "finalClassificationSource": "model",
    "processingTimeMs": 1250,
    "modelInfo": {
      "modelId": "550e8400-e29b-41d4-a716-446655440000",
      "versionId": "660e8400-e29b-41d4-a716-446655440001",
      "versionNumber": "3.2.1"
    }
  },
  "meta": {
    "requestId": "uuid",
    "processingTimeMs": 1250
  }
}
```

### 4.2 Classify Documents (Batch)

Classify multiple documents in a batch.

```http
POST /v1/ai/document/classify/batch
```

**Request Body:**

```json
{
  "applicationId": "ee0e8400-e29b-41d4-a716-446655440009",
  "documents": [
    {
      "documentId": "dd0e8400-e29b-41d4-a716-446655440008",
      "storageLocation": "s3://documents/doc1.pdf",
      "fileName": "W2_2023.pdf"
    },
    {
      "documentId": "dd0e8400-e29b-41d4-a716-446655440011",
      "storageLocation": "s3://documents/doc2.pdf",
      "fileName": "Paystub_Jan.pdf"
    }
  ],
  "options": {
    "confidenceThreshold": 0.85,
    "performOcr": true
  },
  "async": true,
  "webhookUrl": "https://los.example.com/webhooks/classification"
}
```

**Response (202 Accepted for async):**

```json
{
  "success": true,
  "data": {
    "batchId": "gg0e8400-e29b-41d4-a716-446655440012",
    "status": "processing",
    "totalDocuments": 2,
    "estimatedCompletionTime": "2024-01-15T12:05:00Z",
    "statusUrl": "/v1/ai/document/classify/batch/gg0e8400-e29b-41d4-a716-446655440012"
  }
}
```

### 4.3 Get Classification Result

```http
GET /v1/ai/document/classifications/{classificationId}
```

### 4.4 Submit Classification Feedback

```http
POST /v1/ai/document/classifications/{classificationId}/feedback
```

**Request Body:**

```json
{
  "correctClassification": "W2_WAGE_TAX_STATEMENT",
  "feedbackType": "confirmation",
  "feedbackSource": "processor",
  "notes": "Classification confirmed during document review"
}
```

---

## 5. Document Extraction API

### 5.1 Extract Document Data

Extract structured data from a classified document.

```http
POST /v1/ai/document/extract
```

**Request Body:**

```json
{
  "documentId": "dd0e8400-e29b-41d4-a716-446655440008",
  "classificationId": "ff0e8400-e29b-41d4-a716-446655440010",
  "applicationId": "ee0e8400-e29b-41d4-a716-446655440009",
  "documentType": "W2_WAGE_TAX_STATEMENT",
  "extractionTemplateId": "hh0e8400-e29b-41d4-a716-446655440013",
  "options": {
    "confidenceThreshold": 0.80,
    "performOcr": true,
    "validateFields": true,
    "normalizeValues": true,
    "includeFieldLocations": true
  }
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "extractionId": "ii0e8400-e29b-41d4-a716-446655440014",
    "documentId": "dd0e8400-e29b-41d4-a716-446655440008",
    "documentType": "W2_WAGE_TAX_STATEMENT",
    "extractionSummary": {
      "totalFieldsExpected": 25,
      "totalFieldsExtracted": 24,
      "totalFieldsConfident": 22,
      "totalFieldsLowConfidence": 2,
      "totalFieldsMissing": 1,
      "extractionCompleteness": 0.96,
      "overallConfidence": 0.9420
    },
    "extractedData": {
      "employerName": "ACME Corporation",
      "employerEin": "12-3456789",
      "employerAddress": "123 Main St, Anytown, CA 90210",
      "employeeName": "John Smith",
      "employeeSsn": "***-**-1234",
      "wagesTipsCompensation": 85000.00,
      "federalIncomeTaxWithheld": 12750.00,
      "socialSecurityWages": 85000.00,
      "socialSecurityTaxWithheld": 5270.00,
      "medicareWagesAndTips": 85000.00,
      "medicareTaxWithheld": 1232.50,
      "taxYear": 2023,
      "box12Codes": [
        { "code": "D", "amount": 8500.00 },
        { "code": "DD", "amount": 6000.00 }
      ]
    },
    "normalizedData": {
      "annualIncome": 85000.00,
      "currency": "USD",
      "taxYear": 2023
    },
    "fields": [
      {
        "fieldId": "jj0e8400-e29b-41d4-a716-446655440015",
        "fieldName": "Wages, Tips, Other Compensation",
        "fieldKey": "wagesTipsCompensation",
        "fieldType": "currency",
        "extractedValue": "85000.00",
        "normalizedValue": 85000.00,
        "confidenceScore": 0.9850,
        "meetsThreshold": true,
        "pageNumber": 1,
        "boundingBox": {
          "x": 320,
          "y": 180,
          "width": 100,
          "height": 20
        },
        "validationStatus": "passed",
        "requiresReview": false
      },
      {
        "fieldId": "jj0e8400-e29b-41d4-a716-446655440016",
        "fieldName": "State Wages",
        "fieldKey": "stateWages",
        "fieldType": "currency",
        "extractedValue": null,
        "confidenceScore": 0,
        "meetsThreshold": false,
        "validationStatus": "missing",
        "requiresReview": true,
        "reviewReason": "Field not found in document"
      }
    ],
    "validationResults": {
      "validationPassed": true,
      "errors": [],
      "warnings": [
        {
          "field": "stateWages",
          "message": "State wages not found - may be a single-state W2"
        }
      ],
      "crossFieldValidations": [
        {
          "rule": "medicare_wages_gte_ss_wages",
          "passed": true,
          "message": "Medicare wages >= Social Security wages"
        }
      ]
    },
    "requiresHumanReview": false,
    "processingTimeMs": 2150,
    "modelInfo": {
      "modelId": "kk0e8400-e29b-41d4-a716-446655440017",
      "versionId": "ll0e8400-e29b-41d4-a716-446655440018",
      "versionNumber": "2.5.0"
    }
  }
}
```

### 5.2 Extract Documents (Batch)

```http
POST /v1/ai/document/extract/batch
```

### 5.3 Get Extraction Result

```http
GET /v1/ai/document/extractions/{extractionId}
```

### 5.4 Get Extraction Fields

```http
GET /v1/ai/document/extractions/{extractionId}/fields
```

### 5.5 Update Extraction Field (Human Correction)

```http
PUT /v1/ai/document/extractions/{extractionId}/fields/{fieldId}
```

**Request Body:**

```json
{
  "humanValue": "86000.00",
  "correctionType": "value_correction",
  "correctionNotes": "OCR misread 5 as 6"
}
```

### 5.6 Submit Extraction for Review

```http
POST /v1/ai/document/extractions/{extractionId}/submit-for-review
```

### 5.7 Complete Extraction Review

```http
POST /v1/ai/document/extractions/{extractionId}/complete-review
```

**Request Body:**

```json
{
  "approved": true,
  "reviewNotes": "All fields verified and corrected as needed",
  "sendToLos": true
}
```

---

## 6. Underwriting Recommendation API

### 6.1 Get Underwriting Recommendation

Get AI-powered underwriting recommendation for a loan application.

```http
POST /v1/ai/underwriting/recommend
```

**Request Body:**

```json
{
  "applicationId": "ee0e8400-e29b-41d4-a716-446655440009",
  "loanId": "mm0e8400-e29b-41d4-a716-446655440019",
  "requestType": "initial",
  "loanDetails": {
    "loanProduct": "CONV_30_FIXED",
    "loanPurpose": "purchase",
    "loanAmount": 450000,
    "propertyType": "single_family",
    "occupancyType": "primary_residence",
    "propertyValue": 500000
  },
  "borrowerData": {
    "primaryBorrower": {
      "borrowerId": "nn0e8400-e29b-41d4-a716-446655440020",
      "creditScore": 745,
      "monthlyIncome": 12500,
      "monthlyDebt": 2800,
      "employmentType": "w2_employee",
      "employmentLengthMonths": 36
    }
  },
  "options": {
    "includeExplanation": true,
    "includeAlternatives": true,
    "includeCompensatingFactors": true,
    "confidenceThreshold": 0.75
  }
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "recommendationId": "oo0e8400-e29b-41d4-a716-446655440021",
    "applicationId": "ee0e8400-e29b-41d4-a716-446655440009",
    "recommendation": "approve_with_conditions",
    "recommendationCode": "AWC",
    "confidenceScore": 0.8850,
    "riskScore": 0.2150,
    "riskTier": "low",
    "detailedScores": {
      "creditRiskScore": 0.1800,
      "incomeRiskScore": 0.2200,
      "collateralRiskScore": 0.1500,
      "fraudRiskScore": 0.0500,
      "complianceRiskScore": 0.0800
    },
    "dtiAnalysis": {
      "frontEndDti": 28.80,
      "backEndDti": 41.60,
      "dtiStatus": "within_guidelines"
    },
    "ltvAnalysis": {
      "ltv": 90.00,
      "cltv": 90.00,
      "ltvStatus": "within_guidelines"
    },
    "creditAnalysis": {
      "primaryCreditScore": 745,
      "creditScoreModel": "fico_score_8",
      "creditTier": "excellent",
      "derogatoriesFound": 0,
      "creditUtilization": 0.28
    },
    "recommendedConditions": [
      {
        "conditionId": "C001",
        "conditionType": "prior_to_docs",
        "description": "Verify employment within 10 days of closing",
        "priority": "standard",
        "automated": true
      },
      {
        "conditionId": "C002",
        "conditionType": "prior_to_funding",
        "description": "Final title insurance policy",
        "priority": "standard",
        "automated": false
      }
    ],
    "compensatingFactors": [
      {
        "factor": "Strong credit history",
        "description": "Credit score of 745 with no derogatory marks",
        "impact": "positive",
        "weight": 0.25
      },
      {
        "factor": "Stable employment",
        "description": "3+ years with current employer",
        "impact": "positive",
        "weight": 0.20
      }
    ],
    "riskFactors": [
      {
        "factor": "DTI near limit",
        "description": "Back-end DTI at 41.6%, near 43% limit",
        "impact": "negative",
        "weight": 0.15,
        "mitigated": true,
        "mitigatedBy": "Strong credit history"
      }
    ],
    "pricingRecommendation": {
      "suggestedRateAdjustment": 0,
      "llpaAdjustments": [
        {
          "adjustment": "LTV 90",
          "amount": 0.25
        }
      ],
      "pricingTier": "standard"
    },
    "explanationSummary": "Application recommended for approval with standard conditions. Borrower demonstrates strong credit profile with 745 FICO score and stable employment history. DTI ratios are within guidelines. Primary risk factor is DTI near limit, which is mitigated by excellent credit history and significant cash reserves.",
    "detailedExplanation": {
      "factors": [
        {
          "factor": "Credit Score",
          "value": 745,
          "contribution": 0.25,
          "direction": "positive",
          "explanation": "Credit score is in excellent range, significantly reducing credit risk"
        },
        {
          "factor": "DTI Ratio",
          "value": 41.6,
          "contribution": -0.10,
          "direction": "negative",
          "explanation": "DTI is acceptable but approaching maximum threshold"
        }
      ]
    },
    "alternativeScenarios": [
      {
        "scenario": "With $20,000 debt payoff",
        "newDti": 38.40,
        "newRecommendation": "approve",
        "confidenceChange": 0.05
      }
    ],
    "guidelineReferences": [
      {
        "guidelineSource": "FNMA",
        "section": "B3-6-02",
        "description": "Debt-to-Income Ratios",
        "requirement": "Maximum DTI 45% with compensating factors"
      }
    ],
    "requiresHumanReview": false,
    "meetsConfidenceThreshold": true,
    "processingTimeMs": 850,
    "modelInfo": {
      "modelId": "pp0e8400-e29b-41d4-a716-446655440022",
      "versionId": "qq0e8400-e29b-41d4-a716-446655440023",
      "versionNumber": "4.1.0"
    }
  }
}
```

### 6.2 Get Recommendation Details

```http
GET /v1/ai/underwriting/recommendations/{recommendationId}
```

### 6.3 Get Recommendation Factors

```http
GET /v1/ai/underwriting/recommendations/{recommendationId}/factors
```

### 6.4 Submit Underwriter Decision

Record the underwriter's decision on a recommendation.

```http
POST /v1/ai/underwriting/recommendations/{recommendationId}/decision
```

**Request Body:**

```json
{
  "decision": "approve_with_conditions",
  "decisionCode": "AWC",
  "override": false,
  "conditions": [
    {
      "conditionId": "C001",
      "conditionType": "prior_to_docs",
      "description": "Verify employment within 10 days of closing"
    }
  ],
  "notes": "Concur with AI recommendation. Strong compensating factors offset DTI concerns."
}
```

### 6.5 Submit Recommendation Feedback

```http
POST /v1/ai/underwriting/recommendations/{recommendationId}/feedback
```

**Request Body:**

```json
{
  "feedbackType": "outcome_based",
  "loanFunded": true,
  "loanPerformanceStatus": "current",
  "notes": "Loan closed and performing well"
}
```

---

## 7. Fraud Detection API

### 7.1 Run Fraud Check

Execute fraud detection on an application or entity.

```http
POST /v1/ai/fraud/check
```

**Request Body:**

```json
{
  "entityType": "application",
  "entityId": "ee0e8400-e29b-41d4-a716-446655440009",
  "applicationId": "ee0e8400-e29b-41d4-a716-446655440009",
  "checkTypes": ["identity", "income", "employment", "document", "velocity"],
  "borrowerData": {
    "borrowerId": "nn0e8400-e29b-41d4-a716-446655440020",
    "ssn": "***-**-1234",
    "dateOfBirth": "1985-06-15",
    "name": "John Smith",
    "addresses": [
      {
        "street": "123 Main St",
        "city": "Anytown",
        "state": "CA",
        "zip": "90210",
        "type": "current"
      }
    ],
    "phone": "555-123-4567",
    "email": "john.smith@email.com"
  },
  "incomeData": {
    "statedIncome": 150000,
    "employerName": "ACME Corporation",
    "employmentStartDate": "2021-01-15"
  },
  "options": {
    "includeEvidence": true,
    "riskThreshold": 0.70,
    "checkExternalSources": true
  }
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "checkId": "rr0e8400-e29b-41d4-a716-446655440024",
    "entityType": "application",
    "entityId": "ee0e8400-e29b-41d4-a716-446655440009",
    "overallRiskScore": 0.2500,
    "riskLevel": "low",
    "signalCount": 2,
    "criticalSignals": 0,
    "highSignals": 0,
    "mediumSignals": 1,
    "lowSignals": 1,
    "signals": [
      {
        "signalId": "ss0e8400-e29b-41d4-a716-446655440025",
        "signalType": "INCOME_VARIANCE",
        "signalCode": "INC_VAR_001",
        "signalCategory": "income",
        "description": "Stated income 15% higher than industry average for position",
        "riskScore": 0.4500,
        "confidenceScore": 0.8200,
        "severity": "medium",
        "evidence": {
          "statedIncome": 150000,
          "industryAverage": 130000,
          "variance": 0.1538,
          "dataSource": "BLS_occupational_data"
        },
        "status": "active"
      },
      {
        "signalId": "ss0e8400-e29b-41d4-a716-446655440026",
        "signalType": "ADDRESS_RECENT_CHANGE",
        "signalCode": "ADDR_CHG_001",
        "signalCategory": "identity",
        "description": "Address changed within last 6 months",
        "riskScore": 0.2000,
        "confidenceScore": 0.9500,
        "severity": "low",
        "evidence": {
          "addressChangeDate": "2024-07-01",
          "previousAddress": "456 Oak Ave, Othertown, CA 91234",
          "daysSinceChange": 198
        },
        "status": "active"
      }
    ],
    "categoryScores": {
      "identity": 0.1500,
      "income": 0.4000,
      "employment": 0.1000,
      "document": 0.0500,
      "velocity": 0.0800
    },
    "externalChecks": {
      "identityVerification": {
        "provider": "lexisnexis",
        "status": "verified",
        "score": 95
      },
      "watchlistCheck": {
        "provider": "ofac",
        "status": "clear",
        "matchFound": false
      }
    },
    "recommendation": {
      "action": "proceed_with_monitoring",
      "notes": "Low overall risk. Medium income variance signal warrants verification during underwriting."
    },
    "requiresEscalation": false,
    "processingTimeMs": 1850,
    "modelInfo": {
      "modelId": "tt0e8400-e29b-41d4-a716-446655440027",
      "versionId": "uu0e8400-e29b-41d4-a716-446655440028",
      "versionNumber": "3.0.2"
    }
  }
}
```

### 7.2 Get Fraud Signals

```http
GET /v1/ai/fraud/signals
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `applicationId` | UUID | Filter by application |
| `borrowerId` | UUID | Filter by borrower |
| `severity` | string | Filter by severity |
| `category` | string | Filter by signal category |
| `status` | string | Filter by status |

### 7.3 Get Signal Details

```http
GET /v1/ai/fraud/signals/{signalId}
```

### 7.4 Update Signal Disposition

```http
PUT /v1/ai/fraud/signals/{signalId}/disposition
```

**Request Body:**

```json
{
  "disposition": "cleared",
  "dispositionReason": "Income verified through VOE and documentation",
  "notes": "Employer confirmed salary matches stated income"
}
```

### 7.5 Create Fraud Case

```http
POST /v1/ai/fraud/cases
```

**Request Body:**

```json
{
  "caseType": "income_fraud",
  "caseCategory": "misrepresentation",
  "caseTitle": "Suspected income inflation - Application EE0E8400",
  "primaryEntityType": "application",
  "primaryEntityId": "ee0e8400-e29b-41d4-a716-446655440009",
  "signalIds": [
    "ss0e8400-e29b-41d4-a716-446655440025"
  ],
  "priority": "high",
  "notes": "Multiple income verification signals require investigation"
}
```

### 7.6 Get Fraud Cases

```http
GET /v1/ai/fraud/cases
```

### 7.7 Get Case Details

```http
GET /v1/ai/fraud/cases/{caseId}
```

### 7.8 Update Fraud Case

```http
PUT /v1/ai/fraud/cases/{caseId}
```

### 7.9 Add Case Action

```http
POST /v1/ai/fraud/cases/{caseId}/actions
```

**Request Body:**

```json
{
  "actionType": "investigation_started",
  "actionDescription": "Beginning detailed income verification investigation",
  "actionDetails": {
    "investigator": "Jane Doe",
    "plannedActivities": ["employer_verification", "document_review", "credit_analysis"]
  }
}
```

### 7.10 Resolve Fraud Case

```http
POST /v1/ai/fraud/cases/{caseId}/resolve
```

**Request Body:**

```json
{
  "resolution": "no_fraud",
  "resolutionNotes": "Investigation confirmed income is accurate. Initial variance was due to recent promotion.",
  "loanActionTaken": "none",
  "evidenceCollected": {
    "promotionLetter": "s3://evidence/promotion_letter.pdf",
    "employerVerification": "s3://evidence/voe_form.pdf"
  }
}
```

---

## 8. Chatbot / Virtual Assistant API

### 8.1 Create Conversation

Start a new chatbot conversation.

```http
POST /v1/ai/chatbot/conversations
```

**Request Body:**

```json
{
  "channel": "web",
  "userId": "vv0e8400-e29b-41d4-a716-446655440029",
  "userType": "borrower",
  "borrowerId": "nn0e8400-e29b-41d4-a716-446655440020",
  "applicationId": "ee0e8400-e29b-41d4-a716-446655440009",
  "locale": "en-US",
  "contextVariables": {
    "loanStatus": "in_underwriting",
    "nextStep": "document_upload"
  },
  "metadata": {
    "referrer": "loan_status_page",
    "deviceType": "mobile"
  }
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "conversationId": "ww0e8400-e29b-41d4-a716-446655440030",
    "sessionId": "xx0e8400-e29b-41d4-a716-446655440031",
    "status": "active",
    "welcomeMessage": {
      "messageId": "yy0e8400-e29b-41d4-a716-446655440032",
      "content": "Hello! I'm your loan assistant. I can help you with questions about your loan application, upload documents, or check your loan status. How can I help you today?",
      "quickReplies": [
        { "text": "Check loan status", "payload": "check_status" },
        { "text": "Upload documents", "payload": "upload_docs" },
        { "text": "Ask a question", "payload": "ask_question" }
      ]
    },
    "startedAt": "2024-01-15T14:00:00Z"
  }
}
```

### 8.2 Send Message

Send a message in a conversation.

```http
POST /v1/ai/chatbot/conversations/{conversationId}/messages
```

**Request Body:**

```json
{
  "content": "What documents do I still need to upload?",
  "contentFormat": "text"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "userMessage": {
      "messageId": "zz0e8400-e29b-41d4-a716-446655440033",
      "role": "user",
      "content": "What documents do I still need to upload?",
      "detectedIntent": "check_missing_documents",
      "intentConfidence": 0.9450,
      "sentiment": "neutral",
      "createdAt": "2024-01-15T14:01:00Z"
    },
    "assistantMessage": {
      "messageId": "aaa08400-e29b-41d4-a716-446655440034",
      "role": "assistant",
      "content": "Based on your application, you still need to upload the following documents:\n\n1. **Bank statements** - Last 2 months for your checking account ending in 4567\n2. **Pay stubs** - Most recent 30 days\n\nWould you like me to help you upload these documents now?",
      "contentFormat": "markdown",
      "detectedIntent": "check_missing_documents",
      "responseConfidence": 0.9200,
      "ragUsed": true,
      "ragSources": [
        {
          "chunkId": "bbb08400-e29b-41d4-a716-446655440035",
          "documentTitle": "Document Checklist Guide",
          "relevanceScore": 0.8900
        }
      ],
      "quickReplies": [
        { "text": "Upload now", "payload": "start_upload" },
        { "text": "Send me reminders", "payload": "set_reminder" },
        { "text": "Something else", "payload": "other" }
      ],
      "processingTimeMs": 450,
      "createdAt": "2024-01-15T14:01:01Z"
    }
  }
}
```

### 8.3 Get Conversation History

```http
GET /v1/ai/chatbot/conversations/{conversationId}/messages
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `limit` | integer | Number of messages (default: 50) |
| `before` | UUID | Get messages before this message ID |
| `after` | UUID | Get messages after this message ID |

### 8.4 Request Human Handoff

```http
POST /v1/ai/chatbot/conversations/{conversationId}/handoff
```

**Request Body:**

```json
{
  "reason": "user_requested",
  "notes": "User wants to speak with a loan officer about rate lock options",
  "preferredChannel": "phone"
}
```

### 8.5 End Conversation

```http
POST /v1/ai/chatbot/conversations/{conversationId}/end
```

**Request Body:**

```json
{
  "resolutionType": "self_service",
  "resolutionNotes": "User successfully checked document status"
}
```

### 8.6 Submit Satisfaction Rating

```http
POST /v1/ai/chatbot/conversations/{conversationId}/rating
```

**Request Body:**

```json
{
  "rating": 4,
  "feedback": "Very helpful for checking my document status"
}
```

### 8.7 Get Conversation Analytics

```http
GET /v1/ai/chatbot/analytics
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `startDate` | date | Start date for analytics |
| `endDate` | date | End date for analytics |
| `channel` | string | Filter by channel |
| `userType` | string | Filter by user type |

**Response:**

```json
{
  "success": true,
  "data": {
    "period": {
      "startDate": "2024-01-01",
      "endDate": "2024-01-15"
    },
    "conversationMetrics": {
      "totalConversations": 15420,
      "completedConversations": 14250,
      "abandonedConversations": 1170,
      "handoffConversations": 890,
      "avgDurationSeconds": 245,
      "avgMessagesPerConversation": 8.5
    },
    "resolutionMetrics": {
      "selfServiceRate": 0.8250,
      "handoffRate": 0.0577,
      "abandonmentRate": 0.0758
    },
    "satisfactionMetrics": {
      "avgRating": 4.2,
      "ratingsCount": 8500,
      "ratingDistribution": {
        "5": 4200,
        "4": 2800,
        "3": 1000,
        "2": 350,
        "1": 150
      }
    },
    "intentMetrics": {
      "topIntents": [
        { "intent": "check_loan_status", "count": 5200, "percentage": 0.3375 },
        { "intent": "upload_document", "count": 3800, "percentage": 0.2465 },
        { "intent": "check_missing_documents", "count": 2100, "percentage": 0.1362 }
      ]
    }
  }
}
```

---

## 9. Knowledge Base API

### 9.1 Create Knowledge Base Document

```http
POST /v1/ai/knowledge-base/documents
```

**Request Body:**

```json
{
  "title": "Conventional Loan DTI Guidelines",
  "documentType": "guideline",
  "category": "underwriting",
  "subcategory": "dti_requirements",
  "content": "# DTI Guidelines for Conventional Loans\n\n## Overview\nDebt-to-income (DTI) ratio requirements vary based on...",
  "contentFormat": "markdown",
  "tags": ["dti", "conventional", "underwriting", "fannie_mae"],
  "effectiveDate": "2024-01-01",
  "expirationDate": null,
  "author": "Compliance Team",
  "visibility": "internal"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "documentId": "ccc08400-e29b-41d4-a716-446655440036",
    "title": "Conventional Loan DTI Guidelines",
    "status": "active",
    "processingStatus": "pending",
    "version": "1.0",
    "createdAt": "2024-01-15T15:00:00Z"
  }
}
```

### 9.2 List Knowledge Base Documents

```http
GET /v1/ai/knowledge-base/documents
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `category` | string | Filter by category |
| `documentType` | string | Filter by document type |
| `tags` | string | Comma-separated tags to filter |
| `status` | string | Filter by status |
| `search` | string | Full-text search |

### 9.3 Get Document Details

```http
GET /v1/ai/knowledge-base/documents/{documentId}
```

### 9.4 Update Document

```http
PUT /v1/ai/knowledge-base/documents/{documentId}
```

### 9.5 Delete Document

```http
DELETE /v1/ai/knowledge-base/documents/{documentId}
```

### 9.6 Get Document Chunks

```http
GET /v1/ai/knowledge-base/documents/{documentId}/chunks
```

**Response:**

```json
{
  "success": true,
  "data": {
    "documentId": "ccc08400-e29b-41d4-a716-446655440036",
    "totalChunks": 12,
    "chunks": [
      {
        "chunkId": "ddd08400-e29b-41d4-a716-446655440037",
        "chunkIndex": 0,
        "content": "# DTI Guidelines for Conventional Loans\n\n## Overview\nDebt-to-income (DTI) ratio requirements vary based on loan type, credit score, and LTV...",
        "tokenCount": 245,
        "sectionTitle": "Overview",
        "embedded": true,
        "embeddingId": "eee08400-e29b-41d4-a716-446655440038",
        "retrievalCount": 156,
        "avgRelevanceScore": 0.8750
      }
    ]
  }
}
```

### 9.7 Reprocess Document

Trigger re-chunking and re-embedding of a document.

```http
POST /v1/ai/knowledge-base/documents/{documentId}/reprocess
```

**Request Body:**

```json
{
  "chunkingStrategy": "semantic",
  "chunkSizeTarget": 512,
  "chunkOverlap": 50,
  "embeddingModel": "text-embedding-3-large"
}
```

---

## 10. RAG Query API

### 10.1 Query Knowledge Base

Perform a RAG (Retrieval-Augmented Generation) query.

```http
POST /v1/ai/rag/query
```

**Request Body:**

```json
{
  "query": "What are the DTI requirements for a conventional loan with a credit score of 720?",
  "options": {
    "topK": 5,
    "minRelevanceScore": 0.70,
    "categories": ["underwriting", "guidelines"],
    "documentTypes": ["guideline", "policy"],
    "includeContent": true,
    "generateAnswer": true,
    "answerModel": "claude-3-sonnet",
    "maxTokens": 500
  },
  "context": {
    "applicationId": "ee0e8400-e29b-41d4-a716-446655440009",
    "loanProduct": "CONV_30_FIXED"
  }
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "queryId": "fff08400-e29b-41d4-a716-446655440039",
    "query": "What are the DTI requirements for a conventional loan with a credit score of 720?",
    "answer": "For a conventional loan with a credit score of 720, the maximum DTI ratio is typically 45% for the back-end ratio (total debt payments divided by gross income). However, this can vary based on other compensating factors:\n\n1. **Standard DTI Limits**: Maximum 43% without compensating factors\n2. **With Compensating Factors**: Up to 45% is allowed when the borrower has:\n   - Cash reserves of 12+ months\n   - Credit score above 700\n   - LTV below 75%\n\nThe front-end ratio (housing expenses only) is typically limited to 28-31% of gross monthly income.",
    "answerConfidence": 0.9150,
    "sources": [
      {
        "chunkId": "ddd08400-e29b-41d4-a716-446655440037",
        "documentId": "ccc08400-e29b-41d4-a716-446655440036",
        "documentTitle": "Conventional Loan DTI Guidelines",
        "sectionTitle": "Maximum DTI Ratios",
        "relevanceScore": 0.9250,
        "content": "For conventional loans, the maximum back-end DTI ratio is 43% without compensating factors. With strong compensating factors (credit score >700, reserves >12 months, LTV <75%), the maximum can be extended to 45%...",
        "pageNumber": 2
      },
      {
        "chunkId": "ggg08400-e29b-41d4-a716-446655440040",
        "documentId": "hhh08400-e29b-41d4-a716-446655440041",
        "documentTitle": "Fannie Mae Selling Guide - Chapter B3-6",
        "sectionTitle": "Compensating Factors",
        "relevanceScore": 0.8750,
        "content": "Compensating factors that may allow for higher DTI ratios include substantial cash reserves, minimal increase in housing payment, excellent credit history...",
        "pageNumber": 1
      }
    ],
    "totalSourcesFound": 5,
    "processingTimeMs": 850,
    "tokens": {
      "promptTokens": 1250,
      "completionTokens": 180,
      "totalTokens": 1430
    }
  }
}
```

### 10.2 Get Similar Documents

Find documents similar to a given query or document.

```http
POST /v1/ai/rag/similar
```

**Request Body:**

```json
{
  "query": "FHA loan down payment requirements",
  "topK": 10,
  "minRelevanceScore": 0.65,
  "filters": {
    "categories": ["guidelines", "products"],
    "status": "active"
  }
}
```

### 10.3 Submit RAG Feedback

```http
POST /v1/ai/rag/feedback
```

**Request Body:**

```json
{
  "queryId": "fff08400-e29b-41d4-a716-446655440039",
  "helpful": true,
  "relevanceRating": 5,
  "accuracyRating": 4,
  "feedback": "Answer was accurate but could include more detail on exception cases",
  "sourceFeedback": [
    {
      "chunkId": "ddd08400-e29b-41d4-a716-446655440037",
      "relevant": true,
      "rating": 5
    }
  ]
}
```

---

## 11. Model Feedback API

### 11.1 Submit Prediction Feedback

```http
POST /v1/ai/feedback
```

**Request Body:**

```json
{
  "predictionId": "iii08400-e29b-41d4-a716-446655440042",
  "feedbackType": "ground_truth",
  "feedbackSource": "underwriter",
  "groundTruthLabel": "approve",
  "feedbackData": {
    "finalDecision": "approve",
    "conditions": 3,
    "loanFunded": true
  },
  "reviewerExpertiseLevel": "senior",
  "feedbackText": "Model recommendation was accurate. Final decision aligned with AI suggestion."
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "feedbackId": "jjj08400-e29b-41d4-a716-446655440043",
    "predictionId": "iii08400-e29b-41d4-a716-446655440042",
    "feedbackType": "ground_truth",
    "status": "pending",
    "predictionCorrect": true,
    "createdAt": "2024-01-15T16:00:00Z"
  }
}
```

### 11.2 Get Model Feedback

```http
GET /v1/ai/feedback
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `modelId` | UUID | Filter by model |
| `versionId` | UUID | Filter by version |
| `feedbackType` | string | Filter by feedback type |
| `status` | string | Filter by status |
| `startDate` | date | Start date |
| `endDate` | date | End date |

### 11.3 Get Feedback Statistics

```http
GET /v1/ai/feedback/stats
```

**Response:**

```json
{
  "success": true,
  "data": {
    "modelId": "tt0e8400-e29b-41d4-a716-446655440027",
    "versionId": "uu0e8400-e29b-41d4-a716-446655440028",
    "period": {
      "startDate": "2024-01-01",
      "endDate": "2024-01-15"
    },
    "totalFeedback": 2500,
    "validatedFeedback": 2350,
    "pendingFeedback": 150,
    "accuracyMetrics": {
      "overallAccuracy": 0.9420,
      "truePositiveRate": 0.9350,
      "falsePositiveRate": 0.0480,
      "precisionByClass": {
        "approve": 0.9520,
        "decline": 0.9180,
        "refer": 0.8950
      }
    },
    "feedbackByType": {
      "ground_truth": 1800,
      "correction": 350,
      "rating": 250,
      "outcome_based": 100
    }
  }
}
```

---

## 12. Model Monitoring API

### 12.1 Get Model Performance Metrics

```http
GET /v1/ai/models/{modelId}/metrics
```

**Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `versionId` | UUID | Specific version (optional) |
| `deploymentId` | UUID | Specific deployment (optional) |
| `startDate` | datetime | Start of period |
| `endDate` | datetime | End of period |
| `granularity` | string | hourly, daily, weekly |

**Response:**

```json
{
  "success": true,
  "data": {
    "modelId": "tt0e8400-e29b-41d4-a716-446655440027",
    "versionId": "uu0e8400-e29b-41d4-a716-446655440028",
    "period": {
      "startDate": "2024-01-14T00:00:00Z",
      "endDate": "2024-01-15T00:00:00Z"
    },
    "predictionMetrics": {
      "totalPredictions": 15420,
      "successfulPredictions": 15380,
      "failedPredictions": 40,
      "successRate": 0.9974
    },
    "latencyMetrics": {
      "avgLatencyMs": 125.4,
      "p50LatencyMs": 98.2,
      "p95LatencyMs": 245.8,
      "p99LatencyMs": 425.3,
      "maxLatencyMs": 892.1
    },
    "accuracyMetrics": {
      "accuracy": 0.9420,
      "precision": 0.9380,
      "recall": 0.9350,
      "f1Score": 0.9365,
      "confusionMatrix": {
        "truePositive": 8520,
        "trueNegative": 5420,
        "falsePositive": 320,
        "falseNegative": 280
      }
    },
    "driftMetrics": {
      "featureDriftDetected": false,
      "predictionDriftDetected": false,
      "lastDriftCheckAt": "2024-01-15T06:00:00Z",
      "driftScore": 0.0450
    },
    "timeSeries": [
      {
        "timestamp": "2024-01-14T00:00:00Z",
        "predictions": 642,
        "avgLatencyMs": 118.5,
        "accuracy": 0.9450
      }
    ]
  }
}
```

### 12.2 Get Drift Analysis

```http
GET /v1/ai/models/{modelId}/drift
```

**Response:**

```json
{
  "success": true,
  "data": {
    "modelId": "tt0e8400-e29b-41d4-a716-446655440027",
    "versionId": "uu0e8400-e29b-41d4-a716-446655440028",
    "analysisDate": "2024-01-15T06:00:00Z",
    "overallDrift": {
      "driftDetected": false,
      "driftScore": 0.0450,
      "driftSeverity": "none",
      "driftType": null
    },
    "featureDrift": {
      "driftedFeatures": [],
      "featureScores": {
        "credit_score": 0.0120,
        "dti_ratio": 0.0350,
        "ltv": 0.0280,
        "loan_amount": 0.0450
      }
    },
    "predictionDrift": {
      "driftDetected": false,
      "currentDistribution": {
        "approve": 0.6520,
        "decline": 0.1850,
        "refer": 0.1630
      },
      "baselineDistribution": {
        "approve": 0.6450,
        "decline": 0.1900,
        "refer": 0.1650
      },
      "psiScore": 0.0085
    },
    "recommendation": "No action required. Model performance is stable."
  }
}
```

### 12.3 Trigger Drift Check

```http
POST /v1/ai/models/{modelId}/drift/check
```

### 12.4 Get Bias Report

```http
GET /v1/ai/models/{modelId}/versions/{versionId}/bias-report
```

**Response:**

```json
{
  "success": true,
  "data": {
    "modelId": "tt0e8400-e29b-41d4-a716-446655440027",
    "versionId": "uu0e8400-e29b-41d4-a716-446655440028",
    "reportDate": "2024-01-15T00:00:00Z",
    "overallAssessment": {
      "biasDetected": false,
      "riskLevel": "low",
      "fairnessScore": 0.9650
    },
    "protectedAttributes": [
      {
        "attribute": "race_ethnicity",
        "demographicParityRatio": 0.9720,
        "equalizedOddsRatio": 0.9680,
        "disparateImpactRatio": 0.9850,
        "groupMetrics": {
          "white": { "approvalRate": 0.6520, "count": 8500 },
          "black": { "approvalRate": 0.6380, "count": 2100 },
          "hispanic": { "approvalRate": 0.6450, "count": 2800 },
          "asian": { "approvalRate": 0.6680, "count": 1200 },
          "other": { "approvalRate": 0.6350, "count": 820 }
        },
        "biasDetected": false
      },
      {
        "attribute": "gender",
        "demographicParityRatio": 0.9880,
        "equalizedOddsRatio": 0.9850,
        "disparateImpactRatio": 0.9920,
        "groupMetrics": {
          "male": { "approvalRate": 0.6480, "count": 8200 },
          "female": { "approvalRate": 0.6550, "count": 7220 }
        },
        "biasDetected": false
      }
    ],
    "mitigationApplied": false,
    "complianceStatus": "compliant",
    "regulatoryReferences": [
      "ECOA",
      "Fair Housing Act"
    ]
  }
}
```

---

## 13. Health & Status API

### 13.1 Health Check

```http
GET /v1/ai/health
```

**Response:**

```json
{
  "success": true,
  "data": {
    "status": "healthy",
    "timestamp": "2024-01-15T16:30:00Z",
    "components": {
      "api": { "status": "healthy" },
      "database": { "status": "healthy", "latencyMs": 5 },
      "vectorStore": { "status": "healthy", "latencyMs": 12 },
      "mlInference": { "status": "healthy", "activeModels": 12 },
      "messageQueue": { "status": "healthy" }
    },
    "version": "1.5.2"
  }
}
```

### 13.2 Model Health Check

```http
GET /v1/ai/models/{modelId}/health
```

**Response:**

```json
{
  "success": true,
  "data": {
    "modelId": "tt0e8400-e29b-41d4-a716-446655440027",
    "status": "healthy",
    "activeDeployments": [
      {
        "deploymentId": "cc0e8400-e29b-41d4-a716-446655440007",
        "environment": "production",
        "status": "healthy",
        "lastHealthCheck": "2024-01-15T16:29:00Z",
        "metrics": {
          "requestsPerMinute": 125,
          "avgLatencyMs": 98,
          "errorRate": 0.001
        }
      }
    ]
  }
}
```

---

## Rate Limiting

| Endpoint Category | Rate Limit | Burst Limit |
|-------------------|-----------|-------------|
| Document Classification | 100/min | 20 |
| Document Extraction | 50/min | 10 |
| UW Recommendation | 200/min | 50 |
| Fraud Check | 300/min | 50 |
| Chatbot Messages | 1000/min | 100 |
| RAG Query | 500/min | 100 |
| Model Management | 50/min | 10 |
| Analytics | 20/min | 5 |

## Webhook Events

The AI/ML Platform publishes the following webhook events:

| Event | Description |
|-------|-------------|
| `document.classified` | Document classification completed |
| `document.extracted` | Document extraction completed |
| `underwriting.recommendation.created` | UW recommendation generated |
| `fraud.signal.detected` | New fraud signal detected |
| `fraud.case.created` | New fraud case created |
| `model.deployed` | Model deployment completed |
| `model.drift.detected` | Model drift detected |
| `chatbot.handoff.requested` | Chatbot handoff requested |

## SDK Support

Official SDKs are available for:
- Python: `pip install los-ai-sdk`
- Node.js: `npm install @los/ai-sdk`
- Java: Maven artifact `com.los:ai-sdk`
