# Module 03: Loan Product & Pricing Engine - Business Rules

## Document Control
- **Version**: 1.0.0
- **Last Updated**: 2025-01-15
- **Owner**: Product & Pricing Team
- **Classification**: Highly Confidential - Proprietary IP

---

## Overview

This document defines the comprehensive business rules governing loan product eligibility, pricing calculations, LLPA application, rate lock management, and best execution analysis. These rules represent core intellectual property and competitive differentiation.

---

## 1. Product Eligibility Rules

### 1.1 Conventional Conforming Products

#### 1.1.1 Base Eligibility Matrix

| Criteria | Purchase | Rate/Term Refi | Cash-Out Refi |
|----------|----------|----------------|---------------|
| Max LTV - Primary SFR | 97% | 97% | 80% |
| Max LTV - Primary 2-Unit | 85% | 85% | 75% |
| Max LTV - Primary 3-4 Unit | 75% | 75% | 75% |
| Max LTV - Second Home | 90% | 90% | 75% |
| Max LTV - Investment 1-Unit | 85% | 85% | 75% |
| Max LTV - Investment 2-4 Unit | 75% | 75% | 70% |
| Min Credit Score | 620 | 620 | 620 |
| Max DTI | 50% | 50% | 50% |

#### 1.1.2 High LTV Rules (LTV > 80%)

```
RULE: HIGH_LTV_REQUIREMENTS
WHEN:
  ltv > 80%
THEN:
  REQUIRE: mortgage_insurance = TRUE
  REQUIRE: occupancy_type IN ('PRIMARY')
  RESTRICT: max_dti <= 45% (unless AUS approval)
  RESTRICT: property_type NOT IN ('MANUFACTURED', '3_UNIT', '4_UNIT')
```

#### 1.1.3 Credit Score Tiering

```
RULE: CREDIT_SCORE_LTV_MATRIX
WHEN:
  product_category = 'CONVENTIONAL'
THEN:
  IF credit_score >= 740:
    max_ltv = product.max_ltv
    adjustment_tier = 'BEST'
  ELSE IF credit_score >= 720:
    max_ltv = MIN(product.max_ltv, 95%)
    adjustment_tier = 'GOOD'
  ELSE IF credit_score >= 700:
    max_ltv = MIN(product.max_ltv, 90%)
    adjustment_tier = 'STANDARD'
  ELSE IF credit_score >= 680:
    max_ltv = MIN(product.max_ltv, 85%)
    adjustment_tier = 'ELEVATED'
  ELSE IF credit_score >= 660:
    max_ltv = MIN(product.max_ltv, 80%)
    adjustment_tier = 'HIGH_RISK'
  ELSE IF credit_score >= 620:
    max_ltv = MIN(product.max_ltv, 75%)
    adjustment_tier = 'MAXIMUM_RISK'
    REQUIRE: reserves_months >= 6
```

#### 1.1.4 Conforming Loan Limits

```
RULE: CONFORMING_LIMIT_CHECK
WHEN:
  product_type = 'CONFORMING'
THEN:
  GET conforming_limit FROM conforming_loan_limits
    WHERE county_fips = loan.county_fips
    AND effective_year = YEAR(application_date)

  IF loan.units = 1:
    limit = conforming_limit.one_unit_limit
  ELSE IF loan.units = 2:
    limit = conforming_limit.two_unit_limit
  ELSE IF loan.units = 3:
    limit = conforming_limit.three_unit_limit
  ELSE IF loan.units = 4:
    limit = conforming_limit.four_unit_limit

  IF loan_amount > limit:
    IF conforming_limit.is_high_balance_area:
      REDIRECT to HIGH_BALANCE product
    ELSE:
      REDIRECT to JUMBO product
```

#### 1.1.5 First-Time Homebuyer Rules

```
RULE: FIRST_TIME_HOMEBUYER_BENEFITS
WHEN:
  first_time_buyer = TRUE
  AND loan_purpose = 'PURCHASE'
  AND occupancy_type = 'PRIMARY'
THEN:
  ALLOW: max_ltv up to 97% with HomeReady/Home Possible
  ALLOW: gift_funds = 100% of down payment
  WAIVE: llpa_first_time_buyer (Fannie specific programs)
  REQUIRE: homebuyer_education = TRUE (if LTV > 95%)
```

### 1.2 Non-QM Product Eligibility

#### 1.2.1 Bank Statement Program (12/24 Month)

```
RULE: BANK_STATEMENT_ELIGIBILITY
WHEN:
  product_type = 'BANK_STATEMENT'
THEN:
  REQUIRE: self_employed = TRUE OR business_ownership >= 25%
  REQUIRE: self_employment_months >= 24
  REQUIRE: business_license_valid = TRUE

  IF bank_statement_months = 12:
    min_credit_score = 680
    max_ltv = 80%
    max_loan_amount = 2,000,000
  ELSE IF bank_statement_months = 24:
    min_credit_score = 660
    max_ltv = 85%
    max_loan_amount = 3,000,000

  CALCULATE income:
    personal_deposits = SUM(monthly_deposits) - business_transfers
    expense_factor = SELECT FROM expense_factor_table WHERE business_type = borrower.business_type
    monthly_income = (personal_deposits / bank_statement_months) * expense_factor
```

