# Module 07: Compliance Engine - Business Rules Specification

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

This document defines the comprehensive business rules for compliance checking within the Loan Origination System. These rules implement federal and state regulatory requirements including TRID, RESPA, ECOA, HMDA, QM/ATR, and Fair Lending laws.

---

## 2. TRID (TILA-RESPA Integrated Disclosure) Rules

### 2.1 Loan Estimate (LE) Timing Rules

#### 2.1.1 Initial LE Delivery Deadline

**Rule ID:** TRID-LE-001
**Regulation:** 12 CFR 1026.19(e)(1)(iii)

```yaml
Rule: Initial Loan Estimate Delivery Deadline
Description: |
  The initial Loan Estimate must be delivered or placed in the mail
  no later than the third business day after receiving the consumer's application.

Trigger: Application received with all 6 pieces of information
Deadline Calculation:
  - Start: Application receipt date
  - Add: 3 business days
  - Business Day Definition:
    - Monday through Friday
    - Excludes federal holidays
    - Excludes company-specific closures

Application Definition (6 pieces):
  1. Consumer's name
  2. Consumer's income
  3. Consumer's Social Security Number
  4. Property address
  5. Estimated value of property
  6. Mortgage loan amount sought

Delivery Methods and Timing:
  - Hand delivery: Received same day
  - Electronic (with E-SIGN consent): Received same day
  - Mail: Presumed received 3 business days after mailing

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: COMPLIANCE_OFFICER

Example:
  Application Date: Monday, January 6, 2025
  Business Days: Jan 7, 8, 9
  LE Required By: Thursday, January 9, 2025 (end of business)

  If MLK Day (Jan 20) were involved:
  Application Date: Friday, January 17, 2025
  Business Days: Jan 21 (skip 18-19 weekend, skip 20 holiday), 22, 23
  LE Required By: Thursday, January 23, 2025
```

#### 2.1.2 Revised LE Requirements

**Rule ID:** TRID-LE-002
**Regulation:** 12 CFR 1026.19(e)(3)(iv)

```yaml
Rule: Revised Loan Estimate Timing
Description: |
  When a valid changed circumstance occurs, a revised LE must be
  delivered within 3 business days of learning of the information.

Valid Changed Circumstances:
  1. Changed Circumstance Affecting Settlement Charges:
     - Extraordinary events beyond control
     - Information that was inaccurate or changed after LE
     - New information not reasonably available when LE issued

  2. Changed Circumstance Affecting Eligibility:
     - Borrower no longer qualifies for terms disclosed
     - Change in loan product required

  3. Borrower-Requested Changes:
     - Borrower requests a change to loan terms
     - Must document borrower initiated change

  4. Rate Lock:
     - Floating rate is locked
     - Triggers revised LE even without fee changes

  5. Interest Rate-Dependent Charges:
     - Charges change due to rate changes
     - Only applicable if rate was floating

Revised LE Deadline:
  - Within 3 business days of changed circumstance
  - Must still be delivered before CD
  - Cannot be issued on or after closing

Documentation Requirements:
  - Document the changed circumstance
  - Document date discovered/occurred
  - Maintain written explanation

Fee Reset Rules:
  - Changed circumstance can reset tolerance baseline
  - Only fees affected by the change are reset
  - Must document which fees are reset and why

Severity: HIGH
Violation Type: WARNING
Override Level: COMPLIANCE_ANALYST
```

#### 2.1.3 Intent to Proceed Requirement

**Rule ID:** TRID-LE-003
**Regulation:** 12 CFR 1026.19(e)(2)(i)(A)

```yaml
Rule: Intent to Proceed Before Fee Collection
Description: |
  A creditor may not impose any fee on a consumer until the consumer
  has received the LE and indicated intent to proceed.

Intent to Proceed Methods:
  - Oral indication (must be documented)
  - Written statement
  - Electronic acknowledgment
  - Payment of fee (implicit intent)

Permitted Pre-Intent Fees:
  - Credit report fee (only fee allowed)
  - Must be bona fide and reasonable

Documentation Requirements:
  - Date and time of intent
  - Method of communication
  - Specific language used
  - Representative who received intent

Severity: HIGH
Violation Type: HARD_STOP
Override Level: MANAGER

Validation Logic:
  IF fee_collected = TRUE
  AND fee_type NOT IN ('CREDIT_REPORT')
  AND (intent_to_proceed_date IS NULL
       OR fee_collection_date < intent_to_proceed_date)
  THEN violation = TRUE
```

### 2.2 Closing Disclosure (CD) Timing Rules

#### 2.2.1 CD Delivery Deadline

**Rule ID:** TRID-CD-001
**Regulation:** 12 CFR 1026.19(f)(1)(ii)

```yaml
Rule: Closing Disclosure Delivery Deadline
Description: |
  The consumer must receive the Closing Disclosure at least 3 business
  days before consummation.

Consummation Definition:
  - When consumer becomes contractually obligated
  - Typically closing/settlement date
  - State law determines specific timing

Waiting Period Calculation:
  Day 0: CD received (not delivered)
  Day 1: First business day
  Day 2: Second business day
  Day 3: Third business day
  Day 4+: Earliest closing date

Business Day Definition (for CD):
  - All calendar days except Sundays
  - Excludes federal legal public holidays

Receipt Rules:
  - Electronic (with consent): Same day as delivery
  - Hand delivery: Same day
  - Mail: 3 business days after mailing (presumption)
  - Courier: Delivery tracking date

Example Calculation:
  CD Delivered: Tuesday (electronic with consent)
  CD Received: Tuesday (Day 0)
  Day 1: Wednesday
  Day 2: Thursday
  Day 3: Friday
  Earliest Closing: Saturday

  CD Mailed: Monday
  CD Presumed Received: Thursday (3 business days later)
  Day 1: Friday
  Day 2: Saturday
  Day 3: Monday
  Earliest Closing: Tuesday

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: SENIOR_MANAGEMENT
```

#### 2.2.2 Waiting Period Waivers

**Rule ID:** TRID-CD-002
**Regulation:** 12 CFR 1026.19(f)(1)(iv)

