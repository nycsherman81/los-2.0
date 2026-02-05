# Module 02: Loan Application & Point of Sale (POS) - API Contract

## Overview

This document defines the complete REST API contract for the Loan Application and Point of Sale module. All endpoints support the full URLA 2020 data model and MISMO 3.4 standards.

---

## Base URL

```
Production: https://api.los.company.com/v1
Staging:    https://api-staging.los.company.com/v1
```

## Authentication

All endpoints require Bearer token authentication:
```
Authorization: Bearer <jwt_token>
```

## Common Headers

```
Content-Type: application/json
Accept: application/json
X-Request-ID: <uuid>
X-Client-Version: <version>
```

## Standard Response Envelope

```json
{
  "success": true,
  "data": { },
  "meta": {
    "requestId": "uuid",
    "timestamp": "ISO8601",
    "version": "1.0"
  },
  "errors": null
}
```

## Error Response Format

```json
{
  "success": false,
  "data": null,
  "meta": {
    "requestId": "uuid",
    "timestamp": "ISO8601"
  },
  "errors": [
    {
      "code": "VALIDATION_ERROR",
      "field": "borrower.ssn",
      "message": "Invalid SSN format",
      "details": {}
    }
  ]
}
```

---

## 1. Application Management

### 1.1 Create Application

Creates a new draft loan application.

**Endpoint:** `POST /applications`

**Request Body:**
```json
{
  "applicationType": "individual | joint | co_borrower",
  "loanPurpose": "purchase | refinance_rate_term | refinance_cash_out | construction",
  "channel": "retail | wholesale | correspondent | consumer_direct | broker",
  "source": "string",
  "referralSource": "string",
  "campaignId": "string",
  "loanOfficerId": "uuid",
  "branchId": "uuid",
  "property": {
    "streetAddress": "string",
    "unitNumber": "string",
    "city": "string",
    "state": "string (2-char)",
    "zipCode": "string",
    "county": "string",
    "propertyType": "single_family | condo | townhouse | coop | pud | manufactured_home | multi_family_2_4",
    "propertyUse": "primary_residence | secondary_residence | investment",
    "numberOfUnits": "integer"
  },
  "requestedLoan": {
    "loanAmount": "decimal",
    "estimatedPropertyValue": "decimal",
    "purchasePrice": "decimal",
    "downPaymentAmount": "decimal",
    "loanTermMonths": "integer",
    "loanProgram": "string"
  },
  "primaryBorrower": {
    "firstName": "string",
    "lastName": "string",
    "email": "string",
    "cellPhone": "string"
  },
  "isNonQM": "boolean",
  "nonQMProgramType": "bank_statement | dscr | asset_depletion | foreign_national | itin"
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "applicationNumber": "2024-00001234",
    "status": "draft",
    "createdAt": "ISO8601",
    "resumeUrl": "https://pos.company.com/apply/resume/{token}",
    "sections": [
      {
        "sectionCode": "borrower_info",
        "sectionName": "Borrower Information",
        "status": "not_started",
        "isRequired": true,
        "order": 1
      }
    ]
  }
}
```

### 1.2 Get Application

Retrieves complete application data.

**Endpoint:** `GET /applications/{applicationId}`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| include | string | Comma-separated: borrowers,documents,sections,prequal |
| fields | string | Sparse fieldset selection |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "applicationNumber": "2024-00001234",
    "status": "in_progress",
    "applicationType": "joint",
    "loanPurpose": "purchase",
    "channel": "retail",
    "property": {
      "streetAddress": "123 Main St",
      "unitNumber": null,
      "city": "Austin",
      "state": "TX",
      "zipCode": "78701",
      "county": "Travis",
      "propertyType": "single_family",
      "propertyUse": "primary_residence",
      "numberOfUnits": 1
    },
    "requestedLoan": {
      "loanAmount": 400000.00,
      "estimatedPropertyValue": 500000.00,
      "purchasePrice": 500000.00,
      "downPaymentAmount": 100000.00,
      "downPaymentPercent": 20.000,
      "loanTermMonths": 360,
      "requestedInterestRate": null,
      "loanProgram": "CONV30"
    },
    "prequalification": {
      "status": "qualified",
      "amount": 425000.00,
      "date": "ISO8601",
      "expires": "ISO8601"
    },
    "econsent": {
      "provided": true,
      "timestamp": "ISO8601"
    },
    "creditAuthorization": {
      "provided": true,
      "timestamp": "ISO8601"
    },
    "progress": {
      "currentSection": "employment_income",
      "completionPercentage": 45
    },
    "loanOfficer": {
      "id": "uuid",
      "name": "John Smith",
      "email": "jsmith@company.com",
      "phone": "512-555-1234",
      "nmls": "123456"
    },
    "timestamps": {
      "createdAt": "ISO8601",
      "updatedAt": "ISO8601",
      "lastActivityAt": "ISO8601",
      "submittedAt": null
    }
  }
}
```

### 1.3 Update Application

Updates application-level fields.

**Endpoint:** `PATCH /applications/{applicationId}`

**Request Body:**
```json
{
  "property": {
    "streetAddress": "456 Oak Ave",
    "city": "Dallas",
    "state": "TX",
    "zipCode": "75201"
  },
  "requestedLoan": {
    "loanAmount": 425000.00
  }
}
```

**Response:** `200 OK`

### 1.4 Delete Application

Soft-deletes a draft application.

**Endpoint:** `DELETE /applications/{applicationId}`

**Response:** `204 No Content`

### 1.5 List Applications

Lists applications with filtering and pagination.

**Endpoint:** `GET /applications`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| status | string | Filter by status |
| loanOfficerId | uuid | Filter by loan officer |
| branchId | uuid | Filter by branch |
| channel | string | Filter by channel |
| dateFrom | date | Created after date |
| dateTo | date | Created before date |
| search | string | Search by name, email, app number |
| page | integer | Page number (default: 1) |
| pageSize | integer | Items per page (default: 20, max: 100) |
| sortBy | string | Sort field |
| sortOrder | string | asc or desc |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "applicationNumber": "2024-00001234",
      "status": "in_progress",
      "primaryBorrower": {
        "name": "John Doe",
        "email": "john@example.com"
      },
      "loanAmount": 400000.00,
      "propertyState": "TX",
      "completionPercentage": 45,
      "createdAt": "ISO8601"
    }
  ],
  "meta": {
    "pagination": {
      "page": 1,
      "pageSize": 20,
      "totalItems": 156,
      "totalPages": 8
    }
  }
}
```

