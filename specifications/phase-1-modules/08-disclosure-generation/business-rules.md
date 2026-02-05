# Module 08: Disclosure & Document Generation - Business Rules

## Overview

This document defines the comprehensive business rules governing disclosure generation, delivery, and compliance for the Loan Origination System. These rules ensure compliance with TILA-RESPA Integrated Disclosure (TRID) requirements, state-specific regulations, and industry best practices.

---

## 1. Loan Estimate (LE) Generation Rules

### 1.1 LE Trigger Requirements

#### Rule LE-TRIGGER-001: Application Definition
**Description**: An "application" requiring LE disclosure exists when the creditor has received the six pieces of information defined by TRID.

**Required Information**:
1. Borrower name(s)
2. Borrower income
3. Borrower Social Security Number (for credit report)
4. Property address
5. Estimated property value
6. Loan amount requested

**Logic**:
```
IF all six pieces of information are received THEN
    application_received = true
    application_date = date_last_piece_received
    le_due_date = application_date + 3 business days
END IF
```

**Exceptions**:
- Pre-qualification requests without all six items do not trigger LE requirement
- Property address of "TBD" for construction loans with land not yet identified

#### Rule LE-TRIGGER-002: Three Business Day Requirement
**Description**: The Loan Estimate must be delivered or placed in mail within 3 business days of receiving an application.

**Business Day Definition**:
- All calendar days except Sundays and federal legal holidays
- For delivery purposes only (not receipt)

**Calculation**:
```
le_due_date = application_date + 3 business days
EXCLUDE: Sundays, federal_holidays
```

**Federal Holidays**:
- New Year's Day
- Martin Luther King Jr. Day
- Presidents' Day
- Memorial Day
- Juneteenth
- Independence Day
- Labor Day
- Columbus Day
- Veterans Day
- Thanksgiving Day
- Christmas Day

#### Rule LE-TRIGGER-003: Pre-Application LE Permitted
**Description**: A creditor may provide a Loan Estimate prior to receiving all six application items.

**Conditions**:
- Must clearly state it is not based on complete application
- Must provide revised LE within 3 days of receiving complete application
- Early LE becomes the official LE if no changes needed

### 1.2 LE Content Requirements

#### Rule LE-CONTENT-001: Required Sections
**Description**: Every Loan Estimate must contain all required sections per CFPB Form H-24.

**Required Sections**:
1. **Page 1**: General loan information, loan terms, projected payments, closing costs
2. **Page 2**: Closing cost details (Sections A-J), other costs, total closing costs
3. **Page 3**: Contact information, comparisons, other considerations

#### Rule LE-CONTENT-002: Loan Terms Section
**Description**: The Loan Terms section must accurately disclose loan characteristics.

| Field | Rule |
|-------|------|
| Loan Amount | Exact principal amount borrowed |
| Interest Rate | Initial rate; indicate if adjustable |
| Monthly P&I | Based on disclosed rate and loan amount |
| Prepayment Penalty | Yes/No with maximum amount if applicable |
| Balloon Payment | Yes/No with amount and due date if applicable |

#### Rule LE-CONTENT-003: Projected Payments
**Description**: Display payment amounts for each payment phase.

**Requirements**:
- Show years for each payment phase
- Include principal and interest
- Include mortgage insurance (if applicable)
- Include estimated escrow (if escrowing)
- Show total estimated monthly payment

**ARM Disclosure**:
```
IF loan_type = 'ARM' THEN
    show initial_payment_period
    show maximum_payment_amount
    show year_maximum_may_occur
END IF
```

#### Rule LE-CONTENT-004: Closing Cost Itemization
**Description**: All fees must be itemized in the appropriate section.

**Section Mapping**:
| Section | Fee Types |
|---------|-----------|
| A | Origination Charges (paid to lender/broker) |
| B | Services borrower cannot shop for |
| C | Services borrower can shop for |
| D | Total Loan Costs (A + B + C) |
| E | Taxes and Government Fees |
| F | Prepaids |
| G | Initial Escrow at Closing |
| H | Other |
| I | Total Other Costs (E + F + G + H) |
| J | Total Closing Costs (D + I - Lender Credits) |

