# Module 02: Loan Application & Point of Sale (POS) - Integrations

## Overview

This document defines all external service integrations required for the Loan Application module, including asset verification (Plaid), address verification, soft credit pulls, document management, and event publishing.

---

## 1. Plaid Integration (Asset Verification)

### 1.1 Integration Overview

```yaml
integration:
  name: "Plaid"
  purpose: "Automated asset and income verification"
  products_used:
    - auth # Bank account verification
    - transactions # Transaction history
    - assets # Asset reports
    - income # Income verification
    - identity # Identity verification
  api_version: "2020-09-14"
  environments:
    sandbox: "https://sandbox.plaid.com"
    development: "https://development.plaid.com"
    production: "https://production.plaid.com"
```

### 1.2 Link Token Creation

**Internal Service Call:**
```yaml
endpoint: POST /integrations/plaid/link-token
purpose: "Create Plaid Link token for borrower"

request:
  application_id: "uuid"
  borrower_id: "uuid"
  products: ["auth", "transactions", "assets"]
  redirect_uri: "https://pos.company.com/plaid/callback"
  webhook_url: "https://api.los.company.com/webhooks/plaid"

internal_plaid_call:
  endpoint: POST /link/token/create
  body:
    client_id: "${PLAID_CLIENT_ID}"
    secret: "${PLAID_SECRET}"
    client_name: "LOS Application"
    user:
      client_user_id: "${borrower_id}"
      email_address: "${borrower_email}"
      phone_number: "${borrower_phone}"
    products: ["auth", "transactions", "assets"]
    country_codes: ["US"]
    language: "en"
    webhook: "https://api.los.company.com/webhooks/plaid"
    redirect_uri: "https://pos.company.com/plaid/callback"
    account_filters:
      depository:
        account_subtypes: ["checking", "savings", "money_market", "cd"]
      investment:
        account_subtypes: ["all"]

response:
  link_token: "link-sandbox-xxx"
  expiration: "2024-01-16T00:00:00Z"
  request_id: "xxx"
```

### 1.3 Public Token Exchange

**After User Completes Plaid Link:**
```yaml
endpoint: POST /integrations/plaid/exchange
purpose: "Exchange public token for access token"

request:
  application_id: "uuid"
  borrower_id: "uuid"
  public_token: "public-sandbox-xxx"
  account_ids: ["account_id_1", "account_id_2"]
  institution_id: "ins_123"

internal_plaid_call:
  endpoint: POST /item/public_token/exchange
  body:
    client_id: "${PLAID_CLIENT_ID}"
    secret: "${PLAID_SECRET}"
    public_token: "${public_token}"

response:
  access_token: "access-sandbox-xxx" # Store encrypted
  item_id: "item_xxx"

post_processing:
  - store_encrypted_access_token
  - fetch_account_balances
  - create_asset_records
  - schedule_asset_report
```

### 1.4 Asset Report Creation

```yaml
endpoint: POST /integrations/plaid/asset-report
purpose: "Create comprehensive asset report for underwriting"

internal_plaid_call:
  endpoint: POST /asset_report/create
  body:
    client_id: "${PLAID_CLIENT_ID}"
    secret: "${PLAID_SECRET}"
    access_tokens: ["${access_token}"]
    days_requested: 60
    options:
      client_report_id: "${application_id}"
      user:
        client_user_id: "${borrower_id}"
        first_name: "${first_name}"
        last_name: "${last_name}"
        phone_number: "${phone}"
        email: "${email}"
        ssn: "${ssn_last_4}"

response:
  asset_report_token: "assets-sandbox-xxx"
  asset_report_id: "report_xxx"
  request_id: "xxx"

webhook_notification:
  event: "ASSET_REPORT_READY"
  contains:
    - asset_report_token
    - asset_report_id
```

### 1.5 Retrieve Asset Report

