# Module 03: Loan Product & Pricing Engine - Integrations

## Document Control
- **Version**: 1.0.0
- **Last Updated**: 2025-01-15
- **Owner**: Product & Pricing Team
- **Classification**: Confidential

---

## Overview

The Pricing Engine integrates with multiple external systems for rate data acquisition, lock submission, and investor communication. This document details all integration points, data flows, and technical specifications.

---

## 1. Product & Pricing Platform Integrations

### 1.1 Optimal Blue Integration

Optimal Blue is the primary Product & Pricing Engine (PPE) for rate sheet aggregation and real-time pricing.

#### 1.1.1 Connection Configuration

```yaml
optimal_blue:
  environment: production
  base_url: https://api.optimalblue.com/v2
  authentication:
    type: oauth2
    token_endpoint: https://auth.optimalblue.com/oauth/token
    client_id: ${OB_CLIENT_ID}
    client_secret: ${OB_CLIENT_SECRET}
    scope: pricing locks
  rate_limits:
    requests_per_minute: 120
    concurrent_connections: 10
  timeouts:
    connect: 5000ms
    read: 30000ms
  retry:
    max_attempts: 3
    backoff_multiplier: 2
    initial_delay: 1000ms
```

#### 1.1.2 Rate Sheet Import

**Endpoint:** `POST /api/optimalblue/rate-sheets/import`

**Trigger Methods:**
1. Scheduled (every 15 minutes during market hours)
2. Manual refresh
3. Webhook on OB rate sheet publication

**Request Flow:**

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│  Scheduler  │────▶│  Import Job  │────▶│  Optimal Blue   │
└─────────────┘     └──────────────┘     └─────────────────┘
                           │                      │
                           │◀─────────────────────┘
                           │     Rate Sheet Data
                           ▼
                    ┌──────────────┐
                    │   Transform  │
                    │   & Validate │
                    └──────────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │   Database   │
                    │    Store     │
                    └──────────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │  Event Bus   │
                    │  Publish     │
                    └──────────────┘
```

**API Call - Get Rate Sheet:**

```json
// Request to Optimal Blue
POST https://api.optimalblue.com/v2/pricing/ratesheet
{
  "originatorId": "12345",
  "channelId": "RETAIL",
  "effectiveDate": "2025-01-15",
  "lockPeriods": [15, 30, 45, 60, 75, 90],
  "products": ["CONV30", "CONV15", "JUMBO30"],
  "includeAdjustments": true
}

// Response
{
  "rateSheetId": "RS-2025-01-15-08:00:00",
  "effectiveDateTime": "2025-01-15T08:00:00-05:00",
  "products": [
    {
      "productCode": "CONV30",
      "productName": "Conventional 30 Year Fixed",
      "investorId": "FNMA",
      "rates": [
        {
          "noteRate": 6.500,
          "prices": {
            "15": 101.875,
            "30": 101.750,
            "45": 101.625,
            "60": 101.500
          },
          "armMargin": null,
          "parRate": false
        },
        {
          "noteRate": 6.625,
          "prices": {
            "15": 102.125,
            "30": 102.000,
            "45": 101.875,
            "60": 101.750
          },
          "parRate": true
        }
      ],
      "adjustments": [
        {
          "adjustmentId": "LLPA-LTV-FICO",
          "name": "LTV/FICO Adjustment",
          "matrix": [
            {
              "ltvMin": 80.01,
              "ltvMax": 85.00,
              "ficoMin": 700,
              "ficoMax": 719,
              "adjustment": -0.750
            }
          ]
        }
      ]
    }
  ]
}
```

**Transformation Logic:**

```python
def transform_ob_rate_sheet(ob_response):
    """Transform Optimal Blue response to internal format"""

    rate_sheet = {
        "rate_sheet_id": ob_response["rateSheetId"],
        "source_type": "OPTIMAL_BLUE",
        "effective_date": parse_date(ob_response["effectiveDateTime"]),
        "effective_time": parse_time(ob_response["effectiveDateTime"]),
        "rows": []
    }

    for product in ob_response["products"]:
        investor_product = map_ob_product_to_internal(product["productCode"])

        for rate_data in product["rates"]:
            row = {
                "investor_product_id": investor_product.id,
                "note_rate": rate_data["noteRate"],
                "par_rate_indicator": rate_data["parRate"],
                "arm_margin": rate_data.get("armMargin")
            }

            # Map lock period prices
            for period, price in rate_data["prices"].items():
                row[f"price_{period}_day"] = price

            rate_sheet["rows"].append(row)

    return rate_sheet