### 1.6 Resume Application

Generates a secure resume link for borrower.

**Endpoint:** `POST /applications/{applicationId}/resume-link`

**Request Body:**
```json
{
  "borrowerEmail": "john@example.com",
  "expiresInHours": 72,
  "sendEmail": true
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "resumeUrl": "https://pos.company.com/apply/resume/{token}",
    "token": "encrypted_token",
    "expiresAt": "ISO8601",
    "emailSent": true
  }
}
```

---

## 2. Borrower Endpoints

### 2.1 Add Borrower

Adds a borrower to the application.

**Endpoint:** `POST /applications/{applicationId}/borrowers`

**Request Body:**
```json
{
  "borrowerType": "primary | co_borrower | co_signer | guarantor",
  "relationshipToPrimary": "spouse | domestic_partner | relative | non_relative",
  "personalInfo": {
    "firstName": "string (required)",
    "middleName": "string",
    "lastName": "string (required)",
    "suffix": "string",
    "alternateNames": [
      {
        "firstName": "string",
        "lastName": "string",
        "type": "maiden | former | aka"
      }
    ]
  },
  "contact": {
    "email": "string (required)",
    "homePhone": "string",
    "cellPhone": "string",
    "workPhone": "string",
    "workPhoneExtension": "string",
    "preferredContactMethod": "email | home_phone | cell_phone | work_phone"
  },
  "identification": {
    "ssn": "string (XXX-XX-XXXX)",
    "dateOfBirth": "YYYY-MM-DD",
    "citizenshipStatus": "us_citizen | permanent_resident | non_permanent_resident | foreign_national",
    "countryOfCitizenship": "string (2-char ISO)",
    "visaType": "string",
    "visaExpirationDate": "YYYY-MM-DD",
    "itin": "string (for Non-QM)"
  },
  "maritalStatus": {
    "status": "married | separated | unmarried",
    "numberOfDependents": "integer",
    "dependentsAges": "string"
  },
  "militaryService": {
    "isActiveDuty": "boolean",
    "isVeteran": "boolean",
    "isReservesNationalGuard": "boolean",
    "isSurvivingSpouse": "boolean",
    "serviceExpirationDate": "YYYY-MM-DD"
  },
  "preferences": {
    "preferredLanguage": "english | spanish | chinese | vietnamese | korean | tagalog | other",
    "needsLanguageAssistance": "boolean"
  },
  "homeownership": {
    "isFirstTimeHomebuyer": "boolean",
    "completedHomebuyerEducation": "boolean",
    "educationProvider": "string",
    "educationDate": "YYYY-MM-DD",
    "housingCounselingCompleted": "boolean",
    "counselingAgency": "string"
  }
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "borrowerSequence": 1,
    "borrowerType": "primary",
    "name": {
      "full": "John Michael Doe",
      "first": "John",
      "middle": "Michael",
      "last": "Doe"
    },
    "email": "john@example.com",
    "ssnLastFour": "1234"
  }
}
```

### 2.2 Get Borrower

Retrieves complete borrower data.

**Endpoint:** `GET /applications/{applicationId}/borrowers/{borrowerId}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "borrowerType": "primary",
    "borrowerSequence": 1,
    "personalInfo": {
      "firstName": "John",
      "middleName": "Michael",
      "lastName": "Doe",
      "suffix": null,
      "alternateNames": []
    },
    "contact": {
      "email": "john@example.com",
      "emailVerified": true,
      "homePhone": null,
      "cellPhone": "512-555-1234",
      "workPhone": "512-555-5678",
      "workPhoneExtension": "123",
      "preferredContactMethod": "email"
    },
    "identification": {
      "ssnLastFour": "1234",
      "dateOfBirth": "1985-06-15",
      "citizenshipStatus": "us_citizen",
      "countryOfCitizenship": "US"
    },
    "maritalStatus": {
      "status": "married",
      "numberOfDependents": 2,
      "dependentsAges": "8, 12"
    },
    "militaryService": {
      "isActiveDuty": false,
      "isVeteran": true,
      "isReservesNationalGuard": false,
      "isSurvivingSpouse": false
    },
    "creditInfo": {
      "creditScore": 745,
      "creditScoreSource": "experian",
      "creditScoreDate": "2024-01-15"
    },
    "homeownership": {
      "isFirstTimeHomebuyer": false
    }
  }
}
```

### 2.3 Update Borrower

Updates borrower information.

**Endpoint:** `PATCH /applications/{applicationId}/borrowers/{borrowerId}`

**Request Body:** (partial update)
```json
{
  "contact": {
    "cellPhone": "512-555-9999"
  },
  "maritalStatus": {
    "numberOfDependents": 3,
    "dependentsAges": "8, 12, 1"
  }
}
```

**Response:** `200 OK`

### 2.4 Delete Borrower

Removes a borrower (co-borrowers only).

**Endpoint:** `DELETE /applications/{applicationId}/borrowers/{borrowerId}`

**Response:** `204 No Content`

---

## 3. Address Endpoints

### 3.1 Add Address

Adds an address for a borrower.

**Endpoint:** `POST /applications/{applicationId}/borrowers/{borrowerId}/addresses`

**Request Body:**
```json
{
  "addressType": "current | previous | mailing",
  "isMailingAddress": "boolean",
  "address": {
    "streetAddress": "string (required)",
    "unitType": "apt | suite | unit | floor | room",
    "unitNumber": "string",
    "city": "string (required)",
    "state": "string (2-char, required)",
    "zipCode": "string (required)",
    "county": "string",
    "country": "string (2-char, default: US)"
  },
  "residenceDuration": {
    "startDate": "YYYY-MM-DD",
    "endDate": "YYYY-MM-DD",
    "yearsAtAddress": "integer",
    "monthsAtAddress": "integer"
  },
  "housingInfo": {
    "housingType": "own | rent | living_rent_free",
    "monthlyRent": "decimal",
    "landlordName": "string",
    "landlordPhone": "string"
  }
}
```