```yaml
endpoint: GET /integrations/plaid/asset-report/{reportId}
purpose: "Retrieve completed asset report"

internal_plaid_call:
  endpoint: POST /asset_report/get
  body:
    client_id: "${PLAID_CLIENT_ID}"
    secret: "${PLAID_SECRET}"
    asset_report_token: "${asset_report_token}"

response:
  report:
    asset_report_id: "report_xxx"
    client_report_id: "${application_id}"
    date_generated: "2024-01-15T12:00:00Z"
    days_requested: 60
    items:
      - institution_id: "ins_123"
        institution_name: "Chase"
        accounts:
          - account_id: "xxx"
            name: "Plaid Checking"
            official_name: "Chase Total Checking"
            type: "depository"
            subtype: "checking"
            balances:
              available: 25000.00
              current: 25432.15
              iso_currency_code: "USD"
            days_available: 60
            transactions: [...]
            historical_balances: [...]
            owners:
              - names: ["John Doe"]
                addresses: [...]

data_mapping:
  plaid_account_to_asset:
    account_id: plaid_account_id
    institution_name: institution_name
    type: asset_type_mapping
    current_balance: current_value
    available_balance: available_for_closing
```

### 1.6 Plaid Webhook Handling

```yaml
webhook_endpoint: POST /webhooks/plaid

supported_events:
  INITIAL_UPDATE:
    description: "Initial transaction data available"
    action: "Refresh account balances"

  HISTORICAL_UPDATE:
    description: "Historical transaction data available"
    action: "Update transaction history"

  DEFAULT_UPDATE:
    description: "New transactions available"
    action: "Refresh transactions"

  TRANSACTIONS_REMOVED:
    description: "Transactions removed (correction)"
    action: "Sync transaction removals"

  ASSET_REPORT_READY:
    description: "Asset report completed"
    action: "Retrieve and process asset report"

  ASSET_REPORT_ERROR:
    description: "Asset report generation failed"
    action: "Notify user, request retry"

  ITEM_ERROR:
    description: "Item needs attention"
    action: "Notify user to re-authenticate"

webhook_verification:
  header: "Plaid-Verification"
  method: "HMAC-SHA256"
  secret: "${PLAID_WEBHOOK_SECRET}"
```

### 1.7 Error Handling

```yaml
plaid_error_handling:

  INVALID_CREDENTIALS:
    plaid_code: "ITEM_LOGIN_REQUIRED"
    action: "Prompt user to re-authenticate via Link"
    user_message: "Your bank connection needs to be refreshed. Please reconnect your account."

  INSTITUTION_NOT_RESPONDING:
    plaid_code: "INSTITUTION_NOT_RESPONDING"
    action: "Retry with exponential backoff, max 3 attempts"
    user_message: "We're having trouble connecting to your bank. Please try again later."

  RATE_LIMIT:
    plaid_code: "RATE_LIMIT_EXCEEDED"
    action: "Implement queue with rate limiting"
    retry_after: "Use Retry-After header"

  ASSET_REPORT_ERROR:
    plaid_code: "ASSET_REPORT_ERROR"
    action: "Check reason, may need user action"
    reasons:
      - "USER_SETUP_REQUIRED"
      - "INSTITUTION_NOT_RESPONDING"
      - "NO_ACCOUNTS"
```

---

## 2. Address Verification Service

### 2.1 Integration Overview

```yaml
integration:
  name: "USPS Address Verification / SmartyStreets"
  purpose: "Standardize and verify US addresses"
  provider_options:
    primary: "SmartyStreets"
    fallback: "USPS Web Tools"
  api_version: "latest"
```

### 2.2 Address Standardization