**Expense Factor Table:**

| Business Type | 12-Month Factor | 24-Month Factor |
|---------------|-----------------|-----------------|
| Service Business | 60% | 65% |
| Retail/Sales | 50% | 55% |
| Restaurant/Food | 45% | 50% |
| Construction | 50% | 55% |
| Professional Services | 70% | 75% |
| Real Estate | 65% | 70% |
| Other | 50% | 55% |

#### 1.2.2 DSCR (Debt Service Coverage Ratio) Program

```
RULE: DSCR_ELIGIBILITY
WHEN:
  product_type = 'DSCR'
THEN:
  REQUIRE: occupancy_type = 'INVESTMENT'
  REQUIRE: property_type IN ('SFR', 'CONDO', 'TOWNHOUSE', 'PUD', '2_UNIT', '3_UNIT', '4_UNIT')

  CALCULATE dscr:
    gross_monthly_rent = appraisal.market_rent OR lease.monthly_rent
    pitia = principal + interest + taxes + insurance + hoa
    dscr = gross_monthly_rent / pitia

  IF dscr >= 1.25:
    max_ltv = 80%
    min_credit_score = 640
  ELSE IF dscr >= 1.00:
    max_ltv = 75%
    min_credit_score = 680
  ELSE IF dscr >= 0.75 (No-Ratio):
    max_ltv = 70%
    min_credit_score = 720
    REQUIRE: reserves_months >= 12

  VALIDATION:
    IF rental_income_source = 'LEASE':
      REQUIRE: lease_term_remaining >= 6 months
      REQUIRE: lease_verified = TRUE
    ELSE IF rental_income_source = 'APPRAISAL':
      REQUIRE: form_1007_or_1025 = TRUE
```

#### 1.2.3 Asset Depletion Program

```
RULE: ASSET_DEPLETION_ELIGIBILITY
WHEN:
  product_type = 'ASSET_DEPLETION'
THEN:
  REQUIRE: min_credit_score >= 680
  REQUIRE: max_ltv <= 80%
  REQUIRE: asset_documentation = 'VERIFIED'

  CALCULATE monthly_income:
    eligible_assets = liquid_assets + (retirement_assets * 0.70) + (investment_assets * 0.80)

    -- Deduct required items
    eligible_assets -= down_payment
    eligible_assets -= closing_costs
    eligible_assets -= required_reserves

    -- Apply divisor based on age
    IF borrower_age >= 70:
      divisor = 180  -- 15 years
    ELSE IF borrower_age >= 60:
      divisor = 240  -- 20 years
    ELSE:
      divisor = 360  -- 30 years

    monthly_income = eligible_assets / divisor

  REQUIRE: monthly_income >= (proposed_pitia * 1.25)
```

#### 1.2.4 Asset Qualifier Program

```
RULE: ASSET_QUALIFIER_ELIGIBILITY
WHEN:
  product_type = 'ASSET_QUALIFIER'
THEN:
  REQUIRE: min_credit_score >= 700
  REQUIRE: max_ltv <= 70%

  CALCULATE required_assets:
    required_assets = loan_amount * 1.10  -- 110% of loan amount

  REQUIRE: verified_liquid_assets >= required_assets
  REQUIRE: asset_seasoning_months >= 2

  -- No income documentation required
  -- No DTI calculation required
  -- No employment verification required
```

### 1.3 Jumbo Product Eligibility

```
RULE: JUMBO_ELIGIBILITY
WHEN:
  product_type IN ('JUMBO_PRIME', 'JUMBO_NON_QM')
THEN:
  REQUIRE: loan_amount > conforming_limit

  IF product_type = 'JUMBO_PRIME':
    REQUIRE: min_credit_score >= 700
    REQUIRE: max_dti <= 43%
    REQUIRE: reserves_months >= 12
    max_ltv_matrix:
      - loan_amount <= 1,500,000: max_ltv = 80%
      - loan_amount <= 2,000,000: max_ltv = 75%
      - loan_amount <= 2,500,000: max_ltv = 70%
      - loan_amount <= 3,000,000: max_ltv = 65%
      - loan_amount > 3,000,000: max_ltv = 60%

  ELSE IF product_type = 'JUMBO_NON_QM':
    REQUIRE: min_credit_score >= 680
    REQUIRE: max_dti <= 50%
    REQUIRE: reserves_months >= 6
    -- Follow Non-QM documentation rules
```

### 1.4 Property Type Restrictions

