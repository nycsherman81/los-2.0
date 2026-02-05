# Module 03: Loan Product & Pricing Engine - API Contract

## Document Control
- **Version**: 1.0.0
- **Last Updated**: 2025-01-15
- **Owner**: Product & Pricing Team
- **API Style**: REST with JSON
- **Base URL**: `/api/v1/pricing`

---

## API Overview

The Pricing Engine API provides endpoints for:
- Product configuration and eligibility
- Rate sheet management
- Loan pricing calculations
- Rate lock lifecycle management
- Best execution analysis
- Investor product mapping

### Authentication

All endpoints require authentication via Bearer token (JWT).

```
Authorization: Bearer <access_token>
```

### Rate Limiting

| Endpoint Category | Rate Limit |
|-------------------|------------|
| Pricing calculations | 100 requests/minute |
| Lock operations | 30 requests/minute |
| Admin operations | 20 requests/minute |
| Read operations | 200 requests/minute |

### Common Headers

```
Content-Type: application/json
Accept: application/json
X-Request-ID: <uuid>
X-Correlation-ID: <uuid>
```

---

## 1. Product Management APIs

### 1.1 List Products

Retrieve available loan products with filtering.

```
GET /api/v1/pricing/products
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| category | string | No | Filter by category (CONVENTIONAL, NON_QM, JUMBO) |
| type | string | No | Filter by product type |
| status | string | No | Filter by status (default: ACTIVE) |
| investor_id | uuid | No | Filter by investor eligibility |
| fannie_eligible | boolean | No | Filter Fannie-eligible products |
| freddie_eligible | boolean | No | Filter Freddie-eligible products |
| page | integer | No | Page number (default: 1) |
| per_page | integer | No | Items per page (default: 50, max: 200) |
| sort | string | No | Sort field (default: product_name) |
| order | string | No | Sort order (asc/desc, default: asc) |

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "products": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440001",
        "product_code": "CONV30FIX",
        "product_name": "Conventional 30-Year Fixed",
        "display_name": "30-Year Fixed",
        "product_category": "CONVENTIONAL",
        "product_type": "CONFORMING",
        "rate_type": "FIXED",
        "amortization_types": ["FIXED"],
        "term_months": [360],
        "min_loan_amount": 50000.00,
        "max_loan_amount": 766550.00,
        "max_ltv": 97.000,
        "max_cltv": 97.000,
        "min_credit_score": 620,
        "max_dti_back": 50.00,
        "property_types_allowed": ["SFR", "CONDO", "TOWNHOUSE", "PUD", "2_UNIT", "3_UNIT", "4_UNIT"],
        "occupancy_types_allowed": ["PRIMARY", "SECONDARY", "INVESTMENT"],
        "loan_purpose_allowed": ["PURCHASE", "RATE_TERM_REFINANCE", "CASH_OUT_REFINANCE"],
        "fannie_eligible": true,
        "freddie_eligible": true,
        "status": "ACTIVE",
        "effective_date": "2025-01-01",
        "created_at": "2024-12-01T10:00:00Z",
        "updated_at": "2025-01-10T15:30:00Z"
      },
      {
        "id": "550e8400-e29b-41d4-a716-446655440002",
        "product_code": "NONQM_BS24",
        "product_name": "Bank Statement 24-Month",
        "display_name": "Bank Statement (24mo)",
        "product_category": "NON_QM",
        "product_type": "BANK_STATEMENT",
        "rate_type": "FIXED",
        "amortization_types": ["FIXED", "ARM_5_1"],
        "term_months": [360, 300, 180],
        "min_loan_amount": 150000.00,
        "max_loan_amount": 3000000.00,
        "max_ltv": 85.000,
        "max_cltv": 85.000,
        "min_credit_score": 660,
        "max_dti_back": 50.00,
        "non_qm_doc_types": ["BANK_STATEMENT_24MO"],
        "bank_statement_months_required": 24,
        "property_types_allowed": ["SFR", "CONDO", "TOWNHOUSE", "PUD", "2_UNIT"],
        "occupancy_types_allowed": ["PRIMARY", "SECONDARY", "INVESTMENT"],
        "allows_foreign_national": true,
        "status": "ACTIVE",
        "effective_date": "2025-01-01"
      }
    ],
    "pagination": {
      "current_page": 1,
      "per_page": 50,
      "total_pages": 3,
      "total_count": 127
    }
  }
}
```

### 1.2 Get Product Details

Retrieve complete product configuration including eligibility rules.

