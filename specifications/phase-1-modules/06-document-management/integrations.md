# Module 06: Document Management System (DMS) - Integrations

## Overview

This document defines all integration points for the Document Management System module, including AWS S3 storage, AI/ML classification and OCR services, DocuSign eSignature platform, virus scanning services, and event publishing for system-wide integration.

---

## 1. AWS S3 Integration

### 1.1 Storage Architecture

#### Overview
All documents are stored in Amazon S3 with encryption, versioning, and lifecycle management.

#### Bucket Structure

```
los-documents-{environment}-{region}/
├── tenant_{tenant_id}/
│   ├── loans/
│   │   └── {loan_id}/
│   │       └── {document_id}/
│   │           ├── original/
│   │           │   └── v{version}_{filename}
│   │           ├── processed/
│   │           │   └── v{version}_{filename}.pdf
│   │           └── thumbnails/
│   │               └── v{version}_page{n}.jpg
│   ├── templates/
│   │   └── {template_id}/
│   │       └── {filename}
│   └── esign/
│       └── {envelope_id}/
│           ├── sent/
│           │   └── {document_name}.pdf
│           ├── signed/
│           │   └── {document_name}_signed.pdf
│           └── certificates/
│               └── certificate_of_completion.pdf

los-documents-quarantine-{environment}-{region}/
└── {date}/
    └── {document_id}_{filename}
```

#### S3 Configuration

```yaml
s3_configuration:
  primary_bucket:
    name: "los-documents-${environment}-${region}"
    versioning: enabled
    encryption:
      type: "SSE-KMS"
      kms_key_alias: "alias/los-document-key"
    access_logging:
      enabled: true
      target_bucket: "los-logs-${environment}"
      target_prefix: "s3-access/documents/"

  quarantine_bucket:
    name: "los-documents-quarantine-${environment}-${region}"
    versioning: enabled
    encryption:
      type: "SSE-KMS"
      kms_key_alias: "alias/los-quarantine-key"
    lifecycle_rules:
      - id: "delete-after-90-days"
        status: enabled
        expiration_days: 90

  lifecycle_rules:
    - id: "standard-ia-transition"
      status: enabled
      transition:
        days: 90
        storage_class: "STANDARD_IA"

    - id: "glacier-transition"
      status: enabled
      transition:
        days: 365
        storage_class: "GLACIER"

    - id: "intelligent-tiering"
      status: enabled
      filter:
        prefix: "tenant_"
      transition:
        days: 30
        storage_class: "INTELLIGENT_TIERING"

  cors_configuration:
    allowed_origins:
      - "https://*.los.example.com"
    allowed_methods:
      - "GET"
      - "PUT"
      - "HEAD"
    allowed_headers:
      - "*"
    expose_headers:
      - "ETag"
      - "x-amz-meta-*"
    max_age_seconds: 3600
```

### 1.2 Pre-Signed URL Generation

#### Upload URL Generation

```go
type UploadURLRequest struct {
    TenantID     string `json:"tenant_id"`
    LoanID       string `json:"loan_id,omitempty"`
    DocumentID   string `json:"document_id"`
    FileName     string `json:"file_name"`
    ContentType  string `json:"content_type"`
    FileSizeBytes int64  `json:"file_size_bytes"`
    ExpiresIn    int    `json:"expires_in"` // seconds, default 900
}

type UploadURLResponse struct {
    URL       string            `json:"url"`
    Method    string            `json:"method"`
    Headers   map[string]string `json:"headers"`
    ExpiresAt time.Time         `json:"expires_at"`
    S3Key     string            `json:"s3_key"`
}

// Pre-signed URL generation
func GenerateUploadURL(req UploadURLRequest) (*UploadURLResponse, error) {
    s3Key := buildS3Key(req.TenantID, req.LoanID, req.DocumentID, req.FileName)

    putRequest, _ := s3Client.PutObjectRequest(&s3.PutObjectInput{
        Bucket:        aws.String(bucketName),
        Key:           aws.String(s3Key),
        ContentType:   aws.String(req.ContentType),
        ContentLength: aws.Int64(req.FileSizeBytes),
        Metadata: map[string]*string{
            "tenant-id":   aws.String(req.TenantID),
            "document-id": aws.String(req.DocumentID),
            "loan-id":     aws.String(req.LoanID),
        },
        ServerSideEncryption: aws.String("aws:kms"),
        SSEKMSKeyId:          aws.String(kmsKeyId),
    })

    url, headers, err := putRequest.PresignRequest(time.Duration(req.ExpiresIn) * time.Second)
    // ...
}
```