```

#### 1.1.3 Real-Time Pricing

**Endpoint:** `POST /api/optimalblue/price`

```json
// Request to Optimal Blue
{
  "originatorId": "12345",
  "channelId": "RETAIL",
  "scenario": {
    "loanAmount": 500000,
    "propertyValue": 625000,
    "ltv": 80.00,
    "cltv": 80.00,
    "fico": 740,
    "propertyType": "SFR",
    "occupancy": "PRIMARY",
    "loanPurpose": "PURCHASE",
    "state": "CA",
    "county": "Los Angeles",
    "units": 1
  },
  "products": ["CONV30"],
  "lockPeriods": [30, 45, 60]
}

// Response
{
  "pricingId": "PRC-2025-01-15-123456",
  "pricedAt": "2025-01-15T14:30:00Z",
  "expiresAt": "2025-01-15T14:45:00Z",
  "results": [
    {
      "productCode": "CONV30",
      "investorId": "FNMA",
      "eligible": true,
      "rates": [
        {
          "noteRate": 6.750,
          "lockPeriod": 30,
          "basePrice": 102.000,
          "adjustments": [
            {
              "code": "LLPA_LTV_FICO",
              "description": "LTV/FICO 75.01-80 / 740-759",
              "value": -0.250
            }
          ],
          "totalAdjustments": -0.250,
          "netPrice": 101.750,
          "monthlyPayment": 3243.12
        }
      ]
    }
  ]
}
```

#### 1.1.4 Lock Submission to Optimal Blue

```json
// Lock Request to Optimal Blue
POST https://api.optimalblue.com/v2/locks
{
  "originatorId": "12345",
  "loanId": "LOAN-2025-001234",
  "pricingId": "PRC-2025-01-15-123456",
  "productCode": "CONV30",
  "investorId": "FNMA",
  "noteRate": 6.750,
  "lockPeriod": 30,
  "scenario": { ... },
  "requestedBy": "john.originator@lender.com"
}

// Response
{
  "lockId": "OB-LOCK-2025-001234",
  "confirmationNumber": "FNMA-2025-01-15-12345",
  "status": "CONFIRMED",
  "lockedAt": "2025-01-15T14:35:00Z",
  "expirationDate": "2025-02-14",
  "noteRate": 6.750,
  "netPrice": 101.750
}
```

### 1.2 Polly Integration (Alternative PPE)

Polly serves as a secondary/backup PPE option.

#### 1.2.1 Connection Configuration

```yaml
polly:
  environment: production
  base_url: https://api.polly.io/v3
  authentication:
    type: api_key
    header_name: X-API-Key
    api_key: ${POLLY_API_KEY}
  features:
    real_time_pricing: true
    rate_sheet_import: true
    lock_submission: true
    best_execution: true
```

#### 1.2.2 Polly API Calls

**Get Pricing:**

```json
// Request
POST https://api.polly.io/v3/pricing/quote
{
  "clientId": "LENDER123",
  "loan": {
    "amount": 500000,
    "term": 360,
    "purpose": "Purchase",
    "type": "Conventional",
    "amortization": "Fixed"
  },
  "property": {
    "type": "SingleFamily",
    "occupancy": "PrimaryResidence",
    "value": 625000,
    "state": "CA",
    "county": "Los Angeles"
  },
  "borrower": {
    "creditScore": 740,
    "dti": 38.5
  },
  "lockDays": [30, 45, 60]
}

