# Module 06: Document Management System (DMS) - Security Specification

## Overview

This document defines the security requirements, controls, and compliance mappings for the Document Management System module. It covers data classification, encryption requirements, access controls, audit logging, PII handling, and document-specific security considerations.

---

## 1. Data Classification

### 1.1 Classification Levels

| Level | Description | Handling Requirements |
|-------|-------------|----------------------|
| **Public** | Non-sensitive, can be freely shared | No special handling |
| **Internal** | Business data, limited distribution | Access control required |
| **Confidential** | Sensitive business data | Encryption at rest, access logging |
| **Restricted** | PII, financial data, legal documents | Encryption at rest and in transit, strict access control, full audit logging |

### 1.2 DMS Data Classification Matrix

#### Documents Table

| Field | Classification | PII | Sensitive | Encryption | Masking |
|-------|----------------|-----|-----------|------------|---------|
| `id` | Internal | No | No | No | No |
| `document_number` | Internal | No | No | No | No |
| `file_name` | Confidential | Possible* | No | No | No |
| `original_file_name` | Confidential | Possible* | No | No | No |
| `title` | Confidential | Possible* | No | No | No |
| `description` | Confidential | Possible* | No | No | No |
| `s3_bucket` | Internal | No | Yes | No | No |
| `s3_key` | Confidential | No | Yes | No | Partial |
| `file_size_bytes` | Internal | No | No | No | No |
| `mime_type` | Internal | No | No | No | No |
| `source` | Internal | No | No | No | No |
| `source_details` | Confidential | Possible | Yes | Yes | Yes |

*File names and titles may contain PII if borrowers include their names.

#### Document Contents (S3)

| Content Type | Classification | PII | Encryption | Access Control |
|--------------|----------------|-----|------------|----------------|
| Income documents | Restricted | Yes | SSE-KMS | Strict |
| Asset documents | Restricted | Yes | SSE-KMS | Strict |
| Identity documents | Restricted | Yes (High) | SSE-KMS | Very Strict |
| Tax returns | Restricted | Yes (High) | SSE-KMS | Very Strict |
| Credit reports | Restricted | Yes (High) | SSE-KMS | Very Strict |
| Loan applications | Restricted | Yes | SSE-KMS | Strict |
| Disclosures | Confidential | Yes | SSE-KMS | Standard |
| Title documents | Restricted | Yes | SSE-KMS | Strict |
| Closing documents | Restricted | Yes | SSE-KMS | Strict |

#### Document Extractions Table

| Field | Classification | PII | Sensitive | Encryption | Masking |
|-------|----------------|-----|-----------|------------|---------|
| `id` | Internal | No | No | No | No |
| `raw_text` | Restricted | Yes | Yes | Yes | Yes |
| `extracted_data` | Restricted | Yes | Yes | Yes | Yes |
| `raw_ocr_result` | Restricted | Yes | Yes | Yes | Yes |

#### eSign Tables

| Field | Classification | PII | Sensitive | Encryption | Masking |
|-------|----------------|-----|-----------|------------|---------|
| `esign_recipients.email` | Restricted | Yes | Yes | No | Partial |
| `esign_recipients.name` | Restricted | Yes | No | No | Partial |
| `esign_recipients.phone_number` | Restricted | Yes | Yes | Yes | Full |
| `esign_recipients.access_code` | Restricted | No | Yes | Yes | Full |
| `esign_recipients.signed_ip_address` | Confidential | Yes | No | No | Partial |

#### Document Requests Table

| Field | Classification | PII | Sensitive | Encryption | Masking |
|-------|----------------|-----|-----------|------------|---------|
| `delivery_email` | Restricted | Yes | Yes | No | Partial |
| `delivery_phone` | Restricted | Yes | Yes | Yes | Full |
| `portal_access_code` | Restricted | No | Yes | Yes | Full |
| `portal_link` | Confidential | No | Yes | No | Partial |

### 1.3 PII Inventory

**Personally Identifiable Information (PII) in DMS Module:**