```yaml
Rule: Three-Day Waiting Period Waiver
Description: |
  Consumer may waive waiting period only for bona fide personal
  financial emergency.

Waiver Requirements:
  - Must be written statement
  - Must be dated and signed
  - Must describe emergency
  - Must specifically waive waiting period
  - Must be separately signed (not part of loan docs)

Bona Fide Emergency Examples:
  - Imminent foreclosure
  - Imminent sale of home needed for purchase
  - Personal medical emergency
  - Relocation for employment starting immediately

NOT Bona Fide Emergency:
  - Convenience
  - Rate lock expiration
  - End of month closing preference
  - Moving company scheduled

Documentation Preservation:
  - Keep waiver statement in loan file
  - Document specific emergency circumstances
  - Cannot be pre-printed form
  - Must be consumer's own words

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: NOT_OVERRIDABLE

Validation:
  IF closing_date < earliest_allowed_closing_date
  AND waiting_period_waiver = FALSE
  THEN violation = TRUE (cannot close)

  IF waiting_period_waiver = TRUE
  AND waiver_documentation_verified = FALSE
  THEN violation = TRUE (cannot rely on waiver)
```

#### 2.2.3 New 3-Day Waiting Period Triggers

**Rule ID:** TRID-CD-003
**Regulation:** 12 CFR 1026.19(f)(2)

```yaml
Rule: Revised CD Triggering New Waiting Period
Description: |
  A new 3-day waiting period is required if certain changes occur
  between initial CD and closing.

Triggers for New Waiting Period:
  1. APR Increase:
     - If APR increases more than 1/8% (0.125%) for regular transactions
     - If APR increases more than 1/4% (0.25%) for irregular transactions
     - Irregular = not standard monthly payments

  2. Loan Product Change:
     - Different loan product than disclosed
     - Example: ARM changed to Fixed
     - Example: 30-year changed to 15-year

  3. Prepayment Penalty Added:
     - Prepayment penalty added when not previously disclosed

Changes NOT Triggering New Wait:
  - APR decrease
  - Fee decreases
  - Fee increases within tolerance
  - Cash to close changes (within limits)

Calculation:
  New revised CD delivered → New 3-day wait begins
  Previous waiting period does NOT count

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: NOT_OVERRIDABLE

Monitoring Logic:
  COMPARE initial_cd.apr TO revised_cd.apr
  IF (revised_cd.apr - initial_cd.apr > 0.125)
     AND transaction_type = 'REGULAR'
  THEN new_waiting_period_required = TRUE

  COMPARE initial_cd.loan_product TO revised_cd.loan_product
  IF initial_cd.loan_product != revised_cd.loan_product
  THEN new_waiting_period_required = TRUE
```

### 2.3 Fee Tolerance Rules

#### 2.3.1 Zero Tolerance Fees

**Rule ID:** TRID-TOL-001
**Regulation:** 12 CFR 1026.19(e)(3)(i)

```yaml
Rule: Zero Percent Tolerance Category
Description: |
  The following fees cannot increase from the Loan Estimate to
  the Closing Disclosure unless a valid changed circumstance applies.

Zero Tolerance Fees:
  Section A - Origination Charges:
    - All origination points
    - All origination fees
    - All other charges by creditor
    - All charges by mortgage broker

  Section B - Services Borrower Cannot Shop For:
    - ONLY when lender selects provider
    - Appraisal fee (lender-selected appraiser)
    - Credit report fee
    - Flood determination fee
    - Tax monitoring fee
    - Any other fee where lender selects provider

  Transfer Taxes (Section E):
    - ONLY when lender selects provider
    - Recording fees (calculated by lender)

Tolerance Calculation:
  Total CD Amount - Total LE Amount <= 0

  Any increase = Violation (unless changed circumstance)

Changed Circumstance Reset:
  - Valid changed circumstance can reset baseline
  - New LE must be issued showing new amounts
  - New LE becomes tolerance baseline
  - Must be within 3 business days of change

Cure Mechanism:
  - Lender credit at closing
  - Reduction of fee
  - Refund within 60 days of closing

Severity: HIGH
Violation Type: HARD_STOP
Override Level: COMPLIANCE_OFFICER

Calculation Example:
  Initial LE Zero Tolerance Total: $5,500
    - Origination fee: $1,500
    - Processing fee: $500
    - Underwriting fee: $800
    - Appraisal (lender): $650
    - Credit report: $50
    - Flood cert: $25
    - Discount points: $2,000

  CD Zero Tolerance Total: $5,600
    - Origination fee: $1,600 (increased $100)
    - Others unchanged

  Variance: +$100
  Tolerance: $0
  Result: VIOLATION - $100 cure required
```

#### 2.3.2 Ten Percent Tolerance Fees

**Rule ID:** TRID-TOL-002
**Regulation:** 12 CFR 1026.19(e)(3)(ii)

```yaml
Rule: Ten Percent Cumulative Tolerance Category
Description: |
  The following fees may increase, but the sum of all increases
  cannot exceed 10% of the sum of the original LE amounts.

Ten Percent Tolerance Fees:
  Section B - Services Borrower Cannot Shop For:
    - When lender permits borrower to shop
    - AND borrower uses lender's list provider

  Section C - Services Borrower Can Shop For:
    - ONLY when borrower uses lender's list provider
    - Title services (from provider list)
    - Survey (from provider list)
    - Pest inspection (from provider list)

  Recording Fees (Section E):
    - Government recording charges

  Transfer Taxes (Section E):
    - When amount is not calculated by lender

Tolerance Calculation:
  Sum of CD amounts - Sum of LE amounts <= 10% of LE total

  Formula:
  (CD_total - LE_total) / LE_total <= 0.10

Important Notes:
  - Calculated on aggregate, not per-fee
  - Individual fees can increase >10% if total stays within
  - Decreases offset increases

Severity: HIGH
Violation Type: HARD_STOP
Override Level: COMPLIANCE_OFFICER

Calculation Example:
  Initial LE 10% Tolerance Fees:
    - Recording fees: $250
    - Title search (list provider): $400
    - Survey: $350
    - Total: $1,000

  CD 10% Tolerance Fees:
    - Recording fees: $275 (+$25)
    - Title search: $450 (+$50)
    - Survey: $400 (+$50)
    - Total: $1,125

  Variance: $125
  10% Threshold: $100 (10% of $1,000)
  Result: VIOLATION - $25 cure required

  Alternative Acceptable Scenario:
    - Recording fees: $300 (+$50)
    - Title search: $400 (no change)
    - Survey: $380 (+$30)
    - Total: $1,080

  Variance: $80
  10% Threshold: $100
  Result: COMPLIANT
```

#### 2.3.3 Unlimited Tolerance Fees

**Rule ID:** TRID-TOL-003
**Regulation:** 12 CFR 1026.19(e)(3)(iii)

