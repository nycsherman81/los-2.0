# Module 02: Loan Application & Point of Sale (POS) - Business Rules

## Overview

This document defines all business rules, validation logic, calculation methods, and requirements for the Loan Application module. Rules are organized by category and include specific requirements for both conventional and Non-QM loan products.

---

## 1. Field Validation Rules

### 1.1 Personal Information Validation

#### Social Security Number (SSN)
```yaml
field: ssn
rules:
  - format: "XXX-XX-XXXX"
  - regex: "^(?!000|666|9\\d{2})\\d{3}-(?!00)\\d{2}-(?!0000)\\d{4}$"
  - validation:
      - First three digits cannot be 000, 666, or 900-999
      - Middle two digits cannot be 00
      - Last four digits cannot be 0000
  - unique: true (per application, across borrowers)
  - required_for: ["us_citizen", "permanent_resident"]
  - masked_display: "***-**-{last4}"
  - error_messages:
      invalid_format: "SSN must be in format XXX-XX-XXXX"
      invalid_area: "Invalid SSN area number"
      duplicate: "This SSN is already associated with a borrower on this application"
```

#### Individual Taxpayer Identification Number (ITIN)
```yaml
field: itin
rules:
  - format: "9XX-XX-XXXX"
  - regex: "^9\\d{2}-[7-8]\\d-\\d{4}$"
  - validation:
      - Must start with 9
      - Fourth and fifth digits must be 70-88, 90-92, or 94-99
  - required_for: ["non_qm_itin_program"]
  - error_messages:
      invalid_format: "ITIN must be in format 9XX-XX-XXXX"
      invalid_range: "Invalid ITIN number range"
```

#### Date of Birth
```yaml
field: date_of_birth
rules:
  - format: "YYYY-MM-DD"
  - validation:
      - minimum_age: 18 years
      - maximum_age: 100 years
      - must_be_past_date: true
  - calculated_fields:
      - age: "YEARS(current_date - date_of_birth)"
  - error_messages:
      under_age: "Borrower must be at least 18 years old"
      invalid_date: "Please enter a valid date of birth"
      future_date: "Date of birth cannot be in the future"
```

#### Name Fields
```yaml
fields:
  first_name:
    - required: true
    - min_length: 1
    - max_length: 50
    - pattern: "^[a-zA-Z][a-zA-Z\\s'-]*$"
    - validation: "No numbers or special characters except hyphen and apostrophe"

  middle_name:
    - required: false
    - max_length: 50
    - pattern: "^[a-zA-Z][a-zA-Z\\s'-]*$"

  last_name:
    - required: true
    - min_length: 1
    - max_length: 50
    - pattern: "^[a-zA-Z][a-zA-Z\\s'-]*$"

  suffix:
    - required: false
    - allowed_values: ["Jr", "Sr", "II", "III", "IV", "V"]
```

### 1.2 Contact Information Validation

#### Email Address
```yaml
field: email
rules:
  - required: true
  - format: "RFC 5322 compliant"
  - regex: "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\\.[a-zA-Z]{2,}$"
  - max_length: 255
  - validation:
      - unique_per_borrower: true
      - deliverable: "Verify via email verification service"
  - normalization:
      - lowercase: true
      - trim: true
  - error_messages:
      invalid_format: "Please enter a valid email address"
      duplicate: "This email is already in use"
```

#### Phone Numbers
```yaml
phone_validation:
  formats_accepted:
    - "(XXX) XXX-XXXX"
    - "XXX-XXX-XXXX"
    - "XXXXXXXXXX"
  storage_format: "XXXXXXXXXX"
  display_format: "(XXX) XXX-XXXX"

  home_phone:
    - required: false
    - validation: "10-digit US phone number"
    - cannot_start_with: ["0", "1"]

  cell_phone:
    - required: conditional (if preferred_contact_method = cell_phone)
    - validation: "10-digit US phone number"

  work_phone:
    - required: false
    - extension:
        - max_length: 10
        - numeric_only: true
```

### 1.3 Address Validation

