# Module 04: Credit & Verification Services - Business Rules

## Document Control
- **Version**: 1.0.0
- **Last Updated**: 2025-01-15
- **Author**: Senior Software Architect
- **Status**: Draft
- **Classification**: Internal - Business Critical

---

## Table of Contents
1. [Overview](#overview)
2. [Credit Pull Authorization Rules](#credit-pull-authorization-rules)
3. [Soft Pull vs Hard Pull Rules](#soft-pull-vs-hard-pull-rules)
4. [Credit Score Selection Rules](#credit-score-selection-rules)
5. [Credit Report Expiration Rules](#credit-report-expiration-rules)
6. [Tradeline Analysis Rules](#tradeline-analysis-rules)
7. [DTI Calculation from Credit Liabilities](#dti-calculation-from-credit-liabilities)
8. [Verification Requirements by Product](#verification-requirements-by-product)
9. [AUS Submission Rules](#aus-submission-rules)
10. [AUS Finding Interpretation](#aus-finding-interpretation)
11. [Fraud Detection Rules](#fraud-detection-rules)
12. [Reissue and Refresh Rules](#reissue-and-refresh-rules)
13. [Rule Exception Process](#rule-exception-process)

---

## Overview

This document defines the business rules governing credit and verification services within the Loan Origination System. These rules ensure compliance with:
- Fair Credit Reporting Act (FCRA)
- Equal Credit Opportunity Act (ECOA)
- Fannie Mae Selling Guide
- Freddie Mac Seller/Servicer Guide
- Consumer Financial Protection Bureau (CFPB) regulations
- Internal risk management policies

### Rule Priority
1. Federal regulations (FCRA, ECOA, TILA)
2. GSE requirements (Fannie Mae, Freddie Mac)
3. Agency requirements (FHA, VA, USDA)
4. Investor requirements
5. Internal company policies

---

## Credit Pull Authorization Rules

### BR-CR-001: Written Authorization Requirement

**Rule Statement:** A hard credit inquiry requires documented written authorization from the borrower before the credit pull can be executed.

**Conditions:**
| Condition | Requirement |
|-----------|-------------|
| Hard pull for credit decision | Written authorization required |
| Soft pull for prequalification | Authorization recommended but not required |
| Soft pull for account monitoring | No authorization required |

**Authorization Components:**
```
REQUIRED AUTHORIZATION ELEMENTS:
1. Borrower's full legal name
2. Borrower's SSN (complete or last 4)
3. Clear statement authorizing credit inquiry
4. Purpose of credit inquiry
5. Date of authorization
6. Borrower's signature (wet or electronic)
7. Identity of entity authorized to pull credit
```

**Implementation:**
```python
def validate_credit_authorization(authorization: CreditAuthorization) -> ValidationResult:
    """
    Validates credit pull authorization meets FCRA requirements.
    """
    errors = []

    # Check required fields
    if not authorization.borrower_name:
        errors.append("Borrower name required")

    if not authorization.ssn_present:
        errors.append("SSN identification required")

    if not authorization.authorization_statement:
        errors.append("Authorization statement required")

    if not authorization.signature:
        errors.append("Borrower signature required")

    if not authorization.signature_date:
        errors.append("Signature date required")

    # Check signature date not in future
    if authorization.signature_date > date.today():
        errors.append("Authorization date cannot be in the future")

    # Check authorization not expired (90 days per company policy)
    if (date.today() - authorization.signature_date).days > 90:
        errors.append("Authorization expired (> 90 days old)")

    # Verify electronic signature compliance
    if authorization.signature_type == 'ELECTRONIC':
        if not validate_esign_compliance(authorization):
            errors.append("Electronic signature does not meet E-SIGN Act requirements")

    return ValidationResult(valid=len(errors) == 0, errors=errors)
```

**FCRA Permissible Purpose Codes:**
| Code | Purpose | Description |
|------|---------|-------------|
| PP01 | Consumer Consent | Written instructions of the consumer |
| PP02 | Credit Transaction | Credit transaction initiated by consumer |
| PP03 | Account Review | Review or collection of existing account |
| PP04 | Employment | Employment purposes (separate authorization required) |
| PP05 | Insurance | Insurance underwriting |
| PP06 | Government | Determining eligibility for government license/benefit |
| PP07 | Business Need | Legitimate business need in transaction initiated by consumer |

---

### BR-CR-002: Co-Borrower Authorization

**Rule Statement:** Each co-borrower on the loan application must provide separate credit authorization.

**Conditions:**
- Joint credit report requires authorization from both borrowers
- Non-borrowing spouse authorization required only if residing in community property state AND property is being used as collateral
- Power of Attorney can authorize credit pull only if POA specifically grants this authority

**Community Property States:**
- Arizona, California, Idaho, Louisiana, Nevada, New Mexico, Texas, Washington, Wisconsin

---

### BR-CR-003: Authorization Storage and Audit

**Rule Statement:** Credit authorizations must be stored securely and linked to the corresponding credit pull for audit purposes.

**Requirements:**
1. Authorization document stored with AES-256 encryption
2. Immutable link created between authorization and credit report
3. Access to authorization logged per FCRA requirements
4. Retention period: 5 years after loan closure or denial

---

## Soft Pull vs Hard Pull Rules

### BR-SP-001: Soft Pull Permitted Uses

**Rule Statement:** Soft credit inquiries may be performed for specific permitted purposes without impacting borrower's credit score.

**Permitted Soft Pull Uses:**
| Use Case | Soft Pull Allowed | Notes |
|----------|-------------------|-------|
| Prequalification | Yes | No firm credit offer |
| Rate shopping comparison | Yes | Before formal application |
| Identity verification | Yes | Limited credit data |
| Account review (existing customer) | Yes | For servicing purposes |
| Promotional offers | Yes | Consumer did not initiate |
| Employment screening | Yes | Different reporting mechanism |

**Prohibited Soft Pull Uses:**
- Final underwriting decision
- Firm commitment letter
- Clear to close determination
- Loan delivery to investor

---

### BR-SP-002: Hard Pull Triggers

**Rule Statement:** A hard credit inquiry must be performed when the borrower has submitted a completed loan application with intent to proceed.

**Hard Pull Required When:**
```
HARD PULL TRIGGERS:
1. Loan application submitted with all four identifiers:
   - Name
   - SSN
   - Property address (or intent to purchase specific property)
   - Loan amount requested

2. Borrower requests a loan estimate

3. Underwriting submission required

4. AUS submission (DU/LPA)

5. Credit decision for loan approval
```

**Implementation Logic:**
```python
def determine_pull_type(application: LoanApplication, purpose: str) -> PullType:
    """
    Determines whether soft or hard pull is required.
    """
    # Prequalification scenarios - soft pull
    if purpose == 'PREQUALIFICATION':
        if not application.has_specific_property:
            return PullType.SOFT

    # Complete application triggers hard pull
    if application.is_complete:
        if all([
            application.borrower_name,
            application.borrower_ssn,
            application.property_address or application.purchase_intent,
            application.loan_amount
        ]):
            return PullType.HARD

    # AUS submission always requires hard pull
    if purpose in ['DU_SUBMISSION', 'LPA_SUBMISSION']:
        return PullType.HARD

    # Underwriting review requires hard pull
    if purpose == 'UNDERWRITING':
        return PullType.HARD

    # Default to soft for informational purposes
    return PullType.SOFT
```

---

### BR-SP-003: Soft to Hard Pull Conversion

**Rule Statement:** A loan may be initiated with a soft pull but must be converted to a hard pull before credit decision.

**Conversion Rules:**
1. Original soft pull data may be used for prequalification only
2. Hard pull must be obtained within 10 days of soft pull for data consistency
3. If more than 10 days elapsed, new hard pull required
4. Soft pull cannot be "upgraded" - new hard pull transaction required

---

## Credit Score Selection Rules

### BR-CS-001: Representative Score Determination

**Rule Statement:** The representative credit score for underwriting is determined using the middle score rule for three scores, lower of two for two scores, or the single score if only one is available.

**Score Selection Algorithm:**
```python
def calculate_representative_score(
    equifax_score: Optional[int],
    experian_score: Optional[int],
    transunion_score: Optional[int]
) -> int:
    """
    Calculates the representative credit score per GSE guidelines.
    """
    scores = [s for s in [equifax_score, experian_score, transunion_score] if s is not None]

    if len(scores) == 0:
        raise NoScoreAvailableError("No credit scores available")

    if len(scores) == 1:
        # Single score - use it
        return scores[0]

    if len(scores) == 2:
        # Two scores - use the lower
        return min(scores)

    if len(scores) == 3:
        # Three scores - use the middle
        scores.sort()
        return scores[1]  # Middle score
```

**Examples:**
| Equifax | Experian | TransUnion | Representative Score |
|---------|----------|------------|---------------------|
| 720 | 735 | 745 | 735 (middle) |
| 680 | 710 | - | 680 (lower of two) |
| 750 | - | - | 750 (only score) |
| 690 | 690 | 710 | 690 (middle when tied) |

---

### BR-CS-002: Multiple Borrower Score Selection

**Rule Statement:** For loans with multiple borrowers, the lowest representative score among all borrowers is used for pricing and eligibility.

**Implementation:**
```python
def get_qualifying_score(borrowers: List[Borrower]) -> int:
    """
    Returns the qualifying credit score for the loan.
    """
    representative_scores = []

    for borrower in borrowers:
        if borrower.is_on_loan:  # Only borrowers obligated on the note
            rep_score = calculate_representative_score(
                borrower.equifax_score,
                borrower.experian_score,
                borrower.transunion_score
            )
            representative_scores.append(rep_score)

    if not representative_scores:
        raise NoBorrowerScoresError("No qualifying borrower scores available")

    # Return lowest representative score
    return min(representative_scores)
```

**Special Cases:**
- Non-borrowing spouse: Score not considered
- Non-occupant co-borrower: Score IS considered if obligated on note
- Co-signer: Score IS considered

---

### BR-CS-003: Score Model Requirements

**Rule Statement:** Credit scores must be from approved scoring models per GSE requirements.

**Approved Score Models:**
| Model | Equifax | Experian | TransUnion | Use Case |
|-------|---------|----------|------------|----------|
| FICO Score 5 | Yes | - | - | Fannie/Freddie |
| FICO Score 4 | - | - | Yes | Fannie/Freddie |
| FICO Score 2 | - | Yes | - | Fannie/Freddie |
| VantageScore 3.0 | Optional | Optional | Optional | Alternative (investor dependent) |
| FICO 10/10T | Pending | Pending | Pending | Future GSE adoption |

**Note:** As of 2024, FHFA has announced transition to FICO 10T and VantageScore 4.0, but implementation timeline extends to 2025+.

---

### BR-CS-004: No Score / Thin File Handling

**Rule Statement:** Borrowers with insufficient credit history for a score must be handled with alternative credit analysis.

**No Score Scenarios:**
| Scenario | Action Required |
|----------|-----------------|
| No credit file exists | Alternative credit documentation |
| Insufficient tradeline history | Alternative credit documentation |
| Credit freeze blocking score | Request temporary lift |
| All tradelines too new | Wait or alternative credit |

**Alternative Credit Requirements (Non-Traditional Credit):**
```
MINIMUM ALTERNATIVE CREDIT TRADELINES:
- At least 3 non-traditional credit references
- Each must have 12+ months payment history
- No more than 1 late payment in past 12 months

ACCEPTABLE NON-TRADITIONAL SOURCES:
1. Rent payment history (landlord verification or third-party service)
2. Utility payments (electric, gas, water)
3. Phone/cell phone payments
4. Insurance premiums (auto, renter's)
5. Streaming service subscriptions (12+ months)
6. Child care or tuition payments
```

---

## Credit Report Expiration Rules

### BR-EX-001: Standard Expiration Period

**Rule Statement:** Credit reports expire 120 days from the date the report was issued.

**Expiration Calculation:**
```python
def calculate_expiration_date(report_date: date) -> date:
    """
    Calculates credit report expiration date.
    Standard: 120 days from report date.
    """
    return report_date + timedelta(days=120)

def is_credit_report_valid(report: CreditReport, milestone: str) -> bool:
    """
    Checks if credit report is valid for the given milestone.
    """
    if report.status in ['EXPIRED', 'ARCHIVED']:
        return False

    # Get relevant date for milestone
    milestone_dates = {
        'UNDERWRITING': date.today(),
        'CLOSING': loan.scheduled_closing_date,
        'FUNDING': loan.scheduled_funding_date,
        'DELIVERY': loan.scheduled_delivery_date
    }

    check_date = milestone_dates.get(milestone, date.today())

    return check_date <= report.expiration_date
```

**Critical Dates:**
| Milestone | Credit Must Be Valid |
|-----------|---------------------|
| Initial Underwriting | At time of submission |
| Clear to Close | At CTC date |
| Closing/Signing | At closing date |
| Funding | At funding date |
| Delivery to Investor | At delivery date |

---

### BR-EX-002: Extended Expiration Scenarios

**Rule Statement:** Certain scenarios allow for extended credit report validity beyond 120 days.

**Extended Validity Conditions:**
| Scenario | Extension | Documentation Required |
|----------|-----------|----------------------|
| Construction loan (new construction) | Valid through construction period | Completion certificate |
| Renovation loan | +90 days for renovation completion | Inspection/completion |
| Rate lock extension | Matches lock extension (max 180 days total) | Lock extension agreement |
| Disaster declaration area | Per agency guidance | FEMA declaration |

**Implementation:**
```python
def get_effective_expiration(report: CreditReport, loan: Loan) -> date:
    """
    Returns effective expiration considering extensions.
    """
    base_expiration = report.expiration_date

    # Construction loan extension
    if loan.loan_type == 'CONSTRUCTION':
        if loan.construction_completion_date:
            return max(base_expiration, loan.construction_completion_date + timedelta(days=30))

    # Renovation loan extension
    if loan.is_renovation:
        extended = report.report_date + timedelta(days=210)  # 120 + 90
        return min(extended, loan.renovation_completion_date + timedelta(days=30))

    # Rate lock extension
    if loan.rate_lock_extension_date:
        lock_expiration = loan.rate_lock_extension_date + timedelta(days=30)
        max_allowed = report.report_date + timedelta(days=180)
        return min(lock_expiration, max_allowed)

    return base_expiration
```

---

### BR-EX-003: Approaching Expiration Alerts

**Rule Statement:** System must alert users when credit reports are approaching expiration.

**Alert Schedule:**
| Days Until Expiration | Alert Level | Notification |
|-----------------------|-------------|--------------|
| 30 days | Warning | Email to processor |
| 14 days | High | Email to processor + underwriter |
| 7 days | Critical | Email + dashboard alert + manager |
| 0 days (expired) | Blocker | Block loan progression |

---

## Tradeline Analysis Rules

### BR-TL-001: Tradeline Classification

**Rule Statement:** Each tradeline must be classified by type for accurate liability calculation.

**Classification Categories:**
```python
TRADELINE_CLASSIFICATIONS = {
    'MORTGAGE': {
        'codes': ['M', 'MR', 'CV'],
        'description': 'Real estate loans secured by property',
        'dti_treatment': 'INCLUDE_PAYMENT'
    },
    'INSTALLMENT': {
        'codes': ['I', 'AU', 'ST'],
        'description': 'Fixed payment loans with defined term',
        'dti_treatment': 'INCLUDE_IF_10_OR_MORE_PAYMENTS'
    },
    'REVOLVING': {
        'codes': ['R', 'CH', 'CC'],
        'description': 'Open-ended credit with variable payments',
        'dti_treatment': 'INCLUDE_MINIMUM_PAYMENT'
    },
    'OPEN': {
        'codes': ['O', 'OP'],
        'description': 'Charge cards paid in full monthly',
        'dti_treatment': 'EXCLUDE_IF_PAID_MONTHLY'
    },
    'HELOC': {
        'codes': ['HE', 'HL'],
        'description': 'Home equity line of credit',
        'dti_treatment': 'INCLUDE_PAYMENT'
    },
    'COLLECTION': {
        'codes': ['CO', 'CA'],
        'description': 'Collection accounts',
        'dti_treatment': 'VARIES_BY_INVESTOR'
    },
    'AUTHORIZED_USER': {
        'codes': ['AU'],
        'description': 'Authorized user on another person\'s account',
        'dti_treatment': 'EXCLUDE_IF_NOT_RESPONSIBLE'
    }
}
```

---

### BR-TL-002: Payment History Analysis

**Rule Statement:** Payment history is analyzed using the 84-month payment pattern with specific derogatory triggers.

**Payment Pattern Codes:**
| Code | Meaning | Derogatory |
|------|---------|------------|
| C | Current | No |
| 1 | 30-59 days late | Yes |
| 2 | 60-89 days late | Yes |
| 3 | 90-119 days late | Yes |
| 4 | 120-149 days late | Yes |
| 5 | 150-179 days late | Yes |
| 6 | 180+ days late | Yes |
| 7 | Bankruptcy filing | Yes |
| 8 | Repossession/foreclosure | Yes |
| 9 | Collection/charge-off | Yes |

**Derogatory Detection:**
```python
def analyze_payment_history(tradeline: Tradeline) -> PaymentAnalysis:
    """
    Analyzes tradeline payment history for derogatory events.
    """
    pattern = tradeline.payment_pattern  # 84-character string

    analysis = PaymentAnalysis()

    for i, code in enumerate(pattern):
        if code in ['1', '2', '3', '4', '5', '6']:
            analysis.late_payments.append({
                'months_ago': i + 1,
                'severity': int(code) * 30  # Days late
            })

        if code in ['7', '8', '9']:
            analysis.major_derogatory.append({
                'months_ago': i + 1,
                'type': DEROG_CODE_MAP[code]
            })

    analysis.times_30_late = pattern.count('1')
    analysis.times_60_late = pattern.count('2')
    analysis.times_90_late = pattern.count('3')
    analysis.times_120_plus_late = sum(pattern.count(c) for c in ['4', '5', '6'])

    analysis.has_derogatory = any([
        analysis.times_30_late > 0,
        analysis.times_60_late > 0,
        analysis.times_90_late > 0,
        analysis.times_120_plus_late > 0,
        len(analysis.major_derogatory) > 0
    ])

    return analysis
```

---

### BR-TL-003: Mortgage Payment History Requirements

**Rule Statement:** Mortgage tradelines have specific payment history requirements for loan approval.

**Conventional Loan Requirements (Fannie Mae):**
| Scenario | Requirement |
|----------|-------------|
| Current 12 months | 0x30 days late |
| Prior 12 months (13-24) | 1x30 allowed |
| Any 60-day late | Explanation required |
| Any 90-day late | May require decline |

**FHA Requirements:**
| Scenario | Requirement |
|----------|-------------|
| Current 12 months | 0x30 for streamline refinance |
| Current 12 months | 1x30 for standard (case-by-case) |
| Housing event (foreclosure/DIL/short sale) | 3-year waiting period |

---

### BR-TL-004: Dispute Handling

**Rule Statement:** Tradelines under active dispute must be evaluated for exclusion or inclusion.

**Dispute Rules:**
```python
def evaluate_disputed_tradeline(tradeline: Tradeline, loan: Loan) -> DisputeEvaluation:
    """
    Evaluates whether disputed tradeline impacts loan eligibility.
    """
    evaluation = DisputeEvaluation()

    # Medical collections under dispute - generally excluded
    if tradeline.account_type == 'MEDICAL_COLLECTION' and tradeline.dispute_flag:
        evaluation.exclude_from_dti = True
        evaluation.reason = "Medical collection under active dispute"
        return evaluation

    # Disputed derogatory tradelines
    if tradeline.is_derogatory and tradeline.dispute_flag:
        # Check if balance is material (>$1000 for conventional)
        if tradeline.current_balance > 1000:
            evaluation.requires_resolution = True
            evaluation.reason = "Material disputed derogatory account requires resolution"
        else:
            evaluation.exclude_from_dti = True
            evaluation.reason = "Immaterial disputed account excluded"
        return evaluation

    # Large disputed balances affect DTI
    if tradeline.dispute_flag and tradeline.current_balance > 2000:
        evaluation.include_in_dti = True
        evaluation.reason = "Material disputed balance must be included in DTI"
        return evaluation

    evaluation.standard_treatment = True
    return evaluation
```

---

## DTI Calculation from Credit Liabilities

### BR-DTI-001: Monthly Payment Determination

**Rule Statement:** Monthly payment amounts for DTI are determined based on tradeline type and reporting.

**Payment Calculation Rules:**
```python
def calculate_dti_payment(tradeline: Tradeline) -> Decimal:
    """
    Calculates the monthly payment to include in DTI.
    """
    # Mortgage: Use reported payment
    if tradeline.account_type == 'MORTGAGE':
        return tradeline.monthly_payment or 0

    # Installment: Use reported payment if 10+ remaining
    if tradeline.account_type == 'INSTALLMENT':
        if tradeline.remaining_payments is not None:
            if tradeline.remaining_payments < 10:
                return Decimal('0')  # Exclude if <10 payments
        return tradeline.monthly_payment or 0

    # Revolving: Use reported payment OR calculate minimum
    if tradeline.account_type == 'REVOLVING':
        if tradeline.monthly_payment and tradeline.monthly_payment > 0:
            return tradeline.monthly_payment

        # Calculate 5% of balance if no payment reported
        if tradeline.current_balance:
            calculated = tradeline.current_balance * Decimal('0.05')
            return max(calculated, Decimal('10'))  # Minimum $10

        return Decimal('0')

    # HELOC: Use reported payment or calculate
    if tradeline.account_type == 'HELOC':
        if tradeline.monthly_payment and tradeline.monthly_payment > 0:
            return tradeline.monthly_payment

        # Interest-only calculation if no payment
        if tradeline.current_balance and tradeline.interest_rate:
            monthly_interest = tradeline.current_balance * (tradeline.interest_rate / 12 / 100)
            return monthly_interest

        return tradeline.current_balance * Decimal('0.01')  # 1% fallback

    # Student loans (deferred): Use 1% of balance or IBR calculation
    if tradeline.account_type == 'STUDENT_LOAN':
        if tradeline.account_status == 'DEFERRED':
            return tradeline.current_balance * Decimal('0.01')  # 1% rule
        return tradeline.monthly_payment or 0

    # Default: Use reported payment
    return tradeline.monthly_payment or 0
```

---

### BR-DTI-002: Installment Loan 10-Payment Rule

**Rule Statement:** Installment debts with 10 or fewer remaining payments may be excluded from DTI.

**Conditions for Exclusion:**
1. Exactly 10 or fewer payments remaining
2. Payment is being made by borrower (not paid by others)
3. Loan is not being refinanced into subject loan
4. Payments are current

**Implementation:**
```python
def apply_10_payment_rule(tradeline: Tradeline, loan: Loan) -> bool:
    """
    Determines if installment tradeline qualifies for 10-payment exclusion.
    """
    # Must be installment type
    if tradeline.account_type not in ['INSTALLMENT', 'AUTO', 'STUDENT_LOAN']:
        return False

    # Check remaining payments
    if tradeline.remaining_payments is None:
        # Calculate from term and open date
        months_open = (date.today() - tradeline.date_opened).days // 30
        remaining = tradeline.original_term_months - months_open
        tradeline.remaining_payments = max(0, remaining)

    if tradeline.remaining_payments > 10:
        return False

    # Must be current
    if tradeline.times_30_late > 0 or tradeline.past_due_amount > 0:
        return False

    # Cannot be paid by other party
    if tradeline.payment_source == 'OTHER':
        return False

    # Cannot be consolidated into subject loan
    if loan.consolidating_debt_ids and tradeline.id in loan.consolidating_debt_ids:
        return False

    return True
```

---

### BR-DTI-003: Revolving Payment Calculation

**Rule Statement:** Revolving account payments are calculated using reported payment or 5% of balance.

**Calculation Hierarchy:**
1. **Use reported payment** if greater than $0
2. **Calculate 5% of balance** if no payment reported
3. **Use $10 minimum** if calculation yields less than $10
4. **Use $0** if account has $0 balance

**Special Cases:**
| Scenario | DTI Treatment |
|----------|---------------|
| Balance but no payment reported | 5% of balance |
| No balance, no payment | Exclude ($0) |
| Authorized user | Exclude unless borrower makes payments |
| Business credit card | Exclude if business pays (documentation required) |
| Charge card (paid monthly) | May exclude with 12-month history |

---

### BR-DTI-004: Student Loan Payment Rules

**Rule Statement:** Student loan payments are calculated using specific rules based on repayment status.

**Payment Determination:**
```python
def calculate_student_loan_payment(tradeline: Tradeline) -> Decimal:
    """
    Calculates student loan payment for DTI per GSE guidelines.
    """
    # IBR/PAYE payment - use if fully amortizing
    if tradeline.payment_type in ['IBR', 'PAYE', 'REPAYE', 'ICR']:
        if tradeline.monthly_payment > 0:
            # Verify it's a qualifying payment
            if is_qualifying_ibr_payment(tradeline):
                return tradeline.monthly_payment

    # Deferred status - use 1% of outstanding balance
    if tradeline.account_status in ['DEFERRED', 'FORBEARANCE']:
        return tradeline.current_balance * Decimal('0.01')

    # Standard/graduated repayment - use reported payment
    if tradeline.monthly_payment > 0:
        return tradeline.monthly_payment

    # Fallback: 1% of balance
    return tradeline.current_balance * Decimal('0.01')

def is_qualifying_ibr_payment(tradeline: Tradeline) -> bool:
    """
    Verifies IBR payment qualifies for DTI use.
    Per Fannie Mae guidelines, IBR payment can be used if:
    - Payment is $0 and documented via student loan servicer
    - Or payment is greater than $0 and documented
    """
    return (
        tradeline.ibr_documentation_present and
        (tradeline.monthly_payment >= 0)
    )
```

---

### BR-DTI-005: Collection and Charge-Off Treatment

**Rule Statement:** Collection accounts and charge-offs are treated based on investor requirements.

**Conventional (Fannie Mae/Freddie Mac):**
| Type | DTI Treatment | Notes |
|------|---------------|-------|
| Medical collections | Exclude | Per 2023 credit reporting changes |
| Non-medical collections <$2000 aggregate | Exclude | If non-mortgage related |
| Non-medical collections >$2000 aggregate | Case-by-case | May require payoff or payment plan |
| Charge-offs | Generally exclude | Unless being paid |

**FHA:**
| Type | DTI Treatment | Notes |
|------|---------------|-------|
| Collections >$2000 cumulative | 5% of balance OR payment plan | Required treatment |
| Collections <$2000 cumulative | Exclude | No payment required |
| Charge-offs | May require payoff | Case-by-case |

---

### BR-DTI-006: Liability Exclusion Documentation

**Rule Statement:** Liabilities may be excluded from DTI with proper documentation.

**Valid Exclusion Scenarios:**
```python
VALID_EXCLUSION_SCENARIOS = {
    'PAID_BY_BUSINESS': {
        'documentation': [
            '12 months cancelled business checks',
            'Business bank statements showing payments',
            'Signed letter from CPA'
        ],
        'business_ownership_requirement': 25  # Minimum % ownership
    },
    'PAID_BY_THIRD_PARTY': {
        'documentation': [
            '12 months proof of payment by other party',
            'Court order (child support/alimony)',
            'Employer payment verification'
        ]
    },
    'WILL_BE_PAID_AT_CLOSING': {
        'documentation': [
            'Payoff statement',
            'Closing instructions to pay off',
            'Lender letter'
        ]
    },
    'SUBJECT_PROPERTY_DEBT': {
        'documentation': [
            'Verification it will be paid at closing',
            'Or included in new loan amount'
        ]
    }
}
```

---

## Verification Requirements by Product

### BR-VR-001: Conventional Loan Verification Matrix

**Rule Statement:** Verification requirements vary based on DU/LPA findings and loan risk factors.

**Standard Verification Requirements:**
| Verification | Required When | Waiver Eligible |
|--------------|---------------|-----------------|
| VOE | Always for employed borrowers | DU waiver possible |
| VOI | Always | Day 1 Certainty may waive |
| VOA | Always | DU waiver possible |
| Tax Transcripts | Self-employed, commission >25%, complex income | Rarely waived |
| Credit Report | Always | Never waived |

**DU Documentation Waivers:**
```python
def check_du_waiver_eligibility(loan: Loan, du_result: DUResult) -> Dict[str, bool]:
    """
    Checks which documentation waivers are available from DU.
    """
    waivers = {
        'income_waiver': False,
        'asset_waiver': False,
        'employment_waiver': False
    }

    # Check DU recommendation
    if du_result.recommendation not in ['APPROVE_ELIGIBLE']:
        return waivers  # No waivers for non-approve

    # Check for Day 1 Certainty
    if du_result.day_one_certainty:
        waivers['income_waiver'] = 'INCOME' in du_result.waiver_types
        waivers['asset_waiver'] = 'ASSET' in du_result.waiver_types
        waivers['employment_waiver'] = 'EMPLOYMENT' in du_result.waiver_types

    # Appraisal waiver check
    waivers['appraisal_waiver'] = du_result.appraisal_waiver_offered

    return waivers
```

---

### BR-VR-002: FHA Loan Verification Requirements

**Rule Statement:** FHA loans have specific verification requirements per HUD guidelines.

**FHA Requirements:**
| Verification | Requirement |
|--------------|-------------|
| VOE | Required - no automated waiver |
| VOI | Required - paystubs + W2s + tax returns (if applicable) |
| VOA | Required for funds to close |
| Tax Transcripts | Required for self-employed |
| Credit Report | Tri-merge required |

**Self-Employed FHA Requirements:**
- 2 years tax returns (personal and business)
- Tax transcripts for all years
- Year-to-date P&L if more than 3 months into fiscal year
- Business verification (license, CPA letter, etc.)

---

### BR-VR-003: VA Loan Verification Requirements

**Rule Statement:** VA loans follow VA Lender's Handbook requirements.

**VA Verification Requirements:**
| Verification | Requirement |
|--------------|-------------|
| VOE | Required with verbal VOE within 10 days of closing |
| VOI | Full paystub and W2 documentation |
| VOA | Required for all funds |
| Tax Transcripts | Required for self-employed and variable income |
| DD-214 | Required for veteran status |
| COE | Certificate of Eligibility required |

---

### BR-VR-004: Verification Refresh Requirements

**Rule Statement:** Verifications must be refreshed when they age beyond specific thresholds.

**Refresh Thresholds:**
| Verification Type | Age Limit | Refresh Method |
|-------------------|-----------|----------------|
| VOE | 120 days | Reverification or new VOE |
| VOI (paystub) | 30 days from closing | Updated paystub |
| VOA (bank statements) | 45 days from closing | Updated statements |
| VOA (automated) | 60 days | Refresh connection |
| Tax Transcripts | 120 days | New 4506-C order |
| Credit Report | 120 days | New credit pull |

---

## AUS Submission Rules

### BR-AUS-001: Pre-Submission Validation

**Rule Statement:** Loans must pass validation checks before AUS submission.

**Required Data Elements:**
```python
def validate_aus_submission(loan: Loan) -> ValidationResult:
    """
    Validates loan data is complete for AUS submission.
    """
    errors = []
    warnings = []

    # Borrower requirements
    for borrower in loan.borrowers:
        if not borrower.ssn:
            errors.append(f"Borrower {borrower.id}: SSN required")
        if not borrower.date_of_birth:
            errors.append(f"Borrower {borrower.id}: DOB required")
        if borrower.age < 18:
            errors.append(f"Borrower {borrower.id}: Must be 18 or older")

    # Property requirements
    if not loan.property.address:
        errors.append("Property address required")
    if not loan.property.estimated_value:
        errors.append("Property value required")
    if not loan.property.occupancy_type:
        errors.append("Occupancy type required")

    # Loan requirements
    if not loan.loan_amount:
        errors.append("Loan amount required")
    if not loan.loan_purpose:
        errors.append("Loan purpose required")
    if not loan.interest_rate:
        warnings.append("Interest rate not specified - will use 0%")

    # Credit report requirements
    if not loan.credit_report or loan.credit_report.status != 'PARSED':
        errors.append("Valid credit report required")

    # Income requirements
    if loan.total_qualifying_income <= 0:
        errors.append("Qualifying income required")

    return ValidationResult(
        valid=len(errors) == 0,
        errors=errors,
        warnings=warnings
    )
```

---

### BR-AUS-002: AUS System Selection

**Rule Statement:** AUS system selection depends on target investor and loan characteristics.

**Selection Matrix:**
| Investor Target | Primary AUS | Alternative |
|-----------------|-------------|-------------|
| Fannie Mae | Desktop Underwriter (DU) | - |
| Freddie Mac | Loan Product Advisor (LPA) | - |
| Either/Best Execution | Run both, compare results | - |
| FHA | DU or manual | - |
| VA | DU or manual | LPA for some scenarios |
| Non-QM | Manual only | - |

**Implementation:**
```python
def select_aus_system(loan: Loan, investor_target: str) -> List[str]:
    """
    Determines which AUS system(s) to use.
    """
    if investor_target == 'FANNIE_MAE':
        return ['DU']

    if investor_target == 'FREDDIE_MAC':
        return ['LPA']

    if investor_target == 'BEST_EXECUTION':
        return ['DU', 'LPA']  # Run both

    if investor_target == 'FHA':
        if loan.fha_case_number:
            return ['DU']  # DU for FHA
        return ['MANUAL']

    if investor_target == 'VA':
        return ['DU']  # DU supports VA

    if loan.is_non_qm:
        return ['MANUAL']  # Non-QM is manual underwrite

    return ['DU']  # Default to DU
```

---

### BR-AUS-003: Resubmission Rules

**Rule Statement:** AUS resubmission is required when material changes occur.

**Resubmission Triggers:**
| Change Type | Resubmission Required |
|-------------|----------------------|
| Loan amount change >$5,000 | Yes |
| Interest rate change >0.25% | Yes |
| Property value change | Yes |
| Borrower added/removed | Yes |
| Income change >10% | Yes |
| New credit information | Yes |
| Loan purpose change | Yes |
| Property type change | Yes |
| Occupancy type change | Yes |

**Resubmission Logic:**
```python
def requires_aus_resubmission(
    original_submission: AUSSubmission,
    current_loan: Loan
) -> Tuple[bool, List[str]]:
    """
    Determines if AUS resubmission is required.
    """
    changes = []

    original_loan = original_submission.loan_snapshot

    # Loan amount
    amount_diff = abs(current_loan.loan_amount - original_loan.loan_amount)
    if amount_diff > 5000:
        changes.append(f"Loan amount changed by ${amount_diff}")

    # Interest rate
    rate_diff = abs(current_loan.interest_rate - original_loan.interest_rate)
    if rate_diff > 0.25:
        changes.append(f"Interest rate changed by {rate_diff}%")

    # Property value
    if current_loan.property_value != original_loan.property_value:
        changes.append("Property value changed")

    # Borrowers
    if set(current_loan.borrower_ids) != set(original_loan.borrower_ids):
        changes.append("Borrower(s) added or removed")

    # Income
    income_change_pct = abs(
        (current_loan.total_income - original_loan.total_income) /
        original_loan.total_income * 100
    )
    if income_change_pct > 10:
        changes.append(f"Income changed by {income_change_pct:.1f}%")

    # Credit
    if current_loan.credit_report_id != original_loan.credit_report_id:
        changes.append("New credit report obtained")

    return (len(changes) > 0, changes)
```

---

## AUS Finding Interpretation

### BR-AUF-001: DU Recommendation Interpretation

**Rule Statement:** DU recommendations determine loan eligibility and required documentation.

**DU Recommendations:**
| Recommendation | Meaning | Action |
|----------------|---------|--------|
| Approve/Eligible | Approved for Fannie Mae delivery | Proceed with conditions |
| Approve/Ineligible | Approved but not eligible for Fannie | Find alternative investor |
| Refer/Eligible | Needs manual review but eligible | Manual underwrite |
| Refer/Ineligible | Needs review and not eligible | Manual UW + alt investor |
| Refer with Caution | Significant risk factors | Careful manual review |
| Out of Scope | Cannot be evaluated | Manual underwrite |

---

### BR-AUF-002: LPA Recommendation Interpretation

**Rule Statement:** LPA recommendations determine Freddie Mac eligibility.

**LPA Recommendations:**
| Recommendation | Meaning | Action |
|----------------|---------|--------|
| Accept | Approved for Freddie Mac | Proceed with conditions |
| Caution | Additional review required | Address caution items |
| Ineligible | Not eligible for Freddie | Find alternative investor |
| Unable to Determine | Insufficient data | Provide additional data |

---

### BR-AUF-003: Condition Clearing Requirements

**Rule Statement:** AUS conditions must be cleared with appropriate documentation.

**Condition Categories:**
```python
CONDITION_CATEGORIES = {
    'PRIOR_TO_DOCUMENTS': {
        'timing': 'Before initial disclosure package',
        'examples': [
            'Verify employment',
            'Provide paystubs',
            'Explain credit inquiry'
        ]
    },
    'PRIOR_TO_FUNDING': {
        'timing': 'Before loan funds',
        'examples': [
            'Final verification of employment',
            'Flood certification',
            'Title clearance'
        ]
    },
    'PRIOR_TO_PURCHASE': {
        'timing': 'Before investor purchase',
        'examples': [
            'Delivery data corrections',
            'Trailing documents'
        ]
    }
}
```

---

## Fraud Detection Rules

### BR-FR-001: SSN Validation

**Rule Statement:** SSN must be validated for format and known fraud indicators.

**SSN Validation Rules:**
```python
def validate_ssn(ssn: str) -> ValidationResult:
    """
    Validates SSN format and checks for fraud indicators.
    """
    # Remove formatting
    ssn_clean = ssn.replace('-', '').replace(' ', '')

    errors = []
    warnings = []

    # Format check
    if len(ssn_clean) != 9:
        errors.append("SSN must be 9 digits")
        return ValidationResult(valid=False, errors=errors)

    if not ssn_clean.isdigit():
        errors.append("SSN must contain only digits")
        return ValidationResult(valid=False, errors=errors)

    area = ssn_clean[0:3]
    group = ssn_clean[3:5]
    serial = ssn_clean[5:9]

    # Invalid area numbers
    if area == '000':
        errors.append("Invalid SSN: Area number cannot be 000")
    if area == '666':
        errors.append("Invalid SSN: Area number cannot be 666")
    if area[0] == '9':
        errors.append("Invalid SSN: Area number cannot start with 9")

    # Invalid group number
    if group == '00':
        errors.append("Invalid SSN: Group number cannot be 00")

    # Invalid serial number
    if serial == '0000':
        errors.append("Invalid SSN: Serial number cannot be 0000")

    # Known invalid/advertising SSNs
    INVALID_SSNS = [
        '078051120',  # Woolworth wallet
        '219099999',  # Advertising SSN
        '457555462',  # Lifelock CEO
    ]
    if ssn_clean in INVALID_SSNS:
        errors.append("SSN is a known invalid number")

    # Death Master File check (would be API call)
    # if is_in_death_master_file(ssn_clean):
    #     errors.append("SSN associated with deceased individual")

    # Random SSN check (assigned after 2011)
    # Post-randomization SSNs don't follow old area rules

    return ValidationResult(
        valid=len(errors) == 0,
        errors=errors,
        warnings=warnings
    )
```

---

### BR-FR-002: Identity Discrepancy Detection

**Rule Statement:** System must flag identity discrepancies between application and credit report.

**Discrepancy Checks:**
| Field | Tolerance | Alert Level |
|-------|-----------|-------------|
| SSN | Exact match required | CRITICAL |
| Name | Minor variations allowed | MEDIUM |
| DOB | Exact match required | HIGH |
| Address | Not required to match | INFO |

**Implementation:**
```python
def detect_identity_discrepancies(
    application: LoanApplication,
    credit_report: CreditReport
) -> List[FraudAlert]:
    """
    Detects identity discrepancies between application and credit.
    """
    alerts = []

    # SSN mismatch
    if application.borrower_ssn != credit_report.borrower_ssn:
        alerts.append(FraudAlert(
            type='SSN_MISMATCH',
            severity='CRITICAL',
            description='SSN on application does not match credit report'
        ))

    # Name comparison
    name_similarity = compare_names(
        application.borrower_name,
        credit_report.borrower_name
    )
    if name_similarity < 0.8:
        alerts.append(FraudAlert(
            type='NAME_DISCREPANCY',
            severity='MEDIUM',
            description=f'Name similarity score: {name_similarity:.2f}'
        ))

    # DOB comparison
    if application.borrower_dob != credit_report.borrower_dob:
        alerts.append(FraudAlert(
            type='DOB_MISMATCH',
            severity='HIGH',
            description='Date of birth does not match credit report'
        ))

    # Address verification
    if not address_exists_in_credit_history(
        application.current_address,
        credit_report.addresses
    ):
        alerts.append(FraudAlert(
            type='ADDRESS_NOT_IN_HISTORY',
            severity='INFO',
            description='Current address not found in credit history'
        ))

    return alerts
```

---

### BR-FR-003: Credit Report Fraud Indicators

**Rule Statement:** Credit reports are scanned for fraud indicators.

**Fraud Indicators:**
| Indicator | Description | Severity |
|-----------|-------------|----------|
| Fraud Alert | Consumer-placed fraud alert | HIGH |
| Security Freeze | Credit frozen | BLOCKER |
| Active Military | Active duty indicator | INFO |
| Deceased Indicator | SSN associated with deceased | CRITICAL |
| Synthetic ID Indicators | New file with mature tradelines | HIGH |
| Authorized User Abuse | Multiple AU accounts opened simultaneously | MEDIUM |
| Address Anomalies | Commercial address, mail drop, vacant | MEDIUM |

---

### BR-FR-004: Income/Asset Red Flags

**Rule Statement:** Income and asset verifications are analyzed for fraud indicators.

**Red Flags:**
```python
INCOME_FRAUD_INDICATORS = [
    {
        'indicator': 'INFLATED_INCOME',
        'trigger': 'Stated income >150% of VOE/VOI verified',
        'severity': 'HIGH'
    },
    {
        'indicator': 'EMPLOYER_NOT_FOUND',
        'trigger': 'Employer cannot be verified via independent sources',
        'severity': 'HIGH'
    },
    {
        'indicator': 'RECENT_EMPLOYER_CHANGE',
        'trigger': 'Employment started within 30 days of application',
        'severity': 'MEDIUM'
    },
    {
        'indicator': 'PAYSTUB_MANIPULATION',
        'trigger': 'Document metadata indicates alteration',
        'severity': 'CRITICAL'
    }
]

ASSET_FRAUD_INDICATORS = [
    {
        'indicator': 'UNDISCLOSED_LARGE_DEPOSITS',
        'trigger': 'Deposits >50% of monthly income unexplained',
        'severity': 'HIGH'
    },
    {
        'indicator': 'ASSET_STUFFING',
        'trigger': 'Large deposits right before statement period',
        'severity': 'HIGH'
    },
    {
        'indicator': 'CIRCULAR_TRANSFERS',
        'trigger': 'Funds transferred between accounts to inflate',
        'severity': 'HIGH'
    },
    {
        'indicator': 'NSF_PATTERN',
        'trigger': '>2 NSF/overdrafts in 60 days',
        'severity': 'MEDIUM'
    }
]
```

---

## Reissue and Refresh Rules

### BR-RR-001: Credit Report Refresh Requirements

**Rule Statement:** Credit reports must be refreshed when specific conditions are met.

**Refresh Triggers:**
| Trigger | Action Required |
|---------|-----------------|
| Report expires before closing | Pull new credit report |
| Significant time elapsed (>90 days) | Consider refresh |
| Major purchase indicated | Refresh required |
| New inquiry appears | Evaluate impact |
| Borrower reports change | Refresh and analyze |

---

### BR-RR-002: Verification Refresh Timeline

**Rule Statement:** Verifications have specific shelf life and refresh requirements.

**Refresh Timeline:**
```python
VERIFICATION_REFRESH_RULES = {
    'credit_report': {
        'max_age_days': 120,
        'refresh_method': 'NEW_PULL',
        'refresh_cost': 35.00
    },
    'voe': {
        'max_age_days': 120,
        'refresh_method': 'VERBAL_REVOE',
        'refresh_within_days_of_closing': 10
    },
    'voi_paystub': {
        'max_age_days': 30,
        'refresh_method': 'NEW_PAYSTUB',
        'refresh_within_days_of_closing': 30
    },
    'voa_bank_statement': {
        'max_age_days': 60,
        'refresh_method': 'NEW_STATEMENT',
        'refresh_within_days_of_closing': 45
    },
    'voa_automated': {
        'max_age_days': 60,
        'refresh_method': 'RECONNECT',
        'refresh_within_days_of_closing': 60
    },
    'tax_transcripts': {
        'max_age_days': 120,
        'refresh_method': 'NEW_4506C',
        'refresh_cost': 25.00
    },
    'appraisal': {
        'max_age_days': 120,
        'refresh_method': 'RECERTIFICATION_OR_NEW'
    }
}
```

---

## Rule Exception Process

### BR-EX-001: Exception Request Requirements

**Rule Statement:** Exceptions to standard rules require documented approval.

**Exception Levels:**
| Exception Type | Approval Authority | Documentation |
|----------------|-------------------|---------------|
| Credit score below minimum | Senior Underwriter + Manager | Risk assessment |
| DTI above limit | Credit Committee | Compensating factors |
| LTV above limit | Investor approval | Waiver request |
| Verification waiver | Underwriting Manager | Business justification |
| Fraud alert override | Compliance + Management | Investigation report |

**Exception Documentation:**
```python
class RuleException:
    """
    Documents a business rule exception.
    """
    rule_id: str                    # Rule being excepted
    loan_id: str                    # Associated loan
    exception_reason: str           # Business justification
    compensating_factors: List[str] # Mitigating factors
    risk_assessment: str            # Risk analysis
    approver_id: str                # Who approved
    approval_date: datetime         # When approved
    approval_level: str             # Authority level
    expiration_date: Optional[date] # If time-limited
    conditions: List[str]           # Additional conditions applied
```

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | Senior Architect | Initial specification |