```yaml
Rule: No Tolerance Limit Category
Description: |
  The following fees may change by any amount between the LE and CD.

Unlimited Tolerance Fees:
  Section C - Services Borrower Can Shop For:
    - When borrower selects provider NOT on lender list
    - All services in this category if off-list

  Section E - Taxes and Government Fees:
    - Property taxes (prorated)
    - Assessment taxes

  Section F - Prepaids:
    - Prepaid interest
    - Prepaid property taxes
    - Prepaid homeowners insurance premium
    - Prepaid mortgage insurance premium

  Section G - Initial Escrow Payment:
    - All escrow deposits
    - Homeowners insurance
    - Mortgage insurance
    - Property taxes
    - Flood insurance

  Section H - Other:
    - Homeowners insurance premium (paid at closing)
    - All insurance premiums
    - Other third-party services not on list

Rationale:
  - Consumer controls selection
  - Amounts determined by third parties
  - Timing affects prepaid amounts

Best Practices:
  - Still provide good faith estimates
  - Document basis for LE estimates
  - Track large variances for compliance monitoring

Severity: INFORMATIONAL
Violation Type: MONITORING
Override Level: N/A
```

#### 2.3.4 Changed Circumstance Tolerance Reset

**Rule ID:** TRID-TOL-004
**Regulation:** 12 CFR 1026.19(e)(3)(iv)

```yaml
Rule: Changed Circumstance Fee Reset
Description: |
  When a valid changed circumstance occurs, certain fee tolerances
  may be reset using a revised Loan Estimate.

Valid Changed Circumstances for Reset:
  1. Extraordinary Event:
     - War, natural disaster, etc.
     - Affects settlement charges

  2. Information Inaccuracy/Change:
     - Information provided was inaccurate
     - Information changed after LE
     - Example: Different property type discovered

  3. New Information:
     - Not reasonably obtainable before LE
     - Example: Title search reveals issues

  4. Borrower Request:
     - Borrower requests change affecting fees
     - Must document borrower initiated

  5. Interest Rate Lock:
     - Rate dependent charges may reset
     - Only charges that vary with rate

Fees That Can Be Reset:
  - Only fees DIRECTLY affected by changed circumstance
  - Must have logical connection
  - Cannot reset unrelated fees

Reset Process:
  1. Identify valid changed circumstance
  2. Document the circumstance
  3. Identify affected fees
  4. Issue revised LE within 3 business days
  5. Revised LE becomes new tolerance baseline

Fees That Cannot Be Reset:
  - Fees unrelated to the changed circumstance
  - Lender credits (must still be honored)
  - Fees already locked or agreed upon

Documentation Requirements:
  - Written explanation of circumstance
  - Date circumstance discovered
  - List of affected fees
  - Basis for new fee amounts

Timing Requirements:
  - Revised LE within 3 business days of learning
  - Revised LE must be before CD
  - Cannot reset after CD issued

Severity: HIGH
Violation Type: WARNING
Override Level: COMPLIANCE_ANALYST

Validation Logic:
  IF revised_le_issued = TRUE
  AND changed_circumstance_documented = FALSE
  THEN violation = TRUE (invalid revision)

  IF revised_le_issued = TRUE
  AND days_from_circumstance > 3
  THEN violation = TRUE (late revision)
```

### 2.4 Tolerance Cure Requirements

**Rule ID:** TRID-TOL-005
**Regulation:** 12 CFR 1026.19(f)(2)(v)

```yaml
Rule: Tolerance Cure Requirements
Description: |
  If tolerance limits are exceeded, the creditor must cure the
  tolerance violation.

Cure Methods:
  1. At Closing:
     - Lender credit on CD
     - Shows as credit to borrower
     - Reduces cash to close

  2. Within 60 Days:
     - Refund check to borrower
     - Must be completed within 60 days of consummation
     - Must notify borrower of refund

Cure Calculation:
  Zero Tolerance: Full amount of increase
  10% Tolerance: Amount exceeding 10% threshold

Corrected CD Requirements:
  - Issue corrected CD within 30 days of closing
  - Show the tolerance cure amount
  - Provide to borrower

Record Retention:
  - Keep all tolerance calculations
  - Keep cure documentation
  - Retain for examination purposes

Severity: HIGH
Violation Type: HARD_STOP
Override Level: COMPLIANCE_OFFICER

Process Flow:
  1. Calculate tolerance at closing
  2. If violated → calculate cure amount
  3. Apply cure at closing OR
  4. Issue refund within 60 days
  5. Issue corrected CD within 30 days
  6. Document cure completion
```

---

## 3. RESPA Rules

### 3.1 Section 8 - Prohibition of Kickbacks

**Rule ID:** RESPA-S8-001
**Regulation:** 12 USC 2607

```yaml
Rule: RESPA Section 8 Kickback Prohibition
Description: |
  No person shall give or accept any fee, kickback, or thing of
  value for referral of settlement service business.

Prohibited Activities:
  1. Referral Fees:
     - Paying for referral of business
     - Receiving payment for referrals
     - Any form of compensation tied to referrals

  2. Fee Splitting:
     - Splitting fees for services not performed
     - Unearned fees or portions
     - Markup of third-party charges

  3. Things of Value:
     - Gifts tied to referrals
     - Trips, entertainment
     - Preferential pricing tied to referrals
     - Lead generation fees

Permitted Activities:
  1. Affiliated Business Arrangements (AfBA):
     - Must provide AfBA disclosure
     - Must meet all AfBA requirements
     - Consumer cannot be required to use affiliate

  2. Bona Fide Payments:
     - Payment for goods actually furnished
     - Payment for services actually performed
     - Payment for fair value at market rates

  3. Employer-Employee:
     - Compensation to employees
     - Must be bona fide employment

  4. Cooperative Brokerage:
     - Real estate broker commission splits
     - Attorney fee sharing (where permitted)

Detection Patterns:
  - Fees paid to unlicensed entities
  - Marketing agreements without services
  - Above-market payments to vendors
  - Referral tracking tied to compensation

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: NOT_OVERRIDABLE

Penalties:
  - Up to $10,000 fine
  - Up to 1 year imprisonment
  - Treble damages in private actions
  - Joint and several liability
```

### 3.2 Section 9 - Fee Splitting

**Rule ID:** RESPA-S9-001
**Regulation:** 12 USC 2608