```yaml
endpoint: POST /integrations/address/verify
purpose: "Standardize and verify address"

request:
  street_address: "123 main st"
  secondary: "apt 4b"
  city: "austin"
  state: "tx"
  zip_code: "78701"

external_api_call:
  provider: "SmartyStreets"
  endpoint: "https://us-street.api.smartystreets.com/street-address"
  params:
    auth-id: "${SMARTY_AUTH_ID}"
    auth-token: "${SMARTY_AUTH_TOKEN}"
    street: "${street_address}"
    secondary: "${secondary}"
    city: "${city}"
    state: "${state}"
    zipcode: "${zip_code}"
    match: "strict"
    candidates: 1

response:
  input_index: 0
  candidate_index: 0
  delivery_line_1: "123 MAIN ST APT 4B"
  last_line: "AUSTIN TX 78701-1234"
  delivery_point_barcode: "787011234994"
  components:
    primary_number: "123"
    street_name: "MAIN"
    street_suffix: "ST"
    secondary_designator: "APT"
    secondary_number: "4B"
    city_name: "AUSTIN"
    default_city_name: "AUSTIN"
    state_abbreviation: "TX"
    zipcode: "78701"
    plus4_code: "1234"
    delivery_point: "99"
    delivery_point_check_digit: "4"
  metadata:
    record_type: "H"
    zip_type: "Standard"
    county_fips: "48453"
    county_name: "Travis"
    carrier_route: "C001"
    congressional_district: "25"
    rdi: "Residential"
    elot_sequence: "0001"
    elot_sort: "A"
    latitude: 30.26715
    longitude: -97.74306
    precision: "Zip9"
    time_zone: "America/Chicago"
    utc_offset: -6
    dst: true
  analysis:
    dpv_match_code: "Y"
    dpv_footnotes: "AABB"
    dpv_cmra: "N"
    dpv_vacant: "N"
    active: "Y"

internal_response:
  verified: true
  standardized_address:
    street_address: "123 MAIN ST APT 4B"
    city: "AUSTIN"
    state: "TX"
    zip_code: "78701"
    zip_plus_four: "1234"
  location:
    latitude: 30.26715
    longitude: -97.74306
    county: "Travis"
    county_fips: "48453"
    census_tract: "000100"
    msa_code: "12420"
  validation:
    dpv_confirmed: true
    is_residential: true
    is_vacant: false
    is_cmra: false
```

### 2.3 Address Validation Rules

```yaml
address_validation_rules:

  dpv_match_codes:
    "Y": "Confirmed; entire address is valid"
    "N": "Not confirmed; address is not valid"
    "S": "Confirmed by dropping secondary info"
    "D": "Confirmed but missing secondary"

  validation_outcomes:
    fully_verified:
      dpv_code: "Y"
      action: "Accept address"

    secondary_missing:
      dpv_code: "D"
      action: "Prompt user to add unit number"
      message: "This address may require a unit/apartment number"

    secondary_dropped:
      dpv_code: "S"
      action: "Accept but flag for review"
      message: "Address verified without unit number"

    not_verified:
      dpv_code: "N"
      action: "Reject or require manual verification"
      message: "We couldn't verify this address. Please check and try again."

  special_flags:
    cmra:
      description: "Commercial Mail Receiving Agency (mailbox store)"
      action: "Reject for property address, allow for mailing"
    vacant:
      description: "Address flagged as vacant"
      action: "Flag for manual review"
    po_box:
      description: "Post Office Box"
      action: "Reject for property address, allow for mailing"
```

---

## 3. Soft Credit Pull Integration

### 3.1 Integration Overview

```yaml
integration:
  name: "Credit Bureau Soft Pull"
  purpose: "Retrieve credit score for pre-qualification"
  providers:
    primary: "Equifax"
    alternatives: ["Experian", "TransUnion"]
  pull_type: "Soft inquiry (no impact to score)"
  api_protocol: "MISMO 3.4 / XML"
```

### 3.2 Credit Authorization Check

```yaml
prerequisite:
  consent_required: true
  consent_type: "credit_authorization"
  consent_version: "1.3"
  validation:
    - consent exists for borrower
    - consent timestamp within 24 hours (for soft pull)
    - consent not withdrawn
```

### 3.3 Soft Pull Request