| Data Element | Location | Legal Basis | Retention |
|--------------|----------|-------------|-----------|
| Document contents | S3 buckets | Contract, Legal obligation | Per retention policy (7+ years) |
| Extracted SSN | document_extractions | Contract, Legal obligation | Loan lifetime + 7 years |
| Borrower names | Multiple tables | Contract | Loan lifetime + 7 years |
| Email addresses | esign_recipients, document_requests | Contract | Loan lifetime + 7 years |
| Phone numbers | esign_recipients, document_requests | Contract, Consent | Loan lifetime + 7 years |
| IP addresses | esign_recipients, document_audit_log | Legitimate Interest | 7 years |
| Signatures | Signed documents (S3) | Contract, Legal | Loan lifetime + 7 years |

---

## 2. Encryption Requirements

### 2.1 Encryption at Rest

#### S3 Document Storage

```yaml
s3_encryption:
  default_encryption:
    type: "SSE-KMS"
    kms_key_id: "alias/los-document-key"
    algorithm: "aws:kms"

  bucket_policy:
    enforce_encryption: true
    deny_unencrypted_uploads: true

  key_configuration:
    key_type: "symmetric"
    key_spec: "SYMMETRIC_DEFAULT"  # AES-256-GCM
    key_rotation: "annual"
    key_policy: "tenant_isolated"
```

#### Database Column Encryption

```yaml
column_encryption:
  algorithm: "AES-256-GCM"
  key_management: "AWS KMS"

  encrypted_columns:
    document_extractions:
      - raw_text
      - raw_ocr_result
      - extracted_data

    esign_recipients:
      - phone_number
      - access_code

    document_requests:
      - delivery_phone
      - portal_access_code

    documents:
      - source_details  # When containing sensitive data
```

#### Encryption Key Hierarchy

```
Master Key (AWS KMS CMK)
├── Tenant Document KEK (Key Encryption Key)
│   ├── Document DEK (Data Encryption Key) - per document
│   └── Extraction DEK - per extraction record
├── Tenant eSign KEK
│   └── Recipient DEK - per sensitive field
└── Tenant Request KEK
    └── Access Code DEK - per request
```

### 2.2 Encryption in Transit

#### TLS Configuration

```yaml
tls:
  min_version: "TLS 1.2"
  preferred_version: "TLS 1.3"
  cipher_suites:
    - "TLS_AES_256_GCM_SHA384"
    - "TLS_CHACHA20_POLY1305_SHA256"
    - "TLS_AES_128_GCM_SHA256"
    - "ECDHE-RSA-AES256-GCM-SHA384"
    - "ECDHE-RSA-AES128-GCM-SHA256"
  certificate_validation: "strict"
  hsts:
    enabled: true
    max_age: 31536000
    include_subdomains: true
    preload: true
```

#### S3 Transfer Encryption

```yaml
s3_transfer:
  enforce_ssl: true
  minimum_tls_version: "TLS 1.2"

  bucket_policy: |
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "DenyNonSSLRequests",
          "Effect": "Deny",
          "Principal": "*",
          "Action": "s3:*",
          "Resource": [
            "arn:aws:s3:::${bucket}",
            "arn:aws:s3:::${bucket}/*"
          ],
          "Condition": {
            "Bool": {
              "aws:SecureTransport": "false"
            }
          }
        }
      ]
    }
```

### 2.3 Hashing Algorithms

| Use Case | Algorithm | Parameters |
|----------|-----------|------------|
| Document file hash | SHA-256 | N/A |
| Document integrity | SHA-256 | N/A |
| Version hash | SHA-256 | N/A |
| Duplicate detection | SHA-256 | N/A |
| Access code generation | CSPRNG | 6 alphanumeric |
| Portal link tokens | CSPRNG + SHA-256 | 32 bytes |

---

## 3. Access Control Matrix

### 3.1 Role-Permission Matrix

#### Document Management Permissions