```yaml
Rule: RESPA Section 9 - No Unearned Fees
Description: |
  No person shall give or accept any portion of any charge for
  services not actually performed.

Prohibited Fee Splitting:
  - Splitting fees between settlement service providers
  - When one party did not perform proportional services
  - Charging for services not rendered

Permitted Fee Splitting:
  - Actual shared services (work performed by both)
  - Reasonable market value for work performed
  - Licensed professionals sharing cases

Validation Checks:
  1. Each fee must have identifiable service
  2. Entity charging must have performed service
  3. Amount must be reasonable for service
  4. No duplicate charges for same service

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: NOT_OVERRIDABLE
```

### 3.3 Affiliated Business Arrangement Disclosure

**Rule ID:** RESPA-AFBA-001
**Regulation:** 12 CFR 1024.15

```yaml
Rule: Affiliated Business Arrangement Disclosure
Description: |
  When referring consumers to affiliated settlement service providers,
  an AfBA disclosure must be provided.

Disclosure Requirements:
  1. Timing:
     - At or before time of referral
     - With time to consider alternatives

  2. Content:
     - Nature of relationship
     - Estimated charge range
     - Statement of no requirement to use

  3. Format:
     - Written disclosure
     - Separate from other documents
     - Signed acknowledgment recommended

Affiliated Relationship Definition:
  - Common ownership (>1%)
  - Common control
  - Business arrangement for referrals

Consumer Rights:
  - Free to shop for other providers
  - Cannot be required to use affiliate
  - Cannot be penalized for not using
  - Qualifying for loan cannot depend on use

Monitoring Requirements:
  - Track affiliate referral rates
  - Monitor capture rates
  - Compare affiliate pricing to market
  - Document consumer choice

Severity: HIGH
Violation Type: WARNING
Override Level: COMPLIANCE_ANALYST
```

---

## 4. ECOA Rules

### 4.1 Adverse Action Notice Timing

**Rule ID:** ECOA-AA-001
**Regulation:** 12 CFR 1002.9

```yaml
Rule: Adverse Action Notice Timing Requirements
Description: |
  Creditor must provide notice of adverse action within specified
  timeframes depending on application type.

Timing Requirements:
  1. Completed Application:
     - Within 30 days of receiving completed application
     - Written notice required

  2. Incomplete Application:
     - Notice of incompleteness within 30 days
     - Reasonable time to complete (typically 30 additional days)
     - Final action notice within 30 days of deadline or completion

  3. Counteroffer:
     - If applicant rejects counteroffer
     - Treated as denial
     - Notice within 30 days of rejection

Content Requirements:
  1. Statement of Action:
     - Clear statement of denial/adverse action

  2. Reasons or Right to Reasons:
     - Specific reasons for denial, OR
     - Statement of right to request reasons

  3. ECOA Notice:
     - Statement of ECOA prohibition
     - Name of federal agency

  4. Credit Score Information:
     - Credit score used
     - Range of scores
     - Key factors affecting score

Specific Reasons Required:
  - Must be specific, not generic
  - Must relate to actual factors considered
  - Maximum 4 reasons typically provided

Prohibited Reasons:
  - Race, color, religion, national origin
  - Sex, marital status
  - Age (unless permitted scoring factor)
  - Receipt of public assistance
  - Exercise of CCPA rights

Severity: HIGH
Violation Type: HARD_STOP
Override Level: COMPLIANCE_OFFICER

Timing Calculation:
  Application Received: January 5, 2025
  30 Days: February 4, 2025
  Notice Must Be Sent By: February 4, 2025
```

### 4.2 Prohibited Discrimination Factors

**Rule ID:** ECOA-DISC-001
**Regulation:** 12 CFR 1002.4

```yaml
Rule: Prohibited Discrimination Basis
Description: |
  Credit decisions cannot be based on prohibited factors.

Prohibited Factors (Cannot Consider):
  1. Race or Color
  2. Religion
  3. National Origin
  4. Sex
  5. Marital Status
  6. Age (with exceptions)
  7. Receipt of Public Assistance Income
  8. Exercise of CCPA Rights

Age Exceptions:
  - May use age in empirically derived credit scoring
  - Cannot use age to assign negative value
  - Can consider age for cost/duration of contract

Marital Status Rules:
  - Cannot require joint application for individual credit
  - Can request marital status for secured credit
  - Cannot discourage application based on status

Income Considerations:
  - Must count all reliable income
  - Cannot discount income source type
  - Public assistance income must be considered
  - Part-time income must be considered

Monitoring vs. Decision:
  - May collect demographic data for monitoring
  - Must not use monitoring data in decisions
  - Must properly segregate data

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: NOT_OVERRIDABLE
```

### 4.3 Spousal Signature Rules

**Rule ID:** ECOA-SIG-001
**Regulation:** 12 CFR 1002.7

```yaml
Rule: Prohibited Spousal Signature Requirements
Description: |
  Cannot require spouse's signature on credit application
  in most circumstances.

When Spouse Signature IS Prohibited:
  1. Individual application
  2. Applicant qualifies on own credit
  3. Applicant provides sufficient collateral
  4. Separate property states (with exceptions)

When Spouse Signature IS Permitted:
  1. Joint Application:
     - Both spouses apply
     - Both intend to be obligors

  2. Jointly Owned Collateral:
     - Property is jointly owned
     - Spouse's interest must be accessed

  3. Community Property States:
     - AZ, CA, ID, LA, NV, NM, TX, WA, WI
     - Spouse's interest may be required
     - Still cannot require co-applicant status

  4. Authorized User:
     - Adding spouse as authorized user
     - Not requiring them as co-obligor

State-Specific Considerations:
  - Community property rules vary
  - Consult state law requirements
  - Document basis for requiring signature

Severity: HIGH
Violation Type: HARD_STOP
Override Level: COMPLIANCE_OFFICER
```

---

## 5. HMDA Rules

### 5.1 HMDA Data Fields and Validation

**Rule ID:** HMDA-DATA-001
**Regulation:** 12 CFR 1003.4

