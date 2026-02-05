# Module 07: Compliance Engine - Integrations Specification

## Document Control

| Field | Value |
|-------|-------|
| Module ID | LOS-MOD-07 |
| Module Name | Compliance Engine |
| Version | 1.0.0 |
| Last Updated | 2025-01-15 |
| Status | Draft |
| Author | Senior Architect |

---

## 1. Overview

This document specifies all integrations for the Compliance Engine module, including connections to regulatory systems, internal LOS modules, external data providers, and the events published and consumed for system coordination.

---

## 2. External System Integrations

### 2.1 CFPB HMDA Filing Platform

**Integration ID:** INT-COMP-001

#### 2.1.1 Purpose
Submit annual and quarterly HMDA LAR data to the CFPB for regulatory reporting.

#### 2.1.2 Connection Details

```yaml
System: CFPB HMDA Platform (FFIEC Filing)
Environment:
  Production: https://ffiec.cfpb.gov/filing
  Beta: https://ffiec.beta.cfpb.gov/filing

Authentication:
  Method: Institution Credentials
  Type: Username/Password with MFA
  Session Management: OAuth 2.0 tokens for API access

API Endpoints:
  Base URL: https://ffiec.cfpb.gov/v2/filing

  Upload LAR:
    POST /institutions/{lei}/filings/{period}/submissions
    Content-Type: text/plain
    Body: Pipe-delimited LAR file

  Get Submission Status:
    GET /institutions/{lei}/filings/{period}/submissions/{submissionId}

  Get Validation Results:
    GET /institutions/{lei}/filings/{period}/submissions/{submissionId}/parseErrors
    GET /institutions/{lei}/filings/{period}/submissions/{submissionId}/edits

  Sign Submission:
    POST /institutions/{lei}/filings/{period}/submissions/{submissionId}/sign
```

#### 2.1.3 Data Flow

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│  LOS Compliance │────▶│  HMDA LAR File   │────▶│  CFPB Platform  │
│     Engine      │     │   Generator      │     │     Upload      │
└─────────────────┘     └──────────────────┘     └────────┬────────┘
                                                          │
                                                          ▼
                                                 ┌─────────────────┐
                                                 │   Validation    │
                                                 │    Results      │
                                                 └────────┬────────┘
                                                          │
                        ┌─────────────────────────────────┘
                        ▼
               ┌─────────────────┐
               │  Error Review   │
               │  & Correction   │
               └────────┬────────┘
                        │
                        ▼
               ┌─────────────────┐     ┌─────────────────┐
               │  Resubmission   │────▶│  Certification  │
               │  (if needed)    │     │   & Signing     │
               └─────────────────┘     └─────────────────┘
```

#### 2.1.4 File Format Specification

```yaml
HMDA LAR File Format:
  Delimiter: Pipe (|)
  Encoding: UTF-8
  Line Ending: CRLF or LF

Record Layout:
  1: Record Identifier (2)
  2: LEI (20)
  3: ULI (45)
  4: Application Date (8)
  5: Loan Type (1)
  6: Loan Purpose (2)
  ... [110+ fields total]

Sample Record:
  2|10BXXX1234567890123|10BXXX123456789012345678901234567890123XX|20250115|1|1|1|NA|350000|1...

Transmittal Sheet:
  Record Type: 1
  Contains: Institution information, contact, totals
```

#### 2.1.5 Validation Handling

```yaml
Syntax Errors:
  Description: File format issues
  Action: Fix and resubmit
  Examples:
    - Invalid ULI length
    - Invalid code values
    - Missing required fields

Validity Errors:
  Description: Data inconsistencies
  Action: Fix data and resubmit
  Examples:
    - ULI check digit mismatch
    - Invalid state/county/tract
    - Conflicting values

Quality Edits:
  Description: Unusual but valid values
  Action: Verify or provide justification
  Examples:
    - High rate spread
    - Unusual income
    - Outlier values

Macro Edits:
  Description: Aggregate pattern issues
  Action: Review and verify
  Examples:
    - Unusual product mix
    - Geographic concentration
    - Volume anomalies