### 1.3 LE Delivery Rules

#### Rule LE-DELIVERY-001: Delivery Methods
**Description**: LE may be delivered via multiple methods with different receipt presumptions.

| Delivery Method | Receipt Presumption |
|-----------------|---------------------|
| In-person | Same day |
| Email (with E-SIGN consent) | Same day |
| Email (without E-SIGN consent) | 3 business days |
| Regular mail | 3 business days |
| Overnight mail | 1 business day |
| Fax | Same day |

#### Rule LE-DELIVERY-002: Waiting Period
**Description**: Borrower must receive LE at least 7 business days before consummation.

**Calculation**:
```
earliest_closing_date = le_receipt_date + 7 business days
IF electronic_delivery AND esign_consent THEN
    le_receipt_date = delivery_date
ELSE IF mail_delivery THEN
    le_receipt_date = delivery_date + 3 calendar days
END IF
```

**Waiver**: Borrower may waive waiting period only for bona fide personal financial emergency.

#### Rule LE-DELIVERY-003: E-SIGN Act Compliance
**Description**: Electronic delivery must comply with E-SIGN Act requirements.

**Requirements**:
1. Consumer must consent to electronic delivery
2. Consent must be obtained before delivery
3. Consumer must demonstrate ability to access electronic format
4. Consumer must be informed of hardware/software requirements
5. Consumer must be informed of right to paper copy
6. Consumer must be informed of right to withdraw consent

---

## 2. LE Revision Rules (Changed Circumstances)

### 2.1 Valid Changed Circumstances

#### Rule LE-REVISE-001: Changed Circumstance Categories
**Description**: LE may only be revised for specific valid reasons.

**Valid Categories**:

1. **Extraordinary Event** (LE-REVISE-001a)
   - Natural disaster affecting property
   - War or civil disturbance
   - Government emergency declaration

2. **Information Inaccuracy** (LE-REVISE-001b)
   - Information provided by consumer was inaccurate
   - Information provided by consumer was incomplete
   - Must be discovered after LE was provided

3. **New Information** (LE-REVISE-001c)
   - Information not reasonably obtainable at time of LE
   - Must be material to the loan terms or costs

4. **Borrower-Requested Changes** (LE-REVISE-001d)
   - Borrower requests change to loan terms
   - Borrower requests change to settlement charges
   - Change must be documented

5. **Rate Lock Expiration** (LE-REVISE-001e)
   - Original rate lock expired
   - Loan did not close before expiration
   - Borrower did not exercise extension option

6. **Interest Rate Dependent Charges** (LE-REVISE-001f)
   - Rate was not locked at time of initial LE
   - Rate has now been locked
   - Applies only to charges that legitimately vary with rate

7. **Settlement Delay** (LE-REVISE-001g)
   - Consummation delayed for reasons beyond creditor's control
   - For more than 10 business days beyond originally scheduled date

8. **Construction Loans** (LE-REVISE-001h)
   - Changes in construction specifications
   - Changes in construction timeline
   - Applies to construction-to-permanent loans

### 2.2 Revision Timing Requirements

#### Rule LE-REVISE-002: Redisclosure Deadline
**Description**: Revised LE must be delivered within 3 business days of changed circumstance.

**Calculation**:
```
changed_circumstance_date = date change is discovered or occurs
redisclosure_due_date = changed_circumstance_date + 3 business days
```

#### Rule LE-REVISE-003: Reset Fee Comparison Date
**Description**: Valid changed circumstance resets tolerance comparison date.

**Logic**:
```
IF is_valid_changed_circumstance THEN
    new_comparison_date = revised_le_date
    affected_fees = fees_changed_due_to_circumstance
    tolerance_reset FOR affected_fees ONLY
END IF
```

### 2.3 Invalid Revision Reasons