```
GET /api/v1/pricing/products/{product_id}
```

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| product_id | uuid | Yes | Product identifier |

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| include_rules | boolean | No | Include eligibility rules (default: false) |
| include_investors | boolean | No | Include investor mappings (default: false) |
| include_adjustments | boolean | No | Include applicable adjustments (default: false) |

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "product": {
      "id": "550e8400-e29b-41d4-a716-446655440002",
      "product_code": "NONQM_BS24",
      "product_name": "Bank Statement 24-Month",
      "display_name": "Bank Statement (24mo)",
      "description": "Non-QM product for self-employed borrowers using 24 months of bank statements for income qualification",
      "product_category": "NON_QM",
      "product_type": "BANK_STATEMENT",
      "rate_type": "FIXED",
      "amortization_types": ["FIXED", "ARM_5_1"],
      "term_months": [360, 300, 180],
      "interest_only_allowed": true,
      "interest_only_term_months": 120,
      "min_loan_amount": 150000.00,
      "max_loan_amount": 3000000.00,
      "conforming_limit_applies": false,
      "max_ltv": 85.000,
      "max_cltv": 85.000,
      "min_credit_score": 660,
      "max_dti_back": 50.00,
      "max_dti_with_compensating_factors": 55.00,
      "property_types_allowed": ["SFR", "CONDO", "TOWNHOUSE", "PUD", "2_UNIT"],
      "occupancy_types_allowed": ["PRIMARY", "SECONDARY", "INVESTMENT"],
      "loan_purpose_allowed": ["PURCHASE", "RATE_TERM_REFINANCE", "CASH_OUT_REFINANCE"],
      "allowed_states": null,
      "excluded_states": ["NY", "NJ"],
      "non_qm_doc_types": ["BANK_STATEMENT_24MO"],
      "bank_statement_months_required": 24,
      "documentation_level": "ALTERNATIVE",
      "allows_non_warrantable_condo": true,
      "allows_foreign_national": true,
      "allows_itin": true,
      "min_reserves_months": 6,
      "min_reserves_months_investment": 12,
      "prepayment_penalty_allowed": true,
      "prepayment_penalty_terms": {
        "options": [
          {"term_months": 0, "type": "NONE"},
          {"term_months": 12, "type": "SOFT", "penalty_percent": 2.0},
          {"term_months": 24, "type": "SOFT", "penalty_percent": 2.0},
          {"term_months": 36, "type": "HARD", "penalty_percent": 3.0}
        ]
      },
      "mi_required": false,
      "eligible_for_best_execution": true,
      "pricing_tier": "STANDARD",
      "status": "ACTIVE",
      "effective_date": "2025-01-01",
      "expiration_date": null,
      "version": 3
    },
    "eligibility_rules": [
      {
        "id": "rule-uuid-001",
        "rule_code": "BS24_MAX_LTV_INVESTMENT",
        "rule_name": "Investment Property Max LTV",
        "rule_type": "RESTRICTION",
        "priority": 10,
        "conditions": {
          "operator": "AND",
          "conditions": [
            {"field": "occupancy_type", "operator": "==", "value": "INVESTMENT"}
          ]
        },
        "action_type": "APPLY_RESTRICTION",
        "override_field": "max_ltv",
        "override_value": 75.000,
        "is_active": true
      },
      {
        "id": "rule-uuid-002",
        "rule_code": "BS24_MIN_FICO_HIGH_LTV",
        "rule_name": "High LTV Minimum FICO",
        "rule_type": "REQUIREMENT",
        "priority": 20,
        "conditions": {
          "operator": "AND",
          "conditions": [
            {"field": "ltv", "operator": ">", "value": 75}
          ]
        },
        "action_type": "REQUIRE_CONDITION",
        "override_field": "min_credit_score",
        "override_value": 700,
        "action_message": "LTV > 75% requires minimum 700 credit score",
        "is_active": true
      }
    ],
    "investor_mappings": [
      {
        "investor_id": "inv-uuid-001",
        "investor_name": "ABC Capital",
        "investor_product_code": "BSTMT-24-P",
        "status": "ACTIVE",
        "min_lock_days": 30,
        "max_lock_days": 60
      }
    ]
  }
}
```

### 1.3 Create Product

Create a new loan product configuration.

```
POST /api/v1/pricing/products
```

**Required Permission:** `pricing:products:create`

**Request Body:**

```json
{
  "product_code": "NONQM_DSCR",
  "product_name": "DSCR Investment Property",
  "display_name": "DSCR Investor",
  "description": "Investment property loans qualified based on property cash flow (DSCR)",
  "product_category": "NON_QM",
  "product_type": "DSCR",
  "loan_purpose_allowed": ["PURCHASE", "RATE_TERM_REFINANCE", "CASH_OUT_REFINANCE"],
  "amortization_types": ["FIXED", "ARM_5_1", "ARM_7_1", "INTEREST_ONLY"],
  "term_months": [360, 300],
  "interest_only_allowed": true,
  "interest_only_term_months": 120,
  "rate_type": "FIXED",
  "min_loan_amount": 100000.00,
  "max_loan_amount": 2500000.00,
  "conforming_limit_applies": false,
  "max_ltv": 80.000,
  "max_cltv": 80.000,
  "min_credit_score": 640,
  "max_dti_back": 50.00,
  "property_types_allowed": ["SFR", "CONDO", "TOWNHOUSE", "PUD", "2_UNIT", "3_UNIT", "4_UNIT"],
  "occupancy_types_allowed": ["INVESTMENT"],
  "excluded_states": ["NY"],
  "non_qm_doc_types": ["DSCR_ONLY"],
  "min_dscr": 1.000,
  "documentation_level": "ALTERNATIVE",
  "allows_non_warrantable_condo": true,
  "min_reserves_months": 6,
  "prepayment_penalty_allowed": true,
  "prepayment_penalty_terms": {
    "options": [
      {"term_months": 0, "type": "NONE"},
      {"term_months": 36, "type": "SOFT", "penalty_percent": 3.0},
      {"term_months": 60, "type": "HARD", "penalty_percent": 5.0}
    ]
  },
  "mi_required": false,
  "eligible_for_best_execution": true,
  "effective_date": "2025-02-01"
}
```

**Response: 201 Created**

```json
{
  "success": true,
  "data": {
    "product": {
      "id": "550e8400-e29b-41d4-a716-446655440099",
      "product_code": "NONQM_DSCR",
      "product_name": "DSCR Investment Property",
      "status": "ACTIVE",
      "effective_date": "2025-02-01",
      "created_at": "2025-01-15T14:30:00Z",
      "created_by": "user-uuid-001"
    }
  },
  "message": "Product created successfully"
}
```

### 1.4 Update Product

Update an existing product configuration.

```
PUT /api/v1/pricing/products/{product_id}
```

**Required Permission:** `pricing:products:update`

**Request Body:** Same structure as Create, only include fields to update.

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "product": {
      "id": "550e8400-e29b-41d4-a716-446655440099",
      "product_code": "NONQM_DSCR",
      "version": 2,
      "updated_at": "2025-01-15T16:45:00Z",
      "updated_by": "user-uuid-001"
    }
  },
  "message": "Product updated successfully"
}
```

### 1.5 Manage Product Eligibility Rules

```
POST /api/v1/pricing/products/{product_id}/rules
PUT /api/v1/pricing/products/{product_id}/rules/{rule_id}
DELETE /api/v1/pricing/products/{product_id}/rules/{rule_id}
```

**Request Body (POST/PUT):**

```json
{
  "rule_code": "DSCR_MIN_RATIO_HIGH_LTV",
  "rule_name": "Minimum DSCR for High LTV",
  "rule_description": "Require 1.25 DSCR when LTV exceeds 70%",
  "rule_type": "REQUIREMENT",
  "priority": 10,
  "conditions": {
    "operator": "AND",
    "conditions": [
      {"field": "ltv", "operator": ">", "value": 70}
    ]
  },
  "action_type": "REQUIRE_CONDITION",
  "override_field": "min_dscr",
  "override_value": 1.250,
  "action_message": "LTV exceeds 70%, minimum DSCR of 1.25 required",
  "required_documents": ["LEASE_AGREEMENT", "DSCR_WORKSHEET"],
  "effective_date": "2025-02-01"
}
```

---

## 2. Eligibility Check API

### 2.1 Check Loan Eligibility

Determine which products a loan scenario qualifies for.