```yaml
endpoint: POST /integrations/credit/soft-pull
purpose: "Request soft credit pull for pre-qualification"

request:
  application_id: "uuid"
  borrower_id: "uuid"
  pull_type: "soft"
  bureaus: ["equifax", "experian", "transunion"]

  borrower_data:
    first_name: "John"
    middle_name: "Michael"
    last_name: "Doe"
    suffix: null
    ssn: "XXX-XX-1234" # Full SSN required
    date_of_birth: "1985-06-15"
    current_address:
      street: "123 MAIN ST APT 4B"
      city: "AUSTIN"
      state: "TX"
      zip: "78701"

external_api_call:
  format: "MISMO 3.4 XML"
  endpoint: "https://credit-api.equifax.com/v3/credit-report"

  request_xml: |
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
                <PARTY>
                  <INDIVIDUAL>
                    <NAME>
                      <FirstName>John</FirstName>
                      <MiddleName>Michael</MiddleName>
                      <LastName>Doe</LastName>
                    </NAME>
                  </INDIVIDUAL>
                  <TAXPAYER_IDENTIFIERS>
                    <TAXPAYER_IDENTIFIER>
                      <TaxpayerIdentifierType>SocialSecurityNumber</TaxpayerIdentifierType>
                      <TaxpayerIdentifierValue>XXX-XX-1234</TaxpayerIdentifierValue>
                    </TAXPAYER_IDENTIFIER>
                  </TAXPAYER_IDENTIFIERS>
                  <ADDRESSES>
                    <ADDRESS>
                      <AddressLineText>123 MAIN ST APT 4B</AddressLineText>
                      <CityName>AUSTIN</CityName>
                      <StateCode>TX</StateCode>
                      <PostalCode>78701</PostalCode>
                    </ADDRESS>
                  </ADDRESSES>
                </PARTY>
              </PARTIES>
              <SERVICES>
                <SERVICE>
                  <CREDIT>
                    <CREDIT_REQUEST>
                      <CreditRequestType>Individual</CreditRequestType>
                      <CreditReportRequestActionType>Submit</CreditReportRequestActionType>
                      <CreditReportType>Merge</CreditReportType>
                      <CreditRequestedByCreditRepositoryTypeCode>Equifax</CreditRequestedByCreditRepositoryTypeCode>
                    </CREDIT_REQUEST>
                  </CREDIT>
                </SERVICE>
              </SERVICES>
            </DEAL>
          </DEALS>
        </DEAL_SET>
      </DEAL_SETS>
    </MESSAGE>

response_processing:
  extract:
    - credit_score
    - credit_score_factors
    - tradeline_summary
    - public_records
    - inquiries
```

### 3.4 Credit Response Processing

```yaml
credit_response_mapping:

  credit_scores:
    source_mapping:
      equifax: "FICO Score 8"
      experian: "FICO Score 8"
      transunion: "FICO Score 8"

    representative_score:
      method: "Middle score of three, or lower of two"
      calculation: |
        if all_three_scores:
          return median(scores)
        elif two_scores:
          return min(scores)
        else:
          return single_score

  score_factors:
    store: "Up to 4 primary factors"
    examples:
      - "Length of time accounts have been established"
      - "Level of delinquency on accounts"
      - "Proportion of balances to credit limits"
      - "Number of accounts with delinquency"

  tradeline_summary:
    extract:
      - total_accounts
      - open_accounts
      - closed_accounts
      - revolving_accounts
      - installment_accounts
      - mortgage_accounts
      - total_balance
      - total_high_credit
      - total_credit_limit
      - utilization_ratio

  public_records:
    extract:
      - bankruptcies
      - foreclosures
      - tax_liens
      - judgments
      - civil_suits

  inquiry_count:
    types:
      - hard_inquiries_last_12_months
      - soft_inquiries (not counted)
```

### 3.5 Credit Pull Response Storage