#### Rule LE-REVISE-004: Prohibited Revision Reasons
**Description**: LE cannot be revised for certain reasons.

**Invalid Reasons**:
- Creditor error in original estimate
- Market conditions changed (unless rate lock expired)
- Vendor costs increased without changed circumstance
- Creditor wants to increase profit margin
- Regulatory guidance changed after LE issued
- Loan officer oversight or mistake

**Consequences of Invalid Revision**:
- Original LE amounts remain the tolerance baseline
- Creditor liable for excess amounts

---

## 3. Closing Disclosure (CD) Requirements

### 3.1 CD Generation Triggers

#### Rule CD-TRIGGER-001: Initial CD Requirement
**Description**: Closing Disclosure must be provided at least 3 business days before consummation.

**Business Day Definition** (for CD):
- All days except Sundays and federal legal holidays
- For both delivery and waiting period calculation

**Calculation**:
```
cd_due_date = scheduled_closing_date - 3 business days
earliest_delivery = cd_due_date - delivery_time_assumption
```

#### Rule CD-TRIGGER-002: Consummation Definition
**Description**: Consummation is when borrower becomes contractually obligated on the loan.

**Timing**:
- Typically when borrower signs promissory note
- State law determines exact moment
- May differ from disbursement date in some states

### 3.2 CD Content Requirements

#### Rule CD-CONTENT-001: Required Sections
**Description**: Closing Disclosure must contain all CFPB Form H-25 sections.

**Required Sections**:
1. **Page 1**: Closing information, transaction information, loan information, loan terms, projected payments, costs at closing
2. **Page 2**: Closing cost details (mirroring LE sections A-J)
3. **Page 3**: Calculating cash to close, summaries of transactions
4. **Page 4**: Additional loan information, contact information
5. **Page 5**: Loan calculations (total of payments, finance charge, amount financed, APR, TIP)

#### Rule CD-CONTENT-002: Actual vs. Estimated
**Description**: CD must distinguish between actual and estimated amounts.

**Display Rules**:
- Actual amounts: Display without notation
- Estimated amounts: Mark with "(e)" designation
- Estimated permitted only when actual unknown at time of disclosure

#### Rule CD-CONTENT-003: Comparison Tables
**Description**: CD must include comparison to initial LE.

**Required Comparisons**:
| Comparison Point | LE Value | CD Value | Change |
|-----------------|----------|----------|--------|
| Total Loan Costs | LE Section D | CD Section D | Variance |
| Total Other Costs | LE Section I | CD Section I | Variance |
| Total Closing Costs | LE Section J | CD Section J | Variance |
| Cash to Close | LE calculation | CD calculation | Variance |

### 3.3 CD Delivery Rules

#### Rule CD-DELIVERY-001: Three Day Waiting Period
**Description**: Borrower must receive CD at least 3 business days before consummation.

**Calculation**:
```
IF delivery_method = 'in_person' OR
   (delivery_method = 'electronic' AND esign_consent) THEN
    receipt_date = delivery_date
ELSE IF delivery_method IN ('mail', 'email_no_consent') THEN
    receipt_date = delivery_date + 3 calendar days
END IF

earliest_closing = receipt_date + 3 business days
```

**Example**:
- CD delivered via mail Monday
- Presumed received Thursday (3 calendar days)
- Earliest closing: Following Tuesday (3 business days after Thursday)

#### Rule CD-DELIVERY-002: Seller Closing Disclosure
**Description**: Seller must receive separate Closing Disclosure.

**Requirements**:
- May be provided at or before consummation
- No mandatory waiting period for seller
- Must not include borrower information that is not publicly recorded
- May omit certain charges not relevant to seller

### 3.4 CD Revision Rules

#### Rule CD-REVISE-001: Changes Requiring New 3-Day Wait
**Description**: Certain CD changes require a new 3-business-day waiting period.

**Trigger Events**(Restarts 3-day wait):
1. APR increases by more than 1/8% (0.125%) for fixed-rate loans
2. APR increases by more than 1/4% (0.25%) for adjustable-rate loans
3. Loan product changes (e.g., fixed to ARM)
4. Prepayment penalty added