#### Download URL Generation

```go
type DownloadURLRequest struct {
    DocumentID        string `json:"document_id"`
    VersionNumber     int    `json:"version_number,omitempty"`
    ContentDisposition string `json:"content_disposition"` // attachment or inline
    ExpiresIn         int    `json:"expires_in"` // seconds, default 3600
}

func GenerateDownloadURL(req DownloadURLRequest) (*DownloadURLResponse, error) {
    s3Key := getDocumentS3Key(req.DocumentID, req.VersionNumber)

    disposition := fmt.Sprintf(`%s; filename="%s"`,
        req.ContentDisposition, document.FileName)

    getRequest, _ := s3Client.GetObjectRequest(&s3.GetObjectInput{
        Bucket:                     aws.String(bucketName),
        Key:                        aws.String(s3Key),
        ResponseContentDisposition: aws.String(disposition),
    })

    url, err := getRequest.Presign(time.Duration(req.ExpiresIn) * time.Second)
    // ...
}
```

### 1.3 S3 Event Notifications

```yaml
s3_event_configuration:
  notification_configuration:
    queue_configurations:
      - id: "document-upload-notification"
        queue_arn: "arn:aws:sqs:${region}:${account}:los-document-events"
        events:
          - "s3:ObjectCreated:*"
        filter:
          key:
            filter_rules:
              - name: "prefix"
                value: "tenant_"

      - id: "document-delete-notification"
        queue_arn: "arn:aws:sqs:${region}:${account}:los-document-events"
        events:
          - "s3:ObjectRemoved:*"
```

### 1.4 Storage Metrics

```yaml
cloudwatch_metrics:
  namespace: "LOS/DocumentManagement"
  metrics:
    - name: "DocumentsUploaded"
      dimensions: ["TenantId", "DocumentType"]
    - name: "DocumentsDownloaded"
      dimensions: ["TenantId", "DocumentType"]
    - name: "StorageUsedBytes"
      dimensions: ["TenantId", "StorageClass"]
    - name: "UploadLatencyMs"
      dimensions: ["TenantId"]
```

---

## 2. AI/ML Platform Integration

### 2.1 Document Classification Service

#### Overview
AI-powered document classification using AWS Textract, Amazon Comprehend, and custom ML models.

#### Classification Request

```json
{
  "jobId": "class-job-uuid",
  "documentId": "doc-uuid",
  "documentVersionId": "version-uuid",
  "s3Location": {
    "bucket": "los-documents-prod-us-east-1",
    "key": "tenant_xxx/loans/yyy/zzz/original/v1_document.pdf"
  },
  "options": {
    "useEnhancedModel": true,
    "includeAlternatives": true,
    "maxAlternatives": 5,
    "minConfidenceThreshold": 0.50,
    "extractFeatures": true,
    "tenantId": "tenant-uuid",
    "taxonomyVersion": "v3.2"
  },
  "callback": {
    "url": "https://api.los.example.com/v1/dms/classification-callback",
    "headers": {
      "X-API-Key": "${api_key}"
    }
  }
}
```

#### Classification Response

```json
{
  "jobId": "class-job-uuid",
  "status": "completed",
  "result": {
    "primaryClassification": {
      "documentTypeId": "type-uuid",
      "documentTypeName": "Pay Stub",
      "documentTypeSlug": "paystub",
      "categoryId": "cat-uuid",
      "categoryName": "Income Documentation",
      "confidence": 0.94,
      "mismoType": "PayStub"
    },
    "alternativeClassifications": [
      {
        "documentTypeId": "type-uuid-2",
        "documentTypeName": "Earnings Statement",
        "confidence": 0.72
      }
    ],
    "featuresExtracted": {
      "textFeatures": {
        "keywordsFound": ["PAY PERIOD", "GROSS PAY", "NET PAY", "EMPLOYER"],
        "formFieldsDetected": ["employer_name", "employee_name", "pay_date"],
        "languageDetected": "en"
      },
      "visualFeatures": {
        "hasLogo": true,
        "hasTable": true,
        "hasSignature": false,
        "layoutType": "tabular_form",
        "pageCount": 1
      },
      "documentCharacteristics": {
        "isScanned": false,
        "isColorDocument": true,
        "quality": "high",
        "orientation": "portrait"
      }
    },
    "requiresHumanReview": false,
    "reviewReasons": []
  },
  "modelInfo": {
    "modelName": "document_classifier_v3",
    "modelVersion": "3.2.1",
    "taxonomyVersion": "v3.2"
  },
  "processingMetrics": {
    "totalTimeMs": 1250,
    "textExtractionMs": 450,
    "classificationMs": 600,
    "featureExtractionMs": 200
  }
}
```