| Permission | Super Admin | Tenant Admin | Processor | LO | Underwriter | Borrower | API Key |
|------------|:-----------:|:------------:|:---------:|:--:|:-----------:|:--------:|:-------:|
| documents:create | Y | Y | Y | Y | Y | P* | C |
| documents:read | Y | Y | Y | Y | Y | P | C |
| documents:update | Y | Y | Y | Y | Y | N | C |
| documents:delete | Y | Y | N | N | N | N | N |
| documents:download | Y | Y | Y | Y | Y | P | C |
| documents:classify | Y | Y | Y | N | Y | N | C |
| documents:extract | Y | Y | Y | N | Y | N | C |
| documents:version_download | Y | Y | Y | Y | Y | N | C |
| documents:override_expiration | Y | Y | N | N | Y | N | N |

*P = Partial (own documents for their loan only)
*C = Configurable via API key scopes

#### eSignature Permissions

| Permission | Super Admin | Tenant Admin | Processor | LO | Underwriter | Borrower | API Key |
|------------|:-----------:|:------------:|:---------:|:--:|:-----------:|:--------:|:-------:|
| esign:create | Y | Y | Y | Y | N | N | C |
| esign:read | Y | Y | Y | Y | Y | P | C |
| esign:send | Y | Y | Y | Y | N | N | C |
| esign:void | Y | Y | Y | N | N | N | N |
| esign:download | Y | Y | Y | Y | Y | P | C |
| esign:sign | N | N | N | N | N | Y | N |

#### Stacking Order Permissions

| Permission | Super Admin | Tenant Admin | Processor | LO | Underwriter | API Key |
|------------|:-----------:|:------------:|:---------:|:--:|:-----------:|:-------:|
| stacking_orders:read | Y | Y | Y | Y | Y | C |
| stacking_orders:create | Y | Y | N | N | N | N |
| stacking_orders:update | Y | Y | N | N | N | N |
| stacking_orders:apply | Y | Y | Y | Y | Y | C |
| stacking_orders:waive | Y | Y | N | N | Y | N |

#### Document Request Permissions

| Permission | Super Admin | Tenant Admin | Processor | LO | Underwriter | Borrower | API Key |
|------------|:-----------:|:------------:|:---------:|:--:|:-----------:|:--------:|:-------:|
| document_requests:create | Y | Y | Y | Y | Y | N | C |
| document_requests:read | Y | Y | Y | Y | Y | P | C |
| document_requests:send | Y | Y | Y | Y | Y | N | C |
| document_requests:update | Y | Y | Y | Y | Y | N | C |
| document_requests:upload | N | N | N | N | N | Y | N |

#### Review Queue Permissions

| Permission | Super Admin | Tenant Admin | Processor | LO | Underwriter | API Key |
|------------|:-----------:|:------------:|:---------:|:--:|:-----------:|:-------:|
| review_queue:read | Y | Y | Y | N | Y | C |
| review_queue:claim | Y | Y | Y | N | Y | N |
| review_queue:assign | Y | Y | Y | N | N | N |
| review_queue:complete | Y | Y | Y | N | Y | N |
| review_queue:escalate | Y | Y | Y | N | Y | N |

### 3.2 Loan-Based Access Control

**Rule AC-001: Document Access is Loan-Scoped**
```
Users can only access documents where:
  1. Document is on a loan they have access to, OR
  2. User has tenant-wide document access permission, OR
  3. User is a borrower on the associated loan

Loan access determined by:
  - Loan assignment (assigned processor, LO, UW)
  - Team membership
  - Branch/region access
  - Role-based loan pool access
```

**Rule AC-002: Borrower Document Access**
```
Borrowers can access documents where:
  - They are a borrower on the loan
  - Document is marked as borrower-viewable
  - Document is not in 'deleted' or 'quarantined' status

Borrowers can upload documents where:
  - Active document request exists for them
  - Loan status allows document uploads
  - Document type allows borrower upload
```

### 3.3 API Access Controls

**Endpoint Authorization Matrix:**