#### Rule CD-REVISE-002: Changes Not Requiring New Wait
**Description**: Other CD changes do not require new waiting period.

**Non-Triggering Changes**:
- Fee amount changes within tolerance
- Non-APR-affecting cost changes
- Correction of clerical errors
- Seller credit changes

**Timing**: Corrected CD must be provided at or before consummation

#### Rule CD-REVISE-003: Post-Consummation Changes
**Description**: CD corrections after closing have specific timing requirements.

**Requirement**: Corrected CD must be provided within 30 calendar days of discovering error.

---

## 4. Tolerance Rules

### 4.1 Zero Tolerance Category

#### Rule TOLERANCE-001: Zero Tolerance Fees
**Description**: Certain fees cannot increase from LE to CD.

**Zero Tolerance Fees**:
1. Fees paid to creditor
2. Fees paid to mortgage broker
3. Fees paid to affiliate of creditor or broker
4. Fees for services where creditor did not permit shopping

**Calculation**:
```
FOR EACH fee IN zero_tolerance_fees:
    IF cd_amount > le_amount THEN
        violation = true
        cure_amount += (cd_amount - le_amount)
    END IF
END FOR
```

### 4.2 Ten Percent Tolerance Category

#### Rule TOLERANCE-002: Ten Percent Cumulative Tolerance
**Description**: Aggregate of certain fees cannot increase more than 10% from LE to CD.

**Ten Percent Category Fees**:
1. Recording fees
2. Fees for required third-party services where creditor permitted shopping but borrower selected from creditor's list
3. Fees paid to unaffiliated third parties for services not required by creditor

**Calculation**:
```
le_total = SUM(ten_percent_fees on LE)
cd_total = SUM(ten_percent_fees on CD)
allowed_increase = le_total * 0.10

IF (cd_total - le_total) > allowed_increase THEN
    violation = true
    cure_amount = (cd_total - le_total) - allowed_increase
END IF
```

### 4.3 No Tolerance Category

#### Rule TOLERANCE-003: Unlimited Variance Fees
**Description**: Certain fees have no tolerance limit.

**No Tolerance Fees**:
1. Prepaid interest
2. Property insurance premiums
3. Fees for services where borrower selected provider not on creditor's list
4. Fees paid to third-party services not required by creditor

### 4.4 Tolerance Cure Requirements

#### Rule TOLERANCE-004: Cure Timing
**Description**: Tolerance violations must be cured within 60 days of consummation.

**Cure Process**:
```
IF tolerance_violation THEN
    cure_deadline = consummation_date + 60 calendar days
    cure_method = 'refund' OR 'lender_credit'

    cure_amount = calculated_violation_amount

    IF cure_completed_date > cure_deadline THEN
        compliance_violation = true
    END IF
END IF
```

#### Rule TOLERANCE-005: Cure Documentation
**Description**: Tolerance cures must be documented.

**Required Documentation**:
- Original LE amounts
- Final CD amounts
- Calculation of variance
- Cure amount calculation
- Method of cure (refund check, credit)
- Date cure provided

---

## 5. APR Calculation Rules

### 5.1 APR Components

#### Rule APR-001: Finance Charge Inclusion
**Description**: APR calculation must include all finance charges.

**Included in Finance Charge**:
- Interest
- Origination fees
- Discount points
- Mortgage broker fees
- Mortgage insurance premiums (first 5 years for FHA)
- Settlement or closing fees paid to creditor

**Excluded from Finance Charge**:
- Fees paid to third parties not retained by creditor
- Government recording fees
- Notary fees
- Property taxes
- Hazard insurance

#### Rule APR-002: APR Calculation Method
**Description**: APR must be calculated using actuarial method per Regulation Z Appendix J.

**Formula** (simplified):
```
APR = i * n

Where:
i = periodic interest rate that equates present value of
    all payments to amount financed
n = number of periods per year
```