### 2.2 OCR and Data Extraction Service

#### Overview
Document data extraction using AWS Textract with custom post-processing.

#### Extraction Request

```json
{
  "jobId": "extract-job-uuid",
  "documentId": "doc-uuid",
  "documentVersionId": "version-uuid",
  "documentTypeSlug": "paystub",
  "s3Location": {
    "bucket": "los-documents-prod-us-east-1",
    "key": "tenant_xxx/loans/yyy/zzz/original/v1_document.pdf"
  },
  "extractionTemplate": {
    "templateId": "paystub_extraction_v2",
    "templateVersion": "2.1",
    "fields": [
      {
        "fieldName": "employer_name",
        "fieldType": "string",
        "required": true,
        "aliases": ["company_name", "employer"],
        "validation": {
          "maxLength": 100
        }
      },
      {
        "fieldName": "employee_name",
        "fieldType": "string",
        "required": true,
        "aliases": ["name", "employee"]
      },
      {
        "fieldName": "pay_period_start",
        "fieldType": "date",
        "required": true,
        "aliases": ["period_start", "start_date"],
        "format": "MM/DD/YYYY"
      },
      {
        "fieldName": "pay_period_end",
        "fieldType": "date",
        "required": true,
        "aliases": ["period_end", "end_date"],
        "format": "MM/DD/YYYY"
      },
      {
        "fieldName": "gross_pay",
        "fieldType": "currency",
        "required": true,
        "aliases": ["gross", "gross_earnings"],
        "validation": {
          "min": 0,
          "max": 1000000
        }
      },
      {
        "fieldName": "net_pay",
        "fieldType": "currency",
        "required": true,
        "aliases": ["net", "net_earnings", "take_home"]
      },
      {
        "fieldName": "ytd_gross",
        "fieldType": "currency",
        "required": false,
        "aliases": ["ytd", "year_to_date_gross"]
      }
    ]
  },
  "options": {
    "includeRawText": false,
    "includeRawOcrResult": false,
    "confidenceThreshold": 0.80,
    "enableTableExtraction": true,
    "enableFormExtraction": true
  },
  "callback": {
    "url": "https://api.los.example.com/v1/dms/extraction-callback",
    "headers": {
      "X-API-Key": "${api_key}"
    }
  }
}
```

#### Extraction Response

```json
{
  "jobId": "extract-job-uuid",
  "status": "completed",
  "result": {
    "extractionStatus": "completed",
    "overallConfidence": 0.94,
    "fieldsExtracted": 7,
    "fieldsValidated": 7,
    "fieldsFailed": 0,
    "extractedFields": {
      "employer_name": {
        "value": "ABC Corporation",
        "rawValue": "ABC CORPORATION",
        "normalizedValue": "ABC Corporation",
        "confidence": 0.97,
        "boundingBox": {
          "left": 0.12,
          "top": 0.08,
          "width": 0.25,
          "height": 0.02
        },
        "page": 1,
        "validationStatus": "valid",
        "extractionMethod": "form_field"
      },
      "employee_name": {
        "value": "John Smith",
        "rawValue": "JOHN SMITH",
        "normalizedValue": "John Smith",
        "confidence": 0.98,
        "boundingBox": {
          "left": 0.12,
          "top": 0.12,
          "width": 0.20,
          "height": 0.02
        },
        "page": 1,
        "validationStatus": "valid",
        "extractionMethod": "form_field"
      },
      "pay_period_start": {
        "value": "2025-01-01",
        "rawValue": "01/01/2025",
        "normalizedValue": "2025-01-01",
        "confidence": 0.92,
        "page": 1,
        "validationStatus": "valid",
        "extractionMethod": "table_cell"
      },
      "pay_period_end": {
        "value": "2025-01-15",
        "rawValue": "01/15/2025",
        "normalizedValue": "2025-01-15",
        "confidence": 0.93,
        "page": 1,
        "validationStatus": "valid",
        "extractionMethod": "table_cell"
      },
      "gross_pay": {
        "value": 4250.00,
        "rawValue": "$4,250.00",
        "normalizedValue": 4250.00,
        "confidence": 0.96,
        "page": 1,
        "validationStatus": "valid",
        "extractionMethod": "table_cell"
      },
      "net_pay": {
        "value": 3150.00,
        "rawValue": "$3,150.00",
        "normalizedValue": 3150.00,
        "confidence": 0.95,
        "page": 1,
        "validationStatus": "valid",
        "extractionMethod": "table_cell"
      },
      "ytd_gross": {
        "value": 4250.00,
        "rawValue": "$4,250.00",
        "normalizedValue": 4250.00,
        "confidence": 0.94,
        "page": 1,
        "validationStatus": "valid",
        "extractionMethod": "table_cell"
      }
    },
    "requiresReview": false,
    "reviewReasons": [],
    "tableData": [
      {
        "tableName": "Earnings",
        "rows": [
          {"description": "Regular", "hours": "80.00", "rate": "50.00", "current": "4,000.00", "ytd": "4,000.00"},
          {"description": "Overtime", "hours": "5.00", "rate": "75.00", "current": "250.00", "ytd": "250.00"}
        ]
      }
    ]
  },
  "ocrEngineInfo": {
    "engine": "textract",
    "version": "2.0",
    "features": ["FORMS", "TABLES"]
  },
  "processingMetrics": {
    "totalTimeMs": 2500,
    "ocrTimeMs": 1800,
    "postProcessingMs": 500,
    "validationMs": 200
  }
}
```

