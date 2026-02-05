# Module 10: Closing & Funding - Business Rules

## Overview

This document defines the business rules governing the Closing & Funding module. These rules ensure compliant closings, prevent wire fraud, maintain funding accuracy, enforce quality control standards, and meet investor delivery requirements.

**CRITICAL**: The rules in this module directly impact financial transactions and fraud prevention. Strict adherence is required.

---

## Table of Contents

1. [Closing Package Requirements](#1-closing-package-requirements)
2. [Clear to Close Validation](#2-clear-to-close-validation)
3. [Wire Instruction Verification Rules](#3-wire-instruction-verification-rules)
4. [Wire Fraud Prevention](#4-wire-fraud-prevention)
5. [Funding Condition Requirements](#5-funding-condition-requirements)
6. [Funding Execution Rules](#6-funding-execution-rules)
7. [Post-Closing QC Checklist](#7-post-closing-qc-checklist)
8. [Investor Delivery Requirements](#8-investor-delivery-requirements)
9. [Trailing Document Rules](#9-trailing-document-rules)
10. [Bailee Letter Requirements](#10-bailee-letter-requirements)

---

## 1. Closing Package Requirements

### 1.1 Package Creation Rules

| Rule ID | Rule | Severity | Action |
|---------|------|----------|--------|
| CPR-001 | Closing package can only be created for loans in "Approved" or "Conditionally Approved" status | BLOCKING | Prevent creation |
| CPR-002 | Only one active closing package allowed per loan | BLOCKING | Prevent creation |
| CPR-003 | Closing package type must match loan purpose (purchase/refinance) | BLOCKING | Prevent creation |
| CPR-004 | Estimated closing date must be at least 3 business days from creation | WARNING | Display warning |
| CPR-005 | Closing location state must match property state for wet closings | BLOCKING | Prevent creation |

### 1.2 Document Package Requirements

```
RULE: CPR-010 - Required Closing Documents
DESCRIPTION: Minimum documents required in every closing package
SEVERITY: BLOCKING
DOCUMENTS:
  - Promissory Note (original)
  - Security Instrument (Deed of Trust/Mortgage)
  - Closing Disclosure (final)
  - Loan Estimate (final)
  - Right of Rescission (if applicable)
  - Initial Escrow Account Disclosure
  - Truth in Lending Disclosure
  - Notice of Transfer of Servicing
  - Borrower Certification & Authorization
  - IRS Form 4506-C
  - Compliance Agreement
  - Name Affidavit
  - Signature Affidavit
  - Occupancy Affidavit
  - Anti-Coercion Statement
```

### 1.3 State-Specific Document Requirements

| State | Additional Requirements | Rule ID |
|-------|------------------------|---------|
| TX | Texas Home Equity Affidavit, 12-Day Notice | CPR-020 |
| GA | Georgia Security Deed, Georgia Rider | CPR-021 |
| NY | Attorney must be present, CEMA (if applicable) | CPR-022 |
| CA | California Disclosure Notice | CPR-023 |
| FL | Florida Rider, Mortgage Tax | CPR-024 |
| IL | Illinois Statutory Short Form | CPR-025 |

### 1.4 Loan Type-Specific Requirements

```
RULE: CPR-030 - FHA Loan Document Requirements
DOCUMENTS:
  - FHA Case Number Assignment
  - Important Notice to Homebuyers (HUD-92900-A)
  - Amendatory Clause
  - Real Estate Certification
  - Informed Consumer Choice Disclosure
  - For Your Protection: Get a Home Inspection

RULE: CPR-031 - VA Loan Document Requirements
DOCUMENTS:
  - VA Certificate of Eligibility
  - VA Loan Summary Sheet
  - Federal Collection Policy Notice
  - VA Funding Fee Payment
  - VA Assumption Disclosure

RULE: CPR-032 - USDA Loan Document Requirements
DOCUMENTS:
  - USDA Conditional Commitment
  - USDA Loan Note Guarantee
  - USDA Subsidy Recapture Notice

RULE: CPR-033 - Jumbo/Non-QM Requirements
DOCUMENTS:
  - ATR/QM Worksheet
  - Non-QM Disclosure (if applicable)
  - Asset Verification Summary
```

### 1.5 Document Preparation Rules

| Rule ID | Rule | Severity |
|---------|------|----------|
| CPR-040 | All documents must be prepared within 4 business days of closing | BLOCKING |
| CPR-041 | Documents cannot be dated more than 3 days before closing | BLOCKING |
| CPR-042 | Final CD must match within $100 of initial LE for zero-tolerance items | BLOCKING |
| CPR-043 | Loan amount on Note must match Security Instrument exactly | BLOCKING |
| CPR-044 | Borrower name on documents must match exactly across all documents | BLOCKING |
| CPR-045 | Property address must match title commitment exactly | BLOCKING |
| CPR-046 | Vesting information must match title commitment | BLOCKING |

---

## 2. Clear to Close Validation

### 2.1 CTC Prerequisites

```
RULE: CTC-001 - Clear to Close Prerequisites
DESCRIPTION: All conditions must be met before CTC can be approved
PREREQUISITES:
  1. All Prior-to-Documents (PTD) conditions satisfied
  2. All Prior-to-Closing (PTC) conditions satisfied
  3. Final underwriting approval obtained
  4. Appraisal valid and not expired
  5. Title commitment approved with acceptable exceptions
  6. Hazard insurance evidence received
  7. Flood determination completed
  8. Final credit verification within tolerance
  9. Final employment verification completed
  10. All compliance checks passed
```

### 2.2 CTC Validation Rules

| Rule ID | Rule | Tolerance | Action |
|---------|------|-----------|--------|
| CTC-010 | Credit score cannot decrease more than threshold from application | 20 points | Refer to underwriting |
| CTC-011 | New undisclosed debt requires underwriting review | Any new debt | Block CTC |
| CTC-012 | Employment must be verified within 10 business days of closing | N/A | Block CTC |
| CTC-013 | Bank statements must be dated within 45 days of closing | N/A | Block CTC |
| CTC-014 | Appraisal must be valid (within 120/180 days based on investor) | N/A | Block CTC |
| CTC-015 | Title commitment must not have expired | N/A | Block CTC |
| CTC-016 | All title requirements must be satisfied or waived | N/A | Block CTC |

### 2.3 CD Timing Rules

```
RULE: CTC-020 - Closing Disclosure Timing (TRID)
DESCRIPTION: CD delivery and waiting period requirements

INITIAL CD:
  - Must be delivered at least 3 BUSINESS days before closing
  - Waiting period begins day AFTER delivery
  - Consumer must receive CD before waiting period begins

REVISED CD TRIGGERS (Require new 3-day wait):
  - APR increases by more than 1/8% for fixed-rate
  - APR increases by more than 1/4% for adjustable-rate
  - Change in loan product
  - Addition of prepayment penalty

REVISED CD TRIGGERS (No new waiting period):
  - Seller credit changes
  - Property tax changes
  - HOA fee adjustments
  - Minor tolerance cures

WAIVER CONDITIONS:
  - Bona fide personal financial emergency
  - Written waiver signed by all borrowers
  - Cannot be pre-printed
  - Closing must occur same day as waiver

CALCULATION:
  IF CD_delivery_date = Monday THEN
    earliest_closing_date = Thursday
  IF CD_delivery_date = Friday THEN
    earliest_closing_date = Wednesday (following week)
```

### 2.4 Closing Disclosure Tolerance Rules

```
RULE: CTC-030 - Zero Tolerance Items
ITEMS: Cannot increase from LE to final CD
  - Lender origination charges
  - Transfer taxes (when lender selects provider)
  - Services where lender selects provider
CURE REQUIRED: If exceeded, lender must cure at closing

RULE: CTC-031 - 10% Cumulative Tolerance
ITEMS: Combined increase cannot exceed 10%
  - Recording fees
  - Third-party services where borrower can shop but used lender list
CURE REQUIRED: If exceeded, lender must cure within 60 days

RULE: CTC-032 - No Tolerance Limit
ITEMS: Can change without limit
  - Prepaid interest
  - Homeowner's insurance
  - Property taxes
  - Services where borrower selected provider not on lender list
```

### 2.5 CTC Approval Workflow

```
RULE: CTC-040 - CTC Approval Authority
LEVELS:
  - Standard Loans (conforming): Senior Processor or above
  - High-Balance Conforming: Underwriter or above
  - Jumbo (>$1M): Senior Underwriter or above
  - Non-QM: Designated Non-QM Approver
  - Loans with exceptions: Approval level + 1

CONDITIONS FOR APPROVAL:
  - All prerequisites validated
  - No outstanding conditions blocking closing
  - CD tolerance review completed
  - Compliance audit passed
  - File integrity verified
```

---

## 3. Wire Instruction Verification Rules

### 3.1 Mandatory Verification Requirements

```
RULE: WIR-001 - Wire Instruction Verification Required
DESCRIPTION: All wire instructions MUST be verified before use
SEVERITY: CRITICAL - BLOCKING

VERIFICATION METHODS (in order of preference):
  1. Phone callback to KNOWN number (not from wire instructions)
  2. Secure portal verification
  3. In-person verification
  4. Bank account verification service

PROHIBITED VERIFICATION METHODS:
  - Email confirmation alone
  - Text/SMS confirmation alone
  - Fax confirmation
  - Reply to same email that sent instructions
```

### 3.2 Callback Verification Rules

| Rule ID | Rule | Severity |
|---------|------|----------|
| WIR-010 | Callback MUST use independently sourced phone number | CRITICAL |
| WIR-011 | Callback number CANNOT come from wire instruction document | CRITICAL |
| WIR-012 | Callback must reach known contact at verified company | CRITICAL |
| WIR-013 | Callback must verify ALL wire details (routing, account, amount) | CRITICAL |
| WIR-014 | Callback verification must be documented with timestamp | CRITICAL |
| WIR-015 | Different person must perform callback than person receiving instructions | CRITICAL |

### 3.3 Dual Control Requirements

```
RULE: WIR-020 - Dual Control for Wire Instructions
DESCRIPTION: All wire instructions require dual verification
SEVERITY: CRITICAL

REQUIREMENTS:
  - Primary verification: Initial callback/verification
  - Secondary verification: Independent review and confirmation
  - Verifiers MUST be different individuals
  - Secondary verifier cannot be subordinate of primary
  - Both verifications must be completed before wire approved

MINIMUM AUTHORITY LEVELS:
  - Primary: Processor, Closer, Funding Coordinator
  - Secondary: Senior Processor, Manager, or designated approver
  - Wires > $500,000: Secondary must be Manager or above
  - Wires > $1,000,000: VP or designated authority required
```

### 3.4 Wire Instruction Validity Rules

| Rule ID | Rule | Action |
|---------|------|--------|
| WIR-030 | Wire instructions valid for maximum 5 business days | Auto-expire |
| WIR-031 | Wire instructions must specify exact amount | Block if range |
| WIR-032 | Wire instructions must have complete beneficiary info | Block if incomplete |
| WIR-033 | ABA routing number must be valid and active | Block if invalid |
| WIR-034 | Account number must meet bank format requirements | Block if invalid |
| WIR-035 | Instructions dated > 7 days old require re-verification | Require new verification |

---

## 4. Wire Fraud Prevention

### 4.1 Fraud Detection Rules

```
RULE: WFP-001 - Wire Fraud Red Flags
DESCRIPTION: Indicators requiring enhanced verification
SEVERITY: CRITICAL

RED FLAGS - AUTOMATIC HOLD:
  1. Wire instructions received via email (especially from free email providers)
  2. Last-minute changes to wire instructions
  3. Changes within 48 hours of closing
  4. Wire instructions different from previous transactions with same party
  5. Request to expedite or rush wire
  6. Unusual urgency or pressure to complete wire
  7. Instructions to send to personal account
  8. Bank account in different state than title company
  9. Routing number doesn't match bank name
  10. Contact information doesn't match known records

RED FLAGS - ENHANCED VERIFICATION:
  1. First-time wire to this beneficiary
  2. Wire amount significantly different from estimated
  3. Multiple small wires instead of one large wire
  4. Instructions received from third party
  5. Contact person is new or unfamiliar
```

### 4.2 Change Detection Rules

| Rule ID | Rule | Risk Level | Action |
|---------|------|------------|--------|
| WFP-010 | Any change to routing number | CRITICAL | Full re-verification required |
| WFP-011 | Any change to account number | CRITICAL | Full re-verification required |
| WFP-012 | Beneficiary name change | HIGH | Enhanced verification required |
| WFP-013 | Bank name change | CRITICAL | Full re-verification required |
| WFP-014 | Amount change > 5% | MEDIUM | Verification of new amount |
| WFP-015 | Change within 24 hours of wire | CRITICAL | Manager approval required |
| WFP-016 | Change source differs from original source | CRITICAL | Full re-verification required |

### 4.3 Fraud Prevention Controls

```
RULE: WFP-020 - Mandatory Fraud Prevention Controls
CONTROLS:

1. EMAIL SECURITY:
   - Never rely solely on email for wire instructions
   - Verify sender domain matches known company domain
   - Check for email spoofing indicators
   - Be suspicious of urgent or unusual requests

2. PHONE VERIFICATION:
   - Always use independently sourced phone numbers
   - Verify identity of person confirming
   - Document name, title, and callback number
   - Be suspicious if person is evasive

3. DOCUMENTATION:
   - Record all verification attempts
   - Document any red flags identified
   - Maintain audit trail of all wire instruction changes
   - Screenshot email headers if wire instructions via email

4. ESCALATION:
   - Immediately escalate suspected fraud
   - Do not proceed with wire if any doubt
   - Contact FBI IC3 if fraud confirmed or suspected
   - Notify all parties if compromise detected
```

### 4.4 Business Email Compromise (BEC) Rules

```
RULE: WFP-030 - BEC Prevention
DESCRIPTION: Rules to prevent Business Email Compromise attacks

NEVER:
  - Send wire based on email alone
  - Change wire instructions without verbal confirmation
  - Accept "urgent" wire changes without verification
  - Wire to personal accounts
  - Wire to accounts in unusual locations

ALWAYS:
  - Verify via callback to known number
  - Question any last-minute changes
  - Confirm with multiple parties
  - Document all verification steps
  - Report suspicious requests

RESPONSE TO SUSPECTED BEC:
  1. STOP - Do not proceed with wire
  2. VERIFY - Call known contacts directly
  3. REPORT - Notify management and security
  4. PRESERVE - Keep all emails and communications
  5. ESCALATE - Report to FBI IC3 if confirmed
```

---

## 5. Funding Condition Requirements

### 5.1 Prior to Funding Conditions

```
RULE: FND-001 - Standard Prior to Funding Conditions
CONDITIONS REQUIRED BEFORE FUNDING:

DOCUMENTATION:
  - All closing documents executed
  - Notarized documents confirmed
  - Title company closing confirmation
  - Settlement statement reconciled
  - All riders and addenda executed

TITLE:
  - Final title policy or commitment to issue
  - All title requirements cleared
  - CPL (Closing Protection Letter) received
  - No liens recorded since commitment date

INSURANCE:
  - Hazard insurance evidence with mortgagee clause
  - Flood insurance (if applicable)
  - Mortgage insurance certificate (if applicable)
  - Title insurance commitment

COMPLIANCE:
  - Final compliance audit completed
  - No TRID violations identified
  - HMDA data verified
  - All required notices provided

WIRE:
  - Wire instructions verified and approved
  - Dual verification completed
  - Wire amount matches settlement statement
```

### 5.2 Condition Category Rules

| Category | Blocking Status | Waiver Authority |
|----------|----------------|------------------|
| Documentation | Blocking until satisfied | Manager |
| Title | Blocking until satisfied | VP or above |
| Insurance | Blocking until satisfied | Manager |
| Compliance | Blocking - No waiver allowed | N/A |
| Investor | Blocking until satisfied | VP or above |
| Internal | Warning only | Processor |

### 5.3 Condition Satisfaction Rules

```
RULE: FND-010 - Condition Satisfaction Requirements
DOCUMENTATION REQUIRED FOR SATISFACTION:

DOCUMENT CONDITIONS:
  - Actual document received and reviewed
  - Document meets specified requirements
  - Document dated appropriately
  - Verified by designated reviewer

VERIFICATION CONDITIONS:
  - Verification form completed
  - Source verified as legitimate
  - Results within acceptable parameters
  - Documented in loan file

CALCULATION CONDITIONS:
  - Calculation worksheet completed
  - Results match closing documents
  - Variance explanation (if any)
  - Reviewed by second person
```

### 5.4 Condition Waiver Rules

| Rule ID | Rule | Requirements |
|---------|------|--------------|
| FND-020 | Compliance conditions cannot be waived | N/A |
| FND-021 | Investor-required conditions need investor approval to waive | Written investor approval |
| FND-022 | Documentation waivers require compensating factors | Documented justification |
| FND-023 | All waivers must be documented with reason | Written explanation |
| FND-024 | Waivers require approval one level above normal | Approval in writing |
| FND-025 | Post-closing waiver creates trailing condition | Track until resolved |

---

## 6. Funding Execution Rules

### 6.1 Pre-Funding Checklist

```
RULE: FND-030 - Pre-Funding Verification Checklist
CHECKLIST ITEMS:

□ All funding conditions satisfied or properly waived
□ Closing confirmed complete by title/attorney
□ All documents executed (verified signature pages)
□ Wire instructions verified and approved
□ Funding amount matches settlement statement
□ No outstanding compliance issues
□ Final 4506-C submitted to IRS
□ Hazard insurance binder received
□ Flood insurance (if required) received
□ Mortgage insurance certificate (if applicable)
□ Title policy or commitment received
□ Recording arrangements confirmed
□ Warehouse availability confirmed (if applicable)
□ Investor commitment valid
□ Funding cutoff time achievable

ALL ITEMS MUST BE CHECKED BEFORE FUNDING
```

### 6.2 Funding Approval Authority

| Loan Amount | Approval Authority | Secondary Approval |
|-------------|-------------------|-------------------|
| < $500,000 | Funding Coordinator | None required |
| $500,000 - $1,000,000 | Senior Funder | Manager review |
| $1,000,000 - $2,000,000 | Manager | VP review |
| > $2,000,000 | VP | SVP review |
| Non-QM any amount | Designated approver | VP review |

### 6.3 Funding Cutoff Rules

```
RULE: FND-040 - Funding Cutoff Times
STANDARD CUTOFFS:

WAREHOUSE LINES:
  - Most banks: 2:00 PM local time
  - Some regional banks: 1:00 PM local time
  - Check specific line requirements

FEDERAL RESERVE:
  - Fedwire: 6:00 PM ET
  - Large value: Submit by 4:00 PM ET recommended

SAME-DAY FUNDING REQUIREMENTS:
  - All conditions cleared by 11:00 AM local
  - Wire approval by 12:00 PM local
  - Wire submitted by 1:00 PM local
  - Buffer for processing issues

NEXT-DAY FUNDING:
  - Conditions cleared by 3:00 PM local
  - Wire prepared for morning submission
```

### 6.4 Funding Amount Verification

| Rule ID | Rule | Tolerance | Action |
|---------|------|-----------|--------|
| FND-050 | Funding amount must match settlement statement | $0 | Block until resolved |
| FND-051 | Wire amount must match approved instructions | $0 | Block until resolved |
| FND-052 | Total disbursements must equal total receipts | $0.01 | Document explanation |
| FND-053 | Credits and debits must balance | $0 | Block until resolved |
| FND-054 | Prorations calculated correctly | $10 | Document if variance |

### 6.5 Post-Funding Requirements

```
RULE: FND-060 - Post-Funding Requirements
IMMEDIATE (Same day):
  - Funding confirmation obtained
  - Wire confirmation saved to file
  - Loan status updated to "Funded"
  - Title company notified of funding
  - Recording authorized

WITHIN 24 HOURS:
  - Warehouse bank notified
  - Settlement statement finalized
  - Funding report generated
  - Borrower notification sent

WITHIN 3 BUSINESS DAYS:
  - Recording confirmation obtained
  - Final title policy ordered
  - Servicing transfer notification sent
  - Investor delivery initiated
```

---

## 7. Post-Closing QC Checklist

### 7.1 QC Selection Criteria

```
RULE: QC-001 - QC Selection Requirements
MANDATORY QC (100% Selection):
  - First loan by new loan officer
  - Loans with credit score < 640
  - Loans with DTI > 45%
  - Loans with LTV > 95%
  - Manual underwrite loans
  - Non-QM loans
  - Loans with appraisal conditions
  - Loans with compliance findings cured
  - Loans flagged by fraud detection

RANDOM SELECTION:
  - Minimum 10% of all other loans
  - Selection within 5 days of funding
  - Stratified by loan officer, branch, product

DISCRETIONARY SELECTION:
  - At management discretion
  - Loans with unusual circumstances
  - Trending issues identified
```

### 7.2 QC Review Checklist

```
RULE: QC-010 - Post-Closing QC Checklist
REVIEW AREAS:

1. LOAN APPLICATION REVIEW:
   □ Application complete and accurate
   □ All borrowers properly identified
   □ Social Security numbers verified
   □ Property information accurate
   □ Purpose of loan correct
   □ Occupancy intent verified

2. INCOME/EMPLOYMENT VERIFICATION:
   □ Income calculated correctly
   □ Employment verified within timeframe
   □ Pay stubs match employer verification
   □ Self-employment income documented
   □ Other income properly verified
   □ Verbal VOE obtained prior to closing

3. ASSET VERIFICATION:
   □ Assets verified from acceptable sources
   □ Large deposits explained
   □ Gift funds properly documented
   □ Reserves calculated correctly
   □ Down payment source verified

4. CREDIT REVIEW:
   □ Credit report dated appropriately
   □ All liabilities disclosed
   □ Credit score accurate
   □ New debt checked before closing
   □ Derogatory credit explained

5. PROPERTY/APPRAISAL REVIEW:
   □ Appraisal meets requirements
   □ Comparable sales appropriate
   □ Adjustments reasonable
   □ Property type correct
   □ Condition reported accurately
   □ Photos match property

6. UNDERWRITING REVIEW:
   □ DTI calculated correctly
   □ LTV/CLTV accurate
   □ Reserves verified
   □ Compensating factors documented
   □ Conditions appropriately cleared
   □ Decision properly supported

7. COMPLIANCE REVIEW:
   □ TRID timing met
   □ Tolerance cures applied correctly
   □ All disclosures provided
   □ Fair lending requirements met
   □ HMDA data accurate
   □ State requirements satisfied

8. CLOSING DOCUMENT REVIEW:
   □ Note matches approval
   □ Security instrument accurate
   □ CD matches approval terms
   □ All signatures obtained
   □ Notarization proper
   □ Recording confirmed
```

### 7.3 QC Finding Severity

| Severity | Definition | Examples | Required Action |
|----------|------------|----------|-----------------|
| Critical | Material misrepresentation, fraud indicators, investor breach | Income fraud, undisclosed debt, occupancy fraud | Immediate escalation, potential repurchase |
| Major | Significant documentation or calculation errors | Incorrect DTI, missing verification, calculation error | Must cure before delivery |
| Minor | Technical errors not affecting eligibility | Date formatting, minor typographical errors | Correct and document |
| Observation | Process improvements, not defects | Efficiency opportunities, training needs | Document for trending |

### 7.4 QC Defect Curing Rules

```
RULE: QC-020 - QC Finding Resolution
RESOLUTION REQUIREMENTS:

CRITICAL FINDINGS:
  - Escalate to senior management within 24 hours
  - Determine if loan is saleable
  - Contact investor if already delivered
  - Document all remediation steps
  - May require repurchase or indemnification

MAJOR FINDINGS:
  - Resolve within 5 business days
  - Document correction clearly
  - Obtain corrected documents if needed
  - Re-verify calculations
  - Sign-off required before delivery

MINOR FINDINGS:
  - Resolve within 10 business days
  - Document correction
  - No re-delivery required
  - Track for trending

ROOT CAUSE ANALYSIS:
  - All critical and major findings require root cause
  - Document responsible party
  - Identify process improvement
  - Track trends by category
```

---

## 8. Investor Delivery Requirements

### 8.1 Delivery Timing Requirements

| Investor | Delivery Deadline | Consequence of Late Delivery |
|----------|------------------|------------------------------|
| Fannie Mae | 60 days from note date | Pair-off fee, potential price adjustment |
| Freddie Mac | 60 days from note date | Pair-off fee, potential price adjustment |
| Ginnie Mae | 30 days from pooling | Buyout from pool |
| Private Investors | Per commitment | Per agreement, typically price adjustment |

### 8.2 Collateral File Requirements

```
RULE: DEL-001 - Collateral File Contents
REQUIRED DOCUMENTS:

ORIGINAL WET-INK DOCUMENTS:
  1. Promissory Note (endorsed in blank)
  2. Allonge (if endorsements don't fit on note)

CERTIFIED/RECORDED DOCUMENTS:
  3. Security Instrument (recorded)
  4. Assignment of Mortgage (if applicable)
  5. Intervening assignments (if applicable)

CERTIFIED COPIES:
  6. Final Title Policy
  7. Hazard Insurance Declaration
  8. Flood Insurance (if applicable)
  9. Mortgage Insurance Certificate (if applicable)

ADDITIONAL DOCUMENTS:
  10. Bailee letter (from warehouse bank)
  11. Closing instructions
  12. Settlement statement
```

### 8.3 Note Endorsement Rules

```
RULE: DEL-010 - Note Endorsement Requirements
ENDORSEMENT REQUIREMENTS:

BLANK ENDORSEMENT:
  - "Pay to the order of _____________, without recourse"
  - Signed by authorized officer
  - Original signature required
  - Stamped signatures not acceptable

ALLONGE REQUIREMENTS (if used):
  - Must be permanently affixed to note
  - References note date, amount, borrower
  - Contains complete endorsement chain
  - Original signatures required

ENDORSEMENT CHAIN:
  - Must show complete chain of title
  - Each prior holder endorsed to next
  - Final endorsement is blank
  - No gaps in chain
```

### 8.4 Investor-Specific Requirements

```
RULE: DEL-020 - Fannie Mae Delivery Requirements
REQUIREMENTS:
  - Note endorsed in blank
  - Security instrument recorded
  - Title insurance policy issued
  - Hazard insurance with proper coverage
  - Flood insurance (if in flood zone)
  - All riders properly executed
  - Data matches Loan Delivery system
  - Loan delivered via Loan Delivery

RULE: DEL-021 - Freddie Mac Delivery Requirements
REQUIREMENTS:
  - Note endorsed in blank
  - Security instrument recorded
  - Title insurance policy issued
  - Hazard insurance minimum coverage
  - Flood certification current
  - All Freddie-specific riders
  - Data matches Loan Selling Advisor
  - Loan delivered via Loan Selling Advisor

RULE: DEL-022 - Ginnie Mae Delivery Requirements
REQUIREMENTS:
  - Custodial agreement in place
  - Documents delivered to custodian
  - Pool certification completed
  - FHA/VA/USDA case numbers valid
  - All government endorsements
  - Monthly reporting requirements
```

### 8.5 Delivery Review Rules

| Rule ID | Rule | Action if Failed |
|---------|------|------------------|
| DEL-030 | Note must be original, not copy | Reject delivery |
| DEL-031 | All signatures must be original | Reject delivery |
| DEL-032 | Endorsements must be complete | Return for correction |
| DEL-033 | Data must match documents exactly | Return for correction |
| DEL-034 | Recording information must be complete | Hold until recorded |
| DEL-035 | Title policy must be issued or commitment in place | Hold until received |

---

## 9. Trailing Document Rules

### 9.1 Trailing Document Definitions

```
RULE: TRL-001 - Trailing Document Categories
CATEGORY A - MUST RECEIVE WITHIN 30 DAYS:
  - Recorded Security Instrument
  - Recorded Assignment of Mortgage
  - Final Title Policy

CATEGORY B - MUST RECEIVE WITHIN 60 DAYS:
  - Tax Certificate
  - Recorded Subordination Agreement
  - Survey (if required)

CATEGORY C - MUST RECEIVE WITHIN 90 DAYS:
  - Final HUD-1/Settlement Statement
  - Other recorded documents
```

### 9.2 Trailing Document Tracking

| Rule ID | Rule | Action |
|---------|------|--------|
| TRL-010 | Trailing documents tracked from funding date | Automated tracking |
| TRL-011 | Reminder sent at 50% of deadline | Automated email |
| TRL-012 | Escalation at 75% of deadline | Manager notification |
| TRL-013 | Investor notification at deadline | Formal communication |
| TRL-014 | Past-due trailing docs reported weekly | Management report |

### 9.3 Recording Requirements

```
RULE: TRL-020 - Document Recording Requirements
RECORDING TIMELINE:
  - Security instrument: Record within 3 business days of closing
  - Assignment: Record within 15 days of closing
  - Any subordination: Record prior to security instrument

RECORDING VERIFICATION:
  - Obtain recording confirmation
  - Verify recording number and date
  - Verify recording county is correct
  - Confirm no errors in recorded document
  - Obtain certified copy

RECORDING REJECTION HANDLING:
  - Identify reason for rejection
  - Correct document if possible
  - Re-record corrected document
  - Document all correction steps
  - Update investor if delivery delayed
```

### 9.4 Investor Trailing Document Requirements

| Investor | Trailing Doc Deadline | Extension Available | Consequence |
|----------|----------------------|---------------------|-------------|
| Fannie Mae | 180 days | Yes, with justification | Repurchase demand |
| Freddie Mac | 365 days | Limited | Repurchase demand |
| Ginnie Mae | 90 days | No | Pool buyout |
| Private | Per agreement | Varies | Per agreement |

---

## 10. Bailee Letter Requirements

### 10.1 Bailee Letter Purpose

```
RULE: BAL-001 - Bailee Letter Requirements
PURPOSE:
  - Authorizes third party to hold original collateral
  - Establishes rights and obligations of parties
  - Protects lender's interest in collateral documents
  - Required for warehouse lending

WHEN REQUIRED:
  - Warehouse funding prior to investor purchase
  - Document custodian arrangements
  - Transfer between custodians
  - Any third-party document holding
```

### 10.2 Bailee Letter Contents

```
RULE: BAL-010 - Required Bailee Letter Elements
REQUIRED ELEMENTS:

PARTIES:
  - Bailor (document owner)
  - Bailee (document holder)
  - Underlying borrower reference

DOCUMENT LIST:
  - Original Note
  - Recorded Security Instrument (or copy pending recording)
  - Assignment of Mortgage
  - Other original documents held

TERMS:
  - Acknowledgment of receipt
  - Bailee responsibilities
  - Release conditions
  - Liability provisions
  - Return requirements

AUTHORIZATION:
  - Specific release instructions
  - Authorized signatories
  - Wire instruction handling (if applicable)
```

### 10.3 Bailee Letter Execution Rules

| Rule ID | Rule | Severity |
|---------|------|----------|
| BAL-020 | Bailee letter required before releasing original note | BLOCKING |
| BAL-021 | Bailee letter must be executed before warehouse advance | BLOCKING |
| BAL-022 | Release only to party specified in bailee letter | CRITICAL |
| BAL-023 | Bailee letter expires per stated terms | Track expiration |
| BAL-024 | New bailee letter required for each transfer | BLOCKING |
| BAL-025 | Warehouse bank acknowledgment required | BLOCKING |

### 10.4 Document Release Rules

```
RULE: BAL-030 - Document Release Authorization
RELEASE REQUIREMENTS:

RELEASE TO INVESTOR:
  - Bailee letter release authorization
  - Investor purchase confirmed
  - Wire received and confirmed
  - Release form executed

RELEASE TO NEW CUSTODIAN:
  - New bailee letter in place
  - Release authorization from prior bailee
  - Transfer tracking documented
  - Chain of custody maintained

PROHIBITED RELEASES:
  - To unauthorized parties
  - Without proper authorization
  - To general delivery
  - Without tracking number
```

---

## Appendix A: Tolerance and Threshold Summary

| Item | Tolerance/Threshold | Reference |
|------|---------------------|-----------|
| CD APR change (fixed) | 0.125% | CTC-020 |
| CD APR change (ARM) | 0.25% | CTC-020 |
| Zero tolerance items | $0 | CTC-030 |
| 10% tolerance items | 10% cumulative | CTC-031 |
| Credit score decrease | 20 points | CTC-010 |
| Wire instruction validity | 5 business days | WIR-030 |
| Wire instruction age requiring re-verify | 7 days | WIR-035 |
| Wire amount change | 5% | WFP-014 |
| CD to LE match | $100 | CPR-042 |
| Funding amount variance | $0 | FND-050 |
| Settlement statement balance | $0.01 | FND-052 |
| QC random selection rate | 10% minimum | QC-001 |
| Fannie/Freddie delivery | 60 days | DEL-001 |
| Ginnie Mae pooling | 30 days | DEL-001 |
| Category A trailing docs | 30 days | TRL-001 |
| Category B trailing docs | 60 days | TRL-001 |
| Category C trailing docs | 90 days | TRL-001 |

---

## Appendix B: Approval Authority Matrix

| Action | Min Authority | Elevated Amount/Risk | Notes |
|--------|--------------|---------------------|-------|
| CTC Approval (conforming) | Sr. Processor | Underwriter | High-balance |
| CTC Approval (jumbo) | Sr. Underwriter | VP | >$1M |
| Wire verification (primary) | Processor | N/A | All wires |
| Wire verification (secondary) | Sr. Processor | Manager | >$500K |
| Wire approval | Manager | VP | >$1M |
| Funding approval | Funder | VP | >$2M |
| Condition waiver | Manager | VP | Investor conditions |
| QC finding waiver | QC Manager | VP | Critical findings |
| Delivery exception | Delivery Mgr | VP | Time-sensitive |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