```
RULE: PROPERTY_TYPE_ELIGIBILITY
FOR EACH property_type:

  CONDO:
    REQUIRE: condo_project_approval IN ('FNMA_APPROVED', 'FHLMC_APPROVED', 'WARRANTABLE')
    IF non_warrantable = TRUE:
      RESTRICT: conventional_products
      ALLOW: non_qm_products IF allows_non_warrantable_condo = TRUE
      max_ltv_reduction = 5%

  MANUFACTURED:
    REQUIRE: hud_certification = TRUE
    REQUIRE: foundation_type = 'PERMANENT'
    REQUIRE: title_status = 'REAL_PROPERTY'
    RESTRICT: max_ltv <= 80%
    RESTRICT: max_loan_amount <= 500,000
    REQUIRE: min_credit_score >= 660

  CONDOTEL:
    RESTRICT: conventional_products
    ALLOW: non_qm_products IF allows_condotel = TRUE
    RESTRICT: max_ltv <= 70%
    REQUIRE: min_credit_score >= 700
    REQUIRE: reserves_months >= 12

  MIXED_USE:
    REQUIRE: residential_percentage >= 51%
    RESTRICT: commercial_units <= 1
    RESTRICT: conventional_products (most investors)
    ALLOW: non_qm_products
    max_ltv_reduction = 10%

  RURAL:
    IF acreage > 10:
      REQUIRE: product.allows_acreage_over_10 = TRUE
    REQUIRE: property_has_comparable_sales = TRUE
    -- Additional appraisal requirements may apply
```

### 1.5 Geographic Restrictions

```
RULE: STATE_ELIGIBILITY
WHEN:
  state = loan.property_state
THEN:
  IF state IN product.excluded_states:
    DENY: product
    reason = 'State not eligible for this product'

  IF product.allowed_states IS NOT NULL:
    IF state NOT IN product.allowed_states:
      DENY: product

  -- Investor-specific state restrictions
  FOR EACH investor_product:
    IF state IN investor_product.excluded_states:
      EXCLUDE: investor from eligible_investors
```

---

## 2. Pricing Calculation Rules

### 2.1 Base Price Calculation

```
ALGORITHM: CALCULATE_BASE_PRICE
INPUT: scenario, product, investor, lock_period, target_rate (optional)

STEPS:
  1. VALIDATE scenario eligibility

  2. GET rate_sheet:
     SELECT * FROM rate_sheets
     WHERE investor_id = investor.id
       AND status = 'ACTIVE'
       AND effective_date <= CURRENT_DATE
       AND (expiration_date IS NULL OR expiration_date > CURRENT_DATE)
     ORDER BY effective_date DESC, effective_time DESC
     LIMIT 1

  3. GET base_price:
     SELECT price_{lock_period}_day as base_price
     FROM rate_sheet_rows
     WHERE rate_sheet_id = rate_sheet.id
       AND investor_product_id = investor_product.id
       AND note_rate = target_rate
       AND is_active = TRUE

  4. IF target_rate NOT FOUND:
     RETURN available_rates with prices

OUTPUT: base_price, rate_sheet_reference
```

### 2.2 LLPA (Loan-Level Price Adjustment) Calculation

#### 2.2.1 Standard LLPA Application Order

```
ALGORITHM: APPLY_LLPAS
INPUT: scenario, base_price, investor

STEPS:
  1. GET applicable_adjustments:
     SELECT * FROM price_adjustments pa
     JOIN adjustment_categories ac ON pa.category_id = ac.id
     WHERE pa.status = 'ACTIVE'
       AND pa.effective_date <= CURRENT_DATE
       AND (pa.expiration_date IS NULL OR pa.expiration_date > CURRENT_DATE)
       AND (pa.investor_id IS NULL OR pa.investor_id = investor.id)
       AND (pa.product_id IS NULL OR pa.product_id = product.id)
     ORDER BY ac.application_order, pa.priority

  2. FOR EACH adjustment IN applicable_adjustments:
     IF evaluate_conditions(adjustment.conditions, scenario) = TRUE:

       IF adjustment.adjustment_type = 'FIXED':
         adjustment_value = adjustment.fixed_adjustment

       ELSE IF adjustment.adjustment_type = 'MATRIX':
         adjustment_value = lookup_matrix(adjustment.id, scenario)

       ELSE IF adjustment.adjustment_type = 'FORMULA':
         adjustment_value = evaluate_formula(adjustment.formula_expression, scenario)

       -- Apply caps
       IF adjustment.adjustment_cap IS NOT NULL:
         adjustment_value = MIN(adjustment_value, adjustment.adjustment_cap)
       IF adjustment.adjustment_floor IS NOT NULL:
         adjustment_value = MAX(adjustment_value, adjustment.adjustment_floor)

       total_adjustments += adjustment_value
       applied_adjustments.append({
         code: adjustment.adjustment_code,
         name: adjustment.adjustment_name,
         value: adjustment_value,
         category: adjustment.category
       })

  3. net_price = base_price + total_adjustments

OUTPUT: net_price, total_adjustments, applied_adjustments
```

#### 2.2.2 Standard LLPA Grids (Agency)

**LTV/Credit Score Matrix (Conventional Purchase/Rate-Term):**

