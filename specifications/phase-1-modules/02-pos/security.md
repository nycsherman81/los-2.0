# Module 02: Loan Application & Point of Sale (POS) - Security Specification

## Overview

This document defines all security requirements for the Loan Application module, including PII identification, encryption standards, e-consent audit requirements, data retention policies, and regulatory compliance (CCPA, GLBA, ECOA, FCRA).

---

## 1. PII Field Identification

### 1.1 Classification Levels

```yaml
data_classification:
  levels:
    critical:
      description: "Highest sensitivity - requires strongest protection"
      examples: ["SSN", "account numbers", "credit card numbers"]
      encryption: "AES-256"
      access_logging: "All access logged"
      retention: "Strictly controlled"

    high:
      description: "Sensitive personal information"
      examples: ["DOB", "income", "credit scores"]
      encryption: "AES-256"
      access_logging: "All access logged"

    medium:
      description: "Personal but less sensitive"
      examples: ["name", "address", "email", "phone"]
      encryption: "At rest"
      access_logging: "Modification logged"

    low:
      description: "Business data, non-PII"
      examples: ["loan amount", "property type", "application status"]
      encryption: "At rest"
      access_logging: "Standard audit"
```

### 1.2 Complete PII Field Inventory

```yaml
pii_fields:

  # CRITICAL - Requires encryption and tokenization
  critical_pii:
    ssn:
      table: "application_borrowers"
      column: "ssn_encrypted"
      classification: "critical"
      encryption: "AES-256-GCM"
      tokenization: true
      masking: "***-**-{last4}"
      regulatory: ["GLBA", "FCRA"]
      retention_trigger: true

    itin:
      table: "application_borrowers"
      column: "itin_encrypted"
      classification: "critical"
      encryption: "AES-256-GCM"
      masking: "***-**-{last4}"

    bank_account_number:
      table: "borrower_assets"
      column: "account_number_encrypted"
      classification: "critical"
      encryption: "AES-256-GCM"
      masking: "****{last4}"

    credit_card_number:
      table: "N/A - never stored"
      classification: "critical"
      policy: "Never collect or store"

  # HIGH - Requires encryption
  high_pii:
    date_of_birth:
      table: "application_borrowers"
      column: "date_of_birth"
      classification: "high"
      encryption: "column-level"
      age_calculation: "Derived, not stored"
      regulatory: ["ECOA", "HMDA"]

    credit_score:
      table: "application_borrowers"
      column: "credit_score"
      classification: "high"
      encryption: "column-level"
      regulatory: ["FCRA"]
      access_restriction: "Need-to-know"

    income_amounts:
      tables: ["borrower_income_sources"]
      columns: ["monthly_amount", "annual_amount"]
      classification: "high"
      encryption: "column-level"
      aggregation: "Allowed for reporting"

    asset_values:
      tables: ["borrower_assets"]
      columns: ["current_value", "verified_balance"]
      classification: "high"
      encryption: "column-level"

    liability_balances:
      tables: ["borrower_liabilities"]
      columns: ["unpaid_balance", "monthly_payment"]
      classification: "high"
      encryption: "column-level"

    employment_income_details:
      tables: ["borrower_employment_history", "borrower_income_sources"]
      classification: "high"
      encryption: "column-level"

  # MEDIUM - Standard encryption at rest
  medium_pii:
    full_name:
      table: "application_borrowers"
      columns: ["first_name", "middle_name", "last_name", "suffix"]
      classification: "medium"
      encryption: "at-rest"
      searchable: true

    email:
      table: "application_borrowers"
      column: "email"
      classification: "medium"
      encryption: "at-rest"
      verification_required: true

    phone_numbers:
      table: "application_borrowers"
      columns: ["home_phone", "cell_phone", "work_phone"]
      classification: "medium"
      encryption: "at-rest"

    physical_address:
      tables: ["borrower_addresses", "loan_applications"]
      classification: "medium"
      encryption: "at-rest"
      geocoding: "Derived data stored separately"

    employer_information:
      table: "borrower_employment_history"
      columns: ["employer_name", "employer_address", "employer_phone"]
      classification: "medium"
      encryption: "at-rest"

  # DEMOGRAPHIC - Special handling for HMDA
  demographic_pii:
    ethnicity:
      table: "borrower_demographics"
      classification: "high"
      regulatory: ["HMDA", "ECOA"]
      voluntary: true
      special_handling: "HMDA aggregation rules"

    race:
      table: "borrower_demographics"
      classification: "high"
      regulatory: ["HMDA", "ECOA"]
      voluntary: true
      special_handling: "HMDA aggregation rules"

    sex:
      table: "borrower_demographics"
      classification: "high"
      regulatory: ["HMDA", "ECOA"]
      voluntary: true
```