#### Street Address
```yaml
address_validation:
  street_address:
    - required: true
    - min_length: 5
    - max_length: 255
    - validation:
        - cannot_be_po_box: true (for property address)
        - standardization: "USPS Address Standardization"

  city:
    - required: true
    - max_length: 100
    - validation: "Must match USPS city database"

  state:
    - required: true
    - format: "2-character state code"
    - allowed_values: [list of 50 US states + DC + territories]

  zip_code:
    - required: true
    - format: "XXXXX or XXXXX-XXXX"
    - regex: "^\\d{5}(-\\d{4})?$"
    - validation: "Must match city/state combination"

  county:
    - required: false (auto-populated from address verification)
    - validation: "FIPS county code lookup"
```

#### Address History Requirements
```yaml
address_history:
  minimum_years: 2
  calculation: |
    Sum of (residence_end_date - residence_start_date) for all addresses
    must be >= 24 months
  validation:
    - no_gaps: "Gaps larger than 30 days require explanation"
    - chronological_order: true
    - current_required: true
  error_messages:
    insufficient_history: "Please provide 2 years of residence history"
    gap_detected: "There is a gap in your residence history. Please add missing addresses."
```

### 1.4 Financial Field Validation

#### Currency/Monetary Fields
```yaml
currency_validation:
  format:
    - decimal_places: 2
    - max_value: 999999999.99
    - min_value: 0.00 (unless negative allowed)
  display:
    - symbol: "$"
    - thousands_separator: ","
    - decimal_separator: "."
  fields:
    loan_amount:
      - min: 1000.00
      - max: 50000000.00
    income_amount:
      - min: 0.00
      - max: 99999999.99
    asset_value:
      - min: 0.00
      - max: 999999999.99
```

#### Percentage Fields
```yaml
percentage_validation:
  format:
    - decimal_places: 3 (for rates)
    - decimal_places: 2 (for DTI, LTV)
  ranges:
    interest_rate:
      - min: 0.000
      - max: 25.000
    ltv:
      - min: 0.00
      - max: 100.00
    dti:
      - min: 0.00
      - max: 100.00
    ownership_percentage:
      - min: 0.01
      - max: 100.00
```

---

## 2. Section Completion Requirements

### 2.1 Section 1: Borrower Information

```yaml
section_borrower_info:
  required_fields:
    - first_name
    - last_name
    - email
    - ssn (or itin for Non-QM)
    - date_of_birth
    - citizenship_status
    - marital_status

  conditional_requirements:
    if_citizenship_not_us:
      - country_of_citizenship
      - visa_type (if non_permanent_resident)
      - visa_expiration_date (if non_permanent_resident)

    if_military:
      - military_branch
      - military_status
      - service_expiration_date (if active)

  completion_rules:
    - all_required_fields_valid: true
    - at_least_one_phone: true
    - email_verified: recommended

  validation_order:
    1: personal_info
    2: contact_info
    3: identification
    4: citizenship_military
```

### 2.2 Section 1b: Current Address

```yaml
section_current_address:
  required_fields:
    - street_address
    - city
    - state
    - zip_code
    - housing_type
    - residence_start_date

  conditional_requirements:
    if_renting:
      - monthly_rent
      - landlord_name (recommended)
      - landlord_phone (recommended)

    if_less_than_2_years:
      - previous_address_required: true

  completion_rules:
    - valid_address: true
    - address_verified: recommended
    - 24_month_history: true
```

### 2.3 Section 1c/1d: Employment

```yaml
section_employment:
  minimum_employment_history: 24 months

  required_fields_employed:
    - employer_name
    - employer_address (city, state minimum)
    - position_title
    - employment_start_date
    - employment_type

  required_fields_self_employed:
    - business_name
    - business_type
    - business_start_date
    - ownership_percentage

  conditional_requirements:
    if_employment_less_than_2_years:
      - previous_employment_required: true

    if_self_employed:
      - years_in_business: >= 2 (conventional)
      - years_in_business: >= 1 (some Non-QM)

  completion_rules:
    - 24_month_history: true
    - no_unexplained_gaps: true
    - current_employment_required: true (unless retired)
```

### 2.4 Section 1c: Income