**Response:** `201 Created`

### 3.2 Get Addresses

Retrieves all addresses for a borrower.

**Endpoint:** `GET /applications/{applicationId}/borrowers/{borrowerId}/addresses`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "addressType": "current",
      "isMailingAddress": true,
      "address": {
        "streetAddress": "123 Main St",
        "unitType": "apt",
        "unitNumber": "4B",
        "city": "Austin",
        "state": "TX",
        "zipCode": "78701",
        "county": "Travis",
        "country": "US"
      },
      "residenceDuration": {
        "startDate": "2020-03-01",
        "yearsAtAddress": 4,
        "monthsAtAddress": 0
      },
      "housingInfo": {
        "housingType": "rent",
        "monthlyRent": 2500.00
      },
      "verification": {
        "isVerified": true,
        "method": "usps_standardization",
        "verifiedAt": "ISO8601"
      },
      "standardizedAddress": {
        "streetAddress": "123 MAIN ST APT 4B",
        "city": "AUSTIN",
        "state": "TX",
        "zipCode": "78701",
        "zipPlusFour": "1234"
      }
    }
  ]
}
```

### 3.3 Update Address

**Endpoint:** `PATCH /applications/{applicationId}/borrowers/{borrowerId}/addresses/{addressId}`

### 3.4 Delete Address

**Endpoint:** `DELETE /applications/{applicationId}/borrowers/{borrowerId}/addresses/{addressId}`

---

## 4. Employment Endpoints

### 4.1 Add Employment

Adds employment record for a borrower.

**Endpoint:** `POST /applications/{applicationId}/borrowers/{borrowerId}/employment`

**Request Body:**
```json
{
  "employmentType": "employed | self_employed | military | retired",
  "employmentStatus": "current | previous | secondary",
  "isPrimary": "boolean",
  "employer": {
    "name": "string (required)",
    "streetAddress": "string",
    "unitNumber": "string",
    "city": "string",
    "state": "string (2-char)",
    "zipCode": "string",
    "phone": "string",
    "fein": "string"
  },
  "position": {
    "title": "string",
    "startDate": "YYYY-MM-DD (required)",
    "endDate": "YYYY-MM-DD",
    "yearsInProfession": "integer",
    "monthsInProfession": "integer"
  },
  "selfEmployment": {
    "isSelfEmployed": "boolean",
    "selfEmploymentType": "sole_proprietor | partnership | corporation | s_corporation | llc",
    "businessName": "string",
    "businessPhone": "string",
    "businessStartDate": "YYYY-MM-DD",
    "ownershipPercentage": "decimal",
    "businessStructure": "string"
  },
  "bankStatementIncome": {
    "bankStatementMonths": "integer (12 or 24)",
    "averageMonthlyDeposits": "decimal",
    "expenseFactor": "decimal (0.00-1.00)",
    "calculatedMonthlyIncome": "decimal"
  }
}
```

**Response:** `201 Created`

### 4.2 Get Employment History

Retrieves all employment records.

**Endpoint:** `GET /applications/{applicationId}/borrowers/{borrowerId}/employment`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "currentEmployment": [
      {
        "id": "uuid",
        "employmentType": "employed",
        "isPrimary": true,
        "employer": {
          "name": "Acme Corporation",
          "streetAddress": "100 Corporate Blvd",
          "city": "Austin",
          "state": "TX",
          "zipCode": "78759",
          "phone": "512-555-0000"
        },
        "position": {
          "title": "Software Engineer",
          "startDate": "2019-06-01",
          "yearsOnJob": 4,
          "monthsOnJob": 8
        },
        "isSelfEmployed": false,
        "verification": {
          "verified": false
        }
      }
    ],
    "previousEmployment": [
      {
        "id": "uuid",
        "employmentType": "employed",
        "employer": {
          "name": "Previous Company Inc",
          "city": "Dallas",
          "state": "TX"
        },
        "position": {
          "title": "Junior Developer",
          "startDate": "2016-08-01",
          "endDate": "2019-05-31"
        }
      }
    ],
    "totalEmploymentHistory": {
      "yearsInCurrentJob": 4,
      "monthsInCurrentJob": 8,
      "yearsInProfession": 7,
      "monthsInProfession": 6,
      "meetsMinimumRequirement": true
    }
  }
}
```

---

## 5. Income Endpoints

### 5.1 Add Income Source

Adds an income source for a borrower.

**Endpoint:** `POST /applications/{applicationId}/borrowers/{borrowerId}/income`

**Request Body:**
```json
{
  "incomeType": "base_salary | overtime | bonus | commission | tips | self_employment | social_security | pension | rental_income | interest_dividends | alimony | child_support | other",
  "incomeCategory": "employment | self_employment | government_retirement | investment | support | other",
  "employmentId": "uuid (if employment-related)",
  "isPrimary": "boolean",
  "amounts": {
    "monthlyAmount": "decimal (required)",
    "annualAmount": "decimal",
    "hourlyRate": "decimal",
    "hoursPerWeek": "decimal",
    "payFrequency": "weekly | bi_weekly | semi_monthly | monthly | annually"
  },
  "duration": {
    "incomeStartDate": "YYYY-MM-DD",
    "incomeEndDate": "YYYY-MM-DD",
    "isRecurring": "boolean",
    "expectedContinuanceMonths": "integer"
  },
  "seasonality": {
    "isSeasonal": "boolean",
    "seasonalMonthsPerYear": "integer"
  },
  "selfEmploymentIncome": {
    "businessIncomeType": "net_profit | gross_receipts | k1_income",
    "ytdGrossIncome": "decimal",
    "priorYearIncome": "decimal",
    "twoYearsPriorIncome": "decimal"
  },
  "bankStatementIncome": {
    "bankStatementPeriod": "12_months | 24_months",
    "totalDeposits": "decimal",
    "expenseRatio": "decimal",
    "netMonthlyIncome": "decimal"
  },
  "rentalIncome": {
    "propertyId": "uuid",
    "grossMonthlyRent": "decimal",
    "vacancyFactor": "decimal",
    "netRentalIncome": "decimal"
  },
  "documentation": {
    "documentationType": "paystubs | w2 | tax_returns | bank_statements | award_letter | other",
    "documentationStatus": "pending | received | verified"
  }
}
```