```

#### 2.1.6 Error Handling

```yaml
Connection Errors:
  - Retry with exponential backoff
  - Maximum 3 retries
  - Alert compliance team after failure

Upload Errors:
  - Log full error response
  - Parse error details
  - Store for user review

Validation Errors:
  - Store all edit results
  - Map to individual LAR records
  - Queue for correction workflow

Certification Errors:
  - Cannot proceed without signature
  - Notify authorized signatory
  - Track certification deadline
```

---

### 2.2 NMLS (Nationwide Multistate Licensing System)

**Integration ID:** INT-COMP-002

#### 2.2.1 Purpose
Verify MLO licensing status for state compliance requirements.

#### 2.2.2 Connection Details

```yaml
System: NMLS Consumer Access
Environment:
  Production: https://www.nmlsconsumeraccess.org/

Integration Type: Web Service API
Authentication: API Key

Endpoints:
  License Search:
    GET /api/license/search
    Parameters:
      - nmls_id: string
      - state_code: string
      - license_type: string

  License Details:
    GET /api/license/{nmls_id}/details

  License History:
    GET /api/license/{nmls_id}/history
```

#### 2.2.3 Data Retrieved

```yaml
License Information:
  - NMLS ID
  - License status (Active, Inactive, Surrendered, etc.)
  - License type (MLO, Mortgage Broker, etc.)
  - State licenses held
  - Expiration dates
  - Employer information
  - Disciplinary actions
  - Employment history
```

#### 2.2.4 Usage in Compliance

```yaml
State Licensing Verification:
  Trigger: Loan submission with MLO NMLS ID
  Check:
    - MLO has active license in property state
    - License was active at application date
    - MLO is registered with lending institution

  Outcome:
    - Pass: License verified
    - Fail: Compliance violation generated

  Caching:
    - Cache license status for 24 hours
    - Invalidate on state change
    - Manual refresh available
```

---

### 2.3 APOR (Average Prime Offer Rates) Feed

**Integration ID:** INT-COMP-003

#### 2.3.1 Purpose
Retrieve weekly APOR tables for HPML and QM safe harbor determinations.

#### 2.3.2 Connection Details

```yaml
System: FFIEC Rate Spread Calculator / CFPB APOR
Source: https://ffiec.cfpb.gov/tools/rate-spread

Data Feed:
  Format: CSV/JSON
  Frequency: Weekly (published Thursday)
  Historical: Available from 2010

Download URL:
  Current: https://ffiec.cfpb.gov/api/rateSpread
  Historical: https://ffiec.cfpb.gov/api/rateSpread?action_taken_date={date}
```

#### 2.3.3 Data Structure

```yaml
APOR Table:
  Fields:
    - Effective Date
    - Loan Type (Fixed/ARM)
    - Loan Term (in years)
    - Rate

  Example:
    effective_date: 2025-01-13
    loan_type: Fixed
    term: 30
    rate: 5.50

Rate Spread Calculation:
  rate_spread = APR - APOR

  HPML Threshold (First Lien):
    - APOR + 1.5% for QM Safe Harbor
    - APOR + 1.5% for HPML determination

  HPML Threshold (Subordinate):
    - APOR + 3.5%
```

#### 2.3.4 Update Process

```yaml
Automated Update:
  Schedule: Weekly, Friday 6:00 AM ET
  Process:
    1. Download latest APOR tables
    2. Validate data completeness
    3. Store in rate database
    4. Archive previous week
    5. Log update completion

Manual Update:
  Available for off-cycle updates
  Requires compliance approval
  Audit trail maintained

Historical Lookup:
  - Support lookups by lock date
  - Match loan term to table
  - Return appropriate rate
```

---

### 2.4 Census Geocoding Service

**Integration ID:** INT-COMP-004

#### 2.4.1 Purpose
Geocode property addresses to census tract for HMDA reporting.

#### 2.4.2 Connection Details

```yaml
System: Census Bureau Geocoder
URL: https://geocoding.geo.census.gov/geocoder/