```
POST /api/v1/pricing/eligibility/check
```

**Request Body:**

```json
{
  "scenario": {
    "loan_amount": 650000.00,
    "property_value": 800000.00,
    "ltv": 81.25,
    "cltv": 81.25,
    "credit_score": 720,
    "dti_front": 28.00,
    "dti_back": 43.50,
    "property_type": "SFR",
    "occupancy_type": "PRIMARY",
    "loan_purpose": "PURCHASE",
    "state": "CA",
    "county": "Los Angeles",
    "units": 1,
    "first_time_buyer": true,
    "citizenship_status": "US_CITIZEN",
    "amortization_type": "FIXED",
    "term_months": 360,
    "self_employed": false
  },
  "filters": {
    "product_categories": ["CONVENTIONAL"],
    "investor_ids": ["inv-uuid-001", "inv-uuid-002"],
    "include_non_qm": false
  },
  "options": {
    "include_ineligible_reasons": true,
    "include_close_misses": true,
    "max_results": 20
  }
}
```

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "scenario_id": "elig-uuid-001",
    "checked_at": "2025-01-15T14:30:00Z",
    "scenario_summary": {
      "loan_amount": 650000.00,
      "ltv": 81.25,
      "credit_score": 720,
      "dti": 43.50
    },
    "eligible_products": [
      {
        "product_id": "prod-uuid-001",
        "product_code": "CONV30FIX",
        "product_name": "Conventional 30-Year Fixed",
        "product_category": "CONVENTIONAL",
        "eligibility_status": "ELIGIBLE",
        "eligible_investors": [
          {
            "investor_id": "inv-uuid-001",
            "investor_name": "Fannie Mae",
            "investor_product_code": "FN30FX"
          },
          {
            "investor_id": "inv-uuid-002",
            "investor_name": "Freddie Mac",
            "investor_product_code": "FR30FX"
          }
        ],
        "applied_restrictions": [
          {
            "rule_code": "CONV_HIGH_LTV_MI",
            "description": "PMI required for LTV > 80%",
            "applied_value": "MI_REQUIRED"
          }
        ],
        "warnings": [
          {
            "code": "CLOSE_TO_DTI_LIMIT",
            "message": "DTI of 43.50% is within 2% of maximum 45%"
          }
        ]
      },
      {
        "product_id": "prod-uuid-002",
        "product_code": "CONV30FIX_HB",
        "product_name": "High Balance 30-Year Fixed",
        "product_category": "CONVENTIONAL",
        "eligibility_status": "ELIGIBLE",
        "eligible_investors": [
          {
            "investor_id": "inv-uuid-001",
            "investor_name": "Fannie Mae"
          }
        ]
      }
    ],
    "ineligible_products": [
      {
        "product_id": "prod-uuid-010",
        "product_code": "CONV30FIX_INV",
        "product_name": "Conventional 30 Investor",
        "product_category": "CONVENTIONAL",
        "eligibility_status": "INELIGIBLE",
        "ineligibility_reasons": [
          {
            "rule_code": "OCCUPANCY_MISMATCH",
            "field": "occupancy_type",
            "required": "INVESTMENT",
            "actual": "PRIMARY",
            "message": "Product is for investment properties only"
          }
        ]
      },
      {
        "product_id": "prod-uuid-020",
        "product_code": "JUMBO30FIX",
        "product_name": "Jumbo 30-Year Fixed",
        "eligibility_status": "INELIGIBLE",
        "ineligibility_reasons": [
          {
            "rule_code": "LOAN_AMOUNT_BELOW_MIN",
            "field": "loan_amount",
            "required_min": 766551,
            "actual": 650000,
            "message": "Loan amount below jumbo minimum"
          }
        ]
      }
    ],
    "close_misses": [
      {
        "product_id": "prod-uuid-030",
        "product_code": "CONV30FIX_LOWLTV",
        "product_name": "Conventional 30 Low LTV",
        "miss_details": {
          "field": "ltv",
          "required_max": 80.00,
          "actual": 81.25,
          "gap": 1.25,
          "suggestion": "Additional $10,000 down payment would qualify"
        }
      }
    ],
    "summary": {
      "total_products_checked": 45,
      "eligible_count": 12,
      "ineligible_count": 33,
      "close_miss_count": 3
    }
  }
}
```

---

## 3. Pricing APIs

### 3.1 Price Loan Scenario

Get rate/price options for a loan scenario.

```
POST /api/v1/pricing/price
```

**Request Body:**

```json
{
  "loan_id": "loan-uuid-001",
  "scenario": {
    "loan_amount": 500000.00,
    "property_value": 625000.00,
    "ltv": 80.00,
    "cltv": 80.00,
    "credit_score": 740,
    "dti_front": 26.00,
    "dti_back": 38.50,
    "property_type": "SFR",
    "occupancy_type": "PRIMARY",
    "loan_purpose": "PURCHASE",
    "state": "CA",
    "county": "Los Angeles",
    "county_fips": "06037",
    "units": 1,
    "amortization_type": "FIXED",
    "term_months": 360,
    "escrow_waiver": false,
    "subordinate_financing": false,
    "first_time_buyer": true,
    "self_employed": false
  },
  "options": {
    "lock_periods": [30, 45, 60],
    "investor_ids": null,
    "product_ids": ["prod-uuid-001"],
    "include_adjustments_detail": true,
    "rate_range": {
      "min_rate": 6.000,
      "max_rate": 7.500
    },
    "price_type": "BEST_EFFORT"
  }
}
```

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "pricing_id": "price-uuid-001",
    "priced_at": "2025-01-15T14:35:22Z",
    "expires_at": "2025-01-15T14:50:22Z",
    "scenario_summary": {
      "loan_amount": 500000.00,
      "ltv": 80.00,
      "credit_score": 740,
      "property_type": "SFR",
      "occupancy": "PRIMARY",
      "loan_purpose": "PURCHASE"
    },
    "rate_sheet_info": {
      "rate_sheet_id": "rs-uuid-001",
      "effective_date": "2025-01-15",
      "effective_time": "08:00:00-05:00",
      "market_date": "2025-01-15"
    },
    "pricing_results": [
      {
        "investor_id": "inv-uuid-001",
        "investor_name": "Fannie Mae",
        "product_id": "prod-uuid-001",
        "product_code": "CONV30FIX",
        "product_name": "Conventional 30-Year Fixed",
        "rates": [
          {
            "note_rate": 6.625,
            "apr": 6.789,
            "prices": {
              "30_day": {
                "base_price": 101.500,
                "adjustments": [
                  {
                    "code": "LLPA_LTV_FICO",
                    "name": "LTV/FICO Adjustment",
                    "category": "LLPA",
                    "value": -0.250,
                    "conditions": {"ltv": "75.01-80", "fico": "740-759"}
                  },
                  {
                    "code": "LLPA_LOAN_PURPOSE",
                    "name": "Purchase Adjustment",
                    "category": "LLPA",
                    "value": 0.000
                  }
                ],
                "total_adjustments": -0.250,
                "net_price": 101.250,
                "lender_margin": 1.125,
                "final_price": 100.125,
                "rebate_credit": 62.50,
                "monthly_pi": 3199.72,
                "is_par": false
              },
              "45_day": {
                "base_price": 101.375,
                "total_adjustments": -0.250,
                "net_price": 101.125,
                "lender_margin": 1.125,
                "final_price": 100.000,
                "rebate_credit": 0.00,
                "monthly_pi": 3199.72,
                "is_par": true
              },
              "60_day": {
                "base_price": 101.250,
                "total_adjustments": -0.250,
                "net_price": 101.000,
                "lender_margin": 1.125,
                "final_price": 99.875,
                "points_cost": 625.00,
                "monthly_pi": 3199.72,
                "is_par": false
              }
            }
          },
          {
            "note_rate": 6.750,
            "apr": 6.902,
            "prices": {
              "30_day": {
                "base_price": 102.000,
                "total_adjustments": -0.250,
                "net_price": 101.750,
                "lender_margin": 1.125,
                "final_price": 100.625,
                "rebate_credit": 3125.00,
                "monthly_pi": 3243.12,
                "is_par": false
              }
            }
          },
          {
            "note_rate": 6.875,
            "apr": 7.015,
            "prices": {
              "30_day": {
                "base_price": 102.500,
                "total_adjustments": -0.250,
                "net_price": 102.250,
                "lender_margin": 1.125,
                "final_price": 101.125,
                "rebate_credit": 5625.00,
                "monthly_pi": 3286.87,
                "is_par": false
              }
            }
          }
        ]
      }
    ],
    "adjustments_summary": {
      "total_adjustment_count": 2,
      "total_adjustment_value": -0.250,
      "adjustment_categories": {
        "LLPA": -0.250,
        "MARKET": 0.000,
        "FEATURE": 0.000
      }
    }
  }
}
```