```yaml
storage_requirements:

  credit_reference:
    store_in_database:
      - credit_score (representative)
      - credit_score_source
      - credit_score_date
      - credit_ref_number
      - score_factors (top 4)

    do_not_store:
      - full_credit_report
      - ssn (already stored separately)
      - tradeline_details
      - raw_xml_response

  document_storage:
    if_needed:
      - store_encrypted_pdf: true
      - storage_location: "secure_document_storage"
      - retention: "per_credit_bureau_agreement"
      - access_logging: "required"
```

---

## 4. Document Upload to S3/DMS

### 4.1 Integration Overview

```yaml
integration:
  name: "AWS S3 Document Storage"
  purpose: "Secure storage for application documents"
  encryption: "AES-256 server-side encryption"
  compliance: ["SOC2", "HIPAA eligible"]
```

### 4.2 Pre-signed URL Generation

```yaml
endpoint: POST /integrations/documents/upload-url
purpose: "Generate pre-signed S3 URL for direct upload"

request:
  application_id: "uuid"
  borrower_id: "uuid"
  document_type: "paystub"
  document_category: "income"
  original_filename: "paystub_jan2024.pdf"
  content_type: "application/pdf"
  file_size_bytes: 245678

validation:
  allowed_content_types:
    - application/pdf
    - image/jpeg
    - image/png
    - image/tiff
  max_file_size: 25MB
  filename_sanitization: true

s3_configuration:
  bucket: "los-application-documents-${environment}"
  key_format: "applications/${application_id}/borrowers/${borrower_id}/${uuid}_${sanitized_filename}"
  encryption:
    method: "aws:kms"
    key_id: "${KMS_KEY_ID}"
  metadata:
    x-amz-meta-application-id: "${application_id}"
    x-amz-meta-borrower-id: "${borrower_id}"
    x-amz-meta-document-type: "${document_type}"
    x-amz-meta-uploaded-by: "${user_id}"

aws_sdk_call:
  method: "getSignedUrl"
  operation: "putObject"
  params:
    Bucket: "${bucket}"
    Key: "${key}"
    ContentType: "${content_type}"
    ServerSideEncryption: "aws:kms"
    SSEKMSKeyId: "${kms_key_id}"
    Metadata:
      application-id: "${application_id}"
      borrower-id: "${borrower_id}"
    Expires: 900 # 15 minutes

response:
  upload_id: "uuid"
  upload_url: "https://s3.amazonaws.com/bucket/key?signature=xxx"
  upload_method: "PUT"
  upload_headers:
    Content-Type: "application/pdf"
    x-amz-server-side-encryption: "aws:kms"
    x-amz-server-side-encryption-aws-kms-key-id: "${kms_key_id}"
  expires_at: "2024-01-15T12:15:00Z"
```

### 4.3 Upload Confirmation & Processing

```yaml
endpoint: POST /integrations/documents/confirm
purpose: "Confirm upload and trigger processing"

request:
  upload_id: "uuid"
  etag: "abc123" # From S3 upload response

processing_pipeline:
  step_1_verify_upload:
    action: "Verify file exists in S3"
    check: "ETag matches"

  step_2_virus_scan:
    action: "Submit to ClamAV/virus scanning service"
    async: true
    timeout: 300s
    on_infected:
      - delete_file
      - notify_user
      - log_security_event

  step_3_file_validation:
    action: "Validate file integrity"
    checks:
      - magic_bytes_match_extension
      - file_not_corrupted
      - file_not_password_protected

  step_4_metadata_extraction:
    action: "Extract document metadata"
    extract:
      - page_count
      - creation_date
      - author (if available)
      - text_content (for OCR)

  step_5_thumbnail_generation:
    action: "Generate preview thumbnail"
    format: "PNG"
    size: "200x200"

  step_6_ocr_processing:
    action: "Run OCR for data extraction"
    service: "AWS Textract"
    extract:
      paystub:
        - employer_name
        - pay_period
        - gross_pay
        - net_pay
        - ytd_earnings
      bank_statement:
        - account_number_last_4
        - statement_period
        - ending_balance
      tax_return:
        - tax_year
        - agi
        - filing_status

  step_7_create_record:
    action: "Create document record in database"
    status: "uploaded"
```