Endpoints:
  Single Address:
    GET /geocoder/locations/address
    Parameters:
      - street
      - city
      - state
      - zip
      - benchmark (current/census year)
      - vintage

  Batch Processing:
    POST /geocoder/locations/addressbatch
    Format: CSV upload
    Limit: 10,000 addresses per batch
```

#### 2.4.3 Response Data

```yaml
Geocoding Response:
  matched: true/false
  coordinates:
    latitude: 34.0522
    longitude: -118.2437
  census_data:
    state_fips: "06"
    county_fips: "037"
    tract: "123456"
    block: "1234"

HMDA Census Tract Format:
  Format: SSCCCTTTTTT (11 characters)
  SS: State FIPS code
  CCC: County FIPS code
  TTTTTT: Census tract (6 digits with implied decimal)

  Example: "06037123456" (LA County, Tract 1234.56)
```

#### 2.4.4 Usage

```yaml
HMDA Data Population:
  Trigger: Property address entered/updated
  Process:
    1. Validate address format
    2. Call geocoding service
    3. Retrieve census geography
    4. Populate HMDA fields
    5. Validate tract validity

Batch Processing:
  Trigger: HMDA LAR generation
  Process:
    1. Identify records missing geography
    2. Batch submit addresses
    3. Update records with results
    4. Flag unmatched for manual review
```

---

### 2.5 State Regulatory Systems

**Integration ID:** INT-COMP-005

#### 2.5.1 Overview

State-specific integrations for licensing and filing requirements.

#### 2.5.2 California DBO (DFPI)

```yaml
System: California Department of Financial Protection and Innovation
URL: https://dfpi.ca.gov/

Integration Points:
  - MLO License Verification (via NMLS)
  - Escrow/Settlement tracking
  - Annual report filing (if applicable)

Compliance Reporting:
  - California-specific disclosures tracked
  - MLDS (Mortgage Loan Disclosure Statement) compliance
```

#### 2.5.3 New York DFS

```yaml
System: New York Department of Financial Services
URL: https://www.dfs.ny.gov/

Integration Points:
  - MLO License Verification (via NMLS)
  - MU1 Registration tracking

Compliance Reporting:
  - NY high-cost loan reporting
  - NY Fair Lending Act compliance
```

#### 2.5.4 Texas SML

```yaml
System: Texas Department of Savings and Mortgage Lending
URL: https://www.sml.texas.gov/

Integration Points:
  - MLO License Verification (via NMLS)
  - Home equity loan tracking

Special Requirements:
  - Texas Constitution Article XVI Section 50
  - Home equity fee caps (3% lender fees)
```

---

## 3. Internal LOS Module Integrations

### 3.1 Loan Application Module

**Integration ID:** INT-COMP-INT-001

#### 3.1.1 Data Consumed

```yaml
Loan Data:
  Source: Loan Application Module
  Frequency: Real-time via events

  Data Points:
    Application:
      - application_id
      - application_date
      - application_receipt_timestamp
      - applicant_demographics
      - co_applicant_demographics
      - income_information

    Loan:
      - loan_id
      - loan_number
      - loan_amount
      - loan_type
      - loan_purpose
      - property_type
      - occupancy_type

    Property:
      - property_address
      - property_city
      - property_state
      - property_zip
      - estimated_value

    Borrower:
      - borrower_name
      - borrower_ssn (masked)
      - borrower_dob
      - credit_score
```

#### 3.1.2 Events Consumed

```yaml
Events:
  loan.application.created:
    Triggers: Initialize TRID timeline
    Data: Application details

  loan.application.completed:
    Triggers: Start LE deadline clock
    Data: Completion timestamp

  loan.status.changed:
    Triggers: Milestone-based compliance checks
    Data: New status, timestamp

  loan.data.updated:
    Triggers: Re-run relevant compliance checks
    Data: Changed fields
```

### 3.2 Pricing Engine Module

**Integration ID:** INT-COMP-INT-002

#### 3.2.1 Data Consumed

```yaml
Pricing Data:
  Source: Pricing Engine Module
  Frequency: Real-time

  Data Points:
    - interest_rate
    - apr
    - rate_lock_date
    - rate_lock_expiration
    - discount_points
    - origination_fee
    - lender_credits
    - total_loan_costs
