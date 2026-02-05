# Module 11: Reporting & Analytics - Business Rules

## Overview

This document defines the business rules governing the Reporting & Analytics module, including standard report definitions, KPI calculations, SLA definitions, data aggregation rules, and regulatory report requirements.

---

## Table of Contents

1. [Standard Report Definitions](#1-standard-report-definitions)
2. [KPI Calculations](#2-kpi-calculations)
3. [SLA Definitions and Tracking](#3-sla-definitions-and-tracking)
4. [Data Aggregation Rules](#4-data-aggregation-rules)
5. [Report Access Rules](#5-report-access-rules)
6. [Export Format Rules](#6-export-format-rules)
7. [Regulatory Report Requirements](#7-regulatory-report-requirements)
8. [Dashboard Rules](#8-dashboard-rules)
9. [Scheduling Rules](#9-scheduling-rules)

---

## 1. Standard Report Definitions

### 1.1 Pipeline Reports

#### BR-RPT-001: Pipeline Summary Report

**Description:** Provides an overview of all loans in the active pipeline by status.

| Rule ID | Rule Description |
|---------|------------------|
| BR-RPT-001.1 | Pipeline includes all loans with status NOT IN (FUNDED, DENIED, WITHDRAWN, CANCELLED) |
| BR-RPT-001.2 | Loan counts and volumes must be aggregated by current status |
| BR-RPT-001.3 | "Days in Status" calculated as calendar days from last status change |
| BR-RPT-001.4 | Loans with lock expiration within 7 days must be flagged |
| BR-RPT-001.5 | Report must refresh data no more than 15 minutes old |

**Standard Columns:**
- Loan Number
- Borrower Name
- Property Address
- Loan Amount
- Loan Type
- Status
- Milestone
- Days in Status
- Lock Expiration Date
- Expected Closing Date
- Loan Officer
- Processor
- Underwriter

**Default Filters:**
- Organization/Branch hierarchy based on user access
- Date range defaults to current pipeline (no date filter)

---

#### BR-RPT-002: Pipeline Detail Report

**Description:** Detailed listing of all pipeline loans with comprehensive loan information.

| Rule ID | Rule Description |
|---------|------------------|
| BR-RPT-002.1 | All standard pipeline columns plus extended loan details |
| BR-RPT-002.2 | Includes rate lock information when applicable |
| BR-RPT-002.3 | Shows outstanding conditions count and critical conditions |
| BR-RPT-002.4 | Includes calculated fields for days-to-close and variance from target |
| BR-RPT-002.5 | Supports drill-down to individual loan detail |

**Extended Columns:**
- Product Name
- Interest Rate
- Rate Lock Status
- Lock Expiration Date
- Total Conditions
- Outstanding Conditions
- Critical Conditions
- Application Date
- Approval Date
- Clear to Close Date
- Scheduled Closing Date
- Days to Expected Close
- LTV Ratio
- DTI Ratio
- Credit Score

---

#### BR-RPT-003: Lock Expiration Report

**Description:** Identifies loans with rate locks expiring within a specified window.

| Rule ID | Rule Description |
|---------|------------------|
| BR-RPT-003.1 | Default window is 14 calendar days from current date |
| BR-RPT-003.2 | Expired locks must be highlighted in RED |
| BR-RPT-003.3 | Locks expiring within 3 days must be highlighted in YELLOW |
| BR-RPT-003.4 | Sort order defaults to lock expiration date ascending |
| BR-RPT-003.5 | Include extension eligibility status |

---

### 1.2 Production Reports

#### BR-RPT-010: Production Summary Report

**Description:** Summarizes funded loan production by various dimensions.

| Rule ID | Rule Description |
|---------|------------------|
| BR-RPT-010.1 | Production = loans with status FUNDED and funded_date within period |
| BR-RPT-010.2 | Volume = SUM(loan_amount) for funded loans |
| BR-RPT-010.3 | Unit count = COUNT of funded loans |
| BR-RPT-010.4 | Default period is Month-to-Date (MTD) |
| BR-RPT-010.5 | Support aggregation by: Branch, Loan Officer, Channel, Product, Loan Type |
| BR-RPT-010.6 | Include comparison to prior period and same period prior year |

**Production Metrics:**
```
Funded Units = COUNT(loans WHERE status = 'FUNDED' AND funded_date WITHIN period)
Funded Volume = SUM(loan_amount WHERE status = 'FUNDED' AND funded_date WITHIN period)
Average Loan Size = Funded Volume / Funded Units
```

---

#### BR-RPT-011: Loan Officer Production Report

**Description:** Individual loan officer production performance report.

| Rule ID | Rule Description |
|---------|------------------|
| BR-RPT-011.1 | Attribution based on loan_officer_id at time of funding |
| BR-RPT-011.2 | Include applications taken, in-process, funded, and fallout |
| BR-RPT-011.3 | Calculate pull-through rate per loan officer |
| BR-RPT-011.4 | Include average cycle time from application to funding |
| BR-RPT-011.5 | Compare to individual targets if defined |
| BR-RPT-011.6 | Show ranking within branch and organization |

**Calculation Rules:**
```
Pull-Through Rate = (Funded Loans / Applications Received) * 100
Average Cycle Time = AVG(funded_date - application_date) in calendar days
Conversion Rate = (Funded Loans / Locked Loans) * 100
```

---

#### BR-RPT-012: Channel Production Report

**Description:** Production summary by origination channel.

| Rule ID | Rule Description |
|---------|------------------|
| BR-RPT-012.1 | Channels include: RETAIL, WHOLESALE, CORRESPONDENT, CONSUMER_DIRECT |
| BR-RPT-012.2 | Each channel shows volume, units, and market share |
| BR-RPT-012.3 | Include trend analysis for last 12 months |
| BR-RPT-012.4 | Compare to channel targets |

---

### 1.3 Compliance Reports

#### BR-RPT-020: Disclosure Tracking Report

**Description:** Tracks disclosure delivery compliance (TRID/TILA-RESPA).

| Rule ID | Rule Description |
|---------|------------------|
| BR-RPT-020.1 | Track Loan Estimate (LE) initial delivery - 3 business day requirement |
| BR-RPT-020.2 | Track LE re-disclosure for valid changed circumstances |
| BR-RPT-020.3 | Track Closing Disclosure (CD) - 3 business day requirement before closing |
| BR-RPT-020.4 | Flag all tolerance violations |
| BR-RPT-020.5 | Calculate compliance rate by period |

**Business Day Calculation:**
```
Business Days = Calendar Days - Weekends - Federal Holidays
Application Date = Date application received with all required information
LE Due Date = Application Date + 3 Business Days
CD Due Date = Consummation Date - 3 Business Days (or delivery date for waiting period)
```

---

#### BR-RPT-021: ECOA Adverse Action Report

**Description:** Tracks adverse action notice compliance.

| Rule ID | Rule Description |
|---------|------------------|
| BR-RPT-021.1 | Adverse action required within 30 days of completed application |
| BR-RPT-021.2 | Track denial reason codes and frequency |
| BR-RPT-021.3 | Ensure all denied/withdrawn loans have proper documentation |
| BR-RPT-021.4 | Flag loans missing required adverse action notices |

---

#### BR-RPT-022: Fair Lending Analysis Report

**Description:** Statistical analysis for fair lending compliance.

| Rule ID | Rule Description |
|---------|------------------|
| BR-RPT-022.1 | Analyze approval/denial rates by protected class |
| BR-RPT-022.2 | Calculate pricing disparities by protected class |
| BR-RPT-022.3 | Include statistical significance testing |
| BR-RPT-022.4 | Identify outliers requiring further review |
| BR-RPT-022.5 | Access restricted to Compliance role only |

---

### 1.4 Operational Reports

#### BR-RPT-030: Condition Tracking Report

**Description:** Tracks outstanding conditions and clearing performance.

| Rule ID | Rule Description |
|---------|------------------|
| BR-RPT-030.1 | List all loans with outstanding conditions |
| BR-RPT-030.2 | Categorize by condition type: Prior to Doc, Prior to Fund, Post-Close |
| BR-RPT-030.3 | Calculate average days to clear by condition type |
| BR-RPT-030.4 | Flag conditions outstanding > 7 days |
| BR-RPT-030.5 | Show responsible party for each condition |

---

#### BR-RPT-031: Underwriting Turnaround Report

**Description:** Measures underwriting decision turnaround time.

| Rule ID | Rule Description |
|---------|------------------|
| BR-RPT-031.1 | Turnaround = Time from submission to decision |
| BR-RPT-031.2 | Exclude time in "Pending Documents" status |
| BR-RPT-031.3 | Calculate by underwriter, loan type, and product |
| BR-RPT-031.4 | Include first-decision vs. final-decision metrics |
| BR-RPT-031.5 | Benchmark against SLA targets |

---

## 2. KPI Calculations

### 2.1 Volume KPIs

#### KPI-001: Total Pipeline Volume

```yaml
KPI Code: PIPELINE_TOTAL_VOLUME
Name: Total Pipeline Volume
Category: VOLUME
Calculation Type: SUM
Formula: SUM(loan_amount) WHERE status IN ('PROCESSING', 'UNDERWRITING', 'APPROVED', 'CLOSING', 'CLEAR_TO_CLOSE', 'DOCS_OUT')
Unit: CURRENCY
Target Direction: HIGHER
Drill-Down Dimensions:
  - Status
  - Branch
  - Loan Officer
  - Loan Type
  - Channel
```

---

#### KPI-002: Applications Received

```yaml
KPI Code: APPLICATIONS_RECEIVED
Name: Applications Received
Category: VOLUME
Calculation Type: COUNT
Formula: COUNT(loans) WHERE application_date WITHIN period
Unit: COUNT
Target Direction: HIGHER
Aggregation Levels:
  - DAILY
  - WEEKLY
  - MONTHLY
Comparison: PERIOD_OVER_PERIOD, YEAR_OVER_YEAR
```

---

#### KPI-003: Funded Volume

```yaml
KPI Code: FUNDED_VOLUME
Name: Funded Loan Volume
Category: VOLUME
Calculation Type: SUM
Formula: SUM(loan_amount) WHERE status = 'FUNDED' AND funded_date WITHIN period
Unit: CURRENCY
Target: Monthly target from budget
Target Direction: HIGHER
```

---

### 2.2 Velocity KPIs

#### KPI-010: Average Cycle Time

```yaml
KPI Code: AVG_CYCLE_TIME
Name: Average Cycle Time (Days to Fund)
Category: VELOCITY
Calculation Type: AVERAGE
Formula: AVG(funded_date - application_date) in calendar days
         WHERE status = 'FUNDED' AND funded_date WITHIN period
Unit: DAYS
Target: 30 days
Target Direction: LOWER
Thresholds:
  GREEN: <= 30
  YELLOW: 31-40
  RED: > 40
Exclusions:
  - Construction loans
  - Non-delegated correspondent loans
```

---

#### KPI-011: Average Days in Underwriting

```yaml
KPI Code: AVG_DAYS_UNDERWRITING
Name: Average Days in Underwriting
Category: VELOCITY
Calculation Type: AVERAGE
Formula: AVG(underwriting_complete_date - underwriting_submit_date) in business days
Unit: DAYS
Target: 3 business days
Target Direction: LOWER
Exclusions:
  - Time in "Suspended" status
  - Time awaiting additional documents
```

---

#### KPI-012: Average Days to Clear to Close

```yaml
KPI Code: AVG_DAYS_TO_CTC
Name: Average Days from Approval to Clear to Close
Category: VELOCITY
Calculation Type: AVERAGE
Formula: AVG(clear_to_close_date - approval_date) in calendar days
Unit: DAYS
Target: 7 days
Target Direction: LOWER
```

---

### 2.3 Efficiency KPIs

#### KPI-020: Pull-Through Rate

```yaml
KPI Code: PULL_THROUGH_RATE
Name: Pull-Through Rate
Category: EFFICIENCY
Calculation Type: PERCENTAGE
Formula: (COUNT(FUNDED) / COUNT(APPLICATIONS)) * 100
         WHERE application_date WITHIN [period - 90 days]
         Note: Uses 90-day lookback to allow time for funding
Unit: PERCENTAGE
Target: 75%
Target Direction: HIGHER
Thresholds:
  GREEN: >= 75
  YELLOW: 65-74
  RED: < 65
Components:
  Numerator: Funded loans from cohort
  Denominator: Total applications in cohort
```

---

#### KPI-021: Fallout Rate

```yaml
KPI Code: FALLOUT_RATE
Name: Fallout Rate
Category: EFFICIENCY
Calculation Type: PERCENTAGE
Formula: (COUNT(WITHDRAWN + DENIED + CANCELLED) / COUNT(APPLICATIONS)) * 100
Unit: PERCENTAGE
Target: 25%
Target Direction: LOWER
Breakdown Required:
  - By fallout reason
  - By stage at fallout
```

---

#### KPI-022: Lock Fallout Rate

```yaml
KPI Code: LOCK_FALLOUT_RATE
Name: Lock Fallout Rate
Category: EFFICIENCY
Calculation Type: PERCENTAGE
Formula: (COUNT(locked loans NOT FUNDED) / COUNT(locked loans)) * 100
         WHERE lock_date WITHIN [period - 60 days]
Unit: PERCENTAGE
Target: 10%
Target Direction: LOWER
```

---

### 2.4 Quality KPIs

#### KPI-030: First-Time Approval Rate

```yaml
KPI Code: FIRST_TIME_APPROVAL
Name: First-Time Approval Rate
Category: QUALITY
Calculation Type: PERCENTAGE
Formula: (COUNT(first decision = APPROVED) / COUNT(underwriting decisions)) * 100
Unit: PERCENTAGE
Target: 80%
Target Direction: HIGHER
Exclusions:
  - Counter-offers
  - Conditional approvals requiring major changes
```

---

#### KPI-031: Condition Count per Loan

```yaml
KPI Code: AVG_CONDITIONS
Name: Average Conditions per Loan
Category: QUALITY
Calculation Type: AVERAGE
Formula: AVG(COUNT(conditions)) per loan at initial approval
Unit: COUNT
Target: 12
Target Direction: LOWER
Breakdown:
  - By loan type
  - By product
  - By underwriter
```

---

#### KPI-032: Defect Rate

```yaml
KPI Code: DEFECT_RATE
Name: Post-Close Defect Rate
Category: QUALITY
Calculation Type: PERCENTAGE
Formula: (COUNT(loans with defects) / COUNT(funded loans)) * 100
         WHERE defect_discovered_date WITHIN period
Unit: PERCENTAGE
Target: 2%
Target Direction: LOWER
Defect Categories:
  - Credit defects
  - Income defects
  - Asset defects
  - Property defects
  - Compliance defects
```

---

### 2.5 Compliance KPIs

#### KPI-040: Initial LE Delivery Compliance

```yaml
KPI Code: LE_DELIVERY_COMPLIANCE
Name: Initial LE Delivery Compliance Rate
Category: COMPLIANCE
Calculation Type: PERCENTAGE
Formula: (COUNT(LE delivered within 3 business days) / COUNT(applications)) * 100
Unit: PERCENTAGE
Target: 100%
Target Direction: HIGHER
Regulatory: TRID
Critical: Yes - 100% required
Thresholds:
  GREEN: 100
  YELLOW: 98-99
  RED: < 98
```

---

#### KPI-041: CD Delivery Compliance

```yaml
KPI Code: CD_DELIVERY_COMPLIANCE
Name: CD Delivery Compliance Rate
Category: COMPLIANCE
Calculation Type: PERCENTAGE
Formula: (COUNT(CD delivered >= 3 business days before closing) / COUNT(closings)) * 100
Unit: PERCENTAGE
Target: 100%
Target Direction: HIGHER
Regulatory: TRID
Critical: Yes
```

---

#### KPI-042: HMDA Reportable Accuracy

```yaml
KPI Code: HMDA_ACCURACY
Name: HMDA Data Accuracy Rate
Category: COMPLIANCE
Calculation Type: PERCENTAGE
Formula: (COUNT(records without HMDA errors) / COUNT(HMDA reportable loans)) * 100
Unit: PERCENTAGE
Target: 99.5%
Target Direction: HIGHER
Regulatory: HMDA
```

---

## 3. SLA Definitions and Tracking

### 3.1 Disclosure SLAs

#### SLA-001: Initial Loan Estimate Delivery

```yaml
SLA Code: INITIAL_LE_DELIVERY
Name: Initial Loan Estimate Delivery
Category: DISCLOSURE
Type: DEADLINE
Regulatory: TRID

Measurement:
  Start Event: Application received with all required information
  End Event: LE delivered to borrower (email, mail, or in-person)
  Target: 3 business days
  Measurement Unit: BUSINESS_DAYS

Business Days Definition:
  - Excludes Saturdays, Sundays
  - Excludes Federal holidays
  - If application received after 5 PM local time, counts next business day

Thresholds:
  GREEN: Delivered within 2 business days
  YELLOW: Delivered on day 3
  RED: Not delivered by end of day 3 (BREACH)

Escalation:
  - Day 2: Alert to processor
  - Day 3 AM: Alert to supervisor
  - Day 3 3PM: Alert to compliance
```

---

#### SLA-002: Closing Disclosure Delivery

```yaml
SLA Code: CD_DELIVERY
Name: Closing Disclosure Delivery
Category: DISCLOSURE
Type: DEADLINE
Regulatory: TRID

Measurement:
  Start Event: Clear to Close
  End Event: CD delivered to borrower
  Target: CD must be delivered >= 3 business days before consummation

Waiting Period:
  - 3 business day waiting period begins day AFTER delivery
  - Saturday counts as business day for waiting period ONLY
  - Must be delivered based on scheduled closing date

Thresholds:
  GREEN: Delivered >= 5 days before closing
  YELLOW: Delivered 4 days before closing
  RED: Delivered < 4 days before closing (risk of delay)

Monitoring:
  - Alert at Clear to Close if closing < 5 days away
```

---

### 3.2 Processing SLAs

#### SLA-010: Initial Document Review

```yaml
SLA Code: INITIAL_DOC_REVIEW
Name: Initial Document Review
Category: PROCESSING
Type: TURNAROUND

Measurement:
  Start Event: Document uploaded
  End Event: Document reviewed/conditions issued
  Target: 24 hours (business hours)

Business Hours:
  - 8 AM - 6 PM local time
  - Monday - Friday only

Thresholds:
  GREEN: <= 12 hours
  YELLOW: 12-24 hours
  RED: > 24 hours
```

---

#### SLA-011: Condition Response Time

```yaml
SLA Code: CONDITION_RESPONSE
Name: Condition Response Time
Category: PROCESSING
Type: TURNAROUND

Measurement:
  Start Event: Condition document received
  End Event: Condition cleared or follow-up issued
  Target: 4 business hours

Priority Adjustment:
  - Prior to Fund conditions: 2 business hours
  - Critical conditions: 1 business hour
```

---

### 3.3 Underwriting SLAs

#### SLA-020: Initial Underwriting Decision

```yaml
SLA Code: UW_INITIAL_DECISION
Name: Initial Underwriting Decision
Category: UNDERWRITING
Type: TURNAROUND

Measurement:
  Start Event: File submitted to underwriting
  End Event: Initial decision rendered
  Target: 48 hours (business hours)

Exclusions:
  - Time file suspended for missing critical items
  - Time awaiting appraisal

Product Adjustments:
  - Jumbo loans: 72 hours
  - Non-QM: 72 hours
  - FHA/VA: 48 hours

Thresholds:
  GREEN: <= 24 hours
  YELLOW: 24-48 hours
  RED: > 48 hours
```

---

#### SLA-021: Re-Underwriting Decision

```yaml
SLA Code: UW_RESUBMIT_DECISION
Name: Re-Underwriting Decision
Category: UNDERWRITING
Type: TURNAROUND

Measurement:
  Start Event: File resubmitted after conditions cleared
  End Event: Decision rendered
  Target: 24 hours (business hours)

Thresholds:
  GREEN: <= 12 hours
  YELLOW: 12-24 hours
  RED: > 24 hours
```

---

### 3.4 Closing SLAs

#### SLA-030: Clear to Close to Docs

```yaml
SLA Code: CTC_TO_DOCS
Name: Clear to Close to Docs Out
Category: CLOSING
Type: TURNAROUND

Measurement:
  Start Event: Clear to Close status
  End Event: Closing documents sent
  Target: 24 hours

Dependencies:
  - Title commitment received
  - Closing scheduled
  - All fees finalized
```

---

#### SLA-031: Funding Turnaround

```yaml
SLA Code: FUNDING_TURNAROUND
Name: Funding Turnaround
Category: CLOSING
Type: TURNAROUND

Measurement:
  Start Event: Signed docs received
  End Event: Loan funded
  Target: 24 hours

Exclusions:
  - Rescission period for refinances (3 days)

Thresholds:
  GREEN: Same day
  YELLOW: Next business day
  RED: > 24 hours
```

---

### 3.5 SLA Tracking Rules

#### BR-SLA-001: SLA Start Trigger

| Rule ID | Rule Description |
|---------|------------------|
| BR-SLA-001.1 | SLA tracking automatically starts when start event occurs |
| BR-SLA-001.2 | Start timestamp captured from system event or status change |
| BR-SLA-001.3 | Multiple SLAs can track simultaneously for same entity |
| BR-SLA-001.4 | SLA assignment based on entity assignment at start time |

---

#### BR-SLA-002: Business Hours Calculation

| Rule ID | Rule Description |
|---------|------------------|
| BR-SLA-002.1 | Business hours defined as 8 AM - 6 PM in organization timezone |
| BR-SLA-002.2 | Federal holidays excluded from business day calculations |
| BR-SLA-002.3 | Custom holiday calendars supported per organization |
| BR-SLA-002.4 | Partial business day calculations rounded to nearest quarter hour |

---

#### BR-SLA-003: SLA Pause Rules

| Rule ID | Rule Description |
|---------|------------------|
| BR-SLA-003.1 | SLA clock pauses when entity enters "Suspended" status |
| BR-SLA-003.2 | SLA clock pauses when waiting for external party (borrower, third party) |
| BR-SLA-003.3 | Pause reason must be documented |
| BR-SLA-003.4 | Maximum pause duration tracked for audit purposes |
| BR-SLA-003.5 | Clock resumes automatically when pause condition cleared |

---

#### BR-SLA-004: Escalation Rules

| Rule ID | Rule Description |
|---------|------------------|
| BR-SLA-004.1 | Level 1 escalation at 75% of target time |
| BR-SLA-004.2 | Level 2 escalation at 90% of target time |
| BR-SLA-004.3 | Level 3 escalation at 100% (breach) |
| BR-SLA-004.4 | Escalation notifications sent to appropriate personnel |
| BR-SLA-004.5 | Escalation history retained for audit |

---

## 4. Data Aggregation Rules

### 4.1 Time-Based Aggregation

#### BR-AGG-001: Period Definitions

| Period | Start | End |
|--------|-------|-----|
| MTD (Month-to-Date) | First day of current month | Current date |
| QTD (Quarter-to-Date) | First day of current quarter | Current date |
| YTD (Year-to-Date) | First day of current year | Current date |
| Last 30 Days | Current date - 30 days | Current date |
| Last 90 Days | Current date - 90 days | Current date |
| Prior Month | First day of prior month | Last day of prior month |
| Prior Quarter | First day of prior quarter | Last day of prior quarter |
| Prior Year | January 1 of prior year | December 31 of prior year |
| FYTD (Fiscal YTD) | First day of fiscal year | Current date |

---

#### BR-AGG-002: Date Attribution Rules

| Metric Type | Date Used | Rule |
|-------------|-----------|------|
| Applications | application_date | Date application received |
| Funded Loans | funded_date | Date wire sent |
| Locked Loans | lock_date | Date rate locked |
| Approvals | approval_date | Date initial approval issued |
| Closings | closing_date | Date of signing/consummation |
| Pipeline | N/A | Point-in-time snapshot |

---

### 4.2 Organizational Aggregation

#### BR-AGG-010: Hierarchy Rollup

| Rule ID | Rule Description |
|---------|------------------|
| BR-AGG-010.1 | Metrics roll up: User -> Team -> Branch -> Region -> Organization |
| BR-AGG-010.2 | User sees only their own data unless granted broader access |
| BR-AGG-010.3 | Manager sees aggregate of direct reports plus their own |
| BR-AGG-010.4 | Branch manager sees all users in branch |
| BR-AGG-010.5 | Organization view aggregates all branches |

---

#### BR-AGG-011: Multi-Assignment Handling

| Rule ID | Rule Description |
|---------|------------------|
| BR-AGG-011.1 | If user assigned to multiple branches, data attributed to primary branch |
| BR-AGG-011.2 | If loan reassigned, metrics attributed based on assignment at event time |
| BR-AGG-011.3 | Split attribution not supported - single owner for each metric |

---

### 4.3 Snapshot Rules

#### BR-AGG-020: Pipeline Snapshots

| Rule ID | Rule Description |
|---------|------------------|
| BR-AGG-020.1 | Pipeline snapshot taken daily at 11:59 PM organization time |
| BR-AGG-020.2 | Snapshot captures all loans in active statuses at that moment |
| BR-AGG-020.3 | Historical snapshots retained for 3 years |
| BR-AGG-020.4 | Monthly snapshots created on last calendar day |
| BR-AGG-020.5 | Snapshots are immutable after creation |

---

#### BR-AGG-021: KPI Snapshots

| Rule ID | Rule Description |
|---------|------------------|
| BR-AGG-021.1 | KPI values calculated and stored at end of each period |
| BR-AGG-021.2 | Daily KPIs calculated at midnight |
| BR-AGG-021.3 | Monthly KPIs calculated on 1st of following month |
| BR-AGG-021.4 | Recalculation triggered only for corrections within 30 days |
| BR-AGG-021.5 | Original and corrected values both retained |

---

## 5. Report Access Rules

### 5.1 Access Levels

#### BR-ACC-001: Report Classification

| Access Level | Description | Examples |
|--------------|-------------|----------|
| PUBLIC | Available to all authenticated users | Company announcements |
| STANDARD | Available to users with reporting permission | Pipeline reports, production reports |
| RESTRICTED | Limited to specific roles | Compensation reports, pricing reports |
| CONFIDENTIAL | Requires explicit grant | Fair lending analysis, audit reports |
| EXECUTIVE | Executive team only | Strategic planning, M&A data |

---

#### BR-ACC-002: Data Visibility Rules

| Rule ID | Rule Description |
|---------|------------------|
| BR-ACC-002.1 | Users see only data within their organizational scope |
| BR-ACC-002.2 | Loan Officers see only their own loans unless team lead |
| BR-ACC-002.3 | Processors see loans assigned to them or their team |
| BR-ACC-002.4 | Underwriters see all loans (read-only for reports) |
| BR-ACC-002.5 | Branch Managers see all data for their branch(es) |
| BR-ACC-002.6 | Executives see organization-wide data |
| BR-ACC-002.7 | Compliance sees all data for compliance reports |

---

#### BR-ACC-003: Report Sharing Rules

| Rule ID | Rule Description |
|---------|------------------|
| BR-ACC-003.1 | Users can only share reports they have access to |
| BR-ACC-003.2 | Shared reports maintain original access restrictions |
| BR-ACC-003.3 | Sharing creates read-only access by default |
| BR-ACC-003.4 | Share links expire after 7 days unless configured otherwise |
| BR-ACC-003.5 | External sharing (outside organization) requires approval |

---

### 5.2 Regulatory Report Access

#### BR-ACC-010: Compliance Report Restrictions

| Rule ID | Rule Description |
|---------|------------------|
| BR-ACC-010.1 | HMDA reports accessible only to Compliance and Executive roles |
| BR-ACC-010.2 | Fair Lending reports require Compliance Officer approval |
| BR-ACC-010.3 | CRA reports accessible to CRA Officer and Compliance |
| BR-ACC-010.4 | All regulatory report access logged for audit |
| BR-ACC-010.5 | Regulatory reports cannot be modified - read-only |

---

## 6. Export Format Rules

### 6.1 Standard Formats

#### BR-EXP-001: CSV Export Rules

| Rule ID | Rule Description |
|---------|------------------|
| BR-EXP-001.1 | Delimiter: Comma (,) |
| BR-EXP-001.2 | Text qualifier: Double quote (") |
| BR-EXP-001.3 | Encoding: UTF-8 with BOM |
| BR-EXP-001.4 | Line ending: CRLF |
| BR-EXP-001.5 | Header row included by default |
| BR-EXP-001.6 | Dates formatted as YYYY-MM-DD |
| BR-EXP-001.7 | Currency formatted without symbols (numeric only) |
| BR-EXP-001.8 | Percentages formatted as decimal (0.75 not 75%) |

---

#### BR-EXP-002: Excel Export Rules

| Rule ID | Rule Description |
|---------|------------------|
| BR-EXP-002.1 | Format: XLSX (Office Open XML) |
| BR-EXP-002.2 | Single worksheet unless grouped data |
| BR-EXP-002.3 | Column headers in bold |
| BR-EXP-002.4 | Auto-filter enabled on header row |
| BR-EXP-002.5 | Column widths auto-fitted |
| BR-EXP-002.6 | Frozen header row |
| BR-EXP-002.7 | Currency columns formatted with $ symbol |
| BR-EXP-002.8 | Date columns formatted as organization preference |
| BR-EXP-002.9 | Maximum 1,048,576 rows per sheet |

---

#### BR-EXP-003: PDF Export Rules

| Rule ID | Rule Description |
|---------|------------------|
| BR-EXP-003.1 | Include organization logo in header |
| BR-EXP-003.2 | Report title and generation timestamp |
| BR-EXP-003.3 | Page numbers in footer |
| BR-EXP-003.4 | Confidentiality notice in footer |
| BR-EXP-003.5 | Parameters/filters used displayed on first page |
| BR-EXP-003.6 | Landscape orientation for reports > 6 columns |
| BR-EXP-003.7 | Font size minimum 8pt for readability |

---

### 6.2 Regulatory Formats

#### BR-EXP-010: HMDA LAR Format

| Rule ID | Rule Description |
|---------|------------------|
| BR-EXP-010.1 | Pipe-delimited (|) format |
| BR-EXP-010.2 | No header row |
| BR-EXP-010.3 | Fixed field order per CFPB specification |
| BR-EXP-010.4 | LEI in position 2 |
| BR-EXP-010.5 | Numeric codes only (no text descriptions) |
| BR-EXP-010.6 | NA = "NA" (not null) |
| BR-EXP-010.7 | Exempt = "Exempt" |
| BR-EXP-010.8 | Line ending: LF (Unix style) |

---

#### BR-EXP-011: MISMO XML Format

| Rule ID | Rule Description |
|---------|------------------|
| BR-EXP-011.1 | Comply with MISMO 3.4 Reference Model |
| BR-EXP-011.2 | Include all required elements |
| BR-EXP-011.3 | XML Schema validation required before export |
| BR-EXP-011.4 | UTF-8 encoding |
| BR-EXP-011.5 | Include namespace declarations |

---

## 7. Regulatory Report Requirements

### 7.1 HMDA Reporting

#### BR-REG-001: HMDA Reportable Determination

| Rule ID | Rule Description |
|---------|------------------|
| BR-REG-001.1 | Report all applications for covered loans |
| BR-REG-001.2 | Covered loans: Home purchase, refinance, home improvement secured by dwelling |
| BR-REG-001.3 | Exclude: Commercial purpose, temporary financing |
| BR-REG-001.4 | Include denied and withdrawn applications |
| BR-REG-001.5 | Report based on action taken date |

---

#### BR-REG-002: HMDA Data Requirements

| Field Category | Required Data Points |
|----------------|---------------------|
| Identification | LEI, Universal Loan ID, Application Date |
| Property | Address, Census Tract, Property Type, Units |
| Loan | Amount, Type, Purpose, Lien Status |
| Borrower | Race, Ethnicity, Sex, Income, Credit Score |
| Action | Action Taken, Action Date |
| Pricing | Interest Rate, Loan Term, Points, Fees |
| Denial | Reason(s) if denied |

---

#### BR-REG-003: HMDA Submission Timeline

| Rule ID | Rule Description |
|---------|------------------|
| BR-REG-003.1 | Annual LAR submission due March 1 |
| BR-REG-003.2 | Quarterly submission if >60,000 covered loans/apps |
| BR-REG-003.3 | Quarterly due 60 days after quarter end |
| BR-REG-003.4 | Corrections may be submitted until March 1 |
| BR-REG-003.5 | Retain records for 3 years after submission |

---

### 7.2 CRA Reporting

#### BR-REG-010: CRA Data Collection

| Rule ID | Rule Description |
|---------|------------------|
| BR-REG-010.1 | Collect geocoding for all mortgage loans |
| BR-REG-010.2 | Track loans in LMI census tracts |
| BR-REG-010.3 | Track loans to LMI borrowers |
| BR-REG-010.4 | Record small business/small farm loans if applicable |
| BR-REG-010.5 | Document community development activities |

---

### 7.3 State Reporting

#### BR-REG-020: State-Specific Requirements

| Rule ID | Rule Description |
|---------|------------------|
| BR-REG-020.1 | California: CFL quarterly reports |
| BR-REG-020.2 | New York: Annual mortgage banker report |
| BR-REG-020.3 | Texas: SML quarterly reports |
| BR-REG-020.4 | Each state template maintained separately |
| BR-REG-020.5 | Submission deadlines tracked per state |

---

## 8. Dashboard Rules

### 8.1 Widget Configuration

#### BR-DASH-001: Widget Data Refresh

| Rule ID | Rule Description |
|---------|------------------|
| BR-DASH-001.1 | Real-time widgets refresh every 60 seconds |
| BR-DASH-001.2 | Standard widgets refresh every 5 minutes |
| BR-DASH-001.3 | Complex calculation widgets refresh every 15 minutes |
| BR-DASH-001.4 | Manual refresh always available |
| BR-DASH-001.5 | Last refresh timestamp displayed on each widget |

---

#### BR-DASH-002: Widget Interaction

| Rule ID | Rule Description |
|---------|------------------|
| BR-DASH-002.1 | Click on chart element filters other widgets (cross-filtering) |
| BR-DASH-002.2 | Drill-down opens detail report in new tab/modal |
| BR-DASH-002.3 | Export icon on each widget exports widget data |
| BR-DASH-002.4 | Maximize expands widget to full screen |

---

### 8.2 Dashboard Personalization

#### BR-DASH-010: User Customization

| Rule ID | Rule Description |
|---------|------------------|
| BR-DASH-010.1 | Users can rearrange widgets within layout constraints |
| BR-DASH-010.2 | Users can hide widgets from standard dashboards |
| BR-DASH-010.3 | Users can save filter preferences per dashboard |
| BR-DASH-010.4 | Users can set a default dashboard |
| BR-DASH-010.5 | Customizations persist across sessions |

---

## 9. Scheduling Rules

### 9.1 Schedule Configuration

#### BR-SCH-001: Frequency Rules

| Rule ID | Rule Description |
|---------|------------------|
| BR-SCH-001.1 | Minimum schedule frequency is daily |
| BR-SCH-001.2 | Schedules run in organization timezone |
| BR-SCH-001.3 | Monthly schedules can specify day 1-28 or LAST |
| BR-SCH-001.4 | If scheduled day doesn't exist, run on last day of month |
| BR-SCH-001.5 | Weekly schedules specify one or more days of week |

---

#### BR-SCH-002: Execution Rules

| Rule ID | Rule Description |
|---------|------------------|
| BR-SCH-002.1 | Failed executions retry up to 3 times |
| BR-SCH-002.2 | Retry delay: 30 minutes, 1 hour, 2 hours |
| BR-SCH-002.3 | After 3 failures, schedule marked as failed |
| BR-SCH-002.4 | Manual intervention required to resume failed schedule |
| BR-SCH-002.5 | Execution timeout: 60 minutes default, configurable |

---

#### BR-SCH-003: Distribution Rules

| Rule ID | Rule Description |
|---------|------------------|
| BR-SCH-003.1 | Email distribution limited to 50 recipients per schedule |
| BR-SCH-003.2 | Attachment size limit: 25 MB |
| BR-SCH-003.3 | For large reports, send link instead of attachment |
| BR-SCH-003.4 | SFTP delivery retries 3 times before failing |
| BR-SCH-003.5 | Distribution failure does not invalidate report execution |

---

### 9.2 Blackout Windows

#### BR-SCH-010: System Blackouts

| Rule ID | Rule Description |
|---------|------------------|
| BR-SCH-010.1 | No scheduled reports during maintenance windows |
| BR-SCH-010.2 | Month-end processing blackout: Last day 11 PM - Next day 2 AM |
| BR-SCH-010.3 | Year-end blackout: Dec 31 10 PM - Jan 1 6 AM |
| BR-SCH-010.4 | Reports scheduled during blackout run after blackout ends |
| BR-SCH-010.5 | Regulatory reports exempt from blackouts |

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-01-15 | Business Analyst | Initial business rules |
| 1.1 | 2024-02-01 | Compliance Team | Added HMDA 2024 updates |
| 1.2 | 2024-02-15 | Business Analyst | Added KPI threshold details |