### 3.2 Get Par Rate

Find the par rate (zero points/rebate) for a scenario.

```
POST /api/v1/pricing/par-rate
```

**Request Body:**

```json
{
  "scenario": {
    "loan_amount": 500000.00,
    "ltv": 80.00,
    "credit_score": 740,
    "property_type": "SFR",
    "occupancy_type": "PRIMARY",
    "loan_purpose": "PURCHASE",
    "state": "CA",
    "county_fips": "06037",
    "amortization_type": "FIXED",
    "term_months": 360
  },
  "options": {
    "lock_period": 30,
    "investor_id": "inv-uuid-001",
    "product_id": "prod-uuid-001"
  }
}
```

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "par_rate": 6.750,
    "closest_above_par": {
      "rate": 6.625,
      "price": 99.875,
      "cost": 625.00
    },
    "closest_below_par": {
      "rate": 6.875,
      "price": 100.250,
      "rebate": 1250.00
    },
    "lock_period": 30,
    "calculated_at": "2025-01-15T14:40:00Z"
  }
}
```

---

## 4. Rate Lock Management APIs

### 4.1 Request Rate Lock

Submit a rate lock request.

```
POST /api/v1/pricing/locks
```

**Required Permission:** `pricing:locks:create`

**Request Body:**

```json
{
  "loan_id": "loan-uuid-001",
  "investor_id": "inv-uuid-001",
  "product_id": "prod-uuid-001",
  "pricing_id": "price-uuid-001",
  "note_rate": 6.750,
  "lock_period_days": 30,
  "scenario": {
    "loan_amount": 500000.00,
    "property_value": 625000.00,
    "ltv": 80.00,
    "cltv": 80.00,
    "credit_score": 740,
    "dti_back": 38.50,
    "property_type": "SFR",
    "occupancy_type": "PRIMARY",
    "loan_purpose": "PURCHASE",
    "state": "CA",
    "county": "Los Angeles",
    "units": 1
  },
  "options": {
    "float_down_option": true,
    "prepayment_penalty_term": 0
  },
  "notes": "Borrower requested lock today due to rate volatility"
}
```

**Response: 201 Created**

```json
{
  "success": true,
  "data": {
    "lock": {
      "id": "lock-uuid-001",
      "lock_number": "LK2501150001",
      "loan_id": "loan-uuid-001",
      "status": "PENDING",
      "note_rate": 6.750,
      "lock_period_days": 30,
      "lock_request_date": "2025-01-15T14:45:00Z",
      "lock_expiration_date": "2025-02-14",
      "base_price": 102.000,
      "total_adjustments": -0.250,
      "net_price": 101.750,
      "lender_margin": 1.125,
      "final_investor_price": 100.625,
      "float_down_eligible": true,
      "adjustments_applied": [
        {
          "code": "LLPA_LTV_FICO",
          "name": "LTV/FICO Adjustment",
          "value": -0.250
        }
      ],
      "requires_confirmation": true,
      "confirmation_deadline": "2025-01-15T16:00:00Z"
    }
  },
  "message": "Rate lock request submitted successfully"
}
```

### 4.2 Confirm Rate Lock

Confirm a pending rate lock (typically by lock desk).

```
POST /api/v1/pricing/locks/{lock_id}/confirm
```

**Required Permission:** `pricing:locks:confirm`

**Request Body:**

```json
{
  "confirmation_number": "FN-2025011500123",
  "commitment_number": "FNMA-COMMIT-001",
  "notes": "Lock confirmed per investor"
}
```

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "lock": {
      "id": "lock-uuid-001",
      "lock_number": "LK2501150001",
      "status": "CONFIRMED",
      "lock_date": "2025-01-15T15:00:00Z",
      "lock_confirmation_number": "FN-2025011500123",
      "commitment_number": "FNMA-COMMIT-001",
      "confirmed_by": "user-uuid-002"
    }
  },
  "message": "Rate lock confirmed successfully"
}
```

### 4.3 Get Lock Details

Retrieve complete lock information.