| Endpoint | Auth Method | Required Permission | Rate Limit |
|----------|-------------|---------------------|------------|
| `POST /dms/documents/upload-url` | Bearer JWT | documents:create | 50/min |
| `POST /dms/documents` | Bearer JWT | documents:create | 50/min |
| `GET /dms/documents` | Bearer JWT | documents:read | 1000/min |
| `GET /dms/documents/{id}` | Bearer JWT | documents:read | 1000/min |
| `GET /dms/documents/{id}/download` | Bearer JWT | documents:download | 200/min |
| `DELETE /dms/documents/{id}` | Bearer JWT + MFA | documents:delete | 10/min |
| `POST /dms/esign/envelopes` | Bearer JWT | esign:create | 50/min |
| `POST /dms/esign/envelopes/{id}/send` | Bearer JWT | esign:send | 50/min |
| `POST /dms/esign/envelopes/{id}/void` | Bearer JWT + MFA | esign:void | 10/min |
| `GET /dms/audit-log` | Bearer JWT | audit_log:read | 100/min |

---

## 4. Audit Logging Requirements

### 4.1 Audit Event Categories

| Category | Retention | Storage | Search | Critical |
|----------|-----------|---------|--------|----------|
| Document Upload | 7 years | Cold after 1 year | Full text | No |
| Document Download | 7 years | Cold after 1 year | Full text | Yes |
| Document View | 90 days | Hot | Indexed | No |
| Document Delete | 7 years | Hot | Full text | Yes |
| Classification | 7 years | Cold after 1 year | Indexed | No |
| Extraction | 7 years | Cold after 1 year | Indexed | No |
| eSign Operations | 7 years | Hot | Full text | Yes |
| Access Denied | 7 years | Hot | Full text | Yes |
| Security Events | 7 years | Hot | Full text | Yes |

### 4.2 Mandatory Audit Events

**Document Events:**

| Event | Trigger | Severity | Alert |
|-------|---------|----------|-------|
| `document.uploaded` | Document uploaded | Info | No |
| `document.downloaded` | Document downloaded | Info | After 10+ in hour |
| `document.viewed` | Document viewed/previewed | Info | No |
| `document.deleted` | Document deleted | High | Yes |
| `document.bulk_download` | Multiple documents downloaded | High | Yes |
| `document.access_denied` | Access attempt denied | Warning | After 3 attempts |
| `document.quarantined` | Virus detected | Critical | Yes |
| `document.pii_accessed` | SSN/TIN document accessed | High | If unusual pattern |

**eSign Events:**

| Event | Trigger | Severity | Alert |
|-------|---------|----------|-------|
| `esign.envelope_created` | Envelope created | Info | No |
| `esign.envelope_sent` | Envelope sent for signing | Info | No |
| `esign.envelope_signed` | Document signed | Info | No |
| `esign.envelope_completed` | All signatures complete | Info | No |
| `esign.envelope_declined` | Signer declined | Warning | Yes |
| `esign.envelope_voided` | Envelope voided | High | Yes |
| `esign.authentication_failed` | Signer auth failed | Warning | After 3 attempts |

**Security Events:**

| Event | Trigger | Severity | Alert |
|-------|---------|----------|-------|
| `security.virus_detected` | Infected file found | Critical | Immediate |
| `security.suspicious_download` | Unusual download pattern | High | Yes |
| `security.bulk_access` | Mass document access | High | Yes |
| `security.after_hours_access` | Access outside business hours | Warning | Configurable |
| `security.export_large_dataset` | Large data export | High | Yes |

### 4.3 Audit Log Content

**Document Audit Entry Schema:**