### 2.3 ML Model Feedback

#### Feedback Submission

```json
{
  "eventType": "ml.feedback.classification",
  "timestamp": "2025-01-15T16:00:00Z",
  "data": {
    "jobId": "class-job-uuid",
    "documentId": "doc-uuid",
    "originalPrediction": {
      "documentTypeId": "type-uuid-1",
      "confidence": 0.94
    },
    "humanCorrection": {
      "documentTypeId": "type-uuid-2",
      "correctedBy": "user-uuid",
      "correctionReason": "Misclassified as pay stub, actually earnings statement"
    },
    "feedbackType": "correction",
    "includeInTraining": true,
    "modelInfo": {
      "modelName": "document_classifier_v3",
      "modelVersion": "3.2.1"
    }
  }
}
```

---

## 3. DocuSign Integration

### 3.1 Authentication

```yaml
docusign_configuration:
  authentication:
    method: "jwt_grant"
    integration_key: "${DOCUSIGN_INTEGRATION_KEY}"
    user_id: "${DOCUSIGN_USER_ID}"
    private_key_path: "/secrets/docusign/private_key.pem"
    scopes:
      - "signature"
      - "impersonation"
    token_refresh_buffer_minutes: 10

  api_configuration:
    base_url: "https://na4.docusign.net"
    account_id: "${DOCUSIGN_ACCOUNT_ID}"
    timeout_seconds: 30
    retry_attempts: 3
    retry_backoff_ms: 1000
```

### 3.2 Envelope Creation

#### Create Envelope Request

```go
type CreateEnvelopeRequest struct {
    EnvelopeName     string              `json:"envelope_name"`
    EmailSubject     string              `json:"email_subject"`
    EmailBody        string              `json:"email_body"`
    SigningOrderType string              `json:"signing_order_type"` // parallel or sequential
    ExpirationDays   int                 `json:"expiration_days"`
    Recipients       []RecipientRequest  `json:"recipients"`
    Documents        []DocumentRequest   `json:"documents"`
}

type RecipientRequest struct {
    RecipientType       string `json:"recipient_type"`
    Email               string `json:"email"`
    Name                string `json:"name"`
    RoleName            string `json:"role_name"`
    RoutingOrder        int    `json:"routing_order"`
    AuthenticationMethod string `json:"authentication_method,omitempty"`
    AccessCode          string `json:"access_code,omitempty"`
    PhoneNumber         string `json:"phone_number,omitempty"`
    ClientUserId        string `json:"client_user_id,omitempty"` // For embedded signing
}

type DocumentRequest struct {
    SourceDocumentID string `json:"source_document_id"`
    DocumentName     string `json:"document_name"`
    DocumentOrder    int    `json:"document_order"`
}
```

#### DocuSign API Envelope Definition