**Response:** `201 Created`

### 5.2 Get Income Summary

Retrieves all income with calculations.

**Endpoint:** `GET /applications/{applicationId}/borrowers/{borrowerId}/income`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "incomeSources": [
      {
        "id": "uuid",
        "incomeType": "base_salary",
        "incomeCategory": "employment",
        "sourceName": "Acme Corporation",
        "monthlyAmount": 8333.33,
        "annualAmount": 100000.00,
        "isQualifyingIncome": true,
        "qualifyingMonthlyAmount": 8333.33
      },
      {
        "id": "uuid",
        "incomeType": "bonus",
        "incomeCategory": "employment",
        "sourceName": "Acme Corporation",
        "monthlyAmount": 416.67,
        "annualAmount": 5000.00,
        "isQualifyingIncome": true,
        "qualifyingMonthlyAmount": 416.67
      }
    ],
    "summary": {
      "totalMonthlyIncome": 8750.00,
      "totalAnnualIncome": 105000.00,
      "qualifyingMonthlyIncome": 8750.00,
      "incomeByCategory": {
        "employment": 8750.00,
        "selfEmployment": 0.00,
        "governmentRetirement": 0.00,
        "investment": 0.00,
        "support": 0.00,
        "other": 0.00
      }
    }
  }
}
```

---

## 6. Asset Endpoints

### 6.1 Add Asset

Adds an asset for a borrower.

**Endpoint:** `POST /applications/{applicationId}/borrowers/{borrowerId}/assets`

**Request Body:**
```json
{
  "assetType": "checking | savings | money_market | certificate_of_deposit | stocks | bonds | mutual_fund | retirement_401k | ira | real_estate | gift_funds | other",
  "assetCategory": "liquid | retirement | real_property | gift_grant | other",
  "institution": {
    "name": "string",
    "streetAddress": "string",
    "city": "string",
    "state": "string (2-char)",
    "zipCode": "string",
    "phone": "string"
  },
  "account": {
    "accountNumber": "string (will be encrypted)",
    "accountType": "individual | joint | trust | custodial"
  },
  "value": {
    "currentValue": "decimal (required)",
    "asOfDate": "YYYY-MM-DD"
  },
  "retirementInfo": {
    "vestedAmount": "decimal",
    "unvestedAmount": "decimal",
    "isRetirementAccount": "boolean",
    "canUseForClosing": "boolean"
  },
  "giftInfo": {
    "isGift": "boolean",
    "donorName": "string",
    "donorRelationship": "relative | employer | nonprofit | government | other",
    "giftAmount": "decimal",
    "giftReceived": "boolean",
    "giftDeposited": "boolean"
  },
  "downPaymentClosing": {
    "toBeUsedForDownPayment": "boolean",
    "downPaymentAmount": "decimal",
    "toBeUsedForClosing": "boolean",
    "closingCostAmount": "decimal"
  },
  "assetDepletion": {
    "eligibleForDepletion": "boolean",
    "depletionPercentage": "decimal",
    "monthlyDepletionIncome": "decimal"
  },
  "jointAccount": {
    "isJointAccount": "boolean",
    "jointBorrowerId": "uuid"
  }
}
```

**Response:** `201 Created`

### 6.2 Get Assets Summary

Retrieves all assets with summary.

**Endpoint:** `GET /applications/{applicationId}/borrowers/{borrowerId}/assets`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "assets": [
      {
        "id": "uuid",
        "assetType": "checking",
        "assetCategory": "liquid",
        "institution": {
          "name": "Chase Bank"
        },
        "accountNumberLastFour": "4567",
        "currentValue": 25000.00,
        "isVerified": true,
        "verificationMethod": "plaid",
        "downPaymentClosing": {
          "toBeUsedForDownPayment": true,
          "downPaymentAmount": 20000.00
        }
      }
    ],
    "summary": {
      "totalAssets": 150000.00,
      "liquidAssets": 75000.00,
      "retirementAssets": 50000.00,
      "otherAssets": 25000.00,
      "giftFunds": 0.00,
      "availableForDownPayment": 75000.00,
      "availableForClosing": 55000.00
    }
  }
}
```

### 6.3 Link Asset via Plaid

Initiates Plaid Link for asset verification.

**Endpoint:** `POST /applications/{applicationId}/borrowers/{borrowerId}/assets/plaid-link`

**Request Body:**
```json
{
  "redirectUrl": "https://pos.company.com/callback"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "linkToken": "link-sandbox-xxxxx",
    "expiration": "ISO8601"
  }
}
```

### 6.4 Plaid Link Callback

Processes Plaid Link completion.

**Endpoint:** `POST /applications/{applicationId}/borrowers/{borrowerId}/assets/plaid-callback`

**Request Body:**
```json
{
  "publicToken": "public-sandbox-xxxxx",
  "accountIds": ["account_id_1", "account_id_2"],
  "institutionId": "ins_123"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "assetsCreated": [
      {
        "id": "uuid",
        "assetType": "checking",
        "institutionName": "Chase",
        "currentValue": 25432.15,
        "plaidAccountId": "account_id_1"
      }
    ]
  }
}
```

---

## 7. Liability Endpoints

### 7.1 Add Liability

Adds a liability for a borrower.

**Endpoint:** `POST /applications/{applicationId}/borrowers/{borrowerId}/liabilities`