```

#### 3.2.2 Usage

```yaml
QM Calculations:
  - APR vs APOR comparison
  - Safe harbor determination
  - Points and fees percentage

HPML Determination:
  - Rate spread calculation
  - First lien vs subordinate threshold

HMDA Data:
  - Interest rate reporting
  - Rate spread reporting
  - Total loan costs
  - Discount points
```

### 3.3 Document Generation Module

**Integration ID:** INT-COMP-INT-003

#### 3.3.1 Data Provided

```yaml
Disclosure Requirements:
  To: Document Generation Module

  Data Provided:
    LE Generation:
      - le_required_by_date
      - initial_le_compliant
      - fee_details
      - tolerance_categories

    CD Generation:
      - cd_required_by_date
      - earliest_closing_date
      - fee_comparison_to_le
      - tolerance_status
      - cure_amount (if needed)

    State Disclosures:
      - state_specific_requirements
      - high_cost_status
      - required_disclosures_list
```

#### 3.3.2 Events Consumed

```yaml
Events:
  document.disclosure.generated:
    Data:
      - document_id
      - disclosure_type (LE, CD)
      - version_number
      - generation_timestamp
    Action: Update TRID timeline, record disclosure

  document.disclosure.delivered:
    Data:
      - document_id
      - delivery_method
      - delivery_timestamp
      - tracking_info
    Action: Calculate receipt date, update timeline

  document.disclosure.acknowledged:
    Data:
      - document_id
      - acknowledgment_timestamp
      - acknowledgment_method
    Action: Confirm receipt, update timeline
```

### 3.4 Underwriting Module

**Integration ID:** INT-COMP-INT-004

#### 3.4.1 Data Consumed

```yaml
Underwriting Data:
  Source: Underwriting Module

  Data Points:
    Decision:
      - decision_type (Approve, Deny, Suspend)
      - decision_date
      - underwriter_id
      - conditions_list

    Analysis:
      - dti_ratio (front/back)
      - ltv_ratio
      - cltv_ratio
      - aus_findings
      - credit_score_used

    Income/Employment:
      - verified_income
      - employment_verified
      - income_documentation_type
```

#### 3.4.2 Usage

```yaml
ATR Documentation:
  - 8 factors verification status
  - Income documentation completeness
  - Employment verification status

QM DTI:
  - DTI calculation for QM
  - DTI threshold compliance

ECOA:
  - Adverse action trigger
  - Denial reason tracking

HMDA:
  - Action taken code
  - Denial reasons
  - AUS results
```

### 3.5 Fee Management Module

**Integration ID:** INT-COMP-INT-005

#### 3.5.1 Data Consumed

```yaml
Fee Data:
  Source: Fee Management Module

  Data Points:
    Fees:
      - fee_code
      - fee_description
      - fee_amount
      - fee_category
      - tolerance_category
      - provider_selected_by
      - affiliated_provider

    Fee Changes:
      - original_amount
      - current_amount
      - change_reason
      - changed_circumstance_id
```

#### 3.5.2 Usage

```yaml
Fee Tolerance:
  - Compare LE to CD fees
  - Calculate tolerance variances
  - Determine cure requirements

QM Points and Fees:
  - Calculate total points and fees
  - Apply exclusions
  - Check threshold compliance

HMDA:
  - Total loan costs
  - Origination charges
  - Discount points
  - Lender credits
```

### 3.6 Closing Module

**Integration ID:** INT-COMP-INT-006

#### 3.6.1 Events Consumed

```yaml
Events:
  closing.scheduled:
    Data:
      - scheduled_closing_date
      - scheduled_closing_time
    Action: Calculate CD deadline, verify waiting period

  closing.cd.issued:
    Data:
      - cd_document_id
      - cd_version
      - issuance_timestamp
    Action: Update TRID timeline, start waiting period

  closing.completed:
    Data:
      - actual_closing_date
      - actual_closing_timestamp
      - funding_date
    Action: Finalize HMDA data, complete timeline

  closing.rescission.period.started:
    Data:
      - start_date
      - end_date
    Action: Track rescission period, prevent funding