```json
{
  "emailSubject": "Please Sign: Initial Disclosures for Your Loan",
  "emailBlurb": "Dear {{recipient_name}},\n\nPlease review and sign the attached documents for your loan application.",
  "status": "created",
  "expirationDays": 30,
  "recipients": {
    "signers": [
      {
        "email": "john@email.com",
        "name": "John Smith",
        "recipientId": "1",
        "routingOrder": "1",
        "roleName": "Primary Borrower",
        "clientUserId": "borrower-uuid-1",
        "tabs": {
          "signHereTabs": [
            {
              "documentId": "1",
              "pageNumber": "3",
              "xPosition": "100",
              "yPosition": "600"
            }
          ],
          "dateSignedTabs": [
            {
              "documentId": "1",
              "pageNumber": "3",
              "xPosition": "300",
              "yPosition": "600"
            }
          ]
        }
      },
      {
        "email": "jane@email.com",
        "name": "Jane Smith",
        "recipientId": "2",
        "routingOrder": "2",
        "roleName": "Co-Borrower"
      }
    ],
    "carbonCopies": [
      {
        "email": "processor@lender.com",
        "name": "Loan Processor",
        "recipientId": "3",
        "routingOrder": "3"
      }
    ]
  },
  "documents": [
    {
      "documentId": "1",
      "name": "Loan Estimate",
      "fileExtension": "pdf",
      "documentBase64": "${base64_encoded_content}"
    },
    {
      "documentId": "2",
      "name": "Intent to Proceed",
      "fileExtension": "pdf",
      "documentBase64": "${base64_encoded_content}"
    }
  ]
}
```

### 3.3 DocuSign Connect Webhook

#### Webhook Configuration

```yaml
docusign_connect:
  webhook_url: "https://api.los.example.com/v1/dms/webhooks/docusign"

  event_types:
    - "envelope-sent"
    - "envelope-delivered"
    - "envelope-completed"
    - "envelope-declined"
    - "envelope-voided"
    - "recipient-sent"
    - "recipient-delivered"
    - "recipient-completed"
    - "recipient-declined"
    - "recipient-authenticationfailed"

  security:
    hmac_secret: "${DOCUSIGN_HMAC_SECRET}"
    signature_header: "x-docusign-signature-1"

  retry_configuration:
    max_retries: 5
    retry_delay_minutes: 15
```

#### Webhook Event Payload

```json
{
  "event": "envelope-completed",
  "apiVersion": "v2.1",
  "uri": "/restapi/v2.1/accounts/xxx/envelopes/yyy",
  "retryCount": 0,
  "configurationId": 12345,
  "generatedDateTime": "2025-01-15T16:45:00.0000000Z",
  "data": {
    "accountId": "xxx",
    "userId": "yyy",
    "envelopeId": "envelope-docusign-id",
    "envelopeSummary": {
      "status": "completed",
      "documentsUri": "/envelopes/xxx/documents",
      "recipientsUri": "/envelopes/xxx/recipients",
      "envelopeUri": "/envelopes/xxx",
      "emailSubject": "Please Sign: Initial Disclosures",
      "sentDateTime": "2025-01-15T15:30:00.0000000Z",
      "deliveredDateTime": "2025-01-15T15:31:00.0000000Z",
      "completedDateTime": "2025-01-15T16:45:00.0000000Z",
      "recipients": {
        "signers": [
          {
            "recipientId": "1",
            "email": "john@email.com",
            "name": "John Smith",
            "status": "completed",
            "signedDateTime": "2025-01-15T16:15:00.0000000Z",
            "clientUserId": "borrower-uuid-1"
          },
          {
            "recipientId": "2",
            "email": "jane@email.com",
            "name": "Jane Smith",
            "status": "completed",
            "signedDateTime": "2025-01-15T16:45:00.0000000Z"
          }
        ]
      }
    }
  }
}
```

#### Webhook Processing