```json
{
  "event_id": "uuid",
  "event_type": "document.downloaded",
  "event_category": "download",
  "timestamp": "2025-01-15T15:30:00Z",
  "tenant_id": "tenant-uuid",
  "actor": {
    "id": "user-uuid",
    "type": "user",
    "email": "processor@lender.com",
    "ip_address": "192.168.1.100",
    "user_agent": "Mozilla/5.0...",
    "session_id": "session-uuid"
  },
  "resource": {
    "type": "document",
    "id": "doc-uuid",
    "document_number": "DOC-2025-000123",
    "document_type": "Pay Stub",
    "loan_id": "loan-uuid",
    "loan_number": "2025-001234"
  },
  "action": {
    "name": "download",
    "result": "success",
    "details": {
      "version_number": 1,
      "file_size": 125000,
      "download_method": "presigned_url"
    }
  },
  "context": {
    "request_id": "req-uuid",
    "correlation_id": "corr-uuid",
    "source_ip": "192.168.1.100",
    "geo_location": {
      "country": "US",
      "region": "CA",
      "city": "San Francisco"
    }
  }
}
```

### 4.4 Audit Log Protection

**Tamper Protection:**

```sql
-- Audit log table immutability
REVOKE UPDATE, DELETE ON document_audit_log FROM ALL;
GRANT INSERT ON document_audit_log TO dms_audit_writer;

-- Prevent any modification
CREATE RULE document_audit_log_no_update AS ON UPDATE TO document_audit_log DO INSTEAD NOTHING;
CREATE RULE document_audit_log_no_delete AS ON DELETE TO document_audit_log DO INSTEAD NOTHING;
```

**Audit Log Integrity:**

```yaml
audit_integrity:
  hash_chain: true
  algorithm: "SHA-256"
  verification_frequency: "daily"

  hash_calculation: |
    current_hash = SHA256(
      previous_hash +
      event_id +
      timestamp +
      event_type +
      actor_id +
      resource_id +
      action_result
    )
```

---

## 5. PII Protection in Documents

### 5.1 PII Identification in Documents

**Common PII in Mortgage Documents:**

| Document Type | PII Fields | Sensitivity |
|---------------|------------|-------------|
| Tax Returns | SSN, Income, Address, DOB | Very High |
| W-2 Forms | SSN, Employer EIN, Income | Very High |
| Bank Statements | Account Numbers, Balances | High |
| Pay Stubs | SSN, Income, Employer | High |
| Credit Reports | SSN, Credit Accounts, Scores | Very High |
| Driver's License | DL#, DOB, Address, Photo | Very High |
| Passport | Passport#, DOB, Photo, Nationality | Very High |
| Loan Application | SSN, DOB, Income, Assets, Employment | Very High |

### 5.2 PII Handling Rules

**Rule PII-001: Extraction and Storage**
```
When extracting PII from documents:
  1. Encrypt extracted PII fields immediately
  2. Use tenant-specific encryption keys
  3. Store only necessary fields
  4. Apply data minimization principles
  5. Never log full SSN/TIN values

SSN Handling:
  - Extract and encrypt full SSN for verification
  - Display only last 4 digits (XXX-XX-1234)
  - Audit all full SSN access
  - Require additional authentication for full access
```

**Rule PII-002: Document Redaction**
```
Redaction capabilities:
  1. System can create redacted versions
  2. Original maintained in restricted access
  3. Redacted version for general use
  4. Redaction is permanent (new version created)

Redaction types:
  - SSN/TIN: Replace with XXX-XX-XXXX
  - Account numbers: Replace with last 4 digits
  - DOB: Replace with XX/XX/XXXX
  - Custom: Black box overlay
```

**Rule PII-003: Display Masking**
```
Masking in UI and API responses:

| Field | Display Format | Full Access Requires |
|-------|----------------|---------------------|
| SSN | XXX-XX-1234 | PII access + MFA |
| Account Number | ****1234 | PII access |
| DOB | **/**/1985 | PII access |
| Email | j***@e***.com | Standard access |
| Phone | (***) ***-1234 | Standard access |
| Address | Partial (city/state only) | Standard access |
```

### 5.3 PII Access Controls