### 4.4 Document Download

```yaml
endpoint: GET /integrations/documents/{documentId}/download
purpose: "Generate pre-signed download URL"

authorization:
  check:
    - user_has_access_to_application
    - document_not_archived
  log:
    - download_request
    - user_id
    - ip_address
    - timestamp

aws_sdk_call:
  method: "getSignedUrl"
  operation: "getObject"
  params:
    Bucket: "${bucket}"
    Key: "${stored_path}"
    Expires: 300 # 5 minutes
    ResponseContentDisposition: "attachment; filename=\"${original_filename}\""

response:
  download_url: "https://s3.amazonaws.com/bucket/key?signature=xxx"
  expires_at: "2024-01-15T12:05:00Z"
  filename: "paystub_jan2024.pdf"
```

---

## 5. Event Publishing

### 5.1 Event Architecture

```yaml
architecture:
  message_broker: "AWS SNS/SQS or Apache Kafka"
  event_format: "CloudEvents 1.0"
  serialization: "JSON"
  schema_registry: "AWS Glue Schema Registry"
```

### 5.2 Event Definitions

#### Application Events

```yaml
event: application.created
trigger: "New application created"
topic: "los.applications"

schema:
  specversion: "1.0"
  type: "los.application.created"
  source: "/pos/applications"
  id: "uuid"
  time: "ISO8601"
  datacontenttype: "application/json"
  data:
    applicationId: "uuid"
    applicationNumber: "2024-00001234"
    applicationType: "individual"
    loanPurpose: "purchase"
    channel: "consumer_direct"
    status: "draft"
    propertyState: "TX"
    requestedLoanAmount: 400000.00
    loanOfficerId: "uuid"
    branchId: "uuid"
    createdAt: "ISO8601"
    createdBy: "uuid"

subscribers:
  - crm_system
  - analytics_pipeline
  - loan_officer_notification
```

```yaml
event: application.updated
trigger: "Application data changed"
topic: "los.applications"

schema:
  specversion: "1.0"
  type: "los.application.updated"
  source: "/pos/applications"
  id: "uuid"
  time: "ISO8601"
  data:
    applicationId: "uuid"
    applicationNumber: "2024-00001234"
    changedFields:
      - fieldPath: "requestedLoan.loanAmount"
        oldValue: 400000.00
        newValue: 425000.00
      - fieldPath: "property.city"
        oldValue: "Austin"
        newValue: "Dallas"
    updatedAt: "ISO8601"
    updatedBy: "uuid"
```

```yaml
event: application.section.completed
trigger: "Section marked complete"
topic: "los.applications"

schema:
  specversion: "1.0"
  type: "los.application.section.completed"
  source: "/pos/applications"
  data:
    applicationId: "uuid"
    sectionCode: "employment_income"
    sectionName: "Employment & Income"
    borrowerId: "uuid"
    completedAt: "ISO8601"
    overallProgress:
      completionPercentage: 65
      sectionsCompleted: 5
      sectionsTotal: 9
```

```yaml
event: application.prequalified
trigger: "Pre-qualification completed"
topic: "los.applications"

schema:
  specversion: "1.0"
  type: "los.application.prequalified"
  source: "/pos/applications"
  data:
    applicationId: "uuid"
    prequalificationId: "uuid"
    resultStatus: "qualified"
    maxPurchasePrice: 525000.00
    maxLoanAmount: 420000.00
    creditScore: 745
    frontEndDTI: 28.5
    backEndDTI: 42.3
    qualifiedPrograms:
      - programCode: "CONV30"
        programName: "Conventional 30-Year"
    validUntil: "ISO8601"
```