```go
func ProcessDocuSignWebhook(event *DocuSignWebhookEvent) error {
    // 1. Verify HMAC signature
    if !verifyHMACSignature(event) {
        return ErrInvalidSignature
    }

    // 2. Find matching envelope
    envelope, err := findEnvelopeByDocuSignId(event.Data.EnvelopeId)
    if err != nil {
        return err
    }

    // 3. Process based on event type
    switch event.Event {
    case "envelope-sent":
        return processEnvelopeSent(envelope, event)
    case "envelope-delivered":
        return processEnvelopeDelivered(envelope, event)
    case "envelope-completed":
        return processEnvelopeCompleted(envelope, event)
    case "envelope-declined":
        return processEnvelopeDeclined(envelope, event)
    case "envelope-voided":
        return processEnvelopeVoided(envelope, event)
    case "recipient-completed":
        return processRecipientCompleted(envelope, event)
    }

    return nil
}

func processEnvelopeCompleted(envelope *EsignEnvelope, event *DocuSignWebhookEvent) error {
    // 1. Update envelope status
    envelope.Status = "completed"
    envelope.CompletedAt = event.Data.EnvelopeSummary.CompletedDateTime

    // 2. Download signed documents
    signedDocs, err := downloadSignedDocuments(envelope.DocuSignEnvelopeId)
    if err != nil {
        return err
    }

    // 3. Store signed documents
    for _, doc := range signedDocs {
        newDoc, err := storeSignedDocument(envelope, doc)
        if err != nil {
            return err
        }

        // 4. Create new version for original document
        if doc.SourceDocumentID != "" {
            createSignedVersion(doc.SourceDocumentID, newDoc.ID)
        }
    }

    // 5. Download certificate of completion
    cert, err := downloadCertificate(envelope.DocuSignEnvelopeId)
    if err != nil {
        return err
    }
    storeCertificate(envelope, cert)

    // 6. Publish event
    publishEvent("document.signed", DocumentSignedEvent{
        EnvelopeID: envelope.ID,
        LoanID:     envelope.LoanID,
        Documents:  signedDocs,
    })

    // 7. Update linked conditions
    updateLinkedConditions(envelope)

    return nil
}
```

### 3.4 Embedded Signing

```go
func GetEmbeddedSigningURL(envelopeID, recipientID string, returnURL string) (*SigningURLResponse, error) {
    recipient, err := getRecipient(envelopeID, recipientID)
    if err != nil {
        return nil, err
    }

    viewRequest := &docusign.RecipientViewRequest{
        AuthenticationMethod: "none",
        ClientUserId:         recipient.ClientUserId,
        Email:                recipient.Email,
        UserName:             recipient.Name,
        ReturnUrl:            returnURL,
    }

    view, err := dsClient.CreateRecipientView(envelopeID, viewRequest)
    if err != nil {
        return nil, err
    }

    return &SigningURLResponse{
        URL:       view.Url,
        ExpiresAt: time.Now().Add(5 * time.Minute),
    }, nil
}
```

---

## 4. Virus Scanning Integration

### 4.1 ClamAV Integration

#### Scan Configuration

```yaml
virus_scanning:
  provider: "clamav"
  mode: "async" # sync or async

  clamav_config:
    host: "clamav-service.internal"
    port: 3310
    timeout_seconds: 60
    max_file_size_mb: 100

  scan_settings:
    scan_on_upload: true
    scan_on_download: false
    quarantine_infected: true
    notify_on_infected: true

  notification:
    security_team_email: "security@los.example.com"
    slack_webhook: "${SLACK_SECURITY_WEBHOOK}"
```

#### Scan Request

```go
type VirusScanRequest struct {
    DocumentID string `json:"document_id"`
    S3Bucket   string `json:"s3_bucket"`
    S3Key      string `json:"s3_key"`
    FileName   string `json:"file_name"`
    FileSize   int64  `json:"file_size"`
    Priority   string `json:"priority"` // normal, high
}

type VirusScanResult struct {
    DocumentID    string    `json:"document_id"`
    Status        string    `json:"status"` // clean, infected, error
    VirusName     string    `json:"virus_name,omitempty"`
    ScanEngine    string    `json:"scan_engine"`
    EngineVersion string    `json:"engine_version"`
    SignatureDate string    `json:"signature_date"`
    ScannedAt     time.Time `json:"scanned_at"`
    ScanTimeMs    int       `json:"scan_time_ms"`
}
```

#### Scan Processing