### 5.2 APR Accuracy Requirements

#### Rule APR-003: APR Accuracy Tolerance
**Description**: Disclosed APR must be accurate within specified tolerances.

| Loan Type | Tolerance |
|-----------|-----------|
| Regular transactions | 1/8% (0.125%) |
| Irregular transactions | 1/4% (0.25%) |

**Irregular Transaction Definition**:
- Multiple advances
- Irregular payment periods
- Irregular payment amounts

---

## 6. State-Specific Disclosure Requirements

### 6.1 State Disclosure Framework

#### Rule STATE-001: State Disclosure Applicability
**Description**: State disclosures are determined by property location.

**Determination Logic**:
```
property_state = property.address.state
required_disclosures = get_state_requirements(property_state)

FOR EACH disclosure IN required_disclosures:
    IF meets_applicability_criteria(loan, disclosure) THEN
        include_in_package(disclosure)
    END IF
END FOR
```

### 6.2 Major State Requirements

#### Rule STATE-CA-001: California Disclosures
**Description**: California-specific disclosure requirements.

| Disclosure | Trigger | Timing |
|------------|---------|--------|
| MLDS (RE 882) | All residential loans | Before commitment |
| FLL Disclosure | Licensed lender loans | At application |
| DRE Disclosure | Broker-originated | Before acceptance |
| CA Finance Lender Law | CFL licensees | At application |

#### Rule STATE-TX-001: Texas Disclosures
**Description**: Texas-specific disclosure requirements.

| Disclosure | Trigger | Timing |
|------------|---------|--------|
| Texas Section 50 Notice | Home equity loans | Before closing |
| Texas 12-Day Notice | Refinances | 12 days before closing |
| Texas Disclosure Statement | All residential | At application |

#### Rule STATE-NY-001: New York Disclosures
**Description**: New York-specific disclosure requirements.

| Disclosure | Trigger | Timing |
|------------|---------|--------|
| NY Banking Law 6-l | All residential | At application |
| NY High Cost Disclosure | High-cost loans | 3 days before closing |
| NYC UCC Filing Notice | NYC properties | At closing |

#### Rule STATE-FL-001: Florida Disclosures
**Description**: Florida-specific disclosure requirements.

| Disclosure | Trigger | Timing |
|------------|---------|--------|
| FL Brokerage Disclosure | Broker transactions | Before commitment |
| FL Hurricane Disclosure | All properties | At application |
| FL Documentary Tax Notice | All loans | At closing |

### 6.3 State High-Cost Loan Triggers

#### Rule STATE-HIGHCOST-001: State APR Thresholds
**Description**: States have varying high-cost loan APR triggers.

| State | APR Trigger (1st Lien) | APR Trigger (Subordinate) |
|-------|------------------------|---------------------------|
| CA | APOR + 6.0% | APOR + 8.0% |
| NY | APOR + 6.0% | APOR + 8.0% |
| MA | APOR + 4.0% | APOR + 4.0% |
| NJ | APOR + 3.0% | APOR + 5.0% |
| Federal (HOEPA) | APOR + 6.5% | APOR + 8.5% |

---

## 7. Intent to Proceed Rules

### 7.1 ITP Requirements

#### Rule ITP-001: Intent to Proceed Timing
**Description**: No fees may be collected until borrower indicates intent to proceed.

**Fee Collection Rules**:
```
IF borrower_indicated_itp = false THEN
    allowed_fees = ['credit_report_fee']
    max_credit_report_fee = actual_cost

    prohibit_collection_of: all other fees
END IF
```

#### Rule ITP-002: ITP Methods
**Description**: Intent to proceed may be indicated through various methods.

**Valid ITP Methods**:
- Written acknowledgment signed by borrower
- Oral statement (must be documented)
- Electronic acknowledgment
- Conduct (e.g., providing additional documents after receiving LE)

#### Rule ITP-003: ITP Documentation
**Description**: Intent to proceed must be documented.