```yaml
event: application.submitted
trigger: "Application submitted for processing"
topic: "los.applications"

schema:
  specversion: "1.0"
  type: "los.application.submitted"
  source: "/pos/applications"
  data:
    applicationId: "uuid"
    applicationNumber: "2024-00001234"
    submittedAt: "ISO8601"
    submittedBy: "uuid"
    borrowers:
      - borrowerId: "uuid"
        borrowerType: "primary"
        name: "John Doe"
      - borrowerId: "uuid"
        borrowerType: "co_borrower"
        name: "Jane Doe"
    loanDetails:
      loanPurpose: "purchase"
      loanAmount: 400000.00
      propertyAddress: "123 Main St, Austin, TX 78701"
      propertyType: "single_family"
      occupancy: "primary_residence"
    loanOfficerId: "uuid"
    branchId: "uuid"

subscribers:
  - loan_processing_system
  - document_management_system
  - compliance_queue
  - crm_system
```

```yaml
event: application.abandoned
trigger: "Application marked as abandoned"
topic: "los.applications"

schema:
  specversion: "1.0"
  type: "los.application.abandoned"
  source: "/pos/applications"
  data:
    applicationId: "uuid"
    applicationNumber: "2024-00001234"
    abandonedAt: "ISO8601"
    lastActivityAt: "ISO8601"
    daysSinceActivity: 30
    completionPercentage: 45
    currentSection: "employment_income"
    borrowerEmail: "john@example.com"
    borrowerPhone: "512-555-1234"

subscribers:
  - crm_system (for recovery campaign)
  - analytics_pipeline
```

#### Borrower Events

```yaml
event: borrower.added
trigger: "Borrower added to application"
topic: "los.applications"

schema:
  specversion: "1.0"
  type: "los.application.borrower.added"
  source: "/pos/applications"
  data:
    applicationId: "uuid"
    borrowerId: "uuid"
    borrowerType: "co_borrower"
    borrowerSequence: 2
    relationshipToPrimary: "spouse"
    addedAt: "ISO8601"
```

#### Document Events

```yaml
event: document.uploaded
trigger: "Document uploaded to application"
topic: "los.documents"

schema:
  specversion: "1.0"
  type: "los.document.uploaded"
  source: "/pos/applications"
  data:
    applicationId: "uuid"
    borrowerId: "uuid"
    documentId: "uuid"
    documentType: "paystub"
    documentCategory: "income"
    originalFilename: "paystub_jan2024.pdf"
    fileSizeBytes: 245678
    uploadedAt: "ISO8601"
    uploadedBy: "uuid"

subscribers:
  - document_processing_queue
  - ocr_service
  - virus_scan_service
```

```yaml
event: document.verified
trigger: "Document verified by processor"
topic: "los.documents"

schema:
  specversion: "1.0"
  type: "los.document.verified"
  source: "/pos/applications"
  data:
    applicationId: "uuid"
    documentId: "uuid"
    documentType: "paystub"
    verifiedAt: "ISO8601"
    verifiedBy: "uuid"
    extractedData:
      employer: "Acme Corporation"
      payPeriod: "2024-01-01 to 2024-01-15"
      grossPay: 4166.67
      ytdGross: 4166.67
```

#### Consent Events

```yaml
event: consent.provided
trigger: "E-consent or authorization provided"
topic: "los.compliance"

schema:
  specversion: "1.0"
  type: "los.consent.provided"
  source: "/pos/applications"
  data:
    applicationId: "uuid"
    borrowerId: "uuid"
    consentId: "uuid"
    consentType: "credit_authorization"
    consentVersion: "1.3"
    consentGiven: true
    consentMethod: "electronic_signature"
    consentTimestamp: "ISO8601"
    ipAddress: "192.168.1.1"
    userAgent: "Mozilla/5.0..."

subscribers:
  - compliance_audit_system
  - credit_pull_service (if credit auth)
```

### 5.3 Event Publishing Implementation