```yaml
Rule: HMDA Data Collection Requirements
Description: |
  Covered institutions must collect and report specified data
  fields for each covered application and loan.

Required Data Fields (Selection):

Universal Loan Identifier (ULI):
  - Format: LEI (20 chars) + Loan ID (up to 23 chars) + Check Digit (2 chars)
  - Maximum 45 characters
  - Must be unique for institution
  - Check digit algorithm specified by CFPB

Application/Loan Information:
  - Application date (YYYYMMDD or NA)
  - Loan type (1=Conv, 2=FHA, 3=VA, 4=USDA)
  - Loan purpose (1=Purchase, 2=Refi, 31=Cash-out, etc.)
  - Preapproval status (1=Requested, 2=Not Requested)
  - Loan amount (whole dollars)
  - Action taken (1-8)
  - Action taken date

Property Information:
  - Property address (street, city, state, zip)
  - Census tract (11 digits)
  - Property type (1=SFR, 2=Manufactured, 3=Multifamily)
  - Occupancy type (1=Principal, 2=Second, 3=Investment)
  - Manufactured home details (if applicable)

Applicant Demographics:
  - Ethnicity (multiple selections, observed indicator)
  - Race (multiple selections, observed indicator)
  - Sex (including observed indicator)
  - Age

Income and Credit:
  - Gross annual income (thousands)
  - Credit score and model
  - Debt-to-income ratio

Loan Features:
  - Interest rate
  - Loan term
  - Introductory rate period
  - Non-amortizing features
  - Property value
  - CLTV

Underwriting Information:
  - AUS system(s) used
  - AUS result(s)
  - Denial reasons (if applicable)

Pricing:
  - Rate spread
  - Total loan costs
  - Total points and fees
  - Origination charges
  - Discount points
  - Lender credits
  - Prepayment penalty term
  - HOEPA status

Validation Rules:
  - Syntax edits (format validation)
  - Validity edits (logical consistency)
  - Quality edits (unusual values - require verification)
  - Macro edits (aggregate patterns)

Severity: HIGH
Violation Type: WARNING
Override Level: COMPLIANCE_ANALYST
```

### 5.2 HMDA Reporting Thresholds

**Rule ID:** HMDA-THRESH-001
**Regulation:** 12 CFR 1003.2

```yaml
Rule: HMDA Reporting Requirements
Description: |
  Determine if institution meets HMDA reporting thresholds.

Coverage Requirements (must meet ALL):
  1. Asset Size Threshold:
     - Depository: Assets above threshold ($56 million for 2024)
     - Non-depository: No asset threshold

  2. Location:
     - Has home or branch office in MSA
     - OR originated closed-end mortgages in MSA

  3. Origination Threshold:
     - Originated at least 25 closed-end mortgage loans
     - OR at least 100 open-end lines of credit
     - In each of preceding 2 years

Reportable Transactions:
  - Closed-end mortgage loans
  - Open-end lines of credit
  - Secured by dwelling
  - For home purchase, improvement, refinance
  - Includes applications that were denied/withdrawn

Excluded Transactions:
  - Temporary financing
  - Business purpose loans
  - Purchased loans (partially excluded)
  - Construction-only loans
  - Transactions on unimproved land

Partial Exemptions:
  - Small creditor partial exemption
  - Certain data fields not required
  - Based on origination volume

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: NOT_OVERRIDABLE
```

### 5.3 HMDA Demographic Data Collection

**Rule ID:** HMDA-DEMO-001
**Regulation:** 12 CFR 1003.4(a)

```yaml
Rule: Demographic Data Collection Requirements
Description: |
  Creditors must collect demographic information according to
  specific requirements.

Collection Requirements:
  1. Face-to-Face Applications:
     - Request information
     - If refused, note on basis of visual observation
     - Document collection method

  2. Mail/Phone/Internet:
     - Request information
     - If refused, report "Information not provided"
     - Cannot make visual observation

  3. Collection Form:
     - Must use model form or substantially similar
     - Include all specified categories
     - Clear instructions for applicant

Ethnicity Categories:
  - Hispanic or Latino
  - Mexican
  - Puerto Rican
  - Cuban
  - Other Hispanic or Latino (with free form)
  - Not Hispanic or Latino
  - Information not provided

Race Categories:
  - American Indian or Alaska Native (with tribal enrollment)
  - Asian (with subcategories)
  - Black or African American
  - Native Hawaiian or Other Pacific Islander (with subcategories)
  - White
  - Information not provided

Sex Categories:
  - Male
  - Female
  - Information not provided
  - Not applicable

Observed vs. Collected:
  - Must indicate if observed or collected
  - Observed only for face-to-face
  - Different reporting codes

Severity: HIGH
Violation Type: WARNING
Override Level: COMPLIANCE_ANALYST
```

---

## 6. QM/ATR Rules

### 6.1 Points and Fees Calculation

**Rule ID:** QM-PF-001
**Regulation:** 12 CFR 1026.43(e)(3)

```yaml
Rule: QM Points and Fees Thresholds
Description: |
  For a loan to be a Qualified Mortgage, points and fees must not
  exceed specified thresholds based on loan amount.

2024 Thresholds (adjusted annually):
  Loan Amount >= $130,787: 3.0% of loan amount
  $78,472 <= Loan Amount < $130,787: $3,923
  $26,157 <= Loan Amount < $78,472: 5.0% of loan amount
  $16,348 <= Loan Amount < $26,157: $1,308
  Loan Amount < $16,348: 8.0% of loan amount

Points and Fees Include:
  1. All compensation to creditor and loan originator:
     - Origination fees
     - Broker compensation (all sources)
     - Affiliate fees above market

  2. Charges paid to affiliates:
     - Only amounts exceeding fair market value

  3. Mortgage insurance premiums:
     - Payable at or before consummation
     - Excludes FHA/VA/USDA premiums

  4. Real estate-related charges:
     - Title charges from affiliate (above market)

  5. Credit-related insurance premiums:
     - Life, disability, unemployment insurance
     - Debt cancellation coverage

  6. Prepayment penalties:
     - Maximum payable under terms

Excluded from Calculation:
  1. Bona fide discount points:
     - Up to 2 points if rate reduced by at least 1%
     - Additional exclusion available
     - Rate must be below APOR

  2. Third-party charges:
     - Bona fide, reasonable charges
     - From non-affiliated providers
     - At or below market rates

  3. Government charges:
     - Recording fees
     - Transfer taxes

Calculation Example:
  Loan Amount: $350,000
  Threshold: 3.0% = $10,500

  Included Fees:
    Origination Fee: $3,500
    Broker Compensation: $5,250
    Processing Fee: $500
    Underwriting Fee: $800
    Discount Points: $1,225 (0.35 points)
    ---
    Total: $11,275

  Bona Fide Discount Exclusion:
    Rate reduced 0.35% (below APOR)
    Can exclude: $1,225
    ---
    Adjusted Total: $10,050

  Result: COMPLIANT ($10,050 <= $10,500)

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: NOT_OVERRIDABLE (for QM status)
```

### 6.2 ATR 8 Underwriting Factors

**Rule ID:** ATR-8F-001
**Regulation:** 12 CFR 1026.43(c)(2)