```yaml
section_income:
  required_for_each_source:
    - income_type
    - monthly_amount
    - income_start_date

  conditional_requirements:
    base_salary:
      - pay_frequency
      - annual_amount_or_hourly_rate

    bonus_commission:
      - 24_month_history_required: true
      - calculation: "24-month average"

    self_employment:
      - 24_month_history_required: true (conventional)
      - tax_returns_required: 2 years (conventional)
      - bank_statements_required: 12-24 months (Non-QM)

    rental_income:
      - lease_agreement: required
      - property_address: required
      - schedule_e_or_lease: required

    alimony_child_support:
      - documentation_required: true
      - remaining_duration: >= 36 months

  completion_rules:
    - at_least_one_income_source: true
    - all_income_documented: true
```

### 2.5 Section 2a: Assets

```yaml
section_assets:
  required_fields:
    - asset_type
    - institution_name (for accounts)
    - current_value

  conditional_requirements:
    for_down_payment_source:
      - source_documented: true
      - seasoning_requirement: 60 days (conventional)

    for_gift_funds:
      - gift_letter: required
      - donor_relationship: required
      - donor_ability_to_gift: documented

    for_retirement_accounts:
      - vested_amount: required
      - penalty_disclosure: required

  completion_rules:
    - sufficient_for_closing: true
    - down_payment_sourced: true
    - reserves_if_required: true
```

### 2.6 Section 2b: Liabilities

```yaml
section_liabilities:
  required_fields:
    - liability_type
    - creditor_name
    - unpaid_balance
    - monthly_payment

  auto_population:
    - from_credit_report: true
    - borrower_confirmation: required

  conditional_requirements:
    if_paying_off_at_closing:
      - payoff_statement: required
      - payoff_in_cd: true

    if_omitting_from_dti:
      - documentation_required: true
      - valid_reason: required

  completion_rules:
    - all_credit_report_items_addressed: true
    - disputed_items_explained: true
```

### 2.7 Section 2c: Real Estate Owned

```yaml
section_reo:
  required_if_owns_property: true

  required_fields:
    - property_address
    - property_type
    - property_use
    - current_market_value
    - disposition_intent

  conditional_requirements:
    if_has_mortgage:
      - mortgage_balance
      - monthly_payment
      - lender_name

    if_rental_property:
      - gross_monthly_rent
      - vacancy_factor
      - net_rental_calculation

    if_selling:
      - expected_net_proceeds
      - sale_contract (if pending)

  completion_rules:
    - all_properties_listed: true
    - mortgage_payments_in_liabilities: true
    - rental_income_in_income: true (if applicable)
```

### 2.8 Section 5: Declarations

```yaml
section_declarations:
  all_questions_required: true

  questions:
    property_and_loan:
      - will_occupy_as_primary
      - have_ownership_in_property
      - title_held_with_others
      - family_relationship_with_seller
      - borrowing_money_for_closing
      - applying_for_other_credit
      - subject_to_lien

    finances:
      - co_signer_on_other_debt
      - outstanding_judgments
      - currently_delinquent
      - party_to_lawsuit
      - conveyed_title_in_lieu
      - preforeclosure_short_sale
      - foreclosure_property
      - declared_bankruptcy

  conditional_explanations:
    if_yes_to_any:
      - explanation_required: true
      - documentation_may_be_required: true

  completion_rules:
    - all_questions_answered: true
    - explanations_provided_where_required: true
```

### 2.9 Section 9: Demographics

```yaml
section_demographics:
  required: false (voluntary)
  hmda_required: true (for lender reporting)

  fields:
    ethnicity:
      - allow_multiple: true
      - allow_not_provided: true

    race:
      - allow_multiple: true
      - allow_not_provided: true

    sex:
      - single_selection: true
      - allow_not_provided: true

  completion_rules:
    - presented_to_borrower: true
    - collection_method_recorded: true
```

---

## 3. Required vs Optional Fields by Loan Type

### 3.1 Conventional (Fannie Mae/Freddie Mac)