```go
func ScanDocument(req *VirusScanRequest) (*VirusScanResult, error) {
    // 1. Get file from S3
    file, err := downloadFromS3(req.S3Bucket, req.S3Key)
    if err != nil {
        return nil, err
    }
    defer file.Close()

    // 2. Connect to ClamAV
    conn, err := clamd.NewConnection(clamavHost, clamavPort)
    if err != nil {
        return nil, err
    }
    defer conn.Close()

    // 3. Scan file
    response, err := conn.ScanStream(file, clamd.WithTimeout(60*time.Second))
    if err != nil {
        return &VirusScanResult{
            DocumentID: req.DocumentID,
            Status:     "error",
            ScanEngine: "clamav",
            ScannedAt:  time.Now(),
        }, err
    }

    // 4. Process result
    result := &VirusScanResult{
        DocumentID:    req.DocumentID,
        ScanEngine:    "clamav",
        EngineVersion: response.EngineVersion,
        SignatureDate: response.SignatureDate,
        ScannedAt:     time.Now(),
        ScanTimeMs:    response.ScanTime,
    }

    if response.Infected {
        result.Status = "infected"
        result.VirusName = response.VirusName

        // Quarantine infected file
        quarantineDocument(req)

        // Notify security team
        notifySecurityTeam(req, result)
    } else {
        result.Status = "clean"
    }

    return result, nil
}
```

---

## 5. Events Published

### 5.1 Document Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `document.uploaded` | Document upload completed | Document metadata |
| `document.classified` | Classification completed | Classification result |
| `document.extracted` | Extraction completed | Extraction result |
| `document.reviewed` | Document reviewed | Review decision |
| `document.approved` | Document approved | Approval details |
| `document.rejected` | Document rejected | Rejection reason |
| `document.expired` | Document expired | Expiration details |
| `document.version_created` | New version created | Version details |
| `document.deleted` | Document deleted | Deletion details |
| `document.quarantined` | Document quarantined | Quarantine reason |

### 5.2 eSignature Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `esign.envelope.created` | Envelope created | Envelope details |
| `esign.envelope.sent` | Envelope sent | Send timestamp |
| `esign.envelope.delivered` | All recipients received | Delivery details |
| `esign.envelope.completed` | All signers signed | Completion details |
| `esign.envelope.declined` | Signer declined | Decline reason |
| `esign.envelope.voided` | Envelope voided | Void reason |
| `esign.envelope.expired` | Envelope expired | Expiration details |
| `esign.recipient.signed` | Individual signer completed | Signer details |
| `esign.recipient.declined` | Individual signer declined | Decline details |
| `document.signed` | Signed document stored | Signed doc reference |

### 5.3 Document Request Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `document_request.created` | Request created | Request details |
| `document_request.sent` | Request sent to borrower | Delivery method |
| `document_request.document_received` | Document uploaded for request | Document and item |
| `document_request.completed` | All items received | Completion summary |
| `document_request.expired` | Request expired | Expiration details |
| `document_request.reminder_sent` | Reminder sent | Reminder count |

### 5.4 Event Payload Examples

#### document.uploaded Event

```json
{
  "eventType": "document.uploaded",
  "eventId": "evt-uuid",
  "timestamp": "2025-01-15T15:00:00Z",
  "payload": {
    "documentId": "doc-uuid",
    "documentNumber": "DOC-2025-000123",
    "loanId": "loan-uuid",
    "loanNumber": "2025-001234",
    "borrowerId": "borrower-uuid",
    "fileName": "paystub_january.pdf",
    "fileSize": 125000,
    "mimeType": "application/pdf",
    "source": "borrower_portal",
    "documentTypeId": null,
    "status": "processing",
    "uploadedBy": {
      "type": "borrower",
      "id": "borrower-uuid",
      "name": "John Smith"
    }
  },
  "metadata": {
    "tenantId": "tenant-uuid",
    "correlationId": "req-uuid"
  }
}
```

#### document.classified Event

```json
{
  "eventType": "document.classified",
  "eventId": "evt-uuid",
  "timestamp": "2025-01-15T15:05:00Z",
  "payload": {
    "documentId": "doc-uuid",
    "documentNumber": "DOC-2025-000123",
    "loanId": "loan-uuid",
    "classification": {
      "documentTypeId": "type-uuid",
      "documentTypeName": "Pay Stub",
      "categoryId": "cat-uuid",
      "categoryName": "Income Documentation",
      "confidence": 0.95,
      "method": "ai_auto"
    },
    "requiresReview": false,
    "extractionTriggered": true
  },
  "metadata": {
    "tenantId": "tenant-uuid",
    "modelVersion": "3.2.1"
  }
}
```

#### esign.envelope.completed Event