// Response
{
  "quoteId": "Q-2025-01-15-ABC123",
  "timestamp": "2025-01-15T14:30:00Z",
  "validUntil": "2025-01-15T14:45:00Z",
  "products": [
    {
      "id": "PROD-CONV30-FNMA",
      "name": "Conventional 30yr Fixed",
      "investor": "Fannie Mae",
      "rates": [
        {
          "rate": 6.750,
          "prices": {
            "30": { "price": 101.750, "payment": 3243.12 },
            "45": { "price": 101.625, "payment": 3243.12 },
            "60": { "price": 101.500, "payment": 3243.12 }
          }
        }
      ],
      "adjustments": [...]
    }
  ]
}
```

### 1.3 Direct Investor Rate Feeds

For investors providing direct rate feeds outside of PPE platforms.

#### 1.3.1 SFTP Rate Import

```yaml
investor_sftp_feeds:
  abc_capital:
    host: sftp.abccapital.com
    port: 22
    username: ${ABC_SFTP_USER}
    private_key: ${ABC_SFTP_KEY}
    remote_path: /outbound/rates/
    file_pattern: "RATES_*.csv"
    schedule: "0 7,10,13,16 * * 1-5"  # 4x daily on business days
    file_format:
      type: csv
      delimiter: ","
      header_row: true
      columns:
        - name: product_code
          position: 0
        - name: note_rate
          position: 1
          type: decimal
        - name: price_15
          position: 2
          type: decimal
        - name: price_30
          position: 3
          type: decimal
```

#### 1.3.2 API Direct Feed

```yaml
xyz_investor_api:
  base_url: https://api.xyzinvestor.com
  authentication:
    type: mutual_tls
    client_cert: ${XYZ_CLIENT_CERT}
    client_key: ${XYZ_CLIENT_KEY}
  endpoints:
    rate_sheet: /v1/wholesale/rates
    pricing: /v1/wholesale/price
    lock: /v1/wholesale/locks
```

---

## 2. Investor Lock Desk Integrations

### 2.1 Fannie Mae Integration

#### 2.1.1 Loan Delivery via Desktop Underwriter (DU)

```json
// DU Submission for Commitment
{
  "caseFileId": "1234567890",
  "commitmentRequest": {
    "commitmentType": "MANDATORY",
    "lockPeriod": 30,
    "deliveryExpirationDate": "2025-02-28",
    "sellerServicerNumber": "12345",
    "loanInformation": {
      "loanAmount": 500000,
      "noteRate": 6.750,
      "loanTerm": 360,
      "productCode": "FN30"
    },
    "pricing": {
      "basePrice": 102.000,
      "adjustments": -0.250,
      "netPrice": 101.750,
      "srpRate": 1.000
    }
  }
}
```

#### 2.1.2 Fannie Mae Connect API

```yaml
fannie_mae:
  environment: production
  connect_url: https://connect.fanniemae.com
  authentication:
    type: oauth2
    authority: https://auth.fanniemae.com
    client_id: ${FNMA_CLIENT_ID}
    client_secret: ${FNMA_CLIENT_SECRET}
  services:
    du: Desktop Underwriter
    lpa: Loan Product Advisor
    crs: Collateral Rep and Warranty
    edelivery: Electronic Delivery
```

### 2.2 Freddie Mac Integration

#### 2.2.1 Loan Product Advisor (LPA) Commitment

```json
// LPA Commitment Request
{
  "lpaKeyNumber": "9876543210",
  "commitmentDetails": {
    "productIdentifier": "FR30FX",
    "commitmentPeriod": 60,
    "deliveryType": "CASH",
    "sellerNumber": "54321",
    "loanTerms": {
      "unpaidPrincipalBalance": 500000,
      "interestRate": 6.750,
      "originalLoanTerm": 360
    },
    "pricing": {
      "price": 101.750,
      "servicingFee": 0.25
    }
  }
}
```

### 2.3 Non-Agency Investor Lock Submission

#### 2.3.1 Generic Lock API Integration

```json
// Standard Lock Request Format
POST https://api.investor.com/v1/locks
Authorization: Bearer {token}

{
  "transactionId": "TXN-2025-001234",
  "lockRequest": {
    "lenderLoanNumber": "LOAN-2025-001234",
    "investorProductCode": "INV-PROD-001",
    "noteRate": 7.250,
    "lockPeriodDays": 45,
    "loanAmount": 750000,
    "expectedDeliveryDate": "2025-03-01",
    "scenario": {
      "ltv": 75.00,
      "creditScore": 720,
      "propertyType": "SFR",
      "occupancy": "INVESTMENT",
      "documentationType": "DSCR"
    },
    "pricing": {
      "basePrice": 100.500,
      "adjustments": [
        { "code": "DSCR_ADJ", "value": -0.250 },
        { "code": "INV_PROP", "value": -0.500 }
      ],
      "netPrice": 99.750
    }
  }
}