**Request Body:**
```json
{
  "liabilityType": "credit_card | auto_loan | student_loan | personal_loan | first_mortgage | second_mortgage | heloc | collections | child_support | alimony | other",
  "liabilityCategory": "revolving | installment | mortgage | collections | support | other",
  "creditor": {
    "name": "string (required)",
    "streetAddress": "string",
    "city": "string",
    "state": "string (2-char)",
    "zipCode": "string",
    "phone": "string"
  },
  "account": {
    "accountNumber": "string (will be encrypted)"
  },
  "amounts": {
    "unpaidBalance": "decimal (required)",
    "monthlyPayment": "decimal",
    "creditLimit": "decimal",
    "highBalance": "decimal",
    "monthsRemaining": "integer"
  },
  "paymentStatus": {
    "status": "current | past_due_30 | past_due_60 | past_due_90 | collections",
    "monthsDelinquent": "integer"
  },
  "disposition": {
    "toBePaidOff": "boolean",
    "paidOffAmount": "decimal",
    "paidOffAtClosing": "boolean",
    "omitFromDTI": "boolean",
    "omitReason": "string"
  },
  "mortgageInfo": {
    "propertyAddress": "string",
    "lienPosition": "integer",
    "originalLoanAmount": "decimal",
    "interestRate": "decimal",
    "loanType": "conventional | fha | va | usda | heloc"
  },
  "jointLiability": {
    "isJointLiability": "boolean",
    "jointBorrowerId": "uuid",
    "responsibilityPercentage": "decimal"
  }
}
```

**Response:** `201 Created`

### 7.2 Get Liabilities Summary

Retrieves all liabilities with DTI calculation.

**Endpoint:** `GET /applications/{applicationId}/borrowers/{borrowerId}/liabilities`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "liabilities": [
      {
        "id": "uuid",
        "liabilityType": "credit_card",
        "liabilityCategory": "revolving",
        "creditorName": "Chase Visa",
        "accountNumberLastFour": "9876",
        "unpaidBalance": 5000.00,
        "monthlyPayment": 150.00,
        "creditLimit": 10000.00,
        "paymentStatus": "current",
        "disposition": {
          "toBePaidOff": false,
          "omitFromDTI": false
        },
        "includedInDTI": true,
        "dtiMonthlyPayment": 150.00
      }
    ],
    "summary": {
      "totalLiabilities": 250000.00,
      "totalMonthlyPayments": 2500.00,
      "revolvingDebt": 15000.00,
      "installmentDebt": 35000.00,
      "mortgageDebt": 200000.00,
      "collectionsDebt": 0.00,
      "payoffAtClosing": 0.00,
      "monthlyPaymentForDTI": 2500.00
    }
  }
}
```

---

## 8. Real Estate Owned (REO) Endpoints

### 8.1 Add REO Property

Adds a real estate owned property.

**Endpoint:** `POST /applications/{applicationId}/borrowers/{borrowerId}/reo`

**Request Body:**
```json
{
  "isSubjectProperty": "boolean",
  "isCurrentResidence": "boolean",
  "property": {
    "streetAddress": "string (required)",
    "unitNumber": "string",
    "city": "string (required)",
    "state": "string (2-char, required)",
    "zipCode": "string (required)",
    "county": "string",
    "propertyType": "single_family | condo | townhouse | multi_family_2_4 | commercial",
    "propertyUse": "primary_residence | secondary_residence | investment",
    "numberOfUnits": "integer",
    "yearAcquired": "integer",
    "originalCost": "decimal"
  },
  "value": {
    "currentMarketValue": "decimal (required)",
    "valuationMethod": "appraisal | avm | estimated",
    "valuationDate": "YYYY-MM-DD"
  },
  "ownership": {
    "ownershipType": "sole | joint_spouse | joint_other | trust | llc",
    "ownershipPercentage": "decimal",
    "jointOwnerName": "string"
  },
  "disposition": {
    "intendedDisposition": "retain | sold | pending_sale | convert_to_rental",
    "pendingSale": "boolean",
    "expectedNetProceeds": "decimal"
  },
  "mortgages": {
    "hasMortgage": "boolean",
    "firstMortgage": {
      "balance": "decimal",
      "payment": "decimal",
      "lender": "string",
      "interestRate": "decimal",
      "mortgageType": "conventional | fha | va | usda"
    },
    "secondMortgage": {
      "balance": "decimal",
      "payment": "decimal",
      "lender": "string",
      "interestRate": "decimal"
    },
    "heloc": {
      "balance": "decimal",
      "limit": "decimal",
      "payment": "decimal"
    }
  },
  "rentalIncome": {
    "isRentalProperty": "boolean",
    "grossMonthlyRent": "decimal",
    "vacancyFactorPercent": "decimal",
    "netMonthlyRent": "decimal"
  },
  "expenses": {
    "monthlyInsurance": "decimal",
    "monthlyTaxes": "decimal",
    "monthlyHOA": "decimal",
    "monthlyMaintenance": "decimal",
    "otherMonthlyExpenses": "decimal"
  }
}
```

**Response:** `201 Created`

### 8.2 Get REO Summary

Retrieves all REO with equity and cash flow.

**Endpoint:** `GET /applications/{applicationId}/borrowers/{borrowerId}/reo`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "properties": [
      {
        "id": "uuid",
        "isSubjectProperty": false,
        "isCurrentResidence": true,
        "property": {
          "streetAddress": "456 Current Home Dr",
          "city": "Austin",
          "state": "TX",
          "propertyType": "single_family",
          "propertyUse": "primary_residence"
        },
        "value": {
          "currentMarketValue": 400000.00
        },
        "mortgages": {
          "totalLiens": 250000.00,
          "combinedLTV": 62.50,
          "equity": 150000.00
        },
        "disposition": {
          "intendedDisposition": "sold",
          "expectedNetProceeds": 140000.00
        }
      }
    ],
    "summary": {
      "totalProperties": 1,
      "totalMarketValue": 400000.00,
      "totalLiens": 250000.00,
      "totalEquity": 150000.00,
      "totalMonthlyRentalIncome": 0.00,
      "netRentalIncome": 0.00,
      "expectedSaleProceeds": 140000.00
    },
    "dscrAnalysis": {
      "applicableDSCR": false,
      "dscrRatio": null
    }
  }
}
```

---

## 9. Declarations Endpoints

### 9.1 Save Declarations

Saves URLA Section 8 declarations.

**Endpoint:** `PUT /applications/{applicationId}/borrowers/{borrowerId}/declarations`