```

---

## 4. Events Published

### 4.1 Compliance Check Events

```yaml
compliance.check.started:
  Description: Compliance check execution started
  Payload:
    check_id: uuid
    loan_id: uuid
    check_type: string
    started_at: timestamp
  Consumers:
    - Audit Module
    - Workflow Module

compliance.check.completed:
  Description: Compliance check execution completed
  Payload:
    check_id: uuid
    loan_id: uuid
    check_type: string
    overall_status: string (PASSED, FAILED, WARNING)
    violations_count: integer
    completed_at: timestamp
  Consumers:
    - Loan Application Module
    - Workflow Module
    - Notification Module
    - Dashboard Module

compliance.check.failed:
  Description: Compliance check encountered error
  Payload:
    check_id: uuid
    loan_id: uuid
    error_code: string
    error_message: string
    failed_at: timestamp
  Consumers:
    - Audit Module
    - Alert Module
```

### 4.2 Violation Events

```yaml
compliance.violation.detected:
  Description: New compliance violation found
  Payload:
    violation_id: uuid
    check_id: uuid
    loan_id: uuid
    loan_number: string
    rule_code: string
    rule_name: string
    regulation_type: string
    severity_level: string (CRITICAL, HIGH, MEDIUM, LOW)
    violation_description: string
    requires_override: boolean
    detected_at: timestamp
  Consumers:
    - Notification Module (alerts)
    - Workflow Module (tasks)
    - Dashboard Module (metrics)
    - Loan Application Module (status)

compliance.violation.resolved:
  Description: Violation has been resolved
  Payload:
    violation_id: uuid
    loan_id: uuid
    resolution_type: string (OVERRIDE, REMEDIATION, DATA_CORRECTION)
    resolved_by: uuid
    resolved_at: timestamp
  Consumers:
    - Workflow Module
    - Dashboard Module
    - Audit Module

compliance.violation.escalated:
  Description: Violation escalated to higher level
  Payload:
    violation_id: uuid
    loan_id: uuid
    previous_level: integer
    new_level: integer
    escalation_reason: string
    escalated_at: timestamp
  Consumers:
    - Notification Module
    - Workflow Module
```

### 4.3 Override Events

```yaml
compliance.override.requested:
  Description: Override request submitted
  Payload:
    override_id: uuid
    violation_id: uuid
    loan_id: uuid
    override_type: string
    requested_by: uuid
    requested_at: timestamp
  Consumers:
    - Workflow Module (approval tasks)
    - Notification Module (approver alerts)

compliance.override.approved:
  Description: Override request approved
  Payload:
    override_id: uuid
    violation_id: uuid
    loan_id: uuid
    approved_by: uuid
    approval_level: integer
    conditions: array
    approved_at: timestamp
  Consumers:
    - Loan Application Module
    - Workflow Module
    - Audit Module

compliance.override.denied:
  Description: Override request denied
  Payload:
    override_id: uuid
    violation_id: uuid
    loan_id: uuid
    denied_by: uuid
    denial_reason: string
    denied_at: timestamp
  Consumers:
    - Notification Module
    - Workflow Module
```

### 4.4 TRID Events

```yaml
trid.le.deadline.approaching:
  Description: LE deadline within 24 hours
  Payload:
    timeline_id: uuid
    loan_id: uuid
    loan_number: string
    deadline_date: date
    hours_remaining: integer
  Consumers:
    - Notification Module
    - Dashboard Module

trid.le.deadline.missed:
  Description: LE deadline has passed
  Payload:
    timeline_id: uuid
    loan_id: uuid
    loan_number: string
    deadline_date: date
    violation_id: uuid
  Consumers:
    - Notification Module
    - Compliance Dashboard
    - Management Alerts

trid.cd.waiting.period.started:
  Description: CD waiting period has begun
  Payload:
    timeline_id: uuid
    loan_id: uuid
    earliest_closing_date: date
    cd_receipt_date: date
  Consumers:
    - Closing Module
    - Calendar Module