**Required Documentation**:
- Date of ITP
- Method of ITP
- Person who received ITP
- If oral: Detailed notes of conversation
- If written: Copy of signed acknowledgment

---

## 8. Fee Itemization Rules

### 8.1 Fee Section Assignment

#### Rule FEE-001: Section A - Origination Charges
**Description**: Fees paid to the lender for originating the loan.

**Includes**:
- Origination fee (% or flat)
- Points paid for rate reduction
- Application fee
- Underwriting fee
- Processing fee
- Administration fee

**Disclosure Format**:
- Points must show both % and $ amount
- Each origination fee itemized separately

#### Rule FEE-002: Section B - Services Borrower Cannot Shop For
**Description**: Services required by creditor where borrower cannot select provider.

**Typical Items**:
- Appraisal fee
- Credit report fee
- Flood determination fee
- Tax service fee
- Title - Lender's title insurance

**Tolerance**: Zero tolerance (cannot increase)

#### Rule FEE-003: Section C - Services Borrower Can Shop For
**Description**: Services where borrower may select provider from creditor's list or independently.

**Typical Items**:
- Title - Settlement agent fee
- Title - Title search
- Survey
- Pest inspection

**Tolerance**:
- If selected from creditor list: 10% cumulative tolerance
- If selected independently: No tolerance limit

#### Rule FEE-004: Section E - Government Fees
**Description**: Taxes and fees paid to government entities.

**Typical Items**:
- Recording fees
- Transfer taxes
- State/county/city taxes

**Tolerance**: Recording fees - 10% cumulative; Taxes - No tolerance

#### Rule FEE-005: Section F - Prepaids
**Description**: Items paid at closing that are prepaid expenses.

**Typical Items**:
- Homeowner's insurance premium (months prepaid)
- Mortgage insurance premium (months prepaid)
- Prepaid interest (per diem * days)
- Property taxes (months prepaid)

**Tolerance**: No tolerance (actual amounts)

#### Rule FEE-006: Section G - Initial Escrow Payment
**Description**: Amounts deposited into escrow account at closing.

**Calculation**:
```
FOR EACH escrow_item:
    cushion_months = 2 (maximum per RESPA)
    months_until_first_payment = calculated
    initial_deposit = (cushion_months + months_until_first_payment) * monthly_amount
END FOR
```

### 8.2 Fee Comparison Rules

#### Rule FEE-007: Same Service Comparison
**Description**: Fees must be compared to same fees on LE.

**Matching Logic**:
```
FOR EACH cd_fee:
    le_fee = find_matching_fee(le_package, cd_fee.fee_code)
    IF le_fee IS NULL THEN
        le_amount = 0  # New fee added
    ELSE
        le_amount = le_fee.amount
    END IF
    variance = cd_fee.amount - le_amount
END FOR
```

---

## 9. Multi-Language Requirements

### 9.1 Translation Requirements

#### Rule LANGUAGE-001: When Translation Required
**Description**: Disclosures must be provided in borrower's language in certain circumstances.

**Requirements by State**:
| State | Requirement |
|-------|-------------|
| CA | If negotiations in Spanish, Chinese, Tagalog, Vietnamese, or Korean |
| NY | Translation required if marketing in other language |
| TX | No requirement but recommended |

#### Rule LANGUAGE-002: Translation Standards
**Description**: Translated disclosures must meet accuracy standards.

**Requirements**:
- Professional translation service or certified translator
- Translation must be accurate and complete
- Both English and translated versions must be provided
- English version is legally binding

---

## 10. Document Merge Field Rules

### 10.1 Data Source Mapping

#### Rule MERGE-001: Field Source Priority
**Description**: Merge fields have defined data source hierarchy.

**Priority Order**:
1. Explicit override values (if provided)
2. Locked loan data (rate, fees if locked)
3. Current loan data
4. Calculated values
5. Default values

#### Rule MERGE-002: Date Formatting
**Description**: Dates must be formatted consistently.

**Standard Formats**:
- Full date: "January 15, 2024"
- Short date: "01/15/2024"
- Business day calculations exclude Sundays and federal holidays