```yaml
Rule: ATR Eight Underwriting Factors
Description: |
  Creditor must consider and verify at least these 8 factors
  when making ability-to-repay determination.

The Eight Factors:

1. Current or Reasonably Expected Income:
   Documentation:
     - W-2 forms (2 years)
     - Pay stubs (30-60 days)
     - Tax returns (self-employed)
     - Bank statements (alternative)
   Verification:
     - Third-party verification
     - Written VOE
     - Tax transcript

2. Current Employment Status:
   Documentation:
     - Verbal VOE
     - Written VOE
     - Recent pay stubs
     - Employment contract
   Verification:
     - Phone verification
     - Electronic verification

3. Monthly Payment on Covered Transaction:
   Calculation:
     - Fully-indexed rate
     - Fully amortizing payment
     - Maximum payment in first 5 years
   Include:
     - Principal and interest
     - Mortgage insurance
     - Taxes and insurance if escrowed

4. Monthly Payment on Simultaneous Loans:
   Include:
     - HELOCs at full draw
     - Second mortgages
     - Subordinate financing
   Calculation:
     - Same rules as primary

5. Monthly Payment for Mortgage-Related Obligations:
   Include:
     - Property taxes
     - Homeowners insurance
     - HOA fees
     - Ground rent
     - Special assessments

6. Current Debt Obligations:
   Documentation:
     - Credit report
     - Verification of debts
   Include:
     - All recurring debts
     - Alimony/child support
     - Other mortgages

7. Monthly DTI or Residual Income:
   DTI Calculation:
     Total Monthly Debt / Gross Monthly Income
   Residual Income:
     Income - Debt - Expenses

8. Credit History:
   Documentation:
     - Credit report
     - 3 bureau merged preferred
   Review:
     - Payment history
     - Derogatory items
     - Credit utilization

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: SENIOR_MANAGEMENT
```

### 6.3 QM Safe Harbor vs. Rebuttable Presumption

**Rule ID:** QM-SH-001
**Regulation:** 12 CFR 1026.43(e)(1)

```yaml
Rule: QM Safe Harbor Determination
Description: |
  QM loans receive either Safe Harbor or Rebuttable Presumption
  of compliance with ATR based on pricing.

Safe Harbor Criteria:
  APR <= APOR + 1.5% (first lien)
  APR <= APOR + 3.5% (subordinate lien)

  Effect:
    - Conclusive presumption of ATR compliance
    - No borrower challenge on ATR
    - Must still meet QM requirements

Rebuttable Presumption Criteria:
  APR > APOR + 1.5% (first lien)
  APR > APOR + 3.5% (subordinate lien)

  Effect:
    - Presumption of ATR compliance
    - Borrower can rebut by showing inability to repay
    - Higher litigation risk

APOR Definition:
  - Average Prime Offer Rate
  - Published weekly by CFPB
  - Based on loan type and term

APOR Lookup:
  - Match loan term
  - Match lock date
  - Match loan type

Calculation Example:
  Loan: 30-year fixed, first lien
  APR at Consummation: 7.25%
  APOR for 30-year (week of lock): 5.50%
  Threshold: 5.50% + 1.50% = 7.00%

  Result: APR (7.25%) > Threshold (7.00%)
  Status: REBUTTABLE PRESUMPTION

Severity: HIGH
Violation Type: ADVISORY
Override Level: N/A

Risk Implications:
  Safe Harbor:
    - Lower litigation risk
    - Easier secondary market sale
    - Full ATR protection

  Rebuttable Presumption:
    - Higher litigation risk
    - May affect pricing
    - Still QM benefits
```

### 6.4 Prohibited QM Features

**Rule ID:** QM-FEAT-001
**Regulation:** 12 CFR 1026.43(e)(2)

```yaml
Rule: QM Prohibited Loan Features
Description: |
  Qualified Mortgages cannot have certain risky features.

Prohibited Features:

1. Negative Amortization:
   - Payment less than interest due
   - Principal balance increases
   - ANY negative amortization disqualifies

2. Interest-Only Payments:
   - Scheduled payments of only interest
   - Principal not being paid down
   - Even temporary interest-only period

3. Balloon Payment:
   Definition:
     - Payment more than twice regular payment
   Exceptions:
     - Small creditor balloon QM
     - Rural balloon QM

4. Term Exceeding 30 Years:
   - Loan term > 360 months
   - Based on legal term, not amortization

5. Non-Compliant Prepayment Penalty:
   Allowed:
     - Term <= 3 years
     - Year 1: <= 2% of outstanding
     - Year 2: <= 1% of outstanding
     - Year 3: <= 1% of outstanding
   Prohibited:
     - Term > 3 years
     - Exceeds percentage limits
     - On high-cost loans

Validation Logic:
  IF negative_amortization = TRUE
     OR interest_only = TRUE
     OR balloon_payment = TRUE (without exception)
     OR loan_term_months > 360
     OR prepayment_penalty_noncompliant = TRUE
  THEN qualified_mortgage = FALSE

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: NOT_OVERRIDABLE

Exception for Small Creditor:
  Requirements:
    - Assets < $2 billion
    - Originated < 500 first-lien covered
    - Holds in portfolio
    - Located in rural/underserved area
  Allows:
    - Balloon payment
    - Must still meet DTI and verification
```

### 6.5 General QM DTI Requirement

**Rule ID:** QM-DTI-001
**Regulation:** 12 CFR 1026.43(e)(2)

```yaml
Rule: General QM DTI and Pricing Verification
Description: |
  General QM requires price-based ATR verification rather than
  strict 43% DTI (post-2021 rule).

Current General QM Rule (Effective March 2021):

  Primary Factor: Pricing
    - APR cannot exceed APOR by more than threshold
    - First lien: APOR + 2.25%
    - Subordinate lien: APOR + 3.5%

  Required Underwriting:
    - Must verify and document income
    - Must verify and document debt
    - Must calculate DTI (no hard cap)
    - Must consider DTI in decision

DTI Calculation Method:
  Numerator (Total Monthly Debt):
    + Monthly mortgage payment (PITIA)
    + Other property payments
    + Installment debts
    + Revolving debts (min payment)
    + Alimony/child support
    + Other recurring obligations

  Denominator (Gross Monthly Income):
    + Base salary
    + Overtime (if stable)
    + Commissions (if stable)
    + Bonuses (if stable)
    + Self-employment income
    + Investment income
    + Rental income
    + Other qualifying income

GSE/Agency QM (Alternative Path):
  - Eligible for purchase by Fannie/Freddie/Ginnie
  - Meets agency guidelines
  - Deemed QM without pricing test
  - Subject to agency-specific DTI limits

Severity: HIGH
Violation Type: WARNING
Override Level: COMPLIANCE_ANALYST
```