trid.tolerance.violation:
  Description: Fee tolerance exceeded
  Payload:
    tracking_id: uuid
    loan_id: uuid
    tolerance_type: string (ZERO, TEN_PERCENT)
    cure_amount: decimal
    affected_fees: array
  Consumers:
    - Fee Management Module
    - Document Generation Module
```

### 4.5 HMDA Events

```yaml
hmda.data.validated:
  Description: HMDA data validation completed
  Payload:
    hmda_id: uuid
    loan_id: uuid
    uli: string
    validation_status: string (VALID, SYNTAX_ERROR, VALIDITY_ERROR)
    errors: array
    warnings: array
  Consumers:
    - HMDA Dashboard
    - Notification Module

hmda.submission.created:
  Description: HMDA submission file generated
  Payload:
    submission_id: uuid
    lei: string
    reporting_year: integer
    record_count: integer
    file_name: string
  Consumers:
    - Compliance Dashboard
    - Audit Module

hmda.submission.submitted:
  Description: HMDA submitted to CFPB
  Payload:
    submission_id: uuid
    cfpb_submission_id: string
    submitted_at: timestamp
    submitted_by: uuid
  Consumers:
    - Compliance Dashboard
    - Management Reports

hmda.submission.accepted:
  Description: CFPB accepted HMDA submission
  Payload:
    submission_id: uuid
    cfpb_submission_id: string
    accepted_at: timestamp
    certification_deadline: date
  Consumers:
    - Notification Module
    - Compliance Dashboard

hmda.submission.rejected:
  Description: CFPB rejected HMDA submission
  Payload:
    submission_id: uuid
    cfpb_submission_id: string
    rejection_reason: string
    errors: array
    rejected_at: timestamp
  Consumers:
    - Notification Module (alerts)
    - Compliance Dashboard
    - Management Alerts
```

### 4.6 QM Events

```yaml
qm.calculation.completed:
  Description: QM/ATR calculation completed
  Payload:
    qm_id: uuid
    loan_id: uuid
    is_qualified_mortgage: boolean
    qm_type: string
    qm_status: string (QM_SAFE_HARBOR, QM_REBUTTABLE, NON_QM)
    points_and_fees_percentage: decimal
    dti_ratio: decimal
  Consumers:
    - Loan Application Module
    - Secondary Marketing Module
    - Dashboard Module

qm.hpml.determination:
  Description: HPML status determined
  Payload:
    loan_id: uuid
    is_hpml: boolean
    rate_spread: decimal
    escrow_required: boolean
  Consumers:
    - Escrow Module
    - Document Generation Module

qm.hoepa.determination:
  Description: HOEPA status determined
  Payload:
    loan_id: uuid
    is_hoepa: boolean
    triggers_met: array
  Consumers:
    - Document Generation Module
    - Compliance Dashboard
    - Management Alerts
```

### 4.7 Fair Lending Events

```yaml
fair_lending.analysis.completed:
  Description: Fair lending analysis completed
  Payload:
    analysis_id: uuid
    analysis_type: string
    loan_id: uuid (if individual)
    risk_level: string
    findings_count: integer
  Consumers:
    - Compliance Dashboard
    - Management Reports

fair_lending.risk.elevated:
  Description: Fair lending risk level increased
  Payload:
    analysis_id: uuid
    loan_id: uuid
    previous_risk_level: string
    new_risk_level: string
    risk_factors: array
  Consumers:
    - Notification Module (compliance alerts)
    - Management Alerts
    - Audit Module

fair_lending.investigation.required:
  Description: Fair lending investigation needed
  Payload:
    analysis_id: uuid
    investigation_type: string
    affected_loans: array
    finding_summary: string
  Consumers:
    - Workflow Module
    - Compliance Officers
    - Legal Team
```

---

## 5. Event Consumption

### 5.1 Subscribed Events

```yaml
Loan Events:
  loan.application.created:
    Action: Initialize TRID timeline

  loan.application.completed:
    Action: Start LE deadline tracking

  loan.status.changed:
    Action: Run milestone-based compliance checks

  loan.data.updated:
    Action: Re-validate affected compliance rules