### 1.3 PII Access Matrix

```yaml
pii_access_matrix:

  roles:
    borrower:
      can_view:
        - own_ssn_masked
        - own_full_data
      can_edit:
        - own_application_data
      cannot_view:
        - other_borrower_data
        - internal_notes
        - credit_report_details

    loan_officer:
      can_view:
        - assigned_applications
        - borrower_names
        - contact_info
        - income_summary
        - asset_summary
        - credit_score (not full report)
      can_edit:
        - application_data
        - notes
      cannot_view:
        - full_ssn
        - full_account_numbers
        - unassigned_applications

    processor:
      can_view:
        - assigned_applications
        - ssn_last_four
        - full_income_details
        - full_asset_details
        - credit_report_summary
      can_edit:
        - verification_status
        - document_status
        - notes

    underwriter:
      can_view:
        - all_application_data
        - credit_report_full
        - income_verification
        - asset_verification
      can_edit:
        - underwriting_decisions
        - conditions

    compliance:
      can_view:
        - all_data_for_audit
        - consent_records
        - hmda_data
      can_edit:
        - compliance_flags
        - audit_notes

    admin:
      can_view:
        - system_configuration
        - user_management
        - audit_logs
      cannot_view:
        - borrower_pii (unless explicit need)
      special:
        - can_grant_access
        - can_view_masked_pii_in_logs
```

---

## 2. Encryption Requirements

### 2.1 Encryption Standards

```yaml
encryption_standards:

  at_rest:
    database:
      method: "Transparent Data Encryption (TDE)"
      algorithm: "AES-256"
      key_management: "AWS KMS"

    column_level:
      method: "Application-level encryption"
      algorithm: "AES-256-GCM"
      key_rotation: "Annual"
      fields: ["ssn", "itin", "account_numbers"]

    file_storage:
      method: "Server-side encryption"
      algorithm: "AES-256"
      key_management: "AWS KMS"
      bucket_policy: "Enforce encryption"

  in_transit:
    protocol: "TLS 1.2 minimum, TLS 1.3 preferred"
    certificate: "2048-bit RSA or 256-bit ECDSA"
    cipher_suites:
      allowed:
        - TLS_AES_256_GCM_SHA384
        - TLS_CHACHA20_POLY1305_SHA256
        - TLS_AES_128_GCM_SHA256
      disallowed:
        - All cipher suites using MD5
        - All cipher suites using SHA1
        - All cipher suites using RC4
        - All cipher suites using DES/3DES

  key_management:
    provider: "AWS KMS"
    key_hierarchy:
      master_key: "Customer managed CMK"
      data_keys: "Envelope encryption"
    rotation:
      automatic: true
      period: "365 days"
    access_policy: "Least privilege"
```

### 2.2 Field-Level Encryption Implementation