```
GET /api/v1/pricing/locks/{lock_id}
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| include_history | boolean | No | Include lock history (default: false) |
| include_extensions | boolean | No | Include extension records (default: false) |

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "lock": {
      "id": "lock-uuid-001",
      "lock_number": "LK2501150001",
      "lock_confirmation_number": "FN-2025011500123",
      "loan_id": "loan-uuid-001",
      "investor": {
        "id": "inv-uuid-001",
        "name": "Fannie Mae",
        "investor_product_code": "FN30FX"
      },
      "product": {
        "id": "prod-uuid-001",
        "code": "CONV30FIX",
        "name": "Conventional 30-Year Fixed"
      },
      "lock_type": "INITIAL",
      "status": "CONFIRMED",
      "note_rate": 6.750,
      "lock_period_days": 30,
      "lock_request_date": "2025-01-15T14:45:00Z",
      "lock_date": "2025-01-15T15:00:00Z",
      "lock_expiration_date": "2025-02-14",
      "original_expiration_date": "2025-02-14",
      "days_remaining": 29,
      "pricing": {
        "base_price": 102.000,
        "total_adjustments": -0.250,
        "net_price": 101.750,
        "lender_margin": 1.125,
        "final_investor_price": 100.625,
        "srp_amount": 0.000
      },
      "lock_scenario": {
        "loan_amount": 500000.00,
        "ltv": 80.00,
        "credit_score": 740,
        "property_type": "SFR",
        "occupancy_type": "PRIMARY"
      },
      "adjustments_applied": [
        {
          "adjustment_id": "adj-uuid-001",
          "code": "LLPA_LTV_FICO",
          "name": "LTV/FICO Adjustment",
          "category": "LLPA",
          "value": -0.250
        }
      ],
      "extensions_count": 0,
      "total_extension_days": 0,
      "float_down_eligible": true,
      "float_down_exercised": false,
      "commitment_number": "FNMA-COMMIT-001",
      "commitment_date": "2025-01-15",
      "commitment_expiration": "2025-02-28",
      "requested_by": {
        "id": "user-uuid-001",
        "name": "John Originator"
      },
      "confirmed_by": {
        "id": "user-uuid-002",
        "name": "Sarah LockDesk"
      },
      "created_at": "2025-01-15T14:45:00Z",
      "updated_at": "2025-01-15T15:00:00Z"
    },
    "history": [
      {
        "event_type": "CREATED",
        "event_timestamp": "2025-01-15T14:45:00Z",
        "new_status": "PENDING",
        "performed_by": "John Originator"
      },
      {
        "event_type": "CONFIRMED",
        "event_timestamp": "2025-01-15T15:00:00Z",
        "previous_status": "PENDING",
        "new_status": "CONFIRMED",
        "performed_by": "Sarah LockDesk"
      }
    ]
  }
}
```

### 4.4 List Locks

Query rate locks with filtering.

```
GET /api/v1/pricing/locks
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| loan_id | uuid | No | Filter by loan |
| status | string | No | Filter by status (comma-separated for multiple) |
| investor_id | uuid | No | Filter by investor |
| expiring_within_days | integer | No | Filter locks expiring within N days |
| lock_date_from | date | No | Filter by lock date range start |
| lock_date_to | date | No | Filter by lock date range end |
| requested_by | uuid | No | Filter by requestor |
| page | integer | No | Page number |
| per_page | integer | No | Items per page |

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "locks": [
      {
        "id": "lock-uuid-001",
        "lock_number": "LK2501150001",
        "loan_id": "loan-uuid-001",
        "borrower_name": "John Smith",
        "investor_name": "Fannie Mae",
        "product_name": "Conventional 30-Year Fixed",
        "status": "CONFIRMED",
        "note_rate": 6.750,
        "net_price": 101.750,
        "lock_expiration_date": "2025-02-14",
        "days_remaining": 29
      }
    ],
    "pagination": {
      "current_page": 1,
      "per_page": 50,
      "total_pages": 5,
      "total_count": 234
    },
    "summary": {
      "total_locked_amount": 125000000.00,
      "expiring_7_days": 12,
      "expiring_14_days": 28,
      "pending_confirmation": 5
    }
  }
}
```

### 4.5 Extend Rate Lock

Request a lock extension.

```
POST /api/v1/pricing/locks/{lock_id}/extend
```

**Required Permission:** `pricing:locks:extend`

**Request Body:**

```json
{
  "extension_days": 15,
  "reason": "Appraisal delayed due to property access issues",
  "waive_fee": false
}
```

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "extension": {
      "id": "ext-uuid-001",
      "lock_id": "lock-uuid-001",
      "extension_number": 1,
      "extension_days": 15,
      "previous_expiration": "2025-02-14",
      "new_expiration": "2025-03-01",
      "extension_fee_rate": 0.0333,
      "extension_fee_amount": 2497.50,
      "new_net_price": 101.250,
      "status": "PENDING",
      "requires_approval": true
    },
    "lock": {
      "id": "lock-uuid-001",
      "status": "EXTENDED",
      "lock_expiration_date": "2025-03-01",
      "extensions_count": 1,
      "total_extension_days": 15,
      "total_extension_fees": 2497.50
    }
  },
  "message": "Extension request submitted for approval"
}
```

### 4.6 Approve Lock Extension

Approve a pending extension (for extensions requiring approval).

```
POST /api/v1/pricing/locks/{lock_id}/extensions/{extension_id}/approve
```

**Required Permission:** `pricing:locks:approve_extension`

**Request Body:**

```json
{
  "approval_notes": "Approved per manager override",
  "waive_fee": false,
  "modified_fee": null
}
```

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "extension": {
      "id": "ext-uuid-001",
      "status": "APPROVED",
      "approved_by": "user-uuid-003",
      "approval_timestamp": "2025-01-16T09:30:00Z"
    }
  },
  "message": "Extension approved successfully"
}
```

### 4.7 Cancel Rate Lock

Cancel an existing rate lock.

```
POST /api/v1/pricing/locks/{lock_id}/cancel
```

**Required Permission:** `pricing:locks:cancel`

**Request Body:**