```yaml
conventional_requirements:
  always_required:
    # Borrower
    - ssn
    - date_of_birth
    - citizenship_status
    - marital_status

    # Employment
    - 24_month_employment_history
    - employer_verification

    # Income
    - documented_income
    - 24_month_income_history (variable income)

    # Assets
    - down_payment_source
    - closing_cost_funds
    - reserves (if required by AUS)

    # Property
    - property_address
    - property_type
    - occupancy_type
    - purchase_price_or_value

  conditional:
    if_self_employed:
      - 2_year_tax_returns
      - year_to_date_profit_loss
      - business_license

    if_rental_income:
      - schedule_e
      - lease_agreements
      - 2_year_history

    if_gift_funds:
      - gift_letter
      - donor_bank_statements
      - transfer_documentation

    if_ltv_greater_than_80:
      - private_mortgage_insurance

  credit_requirements:
    minimum_credit_score: 620
    maximum_dti: 50% (with AUS approval)
    maximum_ltv: 97% (with PMI, primary residence)
```

### 3.2 Non-QM: Bank Statement Program

```yaml
bank_statement_requirements:
  target_borrower: "Self-employed"

  required:
    - 12_or_24_month_bank_statements
    - business_license_or_cpa_letter
    - ownership_documentation

  income_calculation:
    method: "Average monthly deposits"
    expense_factors:
      default: 50%
      with_cpa_letter: "As stated by CPA"
      by_industry:
        professional_services: 40%
        retail: 60%
        restaurant: 65%
        construction: 55%

  not_required:
    - tax_returns
    - w2_or_1099
    - traditional_income_documentation

  credit_requirements:
    minimum_credit_score: 620
    maximum_dti: 50%
    maximum_ltv: 90%

  reserves:
    minimum_months: 6
    for_investment: 12 months
```

### 3.3 Non-QM: DSCR (Debt Service Coverage Ratio)

```yaml
dscr_requirements:
  target_property: "Investment property"

  required:
    - property_address
    - market_rent_analysis
    - appraisal_with_rental_analysis

  dscr_calculation:
    formula: "Gross Rental Income / PITIA"
    minimum_ratio: 1.00 (break-even)
    preferred_ratio: 1.25

    components:
      gross_rental_income:
        source: "Appraisal rent schedule or existing leases"

      pitia:
        - principal
        - interest
        - taxes
        - insurance
        - association_dues

  not_required:
    - personal_income_documentation
    - employment_verification
    - tax_returns

  required_instead:
    - entity_documentation (if LLC)
    - property_insurance
    - rent_roll (if existing tenants)

  credit_requirements:
    minimum_credit_score: 660
    maximum_ltv: 80%

  reserves:
    minimum_months: 6
```

### 3.4 Non-QM: Asset Depletion

```yaml
asset_depletion_requirements:
  target_borrower: "High net worth, retired, or passive income"

  required:
    - verified_liquid_assets
    - asset_statements_60_days

  income_calculation:
    formula: "(Eligible Assets - Down Payment - Closing Costs) / Term Months"

    eligible_assets:
      100_percent:
        - checking
        - savings
        - money_market
        - cds

      70_percent:
        - stocks
        - bonds
        - mutual_funds

      60_percent:
        - retirement_401k
        - ira
        - pension

      excluded:
        - real_estate_equity
        - business_assets
        - restricted_stock

    term_months:
      standard: 360
      shorter_for_older: "Based on age and program"

  not_required:
    - employment
    - traditional_income

  credit_requirements:
    minimum_credit_score: 680
    maximum_ltv: 80%

  minimum_assets:
    threshold: "$500,000 after down payment and closing"
```

### 3.5 Non-QM: Foreign National

```yaml
foreign_national_requirements:
  target_borrower: "Non-US citizens without SSN/ITIN"

  required:
    - valid_passport
    - visa_documentation
    - foreign_credit_report (if available)
    - bank_statements (foreign or domestic)
    - proof_of_income (foreign employment acceptable)

  identification:
    accepted:
      - passport
      - foreign_national_id
      - visa
    not_required:
      - ssn
      - itin

  property_requirements:
    occupancy: "Second home or investment only"
    maximum_ltv: 65%

  credit_requirements:
    alternative_credit: "Accepted if no US credit"
    minimum_score: 680 (if US credit exists)

  reserves:
    minimum_months: 12

  down_payment:
    minimum: 35%
    source: "Must be documented regardless of country"
```

---