| Credit Score | LTV ≤60% | 60.01-70% | 70.01-75% | 75.01-80% | 80.01-85% | 85.01-90% | 90.01-95% | >95% |
|--------------|----------|-----------|-----------|-----------|-----------|-----------|-----------|------|
| ≥780 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 |
| 760-779 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | (0.250) |
| 740-759 | 0.000 | 0.000 | 0.000 | (0.250) | (0.250) | (0.250) | (0.250) | (0.500) |
| 720-739 | 0.000 | 0.000 | (0.250) | (0.375) | (0.500) | (0.500) | (0.500) | (0.750) |
| 700-719 | 0.000 | (0.250) | (0.375) | (0.500) | (0.750) | (1.000) | (1.000) | (1.250) |
| 680-699 | 0.000 | (0.250) | (0.500) | (0.750) | (1.000) | (1.375) | (1.500) | (1.750) |
| 660-679 | 0.000 | (0.375) | (0.625) | (1.000) | (1.500) | (1.750) | (2.000) | (2.500) |
| 640-659 | (0.250) | (0.500) | (0.750) | (1.250) | (1.750) | (2.250) | (2.500) | (3.000) |
| 620-639 | (0.500) | (0.750) | (1.000) | (1.500) | (2.000) | (2.750) | (3.000) | (3.500) |

*Note: Values in parentheses are costs (negative adjustments)*

**Cash-Out Refinance Additional Adjustments:**

| LTV | Adjustment |
|-----|------------|
| ≤60% | (0.375) |
| 60.01-70% | (0.625) |
| 70.01-75% | (0.750) |
| 75.01-80% | (1.000) |

**Property Type Adjustments:**

| Property Type | Adjustment |
|---------------|------------|
| SFR | 0.000 |
| Condo | (0.125) |
| 2-Unit | (0.375) |
| 3-4 Unit | (0.500) |
| Manufactured | (0.750) |

**Occupancy Adjustments (Investment Property):**

| LTV | Adjustment |
|-----|------------|
| ≤65% | (1.125) |
| 65.01-70% | (1.375) |
| 70.01-75% | (1.625) |
| 75.01-80% | (1.875) |
| 80.01-85% | (2.625) |

### 2.3 Non-QM Price Adjustments

```
RULE: NON_QM_ADJUSTMENTS
WHEN:
  product_category = 'NON_QM'
THEN:
  -- Base adjustments by product type
  IF product_type = 'BANK_STATEMENT':
    IF bank_statement_months = 12:
      base_adjustment = (0.500)
    ELSE IF bank_statement_months = 24:
      base_adjustment = (0.250)

  IF product_type = 'DSCR':
    IF dscr >= 1.25:
      dscr_adjustment = 0.000
    ELSE IF dscr >= 1.00:
      dscr_adjustment = (0.500)
    ELSE IF dscr >= 0.75:
      dscr_adjustment = (1.000)

  -- Foreign National adjustment
  IF citizenship_status = 'FOREIGN_NATIONAL':
    foreign_adjustment = (1.000)
    max_ltv_reduction = 10%

  -- ITIN adjustment
  IF tax_id_type = 'ITIN':
    itin_adjustment = (0.750)

  -- Prepayment penalty credits
  IF prepayment_penalty_term = 12:
    ppp_credit = 0.125
  ELSE IF prepayment_penalty_term = 24:
    ppp_credit = 0.375
  ELSE IF prepayment_penalty_term = 36:
    ppp_credit = 0.625

  -- Interest-only adjustment
  IF interest_only = TRUE:
    io_adjustment = (0.250)
```

### 2.4 Margin/Compensation Calculation

```
ALGORITHM: CALCULATE_MARGIN
INPUT: loan_amount, investor, product, branch, loan_officer

STEPS:
  1. GET margin_config:
     SELECT * FROM margin_configurations
     WHERE status = 'ACTIVE'
       AND effective_date <= CURRENT_DATE
       AND (loan_officer_id = loan_officer.id
            OR loan_officer_id IS NULL)
       AND (branch_id = branch.id
            OR branch_id IS NULL)
       AND (product_id = product.id
            OR product_id IS NULL)
       AND (investor_id = investor.id
            OR investor_id IS NULL)
     ORDER BY
       loan_officer_id NULLS LAST,
       branch_id NULLS LAST,
       product_id NULLS LAST,
       investor_id NULLS LAST
     LIMIT 1

  2. CALCULATE base_margin:
     IF margin_config.margin_type = 'FLAT':
       margin = margin_config.base_margin

     ELSE IF margin_config.margin_type = 'TIERED':
       FOR tier IN margin_config.margin_tiers:
         IF loan_amount >= tier.min_loan_amount
            AND (tier.max_loan_amount IS NULL OR loan_amount <= tier.max_loan_amount):
           margin = tier.margin
           BREAK

  3. APPLY constraints:
     margin = MAX(margin, margin_config.min_margin)
     margin = MIN(margin, margin_config.max_margin)

  4. CALCULATE lo_compensation:
     IF margin_config.lo_comp_basis = 'LOAN_AMOUNT':
       lo_comp = loan_amount * margin_config.lo_comp_rate
     ELSE IF margin_config.lo_comp_basis = 'FLAT_FEE':
       lo_comp = margin_config.lo_comp_flat
     ELSE IF margin_config.lo_comp_basis = 'MARGIN_SPLIT':
       lo_comp = (margin * loan_amount / 100) * margin_config.lo_comp_rate

     lo_comp = MAX(lo_comp, margin_config.lo_comp_min)
     lo_comp = MIN(lo_comp, margin_config.lo_comp_max)

OUTPUT: margin, lo_comp
```