```json
{
  "reason": "Borrower withdrew application",
  "notes": "Borrower found property issues during inspection"
}
```

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "lock": {
      "id": "lock-uuid-001",
      "lock_number": "LK2501150001",
      "status": "CANCELLED",
      "cancelled_by": "user-uuid-001",
      "cancellation_timestamp": "2025-01-20T11:00:00Z",
      "cancellation_reason": "Borrower withdrew application"
    }
  },
  "message": "Rate lock cancelled successfully"
}
```

### 4.8 Relock After Expiration

Create a relock for an expired lock.

```
POST /api/v1/pricing/locks/{lock_id}/relock
```

**Required Permission:** `pricing:locks:relock`

**Request Body:**

```json
{
  "note_rate": 6.875,
  "lock_period_days": 30,
  "scenario": {
    "loan_amount": 500000.00,
    "ltv": 80.00,
    "credit_score": 740
  },
  "notes": "Relocking at worse case pricing per policy"
}
```

**Response: 201 Created**

```json
{
  "success": true,
  "data": {
    "new_lock": {
      "id": "lock-uuid-002",
      "lock_number": "LK2502150002",
      "lock_type": "RELOCK",
      "original_lock_id": "lock-uuid-001",
      "status": "PENDING",
      "note_rate": 6.875,
      "lock_expiration_date": "2025-03-17",
      "base_price": 102.000,
      "net_price": 101.500,
      "relock_fee": 250.00,
      "worse_case_applied": true,
      "price_comparison": {
        "original_price": 101.750,
        "current_market_price": 101.750,
        "relock_price": 101.500,
        "price_change": -0.250
      }
    },
    "original_lock": {
      "id": "lock-uuid-001",
      "lock_number": "LK2501150001",
      "status": "RENEGOTIATED"
    }
  },
  "message": "Relock created successfully"
}
```

### 4.9 Exercise Float Down

Exercise float-down option on an eligible lock.

```
POST /api/v1/pricing/locks/{lock_id}/float-down
```

**Required Permission:** `pricing:locks:float_down`

**Request Body:**

```json
{
  "new_note_rate": 6.625,
  "effective_immediately": true
}
```

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "lock": {
      "id": "lock-uuid-001",
      "status": "CONFIRMED",
      "note_rate": 6.625,
      "previous_rate": 6.750,
      "float_down_exercised": true,
      "float_down_date": "2025-01-25T14:00:00Z",
      "new_pricing": {
        "base_price": 101.500,
        "net_price": 101.250,
        "final_investor_price": 100.125
      }
    }
  },
  "message": "Float down exercised successfully"
}
```

---

## 5. Rate Sheet Management APIs

### 5.1 Import Rate Sheet

Import rate sheet data from external source or manual upload.

```
POST /api/v1/pricing/rate-sheets/import
```

**Required Permission:** `pricing:rate_sheets:import`

**Request Body:**

```json
{
  "investor_id": "inv-uuid-001",
  "source_type": "MANUAL_ENTRY",
  "effective_date": "2025-01-15",
  "effective_time": "08:00:00-05:00",
  "market_date": "2025-01-15",
  "products": [
    {
      "investor_product_code": "FN30FX",
      "rates": [
        {
          "note_rate": 6.500,
          "price_15_day": 101.875,
          "price_30_day": 101.750,
          "price_45_day": 101.625,
          "price_60_day": 101.500
        },
        {
          "note_rate": 6.625,
          "price_15_day": 102.125,
          "price_30_day": 102.000,
          "price_45_day": 101.875,
          "price_60_day": 101.750
        }
      ]
    }
  ]
}
```

**Response: 202 Accepted**

```json
{
  "success": true,
  "data": {
    "import_job": {
      "job_id": "import-uuid-001",
      "status": "PROCESSING",
      "rate_sheet_id": "rs-uuid-002",
      "estimated_completion": "2025-01-15T08:05:00Z"
    }
  },
  "message": "Rate sheet import initiated"
}
```

### 5.2 Get Rate Sheet

Retrieve rate sheet details.

```
GET /api/v1/pricing/rate-sheets/{rate_sheet_id}
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| include_rows | boolean | No | Include rate rows (default: false) |
| product_id | uuid | No | Filter rows by product |

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "rate_sheet": {
      "id": "rs-uuid-001",
      "rate_sheet_id": "RS-2025-01-15-001",
      "investor": {
        "id": "inv-uuid-001",
        "name": "Fannie Mae"
      },
      "source_type": "OPTIMAL_BLUE",
      "effective_date": "2025-01-15",
      "effective_time": "08:00:00-05:00",
      "market_date": "2025-01-15",
      "lock_periods": [15, 30, 45, 60],
      "status": "ACTIVE",
      "import_status": "COMPLETED",
      "total_rows": 1250,
      "products_count": 8,
      "created_at": "2025-01-15T08:01:00Z"
    },
    "rows": [
      {
        "id": "row-uuid-001",
        "investor_product_code": "FN30FX",
        "product_name": "Conventional 30-Year Fixed",
        "note_rate": 6.625,
        "price_15_day": 102.125,
        "price_30_day": 102.000,
        "price_45_day": 101.875,
        "price_60_day": 101.750,
        "par_rate_indicator": false
      }
    ]
  }
}
```

### 5.3 List Rate Sheets

```
GET /api/v1/pricing/rate-sheets
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| investor_id | uuid | No | Filter by investor |
| status | string | No | Filter by status |
| effective_date | date | No | Filter by effective date |
| market_date | date | No | Filter by market date |

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "rate_sheets": [
      {
        "id": "rs-uuid-001",
        "rate_sheet_id": "RS-2025-01-15-001",
        "investor_name": "Fannie Mae",
        "source_type": "OPTIMAL_BLUE",
        "effective_date": "2025-01-15",
        "effective_time": "08:00:00-05:00",
        "status": "ACTIVE",
        "products_count": 8,
        "total_rows": 1250
      }
    ],
    "pagination": {
      "current_page": 1,
      "per_page": 20,
      "total_count": 45
    }
  }
}
```

---

## 6. Best Execution API

### 6.1 Run Best Execution Analysis

Compare pricing across multiple investors/products to find optimal execution.

```
POST /api/v1/pricing/best-execution
```

**Request Body:**