```yaml
field_encryption:

  ssn_encryption:
    process:
      encrypt:
        1: "Generate random IV (12 bytes)"
        2: "Derive data encryption key from KMS"
        3: "Encrypt SSN using AES-256-GCM"
        4: "Store IV + ciphertext + auth tag"
        5: "Store last 4 digits separately (for search)"
        6: "Generate token for external reference"

      decrypt:
        1: "Retrieve encrypted value"
        2: "Extract IV and auth tag"
        3: "Request data key from KMS"
        4: "Decrypt using AES-256-GCM"
        5: "Log decryption access"

    storage_format:
      column: "ssn_encrypted"
      type: "BYTEA"
      format: "IV (12) || Ciphertext || AuthTag (16)"

    search_support:
      method: "Last four digits stored separately"
      column: "ssn_last_four"
      type: "CHAR(4)"

  tokenization:
    purpose: "External reference without exposing SSN"
    method: "Format-preserving tokenization"
    token_format: "XXX-XX-XXXX (non-valid SSN range)"
    storage: "ssn_token VARCHAR(100)"
    reversible: true (with proper authorization)
```

### 2.3 Document Encryption

```yaml
document_encryption:

  upload_process:
    client_side:
      optional: true
      method: "Client-side encryption before upload"
      algorithm: "AES-256-GCM"

    server_side:
      required: true
      method: "S3 Server-Side Encryption"
      algorithm: "AES-256"
      key: "AWS KMS CMK"

  storage:
    bucket_policy:
      require_encryption: true
      require_https: true
      deny_public_access: true

    object_metadata:
      x-amz-server-side-encryption: "aws:kms"
      x-amz-server-side-encryption-aws-kms-key-id: "${KMS_KEY_ID}"

  access:
    presigned_urls: "Time-limited (5-15 minutes)"
    audit_logging: "CloudTrail enabled"
    cross_account: "Denied by default"
```

---

## 3. E-Consent Audit Requirements

### 3.1 Consent Types and Requirements

```yaml
consent_requirements:

  econsent:
    full_name: "E-Sign Act Consent"
    regulation: "E-SIGN Act (15 U.S.C. 7001)"
    purpose: "Consent to receive documents electronically"
    required: true
    must_capture:
      - consent_text_displayed
      - consent_version
      - borrower_acknowledgment
      - timestamp
      - ip_address
      - device_information
    withdrawal_right: true

  credit_authorization:
    full_name: "Credit Report Authorization"
    regulation: "FCRA (15 U.S.C. 1681)"
    purpose: "Authorization to pull credit report"
    required: true
    must_capture:
      - authorization_text
      - authorization_version
      - borrower_signature
      - timestamp
      - ip_address
    validity_period: "120 days"

  privacy_policy:
    full_name: "Privacy Policy Acknowledgment"
    regulation: "GLBA Privacy Rule"
    purpose: "Acknowledge receipt of privacy notice"
    required: true
    must_capture:
      - policy_version_provided
      - acknowledgment_timestamp

  third_party_disclosure:
    full_name: "Third-Party Information Disclosure"
    purpose: "Consent to share information with third parties"
    required: true
    must_capture:
      - disclosure_parties
      - information_types
      - consent_timestamp

  hmda_authorization:
    full_name: "HMDA Data Collection Authorization"
    regulation: "HMDA (Regulation C)"
    purpose: "Acknowledgment of demographic data collection"
    required: true (for covered loans)
    must_capture:
      - voluntary_nature_explanation
      - acknowledgment_timestamp
```

### 3.2 E-Consent Capture Requirements

