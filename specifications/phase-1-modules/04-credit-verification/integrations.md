# Module 04: Credit & Verification Services - Integrations

## Document Control
- **Version**: 1.0.0
- **Last Updated**: 2025-01-15
- **Author**: Senior Software Architect
- **Status**: Draft
- **Classification**: Internal - Technical Specification

---

## Table of Contents
1. [Overview](#overview)
2. [CoreLogic Credco Integration](#corelogic-credco-integration)
3. [Fannie Mae Desktop Underwriter Integration](#fannie-mae-desktop-underwriter-integration)
4. [Freddie Mac Loan Product Advisor Integration](#freddie-mac-loan-product-advisor-integration)
5. [Plaid Integration](#plaid-integration)
6. [Finicity Integration](#finicity-integration)
7. [The Work Number Integration](#the-work-number-integration)
8. [IRS 4506-C Vendor Integration](#irs-4506-c-vendor-integration)
9. [Event Architecture](#event-architecture)
10. [Error Handling and Retry Strategies](#error-handling-and-retry-strategies)
11. [Monitoring and Alerting](#monitoring-and-alerting)

---

## Overview

### Integration Architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                              LOS Credit & Verification Module                        │
├─────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                      │
│  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐              │
│  │  API Gateway     │───▶│  Service Layer   │───▶│  Event Bus       │              │
│  └──────────────────┘    └──────────────────┘    └──────────────────┘              │
│           │                       │                       │                          │
│           │                       ▼                       │                          │
│           │              ┌──────────────────┐             │                          │
│           │              │ Integration Hub  │             │                          │
│           │              └────────┬─────────┘             │                          │
│           │                       │                       │                          │
└───────────┼───────────────────────┼───────────────────────┼──────────────────────────┘
            │                       │                       │
            │         ┌─────────────┼─────────────┐         │
            │         │             │             │         │
            ▼         ▼             ▼             ▼         ▼
    ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐
    │ CoreLogic │ │ Fannie Mae│ │ Freddie   │ │  Plaid/   │ │   IRS     │
    │ Credco    │ │    DU     │ │   LPA     │ │ Finicity  │ │ Vendors   │
    └───────────┘ └───────────┘ └───────────┘ └───────────┘ └───────────┘
         │             │             │             │             │
         ▼             ▼             ▼             ▼             ▼
    ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐
    │ Equifax   │ │           │ │           │ │ Financial │ │           │
    │ Experian  │ │           │ │           │ │ Instit-   │ │    IRS    │
    │ TransU    │ │           │ │           │ │ utions    │ │           │
    └───────────┘ └───────────┘ └───────────┘ └───────────┘ └───────────┘
```

### Integration Standards
- **Authentication**: OAuth 2.0, API Keys, X.509 Certificates
- **Data Format**: MISMO 3.4 XML, JSON, SOAP/WSDL
- **Transport**: HTTPS/TLS 1.2+, SFTP for batch
- **Retry Policy**: Exponential backoff with jitter
- **Circuit Breaker**: Implemented for all external calls
- **Timeout**: Default 30 seconds, configurable per integration

---

## CoreLogic Credco Integration

### Overview
CoreLogic Credco provides tri-merge credit reports from Equifax, Experian, and TransUnion.

### Connection Details
| Environment | Endpoint | Protocol |
|-------------|----------|----------|
| Production | `https://creditservices.credco.com/xlink/gateway` | HTTPS |
| Test | `https://test.creditservices.credco.com/xlink/gateway` | HTTPS |

### Authentication
```yaml
authentication:
  type: "BASIC_AUTH_OVER_HTTPS"
  credentials:
    username: "${CREDCO_USERNAME}"
    password: "${CREDCO_PASSWORD}"
  certificate:
    client_cert: "${CREDCO_CLIENT_CERT_PATH}"
    client_key: "${CREDCO_CLIENT_KEY_PATH}"
    ca_bundle: "${CREDCO_CA_BUNDLE_PATH}"
  headers:
    X-Credco-Subscriber-Code: "${CREDCO_SUBSCRIBER_CODE}"
    X-Credco-Account-Number: "${CREDCO_ACCOUNT_NUMBER}"
```

### Request Flow
```mermaid
sequenceDiagram
    participant LOS as LOS System
    participant IH as Integration Hub
    participant CC as CoreLogic Credco
    participant EQ as Equifax
    participant EX as Experian
    participant TU as TransUnion

    LOS->>IH: Order Credit Report
    IH->>IH: Build MISMO 3.4 Request
    IH->>CC: Submit Credit Request
    CC->>EQ: Pull Credit
    CC->>EX: Pull Credit
    CC->>TU: Pull Credit
    EQ-->>CC: Credit Data
    EX-->>CC: Credit Data
    TU-->>CC: Credit Data
    CC->>CC: Merge Reports
    CC-->>IH: MISMO 3.4 Response
    IH->>IH: Parse & Store
    IH-->>LOS: Credit Report Ready
```

### MISMO 3.4 Request Structure
```xml
<?xml version="1.0" encoding="UTF-8"?>
<MESSAGE xmlns="http://www.mismo.org/residential/2009/schemas"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns:CREDCO="http://www.credco.com/xmlschemas/extensions">
  <ABOUT_VERSIONS>
    <ABOUT_VERSION>
      <DataVersionIdentifier>3.4</DataVersionIdentifier>
    </ABOUT_VERSION>
  </ABOUT_VERSIONS>
  <DEAL_SETS>
    <DEAL_SET>
      <DEALS>
        <DEAL>
          <PARTIES>
            <PARTY SequenceNumber="1">
              <INDIVIDUAL>
                <NAME>
                  <FirstName>John</FirstName>
                  <MiddleName>William</MiddleName>
                  <LastName>Smith</LastName>
                  <SuffixName></SuffixName>
                </NAME>
              </INDIVIDUAL>
              <ROLES>
                <ROLE>
                  <BORROWER>
                    <BORROWER_DETAIL>
                      <BorrowerBirthDate>1985-06-15</BorrowerBirthDate>
                    </BORROWER_DETAIL>
                  </BORROWER>
                  <ROLE_DETAIL>
                    <PartyRoleType>Borrower</PartyRoleType>
                  </ROLE_DETAIL>
                </ROLE>
              </ROLES>
              <TAXPAYER_IDENTIFIERS>
                <TAXPAYER_IDENTIFIER>
                  <TaxpayerIdentifierType>SocialSecurityNumber</TaxpayerIdentifierType>
                  <TaxpayerIdentifierValue>123456789</TaxpayerIdentifierValue>
                </TAXPAYER_IDENTIFIER>
              </TAXPAYER_IDENTIFIERS>
              <ADDRESSES>
                <ADDRESS SequenceNumber="1">
                  <AddressLineText>123 Main Street</AddressLineText>
                  <AddressUnitIdentifier>Apt 4B</AddressUnitIdentifier>
                  <CityName>Springfield</CityName>
                  <StateCode>IL</StateCode>
                  <PostalCode>62701</PostalCode>
                  <AddressType>Current</AddressType>
                </ADDRESS>
              </ADDRESSES>
            </PARTY>
            <PARTY SequenceNumber="2">
              <LEGAL_ENTITY>
                <LEGAL_ENTITY_DETAIL>
                  <FullName>ABC Mortgage Company</FullName>
                </LEGAL_ENTITY_DETAIL>
              </LEGAL_ENTITY>
              <ROLES>
                <ROLE>
                  <ROLE_DETAIL>
                    <PartyRoleType>Lender</PartyRoleType>
                  </ROLE_DETAIL>
                </ROLE>
              </ROLES>
            </PARTY>
          </PARTIES>
          <SERVICES>
            <SERVICE>
              <CREDIT>
                <CREDIT_REQUEST>
                  <CREDIT_REQUEST_DATAS>
                    <CREDIT_REQUEST_DATA>
                      <CREDIT_REPOSITORY_INCLUDED>
                        <CreditRepositoryIncludedEquifaxIndicator>true</CreditRepositoryIncludedEquifaxIndicator>
                        <CreditRepositoryIncludedExperianIndicator>true</CreditRepositoryIncludedExperianIndicator>
                        <CreditRepositoryIncludedTransUnionIndicator>true</CreditRepositoryIncludedTransUnionIndicator>
                      </CREDIT_REPOSITORY_INCLUDED>
                      <CREDIT_REQUEST_DATA_DETAIL>
                        <CreditReportRequestActionType>Submit</CreditReportRequestActionType>
                        <CreditRequestType>Individual</CreditRequestType>
                      </CREDIT_REQUEST_DATA_DETAIL>
                    </CREDIT_REQUEST_DATA>
                  </CREDIT_REQUEST_DATAS>
                </CREDIT_REQUEST>
              </CREDIT>
              <SERVICE_PRODUCT>
                <SERVICE_PRODUCT_REQUEST>
                  <SERVICE_PRODUCT_DETAIL>
                    <ServiceProductDescription>Merge</ServiceProductDescription>
                    <CREDCO:ProductCode>MRG</CREDCO:ProductCode>
                  </SERVICE_PRODUCT_DETAIL>
                </SERVICE_PRODUCT_REQUEST>
              </SERVICE_PRODUCT>
            </SERVICE>
          </SERVICES>
        </DEAL>
      </DEALS>
    </DEAL_SET>
  </DEAL_SETS>
</MESSAGE>
```

### Response Parsing
```python
class CredcoResponseParser:
    """
    Parses MISMO 3.4 credit report responses from Credco.
    """

    def parse(self, xml_response: str) -> CreditReport:
        """
        Parses the full credit report XML into structured data.
        """
        root = ET.fromstring(xml_response)
        ns = {'mismo': 'http://www.mismo.org/residential/2009/schemas'}

        credit_report = CreditReport()

        # Parse scores
        credit_report.scores = self._parse_scores(root, ns)

        # Parse tradelines
        credit_report.tradelines = self._parse_tradelines(root, ns)

        # Parse inquiries
        credit_report.inquiries = self._parse_inquiries(root, ns)

        # Parse public records
        credit_report.public_records = self._parse_public_records(root, ns)

        # Parse alerts
        credit_report.alerts = self._parse_alerts(root, ns)

        return credit_report

    def _parse_scores(self, root, ns) -> List[CreditScore]:
        """
        Extracts credit scores from all bureaus.
        """
        scores = []
        score_elements = root.findall('.//mismo:CREDIT_SCORE', ns)

        for elem in score_elements:
            score = CreditScore(
                bureau=elem.find('mismo:CreditRepositorySourceType', ns).text,
                value=int(elem.find('mismo:CreditScoreValue', ns).text),
                model=elem.find('mismo:CreditScoreModelNameType', ns).text,
                factors=self._parse_score_factors(elem, ns)
            )
            scores.append(score)

        return scores

    def _parse_tradelines(self, root, ns) -> List[Tradeline]:
        """
        Extracts tradelines from merged credit data.
        """
        tradelines = []
        tradeline_elements = root.findall('.//mismo:CREDIT_LIABILITY', ns)

        for elem in tradeline_elements:
            tradeline = Tradeline(
                creditor_name=self._safe_text(elem, 'mismo:CreditLiabilityAccountIdentifier', ns),
                account_type=self._safe_text(elem, 'mismo:CreditLiabilityAccountType', ns),
                current_balance=self._safe_decimal(elem, 'mismo:CreditLiabilityUnpaidBalanceAmount', ns),
                monthly_payment=self._safe_decimal(elem, 'mismo:CreditLiabilityMonthlyPaymentAmount', ns),
                high_credit=self._safe_decimal(elem, 'mismo:CreditLiabilityHighCreditAmount', ns),
                credit_limit=self._safe_decimal(elem, 'mismo:CreditLiabilityCreditLimitAmount', ns),
                date_opened=self._safe_date(elem, 'mismo:CreditLiabilityAccountOpenedDate', ns),
                date_reported=self._safe_date(elem, 'mismo:CreditLiabilityAccountReportedDate', ns),
                payment_pattern=self._safe_text(elem, 'mismo:CreditLiabilityPaymentPatternText', ns)
            )
            tradelines.append(tradeline)

        return tradelines
```

### Error Handling
```python
CREDCO_ERROR_CODES = {
    'E001': {'description': 'Invalid subscriber credentials', 'retry': False},
    'E002': {'description': 'SSN format invalid', 'retry': False},
    'E003': {'description': 'Consumer not found', 'retry': False},
    'E004': {'description': 'Credit freeze in place', 'retry': False},
    'E005': {'description': 'System temporarily unavailable', 'retry': True},
    'E006': {'description': 'Rate limit exceeded', 'retry': True},
    'E007': {'description': 'Bureau timeout', 'retry': True},
    'E008': {'description': 'Invalid request format', 'retry': False},
}

class CredcoErrorHandler:
    """
    Handles errors from Credco integration.
    """

    def handle_error(self, error_code: str, context: dict) -> ErrorResponse:
        error_config = CREDCO_ERROR_CODES.get(error_code, {
            'description': 'Unknown error',
            'retry': False
        })

        if error_config['retry']:
            raise RetryableError(
                code=error_code,
                message=error_config['description'],
                context=context
            )
        else:
            raise PermanentError(
                code=error_code,
                message=error_config['description'],
                context=context
            )
```

### Rate Limits and Quotas
| Limit Type | Value | Window |
|------------|-------|--------|
| Requests per minute | 60 | Per subscriber |
| Daily requests | 10,000 | Per subscriber |
| Concurrent connections | 10 | Per subscriber |

---

## Fannie Mae Desktop Underwriter Integration

### Overview
Desktop Underwriter (DU) is Fannie Mae's automated underwriting system.

### Connection Details
| Environment | Endpoint | Protocol |
|-------------|----------|----------|
| Production | `https://du.fanniemae.com/du/duapi/v1` | HTTPS/REST |
| Test | `https://du-test.fanniemae.com/du/duapi/v1` | HTTPS/REST |

### Authentication
```yaml
authentication:
  type: "OAUTH2_CLIENT_CREDENTIALS"
  token_endpoint: "https://api.fanniemae.com/oauth/token"
  credentials:
    client_id: "${DU_CLIENT_ID}"
    client_secret: "${DU_CLIENT_SECRET}"
  scopes:
    - "du:submit"
    - "du:read"
  certificate:
    client_cert: "${DU_CLIENT_CERT_PATH}"
    ca_bundle: "${DU_CA_BUNDLE_PATH}"
```

### API Endpoints
| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/submissions` | POST | Submit loan for DU |
| `/submissions/{id}` | GET | Get submission status |
| `/submissions/{id}/findings` | GET | Get DU findings |
| `/submissions/{id}/certificate` | GET | Get DU certificate |

### Request Structure
```json
{
  "submission": {
    "submissionType": "Initial",
    "lenderInformation": {
      "lenderId": "12345",
      "branchId": "001",
      "loanOfficerId": "LO001"
    },
    "caseFileIdentifier": null,
    "creditReferenceNumber": "CR-2024-001",
    "loan": {
      "loanPurpose": "Purchase",
      "loanAmount": 400000.00,
      "interestRate": 6.75,
      "loanTerm": 360,
      "amortizationType": "Fixed",
      "loanType": "Conventional"
    },
    "property": {
      "address": {
        "streetAddress": "789 New Home Lane",
        "city": "Springfield",
        "state": "IL",
        "zipCode": "62702"
      },
      "propertyType": "SingleFamily",
      "occupancyType": "PrimaryResidence",
      "appraisedValue": 500000.00
    },
    "borrowers": [
      {
        "borrowerId": "B001",
        "role": "Primary",
        "personalInformation": {
          "firstName": "John",
          "lastName": "Smith",
          "ssn": "123-45-6789",
          "dateOfBirth": "1985-06-15"
        },
        "employment": [
          {
            "employerName": "Acme Technology",
            "position": "Software Engineer",
            "startDate": "2019-06-01",
            "monthlyIncome": 7916.67,
            "employmentType": "Primary"
          }
        ],
        "assets": [
          {
            "assetType": "Checking",
            "institutionName": "Chase Bank",
            "accountBalance": 15000.00
          }
        ]
      }
    ]
  }
}
```

### Response Handling
```python
class DUResponseHandler:
    """
    Processes DU submission responses.
    """

    RECOMMENDATION_MAP = {
        'Approve/Eligible': 'APPROVE_ELIGIBLE',
        'Approve/Ineligible': 'APPROVE_INELIGIBLE',
        'Refer/Eligible': 'REFER_ELIGIBLE',
        'Refer/Ineligible': 'REFER_INELIGIBLE',
        'Refer with Caution': 'REFER_WITH_CAUTION',
        'Out of Scope': 'OUT_OF_SCOPE'
    }

    def process_response(self, response: dict) -> AUSResult:
        """
        Processes DU response into internal format.
        """
        result = AUSResult(
            aus_system='DU',
            case_file_id=response['caseFileIdentifier'],
            recommendation=self.RECOMMENDATION_MAP.get(
                response['recommendation']['description'],
                'UNKNOWN'
            ),
            risk_class=response.get('riskAssessment', {}).get('riskClass'),
        )

        # Process eligibility
        result.fannie_eligible = response['eligibility']['fannieEligible']
        result.appraisal_waiver_eligible = response.get(
            'collateralAssessment', {}
        ).get('appraisalWaiverEligible', False)

        # Process findings
        result.findings = self._process_findings(response.get('findings', []))

        # Process evaluated ratios
        result.evaluated_ltv = response.get('evaluatedRatios', {}).get('ltv')
        result.evaluated_dti = response.get('evaluatedRatios', {}).get('dti')

        return result

    def _process_findings(self, findings: list) -> List[AUSFinding]:
        """
        Converts DU findings to internal format.
        """
        processed = []
        for finding in findings:
            processed.append(AUSFinding(
                code=finding['code'],
                category=finding['category'],
                description=finding['description'],
                severity=self._map_severity(finding['priority']),
                is_prior_to_doc=finding.get('priorToDoc', False),
                is_prior_to_funding=finding.get('priorToFunding', False),
                is_prior_to_purchase=finding.get('priorToPurchase', False)
            ))
        return processed
```

### Integration Service
```python
class DesktopUnderwriterService:
    """
    Service for interacting with Fannie Mae DU.
    """

    def __init__(self, config: DUConfig):
        self.config = config
        self.auth_client = OAuth2Client(config.auth)
        self.http_client = HTTPClient(timeout=120)  # DU can take time

    async def submit_loan(self, loan: Loan) -> AUSSubmission:
        """
        Submits a loan to DU for automated underwriting.
        """
        # Get OAuth token
        token = await self.auth_client.get_token()

        # Build MISMO request
        request_builder = DURequestBuilder(loan)
        request_payload = request_builder.build()

        # Submit to DU
        response = await self.http_client.post(
            url=f"{self.config.base_url}/submissions",
            headers={
                'Authorization': f'Bearer {token}',
                'Content-Type': 'application/json',
                'X-Request-ID': str(uuid.uuid4())
            },
            json=request_payload
        )

        if response.status_code == 202:
            # Submission accepted, poll for results
            submission_id = response.json()['submissionId']
            return await self._poll_for_results(submission_id, token)

        elif response.status_code == 200:
            # Synchronous response
            return self._process_response(response.json())

        else:
            raise DUSubmissionError(
                status_code=response.status_code,
                message=response.text
            )

    async def _poll_for_results(
        self,
        submission_id: str,
        token: str,
        max_attempts: int = 60,
        interval: int = 5
    ) -> AUSSubmission:
        """
        Polls DU for submission results.
        """
        for attempt in range(max_attempts):
            response = await self.http_client.get(
                url=f"{self.config.base_url}/submissions/{submission_id}",
                headers={'Authorization': f'Bearer {token}'}
            )

            status = response.json().get('status')

            if status == 'COMPLETED':
                return self._process_response(response.json())
            elif status == 'FAILED':
                raise DUSubmissionError(
                    message=response.json().get('errorMessage', 'Unknown error')
                )
            else:
                await asyncio.sleep(interval)

        raise DUTimeoutError(f"DU submission timed out after {max_attempts * interval} seconds")
```

---

## Freddie Mac Loan Product Advisor Integration

### Overview
Loan Product Advisor (LPA) is Freddie Mac's automated underwriting system.

### Connection Details
| Environment | Endpoint | Protocol |
|-------------|----------|----------|
| Production | `https://sf.freddiemac.com/lpa/api/v2` | HTTPS/REST |
| Test | `https://sf-test.freddiemac.com/lpa/api/v2` | HTTPS/REST |

### Authentication
```yaml
authentication:
  type: "OAUTH2_CLIENT_CREDENTIALS"
  token_endpoint: "https://api.freddiemac.com/oauth2/token"
  credentials:
    client_id: "${LPA_CLIENT_ID}"
    client_secret: "${LPA_CLIENT_SECRET}"
  scopes:
    - "lpa:submit"
    - "lpa:read"
  mtls:
    enabled: true
    client_cert: "${LPA_CLIENT_CERT_PATH}"
    client_key: "${LPA_CLIENT_KEY_PATH}"
```

### Request Flow
```python
class LoanProductAdvisorService:
    """
    Service for interacting with Freddie Mac LPA.
    """

    def __init__(self, config: LPAConfig):
        self.config = config
        self.auth_client = OAuth2Client(config.auth)
        self.http_client = HTTPClient(
            timeout=120,
            cert=(config.mtls.client_cert, config.mtls.client_key)
        )

    async def submit_loan(self, loan: Loan) -> AUSSubmission:
        """
        Submits a loan to LPA for automated underwriting.
        """
        token = await self.auth_client.get_token()

        # Build MISMO 3.4 request for LPA
        request_builder = LPARequestBuilder(loan)
        mismo_xml = request_builder.build_xml()

        response = await self.http_client.post(
            url=f"{self.config.base_url}/submissions",
            headers={
                'Authorization': f'Bearer {token}',
                'Content-Type': 'application/xml',
                'Accept': 'application/xml',
                'X-Freddie-Seller-Number': self.config.seller_number
            },
            data=mismo_xml
        )

        return self._process_response(response)

    def _process_response(self, response) -> AUSResult:
        """
        Processes LPA MISMO 3.4 response.
        """
        root = ET.fromstring(response.text)

        result = AUSResult(aus_system='LPA')

        # Extract LPA key number
        result.lpa_key_number = self._extract_key_number(root)

        # Extract recommendation
        recommendation = self._extract_recommendation(root)
        result.recommendation = self._map_recommendation(recommendation)

        # Extract ACE eligibility
        result.lpa_ace_eligible = self._extract_ace_eligibility(root)

        # Extract findings
        result.findings = self._extract_findings(root)

        return result

    def _map_recommendation(self, lpa_recommendation: str) -> str:
        """
        Maps LPA recommendation to internal format.
        """
        mapping = {
            'Accept': 'ACCEPT',
            'Caution': 'CAUTION',
            'Ineligible': 'INELIGIBLE',
            'Unable to Determine': 'UNABLE_TO_DETERMINE'
        }
        return mapping.get(lpa_recommendation, 'UNKNOWN')
```

### LPA-Specific Features
```python
class LPAFeatures:
    """
    LPA-specific feature handling.
    """

    def check_ace_eligibility(self, result: AUSResult) -> ACEResult:
        """
        Checks Automated Collateral Evaluation eligibility.
        """
        if not result.lpa_ace_eligible:
            return ACEResult(
                eligible=False,
                message="Loan not eligible for ACE"
            )

        return ACEResult(
            eligible=True,
            waiver_type=result.ace_waiver_type,
            message=result.ace_message
        )

    def check_asset_rep_warranty(self, result: AUSResult) -> RepWarrantyResult:
        """
        Checks asset representation and warranty relief.
        """
        return RepWarrantyResult(
            level=result.asset_rep_warranty_level,
            eligible=result.asset_rep_warranty_level in ['LEVEL_1', 'LEVEL_2']
        )
```

---

## Plaid Integration

### Overview
Plaid provides real-time access to consumer financial data for VOA and VOI.

### Connection Details
| Environment | Endpoint | Protocol |
|-------------|----------|----------|
| Production | `https://production.plaid.com` | HTTPS/REST |
| Sandbox | `https://sandbox.plaid.com` | HTTPS/REST |
| Development | `https://development.plaid.com` | HTTPS/REST |

### Authentication
```yaml
authentication:
  type: "API_KEY"
  headers:
    PLAID-CLIENT-ID: "${PLAID_CLIENT_ID}"
    PLAID-SECRET: "${PLAID_SECRET}"
  webhook_secret: "${PLAID_WEBHOOK_SECRET}"
```

### Link Token Flow
```python
class PlaidService:
    """
    Service for Plaid integration.
    """

    def __init__(self, config: PlaidConfig):
        self.config = config
        self.client = plaid.Client(
            client_id=config.client_id,
            secret=config.secret,
            environment=config.environment
        )

    async def create_link_token(
        self,
        user_id: str,
        products: List[str],
        webhook_url: str
    ) -> LinkTokenResponse:
        """
        Creates a Plaid Link token for consumer authorization.
        """
        request = LinkTokenCreateRequest(
            user=LinkTokenCreateRequestUser(
                client_user_id=user_id
            ),
            client_name="LOS System",
            products=[Products(p) for p in products],  # ['assets', 'income']
            country_codes=[CountryCode('US')],
            language='en',
            webhook=webhook_url,
            link_customization_name='mortgage',
            account_filters=LinkTokenAccountFilters(
                depository=DepositoryFilter(
                    account_subtypes=[
                        AccountSubtype('checking'),
                        AccountSubtype('savings')
                    ]
                )
            )
        )

        response = self.client.link_token_create(request)
        return LinkTokenResponse(
            link_token=response['link_token'],
            expiration=response['expiration'],
            request_id=response['request_id']
        )

    async def exchange_public_token(self, public_token: str) -> AccessTokenResponse:
        """
        Exchanges public token for access token after user completes Link.
        """
        request = ItemPublicTokenExchangeRequest(
            public_token=public_token
        )
        response = self.client.item_public_token_exchange(request)

        return AccessTokenResponse(
            access_token=response['access_token'],
            item_id=response['item_id']
        )

    async def get_asset_report(
        self,
        access_tokens: List[str],
        days_requested: int = 60
    ) -> AssetReport:
        """
        Creates and retrieves an asset report.
        """
        # Create asset report
        create_request = AssetReportCreateRequest(
            access_tokens=access_tokens,
            days_requested=days_requested,
            options=AssetReportCreateRequestOptions(
                client_report_id=str(uuid.uuid4()),
                webhook='https://los.example.com/webhooks/plaid/assets',
                include_fast_report=True
            )
        )

        create_response = self.client.asset_report_create(create_request)
        asset_report_token = create_response['asset_report_token']

        # Poll for completion
        return await self._poll_asset_report(asset_report_token)

    async def _poll_asset_report(
        self,
        token: str,
        max_attempts: int = 60,
        interval: int = 5
    ) -> AssetReport:
        """
        Polls for asset report completion.
        """
        for attempt in range(max_attempts):
            try:
                get_request = AssetReportGetRequest(
                    asset_report_token=token
                )
                response = self.client.asset_report_get(get_request)
                return self._parse_asset_report(response['report'])
            except plaid.errors.PlaidError as e:
                if e.code == 'PRODUCT_NOT_READY':
                    await asyncio.sleep(interval)
                else:
                    raise

        raise PlaidTimeoutError("Asset report generation timed out")

    def _parse_asset_report(self, report: dict) -> AssetReport:
        """
        Parses Plaid asset report into internal format.
        """
        parsed = AssetReport(
            report_id=report['asset_report_id'],
            generated_at=report['date_generated'],
            days_requested=report['days_requested']
        )

        for item in report['items']:
            institution = item['institution_name']
            for account in item['accounts']:
                parsed.accounts.append(AssetAccount(
                    institution_name=institution,
                    account_type=account['type'],
                    account_subtype=account['subtype'],
                    account_mask=account['mask'],
                    current_balance=account['balances']['current'],
                    available_balance=account['balances']['available'],
                    owner_names=self._extract_owners(account['owners']),
                    transactions=self._parse_transactions(
                        account.get('transactions', [])
                    ),
                    historical_balances=self._parse_historical_balances(
                        account.get('historical_balances', [])
                    )
                ))

        return parsed
```

### Income Verification (Plaid Income)
```python
class PlaidIncomeService:
    """
    Plaid Income verification service.
    """

    async def create_income_verification(
        self,
        user_id: str,
        webhook_url: str
    ) -> IncomeVerificationResponse:
        """
        Initiates Plaid Income verification flow.
        """
        request = IncomeVerificationCreateRequest(
            user=IncomeVerificationCreateRequestUser(
                client_user_id=user_id
            ),
            options=IncomeVerificationCreateRequestOptions(
                webhook=webhook_url,
                income_source_types=[
                    IncomeSourceType('payroll'),
                    IncomeSourceType('bank')
                ]
            )
        )

        response = self.client.income_verification_create(request)

        return IncomeVerificationResponse(
            income_verification_id=response['income_verification_id'],
            request_id=response['request_id']
        )

    async def get_paystubs(
        self,
        income_verification_id: str
    ) -> PaystubsResponse:
        """
        Retrieves paystub data from income verification.
        """
        request = IncomeVerificationPaystubsGetRequest(
            income_verification_id=income_verification_id
        )

        response = self.client.income_verification_paystubs_get(request)

        return self._parse_paystubs(response['paystubs'])
```

### Webhook Handling
```python
class PlaidWebhookHandler:
    """
    Handles Plaid webhook events.
    """

    def __init__(self, webhook_secret: str, event_bus: EventBus):
        self.webhook_secret = webhook_secret
        self.event_bus = event_bus

    def verify_webhook(self, request_body: bytes, signature: str) -> bool:
        """
        Verifies Plaid webhook signature.
        """
        expected = hmac.new(
            self.webhook_secret.encode(),
            request_body,
            hashlib.sha256
        ).hexdigest()
        return hmac.compare_digest(expected, signature)

    async def handle_webhook(self, event: dict):
        """
        Processes Plaid webhook event.
        """
        webhook_type = event['webhook_type']
        webhook_code = event['webhook_code']

        handlers = {
            ('ASSETS', 'PRODUCT_READY'): self._handle_asset_report_ready,
            ('ASSETS', 'ERROR'): self._handle_asset_report_error,
            ('INCOME', 'INCOME_VERIFICATION_STATUS_UPDATED'): self._handle_income_update,
            ('ITEM', 'ERROR'): self._handle_item_error,
            ('ITEM', 'PENDING_EXPIRATION'): self._handle_pending_expiration,
        }

        handler = handlers.get((webhook_type, webhook_code))
        if handler:
            await handler(event)

    async def _handle_asset_report_ready(self, event: dict):
        """
        Asset report is ready for retrieval.
        """
        await self.event_bus.publish('plaid.asset_report.ready', {
            'asset_report_id': event['asset_report_id'],
            'item_id': event['item_id']
        })
```

---

## Finicity Integration

### Overview
Finicity (Mastercard) provides alternative asset and income verification.

### Connection Details
| Environment | Endpoint | Protocol |
|-------------|----------|----------|
| Production | `https://api.finicity.com` | HTTPS/REST |
| Sandbox | `https://api.finicity.com` | HTTPS/REST |

### Authentication
```python
class FinicityAuthClient:
    """
    Handles Finicity authentication.
    """

    def __init__(self, config: FinicityConfig):
        self.config = config
        self.partner_id = config.partner_id
        self.partner_secret = config.partner_secret
        self.app_key = config.app_key
        self._token = None
        self._token_expiry = None

    async def get_token(self) -> str:
        """
        Gets or refreshes Finicity access token.
        """
        if self._token and datetime.utcnow() < self._token_expiry:
            return self._token

        response = await self._authenticate()
        self._token = response['token']
        self._token_expiry = datetime.utcnow() + timedelta(hours=2)

        return self._token

    async def _authenticate(self) -> dict:
        """
        Authenticates with Finicity.
        """
        async with aiohttp.ClientSession() as session:
            async with session.post(
                f"{self.config.base_url}/aggregation/v2/partners/authentication",
                headers={
                    'Content-Type': 'application/json',
                    'Finicity-App-Key': self.app_key
                },
                json={
                    'partnerId': self.partner_id,
                    'partnerSecret': self.partner_secret
                }
            ) as response:
                return await response.json()
```

### VOA Report Generation
```python
class FinicityVOAService:
    """
    Finicity VOA (Verification of Assets) service.
    """

    async def generate_voa_report(
        self,
        customer_id: str,
        account_ids: List[str],
        report_type: str = 'voa'
    ) -> VOAReport:
        """
        Generates a Finicity VOA report.
        """
        token = await self.auth_client.get_token()

        response = await self.http_client.post(
            url=f"{self.config.base_url}/decisioning/v2/customers/{customer_id}/{report_type}",
            headers={
                'Finicity-App-Token': token,
                'Finicity-App-Key': self.config.app_key,
                'Content-Type': 'application/json'
            },
            json={
                'accountIds': account_ids,
                'reportCustomFields': [
                    {'label': 'loanId', 'value': self.loan_id},
                    {'label': 'borrowerId', 'value': self.borrower_id}
                ]
            }
        )

        report_id = response.json()['id']

        # Poll for completion
        return await self._poll_report(customer_id, report_id, token)

    async def _poll_report(
        self,
        customer_id: str,
        report_id: str,
        token: str
    ) -> VOAReport:
        """
        Polls for report completion.
        """
        for _ in range(60):
            response = await self.http_client.get(
                url=f"{self.config.base_url}/decisioning/v2/customers/{customer_id}/reports/{report_id}",
                headers={
                    'Finicity-App-Token': token,
                    'Finicity-App-Key': self.config.app_key
                }
            )

            data = response.json()
            if data['status'] == 'success':
                return self._parse_voa_report(data)
            elif data['status'] == 'failure':
                raise FinicityReportError(data.get('errorMessage'))

            await asyncio.sleep(5)

        raise FinicityTimeoutError("VOA report generation timed out")
```

---

## The Work Number Integration

### Overview
The Work Number (Equifax Workforce Solutions) provides employment and income verification.

### Connection Details
| Environment | Endpoint | Protocol |
|-------------|----------|----------|
| Production | `https://api.theworknumber.com/v1` | HTTPS/REST |
| Test | `https://api-test.theworknumber.com/v1` | HTTPS/REST |

### Authentication
```yaml
authentication:
  type: "API_KEY"
  headers:
    X-API-Key: "${TWN_API_KEY}"
    X-Client-ID: "${TWN_CLIENT_ID}"
  certificate:
    client_cert: "${TWN_CLIENT_CERT_PATH}"
```

### VOE Request
```python
class TheWorkNumberService:
    """
    The Work Number integration service.
    """

    async def request_voe(
        self,
        employee_ssn: str,
        employee_name: str,
        employer_name: str,
        permissible_purpose: str
    ) -> VOERequest:
        """
        Requests employment verification from TWN.
        """
        request_body = {
            'employee': {
                'ssn': employee_ssn,
                'firstName': employee_name.split()[0],
                'lastName': employee_name.split()[-1]
            },
            'employer': {
                'name': employer_name
            },
            'requestType': 'VERIFICATION_OF_EMPLOYMENT',
            'permissiblePurpose': permissible_purpose,
            'options': {
                'includeIncome': True,
                'includeProbability': True,
                'includeHistory': True
            }
        }

        response = await self.http_client.post(
            url=f"{self.config.base_url}/verifications",
            headers={
                'X-API-Key': self.config.api_key,
                'X-Client-ID': self.config.client_id,
                'Content-Type': 'application/json'
            },
            json=request_body
        )

        return self._parse_voe_response(response.json())

    def _parse_voe_response(self, data: dict) -> VOEResult:
        """
        Parses TWN VOE response.
        """
        return VOEResult(
            verification_id=data['verificationId'],
            status=data['status'],
            employment=EmploymentData(
                employer_name=data['employer']['name'],
                start_date=data['employment']['hireDate'],
                job_title=data['employment']['title'],
                status=data['employment']['status'],
                is_active=data['employment']['isActive']
            ),
            income=IncomeData(
                base_rate=data['income']['baseRate'],
                pay_frequency=data['income']['payFrequency'],
                annual_income=data['income']['annualizedIncome'],
                ytd_gross=data['income']['ytdGross']
            ) if data.get('income') else None,
            probability=data.get('probabilityOfContinuedEmployment'),
            response_date=data['responseDate']
        )
```

---

## IRS 4506-C Vendor Integration

### Overview
IRS 4506-C vendors (CoreLogic, DataVerify) facilitate tax transcript requests.

### Supported Vendors
| Vendor | API Type | Turnaround |
|--------|----------|------------|
| CoreLogic | REST API | 3-5 business days |
| DataVerify | SOAP/REST | 3-5 business days |
| Compulink | REST API | 3-5 business days |

### Request Flow
```python
class TaxTranscriptService:
    """
    Tax transcript request service.
    """

    def __init__(self, vendor: str, config: TaxConfig):
        self.vendor = vendor
        self.config = config
        self.client = self._create_client(vendor)

    async def request_transcript(
        self,
        taxpayer: TaxpayerInfo,
        tax_years: List[int],
        transcript_type: str,
        form_4506c_doc_id: str
    ) -> TaxTranscriptRequest:
        """
        Submits 4506-C request to IRS via vendor.
        """
        request = {
            'taxpayer': {
                'ssn': taxpayer.ssn,
                'firstName': taxpayer.first_name,
                'lastName': taxpayer.last_name,
                'currentAddress': self._format_address(taxpayer.current_address),
                'filingAddress': self._format_address(taxpayer.filing_address)
            },
            'taxYears': tax_years,
            'transcriptType': transcript_type,
            'form4506c': {
                'documentId': form_4506c_doc_id,
                'signedDate': datetime.utcnow().isoformat()
            }
        }

        if taxpayer.spouse:
            request['spouse'] = {
                'ssn': taxpayer.spouse.ssn,
                'firstName': taxpayer.spouse.first_name,
                'lastName': taxpayer.spouse.last_name
            }

        response = await self.client.submit_request(request)

        return TaxTranscriptRequest(
            request_id=response['requestId'],
            vendor_reference=response['vendorReference'],
            status='SUBMITTED_TO_VENDOR',
            estimated_completion=response.get('estimatedCompletionDate'),
            tax_years=tax_years
        )

    async def check_status(self, request_id: str) -> TaxTranscriptStatus:
        """
        Checks status of tax transcript request.
        """
        response = await self.client.get_status(request_id)

        return TaxTranscriptStatus(
            request_id=request_id,
            status=self._map_status(response['status']),
            irs_status=response.get('irsStatus'),
            results=[
                TaxYearResult(
                    year=r['taxYear'],
                    status=r['status'],
                    transcript_available=r.get('transcriptAvailable', False)
                )
                for r in response.get('yearResults', [])
            ]
        )
```

---

## Event Architecture

### Events Published

```python
CREDIT_VERIFICATION_EVENTS = {
    # Credit Report Events
    'credit.report.ordered': {
        'description': 'Credit report order submitted',
        'payload': ['loan_id', 'borrower_id', 'request_id', 'report_type']
    },
    'credit.report.received': {
        'description': 'Credit report received from vendor',
        'payload': ['loan_id', 'credit_report_id', 'representative_score']
    },
    'credit.report.parsed': {
        'description': 'Credit report fully parsed and stored',
        'payload': ['loan_id', 'credit_report_id', 'tradeline_count', 'score_summary']
    },
    'credit.report.failed': {
        'description': 'Credit report order failed',
        'payload': ['loan_id', 'request_id', 'error_code', 'error_message']
    },
    'credit.report.expiring': {
        'description': 'Credit report approaching expiration',
        'payload': ['loan_id', 'credit_report_id', 'expiration_date', 'days_remaining']
    },

    # Verification Events
    'verification.voe.ordered': {
        'description': 'VOE request submitted',
        'payload': ['loan_id', 'borrower_id', 'employer_name', 'vendor']
    },
    'verification.voe.completed': {
        'description': 'VOE verification completed',
        'payload': ['loan_id', 'voe_request_id', 'result_status', 'income_verified']
    },
    'verification.voi.ordered': {
        'description': 'VOI request submitted',
        'payload': ['loan_id', 'borrower_id', 'vendor']
    },
    'verification.voi.completed': {
        'description': 'VOI verification completed',
        'payload': ['loan_id', 'voi_request_id', 'verified_income']
    },
    'verification.voa.ordered': {
        'description': 'VOA request submitted',
        'payload': ['loan_id', 'borrower_id', 'vendor']
    },
    'verification.voa.consumer_authorized': {
        'description': 'Consumer completed VOA authorization',
        'payload': ['loan_id', 'voa_request_id', 'institutions_linked']
    },
    'verification.voa.completed': {
        'description': 'VOA verification completed',
        'payload': ['loan_id', 'voa_request_id', 'total_assets', 'accounts_count']
    },

    # AUS Events
    'aus.submitted': {
        'description': 'AUS submission sent',
        'payload': ['loan_id', 'submission_id', 'aus_system']
    },
    'aus.completed': {
        'description': 'AUS results received',
        'payload': ['loan_id', 'submission_id', 'recommendation', 'findings_count']
    },
    'aus.finding.cleared': {
        'description': 'AUS finding cleared',
        'payload': ['loan_id', 'finding_id', 'cleared_by']
    },

    # Tax Transcript Events
    'tax.transcript.ordered': {
        'description': 'Tax transcript request submitted',
        'payload': ['loan_id', 'borrower_id', 'tax_years']
    },
    'tax.transcript.received': {
        'description': 'Tax transcript received from IRS',
        'payload': ['loan_id', 'request_id', 'years_received']
    },

    # Fraud Events
    'fraud.alert.created': {
        'description': 'New fraud alert detected',
        'payload': ['loan_id', 'alert_id', 'alert_type', 'severity']
    },
    'fraud.alert.cleared': {
        'description': 'Fraud alert cleared',
        'payload': ['loan_id', 'alert_id', 'cleared_by', 'resolution']
    }
}
```

### Event Consumers

```python
EVENT_CONSUMERS = {
    'loan-processing-service': [
        'credit.report.parsed',
        'verification.voe.completed',
        'verification.voi.completed',
        'verification.voa.completed',
        'aus.completed'
    ],
    'underwriting-service': [
        'credit.report.parsed',
        'aus.completed',
        'fraud.alert.created'
    ],
    'notification-service': [
        'credit.report.expiring',
        'verification.voa.consumer_authorized',
        'fraud.alert.created'
    ],
    'compliance-service': [
        'credit.report.received',
        'fraud.alert.created',
        'fraud.alert.cleared'
    ],
    'pricing-service': [
        'credit.report.parsed'
    ]
}
```

---

## Error Handling and Retry Strategies

### Retry Configuration

```python
RETRY_STRATEGIES = {
    'credco': {
        'max_retries': 3,
        'initial_delay_ms': 1000,
        'max_delay_ms': 30000,
        'backoff_multiplier': 2,
        'jitter': True,
        'retryable_errors': ['E005', 'E006', 'E007', 'TIMEOUT', 'CONNECTION_ERROR']
    },
    'du': {
        'max_retries': 2,
        'initial_delay_ms': 5000,
        'max_delay_ms': 60000,
        'backoff_multiplier': 2,
        'jitter': True,
        'retryable_errors': ['SERVICE_UNAVAILABLE', 'TIMEOUT', 'RATE_LIMITED']
    },
    'lpa': {
        'max_retries': 2,
        'initial_delay_ms': 5000,
        'max_delay_ms': 60000,
        'backoff_multiplier': 2,
        'jitter': True,
        'retryable_errors': ['503', '504', 'TIMEOUT']
    },
    'plaid': {
        'max_retries': 3,
        'initial_delay_ms': 2000,
        'max_delay_ms': 30000,
        'backoff_multiplier': 2,
        'jitter': True,
        'retryable_errors': ['INTERNAL_SERVER_ERROR', 'RATE_LIMIT_EXCEEDED']
    },
    'twn': {
        'max_retries': 2,
        'initial_delay_ms': 3000,
        'max_delay_ms': 30000,
        'backoff_multiplier': 2,
        'jitter': True,
        'retryable_errors': ['SERVICE_ERROR', 'TIMEOUT']
    }
}
```

### Circuit Breaker Configuration

```python
CIRCUIT_BREAKER_CONFIG = {
    'credco': {
        'failure_threshold': 5,
        'success_threshold': 2,
        'timeout_seconds': 60,
        'half_open_max_calls': 3
    },
    'du': {
        'failure_threshold': 3,
        'success_threshold': 2,
        'timeout_seconds': 120,
        'half_open_max_calls': 2
    },
    'lpa': {
        'failure_threshold': 3,
        'success_threshold': 2,
        'timeout_seconds': 120,
        'half_open_max_calls': 2
    },
    'plaid': {
        'failure_threshold': 5,
        'success_threshold': 3,
        'timeout_seconds': 60,
        'half_open_max_calls': 3
    }
}
```

### Fallback Strategies

```python
class FallbackHandler:
    """
    Handles fallback scenarios for vendor failures.
    """

    async def handle_credit_failure(
        self,
        loan_id: str,
        primary_error: Exception
    ) -> FallbackResult:
        """
        Handles credit report vendor failure.
        """
        # Log primary failure
        logger.error(f"Primary credit vendor failed: {primary_error}")

        # Attempt single-bureau pulls if tri-merge failed
        for bureau in ['EQUIFAX', 'EXPERIAN', 'TRANSUNION']:
            try:
                result = await self._pull_single_bureau(loan_id, bureau)
                if result.success:
                    return FallbackResult(
                        success=True,
                        fallback_type='SINGLE_BUREAU',
                        data=result
                    )
            except Exception as e:
                logger.warning(f"Single bureau {bureau} failed: {e}")

        # No fallback available
        return FallbackResult(
            success=False,
            fallback_type='NONE',
            requires_manual_action=True,
            message="All credit bureau attempts failed - manual intervention required"
        )

    async def handle_voe_failure(
        self,
        loan_id: str,
        employer_name: str,
        primary_error: Exception
    ) -> FallbackResult:
        """
        Handles VOE vendor failure.
        """
        # TWN failed, fall back to manual verification
        return FallbackResult(
            success=False,
            fallback_type='MANUAL',
            requires_manual_action=True,
            message="Automated VOE unavailable - manual verification required",
            alternative_actions=[
                "Order written VOE directly from employer",
                "Accept verbal VOE with documentation"
            ]
        )
```

---

## Monitoring and Alerting

### Metrics to Track

```python
INTEGRATION_METRICS = {
    'request_count': {
        'type': 'counter',
        'labels': ['vendor', 'request_type', 'status']
    },
    'request_duration_ms': {
        'type': 'histogram',
        'labels': ['vendor', 'request_type'],
        'buckets': [100, 500, 1000, 2000, 5000, 10000, 30000, 60000]
    },
    'error_count': {
        'type': 'counter',
        'labels': ['vendor', 'error_code', 'is_retryable']
    },
    'circuit_breaker_state': {
        'type': 'gauge',
        'labels': ['vendor'],
        'values': {'CLOSED': 0, 'HALF_OPEN': 1, 'OPEN': 2}
    },
    'retry_count': {
        'type': 'counter',
        'labels': ['vendor', 'request_type']
    },
    'webhook_received': {
        'type': 'counter',
        'labels': ['vendor', 'event_type']
    }
}
```

### Alerting Rules

```yaml
alerts:
  - name: "credit_vendor_high_error_rate"
    condition: "error_rate > 10%"
    duration: "5m"
    severity: "critical"
    notification: ["pagerduty", "slack"]

  - name: "circuit_breaker_open"
    condition: "circuit_breaker_state == 2"
    duration: "1m"
    severity: "critical"
    notification: ["pagerduty", "slack"]

  - name: "credit_response_time_high"
    condition: "p95_latency > 30000ms"
    duration: "10m"
    severity: "warning"
    notification: ["slack"]

  - name: "aus_submission_failure_rate"
    condition: "aus_error_rate > 5%"
    duration: "5m"
    severity: "high"
    notification: ["pagerduty", "slack"]

  - name: "plaid_webhook_delayed"
    condition: "webhook_delay > 5m"
    duration: "10m"
    severity: "warning"
    notification: ["slack"]
```

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | Senior Architect | Initial specification |