```json
{
  "loan_id": "loan-uuid-001",
  "scenario": {
    "loan_amount": 500000.00,
    "property_value": 625000.00,
    "ltv": 80.00,
    "cltv": 80.00,
    "credit_score": 740,
    "dti_back": 38.50,
    "property_type": "SFR",
    "occupancy_type": "PRIMARY",
    "loan_purpose": "PURCHASE",
    "state": "CA",
    "county": "Los Angeles",
    "county_fips": "06037",
    "units": 1,
    "amortization_type": "FIXED",
    "term_months": 360
  },
  "parameters": {
    "target_type": "BEST_PRICE",
    "target_rate": null,
    "lock_period_days": 30,
    "investor_ids": null,
    "product_categories": ["CONVENTIONAL"],
    "include_non_qm": false
  },
  "options": {
    "include_ineligible": true,
    "max_options": 10
  }
}
```

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "analysis": {
      "id": "bex-uuid-001",
      "analysis_id": "BEX-2025011500001",
      "request_timestamp": "2025-01-15T14:50:00Z",
      "expires_at": "2025-01-15T15:05:00Z",
      "scenario_summary": {
        "loan_amount": 500000.00,
        "ltv": 80.00,
        "credit_score": 740
      },
      "target_type": "BEST_PRICE",
      "lock_period_days": 30,
      "total_options_analyzed": 24,
      "eligible_options_count": 18,
      "recommended_option": {
        "rank": 1,
        "investor_id": "inv-uuid-001",
        "investor_name": "Fannie Mae",
        "product_id": "prod-uuid-001",
        "product_name": "Conventional 30-Year Fixed",
        "note_rate": 6.750,
        "base_price": 102.000,
        "adjustments": -0.250,
        "net_price": 101.750,
        "lender_margin": 1.125,
        "final_price": 100.625,
        "rebate_credit": 3125.00,
        "monthly_payment": 3243.12,
        "total_interest": 667523.20
      },
      "all_options": [
        {
          "rank": 1,
          "investor_id": "inv-uuid-001",
          "investor_name": "Fannie Mae",
          "product_id": "prod-uuid-001",
          "product_name": "Conventional 30-Year Fixed",
          "note_rate": 6.750,
          "net_price": 101.750,
          "final_price": 100.625,
          "monthly_payment": 3243.12,
          "eligible": true
        },
        {
          "rank": 2,
          "investor_id": "inv-uuid-002",
          "investor_name": "Freddie Mac",
          "product_id": "prod-uuid-001",
          "product_name": "Conventional 30-Year Fixed",
          "note_rate": 6.750,
          "net_price": 101.625,
          "final_price": 100.500,
          "monthly_payment": 3243.12,
          "eligible": true
        },
        {
          "rank": 3,
          "investor_id": "inv-uuid-003",
          "investor_name": "ABC Aggregator",
          "product_id": "prod-uuid-001",
          "product_name": "Conventional 30-Year Fixed",
          "note_rate": 6.750,
          "net_price": 101.500,
          "final_price": 100.375,
          "monthly_payment": 3243.12,
          "eligible": true
        }
      ],
      "ineligible_options": [
        {
          "investor_id": "inv-uuid-004",
          "investor_name": "XYZ Bank",
          "product_id": "prod-uuid-005",
          "product_name": "Jumbo 30-Year Fixed",
          "ineligibility_reasons": [
            "Loan amount below minimum for Jumbo product"
          ]
        }
      ],
      "comparison_summary": {
        "best_price": 101.750,
        "worst_eligible_price": 100.875,
        "price_variance": 0.875,
        "rate_range": {
          "low": 6.625,
          "high": 7.000
        }
      },
      "analysis_duration_ms": 342
    }
  }
}
```

### 6.2 Lock from Best Execution

Create a lock directly from best execution results.

```
POST /api/v1/pricing/best-execution/{analysis_id}/lock
```

**Request Body:**

```json
{
  "selected_option_rank": 1,
  "lock_period_days": 30,
  "notes": "Selected best execution option"
}
```

**Response: 201 Created**

Same as Lock Request response, with additional field:

```json
{
  "best_execution_result_id": "bex-uuid-001",
  "was_best_execution": true
}
```

---

## 7. Investor Management APIs

### 7.1 List Investors

```
GET /api/v1/pricing/investors
```

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "investors": [
      {
        "id": "inv-uuid-001",
        "investor_code": "FNMA",
        "investor_name": "Fannie Mae",
        "investor_type": "GSE",
        "is_fannie_seller": true,
        "fannie_seller_number": "12345",
        "pricing_feed_type": "OPTIMAL_BLUE",
        "status": "ACTIVE",
        "products_count": 15
      }
    ]
  }
}
```

### 7.2 Map Product to Investor

```
POST /api/v1/pricing/investors/{investor_id}/products
```

**Request Body:**

```json
{
  "product_id": "prod-uuid-001",
  "investor_product_code": "FN30FX",
  "investor_product_name": "Fannie Mae 30-Year Fixed",
  "min_lock_days": 15,
  "max_lock_days": 90,
  "lock_day_options": [15, 30, 45, 60, 75, 90],
  "extension_allowed": true,
  "max_extension_days": 30,
  "extension_fee_per_day": 0.0333,
  "max_extensions_allowed": 2,
  "relock_allowed": true,
  "relock_worse_case_pricing": true,
  "base_srp": 1.000,
  "effective_date": "2025-01-01"
}
```

**Response: 201 Created**

```json
{
  "success": true,
  "data": {
    "investor_product": {
      "id": "ip-uuid-001",
      "investor_id": "inv-uuid-001",
      "product_id": "prod-uuid-001",
      "investor_product_code": "FN30FX",
      "status": "ACTIVE",
      "effective_date": "2025-01-01"
    }
  },
  "message": "Product mapped to investor successfully"
}
```

---

## 8. Adjustment Management APIs

### 8.1 List Adjustments

```
GET /api/v1/pricing/adjustments
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| category_id | uuid | No | Filter by category |
| investor_id | uuid | No | Filter by investor |
| product_id | uuid | No | Filter by product |
| status | string | No | Filter by status |

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "adjustments": [
      {
        "id": "adj-uuid-001",
        "adjustment_code": "LLPA_LTV_FICO",
        "adjustment_name": "LTV/FICO Grid Adjustment",
        "category": {
          "id": "cat-uuid-001",
          "name": "LLPA",
          "source": "AGENCY"
        },
        "adjustment_type": "MATRIX",
        "investor_name": "All Investors",
        "product_name": "All Products",
        "status": "ACTIVE",
        "effective_date": "2025-01-01"
      }
    ]
  }
}
```

### 8.2 Create/Update Adjustment

```
POST /api/v1/pricing/adjustments
PUT /api/v1/pricing/adjustments/{adjustment_id}
```

**Request Body:**