### 2.5 Final Price Calculation

```
ALGORITHM: CALCULATE_FINAL_PRICE
INPUT: base_price, adjustments, margin

STEPS:
  1. net_price = base_price + total_adjustments

  2. final_investor_price = net_price - margin

  3. IF final_investor_price >= 100:
     rebate_credit = (final_investor_price - 100) * loan_amount / 100
     points_cost = 0
  ELSE:
     rebate_credit = 0
     points_cost = (100 - final_investor_price) * loan_amount / 100

  4. srp_amount = investor_product.base_srp + srp_adjustments

OUTPUT: {
  net_price,
  final_investor_price,
  rebate_credit,
  points_cost,
  srp_amount
}
```

---

## 3. Rate Lock Rules

### 3.1 Lock Request Rules

```
RULE: LOCK_REQUEST_VALIDATION
WHEN:
  lock_request RECEIVED
THEN:
  1. VALIDATE loan_status IN ('APPLICATION', 'PROCESSING', 'UNDERWRITING')

  2. VALIDATE no_active_lock_exists:
     SELECT COUNT(*) FROM rate_locks
     WHERE loan_id = request.loan_id
       AND status IN ('PENDING', 'CONFIRMED', 'EXTENDED')
     MUST = 0

  3. VALIDATE lock_period:
     request.lock_period_days IN investor_product.lock_day_options
     request.lock_period_days >= investor_product.min_lock_days
     request.lock_period_days <= investor_product.max_lock_days

  4. VALIDATE rate_available:
     request.note_rate EXISTS IN current_rate_sheet

  5. VALIDATE scenario_unchanged:
     ABS(request.loan_amount - loan.loan_amount) / loan.loan_amount <= 0.005  -- 0.5% tolerance
     -- Critical fields must match exactly or within tolerance

  6. SET lock_expiration:
     lock_expiration_date = CURRENT_DATE + request.lock_period_days

     -- Exclude weekends/holidays if configured
     IF exclude_weekends_from_lock = TRUE:
       lock_expiration_date = adjust_for_business_days(lock_expiration_date)
```

### 3.2 Lock Confirmation Rules

```
RULE: LOCK_CONFIRMATION
WHEN:
  lock.status = 'PENDING'
  AND confirmation_request RECEIVED
THEN:
  1. VALIDATE confirmation_authority:
     user.has_permission('pricing:locks:confirm')
     OR user.role IN ('LOCK_DESK', 'SECONDARY_MANAGER')

  2. VALIDATE confirmation_window:
     CURRENT_TIMESTAMP <= lock.lock_request_date + INTERVAL '4 hours'
     -- If outside window, require manager approval

  3. VERIFY rate_still_valid:
     -- Check if rate sheet has been superseded
     IF rate_sheet.status = 'SUPERSEDED':
       IF new_rate_sheet.price_for_rate < lock.base_price:
         -- Market improved, honor original lock
         PROCEED
       ELSE:
         -- Market worsened, may need to reprice
         REQUIRE: reprice_acknowledgment OR manager_override

  4. UPDATE lock:
     SET status = 'CONFIRMED'
     SET lock_date = CURRENT_TIMESTAMP
     SET confirmed_by = user.id
     SET lock_confirmation_number = generate_confirmation_number()

  5. CREATE lock_history entry

  6. PUBLISH event: 'rate.locked'
```

### 3.3 Lock Extension Rules

```
RULE: LOCK_EXTENSION
WHEN:
  extension_request RECEIVED
THEN:
  1. VALIDATE lock_status IN ('CONFIRMED', 'EXTENDED')

  2. VALIDATE extension_allowed:
     lock.extensions_count < investor_product.max_extensions_allowed
     request.extension_days <= investor_product.max_extension_days
     lock.total_extension_days + request.extension_days <= 60  -- Max total

  3. CALCULATE extension_fee:
     IF investor_product.extension_fee_per_day IS NOT NULL:
       daily_rate = investor_product.extension_fee_per_day
       extension_fee = lock.loan_amount * (daily_rate / 100) * request.extension_days

     -- Alternative fee structures
     IF fee_structure = 'TIERED':
       IF first_extension:
         fee_rate = 0.03  -- 3 bps/day
       ELSE:
         fee_rate = 0.05  -- 5 bps/day for subsequent

  4. CALCULATE price_adjustment:
     -- Some investors adjust price on extension
     IF investor.extension_price_adjustment = TRUE:
       price_hit = request.extension_days * 0.0167  -- ~0.5% per 30 days
       new_net_price = lock.net_price - price_hit

  5. DETERMINE approval_required:
     IF request.extension_days > 15:
       requires_approval = TRUE
     IF lock.extensions_count >= 1:
       requires_approval = TRUE
     IF request.waive_fee = TRUE:
       requires_approval = TRUE
       required_approver = 'SECONDARY_MANAGER'

  6. CREATE lock_extension record

  7. IF requires_approval = FALSE:
     APPLY extension immediately
     UPDATE lock.lock_expiration_date

  8. PUBLISH event: 'rate.extended'
```