// Response
{
  "lockId": "INV-LOCK-2025-00567",
  "confirmationNumber": "CONFIRM-ABC123",
  "status": "LOCKED",
  "lockDate": "2025-01-15T15:00:00Z",
  "expirationDate": "2025-03-01",
  "pricing": {
    "confirmedPrice": 99.750,
    "priceVarianceFromRequest": 0.000
  }
}
```

#### 2.3.2 Lock Extension API

```json
// Extension Request
POST https://api.investor.com/v1/locks/{lockId}/extend
{
  "extensionDays": 15,
  "reason": "APPRAISAL_DELAY",
  "feeAcknowledged": true
}

// Response
{
  "extensionId": "EXT-2025-00789",
  "newExpirationDate": "2025-03-16",
  "extensionFee": {
    "rate": 0.0333,
    "amount": 3749.25
  },
  "priceAdjustment": -0.125
}
```

---

## 3. Internal Event Publishing

### 3.1 Event Catalog

| Event Name | Trigger | Payload Summary |
|------------|---------|-----------------|
| `rate_sheet.imported` | Rate sheet successfully imported | sheet_id, investor, product_count |
| `rate_sheet.import_failed` | Rate sheet import failure | error_details, investor |
| `pricing.calculated` | Loan pricing completed | pricing_id, loan_id, options_count |
| `rate.lock_requested` | Lock request submitted | lock_id, loan_id, rate, price |
| `rate.locked` | Lock confirmed | lock_id, confirmation_number |
| `rate.lock_denied` | Lock request denied | lock_id, reason |
| `rate.extended` | Lock extension applied | lock_id, new_expiration, fee |
| `rate.extension_denied` | Extension denied | lock_id, reason |
| `rate.expired` | Lock expired | lock_id, original_expiration |
| `rate.cancelled` | Lock cancelled | lock_id, reason, cancelled_by |
| `rate.float_down` | Float down exercised | lock_id, old_rate, new_rate |
| `rate.renegotiated` | Lock renegotiated/relocked | new_lock_id, original_lock_id |
| `best_execution.completed` | BE analysis complete | analysis_id, recommended_investor |
| `margin.calculated` | Margin calculation | loan_id, margin, lo_comp |

### 3.2 Event Schema Examples

**rate.locked Event:**

```json
{
  "eventId": "evt-uuid-001",
  "eventType": "rate.locked",
  "eventVersion": "1.0",
  "timestamp": "2025-01-15T15:00:00.123Z",
  "source": "pricing-engine",
  "correlationId": "corr-uuid-001",
  "data": {
    "lockId": "lock-uuid-001",
    "lockNumber": "LK2501150001",
    "loanId": "loan-uuid-001",
    "loanNumber": "LOAN-2025-001234",
    "investorId": "inv-uuid-001",
    "investorName": "Fannie Mae",
    "productId": "prod-uuid-001",
    "productCode": "CONV30FIX",
    "lockType": "INITIAL",
    "noteRate": 6.750,
    "lockPeriodDays": 30,
    "lockDate": "2025-01-15T15:00:00Z",
    "lockExpirationDate": "2025-02-14",
    "pricing": {
      "basePrice": 102.000,
      "totalAdjustments": -0.250,
      "netPrice": 101.750,
      "lenderMargin": 1.125,
      "finalInvestorPrice": 100.625
    },
    "confirmationNumber": "FN-2025011500123",
    "requestedBy": {
      "userId": "user-uuid-001",
      "userName": "John Originator"
    },
    "confirmedBy": {
      "userId": "user-uuid-002",
      "userName": "Sarah LockDesk"
    }
  },
  "metadata": {
    "tenantId": "tenant-001",
    "branchId": "branch-001"
  }
}
```

**rate.expired Event:**

```json
{
  "eventId": "evt-uuid-002",
  "eventType": "rate.expired",
  "eventVersion": "1.0",
  "timestamp": "2025-02-15T00:00:01.000Z",
  "source": "pricing-engine",
  "data": {
    "lockId": "lock-uuid-001",
    "lockNumber": "LK2501150001",
    "loanId": "loan-uuid-001",
    "loanNumber": "LOAN-2025-001234",
    "previousStatus": "CONFIRMED",
    "expiredAt": "2025-02-14",
    "daysOverdue": 1,
    "relockOptions": {
      "relockAvailable": true,
      "relockDeadline": "2025-02-21",
      "worseCasePricingApplies": true
    },
    "loanStatus": "UNDERWRITING",
    "originalLockDetails": {
      "noteRate": 6.750,
      "netPrice": 101.750,
      "lockDate": "2025-01-15"
    }
  }
}
```

### 3.3 Event Bus Configuration

```yaml
event_bus:
  type: kafka
  clusters:
    primary:
      bootstrap_servers:
        - kafka-1.internal:9092
        - kafka-2.internal:9092
        - kafka-3.internal:9092
      security_protocol: SASL_SSL
      sasl_mechanism: SCRAM-SHA-512

  topics:
    pricing_events:
      name: los.pricing.events
      partitions: 12
      replication_factor: 3
      retention_ms: 604800000  # 7 days

    lock_events:
      name: los.locks.events
      partitions: 12
      replication_factor: 3
      retention_ms: 2592000000  # 30 days

  producer:
    acks: all
    retries: 3
    batch_size: 16384
    linger_ms: 5
    compression_type: snappy
    idempotence: true

  consumer_groups:
    notification_service:
      topics: [los.pricing.events, los.locks.events]
      auto_offset_reset: earliest

    audit_service:
      topics: [los.pricing.events, los.locks.events]
      auto_offset_reset: earliest

    loan_service:
      topics: [los.locks.events]
      auto_offset_reset: earliest