---

## 7. State High-Cost Loan Rules

### 7.1 California High-Cost Mortgage

**Rule ID:** STATE-CA-HC-001
**Regulation:** California Financial Code Section 4970

```yaml
Rule: California Covered Loan / High-Cost Determination
Description: |
  California has state-level high-cost loan thresholds with
  additional consumer protections.

California Covered Loan Triggers:
  APR Trigger:
    - First lien: APR > Treasury + 8%
    - Subordinate: APR > Treasury + 9%

  Points and Fees Trigger:
    - > 6% of loan amount (first lien secured by dwelling)
    - > 6% of loan amount (subordinate liens)

If Covered Loan:
  Required Protections:
    - Pre-loan counseling required
    - Additional disclosures required
    - Certain terms prohibited

  Prohibited Terms:
    - Prepayment penalties
    - Balloon payments
    - Negative amortization
    - Increased interest on default
    - Lending without regard to ATR

Pre-Loan Counseling:
  - HUD-certified counselor
  - Must complete before closing
  - Certificate required in file
  - Counselor cannot be affiliated with lender

Severity: HIGH
Violation Type: HARD_STOP
Override Level: COMPLIANCE_OFFICER
```

### 7.2 New York High-Cost Home Loan

**Rule ID:** STATE-NY-HC-001
**Regulation:** NY Banking Law Section 6-l

```yaml
Rule: New York High-Cost Home Loan Determination
Description: |
  New York Banking Law defines high-cost home loans with
  specific thresholds and requirements.

New York Thresholds:
  APR Trigger:
    - First lien: Rate > Treasury + 8%
    - Subordinate: Rate > Treasury + 9%

  Points and Fees Trigger:
    - > 5% of loan amount if >= $50,000
    - > $2,500 or 6% if < $50,000

If High-Cost:
  Prohibited Practices:
    - Prepayment penalties
    - Balloon payments (< 7 years)
    - Negative amortization
    - Default interest rate increases
    - Advance payments from proceeds
    - Financing of credit insurance

  Required:
    - Notice of high-cost status
    - Consumer acknowledgment
    - Right to rescind notice

Severity: HIGH
Violation Type: HARD_STOP
Override Level: COMPLIANCE_OFFICER
```

### 7.3 State-by-State High-Cost Summary

**Rule ID:** STATE-HC-MATRIX-001

```yaml
Rule: State High-Cost Loan Threshold Matrix
Description: |
  Summary of state-level high-cost thresholds. Always verify current
  state law as thresholds change periodically.

State Thresholds Summary:

  California (CA):
    APR: Treasury + 8% (1st) / + 9% (Sub)
    Points/Fees: 6%

  Colorado (CO):
    APR: APOR + 8% (1st) / + 10% (Sub)
    Points/Fees: 5%

  Connecticut (CT):
    APR: Treasury + 8% (1st)
    Points/Fees: 5%

  Florida (FL):
    No state high-cost (federal HOEPA applies)

  Georgia (GA):
    APR: FNMA + 5%
    Points/Fees: 5%

  Illinois (IL):
    APR: Treasury + 8%
    Points/Fees: 5%

  Massachusetts (MA):
    APR: Treasury + 8% (1st) / + 9% (Sub)
    Points/Fees: 5%

  New Jersey (NJ):
    APR: Treasury + 8%
    Points/Fees: 5%

  New York (NY):
    APR: Treasury + 8% (1st) / + 9% (Sub)
    Points/Fees: 5%

  North Carolina (NC):
    APR: FNMA + 5%
    Points/Fees: 5%

  Ohio (OH):
    APR: Treasury + 8%
    Points/Fees: 5%

  Pennsylvania (PA):
    No state high-cost (federal HOEPA applies)

  Texas (TX):
    Constitutional limits
    Home equity: 3% lender fee cap

  Virginia (VA):
    APR: Treasury + 8%
    Points/Fees: 5%

  Washington (WA):
    No state high-cost (federal HOEPA applies)

Note: Always verify current thresholds as states update periodically.

Severity: HIGH
Violation Type: VARIES BY STATE
Override Level: COMPLIANCE_OFFICER
```

---

## 8. Fair Lending Rules

### 8.1 Disparate Treatment Detection

**Rule ID:** FL-DT-001
**Regulation:** ECOA, Fair Housing Act

```yaml
Rule: Disparate Treatment Analysis
Description: |
  Monitor for intentional discrimination based on prohibited factors.

Detection Methods:

1. Comparative File Review:
   - Compare similarly situated applicants
   - Control for legitimate factors
   - Identify unexplained differences

   Factors to Control:
     - Credit score
     - DTI ratio
     - LTV ratio
     - Loan amount
     - Property type
     - Employment history
     - Loan type

2. Exception Analysis:
   - Track manual overrides/exceptions
   - Compare exception rates by demographic
   - Identify patterns in exception granting

   Red Flags:
     - Higher exception rates for majority group
     - More favorable exceptions for majority
     - Inconsistent exception criteria

3. Pricing Analysis:
   - Compare pricing for similarly qualified
   - Control for risk factors
   - Identify unexplained variances

   Pricing Components:
     - Interest rate
     - Discount points
     - Origination fees
     - Rate lock fees

4. Steering Analysis:
   - Compare product placement
   - Identify patterns by demographic
   - Review loan officer recommendations

Statistical Thresholds:
  - Variance > 2 standard deviations: Review required
  - Variance > 3 standard deviations: Investigation required
  - Pattern across multiple loans: Escalation required

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: SENIOR_MANAGEMENT
```

### 8.2 Disparate Impact Analysis

**Rule ID:** FL-DI-001
**Regulation:** ECOA, Fair Housing Act

```yaml
Rule: Disparate Impact Analysis
Description: |
  Identify neutral policies that disproportionately affect
  protected classes without business justification.

Analysis Framework:

1. Statistical Testing:
   Methods:
     - Regression analysis
     - Matched-pair testing
     - Flow statistics

   Variables:
     - Approval/denial rates
     - Pricing outcomes
     - Product placement

   Control Variables:
     - Credit score
     - DTI
     - LTV
     - Income
     - Employment

2. Policy Review:
   Evaluate each underwriting criterion:
     - Does it create disparity?
     - Is there business necessity?
     - Is there less discriminatory alternative?

3. Pattern Identification:
   Look For:
     - Denial rate disparities
     - Pricing disparities
     - Geographic concentration patterns
     - Product steering patterns

Statistical Standards:
  Approval Rate Analysis:
    - 80% Rule: Minority rate >= 80% of majority rate
    - Statistical significance testing
    - Control group comparison

  Pricing Analysis:
    - Mean comparison by group
    - Regression coefficient significance
    - Practical significance threshold

Business Justification Defense:
  Requirements:
    - Legitimate business purpose
    - Facially neutral policy
    - No less discriminatory alternative
    - Consistently applied

Severity: HIGH
Violation Type: WARNING
Override Level: COMPLIANCE_OFFICER
```