### 3.4 Lock Expiration Rules

```
RULE: LOCK_EXPIRATION_HANDLING
-- Executed daily via scheduled job

WHEN:
  lock.lock_expiration_date < CURRENT_DATE
  AND lock.status IN ('CONFIRMED', 'EXTENDED')
THEN:
  1. UPDATE lock:
     SET status = 'EXPIRED'
     SET updated_at = CURRENT_TIMESTAMP

  2. CREATE lock_history:
     event_type = 'EXPIRED'
     previous_status = lock.status
     new_status = 'EXPIRED'

  3. CALCULATE relock_options:
     relock_deadline = lock.lock_expiration_date + 7 days
     IF investor_product.relock_allowed = TRUE
        AND CURRENT_DATE <= relock_deadline:
       relock_available = TRUE

  4. PUBLISH event: 'rate.expired'

  5. NOTIFY:
     - Loan officer
     - Processor
     - Lock desk

  6. CREATE task: 'RELOCK_DECISION_REQUIRED'
```

### 3.5 Relock Rules

```
RULE: RELOCK_PRICING
WHEN:
  relock_request RECEIVED
  AND original_lock.status = 'EXPIRED'
THEN:
  1. VALIDATE relock_eligible:
     days_since_expiration = CURRENT_DATE - original_lock.lock_expiration_date
     days_since_expiration <= 7  -- Relock window

  2. GET current_market_price:
     current_price = price_loan(scenario, current_rate_sheet)

  3. IF investor_product.relock_worse_case_pricing = TRUE:
     -- Worse case of original price or current market
     relock_price = MIN(original_lock.net_price, current_price)
   ELSE:
     -- Current market only
     relock_price = current_price

  4. CALCULATE relock_fee:
     IF investor_product.relock_fee IS NOT NULL:
       relock_fee = loan_amount * (investor_product.relock_fee / 100)
     ELSE:
       relock_fee = 0

  5. CREATE new_lock:
     lock_type = 'RELOCK'
     original_lock_id = original_lock.id
     net_price = relock_price
     relock_fee = relock_fee

  6. UPDATE original_lock:
     SET status = 'RENEGOTIATED'

  7. PUBLISH event: 'rate.relocked'
```

### 3.6 Float Down Rules

```
RULE: FLOAT_DOWN_ELIGIBILITY
WHEN:
  lock.float_down_eligible = TRUE
  AND float_down_request RECEIVED
THEN:
  1. VALIDATE eligibility:
     lock.status = 'CONFIRMED'
     lock.float_down_exercised = FALSE

     -- Timing restrictions
     days_until_expiration = lock.lock_expiration_date - CURRENT_DATE
     days_until_expiration >= 7  -- Must have 7 days remaining

  2. GET current_market_rates:
     current_pricing = price_loan(lock.scenario, current_rate_sheet)

  3. FIND better_rate:
     -- Same price point, lower rate
     FOR rate IN current_pricing.rates:
       IF rate.net_price >= lock.net_price - 0.125:  -- Within 12.5 bps
         IF rate.note_rate < lock.note_rate:
           better_rate = rate
           BREAK

     -- Or same rate, better price
     IF NOT better_rate:
       current_rate_price = current_pricing.get_price(lock.note_rate)
       IF current_rate_price >= lock.net_price + 0.25:  -- At least 25 bps better
         better_price = TRUE

  4. IF better_rate OR better_price:
     -- Apply float down (typically blended)
     IF float_down_type = 'FULL':
       new_rate = current_rate
       new_price = current_price
     ELSE IF float_down_type = 'SPLIT':
       new_rate = (lock.note_rate + current_rate) / 2
       new_price = (lock.net_price + current_price) / 2

     UPDATE lock:
       SET float_down_exercised = TRUE
       SET float_down_date = CURRENT_TIMESTAMP
       SET note_rate = new_rate
       SET net_price = new_price

  5. PUBLISH event: 'rate.float_down'
```

---

## 4. Best Execution Rules

### 4.1 Best Execution Algorithm