```

---

## 4. Notification Integrations

### 4.1 Lock Desk Notifications

#### 4.1.1 Email Notifications

```yaml
notifications:
  email:
    provider: sendgrid
    api_key: ${SENDGRID_API_KEY}
    templates:
      lock_requested:
        template_id: d-abc123456
        subject: "Rate Lock Request: {{lock_number}} - {{borrower_name}}"
        recipients: [lock_desk@lender.com]

      lock_confirmed:
        template_id: d-def789012
        subject: "Lock Confirmed: {{lock_number}} - {{note_rate}}%"
        recipients: [{{lo_email}}, {{processor_email}}]

      lock_expiring_soon:
        template_id: d-ghi345678
        subject: "Lock Expiring in {{days_remaining}} days: {{lock_number}}"
        recipients: [{{lo_email}}, {{processor_email}}, lock_desk@lender.com]
        send_at:
          - days_before: 7
          - days_before: 3
          - days_before: 1

      lock_expired:
        template_id: d-jkl901234
        subject: "URGENT: Lock Expired - {{lock_number}}"
        recipients: [{{lo_email}}, {{processor_email}}, {{branch_manager_email}}]
```

#### 4.1.2 SMS/Push Notifications

```yaml
notifications:
  sms:
    provider: twilio
    account_sid: ${TWILIO_SID}
    auth_token: ${TWILIO_TOKEN}
    from_number: "+1234567890"
    templates:
      lock_confirmed: "Lock confirmed for {{borrower_name}}: {{note_rate}}% exp {{expiration_date}}"
      lock_expiring: "Lock {{lock_number}} expires in {{days_remaining}} days"

  push:
    provider: firebase
    project_id: los-notifications
    events:
      - lock_confirmed
      - lock_expiring_soon
      - lock_expired
      - rate_alert
```

### 4.2 Rate Alert System

```json
// Rate Alert Subscription
{
  "alertId": "alert-uuid-001",
  "userId": "user-uuid-001",
  "alertType": "RATE_THRESHOLD",
  "conditions": {
    "productCode": "CONV30FIX",
    "investorId": "inv-uuid-001",
    "triggerType": "RATE_DROPS_BELOW",
    "triggerValue": 6.500,
    "lockPeriod": 30
  },
  "notifications": {
    "email": true,
    "sms": true,
    "push": true
  },
  "active": true,
  "expiresAt": "2025-02-15"
}

// Rate Alert Trigger Event
{
  "eventType": "rate_alert.triggered",
  "data": {
    "alertId": "alert-uuid-001",
    "userId": "user-uuid-001",
    "triggeredAt": "2025-01-20T08:15:00Z",
    "currentRate": 6.375,
    "thresholdRate": 6.500,
    "product": "Conventional 30-Year Fixed",
    "investor": "Fannie Mae"
  }
}
```

---

## 5. Market Data Integrations

### 5.1 Treasury Rate Feeds

```yaml
market_data:
  treasury_rates:
    provider: fred  # Federal Reserve Economic Data
    api_key: ${FRED_API_KEY}
    series:
      - id: DGS10
        name: 10-Year Treasury
        frequency: daily
      - id: DGS30
        name: 30-Year Treasury
        frequency: daily
    schedule: "0 9,12,15 * * 1-5"