```json
{
  "adjustment_code": "LLPA_CASHOUT_LTV",
  "adjustment_name": "Cash-Out Refinance LTV Adjustment",
  "category_id": "cat-uuid-001",
  "investor_id": null,
  "product_id": null,
  "adjustment_type": "MATRIX",
  "conditions": {
    "operator": "AND",
    "conditions": [
      {"field": "loan_purpose", "operator": "==", "value": "CASH_OUT_REFINANCE"}
    ]
  },
  "matrix_entries": [
    {
      "dimension_1_field": "ltv",
      "dimension_1_min": 0,
      "dimension_1_max": 60,
      "adjustment_value": -0.375
    },
    {
      "dimension_1_field": "ltv",
      "dimension_1_min": 60.001,
      "dimension_1_max": 70,
      "adjustment_value": -0.625
    },
    {
      "dimension_1_field": "ltv",
      "dimension_1_min": 70.001,
      "dimension_1_max": 75,
      "adjustment_value": -0.750
    },
    {
      "dimension_1_field": "ltv",
      "dimension_1_min": 75.001,
      "dimension_1_max": 80,
      "adjustment_value": -1.000
    }
  ],
  "effective_date": "2025-02-01"
}
```

---

## 9. Margin Configuration APIs

### 9.1 Get Margin Configuration

```
GET /api/v1/pricing/margins
```

**Query Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| investor_id | uuid | No | Filter by investor |
| product_id | uuid | No | Filter by product |
| branch_id | uuid | No | Filter by branch |
| loan_officer_id | uuid | No | Filter by LO |

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "margin_configs": [
      {
        "id": "margin-uuid-001",
        "config_code": "DEFAULT_MARGIN",
        "config_name": "Default Lender Margin",
        "margin_type": "TIERED",
        "base_margin": 1.250,
        "min_margin": 0.500,
        "max_margin": 3.000,
        "margin_tiers": [
          {"min_loan_amount": 0, "max_loan_amount": 250000, "margin": 1.500},
          {"min_loan_amount": 250001, "max_loan_amount": 500000, "margin": 1.250},
          {"min_loan_amount": 500001, "max_loan_amount": null, "margin": 1.000}
        ],
        "lo_comp_basis": "LOAN_AMOUNT",
        "lo_comp_rate": 0.0100,
        "lo_comp_min": 2500.00,
        "lo_comp_max": 15000.00,
        "status": "ACTIVE"
      }
    ]
  }
}
```

### 9.2 Calculate Margin

```
POST /api/v1/pricing/margins/calculate
```

**Request Body:**

```json
{
  "loan_amount": 500000.00,
  "investor_id": "inv-uuid-001",
  "product_id": "prod-uuid-001",
  "branch_id": "branch-uuid-001",
  "loan_officer_id": "user-uuid-001"
}
```

**Response: 200 OK**

```json
{
  "success": true,
  "data": {
    "margin_calculation": {
      "config_id": "margin-uuid-001",
      "config_name": "Default Lender Margin",
      "loan_amount": 500000.00,
      "applied_margin": 1.250,
      "tier_applied": "250001-500000",
      "margin_range": {
        "min": 0.500,
        "max": 3.000
      },
      "lo_compensation": {
        "basis": "LOAN_AMOUNT",
        "rate": 0.0100,
        "calculated_amount": 5000.00,
        "min_applied": false,
        "max_applied": false,
        "final_amount": 5000.00
      }
    }
  }
}
```

---

## 10. Webhooks & Events

### 10.1 Webhook Registration

```
POST /api/v1/pricing/webhooks
```

**Request Body:**

```json
{
  "url": "https://client.example.com/webhooks/pricing",
  "events": [
    "rate.locked",
    "rate.confirmed",
    "rate.extended",
    "rate.expired",
    "rate.cancelled",
    "rate_sheet.imported",
    "best_execution.completed"
  ],
  "secret": "webhook_secret_key",
  "active": true
}
```

### 10.2 Webhook Payload Examples

**rate.locked Event:**

```json
{
  "event": "rate.locked",
  "timestamp": "2025-01-15T15:00:00Z",
  "data": {
    "lock_id": "lock-uuid-001",
    "lock_number": "LK2501150001",
    "loan_id": "loan-uuid-001",
    "status": "CONFIRMED",
    "note_rate": 6.750,
    "net_price": 101.750,
    "lock_expiration_date": "2025-02-14",
    "investor_name": "Fannie Mae"
  }
}
```

**rate.expired Event:**

```json
{
  "event": "rate.expired",
  "timestamp": "2025-02-15T00:00:01Z",
  "data": {
    "lock_id": "lock-uuid-001",
    "lock_number": "LK2501150001",
    "loan_id": "loan-uuid-001",
    "previous_status": "CONFIRMED",
    "expired_at": "2025-02-14",
    "can_relock": true,
    "relock_deadline": "2025-02-21"
  }
}
```

---

## Error Responses

### Standard Error Format

```json
{
  "success": false,
  "error": {
    "code": "LOCK_EXPIRED",
    "message": "Rate lock has expired and cannot be modified",
    "details": {
      "lock_id": "lock-uuid-001",
      "expired_at": "2025-02-14",
      "relock_available": true
    },
    "request_id": "req-uuid-001"
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| INVALID_REQUEST | 400 | Request validation failed |
| SCENARIO_INVALID | 400 | Loan scenario contains invalid values |
| PRODUCT_NOT_FOUND | 404 | Product ID does not exist |
| INVESTOR_NOT_FOUND | 404 | Investor ID does not exist |
| LOCK_NOT_FOUND | 404 | Rate lock does not exist |
| RATE_SHEET_NOT_FOUND | 404 | Rate sheet not available |
| PRODUCT_INELIGIBLE | 422 | Scenario does not qualify for product |
| LOCK_EXPIRED | 422 | Rate lock has expired |
| LOCK_ALREADY_CANCELLED | 422 | Lock is already cancelled |
| EXTENSION_LIMIT_REACHED | 422 | Maximum extensions exceeded |
| FLOAT_DOWN_UNAVAILABLE | 422 | Float down option not available |
| PRICING_EXPIRED | 422 | Pricing quote has expired |
| RATE_NOT_AVAILABLE | 422 | Rate not on current rate sheet |
| MARGIN_VIOLATION | 422 | Margin outside allowed range |
| UNAUTHORIZED | 401 | Authentication required |
| FORBIDDEN | 403 | Permission denied |
| RATE_LIMITED | 429 | Too many requests |
| INTERNAL_ERROR | 500 | Internal server error |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | System Architect | Initial specification |