**Rule PII-004: PII Access Levels**
```
Level 1 - Masked: Default view
  - See existence of PII
  - See masked/partial values
  - No MFA required

Level 2 - Full View: Elevated access
  - See full PII values
  - Requires PII access permission
  - Requires MFA step-up
  - All access logged

Level 3 - Export: Restricted
  - Export documents with PII
  - Requires PII export permission
  - Requires supervisor approval
  - All exports logged and tracked
```

---

## 6. Document-Specific Security Controls

### 6.1 Virus Scanning

**Control VS-001: Mandatory Scanning**
```yaml
virus_scanning:
  enabled: true
  mandatory: true
  scan_timing: "before_processing"

  quarantine:
    enabled: true
    bucket: "los-documents-quarantine"
    retention_days: 90

  notification:
    on_infected:
      - security_team
      - uploader
      - loan_processor
    severity: "critical"
```

**Control VS-002: Quarantine Procedures**
```
When malware detected:
  1. Immediately move to quarantine bucket
  2. Remove all access permissions
  3. Alert security team (immediate)
  4. Alert document uploader (immediate)
  5. Log security event with full details
  6. Delete from primary storage
  7. Investigate source of infection
  8. Retain quarantined file for 90 days for analysis
```

### 6.2 Content Validation

**Control CV-001: File Type Validation**
```
Validation steps:
  1. Check file extension
  2. Validate MIME type header
  3. Inspect file magic bytes
  4. Ensure extension matches actual content
  5. Reject mismatched files

Reject if:
  - Extension doesn't match content
  - Contains embedded executables
  - Contains active content (macros, scripts)
  - Password protected (except certain types)
```

**Control CV-002: Content Inspection**
```
Additional content checks:
  - PDF: Check for embedded JavaScript
  - Images: Validate image headers
  - Office docs: Scan for macros
  - Archives: Not allowed (must be extracted)

Suspicious content handling:
  - Flag for manual review
  - Don't process automatically
  - Notify security team
```

### 6.3 Document Download Security

**Control DD-001: Pre-Signed URL Security**
```
Pre-signed URL configuration:
  - Default expiration: 1 hour
  - Maximum expiration: 24 hours
  - Single use: Yes (for sensitive documents)
  - IP restriction: Optional (enterprise feature)

Security headers on download:
  - Content-Disposition: attachment
  - X-Content-Type-Options: nosniff
  - Cache-Control: no-store
```

**Control DD-002: Bulk Download Protection**
```
Bulk download limits:
  - Maximum 50 documents per request
  - Maximum 500 MB per request
  - Rate limit: 100 documents per hour per user
  - Require justification for bulk downloads

Monitoring:
  - Alert on downloads > 20 documents
  - Alert on downloads > 100 MB
  - Alert on unusual download patterns
```

### 6.4 Document Retention and Destruction

**Control DR-001: Secure Deletion**
```
Document deletion process:
  1. Soft delete in database (immediate)
  2. Remove from active indexes
  3. Block all access
  4. Schedule S3 object deletion
  5. Execute S3 deletion after retention period
  6. Verify deletion completion
  7. Maintain audit record (permanent)

S3 deletion:
  - Use versioned delete
  - Delete all versions
  - Verify deletion markers
  - Audit log deletion event
```

**Control DR-002: Legal Hold**
```
Legal hold implementation:
  - Suspend all deletion operations
  - Tag documents with hold status
  - Track hold reason and requestor
  - Require explicit release
  - Maintain chain of custody
  - Document hold in audit log
```

---

## 7. eSignature Security

### 7.1 DocuSign Security Configuration

**Control ES-001: Authentication Methods**
```yaml
esign_authentication:
  available_methods:
    - name: "none"
      description: "Email verification only"
      use_case: "Standard disclosures"

    - name: "access_code"
      description: "Unique code sent separately"
      use_case: "Sensitive documents"
      code_length: 6
      code_delivery: "sms_or_email"

    - name: "sms"
      description: "SMS verification code"
      use_case: "Identity verification"

    - name: "phone"
      description: "Phone call verification"
      use_case: "High-security documents"

    - name: "id_verification"
      description: "Government ID verification"
      use_case: "Remote notarization, high-value transactions"

    - name: "knowledge_based"
      description: "KBA questions"
      use_case: "Identity verification"

  default_by_document_type:
    initial_disclosures: "none"
    closing_documents: "sms"
    identity_verification: "id_verification"
```