```

### 5.2 MBS Pricing Feeds

```yaml
market_data:
  mbs_pricing:
    provider: tradeweb
    connection:
      type: fix
      host: fix.tradeweb.com
      port: 9876
      sender_comp_id: LENDER123
      target_comp_id: TRADEWEB
    securities:
      - FNMA_30YR_CURRENT
      - FNMA_15YR_CURRENT
      - GNMA_30YR_CURRENT
    update_frequency: real_time
```

---

## 6. Data Synchronization

### 6.1 Loan Data Sync

The Pricing Engine receives loan data updates from the core Loan module.

```json
// Loan Update Event (consumed)
{
  "eventType": "loan.updated",
  "data": {
    "loanId": "loan-uuid-001",
    "updatedFields": [
      "loan_amount",
      "property_value",
      "credit_score"
    ],
    "newValues": {
      "loan_amount": 505000,
      "property_value": 630000,
      "credit_score": 735
    },
    "previousValues": {
      "loan_amount": 500000,
      "property_value": 625000,
      "credit_score": 740
    }
  }
}
```

**Pricing Engine Response:**

```
1. Check if loan has active lock
2. If locked:
   a. Calculate impact of changes
   b. If material change detected:
      - Flag for reprice evaluation
      - Notify lock desk
   c. If within tolerance:
      - Log change, no action
3. If not locked:
   - Invalidate cached pricing
   - No other action needed
```

### 6.2 Conforming Limit Updates

```yaml
conforming_limits:
  source: fhfa
  update_schedule: annual  # December for following year
  api_endpoint: https://www.fhfa.gov/DataTools/Downloads/Pages/Conforming-Loan-Limits.aspx
  import_process:
    - download_csv
    - validate_structure
    - compare_to_previous
    - import_with_effective_date
    - notify_stakeholders
```

---

## 7. Integration Monitoring

### 7.1 Health Checks

```yaml
health_checks:
  optimal_blue:
    endpoint: /health
    interval: 60s
    timeout: 5s
    failure_threshold: 3

  polly:
    endpoint: /status
    interval: 60s
    timeout: 5s
    failure_threshold: 3

  investor_apis:
    check_type: synthetic_transaction
    interval: 300s  # 5 minutes

metrics:
  integration_latency:
    buckets: [50, 100, 250, 500, 1000, 2500, 5000]

  integration_errors:
    labels: [integration, error_type, endpoint]

  rate_sheet_freshness:
    type: gauge
    labels: [investor]
```

### 7.2 Circuit Breaker Configuration

```yaml
circuit_breakers:
  optimal_blue:
    failure_rate_threshold: 50
    slow_call_rate_threshold: 100
    slow_call_duration_threshold: 10s
    minimum_number_of_calls: 10
    permitted_number_of_calls_in_half_open_state: 5
    wait_duration_in_open_state: 60s

  fallback_strategy:
    primary: optimal_blue
    secondary: polly
    tertiary: cached_rates
```

---

## 8. Security & Compliance

### 8.1 API Security

```yaml
api_security:
  authentication:
    internal_apis:
      type: jwt
      issuer: los-auth-service
      audience: pricing-engine

    external_integrations:
      optimal_blue: oauth2
      polly: api_key
      investors: varies  # See individual configs

  encryption:
    in_transit: tls_1_3
    at_rest: aes_256_gcm

  rate_limiting:
    enabled: true
    rules:
      - endpoint: /api/v1/pricing/*
        limit: 100/minute
      - endpoint: /api/v1/locks/*
        limit: 30/minute
```

### 8.2 Audit Logging

```yaml
audit_logging:
  all_pricing_calculations: true
  all_lock_operations: true
  rate_sheet_imports: true

  retention:
    pricing_audit: 7_years
    lock_audit: 7_years

  destinations:
    - type: database
      table: pricing_calculations_audit
    - type: s3
      bucket: los-audit-logs
      prefix: pricing/
```

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | System Architect | Initial specification |
