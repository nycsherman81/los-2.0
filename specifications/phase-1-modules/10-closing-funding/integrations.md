# Module 10: Closing & Funding - Integrations

## Overview

This document defines the integration specifications for the Closing & Funding module, including title/escrow integration with Qualia, wire transfer systems, investor delivery platforms, and document custodian systems.

**CRITICAL**: These integrations handle financial transactions and sensitive documents. All integrations must implement proper security controls, audit logging, and error handling.

---

## Table of Contents

1. [Qualia Integration](#1-qualia-integration)
2. [Wire Transfer System Integration](#2-wire-transfer-system-integration)
3. [Investor Delivery Systems](#3-investor-delivery-systems)
4. [Document Custodian Integration](#4-document-custodian-integration)
5. [Doc Prep Vendor Integration](#5-doc-prep-vendor-integration)
6. [Events Published](#6-events-published)

---

## 1. Qualia Integration

### 1.1 Overview

Qualia provides title, escrow, and closing coordination services. This integration enables:
- Title order placement and tracking
- Real-time status synchronization
- Document exchange
- Settlement statement coordination
- Wire instruction management
- Closing scheduling

### 1.2 Authentication

```yaml
Authentication:
  Type: OAuth 2.0 + API Key
  OAuth:
    AuthorizationEndpoint: https://app.qualia.com/oauth/authorize
    TokenEndpoint: https://app.qualia.com/oauth/token
    Scopes:
      - orders:read
      - orders:write
      - documents:read
      - documents:write
      - wire:read
      - settlements:read
  APIKey:
    Header: X-API-Key
    Format: Bearer token

Environments:
  Sandbox:
    BaseURL: https://sandbox-api.qualia.com/v1
    WebhookDomain: https://sandbox-webhooks.qualia.com
  Production:
    BaseURL: https://api.qualia.com/v1
    WebhookDomain: https://webhooks.qualia.com
```

### 1.3 Title Order Placement

#### Create Order Request

```http
POST /v1/orders
Content-Type: application/json
Authorization: Bearer {access_token}
X-API-Key: {api_key}
```

```json
{
  "externalId": "TO-2025-00001",
  "orderType": "PURCHASE",
  "productType": "FULL_TITLE",
  "property": {
    "address": {
      "street1": "456 Oak Ave",
      "street2": "",
      "city": "Los Angeles",
      "state": "CA",
      "zip": "90002",
      "county": "Los Angeles"
    },
    "legalDescription": "Lot 5, Block 2, Tract 12345",
    "apn": "1234-567-890",
    "propertyType": "SINGLE_FAMILY"
  },
  "transaction": {
    "purchasePrice": 550000.00,
    "loanAmount": 440000.00,
    "closingDate": "2025-02-15",
    "disbursementDate": "2025-02-15"
  },
  "parties": {
    "buyers": [
      {
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@email.com",
        "phone": "310-555-0100",
        "entityType": "INDIVIDUAL"
      },
      {
        "firstName": "Jane",
        "lastName": "Smith",
        "email": "jane.smith@email.com",
        "phone": "310-555-0101",
        "entityType": "INDIVIDUAL"
      }
    ],
    "sellers": [
      {
        "firstName": "Robert",
        "lastName": "Seller",
        "email": "rseller@email.com",
        "entityType": "INDIVIDUAL"
      }
    ],
    "lender": {
      "name": "ABC Mortgage Company",
      "loanNumber": "LN-2025-12345",
      "contact": {
        "name": "John Closer",
        "email": "jcloser@abcmortgage.com",
        "phone": "213-555-0100"
      }
    }
  },
  "vesting": "John Smith and Jane Smith, as joint tenants",
  "preferences": {
    "titleCompanyId": "FA-LA-001",
    "escrowOfficer": "eescrow@firstam.com",
    "rushOrder": false
  },
  "documents": [
    {
      "type": "PURCHASE_CONTRACT",
      "fileUrl": "https://secure.abcmortgage.com/docs/contract.pdf",
      "fileName": "PurchaseContract.pdf"
    }
  ],
  "notes": "Standard purchase transaction"
}
```

#### Create Order Response

```json
{
  "orderId": "Q-2025-001234",
  "fileNumber": "FA-2025-001234",
  "status": "RECEIVED",
  "externalId": "TO-2025-00001",
  "titleCompany": {
    "id": "FA-LA-001",
    "name": "First American Title - Downtown LA",
    "phone": "213-555-0200",
    "address": {
      "street1": "123 Main St",
      "city": "Los Angeles",
      "state": "CA",
      "zip": "90001"
    }
  },
  "assignedTeam": {
    "titleOfficer": {
      "name": "Tom Title",
      "email": "ttitle@firstam.com",
      "phone": "213-555-0201"
    },
    "escrowOfficer": {
      "name": "Emma Escrow",
      "email": "eescrow@firstam.com",
      "phone": "213-555-0202"
    }
  },
  "estimatedDates": {
    "commitmentDue": "2025-01-27",
    "closingReady": "2025-02-13"
  },
  "createdAt": "2025-01-20T10:00:00Z"
}
```

### 1.4 Order Status Synchronization

#### Get Order Status

```http
GET /v1/orders/{orderId}
```

#### Response

```json
{
  "orderId": "Q-2025-001234",
  "fileNumber": "FA-2025-001234",
  "status": "COMMITMENT_ISSUED",
  "statusHistory": [
    {
      "status": "RECEIVED",
      "timestamp": "2025-01-20T10:00:00Z"
    },
    {
      "status": "TITLE_SEARCH_IN_PROGRESS",
      "timestamp": "2025-01-21T09:00:00Z"
    },
    {
      "status": "COMMITMENT_ISSUED",
      "timestamp": "2025-01-25T14:00:00Z"
    }
  ],
  "commitment": {
    "number": "CMT-2025-001234",
    "effectiveDate": "2025-01-25",
    "expirationDate": "2025-04-25",
    "documentUrl": "https://docs.qualia.com/secure/commitment.pdf"
  },
  "requirements": [
    {
      "id": "REQ-001",
      "number": 1,
      "description": "Payment of existing mortgage lien",
      "status": "OPEN",
      "dueBy": "PRIOR_TO_CLOSING"
    },
    {
      "id": "REQ-002",
      "number": 2,
      "description": "Release of judgment lien - Case #12345",
      "status": "OPEN",
      "dueBy": "PRIOR_TO_CLOSING"
    }
  ],
  "exceptions": [
    {
      "id": "EXC-001",
      "number": 1,
      "description": "Easement for public utilities",
      "type": "STANDARD",
      "status": "ACCEPTED"
    }
  ],
  "documents": [
    {
      "id": "DOC-001",
      "type": "COMMITMENT",
      "name": "Title Commitment",
      "uploadedAt": "2025-01-25T14:00:00Z",
      "downloadUrl": "https://docs.qualia.com/secure/doc-001.pdf"
    }
  ]
}
```

### 1.5 Webhook Events

#### Webhook Registration

```http
POST /v1/webhooks
```

```json
{
  "url": "https://api.abcmortgage.com/webhooks/qualia",
  "events": [
    "order.status_changed",
    "order.commitment_issued",
    "order.document_uploaded",
    "order.requirement_updated",
    "order.closing_scheduled",
    "order.wire_instructions_available",
    "order.settlement_available",
    "order.closed",
    "order.funded"
  ],
  "secret": "webhook_secret_key"
}
```

#### Webhook Payload Example

```json
{
  "eventId": "evt_123456",
  "eventType": "order.status_changed",
  "timestamp": "2025-01-25T14:00:00Z",
  "data": {
    "orderId": "Q-2025-001234",
    "externalId": "TO-2025-00001",
    "previousStatus": "TITLE_SEARCH_IN_PROGRESS",
    "newStatus": "COMMITMENT_ISSUED",
    "details": {
      "commitmentNumber": "CMT-2025-001234",
      "effectiveDate": "2025-01-25"
    }
  },
  "signature": "sha256=abc123..."
}
```

### 1.6 Wire Instruction Exchange

#### Receive Wire Instructions from Qualia

```http
GET /v1/orders/{orderId}/wire-instructions
```

```json
{
  "orderId": "Q-2025-001234",
  "wireInstructions": {
    "escrowAccount": {
      "bankName": "Wells Fargo Bank NA",
      "bankAddress": "420 Montgomery St, San Francisco, CA 94104",
      "abaRouting": "121000248",
      "accountNumber": "1234567890",
      "accountName": "First American Title Insurance Company Trust Account",
      "reference": "FA-2025-001234"
    },
    "wireAmount": 445000.00,
    "validUntil": "2025-02-16"
  },
  "verification": {
    "status": "VERIFIED",
    "verifiedAt": "2025-02-10T10:00:00Z",
    "verifiedBy": "Emma Escrow",
    "callbackNumber": "213-555-0202"
  },
  "warnings": []
}
```

### 1.7 Settlement Statement Integration

#### Retrieve Settlement Statement

```http
GET /v1/orders/{orderId}/settlement
```

```json
{
  "orderId": "Q-2025-001234",
  "settlementType": "ALTA",
  "status": "PRELIMINARY",
  "version": 3,
  "lastUpdated": "2025-02-14T10:00:00Z",
  "summary": {
    "purchasePrice": 550000.00,
    "loanAmount": 440000.00,
    "cashFromBorrower": 125000.00,
    "cashToSeller": 485000.00
  },
  "sections": {
    "borrowerDebits": [...],
    "borrowerCredits": [...],
    "sellerDebits": [...],
    "sellerCredits": [...]
  },
  "documentUrl": "https://docs.qualia.com/secure/settlement.pdf"
}
```

### 1.8 Error Handling

```yaml
ErrorCodes:
  QUALIA_001:
    Description: Authentication failed
    HTTPStatus: 401
    Retry: false
    Action: Refresh OAuth token

  QUALIA_002:
    Description: Order not found
    HTTPStatus: 404
    Retry: false
    Action: Verify order ID

  QUALIA_003:
    Description: Invalid request data
    HTTPStatus: 400
    Retry: false
    Action: Review request payload

  QUALIA_004:
    Description: Rate limit exceeded
    HTTPStatus: 429
    Retry: true
    RetryAfter: Response header

  QUALIA_005:
    Description: Service unavailable
    HTTPStatus: 503
    Retry: true
    MaxRetries: 3
    BackoffSeconds: [30, 60, 120]
```

---

## 2. Wire Transfer System Integration

### 2.1 Overview

Integration with treasury and wire transfer systems for funding operations. Supports multiple banks and wire platforms.

### 2.2 Wire Platform Architecture

```yaml
WirePlatforms:
  Primary:
    Name: FedLine Web
    Type: Fedwire
    Capabilities:
      - Domestic wires
      - Real-time settlement
      - Confirmation tracking

  Secondary:
    Name: Bank Portal
    Type: Bank-specific
    Capabilities:
      - Wire initiation
      - Status tracking
      - Confirmation receipt

  Integration:
    Pattern: API + SFTP
    Encryption: TLS 1.3
    MessageFormat: ISO 20022
```

### 2.3 Wire Initiation Request

#### Request Format (ISO 20022 pacs.008)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Document xmlns="urn:iso:std:iso:20022:tech:xsd:pacs.008.001.08">
  <FIToFICstmrCdtTrf>
    <GrpHdr>
      <MsgId>WT-2025-00001</MsgId>
      <CreDtTm>2025-02-15T09:00:00Z</CreDtTm>
      <NbOfTxs>1</NbOfTxs>
      <TtlIntrBkSttlmAmt Ccy="USD">445000.00</TtlIntrBkSttlmAmt>
      <IntrBkSttlmDt>2025-02-15</IntrBkSttlmDt>
      <SttlmInf>
        <SttlmMtd>INGA</SttlmMtd>
      </SttlmInf>
    </GrpHdr>
    <CdtTrfTxInf>
      <PmtId>
        <InstrId>WT-2025-00001</InstrId>
        <EndToEndId>LN-2025-12345</EndToEndId>
      </PmtId>
      <IntrBkSttlmAmt Ccy="USD">445000.00</IntrBkSttlmAmt>
      <ChrgBr>SHAR</ChrgBr>
      <Dbtr>
        <Nm>ABC Mortgage Company</Nm>
        <PstlAdr>
          <StrtNm>100 Finance Way</StrtNm>
          <TwnNm>New York</TwnNm>
          <CtrySubDvsn>NY</CtrySubDvsn>
          <PstCd>10001</PstCd>
          <Ctry>US</Ctry>
        </PstlAdr>
      </Dbtr>
      <DbtrAcct>
        <Id>
          <Othr>
            <Id>9876543210</Id>
          </Othr>
        </Id>
      </DbtrAcct>
      <DbtrAgt>
        <FinInstnId>
          <ClrSysMmbId>
            <ClrSysId>
              <Cd>USABA</Cd>
            </ClrSysId>
            <MmbId>021000089</MmbId>
          </ClrSysMmbId>
          <Nm>Citibank NA</Nm>
        </FinInstnId>
      </DbtrAgt>
      <CdtrAgt>
        <FinInstnId>
          <ClrSysMmbId>
            <ClrSysId>
              <Cd>USABA</Cd>
            </ClrSysId>
            <MmbId>121000248</MmbId>
          </ClrSysMmbId>
          <Nm>Wells Fargo Bank NA</Nm>
        </FinInstnId>
      </CdtrAgt>
      <Cdtr>
        <Nm>First American Title Insurance Company</Nm>
        <PstlAdr>
          <StrtNm>123 Main St</StrtNm>
          <TwnNm>Los Angeles</TwnNm>
          <CtrySubDvsn>CA</CtrySubDvsn>
          <PstCd>90001</PstCd>
          <Ctry>US</Ctry>
        </PstlAdr>
      </Cdtr>
      <CdtrAcct>
        <Id>
          <Othr>
            <Id>1234567890</Id>
          </Othr>
        </Id>
      </CdtrAcct>
      <RmtInf>
        <Ustrd>Funding for LN-2025-12345 - John Smith</Ustrd>
      </RmtInf>
    </CdtTrfTxInf>
  </FIToFICstmrCdtTrf>
</Document>
```

### 2.4 Wire Confirmation Processing

#### Fedwire Confirmation (camt.054)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Document xmlns="urn:iso:std:iso:20022:tech:xsd:camt.054.001.08">
  <BkToCstmrDbtCdtNtfctn>
    <GrpHdr>
      <MsgId>CONF-2025-001234</MsgId>
      <CreDtTm>2025-02-15T10:30:00Z</CreDtTm>
    </GrpHdr>
    <Ntfctn>
      <Id>20250215MMQFMP0A000001</Id>
      <Ntry>
        <Amt Ccy="USD">445000.00</Amt>
        <CdtDbtInd>DBIT</CdtDbtInd>
        <Sts>BOOK</Sts>
        <BookgDt>
          <Dt>2025-02-15</Dt>
        </BookgDt>
        <ValDt>
          <Dt>2025-02-15</Dt>
        </ValDt>
        <NtryRef>20250215MMQFMP0A000001</NtryRef>
        <NtryDtls>
          <TxDtls>
            <Refs>
              <EndToEndId>LN-2025-12345</EndToEndId>
              <InstrId>WT-2025-00001</InstrId>
            </Refs>
          </TxDtls>
        </NtryDtls>
      </Ntry>
    </Ntfctn>
  </BkToCstmrDbtCdtNtfctn>
</Document>
```

### 2.5 Wire Status Tracking

#### API Endpoint

```http
GET /api/v1/treasury/wires/{wireId}/status
```

#### Response

```json
{
  "wireId": "WT-2025-00001",
  "status": "COMPLETED",
  "statusHistory": [
    {
      "status": "INITIATED",
      "timestamp": "2025-02-15T09:00:00Z",
      "user": "wire_operator"
    },
    {
      "status": "SENT",
      "timestamp": "2025-02-15T09:15:00Z",
      "fedReference": "20250215MMQFMP0A000001"
    },
    {
      "status": "COMPLETED",
      "timestamp": "2025-02-15T10:30:00Z",
      "confirmation": "CONF-2025-001234"
    }
  ],
  "amount": 445000.00,
  "fedReference": "20250215MMQFMP0A000001",
  "bankReference": "WF-2025-123456",
  "valueDate": "2025-02-15"
}
```

### 2.6 Warehouse Bank Integration

#### Advance Request

```http
POST /api/v1/warehouse/{bankId}/advances
```

```json
{
  "loanNumber": "LN-2025-12345",
  "advanceAmount": 445000.00,
  "advanceType": "FUNDING",
  "collateral": {
    "noteAmount": 440000.00,
    "propertyAddress": "456 Oak Ave, Los Angeles, CA 90002",
    "propertyValue": 550000.00,
    "ltv": 80.00
  },
  "wireInstructions": {
    "beneficiaryName": "First American Title Insurance Company",
    "beneficiaryBank": "Wells Fargo Bank NA",
    "abaRouting": "121000248",
    "accountNumber": "1234567890",
    "reference": "FA-2025-001234"
  },
  "baileeLetter": {
    "id": "BL-2025-00001",
    "status": "EXECUTED"
  },
  "requestedFundingDate": "2025-02-15"
}
```

#### Advance Response

```json
{
  "advanceId": "ADV-2025-001234",
  "status": "APPROVED",
  "approvedAmount": 445000.00,
  "advanceRate": 0.9875,
  "wireReference": "WH-2025-00001",
  "expectedFundingTime": "2025-02-15T11:00:00Z",
  "conditions": [],
  "notes": "Approved for same-day funding"
}
```

---

## 3. Investor Delivery Systems

### 3.1 Fannie Mae Integration

#### Loan Delivery API

```yaml
FannieMae:
  System: Loan Delivery
  Environment:
    Test: https://test-api.fanniemae.com/v1
    Production: https://api.fanniemae.com/v1
  Authentication:
    Type: OAuth 2.0 + Mutual TLS
    ClientCertificate: Required
```

#### Submit Loan Data

```http
POST /v1/loans
Content-Type: application/json
Authorization: Bearer {access_token}
```

```json
{
  "sellerLoanNumber": "LN-2025-12345",
  "sellerNumber": "12345",
  "commitmentNumber": "CMT-2025-5678",
  "commitmentType": "MANDATORY",
  "deliveryType": "CASH",
  "loanData": {
    "mismo": {
      "version": "3.4",
      "data": "<MISMO_XML_ENCODED>"
    }
  },
  "collateralData": {
    "noteDate": "2025-02-15",
    "noteAmount": 440000.00,
    "noteRate": 6.875,
    "firstPaymentDate": "2025-04-01",
    "maturityDate": "2055-03-01"
  },
  "delivery": {
    "method": "PHYSICAL",
    "custodianId": "CUST-001",
    "expectedDeliveryDate": "2025-02-20"
  }
}
```

#### Loan Delivery Response

```json
{
  "fannieLoanNumber": "FNMA-2025-001234",
  "deliveryStatus": "RECEIVED",
  "validationResults": {
    "status": "PASSED",
    "warnings": [
      {
        "code": "W001",
        "message": "DTI at upper limit of guidelines",
        "severity": "WARNING"
      }
    ],
    "errors": []
  },
  "purchaseEligibility": {
    "eligible": true,
    "conditions": []
  },
  "expectedPurchaseDate": "2025-02-22",
  "pricingDetails": {
    "basePrice": 100.25,
    "adjustments": [
      {
        "type": "LLPA",
        "amount": -0.125,
        "reason": "Credit score adjustment"
      }
    ],
    "finalPrice": 100.125
  }
}
```

### 3.2 Freddie Mac Integration

#### Loan Selling Advisor API

```yaml
FreddieMac:
  System: Loan Selling Advisor
  Environment:
    Test: https://test.loansellingadvisor.freddiemac.com/api
    Production: https://loansellingadvisor.freddiemac.com/api
  Authentication:
    Type: OAuth 2.0
    AdditionalHeader: X-FM-Seller-Number
```

#### Submit Loan

```http
POST /api/v2/loans
```

```json
{
  "sellerServicerNumber": "54321",
  "sellerLoanNumber": "LN-2025-12345",
  "contractNumber": "CNT-2025-5678",
  "loanPurpose": "PURCHASE",
  "occupancyType": "PRIMARY_RESIDENCE",
  "propertyType": "SINGLE_FAMILY",
  "loanAmount": 440000.00,
  "noteRate": 6.875,
  "noteDate": "2025-02-15",
  "firstPaymentDate": "2025-04-01",
  "maturityDate": "2055-03-01",
  "borrowers": [
    {
      "firstName": "John",
      "lastName": "Smith",
      "ssn": "XXX-XX-1234",
      "creditScore": 745
    }
  ],
  "property": {
    "address": "456 Oak Ave",
    "city": "Los Angeles",
    "state": "CA",
    "zip": "90002",
    "appraisedValue": 550000.00
  },
  "deliveryMethod": "COLLATERAL_FILE"
}
```

### 3.3 Ginnie Mae Integration

#### Pool Delivery

```yaml
GinnieMae:
  System: MyGinnieMae
  Environment:
    Test: https://test.ginniemae.gov/api
    Production: https://www.ginniemae.gov/api
  Protocols:
    - ePooling
    - Pool Talk
  Requirements:
    - Approved Issuer status
    - Active pools
    - Document custodian agreement
```

#### Pool Certification

```http
POST /api/v1/pools/{poolId}/certify
```

```json
{
  "poolId": "GNMA-2025-001234",
  "issuerNumber": "12345",
  "certificationDate": "2025-02-20",
  "loans": [
    {
      "ginnieLoanNumber": "G-2025-001234",
      "sellerLoanNumber": "LN-2025-12345",
      "originalBalance": 440000.00,
      "currentBalance": 440000.00,
      "noteRate": 6.875,
      "passThruRate": 6.375,
      "servicingFee": 0.25,
      "guaranteeFee": 0.06
    }
  ],
  "poolSummary": {
    "totalLoans": 1,
    "totalBalance": 440000.00,
    "weightedAverageRate": 6.875,
    "weightedAverageMaturity": 360
  }
}
```

### 3.4 Custodian Integration

#### Document Custodian API

```yaml
Custodian:
  Providers:
    - US Bank
    - Wells Fargo Corporate Trust
    - Bank of New York Mellon
  Protocol: REST API + SFTP
  Security:
    - Mutual TLS
    - Encrypted file transfer
    - Digital signatures
```

#### Collateral Submission

```http
POST /api/v1/collateral/submit
```

```json
{
  "custodianAccountNumber": "DC-001234",
  "submissionId": "SUB-2025-00001",
  "loanPackages": [
    {
      "sellerLoanNumber": "LN-2025-12345",
      "investorLoanNumber": "FNMA-2025-001234",
      "investor": "FANNIE_MAE",
      "documents": [
        {
          "type": "NOTE",
          "status": "ORIGINAL",
          "endorsement": "BLANK",
          "pages": 5
        },
        {
          "type": "SECURITY_INSTRUMENT",
          "status": "RECORDED",
          "recordingNumber": "2025-012345",
          "recordingDate": "2025-02-18",
          "pages": 25
        },
        {
          "type": "ASSIGNMENT",
          "status": "RECORDED",
          "recordingNumber": "2025-012346",
          "recordingDate": "2025-02-18",
          "pages": 2
        }
      ],
      "shippingInfo": {
        "carrier": "UPS",
        "trackingNumber": "1Z999AA10123456784",
        "shipDate": "2025-02-19"
      }
    }
  ]
}
```

#### Custodian Receipt

```json
{
  "receiptId": "RCP-2025-00001",
  "submissionId": "SUB-2025-00001",
  "receivedDate": "2025-02-20",
  "status": "RECEIVED",
  "loanReceipts": [
    {
      "sellerLoanNumber": "LN-2025-12345",
      "reviewStatus": "IN_REVIEW",
      "documentsReceived": [
        {
          "type": "NOTE",
          "status": "RECEIVED",
          "condition": "GOOD"
        },
        {
          "type": "SECURITY_INSTRUMENT",
          "status": "RECEIVED",
          "condition": "GOOD"
        },
        {
          "type": "ASSIGNMENT",
          "status": "RECEIVED",
          "condition": "GOOD"
        }
      ],
      "exceptions": []
    }
  ]
}
```

---

## 4. Document Custodian Integration

### 4.1 eVault Integration

```yaml
eVault:
  Purpose: Electronic original document storage
  Providers:
    - eOriginal
    - Docutech
    - Wolters Kluwer
  Standards:
    - UETA compliant
    - ESIGN Act compliant
    - MERS eNote registry
```

#### Register eNote

```http
POST /api/v1/enotes/register
```

```json
{
  "loanNumber": "LN-2025-12345",
  "eNoteId": "EN-2025-001234",
  "controllerInfo": {
    "controllerId": "ABC-MORTGAGE",
    "controllerName": "ABC Mortgage Company"
  },
  "noteDetails": {
    "noteDate": "2025-02-15",
    "noteAmount": 440000.00,
    "noteRate": 6.875,
    "maturityDate": "2055-03-01",
    "borrowers": [
      "John Smith",
      "Jane Smith"
    ],
    "propertyAddress": "456 Oak Ave, Los Angeles, CA 90002"
  },
  "signatures": [
    {
      "signerId": "borrower-1",
      "signerName": "John Smith",
      "signedAt": "2025-02-15T14:30:00Z",
      "signatureMethod": "ELECTRONIC",
      "certificateId": "CERT-001"
    },
    {
      "signerId": "borrower-2",
      "signerName": "Jane Smith",
      "signedAt": "2025-02-15T14:32:00Z",
      "signatureMethod": "ELECTRONIC",
      "certificateId": "CERT-002"
    }
  ],
  "tamperSealHash": "sha256:abc123...",
  "documentHash": "sha256:def456..."
}
```

### 4.2 MERS Registration

```yaml
MERS:
  System: MERS eRegistry
  Purpose: Mortgage Electronic Registration System
  Requirements:
    - MERS membership
    - MIN assignment
    - Beneficial rights tracking
```

#### Register MIN

```http
POST /api/v1/mers/register
```

```json
{
  "minNumber": "100123456789012345678",
  "orgId": "1001234",
  "loanNumber": "LN-2025-12345",
  "noteDate": "2025-02-15",
  "noteAmount": 440000.00,
  "borrowerName": "John Smith and Jane Smith",
  "propertyAddress": {
    "street": "456 Oak Ave",
    "city": "Los Angeles",
    "state": "CA",
    "zip": "90002"
  },
  "servicer": {
    "orgId": "1001234",
    "name": "ABC Mortgage Company"
  },
  "investor": {
    "orgId": "9000001",
    "name": "Fannie Mae"
  },
  "registrationType": "INITIAL"
}
```

---

## 5. Doc Prep Vendor Integration

### 5.1 Docutech Integration

```yaml
Docutech:
  System: ConformX
  Purpose: Automated document preparation
  Capabilities:
    - Closing document generation
    - Compliance checking
    - State-specific forms
    - eSign integration
```

#### Order Documents

```http
POST /api/v1/docprep/orders
```

```json
{
  "orderId": "DP-2025-00001",
  "loanNumber": "LN-2025-12345",
  "productType": "CLOSING_PACKAGE",
  "closingDate": "2025-02-15",
  "closingTime": "14:00",
  "disbursementDate": "2025-02-15",
  "loanData": {
    "loanAmount": 440000.00,
    "interestRate": 6.875,
    "loanTerm": 360,
    "loanType": "CONVENTIONAL",
    "occupancy": "PRIMARY_RESIDENCE",
    "purpose": "PURCHASE"
  },
  "borrowers": [
    {
      "firstName": "John",
      "lastName": "Smith",
      "ssn": "XXX-XX-1234",
      "dateOfBirth": "1980-05-15"
    },
    {
      "firstName": "Jane",
      "lastName": "Smith",
      "ssn": "XXX-XX-5678",
      "dateOfBirth": "1982-08-20"
    }
  ],
  "property": {
    "address": "456 Oak Ave",
    "city": "Los Angeles",
    "county": "Los Angeles",
    "state": "CA",
    "zip": "90002",
    "propertyType": "SINGLE_FAMILY"
  },
  "settlement": {
    "purchasePrice": 550000.00,
    "closingCosts": 12500.00,
    "prepaidItems": 3200.00,
    "escrowDeposit": 4500.00
  },
  "options": {
    "format": "PDF",
    "includeInstructions": true,
    "signingOrder": "SEQUENTIAL"
  },
  "deliveryMethod": "API"
}
```

#### Document Package Response

```json
{
  "orderId": "DP-2025-00001",
  "status": "COMPLETED",
  "completedAt": "2025-02-13T16:00:00Z",
  "documents": [
    {
      "id": "DOC-001",
      "name": "Promissory Note",
      "type": "NOTE",
      "pages": 5,
      "downloadUrl": "https://secure.docutech.com/docs/DOC-001.pdf"
    },
    {
      "id": "DOC-002",
      "name": "Deed of Trust",
      "type": "SECURITY_INSTRUMENT",
      "pages": 25,
      "downloadUrl": "https://secure.docutech.com/docs/DOC-002.pdf"
    },
    {
      "id": "DOC-003",
      "name": "Closing Disclosure",
      "type": "CD",
      "pages": 5,
      "downloadUrl": "https://secure.docutech.com/docs/DOC-003.pdf"
    }
  ],
  "complianceResults": {
    "status": "PASSED",
    "checks": [
      {
        "name": "TRID Compliance",
        "status": "PASSED"
      },
      {
        "name": "State Requirements",
        "status": "PASSED"
      }
    ]
  },
  "packageUrl": "https://secure.docutech.com/packages/DP-2025-00001.zip"
}
```

---

## 6. Events Published

### 6.1 Event Catalog

| Event Name | Trigger | Payload |
|------------|---------|---------|
| `closing.package.created` | Package created | Package details |
| `closing.package.documents_generated` | Doc prep complete | Document list |
| `closing.ctc.requested` | CTC requested | Loan, conditions |
| `closing.ctc.approved` | CTC approved | Approval details |
| `closing.schedule.confirmed` | Closing confirmed | Schedule details |
| `closing.completed` | Closing done | Closing summary |
| `title.order.placed` | Order to Qualia | Order details |
| `title.order.status_changed` | Status update | Old/new status |
| `title.commitment.received` | Commitment in | Commitment details |
| `title.commitment.approved` | Commitment approved | Approval details |
| `wire.instructions.created` | Instructions added | Wire details |
| `wire.instructions.verified` | Verification done | Verification info |
| `wire.instructions.change_detected` | Change found | Change details |
| `wire.fraud_alert` | Fraud suspected | Alert details |
| `wire.transfer.initiated` | Wire started | Transfer details |
| `wire.transfer.completed` | Wire done | Confirmation |
| `wire.transfer.failed` | Wire failed | Failure details |
| `funding.request.created` | Request created | Request details |
| `funding.request.submitted` | Request submitted | Submission details |
| `funding.request.approved` | Funding approved | Approval details |
| `funding.completed` | Loan funded | Funding details |
| `funding.confirmed` | Confirmation received | Confirmation |
| `qc.review.created` | QC started | Review details |
| `qc.finding.created` | Finding added | Finding details |
| `qc.finding.resolved` | Finding resolved | Resolution |
| `qc.review.completed` | QC done | Review summary |
| `delivery.created` | Delivery initiated | Delivery details |
| `delivery.shipped` | Docs shipped | Shipping info |
| `delivery.received` | Custodian receipt | Receipt details |
| `delivery.accepted` | Investor accepted | Acceptance |
| `delivery.rejected` | Investor rejected | Rejection reason |
| `delivery.purchased` | Loan purchased | Purchase details |
| `trailing.document.received` | Trailing doc in | Document details |
| `trailing.document.overdue` | Doc overdue | Overdue details |

### 6.2 Event Payload Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["eventId", "eventType", "timestamp", "tenantId", "data"],
  "properties": {
    "eventId": {
      "type": "string",
      "format": "uuid"
    },
    "eventType": {
      "type": "string",
      "pattern": "^[a-z]+\\.[a-z_]+\\.[a-z_]+$"
    },
    "timestamp": {
      "type": "string",
      "format": "date-time"
    },
    "tenantId": {
      "type": "string",
      "format": "uuid"
    },
    "correlationId": {
      "type": "string",
      "format": "uuid"
    },
    "data": {
      "type": "object"
    },
    "metadata": {
      "type": "object",
      "properties": {
        "source": {
          "type": "string"
        },
        "version": {
          "type": "string"
        },
        "userId": {
          "type": "string",
          "format": "uuid"
        }
      }
    }
  }
}
```

### 6.3 Event Publishing Configuration

```yaml
EventBus:
  Provider: AWS EventBridge
  EventBusName: los-closing-funding-events

  Rules:
    - Name: funding-completed-notification
      Pattern:
        source: ["closing-funding-service"]
        detail-type: ["funding.completed"]
      Targets:
        - NotificationService
        - AnalyticsService
        - InvestorDeliveryService

    - Name: wire-fraud-alert
      Pattern:
        source: ["closing-funding-service"]
        detail-type: ["wire.fraud_alert"]
      Targets:
        - FraudAlertService
        - ComplianceService
        - SecurityTeam

    - Name: qc-critical-finding
      Pattern:
        source: ["closing-funding-service"]
        detail-type: ["qc.finding.created"]
        detail:
          severity: ["critical"]
      Targets:
        - ManagementAlerts
        - ComplianceService
```

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