**Control ES-002: Envelope Security**
```yaml
envelope_security:
  enforce_encryption: true
  require_recipient_authentication: true

  expiration:
    default_days: 30
    max_days: 180
    warn_before_expiration: [7, 3, 1]

  access_control:
    restrict_by_ip: false  # Enterprise option
    restrict_by_time: false  # Enterprise option
    require_mfa_for_void: true
```

### 7.2 Signature Verification

**Control ES-003: Signature Integrity**
```
DocuSign provides:
  - Digital signature on PDF (PKI-based)
  - Certificate of Completion
  - Audit trail with:
    - IP address of signer
    - Timestamp (with timezone)
    - Authentication method used
    - Device information

Storage:
  - Store signed PDF with embedded signature
  - Store Certificate of Completion separately
  - Maintain link to original unsigned document
```

**Control ES-004: Webhook Security**
```yaml
webhook_security:
  signature_verification:
    enabled: true
    algorithm: "HMAC-SHA256"
    header: "x-docusign-signature-1"
    secret_rotation: "quarterly"

  replay_prevention:
    timestamp_tolerance_seconds: 300
    dedupe_by_event_id: true

  network_security:
    allowed_ips: "${DOCUSIGN_IP_RANGES}"
    tls_required: true
```

---

## 8. Borrower Portal Security

### 8.1 Portal Access Controls

**Control BP-001: Access Authentication**
```yaml
portal_access:
  authentication_methods:
    - link_with_code:
        description: "Unique link with access code"
        link_expiration: "30_days"
        code_length: 6
        code_attempts: 5
        lockout_duration: "30_minutes"

    - sso:
        description: "SSO via borrower account"
        providers: ["auth0"]
        mfa_required: false

  session:
    idle_timeout_minutes: 30
    absolute_timeout_hours: 24
    concurrent_sessions: 1
```

**Control BP-002: Upload Restrictions**
```yaml
borrower_uploads:
  file_restrictions:
    max_size_mb: 10
    allowed_types:
      - "application/pdf"
      - "image/jpeg"
      - "image/png"
    prohibited_types:
      - "application/x-executable"
      - "application/x-msdownload"

  rate_limits:
    files_per_hour: 20
    files_per_day: 50
    total_size_per_day_mb: 100

  validation:
    virus_scan: required
    content_validation: required
```

---

## 9. SOC 2 Control Mappings

### 9.1 Trust Service Criteria Mapping

#### CC6: Logical and Physical Access Controls

| TSC | Control | DMS Implementation | Evidence |
|-----|---------|-------------------|----------|
| CC6.1 | Logical access security | RBAC, loan-based access | Role configurations |
| CC6.2 | Access provisioning | Permission-based upload/download | Access logs |
| CC6.3 | Access removal | Session revocation, access deprovisioning | Audit logs |
| CC6.6 | Transmission protection | TLS 1.2+, S3 encryption | TLS configuration |
| CC6.7 | Data encryption | SSE-KMS for all documents | Encryption configuration |

#### CC7: System Operations

| TSC | Control | DMS Implementation | Evidence |
|-----|---------|-------------------|----------|
| CC7.1 | Malware protection | Virus scanning on upload | Scan logs |
| CC7.2 | Security monitoring | Document access monitoring | Audit logs, alerts |
| CC7.3 | Incident detection | Anomaly detection on access patterns | Alert configurations |

### 9.2 DMS-Specific SOC 2 Controls