```yaml
econsent_capture:

  display_requirements:
    consent_text:
      format: "Clear, readable, scrollable"
      font_size: "Minimum 12pt equivalent"
      language: "Plain English"
      completeness: "Must scroll to bottom or spend minimum time"

    hardware_software_requirements:
      must_disclose:
        - "Browser requirements"
        - "PDF reader requirement"
        - "Email capability"
        - "Ability to print or save"

    withdrawal_instructions:
      must_include: true
      contact_method: "Email, phone, or mail"
      effect_of_withdrawal: "Clearly explained"

  capture_elements:
    required_data:
      consent_id: "UUID"
      application_id: "UUID"
      borrower_id: "UUID"
      consent_type: "econsent | credit_authorization | etc."
      consent_version: "Semver (e.g., 2.1.0)"
      consent_text_hash: "SHA-256 of displayed text"
      consent_given: "boolean"
      consent_method: "checkbox | electronic_signature | click_accept"
      timestamp: "ISO8601 with timezone"
      ip_address: "IPv4 or IPv6"
      user_agent: "Full user agent string"
      device_fingerprint: "Optional but recommended"
      session_id: "Session tracking ID"

    signature_data:
      if_electronic_signature:
        signature_type: "typed | drawn"
        signature_value: "Typed name or base64 image"
        signature_timestamp: "ISO8601"

    geolocation:
      optional: true
      if_collected:
        latitude: "decimal"
        longitude: "decimal"
        accuracy: "meters"
        consent_for_geolocation: "required"
```

### 3.3 Consent Audit Trail

```yaml
consent_audit_trail:

  storage_requirements:
    retention_period: "7 years after loan payoff or denial"
    immutability: "Append-only, no modifications"
    backup: "Geographically redundant"

  audit_log_entries:
    consent_presented:
      timestamp: "When consent was displayed"
      consent_version: "Version shown"
      display_duration: "Time on page"

    consent_interaction:
      scroll_events: "Did user scroll through"
      time_spent: "Duration reviewing"
      click_events: "What was clicked"

    consent_captured:
      timestamp: "When consent given"
      method: "How consent was provided"
      all_capture_elements: "Full record"

    consent_confirmation:
      confirmation_sent: "Email/SMS timestamp"
      confirmation_method: "How confirmed"

  retrieval_capability:
    api_endpoint: "GET /applications/{id}/consents"
    export_format: "JSON, PDF"
    includes:
      - all_consent_records
      - consent_text_versions
      - audit_trail
      - retrieval_metadata
```

### 3.4 Consent Withdrawal

```yaml
consent_withdrawal:

  borrower_right:
    can_withdraw: true
    applies_to: ["econsent", "communication_preferences"]
    does_not_apply: ["credit_authorization after pull"]

  withdrawal_process:
    methods:
      - email_request
      - phone_request
      - in_app_request
      - written_request

    required_actions:
      1: "Verify borrower identity"
      2: "Record withdrawal request"
      3: "Update consent status"
      4: "Notify affected parties"
      5: "Provide paper documents going forward"

  audit_requirements:
    withdrawal_record:
      original_consent_id: "UUID"
      withdrawal_timestamp: "ISO8601"
      withdrawal_method: "How requested"
      processed_by: "System or user ID"
      confirmation_sent: "Timestamp"
```

---

## 4. Data Retention for Abandoned Applications

### 4.1 Application Lifecycle and Retention

```yaml
data_retention_policy:

  active_applications:
    status: ["draft", "in_progress", "submitted"]
    retention: "Indefinite while active"
    full_data_available: true

  abandoned_applications:
    definition: "No activity for 30 days, not submitted"
    detection:
      trigger: "Scheduled job daily"
      criteria: "last_activity_at < NOW() - 30 days AND status IN ('draft', 'in_progress')"

    retention_phases:
      phase_1_warm:
        period: "Days 31-90"
        status: "abandoned"
        data_retained: "Full data"
        actions:
          - "Send recovery emails (day 31, 45, 60)"
          - "Flag for sales follow-up"

      phase_2_cool:
        period: "Days 91-180"
        status: "abandoned"
        data_retained: "Full data"
        actions:
          - "No active recovery"
          - "Available for reactivation"

      phase_3_archive:
        period: "Days 181-365"
        status: "archived"
        data_retained: "Anonymized summary"
        actions:
          - "Anonymize PII"
          - "Retain for analytics"

      phase_4_purge:
        period: "> 365 days"
        status: "purged"
        data_retained: "Aggregate statistics only"
        actions:
          - "Delete all PII"
          - "Delete documents"
          - "Retain anonymized metrics"

  submitted_applications:
    # Regardless of loan outcome
    retention: "7 years from submission or loan payoff"
    regulatory_basis: "ECOA, HMDA, GLBA"

  denied_applications:
    retention: "25 months minimum (ECOA)"
    extended: "7 years recommended"
    must_retain:
      - "Application data"
      - "Adverse action reasons"
      - "Credit report reference"
```