## 4. Pre-Qualification Calculation Logic

### 4.1 Maximum Purchase Price Calculation

```yaml
max_purchase_price_calculation:
  inputs:
    - gross_monthly_income
    - monthly_debt_payments
    - available_down_payment
    - credit_score
    - property_type
    - occupancy_type
    - loan_program

  calculation_steps:

    step_1_determine_max_dti:
      conventional:
        front_end: 28% (guideline)
        back_end: 43% (standard), 50% (with compensating factors)
      fha:
        front_end: 31%
        back_end: 43%
      non_qm:
        back_end: 50%

    step_2_calculate_max_housing_payment:
      formula: |
        max_housing = MIN(
          gross_monthly_income * front_end_dti,
          (gross_monthly_income * back_end_dti) - monthly_debt
        )

    step_3_estimate_monthly_costs:
      taxes: "estimated_value * 0.0125 / 12"
      insurance: "estimated_value * 0.004 / 12"
      pmi: "loan_amount * 0.005 / 12 (if LTV > 80%)"
      hoa: "user_provided or 0"

    step_4_calculate_max_pi:
      formula: "max_housing - taxes - insurance - pmi - hoa"

    step_5_calculate_max_loan:
      formula: |
        max_loan = max_pi * ((1 - (1 + monthly_rate)^-term) / monthly_rate)

    step_6_calculate_max_price:
      formula: "max_loan / (1 - down_payment_percent)"

    step_7_constrain_by_assets:
      formula: |
        max_price_by_assets = (available_assets - closing_costs) / down_payment_percent

    final_max_price:
      formula: "MIN(step_6_result, step_7_result)"
```

### 4.2 DTI Calculation Rules

```yaml
dti_calculation:
  front_end_ratio:
    formula: "monthly_housing_expense / gross_monthly_income"
    includes:
      - principal
      - interest
      - property_taxes
      - homeowners_insurance
      - mortgage_insurance
      - hoa_dues
      - flood_insurance
      - ground_rent (leasehold)

  back_end_ratio:
    formula: "total_monthly_obligations / gross_monthly_income"
    includes:
      - all_front_end_items
      - minimum_credit_card_payments
      - installment_loan_payments
      - student_loan_payments
      - auto_loan_payments
      - alimony_payments
      - child_support_payments
      - other_mortgage_payments

    excludes:
      - utilities
      - insurance_premiums (non-housing)
      - cell_phone
      - subscriptions
      - debts_paid_off_at_closing
      - debts_with_less_than_10_payments (conventional)

  special_rules:
    student_loans:
      if_in_deferment:
        conventional: "1% of balance or actual payment"
        fha: "1% of balance"
      income_driven_repayment:
        conventional: "Use actual payment if documented"

    heloc:
      calculation: "Use payment on full credit limit"

    business_debt:
      if_in_business_name: "Exclude if business pays"
      documentation: "12 months cancelled checks"
```

### 4.3 Income Qualification Rules by Type

```yaml
income_qualification:

  base_salary:
    calculation: "Annual salary / 12"
    documentation: ["paystubs", "w2", "voe"]
    history_required: false

  hourly_wages:
    calculation: "Hourly rate * hours_per_week * 52 / 12"
    standard_hours: 40
    overtime_hours: "Calculated separately"
    documentation: ["paystubs", "w2", "voe"]

  overtime:
    calculation: "24-month average"
    requirement: "2-year history, likely to continue"
    declining_trend: "Use lower of current or average"
    documentation: ["paystubs", "w2", "voe"]

  bonus:
    calculation: "24-month average"
    requirement: "2-year history"
    documentation: ["paystubs", "w2", "voe", "bonus_letter"]

  commission:
    calculation: "24-month average"
    requirement: "2-year history"
    if_less_than_25_percent_of_income:
      history_required: "1 year"
    documentation: ["tax_returns", "1099", "voe"]

  self_employment:
    calculation: |
      (Year 1 Net Income + Year 2 Net Income) / 24
      Add back: depreciation, depletion, amortization
      Subtract: business_use_of_home
    requirement: "2-year history (conventional)"
    declining_income: "Must use lower year"
    documentation: ["tax_returns", "k1", "1120s", "schedule_c"]

  rental_income:
    conventional:
      calculation: "(Gross Rent - PITIA) * 0.75"
      positive_only: "Add to income"
      negative: "Add to liabilities"
    non_qm_dscr:
      calculation: "DSCR ratio evaluation"
    documentation: ["schedule_e", "lease", "appraisal"]

  social_security:
    calculation: "Benefit amount"
    gross_up: "May gross up by 25% if non-taxable"
    continuance: "3-year continuance requirement"
    documentation: ["award_letter", "1099_ssa"]

  pension_retirement:
    calculation: "Distribution amount"
    requirement: "Must continue for 3 years"
    documentation: ["award_letter", "1099_r"]

  alimony_child_support:
    calculation: "Monthly amount received"
    requirement: "Must continue for 36 months"
    documentation: ["divorce_decree", "court_order", "bank_statements"]
    voluntary: "Borrower chooses to disclose"
```