Pricing Events:
  pricing.rate.locked:
    Action: Update QM calculations, potential LE revision

  pricing.apr.calculated:
    Action: Update HPML/HOEPA determination

Document Events:
  document.le.generated:
    Action: Update TRID timeline

  document.le.delivered:
    Action: Calculate receipt date

  document.cd.generated:
    Action: Update TRID timeline, check waiting period

  document.cd.delivered:
    Action: Calculate earliest closing date

Underwriting Events:
  underwriting.decision.made:
    Action: Update HMDA action taken, ECOA timing

  underwriting.conditions.cleared:
    Action: Re-run QM/ATR verification

Closing Events:
  closing.date.scheduled:
    Action: Verify CD timing compliance

  closing.completed:
    Action: Finalize HMDA data, complete timelines
```

---

## 6. Integration Error Handling

### 6.1 External System Failures

```yaml
CFPB Platform Unavailable:
  Detection: HTTP 5xx or connection timeout
  Response:
    - Retry with exponential backoff
    - Queue submission for later
    - Alert compliance team after 3 failures
    - Continue batch processing
  Recovery:
    - Automatic retry when system available
    - Manual resubmission option

NMLS Unavailable:
  Detection: API timeout or error
  Response:
    - Use cached license data if < 24 hours
    - Flag for manual verification
    - Continue processing with warning
  Recovery:
    - Refresh cache when available
    - Re-verify flagged loans

Geocoding Service Unavailable:
  Detection: Service error
  Response:
    - Queue for batch processing
    - Flag for manual entry
    - Continue with partial data
  Recovery:
    - Batch retry queued addresses
```

### 6.2 Data Validation Failures

```yaml
Invalid Loan Data:
  Detection: Required field missing or invalid
  Response:
    - Log validation error
    - Publish error event
    - Mark compliance check as incomplete
    - Create workflow task for correction

Stale Data:
  Detection: Data timestamp > 24 hours for real-time fields
  Response:
    - Request fresh data from source module
    - Use stale data with warning if unavailable
    - Flag in compliance report

Conflicting Data:
  Detection: Inconsistent values between modules
  Response:
    - Use primary source (defined per field)
    - Log conflict for review
    - Create reconciliation task
```

---

## 7. Integration Monitoring

### 7.1 Health Checks

```yaml
External Systems:
  CFPB Platform:
    Check: GET /health endpoint
    Frequency: Every 5 minutes
    Alert: After 3 consecutive failures

  NMLS:
    Check: License lookup with test ID
    Frequency: Every 15 minutes
    Alert: After 2 consecutive failures

  Census Geocoder:
    Check: Geocode known address
    Frequency: Every 30 minutes
    Alert: After 3 consecutive failures

Internal Modules:
  Loan Application:
    Check: Event subscription health
    Frequency: Every minute
    Alert: Event lag > 5 minutes

  Document Generation:
    Check: API availability
    Frequency: Every 2 minutes
    Alert: After 2 consecutive failures
```

### 7.2 Metrics Tracked

```yaml
Integration Metrics:
  - API call success rate
  - Average response time
  - Error rate by type
  - Queue depth (pending operations)
  - Event processing lag

HMDA Metrics:
  - Records pending validation
  - Records pending submission
  - Validation error rate
  - Resubmission rate

TRID Metrics:
  - LE on-time rate
  - CD on-time rate
  - Tolerance violation rate
  - Cure rate
```

---

## 8. Security Considerations

### 8.1 Authentication & Authorization

```yaml
External APIs:
  - All connections use TLS 1.3
  - API keys rotated quarterly
  - OAuth tokens refreshed per session
  - MFA required for CFPB platform

Internal Events:
  - Events signed with service account
  - Event payloads encrypted at rest
  - Consumer authentication required
```

### 8.2 Data Protection

```yaml
Sensitive Data:
  - SSN masked in transit and logs
  - Demographic data encrypted
  - Financial data encrypted
  - PII access logged

Transmission:
  - All external calls over HTTPS
  - Internal events over encrypted channels
  - File transfers via secure protocols
```

---

## 9. Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | Senior Architect | Initial specification |