```yaml
event_publisher:
  retry_policy:
    max_attempts: 3
    backoff: "exponential"
    initial_delay: 1000ms
    max_delay: 30000ms

  dead_letter_queue:
    enabled: true
    topic: "los.applications.dlq"
    retention: "14 days"

  idempotency:
    method: "Event ID deduplication"
    window: "24 hours"

  ordering:
    key: "applicationId"
    guarantee: "Per-application ordering"

code_example:
  typescript: |
    interface ApplicationEvent {
      specversion: string;
      type: string;
      source: string;
      id: string;
      time: string;
      datacontenttype: string;
      data: unknown;
    }

    async function publishEvent(event: ApplicationEvent): Promise<void> {
      const message = {
        MessageBody: JSON.stringify(event),
        MessageGroupId: event.data.applicationId,
        MessageDeduplicationId: event.id,
      };

      await sqs.sendMessage({
        QueueUrl: process.env.EVENT_QUEUE_URL,
        ...message
      }).promise();
    }
```

---

## 6. Integration Health Monitoring

### 6.1 Health Check Endpoints

```yaml
health_checks:
  endpoint: GET /integrations/health

  checks:
    plaid:
      method: "GET /health"
      timeout: 5000ms
      expected_status: 200

    address_verification:
      method: "Test address lookup"
      timeout: 3000ms

    credit_bureau:
      method: "Connection test"
      timeout: 10000ms

    s3:
      method: "HEAD bucket"
      timeout: 3000ms

    event_queue:
      method: "Queue depth check"
      threshold: 10000 messages

response:
  status: "healthy | degraded | unhealthy"
  checks:
    plaid:
      status: "healthy"
      latency_ms: 245
      last_check: "ISO8601"
    address_verification:
      status: "healthy"
      latency_ms: 89
    credit_bureau:
      status: "degraded"
      latency_ms: 8500
      message: "High latency detected"
    s3:
      status: "healthy"
      latency_ms: 45
    event_queue:
      status: "healthy"
      queue_depth: 234
```

### 6.2 Circuit Breaker Configuration

```yaml
circuit_breaker:
  plaid:
    failure_threshold: 5
    success_threshold: 3
    timeout: 30000ms
    half_open_requests: 3

  address_verification:
    failure_threshold: 10
    success_threshold: 5
    timeout: 10000ms

  credit_bureau:
    failure_threshold: 3
    success_threshold: 2
    timeout: 60000ms

  fallback_behavior:
    plaid:
      action: "Queue for retry, notify user"
      user_message: "Asset verification temporarily unavailable"

    address_verification:
      action: "Accept unverified, flag for manual review"

    credit_bureau:
      action: "Queue for retry, block pre-qualification"
      user_message: "Credit check temporarily unavailable"
```

---

## 7. Integration Security

### 7.1 Credential Management

```yaml
credential_storage:
  method: "AWS Secrets Manager"
  rotation: "Automatic where supported"

  secrets:
    plaid:
      secret_name: "los/integrations/plaid"
      keys: ["client_id", "secret", "webhook_secret"]
      rotation_days: 90

    address_verification:
      secret_name: "los/integrations/smartystreets"
      keys: ["auth_id", "auth_token"]
      rotation_days: 90

    credit_bureau:
      secret_name: "los/integrations/credit"
      keys: ["username", "password", "certificate"]
      rotation_days: 30

    aws:
      method: "IAM Roles (no static credentials)"
```

### 7.2 Data Transmission Security

```yaml
transmission_security:
  protocol: "TLS 1.2+ only"
  certificate_pinning: "Enabled for credit bureaus"

  plaid:
    encryption: "TLS 1.2"
    data_handling: "PCI-DSS compliant"

  credit_bureau:
    encryption: "TLS 1.2 with client certificate"
    vpn: "Required for some bureaus"
    ip_whitelist: "Required"

  s3:
    encryption_in_transit: "TLS 1.2"
    encryption_at_rest: "AES-256 (KMS)"
```