| Control ID | Description | Implementation | Testing |
|------------|-------------|----------------|---------|
| DMS-SOC-001 | Document encryption at rest | SSE-KMS on S3 | Configuration review |
| DMS-SOC-002 | Document encryption in transit | TLS 1.2+ | SSL scan |
| DMS-SOC-003 | Virus scanning | ClamAV integration | Scan log review |
| DMS-SOC-004 | Access logging | Full audit trail | Log sample review |
| DMS-SOC-005 | Document retention | Automated retention | Policy review |
| DMS-SOC-006 | Secure deletion | Verified S3 deletion | Deletion audit |
| DMS-SOC-007 | PII protection | Encryption, masking | Access test |
| DMS-SOC-008 | eSign security | DocuSign integration | Configuration review |
| DMS-SOC-009 | Borrower portal security | Auth, rate limits | Penetration test |
| DMS-SOC-010 | Document integrity | Hash verification | Integrity check |

---

## 10. Compliance Requirements

### 10.1 Regulatory Compliance

**GLBA (Gramm-Leach-Bliley Act):**
- Protect NPI (Nonpublic Personal Information)
- Implement safeguards for customer data
- Audit access to customer documents

**ECOA (Equal Credit Opportunity Act):**
- Retain loan documents for 25 months (denied apps)
- Protect demographic information

**TRID (TILA-RESPA Integrated Disclosures):**
- Secure delivery of disclosures
- Maintain eSign audit trails
- Timestamp verification

**State Privacy Laws:**
- CCPA compliance for California residents
- Right to access/delete (within retention limits)

### 10.2 Document Retention Requirements

| Document Type | Regulatory Minimum | LOS Default |
|---------------|-------------------|-------------|
| Closed loan documents | 7 years | 10 years |
| Denied applications | 25 months | 3 years |
| Adverse action notices | 25 months | 3 years |
| HMDA data | 3 years | 7 years |
| eSign audit trails | 7 years | 10 years |
| Access logs | 7 years | 7 years |

---

## 11. Security Incident Response

### 11.1 Document-Related Incidents

**Incident: Malware Detected**
```
Severity: Critical
Response Time: Immediate

Response Steps:
1. Quarantine document immediately
2. Block access to loan documents
3. Alert security team
4. Identify upload source
5. Scan related documents
6. Notify affected parties
7. Document in incident log
8. Root cause analysis
```

**Incident: Unauthorized Document Access**
```
Severity: High
Response Time: 15 minutes

Response Steps:
1. Identify accessed documents
2. Verify access legitimacy
3. If unauthorized:
   a. Revoke user access
   b. Terminate user sessions
   c. Alert security team
   d. Preserve audit logs
4. Assess data exposure
5. Notify compliance if PII accessed
6. Document incident
```

**Incident: Document Data Breach**
```
Severity: Critical
Response Time: Immediate

Response Steps:
1. Contain the breach
2. Preserve evidence
3. Assess scope of exposure
4. Notify legal/compliance
5. Prepare breach notification if required
6. Implement remediation
7. Post-incident review
```

---

## 12. Security Checklist

### 12.1 Pre-Deployment Security Checklist

- [ ] S3 bucket encryption configured (SSE-KMS)
- [ ] S3 bucket policy enforces encryption
- [ ] TLS configuration verified (1.2+)
- [ ] Virus scanning service operational
- [ ] All document endpoints authenticated
- [ ] RBAC permissions configured
- [ ] Loan-based access control tested
- [ ] PII masking implemented
- [ ] Audit logging operational
- [ ] Pre-signed URL security configured
- [ ] eSign webhook signature verification enabled
- [ ] Borrower portal security configured
- [ ] Rate limiting configured
- [ ] File type validation implemented
- [ ] Content inspection enabled
- [ ] Quarantine bucket configured
- [ ] Retention policies configured

### 12.2 Ongoing Security Checklist (Monthly)

- [ ] Review document access patterns
- [ ] Review virus scan reports
- [ ] Verify encryption key rotation
- [ ] Audit privileged access to documents
- [ ] Review bulk download reports
- [ ] Test document deletion process
- [ ] Verify audit log integrity
- [ ] Review eSign security events
- [ ] Test incident response procedures

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