---

## 5. Asset Qualification Rules

### 5.1 Asset Categories and Requirements

```yaml
asset_requirements:

  down_payment_sources:
    acceptable:
      - checking_savings
      - money_market
      - investment_accounts
      - retirement_with_liquidation_proof
      - gift_funds_with_letter
      - sale_of_asset
      - employer_assistance
      - grant_programs

    unacceptable:
      - unsecured_borrowed_funds
      - cash_on_hand (limited exceptions)
      - unverified_funds

  seasoning_requirements:
    conventional:
      standard: "60 days"
      large_deposits: "Must source all deposits > 50% of monthly income"
    non_qm:
      varies_by_program: "30-60 days"

  reserves_requirements:
    primary_residence:
      conventional: "0-6 months (AUS dependent)"
      jumbo: "6-12 months"
    secondary_home:
      conventional: "2-6 months"
    investment:
      conventional: "6 months"
      non_qm: "6-12 months"

  reserve_calculation:
    formula: "Eligible Assets / Monthly PITIA"
    eligible_for_reserves:
      100_percent:
        - checking
        - savings
        - money_market
        - cds
      retirement:
        conventional: "60% of vested balance"
        jumbo: "50-70%"
      stocks_bonds:
        conventional: "70% of value"
```

### 5.2 Gift Fund Requirements

```yaml
gift_fund_rules:

  acceptable_donors:
    - relative (blood or marriage)
    - domestic_partner
    - fiancé
    - employer
    - nonprofit_organization
    - government_agency

  unacceptable_donors:
    - seller
    - real_estate_agent
    - lender
    - interested_party

  documentation_required:
    gift_letter_must_include:
      - donor_name_and_address
      - donor_relationship
      - dollar_amount
      - property_address
      - statement_no_repayment_required
      - donor_signature
      - date

    additional_documentation:
      - donor_bank_statement (showing ability)
      - transfer_documentation
      - receipt_in_borrower_account

  borrower_contribution:
    conventional_primary:
      ltv_greater_than_80: "No minimum (gift can cover 100%)"
      ltv_80_or_less: "No minimum"
    conventional_secondary_investment:
      requirement: "5% from own funds"
    jumbo:
      varies: "Typically 5-10% own funds"
```

---

## 6. Non-QM Specific Rules

### 6.1 Bank Statement Income Calculation

```yaml
bank_statement_income_calc:

  program_options:
    12_month:
      statements_required: 12
      calculation: "Total deposits / 12"
    24_month:
      statements_required: 24
      calculation: "Total deposits / 24"

  deposit_analysis:
    include:
      - business_income_deposits
      - regular_recurring_deposits

    exclude:
      - transfers_between_accounts
      - loan_proceeds
      - one_time_windfalls
      - personal_deposits (identifiable)

  expense_factor_application:
    calculation: "Gross Deposits * (1 - Expense Factor)"

    default_factors:
      service_business: 50%
      retail_business: 60%
      restaurant: 65%
      professional: 40%
      construction: 55%
      medical: 45%

    cpa_letter_option:
      requirement: "Licensed CPA certification"
      override: "Use CPA-stated expense ratio"
      maximum: 90%

  example_calculation:
    total_12_month_deposits: 240000
    average_monthly: 20000
    expense_factor: 50%
    qualifying_income: 10000 # (20000 * 0.50)
```