### 8.3 Redlining Detection

**Rule ID:** FL-RL-001
**Regulation:** ECOA, Fair Housing Act, CRA

```yaml
Rule: Redlining Analysis
Description: |
  Monitor for geographic discrimination in lending patterns.

Analysis Components:

1. Market Assessment Area:
   - Define reasonably expected market area
   - Include all areas where marketing occurs
   - Consider branching patterns

2. Penetration Analysis:
   Compare:
     - Applications received by census tract
     - Loans originated by census tract
     - Marketing expenditure by area

   Segments:
     - Majority-minority tracts vs. majority-white tracts
     - Low-income vs. moderate/high income tracts

3. Denial Rate Analysis:
   By Geography:
     - Compare denial rates across areas
     - Control for creditworthiness factors
     - Identify unexplained patterns

4. Marketing Analysis:
   Review:
     - Marketing campaign targeting
     - Branch placement strategy
     - Referral source geography
     - Online/digital marketing reach

5. Pricing Analysis by Geography:
   Compare:
     - Interest rates by tract
     - Fees by tract
     - Product placement by tract

Red Flags:
  - Low application volume in minority areas
  - Higher denial rates in minority areas
  - No marketing in minority areas
  - Branch avoidance of minority areas
  - Different pricing by geography

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: SENIOR_MANAGEMENT
```

### 8.4 Fair Lending Monitoring Frequency

**Rule ID:** FL-MON-001

```yaml
Rule: Fair Lending Monitoring Schedule
Description: |
  Required frequency and scope of fair lending monitoring activities.

Individual Loan Review:
  Frequency: Every loan
  Scope:
    - Pricing comparison to control group
    - Decision consistency check
    - Exception documentation review

Batch Analysis:
  Frequency: Weekly
  Scope:
    - New denial decisions
    - Pricing outliers
    - Exception patterns

Statistical Analysis:
  Frequency: Monthly
  Scope:
    - Denial rate analysis by demographic
    - Pricing regression analysis
    - Exception rate comparison

Comprehensive Review:
  Frequency: Quarterly
  Scope:
    - Full regression analysis
    - Geographic pattern analysis
    - Product placement analysis
    - Marketing review

Annual Assessment:
  Frequency: Annual
  Scope:
    - Full fair lending risk assessment
    - Policy and procedure review
    - Training effectiveness
    - Remediation tracking

Documentation Requirements:
  - All analyses must be documented
  - Findings must be reviewed by compliance
  - Remediation plans for issues
  - Board reporting of results

Severity: HIGH
Violation Type: MONITORING
Override Level: COMPLIANCE_OFFICER
```

---

## 9. HOEPA Rules

### 9.1 HOEPA High-Cost Mortgage Triggers

**Rule ID:** HOEPA-TRIG-001
**Regulation:** 12 CFR 1026.32

```yaml
Rule: Federal High-Cost Mortgage Triggers
Description: |
  A mortgage is a high-cost mortgage under HOEPA if any trigger is met.

HOEPA Triggers (2024):

1. APR Trigger:
   First Lien:
     - APR exceeds APOR by more than 6.5%
   Subordinate Lien:
     - APR exceeds APOR by more than 8.5%

2. Points and Fees Trigger:
   Loan Amount >= $26,968:
     - Points and fees > 5% of loan amount
   Loan Amount < $26,968:
     - Points and fees > $1,348 or 8%
     (Lesser of $1,348 or 8%)

3. Prepayment Penalty Trigger:
   - Prepayment penalty can be charged > 36 months after consummation, OR
   - Prepayment penalty can exceed 2% of prepaid amount

If High-Cost Mortgage:

  Prohibited Features:
    - Balloon payments
    - Negative amortization
    - Default interest increases
    - Most prepayment penalties
    - Demand features
    - Financing of points and fees

  Required Disclosures:
    - Special high-cost disclosure
    - At least 3 days before closing
    - Clear statement of high-cost status

  Additional Requirements:
    - Pre-loan counseling required
    - Homeownership counseling list
    - Pattern and practice prohibition
    - Due-on-demand limitations

Severity: CRITICAL
Violation Type: HARD_STOP
Override Level: NOT_OVERRIDABLE

Penalties:
  - Enhanced damages available
  - Extended rescission rights (3 years)
  - Assignee liability
```

---

## 10. Rule Execution Logic

### 10.1 Rule Evaluation Order

```yaml
Execution Priority:

1. Threshold Rules (First Pass):
   - HOEPA triggers
   - State high-cost triggers
   - QM points and fees

2. Timing Rules:
   - TRID deadlines
   - ECOA adverse action timing

3. Feature Rules:
   - QM prohibited features
   - HOEPA prohibited features
   - State-specific prohibitions

4. Tolerance Rules:
   - Fee tolerance calculations
   - Changed circumstance validation

5. Data Rules:
   - HMDA field validation
   - Required documentation

6. Statistical Rules:
   - Fair lending analysis
   - Pattern detection
```

### 10.2 Violation Severity Classification

```yaml
CRITICAL:
  - Must be resolved before closing
  - Cannot be overridden without senior approval
  - Regulatory penalty risk
  Examples:
    - HOEPA classification incorrect
    - TRID timing violations
    - ECOA discrimination

HIGH:
  - Should be resolved before closing
  - May require override approval
  - Significant compliance risk
  Examples:
    - Fee tolerance violations
    - QM feature issues
    - State high-cost triggers

MEDIUM:
  - Should be addressed
  - May proceed with documentation
  - Moderate compliance risk
  Examples:
    - Documentation deficiencies
    - Minor timing issues
    - Data accuracy issues

LOW:
  - Should be corrected
  - Does not block closing
  - Minor compliance risk
  Examples:
    - Best practice deviations
    - Quality control findings
    - Training opportunities

INFORMATIONAL:
  - For awareness only
  - No action required
  - Used for monitoring
  Examples:
    - Statistical outliers
    - Trend observations
    - Benchmark comparisons
```

---

## 11. Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | Senior Architect | Initial specification |