```
ALGORITHM: BEST_EXECUTION_ANALYSIS
INPUT: scenario, target_type, lock_period, constraints

STEPS:
  1. GET eligible_products:
     FOR EACH product IN all_products:
       IF check_eligibility(scenario, product) = ELIGIBLE:
         eligible_products.append(product)

  2. FOR EACH product IN eligible_products:
     FOR EACH investor IN product.investors:
       IF investor.status = 'ACTIVE':

         pricing = calculate_full_pricing(
           scenario,
           product,
           investor,
           lock_period
         )

         option = {
           investor: investor,
           product: product,
           rates: []
         }

         FOR EACH rate IN pricing.available_rates:
           option.rates.append({
             note_rate: rate,
             base_price: pricing.base_price[rate],
             adjustments: pricing.adjustments,
             net_price: pricing.net_price[rate],
             margin: pricing.margin,
             final_price: pricing.final_price[rate],
             monthly_payment: calculate_payment(scenario.loan_amount, rate, product.term_months),
             total_interest: calculate_total_interest(...)
           })

         all_options.append(option)

  3. RANK options:
     IF target_type = 'BEST_PRICE':
       -- Rank by final_price descending (highest = best)
       SORT all_options BY final_price DESC

     ELSE IF target_type = 'TARGET_RATE':
       -- Filter to target rate, rank by price
       filtered = all_options.WHERE(note_rate = target_rate)
       SORT filtered BY final_price DESC

     ELSE IF target_type = 'PAR_PRICING':
       -- Find closest to par (100.000)
       SORT all_options BY ABS(final_price - 100) ASC

     ELSE IF target_type = 'TARGET_PAYMENT':
       -- Find options meeting payment target
       filtered = all_options.WHERE(monthly_payment <= target_payment)
       SORT filtered BY final_price DESC

  4. GENERATE recommendations:
     recommended = all_options[0]

     -- Flag if recommendation differs from common choice
     IF recommended.investor != most_used_investor:
       flag = 'DIFFERENT_FROM_DEFAULT'

     -- Calculate variance
     price_variance = all_options[0].final_price - all_options[-1].final_price

OUTPUT: {
  recommended_option,
  all_options,
  ineligible_options,
  price_variance,
  analysis_metadata
}
```

### 4.2 Best Execution Factors

```
RULE: BEST_EXECUTION_SCORING
WHEN:
  calculating best_execution
THEN:
  FOR EACH option:
    score = 0

    -- Price score (60% weight)
    price_score = (option.final_price - min_price) / (max_price - min_price) * 100
    score += price_score * 0.60

    -- Execution certainty (20% weight)
    IF investor.historical_fallout_rate < 0.05:
      certainty_score = 100
    ELSE IF investor.historical_fallout_rate < 0.10:
      certainty_score = 80
    ELSE:
      certainty_score = 60
    score += certainty_score * 0.20

    -- Funding speed (10% weight)
    IF investor.avg_funding_days <= 2:
      speed_score = 100
    ELSE IF investor.avg_funding_days <= 3:
      speed_score = 80
    ELSE:
      speed_score = 60
    score += speed_score * 0.10

    -- SRP value (10% weight)
    srp_score = (option.srp - min_srp) / (max_srp - min_srp) * 100
    score += srp_score * 0.10

    option.composite_score = score
```

---

## 5. Scenario Change Rules

### 5.1 Lock Scenario Change Handling

```
RULE: SCENARIO_CHANGE_IMPACT
WHEN:
  locked_loan.scenario_changed = TRUE
THEN:
  1. IDENTIFY changed_fields:
     FOR EACH field IN pricing_relevant_fields:
       IF current_value != locked_value:
         changes.append({field, old: locked_value, new: current_value})

  2. CLASSIFY change_severity:
     critical_changes = ['loan_amount', 'property_value', 'ltv', 'credit_score',
                        'property_type', 'occupancy_type', 'loan_purpose']

     FOR change IN changes:
       IF change.field IN critical_changes:
         severity = 'CRITICAL'
         reprice_required = TRUE
       ELSE:
         severity = 'MINOR'

  3. IF reprice_required:
     -- Calculate new pricing
     new_pricing = calculate_full_pricing(current_scenario, locked_product, locked_investor)

     -- Compare to locked pricing
     price_difference = locked_price - new_pricing.net_price

     IF price_difference > 0.25:  -- More than 25 bps worse
       action = 'LOCK_REQUIRES_RENEGOTIATION'
       NOTIFY lock_desk
     ELSE IF price_difference > 0:
       action = 'PRICE_HIT_APPLIES'
       -- May apply the hit or absorb based on policy
     ELSE:
       action = 'NO_ACTION'  -- Price improved or same

  4. TOLERANCE rules:
     -- Loan amount tolerance
     IF ABS(loan_amount_change) / original_loan_amount <= 0.005:
       -- Within 0.5%, no reprice
       SKIP reprice

     -- Property value tolerance (appraisal came in different)
     IF property_value_change < 0:
       -- Value came in lower
       new_ltv = loan_amount / new_property_value
       IF new_ltv > locked_ltv + 5:
         REQUIRE reprice
       ELSE:
         APPLY ltv_adjustment_only

  5. LOG change_event for audit
```

### 5.2 Credit Score Change Rules