### 6.2 DSCR Calculation

```yaml
dscr_calculation:

  formula: "Monthly Rental Income / Monthly PITIA"

  rental_income_sources:
    existing_lease:
      calculation: "Lease amount (if market rate)"
      verification: "Lease agreement review"
    appraisal:
      calculation: "Form 1007 or 1025 market rent"
      adjustment: "Use lower of lease or appraisal"
    no_lease:
      calculation: "Appraisal market rent only"

  pitia_components:
    P: "Monthly principal"
    I: "Monthly interest"
    T: "Monthly property taxes"
    I: "Monthly insurance"
    A: "Monthly HOA/association dues"

  ratio_thresholds:
    minimum_acceptable: 0.75 (some lenders)
    standard_minimum: 1.00
    preferred: 1.25

  pricing_adjustments:
    dscr_below_1.00: "+0.50% to rate"
    dscr_1.00_to_1.25: "Standard pricing"
    dscr_above_1.25: "Better pricing available"

  example_calculation:
    monthly_rent: 2500
    principal_interest: 1800
    taxes: 300
    insurance: 100
    hoa: 200
    total_pitia: 2400
    dscr: 1.04 # (2500 / 2400)
```

### 6.3 Asset Depletion Income Calculation

```yaml
asset_depletion_calc:

  formula: "(Eligible Assets - Required Funds) / Depletion Term"

  required_funds_deduction:
    - down_payment
    - closing_costs
    - prepaid_items
    - required_reserves

  eligible_asset_percentages:
    checking_savings:
      percentage: 100%
      documentation: "2 month statements"
    money_market_cd:
      percentage: 100%
      documentation: "2 month statements"
    stocks_bonds_mutual_funds:
      percentage: 70%
      reason: "Market volatility adjustment"
    retirement_accounts:
      percentage: 60%
      reason: "Tax and penalty consideration"
      exceptions:
        age_59_5_plus: 70%
        roth_contributions: 100%

  depletion_term:
    standard: 360 months
    age_adjusted:
      age_70: 240 months
      age_75: 180 months
      age_80: 120 months

  example_calculation:
    total_liquid: 2000000
    stocks_bonds: 500000
    retirement: 300000

    eligible_liquid: 2000000 # (100%)
    eligible_stocks: 350000 # (500000 * 70%)
    eligible_retirement: 180000 # (300000 * 60%)
    total_eligible: 2530000

    minus_down_payment: -200000
    minus_closing_costs: -25000
    minus_reserves: -50000
    net_eligible: 2255000

    depletion_term: 360
    monthly_income: 6264 # (2255000 / 360)
```

---

## 7. State-Specific Requirements

### 7.1 High-Cost States

```yaml
state_specific_rules:

  california:
    license_required: "DRE or DFPI"
    disclosure: "California Finance Lender Law disclosure"
    rate_caps: "Check current usury limits"
    prepayment_penalty: "Limited to 5 years, declining"

  new_york:
    license_required: "DFS"
    disclosure: "Section 595-a disclosure"
    rate_caps: "16% civil usury limit"
    mandatory_wait: "3-day cooling off period (some loans)"
    cema: "Consolidation, Extension, Modification Agreement available"
    title_insurance: "Higher rates, lender and owner required"

  texas:
    home_equity_rules:
      ltv_max: 80%
      fees_max: "3% of loan amount"
      waiting_period: "12 days from application"
      one_loan_per_year: true
      no_prepayment_penalty: true

  florida:
    documentary_stamps: "0.35% of loan amount"
    intangible_tax: "0.2% of loan amount"
    title_insurance: "Promulgated rates"

  illinois:
    high_risk_home_loan_act:
      applies_if: "APR exceeds threshold"
      additional_disclosures: required
```

### 7.2 Community Property States

```yaml
community_property_states:
  states:
    - arizona
    - california
    - idaho
    - louisiana
    - nevada
    - new_mexico
    - texas
    - washington
    - wisconsin

  implications:
    spouse_consent:
      requirement: "Non-borrowing spouse may need to sign mortgage"
      exception: "Separate property clearly documented"

    debt_consideration:
      rule: "Spouse's debts may be included in DTI"
      exception: "If legally separated"

    title_vesting:
      options:
        - community_property
        - community_property_with_right_of_survivorship
        - separate_property
```