### 4.2 Anonymization Process

```yaml
anonymization_process:

  timing: "Day 181 for abandoned applications"

  fields_to_anonymize:
    critical:
      ssn: "Delete encrypted value, keep 'ANONYMIZED'"
      itin: "Delete encrypted value"
      date_of_birth: "Replace with birth year only"
      account_numbers: "Delete"

    high:
      income_amounts: "Round to nearest $10,000"
      asset_values: "Round to nearest $10,000"
      credit_score: "Convert to range (e.g., '700-749')"

    medium:
      names: "Replace with 'ANONYMIZED'"
      email: "Delete"
      phone: "Delete"
      address: "Keep state and zip only"

  fields_to_retain:
    aggregation_data:
      - loan_purpose
      - loan_amount_range
      - property_state
      - property_type
      - channel
      - completion_percentage
      - abandonment_point

  document_handling:
    action: "Delete all documents"
    timing: "Same as PII anonymization"
    audit: "Log deletion with reason"

  audit_record:
    create: true
    contains:
      - original_application_id
      - anonymization_timestamp
      - anonymization_reason
      - fields_anonymized
      - retention_period_basis
```

### 4.3 Retention Exceptions

```yaml
retention_exceptions:

  legal_hold:
    trigger: "Litigation or regulatory inquiry"
    action: "Suspend all retention timers"
    scope: "Specific applications or broad hold"
    authority: "Legal/Compliance team"
    documentation: "Legal hold notice required"

  regulatory_examination:
    trigger: "Regulatory exam notification"
    action: "Preserve all data for exam period"
    regulators: ["CFPB", "State regulators", "HUD"]

  borrower_request:
    ccpa_deletion:
      applies_to: "California residents"
      scope: "Non-regulatory data"
      exceptions: "Data required for legal compliance"
      timeline: "45 days"

    gdpr_deletion:
      applies_to: "EU residents (if applicable)"
      scope: "All personal data"
      exceptions: "Legal obligations"
      timeline: "30 days"

  fraud_investigation:
    trigger: "Suspected fraud"
    action: "Preserve all data"
    duration: "Until investigation complete"
    authority: "Fraud/Security team"
```

---

## 5. CCPA/Privacy Compliance

### 5.1 CCPA Requirements

```yaml
ccpa_compliance:

  applicability:
    california_residents: true
    business_threshold: "Met (>$25M revenue or >50K consumers)"

  consumer_rights:
    right_to_know:
      description: "Know what personal information is collected"
      implementation:
        - "Privacy policy disclosure"
        - "Categories of PI collected"
        - "Purposes of collection"
        - "Third parties shared with"

    right_to_access:
      description: "Access their personal information"
      implementation:
        - "API endpoint for data export"
        - "Verification process"
        - "12-month lookback minimum"
        - "Portable format (JSON)"
      timeline: "45 days, extendable to 90"

    right_to_delete:
      description: "Request deletion of personal information"
      implementation:
        - "Deletion request workflow"
        - "Identity verification"
        - "Exception handling (regulatory)"
      timeline: "45 days, extendable to 90"
      exceptions:
        - "Data required for ECOA compliance"
        - "Data required for FCRA compliance"
        - "Data required for legal claims"
        - "Data required for loan servicing"

    right_to_opt_out:
      description: "Opt out of sale of personal information"
      implementation:
        - "Do Not Sell My Personal Information link"
        - "Cookie consent for tracking"
      note: "LOS typically doesn't sell PI"

    right_to_non_discrimination:
      description: "Not be discriminated against for exercising rights"
      implementation:
        - "Same service regardless of requests"
        - "No price differences"
```

### 5.2 CCPA Request Handling