```json
{
  "eventType": "esign.envelope.completed",
  "eventId": "evt-uuid",
  "timestamp": "2025-01-15T16:45:00Z",
  "payload": {
    "envelopeId": "envelope-uuid",
    "docusignEnvelopeId": "xxx-xxx-xxx",
    "loanId": "loan-uuid",
    "loanNumber": "2025-001234",
    "envelopeName": "Initial Disclosure Package",
    "sentAt": "2025-01-15T15:30:00Z",
    "completedAt": "2025-01-15T16:45:00Z",
    "recipients": [
      {
        "id": "recipient-uuid-1",
        "name": "John Smith",
        "email": "john@email.com",
        "type": "signer",
        "signedAt": "2025-01-15T16:15:00Z"
      },
      {
        "id": "recipient-uuid-2",
        "name": "Jane Smith",
        "email": "jane@email.com",
        "type": "signer",
        "signedAt": "2025-01-15T16:45:00Z"
      }
    ],
    "signedDocuments": [
      {
        "documentId": "signed-doc-uuid-1",
        "documentName": "Loan Estimate - Signed",
        "originalDocumentId": "doc-uuid-1"
      },
      {
        "documentId": "signed-doc-uuid-2",
        "documentName": "Intent to Proceed - Signed",
        "originalDocumentId": "doc-uuid-2"
      }
    ]
  },
  "metadata": {
    "tenantId": "tenant-uuid"
  }
}
```

---

## 6. Integration Health Monitoring

### 6.1 Health Check Endpoints

```yaml
health_checks:
  s3:
    endpoint: "/health/s3"
    check: "head_bucket"
    timeout_ms: 5000
    critical: true

  docusign:
    endpoint: "/health/docusign"
    check: "get_account_info"
    timeout_ms: 10000
    critical: true

  classification_service:
    endpoint: "/health/classification"
    check: "health_endpoint"
    timeout_ms: 5000
    critical: false

  extraction_service:
    endpoint: "/health/extraction"
    check: "health_endpoint"
    timeout_ms: 5000
    critical: false

  virus_scanner:
    endpoint: "/health/virus-scanner"
    check: "ping"
    timeout_ms: 3000
    critical: true
```

### 6.2 Integration Metrics

```yaml
metrics:
  s3:
    - name: "s3.upload.latency"
      type: histogram
    - name: "s3.download.latency"
      type: histogram
    - name: "s3.upload.errors"
      type: counter
    - name: "s3.upload.bytes"
      type: counter

  docusign:
    - name: "docusign.envelope.created"
      type: counter
    - name: "docusign.envelope.completed"
      type: counter
    - name: "docusign.api.latency"
      type: histogram
    - name: "docusign.api.errors"
      type: counter
    - name: "docusign.webhook.received"
      type: counter

  classification:
    - name: "classification.requests"
      type: counter
    - name: "classification.latency"
      type: histogram
    - name: "classification.confidence.avg"
      type: gauge
    - name: "classification.manual_review_rate"
      type: gauge

  extraction:
    - name: "extraction.requests"
      type: counter
    - name: "extraction.latency"
      type: histogram
    - name: "extraction.confidence.avg"
      type: gauge
    - name: "extraction.fields_per_document"
      type: histogram

  virus_scan:
    - name: "virus_scan.requests"
      type: counter
    - name: "virus_scan.latency"
      type: histogram
    - name: "virus_scan.infected"
      type: counter
    - name: "virus_scan.errors"
      type: counter
```

---

## 7. Integration Error Handling

### 7.1 S3 Errors

| Error | Retry | Fallback |
|-------|-------|----------|
| NoSuchBucket | No | Alert, fail operation |
| AccessDenied | No | Alert, fail operation |
| SlowDown | Yes, exponential backoff | Queue for retry |
| InternalError | Yes, 3 attempts | Alert if persistent |
| ServiceUnavailable | Yes, exponential backoff | Circuit breaker |

### 7.2 DocuSign Errors

| Error | Retry | Fallback |
|-------|-------|----------|
| INVALID_REQUEST_BODY | No | Return validation error |
| ENVELOPE_NOT_COMPLETE | No | Check status, update locally |
| ENVELOPE_VOIDED | No | Update local status |
| USER_NOT_AUTHORIZED | No | Check permissions |
| SERVICE_UNAVAILABLE | Yes, 3 attempts | Queue for retry |

### 7.3 ML Service Errors

| Error | Retry | Fallback |
|-------|-------|----------|
| MODEL_NOT_AVAILABLE | Yes, 2 attempts | Manual classification queue |
| EXTRACTION_FAILED | Yes, 2 attempts | Manual extraction queue |
| LOW_CONFIDENCE | No | Human review queue |
| TIMEOUT | Yes, 1 attempt | Queue for retry |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