**Request Body:**
```json
{
  "propertyAndLoan": {
    "willOccupyAsPrimary": "boolean",
    "haveOwnershipInProperty": "boolean",
    "ownershipTypeHeld": "fee_simple | leasehold | other",
    "titleHeldWithOthers": "boolean",
    "haveFamilyRelationship": "boolean",
    "relationshipWithSeller": "string",
    "borrowingMoneyForClosing": "boolean",
    "borrowedFundsAmount": "decimal",
    "borrowedFundsSource": "string",
    "applyingForMortgageOnOther": "boolean",
    "applyingForCreditOnOther": "boolean",
    "otherCreditAmount": "decimal",
    "otherCreditType": "string",
    "subjectToLien": "boolean",
    "lienDetails": "string"
  },
  "finances": {
    "coSignerOnOtherDebt": "boolean",
    "coSignerDebtDetails": "string",
    "outstandingJudgments": "boolean",
    "judgmentDetails": "string",
    "currentlyDelinquent": "boolean",
    "delinquencyDetails": "string",
    "partyToLawsuit": "boolean",
    "lawsuitDetails": "string",
    "conveyedTitleInLieu": "boolean",
    "deedInLieuDetails": "string",
    "preforeclosureShortSale": "boolean",
    "shortSaleDetails": "string",
    "foreclosureProperty": "boolean",
    "foreclosureDetails": "string",
    "declaredBankruptcy": "boolean",
    "bankruptcyType": "chapter_7 | chapter_11 | chapter_12 | chapter_13",
    "bankruptcyDetails": "string"
  },
  "bankruptcyHistory": {
    "chapter7": {
      "declared": "boolean",
      "filingDate": "YYYY-MM-DD",
      "dischargeDate": "YYYY-MM-DD"
    },
    "chapter11": {
      "declared": "boolean",
      "filingDate": "YYYY-MM-DD",
      "dischargeDate": "YYYY-MM-DD"
    },
    "chapter12": {
      "declared": "boolean",
      "filingDate": "YYYY-MM-DD",
      "dischargeDate": "YYYY-MM-DD"
    },
    "chapter13": {
      "declared": "boolean",
      "filingDate": "YYYY-MM-DD",
      "dischargeDate": "YYYY-MM-DD"
    }
  }
}
```

**Response:** `200 OK`

### 9.2 Get Declarations

Retrieves declarations for a borrower.

**Endpoint:** `GET /applications/{applicationId}/borrowers/{borrowerId}/declarations`

---

## 10. Demographics Endpoints

### 10.1 Save Demographics

Saves voluntary demographic information (URLA Section 9).

**Endpoint:** `PUT /applications/{applicationId}/borrowers/{borrowerId}/demographics`

**Request Body:**
```json
{
  "collectionMethod": "face_to_face | telephone | fax | email | internet",
  "ethnicity": {
    "hispanicOrLatino": "boolean",
    "mexican": "boolean",
    "puertoRican": "boolean",
    "cuban": "boolean",
    "otherHispanic": "boolean",
    "otherHispanicText": "string",
    "notHispanicOrLatino": "boolean",
    "notProvided": "boolean"
  },
  "race": {
    "americanIndian": "boolean",
    "americanIndianTribe": "string",
    "asian": "boolean",
    "asianIndian": "boolean",
    "chinese": "boolean",
    "filipino": "boolean",
    "japanese": "boolean",
    "korean": "boolean",
    "vietnamese": "boolean",
    "otherAsian": "boolean",
    "otherAsianText": "string",
    "blackOrAfricanAmerican": "boolean",
    "pacificIslander": "boolean",
    "nativeHawaiian": "boolean",
    "guamanianOrChamorro": "boolean",
    "samoan": "boolean",
    "otherPacificIslander": "boolean",
    "otherPacificIslanderText": "string",
    "white": "boolean",
    "notProvided": "boolean"
  },
  "sex": "female | male | not_provided"
}
```

**Response:** `200 OK`

---

## 11. Section Management Endpoints

### 11.1 Get Section Status

Retrieves status of all application sections.

**Endpoint:** `GET /applications/{applicationId}/sections`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "sections": [
      {
        "sectionCode": "borrower_info",
        "sectionName": "Borrower Information",
        "order": 1,
        "status": "completed",
        "completionPercentage": 100,
        "isRequired": true,
        "isApplicable": true,
        "validationStatus": "valid",
        "validationErrors": [],
        "validationWarnings": [],
        "startedAt": "ISO8601",
        "completedAt": "ISO8601"
      },
      {
        "sectionCode": "employment_income",
        "sectionName": "Employment & Income",
        "order": 4,
        "status": "in_progress",
        "completionPercentage": 60,
        "isRequired": true,
        "isApplicable": true,
        "validationStatus": "invalid",
        "validationErrors": [
          {
            "field": "employment.startDate",
            "message": "Employment start date is required"
          }
        ],
        "validationWarnings": []
      }
    ],
    "overallProgress": {
      "completionPercentage": 45,
      "sectionsCompleted": 3,
      "sectionsTotal": 9,
      "canSubmit": false,
      "blockers": [
        "Employment & Income section incomplete",
        "Declarations section not started"
      ]
    }
  }
}
```

### 11.2 Validate Section

Validates a specific section.

**Endpoint:** `POST /applications/{applicationId}/sections/{sectionCode}/validate`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "sectionCode": "employment_income",
    "isValid": false,
    "errors": [
      {
        "field": "borrowers[0].employment[0].startDate",
        "code": "REQUIRED_FIELD",
        "message": "Employment start date is required"
      }
    ],
    "warnings": [
      {
        "field": "borrowers[0].employment[0].employer.phone",
        "code": "RECOMMENDED_FIELD",
        "message": "Employer phone number is recommended for VOE"
      }
    ]
  }
}
```

### 11.3 Complete Section

Marks a section as complete after validation.

**Endpoint:** `POST /applications/{applicationId}/sections/{sectionCode}/complete`

**Response:** `200 OK`

---

## 12. Pre-Qualification Endpoints

### 12.1 Calculate Pre-Qualification

Runs pre-qualification calculation.