```yaml
ccpa_request_workflow:

  intake:
    channels:
      - "Privacy request form on website"
      - "Email to privacy@company.com"
      - "Toll-free number"

    required_information:
      - "Full name"
      - "Email address"
      - "California residence verification"
      - "Request type"
      - "Application number (if known)"

  verification:
    methods:
      existing_account:
        - "Email verification to account email"
        - "Security questions"
        - "Two-factor authentication"

      no_account:
        - "Government ID verification"
        - "Address verification"
        - "SSN last 4 (for matching)"

    documentation:
      - "Record verification method"
      - "Record verification result"
      - "Store for audit"

  fulfillment:
    access_request:
      1: "Verify identity"
      2: "Compile all personal information"
      3: "Format for delivery"
      4: "Deliver securely"
      5: "Log request and fulfillment"

    deletion_request:
      1: "Verify identity"
      2: "Identify all PI locations"
      3: "Check for exceptions"
      4: "Delete non-excepted data"
      5: "Notify service providers"
      6: "Confirm deletion"
      7: "Log request and actions"

  response_requirements:
    timeline: "45 days, 90 with extension"
    format: "Written or electronic"
    content:
      - "Categories of PI collected"
      - "Specific pieces of PI"
      - "Sources of PI"
      - "Business purposes"
      - "Third parties shared with"
```

### 5.3 Privacy Notice Requirements

```yaml
privacy_notice:

  required_disclosures:
    categories_collected:
      - "Identifiers (name, SSN, address)"
      - "Financial information (income, assets, debts)"
      - "Employment information"
      - "Credit information"
      - "Demographic information (voluntary)"

    purposes:
      - "Process loan application"
      - "Verify information"
      - "Comply with regulations"
      - "Communicate about application"
      - "Fraud prevention"

    sources:
      - "Directly from borrower"
      - "Credit bureaus"
      - "Employers"
      - "Asset verification services"
      - "Public records"

    third_parties:
      - "Credit bureaus"
      - "Investors (Fannie, Freddie)"
      - "Title companies"
      - "Appraisal companies"
      - "Service providers"

  glba_notice:
    required: true
    timing: "At application"
    content:
      - "Information sharing practices"
      - "Opt-out rights"
      - "Security practices"

  display_requirements:
    website: "Conspicuous link in footer"
    application: "Before collecting PI"
    format: "Readable, printable"
    updates: "Annual review, notify of changes"
```

---

## 6. Additional Regulatory Compliance

### 6.1 GLBA (Gramm-Leach-Bliley Act)

```yaml
glba_compliance:

  safeguards_rule:
    requirements:
      - "Designate security coordinator"
      - "Risk assessment"
      - "Safeguards implementation"
      - "Service provider oversight"
      - "Program evaluation"

    implementation:
      access_controls:
        - "Role-based access"
        - "Least privilege"
        - "Regular access reviews"

      encryption:
        - "Data at rest"
        - "Data in transit"
        - "Key management"

      monitoring:
        - "Access logging"
        - "Intrusion detection"
        - "Vulnerability scanning"

  privacy_rule:
    requirements:
      - "Privacy notice to customers"
      - "Opt-out for information sharing"
      - "Limits on disclosure"

    implementation:
      - "Privacy policy displayed"
      - "Opt-out mechanism available"
      - "Sharing limits enforced"
```

### 6.2 FCRA (Fair Credit Reporting Act)

```yaml
fcra_compliance:

  permissible_purpose:
    requirement: "Must have permissible purpose to pull credit"
    purposes:
      - "Credit transaction initiated by consumer"
      - "Review of existing account"
      - "Employment (with consent)"

    implementation:
      - "Credit authorization consent required"
      - "Purpose documented"
      - "Authorization stored"

  adverse_action:
    requirement: "Notice when taking adverse action based on credit"
    triggers:
      - "Application denial"
      - "Less favorable terms offered"

    notice_requirements:
      - "Reason for adverse action"
      - "Credit score used"
      - "Key factors affecting score"
      - "Credit bureau contact info"
      - "Right to free credit report"

  dispute_rights:
    requirement: "Inform consumers of right to dispute"
    implementation:
      - "Dispute instructions in adverse action"
      - "Process for handling disputes"

  accuracy:
    requirement: "Ensure accuracy of reported information"
    implementation:
      - "Verification processes"
      - "Correction procedures"
      - "Audit trails"
```