#### Rule MERGE-003: Currency Formatting
**Description**: Currency amounts must be formatted consistently.

**Standard Format**:
- Symbol: $
- Thousands separator: ,
- Decimal places: 2
- Negative: ($1,234.56) or -$1,234.56

#### Rule MERGE-004: Percentage Formatting
**Description**: Percentages must be formatted consistently.

**Standard Format**:
- Interest rates: 3 decimal places (6.875%)
- APR: 3 decimal places (7.125%)
- Points: 3 decimal places (1.000%)
- LTV/DTI: 2 decimal places (80.00%)

### 10.2 Conditional Content Rules

#### Rule MERGE-005: ARM Disclosure Conditions
**Description**: ARM-specific content displays only for ARM loans.

**Conditions**:
```
IF loan.is_arm = true THEN
    show ARM disclosure sections
    show rate adjustment tables
    show payment caps information
    show interest rate caps
END IF
```

#### Rule MERGE-006: MI Disclosure Conditions
**Description**: Mortgage insurance content displays when applicable.

**Conditions**:
```
IF loan.has_pmi = true OR loan.has_mip = true THEN
    show MI premium amounts
    show MI cancellation information (if conventional)
    show estimated MI duration
END IF
```

---

## 11. Compliance Monitoring Rules

### 11.1 Timing Compliance

#### Rule COMPLIANCE-001: LE Timing Monitor
**Description**: System must monitor LE delivery timing compliance.

**Monitoring Points**:
- Application received date recorded
- 3 business day deadline calculated
- LE delivery date tracked
- Alert if deadline approaching (1 day warning)
- Violation flagged if deadline passed

#### Rule COMPLIANCE-002: CD Timing Monitor
**Description**: System must monitor CD delivery timing compliance.

**Monitoring Points**:
- Scheduled closing date recorded
- 3 business day delivery deadline calculated
- CD delivery date tracked
- Receipt date calculated based on delivery method
- Earliest closing date calculated
- Alert if timeline at risk

### 11.2 Compliance Reporting

#### Rule COMPLIANCE-003: Compliance Dashboard Metrics
**Description**: System must track and report compliance metrics.

**Required Metrics**:
- LE on-time delivery rate
- CD on-time delivery rate
- Average LE delivery time
- Average CD delivery time
- Tolerance violation rate
- Cure completion rate
- State disclosure compliance rate

---

## 12. Exception Handling Rules

### 12.1 Deadline Extensions

#### Rule EXCEPTION-001: Waiting Period Waiver
**Description**: Borrower may waive waiting period for bona fide personal financial emergency.

**Requirements for Waiver**:
1. Must be in writing
2. Must describe emergency
3. Must be signed by all borrowers
4. Cannot be on pre-printed form
5. Emergency must be bona fide (lender cannot coach)

**Valid Emergency Examples**:
- Imminent foreclosure on current home
- Imminent eviction
- Medical emergency requiring funds

#### Rule EXCEPTION-002: Holiday Extensions
**Description**: Deadlines adjust for federal holidays.

**Adjustment Rules**:
```
IF deadline_falls_on_federal_holiday THEN
    deadline = next_business_day
END IF

IF deadline_falls_on_sunday THEN
    deadline = next_business_day  # Monday
END IF
```

### 12.2 Error Correction

#### Rule EXCEPTION-003: Clerical Error Correction
**Description**: Clerical errors may be corrected without triggering new waiting period.

**Clerical Error Definition**:
- Typographical errors
- Mathematical errors
- Errors in names/addresses that don't affect terms
- Formatting errors

**Non-Clerical Changes**:
- Any change to disclosed fees
- Changes to APR
- Changes to loan terms
- Changes affecting tolerance

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-01-15 | Compliance Team | Initial business rules |
| 1.1 | 2024-02-01 | Compliance Team | Added state requirements |
| 1.2 | 2024-02-15 | Compliance Team | Enhanced tolerance rules |