**Endpoint:** `POST /applications/{applicationId}/prequalification/calculate`

**Request Body:**
```json
{
  "prequalType": "quick | standard | verified | non_qm",
  "overrides": {
    "creditScore": "integer",
    "totalMonthlyIncome": "decimal",
    "totalMonthlyDebt": "decimal",
    "downPaymentAmount": "decimal"
  },
  "loanScenario": {
    "propertyType": "single_family",
    "propertyUse": "primary_residence",
    "propertyState": "TX",
    "loanPurpose": "purchase",
    "loanAmount": "decimal",
    "purchasePrice": "decimal"
  }
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "prequalType": "standard",
    "resultStatus": "qualified",
    "inputs": {
      "creditScore": 745,
      "totalMonthlyIncome": 8750.00,
      "totalMonthlyDebt": 2500.00,
      "totalAssets": 150000.00
    },
    "results": {
      "maxPurchasePrice": 525000.00,
      "maxLoanAmount": 420000.00,
      "maxMonthlyPayment": 2800.00,
      "frontEndDTI": 32.00,
      "backEndDTI": 43.00,
      "maxLTV": 80.00
    },
    "cashRequired": {
      "minDownPayment": 105000.00,
      "minDownPaymentPercent": 20.00,
      "estimatedClosingCosts": 12500.00,
      "estimatedPrepaids": 5000.00,
      "totalCashRequired": 122500.00
    },
    "qualifiedPrograms": [
      {
        "programCode": "CONV30",
        "programName": "Conventional 30-Year Fixed",
        "maxLoanAmount": 420000.00,
        "estimatedRate": 6.75,
        "estimatedPayment": 2725.00,
        "isRecommended": true
      },
      {
        "programCode": "CONV15",
        "programName": "Conventional 15-Year Fixed",
        "maxLoanAmount": 350000.00,
        "estimatedRate": 6.25,
        "estimatedPayment": 3010.00,
        "isRecommended": false
      }
    ],
    "conditions": [
      "Verify employment history of 2+ years",
      "Verify assets for down payment and closing costs"
    ],
    "warnings": [],
    "validity": {
      "validFrom": "ISO8601",
      "validUntil": "ISO8601",
      "daysValid": 90
    }
  }
}
```

### 12.2 Generate Pre-Qual Letter

Generates a pre-qualification letter.

**Endpoint:** `POST /applications/{applicationId}/prequalification/{prequalId}/letter`

**Request Body:**
```json
{
  "letterType": "standard | detailed",
  "purchasePrice": "decimal (optional override)",
  "loanAmount": "decimal (optional override)",
  "expirationDays": "integer (default: 90)"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "letterDocumentId": "uuid",
    "letterUrl": "https://api.los.company.com/v1/documents/uuid/download",
    "generatedAt": "ISO8601",
    "expiresAt": "ISO8601"
  }
}
```

---

## 13. E-Consent & Authorization Endpoints

### 13.1 Get Consent Requirements

Retrieves required consents for application.

**Endpoint:** `GET /applications/{applicationId}/consents/required`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "requiredConsents": [
      {
        "consentType": "econsent",
        "consentName": "E-Sign Act Consent",
        "description": "Consent to receive documents electronically",
        "version": "2.1",
        "documentUrl": "/documents/consents/econsent-v2.1.pdf",
        "isRequired": true,
        "obtained": false
      },
      {
        "consentType": "credit_authorization",
        "consentName": "Credit Report Authorization",
        "description": "Authorization to pull credit report",
        "version": "1.3",
        "documentUrl": "/documents/consents/credit-auth-v1.3.pdf",
        "isRequired": true,
        "obtained": false
      }
    ]
  }
}
```

### 13.2 Submit Consent

Records consent/authorization.

**Endpoint:** `POST /applications/{applicationId}/consents`

**Request Body:**
```json
{
  "borrowerId": "uuid",
  "consentType": "econsent | credit_authorization | privacy_policy | terms_of_use",
  "consentVersion": "string",
  "consentGiven": "boolean",
  "consentMethod": "checkbox | electronic_signature | click_accept",
  "signature": {
    "signatureType": "typed | drawn",
    "signatureData": "string (base64 for drawn)"
  }
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "consentType": "econsent",
    "consentGiven": true,
    "consentTimestamp": "ISO8601",
    "ipAddress": "192.168.1.1"
  }
}
```

---

## 14. Document Upload Endpoints

### 14.1 Get Upload URL

Gets pre-signed URL for document upload.

**Endpoint:** `POST /applications/{applicationId}/documents/upload-url`

**Request Body:**
```json
{
  "borrowerId": "uuid",
  "documentType": "paystub | w2 | bank_statement | tax_return | other",
  "documentCategory": "income | assets | employment | identity | other",
  "originalFilename": "string",
  "fileSizeBytes": "integer",
  "mimeType": "application/pdf | image/jpeg | image/png"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "uploadId": "uuid",
    "uploadUrl": "https://s3.amazonaws.com/bucket/path?signature=xxx",
    "uploadMethod": "PUT",
    "uploadHeaders": {
      "Content-Type": "application/pdf",
      "x-amz-server-side-encryption": "AES256"
    },
    "expiresAt": "ISO8601"
  }
}
```

### 14.2 Confirm Upload

Confirms document upload completion.

**Endpoint:** `POST /applications/{applicationId}/documents/confirm`

**Request Body:**
```json
{
  "uploadId": "uuid",
  "borrowerId": "uuid",
  "documentType": "paystub",
  "documentCategory": "income",
  "documentPurpose": "income_verification",
  "documentDate": "YYYY-MM-DD"
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "documentType": "paystub",
    "originalFilename": "paystub_jan2024.pdf",
    "status": "uploaded",
    "uploadedAt": "ISO8601",
    "virusScanStatus": "pending"
  }
}
```

### 14.3 List Documents

Lists documents for application.

**Endpoint:** `GET /applications/{applicationId}/documents`

**Query Parameters:**
| Parameter | Type | Description |
|-----------|------|-------------|
| borrowerId | uuid | Filter by borrower |
| documentType | string | Filter by type |
| category | string | Filter by category |
| status | string | Filter by status |

**Response:** `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "borrowerId": "uuid",
      "documentType": "paystub",
      "documentCategory": "income",
      "originalFilename": "paystub_jan2024.pdf",
      "fileExtension": "pdf",
      "fileSizeBytes": 245678,
      "pageCount": 2,
      "status": "verified",
      "uploadedAt": "ISO8601",
      "verification": {
        "isVerified": true,
        "verifiedBy": "uuid",
        "verifiedAt": "ISO8601"
      }
    }
  ]
}
```

### 14.4 Download Document

Gets download URL for document.

**Endpoint:** `GET /applications/{applicationId}/documents/{documentId}/download`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "downloadUrl": "https://s3.amazonaws.com/bucket/path?signature=xxx",
    "expiresAt": "ISO8601"
  }
}
```

