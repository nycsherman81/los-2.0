# Module 11: Reporting & Analytics - Integrations

## Overview

This document defines the integration specifications for the Reporting & Analytics module, including data warehouse connections, BI tool integrations, scheduled export delivery mechanisms, and event subscriptions.

---

## Table of Contents

1. [Data Warehouse Integration](#1-data-warehouse-integration)
2. [BI Tool Integrations](#2-bi-tool-integrations)
3. [Scheduled Export Delivery](#3-scheduled-export-delivery)
4. [Events Consumed](#4-events-consumed)
5. [Events Published](#5-events-published)
6. [External System Integrations](#6-external-system-integrations)

---

## 1. Data Warehouse Integration

### 1.1 Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    Operational Database (OLTP)                   │
│                         PostgreSQL                               │
└─────────────────────┬───────────────────────────────────────────┘
                      │
                      │ CDC (Change Data Capture)
                      │ Debezium / AWS DMS
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Streaming Layer                               │
│                  Apache Kafka / Kinesis                          │
└─────────────────────┬───────────────────────────────────────────┘
                      │
                      │ ETL Processing
                      │ Apache Spark / dbt
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Data Warehouse (OLAP)                         │
│              Snowflake / Redshift / BigQuery                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Raw Layer  │  │  Stage Layer │  │  Mart Layer  │          │
│  │   (Bronze)   │──▶│   (Silver)   │──▶│   (Gold)     │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                      │
                      │ Query Interface
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Reporting Layer                               │
│         ┌─────────────┐    ┌─────────────┐                      │
│         │  LOS Report │    │   BI Tools  │                      │
│         │   Engine    │    │(Tableau/PBI)│                      │
│         └─────────────┘    └─────────────┘                      │
└─────────────────────────────────────────────────────────────────┘
```

---

### 1.2 Data Warehouse Connection Configuration

#### Snowflake Connection

```yaml
connection:
  name: "LOS_SNOWFLAKE_DW"
  type: "SNOWFLAKE"

  # Connection Parameters
  account: "${SNOWFLAKE_ACCOUNT}"
  warehouse: "LOS_REPORTING_WH"
  database: "LOS_ANALYTICS"
  schema: "MART"

  # Authentication
  authentication:
    type: "KEY_PAIR"
    username: "${SNOWFLAKE_USER}"
    private_key_path: "vault://secrets/snowflake/private_key"
    private_key_passphrase: "vault://secrets/snowflake/passphrase"

  # Connection Pool
  pool:
    min_connections: 2
    max_connections: 20
    connection_timeout_seconds: 30
    idle_timeout_minutes: 10

  # Query Settings
  query_settings:
    statement_timeout_seconds: 900
    default_role: "LOS_REPORTING_ROLE"
    default_warehouse: "LOS_REPORTING_WH"
```

#### Amazon Redshift Connection

```yaml
connection:
  name: "LOS_REDSHIFT_DW"
  type: "REDSHIFT"

  # Connection Parameters
  host: "${REDSHIFT_HOST}"
  port: 5439
  database: "los_analytics"
  schema: "mart"

  # Authentication
  authentication:
    type: "IAM"
    cluster_identifier: "los-analytics-cluster"
    region: "us-east-1"
    iam_role: "arn:aws:iam::123456789:role/RedshiftReportingRole"

  # SSL Configuration
  ssl:
    enabled: true
    mode: "verify-full"
    root_cert_path: "/certs/redshift-ca.pem"

  # Connection Pool
  pool:
    min_connections: 5
    max_connections: 50
```

---

### 1.3 Data Mart Schemas

#### Loan Fact Table

```sql
-- Data Warehouse: Loan Fact Table
CREATE TABLE mart.fact_loans (
    -- Surrogate Key
    loan_sk                     BIGINT IDENTITY PRIMARY KEY,

    -- Natural Key
    loan_id                     VARCHAR(36) NOT NULL,
    loan_number                 VARCHAR(50) NOT NULL,

    -- Dimension Keys
    borrower_sk                 BIGINT REFERENCES dim_borrowers(borrower_sk),
    property_sk                 BIGINT REFERENCES dim_properties(property_sk),
    product_sk                  BIGINT REFERENCES dim_products(product_sk),
    loan_officer_sk             BIGINT REFERENCES dim_employees(employee_sk),
    processor_sk                BIGINT REFERENCES dim_employees(employee_sk),
    underwriter_sk              BIGINT REFERENCES dim_employees(employee_sk),
    branch_sk                   BIGINT REFERENCES dim_branches(branch_sk),
    organization_sk             BIGINT REFERENCES dim_organizations(organization_sk),

    -- Date Keys
    application_date_sk         INTEGER REFERENCES dim_date(date_sk),
    lock_date_sk                INTEGER REFERENCES dim_date(date_sk),
    approval_date_sk            INTEGER REFERENCES dim_date(date_sk),
    closing_date_sk             INTEGER REFERENCES dim_date(date_sk),
    funded_date_sk              INTEGER REFERENCES dim_date(date_sk),

    -- Loan Attributes
    loan_type                   VARCHAR(20),
    loan_purpose                VARCHAR(20),
    occupancy_type              VARCHAR(20),
    channel                     VARCHAR(20),

    -- Measures
    loan_amount                 DECIMAL(15,2),
    appraised_value             DECIMAL(15,2),
    purchase_price              DECIMAL(15,2),
    interest_rate               DECIMAL(6,4),
    ltv_ratio                   DECIMAL(6,4),
    cltv_ratio                  DECIMAL(6,4),
    dti_ratio                   DECIMAL(6,4),
    credit_score                INTEGER,

    -- Status
    current_status              VARCHAR(30),
    current_milestone           VARCHAR(30),

    -- Calculated Metrics
    days_to_fund                INTEGER,
    days_in_processing          INTEGER,
    days_in_underwriting        INTEGER,
    condition_count             INTEGER,

    -- Audit
    source_system               VARCHAR(50),
    source_updated_at           TIMESTAMP,
    dw_created_at               TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    dw_updated_at               TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    dw_batch_id                 BIGINT
);

-- Clustered index for common query patterns
ALTER TABLE mart.fact_loans
ADD CLUSTERING KEY (funded_date_sk, organization_sk, branch_sk);
```

#### Pipeline Snapshot Fact Table

```sql
-- Daily pipeline snapshot for trend analysis
CREATE TABLE mart.fact_pipeline_snapshot (
    -- Keys
    snapshot_date_sk            INTEGER NOT NULL REFERENCES dim_date(date_sk),
    organization_sk             BIGINT NOT NULL REFERENCES dim_organizations(organization_sk),
    branch_sk                   BIGINT REFERENCES dim_branches(branch_sk),
    loan_officer_sk             BIGINT REFERENCES dim_employees(employee_sk),
    status                      VARCHAR(30) NOT NULL,
    loan_type                   VARCHAR(20),
    channel                     VARCHAR(20),

    -- Measures
    loan_count                  INTEGER NOT NULL,
    total_volume                DECIMAL(18,2) NOT NULL,
    avg_loan_amount             DECIMAL(15,2),
    avg_days_in_status          DECIMAL(10,2),
    locks_expiring_7_days       INTEGER,
    closing_within_14_days      INTEGER,

    -- Audit
    dw_created_at               TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (snapshot_date_sk, organization_sk, COALESCE(branch_sk, 0),
                 COALESCE(loan_officer_sk, 0), status, COALESCE(loan_type, 'ALL'),
                 COALESCE(channel, 'ALL'))
);
```

---

### 1.4 ETL/ELT Processing

#### dbt Model Example

```sql
-- models/mart/fact_production.sql
{{
    config(
        materialized='incremental',
        unique_key='loan_id',
        cluster_by=['funded_date_sk', 'organization_sk']
    )
}}

WITH source_loans AS (
    SELECT *
    FROM {{ ref('stg_loans') }}
    WHERE status = 'FUNDED'
    {% if is_incremental() %}
    AND _dw_updated_at > (SELECT MAX(dw_updated_at) FROM {{ this }})
    {% endif %}
),

enriched AS (
    SELECT
        l.loan_id,
        l.loan_number,

        -- Dimension lookups
        COALESCE(dd_app.date_sk, -1) AS application_date_sk,
        COALESCE(dd_fund.date_sk, -1) AS funded_date_sk,
        COALESCE(do.organization_sk, -1) AS organization_sk,
        COALESCE(db.branch_sk, -1) AS branch_sk,
        COALESCE(dlo.employee_sk, -1) AS loan_officer_sk,

        -- Measures
        l.loan_amount,
        l.interest_rate,

        -- Calculated
        DATEDIFF('day', l.application_date, l.funded_date) AS days_to_fund,

        -- Audit
        l._dw_updated_at AS source_updated_at,
        CURRENT_TIMESTAMP AS dw_updated_at

    FROM source_loans l
    LEFT JOIN {{ ref('dim_date') }} dd_app
        ON l.application_date = dd_app.calendar_date
    LEFT JOIN {{ ref('dim_date') }} dd_fund
        ON l.funded_date = dd_fund.calendar_date
    LEFT JOIN {{ ref('dim_organizations') }} do
        ON l.organization_id = do.organization_id
    LEFT JOIN {{ ref('dim_branches') }} db
        ON l.branch_id = db.branch_id
    LEFT JOIN {{ ref('dim_employees') }} dlo
        ON l.loan_officer_id = dlo.employee_id
)

SELECT * FROM enriched
```

---

### 1.5 Real-Time Data Sync

#### Change Data Capture Configuration

```yaml
# Debezium Connector Configuration
connector:
  name: "los-loans-cdc"
  config:
    connector.class: "io.debezium.connector.postgresql.PostgresConnector"

    # Source Database
    database.hostname: "${DB_HOST}"
    database.port: "5432"
    database.user: "${DB_CDC_USER}"
    database.password: "${DB_CDC_PASSWORD}"
    database.dbname: "los_production"

    # Tables to Capture
    table.include.list: >
      public.loans,
      public.borrowers,
      public.properties,
      public.loan_status_history,
      public.conditions,
      public.disclosures

    # Kafka Topic
    topic.prefix: "los.cdc"

    # Snapshot Configuration
    snapshot.mode: "initial"

    # Transform Configuration
    transforms: "unwrap,route"
    transforms.unwrap.type: "io.debezium.transforms.ExtractNewRecordState"
    transforms.route.type: "org.apache.kafka.connect.transforms.RegexRouter"
    transforms.route.regex: "los.cdc.public.(.*)"
    transforms.route.replacement: "los.dw.$1"

    # Error Handling
    errors.tolerance: "all"
    errors.log.enable: "true"
    errors.deadletterqueue.topic.name: "los.cdc.dlq"
```

---

## 2. BI Tool Integrations

### 2.1 Tableau Integration

#### Tableau Server Configuration

```yaml
tableau:
  server:
    url: "https://tableau.company.com"
    site_id: "LOS"
    api_version: "3.19"

  authentication:
    type: "JWT"
    client_id: "${TABLEAU_CLIENT_ID}"
    secret_id: "${TABLEAU_SECRET_ID}"
    secret_value: "vault://secrets/tableau/secret"
    username: "los-service-account"

  publishing:
    project_name: "LOS Analytics"
    default_permissions:
      - group: "LOS Analysts"
        capabilities:
          - "Read"
          - "Filter"
          - "ExportData"
      - group: "LOS Executives"
        capabilities:
          - "Read"
          - "Filter"

  data_sources:
    - name: "LOS Production Data"
      connection_type: "snowflake"
      warehouse: "LOS_REPORTING_WH"
      database: "LOS_ANALYTICS"
      schema: "MART"
      extract_schedule: "0 6 * * *"  # Daily at 6 AM
```

#### Tableau Embedded Analytics

```javascript
// Embedding Tableau dashboard in LOS application
const tableauConfig = {
  containerDiv: 'tableau-container',
  url: 'https://tableau.company.com/views/LOSPipelineDashboard/Overview',
  options: {
    hideTabs: true,
    hideToolbar: false,
    onFirstInteractive: function() {
      // Dashboard loaded callback
      initializeFilters();
    }
  },
  parameters: {
    'Organization': currentUserOrgId,
    'Branch': currentUserBranchId,
    'Date Range': 'Last 30 Days'
  }
};

// Initialize with JWT authentication
function initTableau(jwtToken) {
  const viz = new tableau.Viz(
    document.getElementById(tableauConfig.containerDiv),
    tableauConfig.url,
    {
      ...tableauConfig.options,
      token: jwtToken
    }
  );

  return viz;
}
```

---

### 2.2 Power BI Integration

#### Power BI Embedded Configuration

```yaml
powerbi:
  tenant_id: "${AZURE_TENANT_ID}"
  client_id: "${POWERBI_CLIENT_ID}"
  client_secret: "vault://secrets/powerbi/client_secret"

  workspace:
    id: "${POWERBI_WORKSPACE_ID}"
    name: "LOS Analytics"

  reports:
    - id: "pipeline-overview"
      name: "Pipeline Overview"
      embed_type: "REPORT"
      dataset_id: "${POWERBI_DATASET_ID}"

    - id: "production-metrics"
      name: "Production Metrics"
      embed_type: "REPORT"
      dataset_id: "${POWERBI_DATASET_ID}"

  row_level_security:
    enabled: true
    roles:
      - name: "Branch Filter"
        filter_expression: "[branch_id] = USERNAME()"
      - name: "Organization Filter"
        filter_expression: "[organization_id] IN (PATHCONTAINS(USERPRINCIPALNAME()))"

  refresh_schedule:
    type: "SCHEDULED"
    frequency: "DAILY"
    times: ["06:00", "12:00", "18:00"]
    timezone: "Eastern Standard Time"
```

#### Power BI Embed Token Generation

```typescript
// Power BI Embed Token Service
import { PowerBIClient } from "@azure/arm-powerbi";

interface EmbedConfig {
  reportId: string;
  userId: string;
  roles: string[];
}

async function generateEmbedToken(config: EmbedConfig): Promise<EmbedToken> {
  const credential = new ClientSecretCredential(
    process.env.AZURE_TENANT_ID,
    process.env.POWERBI_CLIENT_ID,
    process.env.POWERBI_CLIENT_SECRET
  );

  const client = new PowerBIClient(credential);

  // Generate token with RLS
  const tokenRequest = {
    accessLevel: "View",
    identities: [{
      username: config.userId,
      roles: config.roles,
      datasets: [process.env.POWERBI_DATASET_ID]
    }]
  };

  const response = await client.reports.generateToken(
    process.env.POWERBI_WORKSPACE_ID,
    config.reportId,
    tokenRequest
  );

  return {
    token: response.token,
    expiration: response.expiration,
    reportId: config.reportId,
    embedUrl: `https://app.powerbi.com/reportEmbed?reportId=${config.reportId}`
  };
}
```

---

### 2.3 Looker Integration

#### Looker Configuration

```yaml
looker:
  host: "https://company.looker.com"
  api_version: "4.0"

  authentication:
    client_id: "${LOOKER_CLIENT_ID}"
    client_secret: "vault://secrets/looker/client_secret"

  models:
    - name: "los_analytics"
      connection: "los_snowflake"
      includes:
        - "views/*.view.lkml"
        - "explores/*.explore.lkml"
        - "dashboards/*.dashboard.lookml"

  embed:
    domain: "los.company.com"
    secret: "vault://secrets/looker/embed_secret"
    session_length: 3600
    force_logout_login: true

  user_attributes:
    - name: "organization_id"
      type: "string"
      user_attribute_source: "SSO"
    - name: "branch_ids"
      type: "string"
      user_attribute_source: "SSO"
```

---

## 3. Scheduled Export Delivery

### 3.1 SFTP Delivery

#### SFTP Configuration

```yaml
sftp_destinations:
  - name: "CFPB_HMDA_SUBMISSION"
    description: "CFPB HMDA submission server"

    connection:
      host: "submission.cfpb.gov"
      port: 22
      username: "${CFPB_SFTP_USER}"
      authentication:
        type: "SSH_KEY"
        private_key: "vault://secrets/sftp/cfpb_private_key"
        passphrase: "vault://secrets/sftp/cfpb_passphrase"

    transfer:
      remote_directory: "/submissions/hmda/{year}/"
      filename_template: "{lei}_{year}_lar_{timestamp}.txt"
      temp_extension: ".tmp"
      transfer_mode: "BINARY"

    verification:
      verify_upload: true
      checksum_algorithm: "SHA256"
      checksum_file_extension: ".sha256"

    retry:
      max_attempts: 3
      initial_delay_seconds: 60
      backoff_multiplier: 2

  - name: "INVESTOR_DELIVERY"
    description: "Investor loan file delivery"

    connection:
      host: "sftp.investor.com"
      port: 22
      username: "${INVESTOR_SFTP_USER}"
      authentication:
        type: "PASSWORD"
        password: "vault://secrets/sftp/investor_password"

    transfer:
      remote_directory: "/incoming/loans/"
      filename_template: "{lender_id}_{date}_{sequence}.xml"

    encryption:
      type: "PGP"
      recipient_key: "vault://secrets/pgp/investor_public_key"
```

#### SFTP Delivery Service

```python
# SFTP Delivery Service Implementation
import paramiko
from typing import Optional
import hashlib

class SFTPDeliveryService:
    def __init__(self, config: SFTPConfig):
        self.config = config
        self.client: Optional[paramiko.SFTPClient] = None

    def connect(self):
        """Establish SFTP connection."""
        transport = paramiko.Transport((self.config.host, self.config.port))

        if self.config.auth_type == "SSH_KEY":
            private_key = paramiko.RSAKey.from_private_key_file(
                self.config.private_key_path,
                password=self.config.passphrase
            )
            transport.connect(username=self.config.username, pkey=private_key)
        else:
            transport.connect(
                username=self.config.username,
                password=self.config.password
            )

        self.client = paramiko.SFTPClient.from_transport(transport)

    def upload_file(
        self,
        local_path: str,
        remote_path: str,
        verify: bool = True
    ) -> DeliveryResult:
        """Upload file with verification."""
        try:
            # Upload to temp file first
            temp_remote = f"{remote_path}.tmp"
            self.client.put(local_path, temp_remote)

            # Verify upload if configured
            if verify:
                local_hash = self._calculate_hash(local_path)
                remote_hash = self._get_remote_hash(temp_remote)

                if local_hash != remote_hash:
                    self.client.remove(temp_remote)
                    raise DeliveryError("Checksum verification failed")

            # Rename to final filename
            self.client.rename(temp_remote, remote_path)

            # Upload checksum file
            if self.config.checksum_file:
                checksum_path = f"{remote_path}.sha256"
                self._upload_checksum(local_path, checksum_path)

            return DeliveryResult(
                success=True,
                remote_path=remote_path,
                file_size=os.path.getsize(local_path),
                checksum=local_hash
            )

        except Exception as e:
            return DeliveryResult(
                success=False,
                error=str(e)
            )
```

---

### 3.2 Email Delivery

#### Email Configuration

```yaml
email_delivery:
  provider: "AWS_SES"

  ses_config:
    region: "us-east-1"
    configuration_set: "los-reports"

  templates:
    report_delivery:
      subject: "{{report_name}} - {{date_range}}"
      body_template: |
        <html>
        <body>
          <p>Hello {{recipient_name}},</p>

          <p>Please find attached the <strong>{{report_name}}</strong>
          for the period {{date_range}}.</p>

          {{#if summary}}
          <h3>Report Summary</h3>
          <table>
            {{#each summary}}
            <tr>
              <td>{{this.label}}</td>
              <td>{{this.value}}</td>
            </tr>
            {{/each}}
          </table>
          {{/if}}

          <p>This report was automatically generated on {{generated_at}}.</p>

          <p>Best regards,<br>LOS Reporting System</p>
        </body>
        </html>

  limits:
    max_attachment_size_mb: 25
    max_recipients_per_email: 50

  fallback:
    large_file_action: "SEND_LINK"
    link_expiration_hours: 168
```

---

### 3.3 Cloud Storage Delivery

#### S3 Delivery Configuration

```yaml
s3_delivery:
  - name: "REGULATORY_ARCHIVE"
    bucket: "los-regulatory-exports"
    region: "us-east-1"

    path_template: "{export_type}/{year}/{month}/{filename}"

    encryption:
      type: "SSE_KMS"
      kms_key_id: "alias/los-regulatory-exports"

    access:
      cross_account_role: "arn:aws:iam::REGULATOR:role/HMDASubmission"

    lifecycle:
      transition_to_glacier: 90
      expiration_days: 2555

  - name: "INVESTOR_EXPORTS"
    bucket: "los-investor-exports"
    region: "us-east-1"

    notifications:
      sns_topic: "arn:aws:sns:us-east-1:123456789:investor-export-notifications"
      events: ["s3:ObjectCreated:*"]
```

---

## 4. Events Consumed

### 4.1 Loan Events

The Reporting module subscribes to loan lifecycle events to maintain real-time dashboards and trigger scheduled reports.

| Event | Source | Purpose |
|-------|--------|---------|
| loan.created | Loan Module | Update pipeline counts |
| loan.status_changed | Loan Module | Update status metrics, SLA tracking |
| loan.funded | Loan Module | Update production metrics |
| loan.locked | Pricing Module | Lock tracking, expiration alerts |
| loan.lock_expired | Pricing Module | Lock expiration reports |
| loan.approved | Underwriting Module | Approval rate metrics |
| loan.denied | Underwriting Module | Denial rate, HMDA tracking |
| loan.withdrawn | Loan Module | Fallout metrics |

#### Event Handler Example

```typescript
// Loan Status Change Event Handler
@EventHandler('loan.status_changed')
async handleLoanStatusChanged(event: LoanStatusChangedEvent): Promise<void> {
  const { loanId, previousStatus, newStatus, changedAt, changedBy } = event;

  // Update real-time metrics cache
  await this.metricsCache.updatePipelineMetrics({
    previousStatus,
    newStatus,
    loanAmount: event.loanAmount,
    organizationId: event.organizationId,
    branchId: event.branchId
  });

  // Update SLA tracking
  if (this.isSLATriggerStatus(newStatus)) {
    await this.slaTrackingService.handleStatusChange({
      entityType: 'LOAN',
      entityId: loanId,
      triggerEvent: `STATUS_${newStatus}`,
      timestamp: changedAt
    });
  }

  // Check for dashboard refresh needs
  await this.dashboardService.notifyMetricUpdate({
    metricCodes: ['PIPELINE_COUNT', 'PIPELINE_VOLUME', 'STATUS_DISTRIBUTION'],
    organizationId: event.organizationId
  });

  // Log for audit
  await this.auditService.logEvent({
    eventType: 'LOAN_STATUS_CHANGE',
    entityId: loanId,
    details: { previousStatus, newStatus }
  });
}
```

---

### 4.2 User Events

| Event | Source | Purpose |
|-------|--------|---------|
| user.logged_in | Auth Module | Session tracking for dashboard access |
| user.organization_changed | User Module | Update organization filter context |
| user.permissions_changed | User Module | Refresh report access permissions |

---

### 4.3 Document Events

| Event | Source | Purpose |
|-------|--------|---------|
| document.uploaded | Document Module | Condition tracking, SLA timing |
| document.verified | Document Module | Processing time metrics |
| disclosure.delivered | Disclosure Module | Compliance tracking (TRID) |

---

### 4.4 Condition Events

| Event | Source | Purpose |
|-------|--------|---------|
| condition.created | Underwriting Module | Condition count metrics |
| condition.cleared | Processing Module | Condition clearing SLA |
| condition.waived | Underwriting Module | Condition resolution tracking |

---

### 4.5 Event Subscription Configuration

```yaml
event_subscriptions:
  loan_events:
    topic: "los.loans.events"
    consumer_group: "reporting-service"
    events:
      - "loan.created"
      - "loan.status_changed"
      - "loan.funded"
      - "loan.locked"
      - "loan.approved"
      - "loan.denied"
      - "loan.withdrawn"
    processing:
      batch_size: 100
      batch_timeout_ms: 5000
      max_retries: 3
      dead_letter_topic: "los.reporting.dlq"

  document_events:
    topic: "los.documents.events"
    consumer_group: "reporting-service"
    events:
      - "document.uploaded"
      - "document.verified"
      - "disclosure.delivered"
    processing:
      batch_size: 50

  condition_events:
    topic: "los.conditions.events"
    consumer_group: "reporting-service"
    events:
      - "condition.created"
      - "condition.cleared"
      - "condition.waived"
```

---

## 5. Events Published

### 5.1 Report Events

| Event | Description | Payload |
|-------|-------------|---------|
| report.execution.started | Report execution began | executionId, reportId, requestedBy |
| report.execution.completed | Report completed successfully | executionId, outputId, rowCount, duration |
| report.execution.failed | Report execution failed | executionId, errorCode, errorMessage |
| report.schedule.triggered | Scheduled report triggered | scheduleId, executionId |
| report.delivered | Report delivered to recipients | executionId, deliveryMethod, recipients |

#### Event Schema

```json
{
  "event_type": "report.execution.completed",
  "event_id": "evt-123456",
  "timestamp": "2024-01-15T10:30:00Z",
  "version": "1.0",
  "source": "reporting-service",
  "correlation_id": "corr-789",
  "payload": {
    "execution_id": "exec-uuid-001",
    "report_id": "report-uuid-001",
    "report_code": "PIPELINE_DETAIL",
    "report_name": "Pipeline Detail Report",
    "status": "COMPLETED",
    "started_at": "2024-01-15T10:28:00Z",
    "completed_at": "2024-01-15T10:30:00Z",
    "duration_ms": 120000,
    "rows_processed": 15678,
    "output": {
      "output_id": "output-uuid-001",
      "format": "EXCEL",
      "file_size_bytes": 2458624
    },
    "requested_by": {
      "user_id": "user-uuid-001",
      "organization_id": "org-uuid-001"
    }
  }
}
```

---

### 5.2 SLA Events

| Event | Description | Payload |
|-------|-------------|---------|
| sla.tracking.started | SLA tracking began for entity | trackingId, slaId, entityId |
| sla.at_risk | SLA approaching breach threshold | trackingId, slaId, hoursRemaining |
| sla.breached | SLA breached | trackingId, slaId, targetValue, actualValue |
| sla.met | SLA completed within target | trackingId, slaId, actualValue |

---

### 5.3 Export Events

| Event | Description | Payload |
|-------|-------------|---------|
| export.execution.started | Data export began | executionId, exportId |
| export.execution.completed | Export completed | executionId, recordCount, outputPath |
| export.execution.failed | Export failed | executionId, errorCode |
| export.delivered | Export delivered to destination | executionId, deliveryMethod, destination |
| export.validation.failed | Export validation errors | executionId, errorCount, errorSummary |

---

## 6. External System Integrations

### 6.1 Regulatory Submission Systems

#### CFPB HMDA Platform

```yaml
cfpb_hmda:
  name: "CFPB HMDA Platform"
  type: "REGULATORY_SUBMISSION"

  environments:
    production:
      base_url: "https://ffiec.cfpb.gov"
      submission_endpoint: "/v2/hmda/filing/{period}/submissions"
    beta:
      base_url: "https://ffiec.beta.cfpb.gov"

  authentication:
    type: "BEARER_TOKEN"
    token_endpoint: "https://ffiec.cfpb.gov/auth/token"
    client_id: "${CFPB_CLIENT_ID}"
    client_secret: "vault://secrets/cfpb/client_secret"

  file_format:
    type: "PIPE_DELIMITED"
    encoding: "UTF-8"
    line_ending: "LF"

  validation:
    pre_submission_check: true
    syntax_validation_endpoint: "/v2/hmda/filing/{period}/syntax"
    quality_validation_endpoint: "/v2/hmda/filing/{period}/quality"

  rate_limits:
    requests_per_minute: 10
    max_file_size_mb: 500
```

---

### 6.2 Investor Systems

#### Fannie Mae Integration

```yaml
fannie_mae:
  name: "Fannie Mae Desktop Underwriter"
  type: "INVESTOR"

  environments:
    production:
      endpoint: "https://www.fanniemae.com/du"
    test:
      endpoint: "https://test.fanniemae.com/du"

  authentication:
    type: "CERTIFICATE"
    certificate: "vault://secrets/fannie/client_cert"
    private_key: "vault://secrets/fannie/private_key"

  data_format:
    request: "MISMO_3.4_XML"
    response: "MISMO_3.4_XML"

  exports:
    - name: "loan_delivery"
      format: "MISMO_XML"
      trigger: "loan.funded"
      destination: "DU_CASEFILES"
```

---

### 6.3 Data Aggregators

#### Mortgage Data Analytics Providers

```yaml
data_aggregators:
  - name: "CoreLogic"
    type: "ANALYTICS"

    endpoints:
      property_data: "https://api.corelogic.com/property"
      market_data: "https://api.corelogic.com/market"

    authentication:
      type: "API_KEY"
      header: "X-API-Key"
      key: "vault://secrets/corelogic/api_key"

    data_feeds:
      - name: "property_values"
        frequency: "MONTHLY"
        format: "JSON"

  - name: "Black Knight"
    type: "ANALYTICS"

    endpoints:
      loan_performance: "https://api.blackknight.com/performance"

    authentication:
      type: "OAUTH2"
      token_url: "https://auth.blackknight.com/token"
      client_id: "${BLACKKNIGHT_CLIENT_ID}"
      client_secret: "vault://secrets/blackknight/client_secret"
```

---

## Integration Error Handling

### Retry Policies

```yaml
retry_policies:
  default:
    max_attempts: 3
    initial_delay_ms: 1000
    backoff_multiplier: 2
    max_delay_ms: 60000
    retryable_errors:
      - "CONNECTION_TIMEOUT"
      - "SERVICE_UNAVAILABLE"
      - "RATE_LIMITED"

  regulatory:
    max_attempts: 5
    initial_delay_ms: 5000
    backoff_multiplier: 2
    max_delay_ms: 300000

  sftp:
    max_attempts: 3
    initial_delay_ms: 60000
    backoff_multiplier: 2
```

### Circuit Breaker Configuration

```yaml
circuit_breaker:
  default:
    failure_threshold: 5
    success_threshold: 3
    timeout_seconds: 60
    half_open_requests: 3

  external_systems:
    failure_threshold: 3
    timeout_seconds: 120
```

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-01-15 | Integration Team | Initial integration specifications |
| 1.1 | 2024-02-01 | Integration Team | Added Power BI embedded configuration |
| 1.2 | 2024-02-15 | Integration Team | Added CFPB HMDA platform integration |