### 7.3 Specific State Compliance

```yaml
state_compliance_checklist:

  all_states:
    - federal_disclosures
    - hmda_reporting
    - ecoa_compliance
    - tila_respa

  state_licensing:
    nmls_license_required: true
    state_license_check: "Verify LO licensed in subject property state"

  specific_disclosures:
    colorado:
      - "Colorado Interest Rate Cap Disclosure"
    maryland:
      - "Protection of Homeowners in Foreclosure"
    minnesota:
      - "Mortgage Originator Disclosure"
    oregon:
      - "Oregon Notice of Subprime Loan"
```

---

## 8. Application Status Transitions

### 8.1 Status Flow

```yaml
application_status_flow:

  states:
    draft:
      description: "Application created, not started"
      allowed_next: [in_progress, abandoned, expired]

    in_progress:
      description: "Borrower actively completing"
      allowed_next: [pending_documents, pending_consent, pre_qualified, abandoned]

    pending_documents:
      description: "Waiting for required documents"
      allowed_next: [in_progress, pre_qualified, abandoned]

    pending_consent:
      description: "Waiting for e-consent/credit auth"
      allowed_next: [in_progress, pre_qualified, abandoned]

    pre_qualified:
      description: "Pre-qualification completed"
      allowed_next: [submitted, abandoned]

    submitted:
      description: "Application submitted for processing"
      allowed_next: [converted]
      final: false

    converted:
      description: "Converted to active loan file"
      final: true

    abandoned:
      description: "No activity, marked abandoned"
      allowed_next: [in_progress] # Can be recovered

    expired:
      description: "Past retention period"
      final: true

  transition_rules:
    to_submitted:
      requirements:
        - all_required_sections_complete
        - all_required_consents_obtained
        - all_validation_passed

    to_abandoned:
      trigger: "No activity for 30 days"
      notification: "Send recovery email before marking"

    to_expired:
      trigger: "Abandoned for 90 days"
      action: "Archive and anonymize per retention policy"
```

### 8.2 Section Lock Rules

```yaml
section_locking:

  when_locked:
    - after_submission
    - after_conversion
    - during_verification

  locked_sections_allow:
    - view
    - download_documents

  locked_sections_prevent:
    - edit
    - delete_documents
    - add_borrowers

  unlock_conditions:
    - processor_request
    - compliance_review
    - borrower_dispute

  audit_requirement:
    - log_all_unlock_events
    - require_reason
    - require_approver
```

---

## 9. Validation Error Codes

```yaml
validation_error_codes:

  field_level:
    REQUIRED_FIELD:
      message: "{field} is required"
      severity: error

    INVALID_FORMAT:
      message: "{field} format is invalid"
      severity: error

    OUT_OF_RANGE:
      message: "{field} must be between {min} and {max}"
      severity: error

    INVALID_DATE:
      message: "{field} is not a valid date"
      severity: error

    FUTURE_DATE_NOT_ALLOWED:
      message: "{field} cannot be in the future"
      severity: error

    PAST_DATE_REQUIRED:
      message: "{field} must be a past date"
      severity: error

  section_level:
    INSUFFICIENT_HISTORY:
      message: "{section} requires {required} months of history"
      severity: error

    MISSING_EXPLANATION:
      message: "Explanation required for {field}"
      severity: error

    INCONSISTENT_DATA:
      message: "{field1} and {field2} are inconsistent"
      severity: warning

  application_level:
    MISSING_CONSENT:
      message: "{consent_type} consent is required"
      severity: error

    INSUFFICIENT_ASSETS:
      message: "Assets insufficient for down payment and closing costs"
      severity: warning

    DTI_EXCEEDS_LIMIT:
      message: "DTI of {dti}% exceeds maximum of {max}%"
      severity: warning

    LTV_EXCEEDS_LIMIT:
      message: "LTV of {ltv}% exceeds maximum of {max}%"
      severity: warning
```