```
RULE: CREDIT_SCORE_CHANGE
WHEN:
  credit_score_at_lock != credit_score_at_closing
THEN:
  1. DETERMINE variance:
     score_change = credit_score_at_closing - credit_score_at_lock

  2. IF score_change >= 20:
     -- Score improved significantly
     IF within_rescoring_window:
       OPTION: Re-pull credit and reprice at better score
     ELSE:
       -- Cannot benefit from improvement after lock

  3. IF score_change <= -20:
     -- Score dropped significantly
     REQUIRE: reprice at lower score

     -- Check if still eligible
     IF new_score < product.min_credit_score:
       DENY: loan ineligible
       REQUIRE: product_change OR loan_denial

  4. IF ABS(score_change) < 20:
     -- Within tolerance, use locked score
     PROCEED with locked pricing
```

---

## 6. Compliance Rules

### 6.1 ATR/QM Rules

```
RULE: ATR_QM_COMPLIANCE
WHEN:
  pricing_loan
THEN:
  1. CALCULATE points_and_fees:
     total_points_fees = origination_fee + discount_points +
                        broker_compensation + third_party_fees_to_lender

     IF loan_amount >= 100,000:
       qm_threshold = loan_amount * 0.03
     ELSE:
       qm_threshold = 3,000  -- Or applicable threshold

  2. IF total_points_fees > qm_threshold:
     qm_status = 'NON_QM'
     WARN: "Points and fees exceed QM threshold"

  3. VERIFY dti_limit:
     IF product_is_qm = TRUE:
       IF dti > 43:
         REQUIRE: AUS_approval OR appendix_q_residual_income

  4. VERIFY documentation:
     IF product_is_qm = TRUE:
       REQUIRE: income_verified = TRUE
       REQUIRE: assets_verified = TRUE
       REQUIRE: employment_verified = TRUE
```

### 6.2 Fair Lending Compliance

```
RULE: FAIR_LENDING_PRICING
WHEN:
  finalizing_pricing
THEN:
  1. VERIFY consistent_pricing:
     -- All adjustments must be from documented matrices
     FOR EACH adjustment IN applied_adjustments:
       REQUIRE: adjustment.source IN approved_adjustment_sources
       REQUIRE: adjustment.effective_date <= CURRENT_DATE

  2. VERIFY no_discretionary_pricing:
     -- Margin must be within configured bounds
     REQUIRE: applied_margin >= margin_config.min_margin
     REQUIRE: applied_margin <= margin_config.max_margin

  3. LOG pricing_decision:
     -- Full audit trail required
     CREATE pricing_audit_record WITH:
       all_inputs,
       all_adjustments_considered,
       all_adjustments_applied,
       final_pricing,
       timestamp,
       user

  4. MONITOR for_patterns:
     -- Aggregate reporting for fair lending analysis
     -- Flagged for review if pricing varies by protected class
```

### 6.3 Compensation Disclosure Rules

```
RULE: COMPENSATION_DISCLOSURE
WHEN:
  generating_loan_estimate OR closing_disclosure
THEN:
  1. CALCULATE disclosed_compensation:
     IF comp_type = 'BORROWER_PAID':
       disclosed_points = origination_charge / loan_amount * 100
       disclosed_lender_credit = rebate_credit

     ELSE IF comp_type = 'LENDER_PAID':
       disclosed_points = 0
       disclosed_lender_credit = 0
       -- LO comp embedded in rate

  2. VERIFY trid_compliance:
     -- Points disclosed in Section A
     -- Lender credits in Section J
     -- Must reconcile with pricing

  3. TRACK compensation_changes:
     IF le_issued = TRUE:
       -- Check for valid change circumstance
       IF NOT valid_change_circumstance:
         RESTRICT: pricing_changes that increase cost
```

---

## 7. Exception Rules

### 7.1 Pricing Exceptions

```
RULE: PRICING_EXCEPTION_HANDLING
WHEN:
  exception_request RECEIVED
THEN:
  1. CLASSIFY exception_type:
     IF request.type = 'MARGIN_REDUCTION':
       REQUIRE: approval_level = 'BRANCH_MANAGER'
       max_reduction = 0.250  -- 25 bps

     ELSE IF request.type = 'LLPA_WAIVER':
       REQUIRE: approval_level = 'SECONDARY_MANAGER'
       REQUIRE: compensating_factors documented

     ELSE IF request.type = 'RATE_MATCH':
       REQUIRE: competitor_quote documented
       REQUIRE: approval_level = 'BRANCH_MANAGER'

  2. VALIDATE exception_limits:
     -- Count exceptions for this LO
     monthly_exceptions = COUNT exceptions
       WHERE loan_officer = request.lo
       AND exception_date >= FIRST_DAY_OF_MONTH

     IF monthly_exceptions >= exception_limit:
       ESCALATE to regional_manager

  3. IF approved:
     CREATE exception_record
     APPLY exception_adjustment
     FLAG loan for QC review

  4. REPORT:
     -- All exceptions reported for fair lending monitoring
```

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | System Architect | Initial specification |