### 6.3 ECOA (Equal Credit Opportunity Act)

```yaml
ecoa_compliance:

  prohibited_discrimination:
    protected_classes:
      - "Race"
      - "Color"
      - "Religion"
      - "National origin"
      - "Sex"
      - "Marital status"
      - "Age"
      - "Receipt of public assistance"
      - "Exercise of CCPA rights"

    implementation:
      - "No prohibited factors in decisioning"
      - "Fair lending monitoring"
      - "Demographic data collection (HMDA)"

  adverse_action_notice:
    timing: "30 days from application"
    required_content:
      - "Statement of action taken"
      - "Reasons for action (specific)"
      - "ECOA rights notice"
      - "Creditor identification"

  record_retention:
    applications: "25 months"
    includes:
      - "Application data"
      - "Adverse action notices"
      - "Evaluation criteria"
```

### 6.4 HMDA (Home Mortgage Disclosure Act)

```yaml
hmda_compliance:

  data_collection:
    required_fields:
      - "Application date"
      - "Loan type"
      - "Loan purpose"
      - "Loan amount"
      - "Property address"
      - "Applicant demographics"
      - "Action taken"
      - "Denial reasons"

    demographic_collection:
      ethnicity: "Required collection"
      race: "Required collection"
      sex: "Required collection"
      collection_method: "Visual observation or applicant provided"

  reporting:
    timing: "Annual submission by March 1"
    format: "LAR (Loan Application Register)"

  privacy_considerations:
    public_disclosure: "Aggregated data public"
    individual_privacy: "PII not disclosed"
```

---

## 7. Security Controls Summary

### 7.1 Technical Controls

```yaml
technical_controls:

  authentication:
    borrower_portal:
      method: "Email + Password + MFA"
      mfa_options: ["SMS", "Email", "Authenticator app"]
      session_timeout: "30 minutes inactive"

    staff_access:
      method: "SSO + MFA"
      mfa_required: "Always"
      session_timeout: "15 minutes inactive"

  authorization:
    model: "Role-Based Access Control (RBAC)"
    enforcement: "Application and database level"
    review: "Quarterly access reviews"

  encryption:
    at_rest: "AES-256 (database, files)"
    in_transit: "TLS 1.2+"
    key_management: "AWS KMS"

  logging:
    access_logs: "All PII access"
    audit_logs: "All modifications"
    security_logs: "Authentication, authorization"
    retention: "7 years"

  monitoring:
    intrusion_detection: "Enabled"
    anomaly_detection: "Enabled"
    alerts: "Real-time for critical events"
```

### 7.2 Administrative Controls

```yaml
administrative_controls:

  policies:
    - "Information Security Policy"
    - "Data Classification Policy"
    - "Access Control Policy"
    - "Incident Response Plan"
    - "Business Continuity Plan"

  training:
    security_awareness: "Annual, all employees"
    pii_handling: "Annual, PII handlers"
    role_specific: "As needed"

  vendor_management:
    due_diligence: "Before engagement"
    contracts: "Security requirements included"
    monitoring: "Ongoing oversight"
    audits: "Annual review"

  incident_response:
    plan: "Documented and tested"
    team: "Designated responders"
    notification: "Per regulatory requirements"
```

### 7.3 Physical Controls

```yaml
physical_controls:

  data_center:
    provider: "AWS (SOC2 certified)"
    access: "Restricted, audited"

  office:
    workstations: "Locked when unattended"
    documents: "Secure disposal"
    visitors: "Escorted, logged"
```