### 14.5 Delete Document

Deletes an uploaded document.

**Endpoint:** `DELETE /applications/{applicationId}/documents/{documentId}`

**Response:** `204 No Content`

---

## 15. Application Submission

### 15.1 Validate for Submission

Validates entire application for submission.

**Endpoint:** `POST /applications/{applicationId}/validate`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "canSubmit": false,
    "validationResult": "invalid",
    "errors": [
      {
        "section": "employment_income",
        "field": "borrowers[0].employment[0].startDate",
        "code": "REQUIRED_FIELD",
        "message": "Employment start date is required",
        "severity": "error"
      }
    ],
    "warnings": [
      {
        "section": "assets_liabilities",
        "field": "borrowers[0].assets",
        "code": "INSUFFICIENT_ASSETS",
        "message": "Assets may be insufficient for down payment and closing costs",
        "severity": "warning"
      }
    ],
    "missingConsents": [
      "credit_authorization"
    ],
    "missingDocuments": [
      {
        "documentType": "paystub",
        "borrowerId": "uuid",
        "borrowerName": "John Doe"
      }
    ],
    "sectionsIncomplete": [
      "employment_income",
      "declarations"
    ]
  }
}
```

### 15.2 Submit Application

Submits completed application.

**Endpoint:** `POST /applications/{applicationId}/submit`

**Request Body:**
```json
{
  "submissionAcknowledgments": {
    "informationAccurate": true,
    "authorizeVerification": true,
    "agreesToTerms": true
  },
  "electronicSignature": {
    "signatureType": "typed",
    "signatureValue": "John M Doe",
    "signedAt": "ISO8601"
  }
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "applicationId": "uuid",
    "applicationNumber": "2024-00001234",
    "status": "submitted",
    "submittedAt": "ISO8601",
    "loanId": "uuid",
    "loanNumber": "LN-2024-00001234",
    "nextSteps": [
      "Your application has been submitted for review",
      "You will receive a confirmation email shortly",
      "Your loan officer will contact you within 24 hours"
    ],
    "estimatedClosingDate": "2024-04-15"
  }
}
```

---

## 16. Application Recovery

### 16.1 Validate Resume Token

Validates resume token and returns application summary.

**Endpoint:** `GET /applications/resume/{token}`

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "applicationId": "uuid",
    "applicationNumber": "2024-00001234",
    "borrowerName": "John Doe",
    "borrowerEmail": "john@example.com",
    "lastActivityAt": "ISO8601",
    "completionPercentage": 45,
    "currentSection": "employment_income",
    "tokenExpiresAt": "ISO8601"
  }
}
```

### 16.2 Resume Application

Resumes application after email verification.

**Endpoint:** `POST /applications/resume`

**Request Body:**
```json
{
  "token": "encrypted_token",
  "verificationCode": "123456"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "applicationId": "uuid",
    "sessionToken": "jwt_token",
    "redirectUrl": "https://pos.company.com/apply/{applicationId}/employment_income"
  }
}
```

---

## 17. Webhooks / Events Published

The POS module publishes the following events:

### Event Types

| Event | Description | Payload |
|-------|-------------|---------|
| `application.created` | New application started | Application summary |
| `application.updated` | Application data changed | Changed fields |
| `application.section.completed` | Section marked complete | Section details |
| `application.prequalified` | Pre-qual completed | PreQual results |
| `application.submitted` | Application submitted | Full application |
| `application.abandoned` | Application marked abandoned | Application ID, reason |
| `borrower.added` | Co-borrower added | Borrower summary |
| `document.uploaded` | Document uploaded | Document details |
| `consent.provided` | Consent recorded | Consent type, timestamp |

### Webhook Payload Format

```json
{
  "eventId": "uuid",
  "eventType": "application.submitted",
  "eventTimestamp": "ISO8601",
  "applicationId": "uuid",
  "applicationNumber": "2024-00001234",
  "payload": {
    // Event-specific data
  },
  "metadata": {
    "source": "pos",
    "version": "1.0",
    "correlationId": "uuid"
  }
}
```

---

## 18. Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `VALIDATION_ERROR` | 400 | Request validation failed |
| `INVALID_FORMAT` | 400 | Field format invalid |
| `REQUIRED_FIELD` | 400 | Required field missing |
| `UNAUTHORIZED` | 401 | Authentication required |
| `FORBIDDEN` | 403 | Permission denied |
| `NOT_FOUND` | 404 | Resource not found |
| `APPLICATION_NOT_FOUND` | 404 | Application does not exist |
| `BORROWER_NOT_FOUND` | 404 | Borrower does not exist |
| `DOCUMENT_NOT_FOUND` | 404 | Document does not exist |
| `CONFLICT` | 409 | Resource conflict |
| `APPLICATION_LOCKED` | 409 | Application is locked for editing |
| `ALREADY_SUBMITTED` | 409 | Application already submitted |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Internal server error |
| `SERVICE_UNAVAILABLE` | 503 | Service temporarily unavailable |

---

## 19. Rate Limits

| Endpoint Category | Rate Limit |
|-------------------|------------|
| Application CRUD | 100/minute |
| Document Upload | 20/minute |
| Pre-qualification | 10/minute |
| Validation | 30/minute |
| Search/List | 60/minute |

Rate limit headers returned:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640000000
```
