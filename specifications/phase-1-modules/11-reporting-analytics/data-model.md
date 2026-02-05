# Module 11: Reporting & Analytics - Data Model

## Overview

This document defines the complete data model for the Reporting & Analytics module, supporting pipeline dashboards, production reports, compliance reporting, SLA tracking, custom report building, and regulatory data exports.

---

## Entity Relationship Diagram

```
┌─────────────────────┐       ┌─────────────────────┐
│  report_definitions │       │ dashboard_definitions│
│─────────────────────│       │─────────────────────│
│  PK: report_id      │       │  PK: dashboard_id   │
│  report_type        │       │  dashboard_type     │
│  data_source_config │       │  layout_config      │
└─────────┬───────────┘       └──────────┬──────────┘
          │                              │
          │ 1:N                          │ 1:N
          ▼                              ▼
┌─────────────────────┐       ┌─────────────────────┐
│  report_schedules   │       │  dashboard_widgets  │
│─────────────────────│       │─────────────────────│
│  PK: schedule_id    │       │  PK: widget_id      │
│  FK: report_id      │       │  FK: dashboard_id   │
│  cron_expression    │       │  widget_type        │
└─────────┬───────────┘       └─────────────────────┘
          │
          │ 1:N
          ▼
┌─────────────────────┐       ┌─────────────────────┐
│  report_executions  │       │   user_dashboards   │
│─────────────────────│       │─────────────────────│
│  PK: execution_id   │       │  PK: user_dash_id   │
│  FK: report_id      │       │  FK: dashboard_id   │
│  FK: schedule_id    │       │  FK: user_id        │
└─────────┬───────────┘       └─────────────────────┘
          │
          │ 1:N
          ▼
┌─────────────────────┐       ┌─────────────────────┐
│   report_outputs    │       │    saved_filters    │
│─────────────────────│       │─────────────────────│
│  PK: output_id      │       │  PK: filter_id      │
│  FK: execution_id   │       │  FK: user_id        │
│  output_format      │       │  filter_criteria    │
└─────────────────────┘       └─────────────────────┘

┌─────────────────────┐       ┌─────────────────────┐
│    data_exports     │       │  export_schedules   │
│─────────────────────│       │─────────────────────│
│  PK: export_id      │       │  PK: schedule_id    │
│  export_type        │◄──────│  FK: export_id      │
│  regulatory_type    │       │  frequency          │
└─────────────────────┘       └─────────────────────┘

┌─────────────────────┐       ┌─────────────────────┐
│  analytics_metrics  │       │   kpi_definitions   │
│─────────────────────│       │─────────────────────│
│  PK: metric_id      │       │  PK: kpi_id         │
│  metric_type        │       │  calculation_type   │
│  aggregation_level  │       │  formula            │
└─────────────────────┘       └──────────┬──────────┘
                                         │
                                         │ 1:N
                                         ▼
┌─────────────────────┐       ┌─────────────────────┐
│   sla_definitions   │       │    kpi_snapshots    │
│─────────────────────│       │─────────────────────│
│  PK: sla_id         │       │  PK: snapshot_id    │
│  sla_type           │       │  FK: kpi_id         │
│  threshold_config   │       │  snapshot_value     │
└──────────┬──────────┘       └─────────────────────┘
           │
           │ 1:N
           ▼
┌─────────────────────┐
│    sla_tracking     │
│─────────────────────│
│  PK: tracking_id    │
│  FK: sla_id         │
│  FK: loan_id        │
│  compliance_status  │
└─────────────────────┘
```

---

## Table Definitions

### 1. report_definitions

Stores metadata for all report templates and definitions.

```sql
CREATE TABLE report_definitions (
    -- Primary Key
    report_id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Report Identification
    report_code                 VARCHAR(50) NOT NULL UNIQUE,
    report_name                 VARCHAR(200) NOT NULL,
    report_description          TEXT,
    report_category             VARCHAR(50) NOT NULL,
    report_type                 VARCHAR(30) NOT NULL,

    -- Data Source Configuration
    data_source_type            VARCHAR(30) NOT NULL,
    data_source_config          JSONB NOT NULL,
    base_query                  TEXT,
    query_parameters            JSONB,

    -- Column Definitions
    column_definitions          JSONB NOT NULL,
    default_sort_columns        JSONB,
    grouping_config             JSONB,

    -- Filtering & Parameters
    available_filters           JSONB,
    default_filters             JSONB,
    required_parameters         JSONB,

    -- Output Configuration
    supported_formats           VARCHAR(20)[] NOT NULL DEFAULT ARRAY['PDF', 'EXCEL', 'CSV'],
    default_format              VARCHAR(20) NOT NULL DEFAULT 'PDF',
    template_config             JSONB,

    -- Display Configuration
    page_orientation            VARCHAR(15) DEFAULT 'PORTRAIT',
    page_size                   VARCHAR(10) DEFAULT 'LETTER',
    header_config               JSONB,
    footer_config               JSONB,

    -- Aggregations & Calculations
    aggregation_config          JSONB,
    calculated_fields           JSONB,
    subtotal_config             JSONB,

    -- Access Control
    access_level                VARCHAR(20) NOT NULL DEFAULT 'STANDARD',
    required_permissions        VARCHAR(100)[] NOT NULL DEFAULT ARRAY[]::VARCHAR[],
    organization_scope          VARCHAR(30) NOT NULL DEFAULT 'ALL',

    -- Regulatory Information
    is_regulatory               BOOLEAN NOT NULL DEFAULT FALSE,
    regulatory_type             VARCHAR(50),
    regulatory_version          VARCHAR(20),
    retention_period_days       INTEGER DEFAULT 2555,

    -- Status & Lifecycle
    status                      VARCHAR(20) NOT NULL DEFAULT 'DRAFT',
    effective_date              DATE,
    expiration_date             DATE,

    -- Versioning
    version_number              INTEGER NOT NULL DEFAULT 1,
    previous_version_id         UUID REFERENCES report_definitions(report_id),

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_report_category CHECK (report_category IN (
        'PIPELINE', 'PRODUCTION', 'COMPLIANCE', 'FINANCIAL',
        'OPERATIONAL', 'REGULATORY', 'AUDIT', 'CUSTOM'
    )),
    CONSTRAINT chk_report_type CHECK (report_type IN (
        'TABULAR', 'SUMMARY', 'DETAIL', 'CROSSTAB', 'TREND',
        'COMPARISON', 'REGULATORY_SUBMISSION', 'DASHBOARD'
    )),
    CONSTRAINT chk_data_source_type CHECK (data_source_type IN (
        'DATABASE', 'DATA_WAREHOUSE', 'API', 'COMPOSITE', 'MATERIALIZED_VIEW'
    )),
    CONSTRAINT chk_report_status CHECK (status IN (
        'DRAFT', 'ACTIVE', 'DEPRECATED', 'ARCHIVED'
    )),
    CONSTRAINT chk_access_level CHECK (access_level IN (
        'PUBLIC', 'STANDARD', 'RESTRICTED', 'CONFIDENTIAL', 'EXECUTIVE'
    ))
);

-- Indexes
CREATE INDEX idx_report_def_code ON report_definitions(report_code);
CREATE INDEX idx_report_def_category ON report_definitions(report_category);
CREATE INDEX idx_report_def_type ON report_definitions(report_type);
CREATE INDEX idx_report_def_status ON report_definitions(status);
CREATE INDEX idx_report_def_regulatory ON report_definitions(is_regulatory) WHERE is_regulatory = TRUE;
CREATE INDEX idx_report_def_permissions ON report_definitions USING GIN(required_permissions);
```

#### Column Definitions JSONB Structure

```json
{
  "columns": [
    {
      "column_id": "loan_number",
      "display_name": "Loan Number",
      "data_field": "loan_number",
      "data_type": "STRING",
      "width": 120,
      "alignment": "LEFT",
      "sortable": true,
      "filterable": true,
      "visible": true,
      "format": null,
      "aggregation": null
    },
    {
      "column_id": "loan_amount",
      "display_name": "Loan Amount",
      "data_field": "loan_amount",
      "data_type": "CURRENCY",
      "width": 100,
      "alignment": "RIGHT",
      "sortable": true,
      "filterable": true,
      "visible": true,
      "format": {
        "type": "CURRENCY",
        "currency": "USD",
        "decimal_places": 2
      },
      "aggregation": "SUM"
    }
  ]
}
```

---

### 2. report_schedules

Manages automated report scheduling and distribution.

```sql
CREATE TABLE report_schedules (
    -- Primary Key
    schedule_id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Report Reference
    report_id                   UUID NOT NULL REFERENCES report_definitions(report_id),

    -- Schedule Identification
    schedule_name               VARCHAR(200) NOT NULL,
    schedule_description        TEXT,

    -- Timing Configuration
    schedule_type               VARCHAR(20) NOT NULL,
    cron_expression             VARCHAR(100),
    timezone                    VARCHAR(50) NOT NULL DEFAULT 'America/New_York',

    -- Frequency Details
    frequency                   VARCHAR(20) NOT NULL,
    day_of_week                 INTEGER[],
    day_of_month                INTEGER[],
    run_time                    TIME NOT NULL DEFAULT '06:00:00',

    -- Date Range Configuration
    date_range_type             VARCHAR(30) NOT NULL DEFAULT 'RELATIVE',
    relative_range              VARCHAR(30),
    fixed_start_date            DATE,
    fixed_end_date              DATE,

    -- Parameters & Filters
    report_parameters           JSONB,
    filter_criteria             JSONB,

    -- Output Configuration
    output_format               VARCHAR(20) NOT NULL DEFAULT 'PDF',
    output_options              JSONB,

    -- Distribution Configuration
    distribution_type           VARCHAR(20) NOT NULL,
    distribution_config         JSONB NOT NULL,

    -- Notification Settings
    notify_on_success           BOOLEAN NOT NULL DEFAULT FALSE,
    notify_on_failure           BOOLEAN NOT NULL DEFAULT TRUE,
    notification_recipients     JSONB,

    -- Retry Configuration
    retry_on_failure            BOOLEAN NOT NULL DEFAULT TRUE,
    max_retries                 INTEGER DEFAULT 3,
    retry_delay_minutes         INTEGER DEFAULT 30,

    -- Execution Window
    execution_timeout_minutes   INTEGER DEFAULT 60,
    blackout_windows            JSONB,

    -- Status & Lifecycle
    status                      VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    last_execution_at           TIMESTAMP WITH TIME ZONE,
    next_execution_at           TIMESTAMP WITH TIME ZONE,
    execution_count             INTEGER NOT NULL DEFAULT 0,
    failure_count               INTEGER NOT NULL DEFAULT 0,

    -- Validity Period
    effective_date              DATE NOT NULL DEFAULT CURRENT_DATE,
    expiration_date             DATE,

    -- Organization Context
    organization_id             UUID,
    branch_ids                  UUID[],

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_schedule_type CHECK (schedule_type IN (
        'CRON', 'DAILY', 'WEEKLY', 'MONTHLY', 'QUARTERLY',
        'ANNUALLY', 'AD_HOC', 'EVENT_DRIVEN'
    )),
    CONSTRAINT chk_frequency CHECK (frequency IN (
        'ONCE', 'DAILY', 'WEEKLY', 'BI_WEEKLY', 'MONTHLY',
        'QUARTERLY', 'SEMI_ANNUAL', 'ANNUAL', 'CUSTOM'
    )),
    CONSTRAINT chk_date_range_type CHECK (date_range_type IN (
        'RELATIVE', 'FIXED', 'ROLLING', 'CALENDAR_PERIOD'
    )),
    CONSTRAINT chk_distribution_type CHECK (distribution_type IN (
        'EMAIL', 'SFTP', 'S3', 'SHAREPOINT', 'API', 'INTERNAL_STORAGE'
    )),
    CONSTRAINT chk_schedule_status CHECK (status IN (
        'ACTIVE', 'PAUSED', 'EXPIRED', 'DISABLED'
    ))
);

-- Indexes
CREATE INDEX idx_schedule_report ON report_schedules(report_id);
CREATE INDEX idx_schedule_status ON report_schedules(status);
CREATE INDEX idx_schedule_next_exec ON report_schedules(next_execution_at) WHERE status = 'ACTIVE';
CREATE INDEX idx_schedule_org ON report_schedules(organization_id);
CREATE INDEX idx_schedule_frequency ON report_schedules(frequency);
```

#### Distribution Config JSONB Structure

```json
{
  "email": {
    "recipients": [
      {
        "type": "TO",
        "email": "manager@company.com",
        "name": "Branch Manager"
      },
      {
        "type": "CC",
        "email": "compliance@company.com",
        "name": "Compliance Team"
      }
    ],
    "subject_template": "{{report_name}} - {{date_range}}",
    "body_template": "Please find attached the {{report_name}} for {{date_range}}.",
    "include_inline_summary": true
  },
  "sftp": {
    "server": "sftp.regulator.gov",
    "port": 22,
    "username": "org_submitter",
    "credential_reference": "vault://sftp/regulator_creds",
    "remote_path": "/submissions/{{year}}/{{month}}/",
    "filename_template": "{{report_code}}_{{timestamp}}.{{extension}}"
  }
}
```

---

### 3. report_executions

Tracks all report generation runs and their status.

```sql
CREATE TABLE report_executions (
    -- Primary Key
    execution_id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Report Reference
    report_id                   UUID NOT NULL REFERENCES report_definitions(report_id),
    schedule_id                 UUID REFERENCES report_schedules(schedule_id),

    -- Execution Context
    execution_type              VARCHAR(20) NOT NULL,
    execution_mode              VARCHAR(20) NOT NULL DEFAULT 'SYNC',

    -- Parameters Used
    report_parameters           JSONB,
    filter_criteria             JSONB,
    date_range_start            DATE,
    date_range_end              DATE,

    -- Execution Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    status_message              TEXT,
    progress_percentage         INTEGER DEFAULT 0,

    -- Timing Information
    queued_at                   TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    started_at                  TIMESTAMP WITH TIME ZONE,
    completed_at                TIMESTAMP WITH TIME ZONE,
    execution_duration_ms       BIGINT,

    -- Resource Tracking
    rows_processed              BIGINT,
    memory_used_mb              INTEGER,
    cpu_time_ms                 BIGINT,

    -- Output Information
    output_format               VARCHAR(20) NOT NULL,
    output_size_bytes           BIGINT,
    page_count                  INTEGER,

    -- Error Information
    error_code                  VARCHAR(50),
    error_message               TEXT,
    error_details               JSONB,
    stack_trace                 TEXT,

    -- Retry Information
    retry_count                 INTEGER NOT NULL DEFAULT 0,
    parent_execution_id         UUID REFERENCES report_executions(execution_id),

    -- Distribution Status
    distribution_status         VARCHAR(20),
    distribution_attempts       INTEGER DEFAULT 0,
    distributed_at              TIMESTAMP WITH TIME ZONE,

    -- User Context
    requested_by                UUID NOT NULL,
    organization_id             UUID,
    ip_address                  INET,
    user_agent                  TEXT,

    -- Processing Node
    worker_id                   VARCHAR(100),
    worker_host                 VARCHAR(255),

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_execution_type CHECK (execution_type IN (
        'SCHEDULED', 'AD_HOC', 'API', 'SYSTEM', 'RETRY'
    )),
    CONSTRAINT chk_execution_mode CHECK (execution_mode IN (
        'SYNC', 'ASYNC', 'BACKGROUND', 'STREAMING'
    )),
    CONSTRAINT chk_execution_status CHECK (status IN (
        'PENDING', 'QUEUED', 'RUNNING', 'COMPLETED', 'FAILED',
        'CANCELLED', 'TIMEOUT', 'PARTIAL'
    )),
    CONSTRAINT chk_distribution_status CHECK (distribution_status IS NULL OR distribution_status IN (
        'PENDING', 'IN_PROGRESS', 'DELIVERED', 'FAILED', 'PARTIAL'
    ))
);

-- Indexes
CREATE INDEX idx_execution_report ON report_executions(report_id);
CREATE INDEX idx_execution_schedule ON report_executions(schedule_id);
CREATE INDEX idx_execution_status ON report_executions(status);
CREATE INDEX idx_execution_requested_by ON report_executions(requested_by);
CREATE INDEX idx_execution_queued ON report_executions(queued_at);
CREATE INDEX idx_execution_org ON report_executions(organization_id);
CREATE INDEX idx_execution_date_range ON report_executions(date_range_start, date_range_end);

-- Partitioning by month for high-volume tables
CREATE TABLE report_executions_partitioned (
    LIKE report_executions INCLUDING ALL
) PARTITION BY RANGE (queued_at);

-- Create monthly partitions
CREATE TABLE report_executions_y2024m01 PARTITION OF report_executions_partitioned
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');
```

---

### 4. report_outputs

Stores generated report files and metadata.

```sql
CREATE TABLE report_outputs (
    -- Primary Key
    output_id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Execution Reference
    execution_id                UUID NOT NULL REFERENCES report_executions(execution_id),

    -- Output Identification
    output_type                 VARCHAR(20) NOT NULL,
    output_format               VARCHAR(20) NOT NULL,

    -- File Information
    file_name                   VARCHAR(500) NOT NULL,
    file_extension              VARCHAR(20) NOT NULL,
    file_size_bytes             BIGINT NOT NULL,
    mime_type                   VARCHAR(100) NOT NULL,

    -- Storage Location
    storage_type                VARCHAR(20) NOT NULL,
    storage_location            TEXT NOT NULL,
    storage_bucket              VARCHAR(255),
    storage_path                TEXT,

    -- Content Information
    row_count                   BIGINT,
    page_count                  INTEGER,
    sheet_count                 INTEGER,

    -- Security
    encryption_type             VARCHAR(20),
    encryption_key_id           VARCHAR(100),
    checksum_md5                VARCHAR(32),
    checksum_sha256             VARCHAR(64),

    -- Access Control
    access_level                VARCHAR(20) NOT NULL DEFAULT 'STANDARD',
    allowed_users               UUID[],
    allowed_roles               VARCHAR(100)[],

    -- Expiration
    retention_days              INTEGER NOT NULL DEFAULT 90,
    expires_at                  TIMESTAMP WITH TIME ZONE,
    auto_delete                 BOOLEAN NOT NULL DEFAULT TRUE,

    -- Access Tracking
    download_count              INTEGER NOT NULL DEFAULT 0,
    last_accessed_at            TIMESTAMP WITH TIME ZONE,
    last_accessed_by            UUID,

    -- Regulatory Retention
    is_regulatory               BOOLEAN NOT NULL DEFAULT FALSE,
    regulatory_hold             BOOLEAN NOT NULL DEFAULT FALSE,
    legal_hold                  BOOLEAN NOT NULL DEFAULT FALSE,

    -- Metadata
    output_metadata             JSONB,

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'AVAILABLE',

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID NOT NULL,
    deleted_at                  TIMESTAMP WITH TIME ZONE,
    deleted_by                  UUID,

    -- Constraints
    CONSTRAINT chk_output_type CHECK (output_type IN (
        'PRIMARY', 'SUMMARY', 'ATTACHMENT', 'ARCHIVE'
    )),
    CONSTRAINT chk_output_format CHECK (output_format IN (
        'PDF', 'EXCEL', 'CSV', 'JSON', 'XML', 'HTML', 'TXT', 'ZIP'
    )),
    CONSTRAINT chk_storage_type CHECK (storage_type IN (
        'S3', 'AZURE_BLOB', 'GCS', 'LOCAL', 'DATABASE'
    )),
    CONSTRAINT chk_output_status CHECK (status IN (
        'GENERATING', 'AVAILABLE', 'ARCHIVED', 'EXPIRED', 'DELETED'
    ))
);

-- Indexes
CREATE INDEX idx_output_execution ON report_outputs(execution_id);
CREATE INDEX idx_output_status ON report_outputs(status);
CREATE INDEX idx_output_expires ON report_outputs(expires_at) WHERE status = 'AVAILABLE';
CREATE INDEX idx_output_regulatory ON report_outputs(is_regulatory) WHERE is_regulatory = TRUE;
CREATE INDEX idx_output_format ON report_outputs(output_format);
CREATE INDEX idx_output_created ON report_outputs(created_at);
```

---

### 5. dashboard_definitions

Defines reusable dashboard templates.

```sql
CREATE TABLE dashboard_definitions (
    -- Primary Key
    dashboard_id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Dashboard Identification
    dashboard_code              VARCHAR(50) NOT NULL UNIQUE,
    dashboard_name              VARCHAR(200) NOT NULL,
    dashboard_description       TEXT,
    dashboard_category          VARCHAR(50) NOT NULL,
    dashboard_type              VARCHAR(30) NOT NULL,

    -- Layout Configuration
    layout_type                 VARCHAR(20) NOT NULL DEFAULT 'GRID',
    layout_config               JSONB NOT NULL,
    responsive_config           JSONB,

    -- Default Settings
    default_time_range          VARCHAR(30) DEFAULT 'LAST_30_DAYS',
    default_refresh_interval    INTEGER DEFAULT 300,
    auto_refresh                BOOLEAN NOT NULL DEFAULT TRUE,

    -- Filtering
    global_filters              JSONB,
    filter_dependencies         JSONB,

    -- Interactivity
    drill_down_config           JSONB,
    cross_filtering_enabled     BOOLEAN NOT NULL DEFAULT TRUE,

    -- Access Control
    access_level                VARCHAR(20) NOT NULL DEFAULT 'STANDARD',
    required_permissions        VARCHAR(100)[] NOT NULL DEFAULT ARRAY[]::VARCHAR[],
    visibility_scope            VARCHAR(30) NOT NULL DEFAULT 'ORGANIZATION',

    -- Display Options
    theme                       VARCHAR(30) DEFAULT 'LIGHT',
    color_palette               VARCHAR(50) DEFAULT 'DEFAULT',
    custom_css                  TEXT,

    -- Template Information
    is_template                 BOOLEAN NOT NULL DEFAULT FALSE,
    template_category           VARCHAR(50),

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'DRAFT',
    published_at                TIMESTAMP WITH TIME ZONE,

    -- Versioning
    version_number              INTEGER NOT NULL DEFAULT 1,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_dashboard_category CHECK (dashboard_category IN (
        'EXECUTIVE', 'OPERATIONAL', 'PRODUCTION', 'COMPLIANCE',
        'SALES', 'PROCESSING', 'UNDERWRITING', 'CLOSING', 'CUSTOM'
    )),
    CONSTRAINT chk_dashboard_type CHECK (dashboard_type IN (
        'OVERVIEW', 'DETAIL', 'MONITORING', 'ANALYTICS', 'KPI'
    )),
    CONSTRAINT chk_layout_type CHECK (layout_type IN (
        'GRID', 'FREEFORM', 'TABS', 'ACCORDION', 'SPLIT'
    )),
    CONSTRAINT chk_dashboard_status CHECK (status IN (
        'DRAFT', 'PUBLISHED', 'DEPRECATED', 'ARCHIVED'
    ))
);

-- Indexes
CREATE INDEX idx_dashboard_code ON dashboard_definitions(dashboard_code);
CREATE INDEX idx_dashboard_category ON dashboard_definitions(dashboard_category);
CREATE INDEX idx_dashboard_status ON dashboard_definitions(status);
CREATE INDEX idx_dashboard_template ON dashboard_definitions(is_template) WHERE is_template = TRUE;
```

#### Layout Config JSONB Structure

```json
{
  "columns": 12,
  "row_height": 100,
  "margin": [10, 10],
  "container_padding": [20, 20],
  "breakpoints": {
    "lg": 1200,
    "md": 996,
    "sm": 768,
    "xs": 480
  },
  "cols": {
    "lg": 12,
    "md": 10,
    "sm": 6,
    "xs": 4
  }
}
```

---

### 6. dashboard_widgets

Defines individual widgets within dashboards.

```sql
CREATE TABLE dashboard_widgets (
    -- Primary Key
    widget_id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Dashboard Reference
    dashboard_id                UUID NOT NULL REFERENCES dashboard_definitions(dashboard_id) ON DELETE CASCADE,

    -- Widget Identification
    widget_code                 VARCHAR(50) NOT NULL,
    widget_name                 VARCHAR(200) NOT NULL,
    widget_description          TEXT,
    widget_type                 VARCHAR(30) NOT NULL,

    -- Position & Size
    position_x                  INTEGER NOT NULL DEFAULT 0,
    position_y                  INTEGER NOT NULL DEFAULT 0,
    width                       INTEGER NOT NULL DEFAULT 4,
    height                      INTEGER NOT NULL DEFAULT 3,
    min_width                   INTEGER DEFAULT 2,
    min_height                  INTEGER DEFAULT 2,
    max_width                   INTEGER,
    max_height                  INTEGER,

    -- Data Configuration
    data_source_type            VARCHAR(30) NOT NULL,
    data_source_config          JSONB NOT NULL,
    query_config                JSONB,
    refresh_interval            INTEGER,

    -- Visualization Configuration
    visualization_type          VARCHAR(30) NOT NULL,
    visualization_config        JSONB NOT NULL,

    -- Interactivity
    drill_down_enabled          BOOLEAN NOT NULL DEFAULT FALSE,
    drill_down_config           JSONB,
    click_action                JSONB,
    tooltip_config              JSONB,

    -- Filtering
    accepts_global_filters      BOOLEAN NOT NULL DEFAULT TRUE,
    local_filters               JSONB,
    filter_mappings             JSONB,

    -- Conditional Formatting
    conditional_formatting      JSONB,
    thresholds                  JSONB,

    -- Display Options
    show_title                  BOOLEAN NOT NULL DEFAULT TRUE,
    show_legend                 BOOLEAN NOT NULL DEFAULT TRUE,
    show_toolbar                BOOLEAN NOT NULL DEFAULT FALSE,
    custom_styles               JSONB,

    -- Loading State
    loading_message             VARCHAR(200),
    error_message               VARCHAR(500),
    empty_state_config          JSONB,

    -- Ordering
    display_order               INTEGER NOT NULL DEFAULT 0,
    tab_group                   VARCHAR(50),

    -- Status
    is_visible                  BOOLEAN NOT NULL DEFAULT TRUE,
    status                      VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_widget_type CHECK (widget_type IN (
        'CHART', 'KPI', 'TABLE', 'MAP', 'GAUGE', 'TEXT',
        'IMAGE', 'FILTER', 'IFRAME', 'CUSTOM'
    )),
    CONSTRAINT chk_data_source_type CHECK (data_source_type IN (
        'METRIC', 'QUERY', 'API', 'STATIC', 'REPORT', 'REAL_TIME'
    )),
    CONSTRAINT chk_visualization_type CHECK (visualization_type IN (
        'LINE', 'BAR', 'COLUMN', 'PIE', 'DONUT', 'AREA', 'SCATTER',
        'BUBBLE', 'FUNNEL', 'TREEMAP', 'HEATMAP', 'GAUGE', 'BULLET',
        'SPARKLINE', 'NUMBER', 'TABLE', 'PIVOT', 'MAP', 'TEXT', 'CUSTOM'
    )),
    CONSTRAINT chk_widget_status CHECK (status IN (
        'ACTIVE', 'DISABLED', 'ERROR'
    )),
    CONSTRAINT uq_dashboard_widget_code UNIQUE (dashboard_id, widget_code)
);

-- Indexes
CREATE INDEX idx_widget_dashboard ON dashboard_widgets(dashboard_id);
CREATE INDEX idx_widget_type ON dashboard_widgets(widget_type);
CREATE INDEX idx_widget_viz_type ON dashboard_widgets(visualization_type);
CREATE INDEX idx_widget_display_order ON dashboard_widgets(dashboard_id, display_order);
```

#### Visualization Config JSONB Structure (Chart Example)

```json
{
  "chart_type": "LINE",
  "series": [
    {
      "name": "Applications",
      "field": "application_count",
      "color": "#1f77b4",
      "type": "line"
    },
    {
      "name": "Funded",
      "field": "funded_count",
      "color": "#2ca02c",
      "type": "line"
    }
  ],
  "x_axis": {
    "field": "date",
    "type": "datetime",
    "format": "MMM DD",
    "title": "Date"
  },
  "y_axis": {
    "title": "Count",
    "min": 0,
    "format": "#,##0"
  },
  "legend": {
    "position": "bottom",
    "alignment": "center"
  },
  "animation": {
    "enabled": true,
    "duration": 500
  }
}
```

---

### 7. user_dashboards

Stores user-specific dashboard customizations and preferences.

```sql
CREATE TABLE user_dashboards (
    -- Primary Key
    user_dashboard_id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- References
    user_id                     UUID NOT NULL,
    dashboard_id                UUID REFERENCES dashboard_definitions(dashboard_id) ON DELETE CASCADE,

    -- Dashboard Type
    dashboard_type              VARCHAR(20) NOT NULL,

    -- Custom Dashboard Definition (for user-created dashboards)
    custom_name                 VARCHAR(200),
    custom_description          TEXT,
    custom_layout_config        JSONB,
    custom_widgets              JSONB,

    -- Personalization
    widget_overrides            JSONB,
    hidden_widgets              UUID[],
    widget_positions            JSONB,

    -- Filter Preferences
    saved_filter_state          JSONB,
    default_time_range          VARCHAR(30),
    default_filters             JSONB,

    -- Display Preferences
    theme_override              VARCHAR(30),
    color_palette_override      VARCHAR(50),
    refresh_interval_override   INTEGER,

    -- Favorites & Pinning
    is_favorite                 BOOLEAN NOT NULL DEFAULT FALSE,
    is_pinned                   BOOLEAN NOT NULL DEFAULT FALSE,
    pin_order                   INTEGER,
    is_default                  BOOLEAN NOT NULL DEFAULT FALSE,

    -- Sharing
    is_shared                   BOOLEAN NOT NULL DEFAULT FALSE,
    shared_with_users           UUID[],
    shared_with_roles           VARCHAR(100)[],
    share_link_token            VARCHAR(100) UNIQUE,

    -- Access Tracking
    last_accessed_at            TIMESTAMP WITH TIME ZONE,
    access_count                INTEGER NOT NULL DEFAULT 0,

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_user_dashboard_type CHECK (dashboard_type IN (
        'STANDARD', 'CUSTOMIZED', 'USER_CREATED', 'SHARED_COPY'
    )),
    CONSTRAINT chk_user_dashboard_status CHECK (status IN (
        'ACTIVE', 'ARCHIVED', 'DELETED'
    )),
    CONSTRAINT uq_user_dashboard UNIQUE (user_id, dashboard_id)
        WHERE dashboard_type = 'CUSTOMIZED'
);

-- Indexes
CREATE INDEX idx_user_dashboard_user ON user_dashboards(user_id);
CREATE INDEX idx_user_dashboard_dashboard ON user_dashboards(dashboard_id);
CREATE INDEX idx_user_dashboard_default ON user_dashboards(user_id, is_default) WHERE is_default = TRUE;
CREATE INDEX idx_user_dashboard_favorite ON user_dashboards(user_id, is_favorite) WHERE is_favorite = TRUE;
CREATE INDEX idx_user_dashboard_share_token ON user_dashboards(share_link_token) WHERE share_link_token IS NOT NULL;
```

---

### 8. saved_filters

Stores reusable filter configurations for reports and dashboards.

```sql
CREATE TABLE saved_filters (
    -- Primary Key
    filter_id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Owner
    user_id                     UUID NOT NULL,

    -- Filter Identification
    filter_name                 VARCHAR(200) NOT NULL,
    filter_description          TEXT,

    -- Scope
    filter_scope                VARCHAR(30) NOT NULL,
    scope_entity_type           VARCHAR(30),
    scope_entity_id             UUID,

    -- Filter Definition
    filter_criteria             JSONB NOT NULL,
    filter_logic                VARCHAR(10) NOT NULL DEFAULT 'AND',

    -- Date Range
    date_range_type             VARCHAR(30),
    relative_date_range         VARCHAR(30),
    fixed_start_date            DATE,
    fixed_end_date              DATE,

    -- Sharing
    is_shared                   BOOLEAN NOT NULL DEFAULT FALSE,
    visibility                  VARCHAR(20) NOT NULL DEFAULT 'PRIVATE',
    shared_with_users           UUID[],
    shared_with_roles           VARCHAR(100)[],
    shared_with_organizations   UUID[],

    -- Usage
    is_default                  BOOLEAN NOT NULL DEFAULT FALSE,
    is_quick_filter             BOOLEAN NOT NULL DEFAULT FALSE,
    usage_count                 INTEGER NOT NULL DEFAULT 0,
    last_used_at                TIMESTAMP WITH TIME ZONE,

    -- Display
    display_order               INTEGER DEFAULT 0,
    icon                        VARCHAR(50),
    color                       VARCHAR(20),

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_filter_scope CHECK (filter_scope IN (
        'GLOBAL', 'REPORT', 'DASHBOARD', 'MODULE', 'ENTITY_TYPE'
    )),
    CONSTRAINT chk_filter_visibility CHECK (visibility IN (
        'PRIVATE', 'TEAM', 'ORGANIZATION', 'PUBLIC'
    )),
    CONSTRAINT chk_filter_logic CHECK (filter_logic IN ('AND', 'OR')),
    CONSTRAINT chk_filter_status CHECK (status IN (
        'ACTIVE', 'ARCHIVED', 'DELETED'
    ))
);

-- Indexes
CREATE INDEX idx_saved_filter_user ON saved_filters(user_id);
CREATE INDEX idx_saved_filter_scope ON saved_filters(filter_scope, scope_entity_type, scope_entity_id);
CREATE INDEX idx_saved_filter_visibility ON saved_filters(visibility);
CREATE INDEX idx_saved_filter_default ON saved_filters(user_id, is_default) WHERE is_default = TRUE;
```

#### Filter Criteria JSONB Structure

```json
{
  "conditions": [
    {
      "field": "loan_status",
      "operator": "IN",
      "value": ["PROCESSING", "UNDERWRITING"],
      "display_name": "Status"
    },
    {
      "field": "loan_amount",
      "operator": "BETWEEN",
      "value": [100000, 500000],
      "display_name": "Loan Amount"
    },
    {
      "field": "loan_officer_id",
      "operator": "EQUALS",
      "value": "{{current_user_id}}",
      "display_name": "My Loans"
    }
  ],
  "groups": [
    {
      "logic": "OR",
      "conditions": [
        {
          "field": "property_state",
          "operator": "IN",
          "value": ["CA", "TX", "FL"]
        }
      ]
    }
  ]
}
```

---

### 9. data_exports

Manages data export configurations and executions.

```sql
CREATE TABLE data_exports (
    -- Primary Key
    export_id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Export Identification
    export_code                 VARCHAR(50) NOT NULL UNIQUE,
    export_name                 VARCHAR(200) NOT NULL,
    export_description          TEXT,

    -- Export Type
    export_type                 VARCHAR(30) NOT NULL,
    export_category             VARCHAR(30) NOT NULL,

    -- Regulatory Information
    is_regulatory               BOOLEAN NOT NULL DEFAULT FALSE,
    regulatory_type             VARCHAR(50),
    regulatory_agency           VARCHAR(100),
    regulatory_version          VARCHAR(20),
    submission_deadline_config  JSONB,

    -- Data Source
    data_source_type            VARCHAR(30) NOT NULL,
    source_tables               VARCHAR(100)[] NOT NULL,
    source_query                TEXT,
    query_parameters            JSONB,

    -- Field Mapping
    field_mappings              JSONB NOT NULL,
    calculated_fields           JSONB,

    -- Filtering
    base_filters                JSONB,
    configurable_filters        JSONB,
    required_date_range         BOOLEAN NOT NULL DEFAULT TRUE,

    -- Output Configuration
    output_format               VARCHAR(20) NOT NULL,
    output_config               JSONB NOT NULL,
    file_naming_template        VARCHAR(500) NOT NULL,

    -- Validation
    validation_rules            JSONB,
    pre_export_checks           JSONB,

    -- Transformation
    transformation_rules        JSONB,
    data_masking_rules          JSONB,

    -- Delivery
    default_delivery_method     VARCHAR(20),
    delivery_config             JSONB,

    -- Access Control
    required_permissions        VARCHAR(100)[] NOT NULL DEFAULT ARRAY[]::VARCHAR[],
    organization_scope          VARCHAR(30) NOT NULL DEFAULT 'ALL',

    -- Retention
    retention_period_days       INTEGER NOT NULL DEFAULT 2555,

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'DRAFT',
    effective_date              DATE,
    expiration_date             DATE,

    -- Version
    version_number              INTEGER NOT NULL DEFAULT 1,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_export_type CHECK (export_type IN (
        'STANDARD', 'REGULATORY', 'COMPLIANCE', 'AUDIT',
        'DATA_WAREHOUSE', 'INTEGRATION', 'BACKUP'
    )),
    CONSTRAINT chk_export_category CHECK (export_category IN (
        'HMDA', 'CRA', 'TRID', 'MISMO', 'CUSTOM',
        'INVESTOR', 'AUDIT', 'COMPLIANCE', 'OPERATIONAL'
    )),
    CONSTRAINT chk_export_data_source CHECK (data_source_type IN (
        'DATABASE', 'DATA_WAREHOUSE', 'API', 'COMPOSITE'
    )),
    CONSTRAINT chk_export_output_format CHECK (output_format IN (
        'CSV', 'PIPE_DELIMITED', 'FIXED_WIDTH', 'XML',
        'JSON', 'EXCEL', 'MISMO_XML', 'CUSTOM'
    )),
    CONSTRAINT chk_export_status CHECK (status IN (
        'DRAFT', 'ACTIVE', 'DEPRECATED', 'ARCHIVED'
    ))
);

-- Indexes
CREATE INDEX idx_export_code ON data_exports(export_code);
CREATE INDEX idx_export_type ON data_exports(export_type);
CREATE INDEX idx_export_regulatory ON data_exports(is_regulatory, regulatory_type) WHERE is_regulatory = TRUE;
CREATE INDEX idx_export_status ON data_exports(status);
```

#### Field Mappings JSONB Structure (HMDA Example)

```json
{
  "fields": [
    {
      "output_position": 1,
      "output_field": "activity_year",
      "source_field": "EXTRACT(YEAR FROM application_date)",
      "data_type": "INTEGER",
      "length": 4,
      "required": true,
      "validation": "RANGE(2018, 2030)"
    },
    {
      "output_position": 2,
      "output_field": "lei",
      "source_field": "organization.lei_number",
      "data_type": "STRING",
      "length": 20,
      "required": true,
      "validation": "LEI_FORMAT"
    },
    {
      "output_position": 3,
      "output_field": "loan_type",
      "source_field": "loan.loan_type_code",
      "data_type": "INTEGER",
      "length": 1,
      "required": true,
      "mapping": {
        "CONVENTIONAL": 1,
        "FHA": 2,
        "VA": 3,
        "USDA": 4
      }
    }
  ]
}
```

---

### 10. export_schedules

Manages scheduled data export jobs.

```sql
CREATE TABLE export_schedules (
    -- Primary Key
    schedule_id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Export Reference
    export_id                   UUID NOT NULL REFERENCES data_exports(export_id),

    -- Schedule Identification
    schedule_name               VARCHAR(200) NOT NULL,
    schedule_description        TEXT,

    -- Timing
    frequency                   VARCHAR(20) NOT NULL,
    cron_expression             VARCHAR(100),
    timezone                    VARCHAR(50) NOT NULL DEFAULT 'America/New_York',
    run_time                    TIME NOT NULL DEFAULT '02:00:00',

    -- Date Range Configuration
    date_range_type             VARCHAR(30) NOT NULL,
    relative_range              VARCHAR(30),
    lookback_days               INTEGER,

    -- Parameters
    export_parameters           JSONB,
    filter_criteria             JSONB,

    -- Delivery Configuration
    delivery_method             VARCHAR(20) NOT NULL,
    delivery_config             JSONB NOT NULL,

    -- Notification
    notify_on_success           BOOLEAN NOT NULL DEFAULT FALSE,
    notify_on_failure           BOOLEAN NOT NULL DEFAULT TRUE,
    notification_emails         TEXT[],

    -- Retry Configuration
    retry_on_failure            BOOLEAN NOT NULL DEFAULT TRUE,
    max_retries                 INTEGER DEFAULT 3,

    -- Execution Tracking
    last_execution_at           TIMESTAMP WITH TIME ZONE,
    last_execution_status       VARCHAR(20),
    next_execution_at           TIMESTAMP WITH TIME ZONE,
    execution_count             INTEGER NOT NULL DEFAULT 0,

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    effective_date              DATE NOT NULL DEFAULT CURRENT_DATE,
    expiration_date             DATE,

    -- Organization Context
    organization_id             UUID,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_export_schedule_frequency CHECK (frequency IN (
        'DAILY', 'WEEKLY', 'BI_WEEKLY', 'MONTHLY',
        'QUARTERLY', 'SEMI_ANNUAL', 'ANNUAL', 'CUSTOM'
    )),
    CONSTRAINT chk_export_schedule_delivery CHECK (delivery_method IN (
        'SFTP', 'S3', 'AZURE_BLOB', 'EMAIL', 'API', 'INTERNAL'
    )),
    CONSTRAINT chk_export_schedule_status CHECK (status IN (
        'ACTIVE', 'PAUSED', 'EXPIRED', 'DISABLED'
    ))
);

-- Indexes
CREATE INDEX idx_export_schedule_export ON export_schedules(export_id);
CREATE INDEX idx_export_schedule_status ON export_schedules(status);
CREATE INDEX idx_export_schedule_next ON export_schedules(next_execution_at) WHERE status = 'ACTIVE';
CREATE INDEX idx_export_schedule_org ON export_schedules(organization_id);
```

---

### 11. analytics_metrics

Stores pre-calculated metric values for dashboards.

```sql
CREATE TABLE analytics_metrics (
    -- Primary Key
    metric_id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Metric Identification
    metric_code                 VARCHAR(100) NOT NULL,
    metric_name                 VARCHAR(200) NOT NULL,
    metric_category             VARCHAR(50) NOT NULL,
    metric_type                 VARCHAR(30) NOT NULL,

    -- Dimension Values
    dimension_date              DATE NOT NULL,
    dimension_hour              INTEGER,
    dimension_organization_id   UUID,
    dimension_branch_id         UUID,
    dimension_user_id           UUID,
    dimension_loan_type         VARCHAR(50),
    dimension_loan_purpose      VARCHAR(50),
    dimension_property_type     VARCHAR(50),
    dimension_property_state    VARCHAR(2),
    dimension_channel           VARCHAR(50),
    dimension_product_id        UUID,
    dimension_custom            JSONB,

    -- Metric Values
    metric_value                DECIMAL(20,4) NOT NULL,
    metric_value_formatted      VARCHAR(100),

    -- Comparison Values
    previous_period_value       DECIMAL(20,4),
    year_over_year_value        DECIMAL(20,4),
    target_value                DECIMAL(20,4),

    -- Calculated Comparisons
    period_change               DECIMAL(10,4),
    period_change_pct           DECIMAL(10,4),
    yoy_change                  DECIMAL(10,4),
    yoy_change_pct              DECIMAL(10,4),
    target_variance             DECIMAL(10,4),
    target_variance_pct         DECIMAL(10,4),

    -- Aggregation Details
    aggregation_level           VARCHAR(20) NOT NULL,
    record_count                BIGINT,

    -- Data Quality
    data_quality_score          DECIMAL(5,2),
    has_complete_data           BOOLEAN NOT NULL DEFAULT TRUE,

    -- Processing
    calculated_at               TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    source_data_timestamp       TIMESTAMP WITH TIME ZONE,

    -- Constraints
    CONSTRAINT chk_metric_category CHECK (metric_category IN (
        'VOLUME', 'PIPELINE', 'PRODUCTION', 'PERFORMANCE',
        'QUALITY', 'COMPLIANCE', 'FINANCIAL', 'OPERATIONAL'
    )),
    CONSTRAINT chk_metric_type CHECK (metric_type IN (
        'COUNT', 'SUM', 'AVERAGE', 'PERCENTAGE', 'RATIO',
        'DURATION', 'CURRENCY', 'RATE'
    )),
    CONSTRAINT chk_aggregation_level CHECK (aggregation_level IN (
        'HOURLY', 'DAILY', 'WEEKLY', 'MONTHLY', 'QUARTERLY', 'YEARLY'
    ))
);

-- Composite Primary Key Alternative (for upsert operations)
CREATE UNIQUE INDEX idx_metric_unique ON analytics_metrics(
    metric_code,
    dimension_date,
    COALESCE(dimension_hour, -1),
    COALESCE(dimension_organization_id, '00000000-0000-0000-0000-000000000000'::UUID),
    COALESCE(dimension_branch_id, '00000000-0000-0000-0000-000000000000'::UUID),
    COALESCE(dimension_user_id, '00000000-0000-0000-0000-000000000000'::UUID),
    aggregation_level
);

-- Indexes
CREATE INDEX idx_metric_code ON analytics_metrics(metric_code);
CREATE INDEX idx_metric_date ON analytics_metrics(dimension_date);
CREATE INDEX idx_metric_category ON analytics_metrics(metric_category);
CREATE INDEX idx_metric_org ON analytics_metrics(dimension_organization_id);
CREATE INDEX idx_metric_branch ON analytics_metrics(dimension_branch_id);
CREATE INDEX idx_metric_user ON analytics_metrics(dimension_user_id);
CREATE INDEX idx_metric_calculated ON analytics_metrics(calculated_at);

-- Partitioning by month
CREATE TABLE analytics_metrics_partitioned (
    LIKE analytics_metrics INCLUDING ALL
) PARTITION BY RANGE (dimension_date);
```

---

### 12. kpi_definitions

Defines Key Performance Indicators and their calculations.

```sql
CREATE TABLE kpi_definitions (
    -- Primary Key
    kpi_id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- KPI Identification
    kpi_code                    VARCHAR(50) NOT NULL UNIQUE,
    kpi_name                    VARCHAR(200) NOT NULL,
    kpi_description             TEXT,
    kpi_category                VARCHAR(50) NOT NULL,

    -- Calculation
    calculation_type            VARCHAR(30) NOT NULL,
    formula                     TEXT NOT NULL,
    formula_description         TEXT,

    -- Source Metrics
    source_metrics              VARCHAR(100)[] NOT NULL,
    source_tables               VARCHAR(100)[],

    -- Data Type & Format
    result_type                 VARCHAR(20) NOT NULL,
    decimal_places              INTEGER DEFAULT 2,
    display_format              VARCHAR(50),
    unit_of_measure             VARCHAR(30),

    -- Aggregation
    aggregation_levels          VARCHAR(20)[] NOT NULL DEFAULT ARRAY['DAILY', 'MONTHLY'],
    supports_drill_down         BOOLEAN NOT NULL DEFAULT TRUE,
    drill_down_dimensions       VARCHAR(50)[],

    -- Targets & Thresholds
    default_target              DECIMAL(20,4),
    target_direction            VARCHAR(10),
    threshold_config            JSONB,

    -- Trending
    trend_calculation           VARCHAR(30),
    trend_periods               INTEGER DEFAULT 12,

    -- Comparison
    comparison_types            VARCHAR(30)[] DEFAULT ARRAY['PERIOD_OVER_PERIOD', 'YEAR_OVER_YEAR'],
    benchmark_value             DECIMAL(20,4),
    benchmark_source            VARCHAR(100),

    -- Visibility
    visibility_scope            VARCHAR(30) NOT NULL DEFAULT 'ALL',
    required_permissions        VARCHAR(100)[],

    -- Display
    display_order               INTEGER DEFAULT 0,
    icon                        VARCHAR(50),
    color                       VARCHAR(20),

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    effective_date              DATE,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_kpi_category CHECK (kpi_category IN (
        'VOLUME', 'VELOCITY', 'QUALITY', 'EFFICIENCY',
        'PROFITABILITY', 'COMPLIANCE', 'CUSTOMER', 'OPERATIONAL'
    )),
    CONSTRAINT chk_kpi_calculation_type CHECK (calculation_type IN (
        'SIMPLE', 'RATIO', 'PERCENTAGE', 'AVERAGE', 'WEIGHTED_AVERAGE',
        'CUMULATIVE', 'ROLLING', 'COMPOSITE', 'CUSTOM_SQL'
    )),
    CONSTRAINT chk_kpi_result_type CHECK (result_type IN (
        'INTEGER', 'DECIMAL', 'PERCENTAGE', 'CURRENCY', 'DURATION', 'RATIO'
    )),
    CONSTRAINT chk_kpi_target_direction CHECK (target_direction IS NULL OR target_direction IN (
        'HIGHER', 'LOWER', 'TARGET'
    )),
    CONSTRAINT chk_kpi_status CHECK (status IN (
        'DRAFT', 'ACTIVE', 'DEPRECATED', 'ARCHIVED'
    ))
);

-- Indexes
CREATE INDEX idx_kpi_code ON kpi_definitions(kpi_code);
CREATE INDEX idx_kpi_category ON kpi_definitions(kpi_category);
CREATE INDEX idx_kpi_status ON kpi_definitions(status);
CREATE INDEX idx_kpi_source_metrics ON kpi_definitions USING GIN(source_metrics);
```

#### Threshold Config JSONB Structure

```json
{
  "thresholds": [
    {
      "level": "CRITICAL",
      "operator": "LESS_THAN",
      "value": 50,
      "color": "#FF0000",
      "icon": "alert-circle",
      "notification": true
    },
    {
      "level": "WARNING",
      "operator": "LESS_THAN",
      "value": 70,
      "color": "#FFA500",
      "icon": "alert-triangle",
      "notification": true
    },
    {
      "level": "ON_TARGET",
      "operator": "BETWEEN",
      "value": [70, 90],
      "color": "#00FF00",
      "icon": "check-circle",
      "notification": false
    },
    {
      "level": "EXCEEDS",
      "operator": "GREATER_THAN",
      "value": 90,
      "color": "#0000FF",
      "icon": "trending-up",
      "notification": false
    }
  ]
}
```

---

### 13. kpi_snapshots

Stores historical KPI values for trending and reporting.

```sql
CREATE TABLE kpi_snapshots (
    -- Primary Key
    snapshot_id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- KPI Reference
    kpi_id                      UUID NOT NULL REFERENCES kpi_definitions(kpi_id),

    -- Time Dimension
    snapshot_date               DATE NOT NULL,
    snapshot_period             VARCHAR(20) NOT NULL,
    period_start_date           DATE NOT NULL,
    period_end_date             DATE NOT NULL,

    -- Organizational Dimensions
    organization_id             UUID,
    branch_id                   UUID,
    team_id                     UUID,
    user_id                     UUID,

    -- Additional Dimensions
    dimension_values            JSONB,

    -- KPI Values
    snapshot_value              DECIMAL(20,4) NOT NULL,
    snapshot_value_formatted    VARCHAR(100),

    -- Components (for composite KPIs)
    numerator_value             DECIMAL(20,4),
    denominator_value           DECIMAL(20,4),
    component_values            JSONB,

    -- Target & Variance
    target_value                DECIMAL(20,4),
    variance_from_target        DECIMAL(20,4),
    variance_percentage         DECIMAL(10,4),
    threshold_level             VARCHAR(20),

    -- Period Comparisons
    previous_period_value       DECIMAL(20,4),
    period_change               DECIMAL(20,4),
    period_change_pct           DECIMAL(10,4),

    -- Year-over-Year
    prior_year_value            DECIMAL(20,4),
    yoy_change                  DECIMAL(20,4),
    yoy_change_pct              DECIMAL(10,4),

    -- Trending
    trend_direction             VARCHAR(10),
    trend_strength              DECIMAL(5,2),
    moving_average              DECIMAL(20,4),

    -- Statistical
    percentile_rank             DECIMAL(5,2),
    z_score                     DECIMAL(10,4),

    -- Data Quality
    record_count                BIGINT,
    data_completeness_pct       DECIMAL(5,2),
    is_estimated                BOOLEAN NOT NULL DEFAULT FALSE,
    estimation_method           VARCHAR(50),

    -- Processing
    calculated_at               TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    calculation_duration_ms     INTEGER,

    -- Constraints
    CONSTRAINT chk_snapshot_period CHECK (snapshot_period IN (
        'DAILY', 'WEEKLY', 'MONTHLY', 'QUARTERLY', 'YEARLY'
    )),
    CONSTRAINT chk_trend_direction CHECK (trend_direction IS NULL OR trend_direction IN (
        'UP', 'DOWN', 'FLAT'
    ))
);

-- Unique constraint for preventing duplicates
CREATE UNIQUE INDEX idx_kpi_snapshot_unique ON kpi_snapshots(
    kpi_id,
    snapshot_date,
    snapshot_period,
    COALESCE(organization_id, '00000000-0000-0000-0000-000000000000'::UUID),
    COALESCE(branch_id, '00000000-0000-0000-0000-000000000000'::UUID),
    COALESCE(user_id, '00000000-0000-0000-0000-000000000000'::UUID)
);

-- Indexes
CREATE INDEX idx_kpi_snapshot_kpi ON kpi_snapshots(kpi_id);
CREATE INDEX idx_kpi_snapshot_date ON kpi_snapshots(snapshot_date);
CREATE INDEX idx_kpi_snapshot_period ON kpi_snapshots(snapshot_period);
CREATE INDEX idx_kpi_snapshot_org ON kpi_snapshots(organization_id);
CREATE INDEX idx_kpi_snapshot_branch ON kpi_snapshots(branch_id);
CREATE INDEX idx_kpi_snapshot_user ON kpi_snapshots(user_id);
CREATE INDEX idx_kpi_snapshot_threshold ON kpi_snapshots(threshold_level);

-- Partitioning by month
CREATE TABLE kpi_snapshots_partitioned (
    LIKE kpi_snapshots INCLUDING ALL
) PARTITION BY RANGE (snapshot_date);
```

---

### 14. sla_definitions

Defines Service Level Agreement metrics and thresholds.

```sql
CREATE TABLE sla_definitions (
    -- Primary Key
    sla_id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- SLA Identification
    sla_code                    VARCHAR(50) NOT NULL UNIQUE,
    sla_name                    VARCHAR(200) NOT NULL,
    sla_description             TEXT,
    sla_category                VARCHAR(50) NOT NULL,
    sla_type                    VARCHAR(30) NOT NULL,

    -- Measurement
    measurement_type            VARCHAR(30) NOT NULL,
    measurement_unit            VARCHAR(20) NOT NULL,
    measurement_query           TEXT,

    -- Thresholds
    threshold_config            JSONB NOT NULL,
    warning_threshold           DECIMAL(10,2),
    critical_threshold          DECIMAL(10,2),
    target_value                DECIMAL(10,2) NOT NULL,

    -- Time Configuration
    time_calculation            VARCHAR(30) NOT NULL DEFAULT 'CALENDAR',
    business_hours_only         BOOLEAN NOT NULL DEFAULT FALSE,
    business_hours_config       JSONB,
    exclude_holidays            BOOLEAN NOT NULL DEFAULT TRUE,
    holiday_calendar_id         UUID,

    -- Applicability
    applies_to_entity           VARCHAR(30) NOT NULL,
    entity_filter_criteria      JSONB,
    loan_type_filter            VARCHAR(50)[],
    channel_filter              VARCHAR(50)[],

    -- Escalation
    escalation_enabled          BOOLEAN NOT NULL DEFAULT TRUE,
    escalation_config           JSONB,

    -- Notifications
    notification_config         JSONB,

    -- Scoring
    weight_in_scorecard         DECIMAL(5,2) DEFAULT 1.00,
    scoring_method              VARCHAR(30) DEFAULT 'LINEAR',

    -- Compliance
    is_regulatory               BOOLEAN NOT NULL DEFAULT FALSE,
    regulatory_requirement      VARCHAR(100),

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    effective_date              DATE NOT NULL DEFAULT CURRENT_DATE,
    expiration_date             DATE,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by                  UUID NOT NULL,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_by                  UUID NOT NULL,

    -- Constraints
    CONSTRAINT chk_sla_category CHECK (sla_category IN (
        'PROCESSING', 'UNDERWRITING', 'CLOSING', 'DISCLOSURE',
        'RESPONSE', 'QUALITY', 'COMPLIANCE', 'CUSTOMER_SERVICE'
    )),
    CONSTRAINT chk_sla_type CHECK (sla_type IN (
        'DURATION', 'TURNAROUND', 'RESPONSE_TIME', 'COMPLETION_RATE',
        'ACCURACY_RATE', 'THRESHOLD', 'DEADLINE'
    )),
    CONSTRAINT chk_measurement_type CHECK (measurement_type IN (
        'TIME_TO_COMPLETE', 'TIME_IN_STATUS', 'DAYS_ELAPSED',
        'BUSINESS_DAYS', 'PERCENTAGE', 'COUNT', 'DEADLINE_ADHERENCE'
    )),
    CONSTRAINT chk_time_calculation CHECK (time_calculation IN (
        'CALENDAR', 'BUSINESS_DAYS', 'BUSINESS_HOURS'
    )),
    CONSTRAINT chk_applies_to CHECK (applies_to_entity IN (
        'LOAN', 'APPLICATION', 'TASK', 'DOCUMENT', 'CONDITION', 'DISCLOSURE'
    )),
    CONSTRAINT chk_sla_status CHECK (status IN (
        'DRAFT', 'ACTIVE', 'DEPRECATED', 'ARCHIVED'
    ))
);

-- Indexes
CREATE INDEX idx_sla_code ON sla_definitions(sla_code);
CREATE INDEX idx_sla_category ON sla_definitions(sla_category);
CREATE INDEX idx_sla_type ON sla_definitions(sla_type);
CREATE INDEX idx_sla_entity ON sla_definitions(applies_to_entity);
CREATE INDEX idx_sla_status ON sla_definitions(status);
CREATE INDEX idx_sla_regulatory ON sla_definitions(is_regulatory) WHERE is_regulatory = TRUE;
```

#### Threshold Config JSONB Structure

```json
{
  "levels": [
    {
      "name": "GREEN",
      "min_value": null,
      "max_value": 3,
      "color": "#00FF00",
      "status": "ON_TRACK",
      "score_multiplier": 1.0
    },
    {
      "name": "YELLOW",
      "min_value": 3,
      "max_value": 5,
      "color": "#FFFF00",
      "status": "AT_RISK",
      "score_multiplier": 0.8
    },
    {
      "name": "RED",
      "min_value": 5,
      "max_value": null,
      "color": "#FF0000",
      "status": "BREACHED",
      "score_multiplier": 0.0
    }
  ],
  "breach_action": "ESCALATE",
  "breach_notification": true
}
```

---

### 15. sla_tracking

Tracks SLA compliance for individual entities.

```sql
CREATE TABLE sla_tracking (
    -- Primary Key
    tracking_id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- SLA Reference
    sla_id                      UUID NOT NULL REFERENCES sla_definitions(sla_id),

    -- Entity Reference
    entity_type                 VARCHAR(30) NOT NULL,
    entity_id                   UUID NOT NULL,
    loan_id                     UUID,

    -- Timing
    tracking_started_at         TIMESTAMP WITH TIME ZONE NOT NULL,
    tracking_ended_at           TIMESTAMP WITH TIME ZONE,

    -- SLA Period
    sla_start_event             VARCHAR(100) NOT NULL,
    sla_start_timestamp         TIMESTAMP WITH TIME ZONE NOT NULL,
    sla_end_event               VARCHAR(100),
    sla_end_timestamp           TIMESTAMP WITH TIME ZONE,
    sla_due_timestamp           TIMESTAMP WITH TIME ZONE NOT NULL,

    -- Time Calculations
    elapsed_time_minutes        INTEGER,
    elapsed_business_minutes    INTEGER,
    elapsed_calendar_days       DECIMAL(10,2),
    elapsed_business_days       DECIMAL(10,2),

    -- Pause Tracking
    pause_periods               JSONB,
    total_pause_minutes         INTEGER DEFAULT 0,

    -- Compliance Status
    compliance_status           VARCHAR(20) NOT NULL DEFAULT 'IN_PROGRESS',
    threshold_level             VARCHAR(20),
    breach_timestamp            TIMESTAMP WITH TIME ZONE,

    -- Performance
    target_value                DECIMAL(10,2) NOT NULL,
    actual_value                DECIMAL(10,2),
    variance                    DECIMAL(10,2),
    variance_percentage         DECIMAL(10,4),
    performance_score           DECIMAL(5,2),

    -- Escalation
    escalation_level            INTEGER DEFAULT 0,
    escalated_at                TIMESTAMP WITH TIME ZONE,
    escalated_to                UUID,
    escalation_notes            TEXT,

    -- Assignment
    assigned_user_id            UUID,
    assigned_team_id            UUID,

    -- Organization Context
    organization_id             UUID,
    branch_id                   UUID,

    -- Notes
    tracking_notes              TEXT,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_tracking_entity_type CHECK (entity_type IN (
        'LOAN', 'APPLICATION', 'TASK', 'DOCUMENT', 'CONDITION', 'DISCLOSURE'
    )),
    CONSTRAINT chk_tracking_compliance_status CHECK (compliance_status IN (
        'IN_PROGRESS', 'MET', 'AT_RISK', 'BREACHED', 'PAUSED', 'CANCELLED', 'EXEMPT'
    ))
);

-- Indexes
CREATE INDEX idx_sla_tracking_sla ON sla_tracking(sla_id);
CREATE INDEX idx_sla_tracking_entity ON sla_tracking(entity_type, entity_id);
CREATE INDEX idx_sla_tracking_loan ON sla_tracking(loan_id);
CREATE INDEX idx_sla_tracking_status ON sla_tracking(compliance_status);
CREATE INDEX idx_sla_tracking_due ON sla_tracking(sla_due_timestamp) WHERE compliance_status = 'IN_PROGRESS';
CREATE INDEX idx_sla_tracking_org ON sla_tracking(organization_id);
CREATE INDEX idx_sla_tracking_branch ON sla_tracking(branch_id);
CREATE INDEX idx_sla_tracking_assigned ON sla_tracking(assigned_user_id);
CREATE INDEX idx_sla_tracking_breached ON sla_tracking(breach_timestamp) WHERE compliance_status = 'BREACHED';

-- Composite index for common queries
CREATE INDEX idx_sla_tracking_active ON sla_tracking(sla_id, compliance_status, sla_due_timestamp)
    WHERE compliance_status IN ('IN_PROGRESS', 'AT_RISK');
```

---

## Supporting Tables

### 16. report_access_log

Audit trail for report access and downloads.

```sql
CREATE TABLE report_access_log (
    -- Primary Key
    access_id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- What was accessed
    access_type                 VARCHAR(30) NOT NULL,
    report_id                   UUID REFERENCES report_definitions(report_id),
    execution_id                UUID REFERENCES report_executions(execution_id),
    output_id                   UUID REFERENCES report_outputs(output_id),
    dashboard_id                UUID REFERENCES dashboard_definitions(dashboard_id),
    export_id                   UUID REFERENCES data_exports(export_id),

    -- Who accessed
    user_id                     UUID NOT NULL,
    organization_id             UUID,

    -- Access Details
    action                      VARCHAR(30) NOT NULL,
    access_method               VARCHAR(30) NOT NULL,

    -- Context
    ip_address                  INET,
    user_agent                  TEXT,
    session_id                  VARCHAR(100),

    -- Parameters Used
    parameters                  JSONB,
    filters_applied             JSONB,

    -- Result
    success                     BOOLEAN NOT NULL DEFAULT TRUE,
    error_message               TEXT,

    -- Timing
    accessed_at                 TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    duration_ms                 INTEGER,

    -- Constraints
    CONSTRAINT chk_access_type CHECK (access_type IN (
        'REPORT', 'DASHBOARD', 'EXPORT', 'DOWNLOAD', 'API'
    )),
    CONSTRAINT chk_access_action CHECK (action IN (
        'VIEW', 'EXECUTE', 'DOWNLOAD', 'EXPORT', 'SCHEDULE', 'SHARE'
    )),
    CONSTRAINT chk_access_method CHECK (access_method IN (
        'WEB_UI', 'API', 'SCHEDULED', 'EMAIL_LINK', 'SHARE_LINK'
    ))
);

-- Indexes
CREATE INDEX idx_access_log_user ON report_access_log(user_id);
CREATE INDEX idx_access_log_report ON report_access_log(report_id);
CREATE INDEX idx_access_log_dashboard ON report_access_log(dashboard_id);
CREATE INDEX idx_access_log_accessed ON report_access_log(accessed_at);
CREATE INDEX idx_access_log_org ON report_access_log(organization_id);

-- Partitioning by month
CREATE TABLE report_access_log_partitioned (
    LIKE report_access_log INCLUDING ALL
) PARTITION BY RANGE (accessed_at);
```

### 17. report_subscriptions

User subscriptions to scheduled reports.

```sql
CREATE TABLE report_subscriptions (
    -- Primary Key
    subscription_id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- References
    user_id                     UUID NOT NULL,
    schedule_id                 UUID NOT NULL REFERENCES report_schedules(schedule_id) ON DELETE CASCADE,

    -- Subscription Details
    subscription_type           VARCHAR(20) NOT NULL DEFAULT 'EMAIL',
    delivery_address            VARCHAR(500),

    -- Preferences
    format_preference           VARCHAR(20),
    include_summary             BOOLEAN NOT NULL DEFAULT TRUE,

    -- Status
    status                      VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    subscribed_at               TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    unsubscribed_at             TIMESTAMP WITH TIME ZONE,

    -- Audit Fields
    created_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at                  TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,

    -- Constraints
    CONSTRAINT chk_subscription_type CHECK (subscription_type IN (
        'EMAIL', 'IN_APP', 'SLACK', 'TEAMS'
    )),
    CONSTRAINT chk_subscription_status CHECK (status IN (
        'ACTIVE', 'PAUSED', 'UNSUBSCRIBED'
    )),
    CONSTRAINT uq_user_schedule UNIQUE (user_id, schedule_id)
);

-- Indexes
CREATE INDEX idx_subscription_user ON report_subscriptions(user_id);
CREATE INDEX idx_subscription_schedule ON report_subscriptions(schedule_id);
CREATE INDEX idx_subscription_status ON report_subscriptions(status);
```

---

## Database Views

### Production Summary View

```sql
CREATE OR REPLACE VIEW v_production_summary AS
SELECT
    DATE_TRUNC('month', l.funded_date) AS production_month,
    l.organization_id,
    l.branch_id,
    l.loan_officer_id,
    l.loan_type,
    l.loan_purpose,
    l.channel,
    COUNT(*) AS loan_count,
    SUM(l.loan_amount) AS total_volume,
    AVG(l.loan_amount) AS avg_loan_amount,
    AVG(l.interest_rate) AS avg_interest_rate,
    AVG(DATE_PART('day', l.funded_date - l.application_date)) AS avg_days_to_fund,
    COUNT(*) FILTER (WHERE l.days_to_fund <= 30) AS funded_within_30_days
FROM loans l
WHERE l.status = 'FUNDED'
    AND l.funded_date IS NOT NULL
GROUP BY
    DATE_TRUNC('month', l.funded_date),
    l.organization_id,
    l.branch_id,
    l.loan_officer_id,
    l.loan_type,
    l.loan_purpose,
    l.channel;
```

### Pipeline Status View

```sql
CREATE OR REPLACE VIEW v_pipeline_status AS
SELECT
    l.status,
    l.milestone,
    l.organization_id,
    l.branch_id,
    l.loan_officer_id,
    l.processor_id,
    l.underwriter_id,
    COUNT(*) AS loan_count,
    SUM(l.loan_amount) AS total_volume,
    AVG(DATE_PART('day', CURRENT_DATE - l.status_changed_at::DATE)) AS avg_days_in_status,
    COUNT(*) FILTER (WHERE l.lock_expiration_date < CURRENT_DATE + 7) AS locks_expiring_soon,
    COUNT(*) FILTER (WHERE l.estimated_closing_date < CURRENT_DATE + 14) AS closing_soon
FROM loans l
WHERE l.status NOT IN ('FUNDED', 'DENIED', 'WITHDRAWN', 'CANCELLED')
GROUP BY
    l.status,
    l.milestone,
    l.organization_id,
    l.branch_id,
    l.loan_officer_id,
    l.processor_id,
    l.underwriter_id;
```

### SLA Compliance View

```sql
CREATE OR REPLACE VIEW v_sla_compliance AS
SELECT
    st.sla_id,
    sd.sla_code,
    sd.sla_name,
    sd.sla_category,
    st.organization_id,
    st.branch_id,
    DATE_TRUNC('day', st.tracking_started_at) AS tracking_date,
    COUNT(*) AS total_tracked,
    COUNT(*) FILTER (WHERE st.compliance_status = 'MET') AS met_count,
    COUNT(*) FILTER (WHERE st.compliance_status = 'BREACHED') AS breached_count,
    COUNT(*) FILTER (WHERE st.compliance_status = 'IN_PROGRESS') AS in_progress_count,
    ROUND(
        COUNT(*) FILTER (WHERE st.compliance_status = 'MET')::DECIMAL /
        NULLIF(COUNT(*) FILTER (WHERE st.compliance_status IN ('MET', 'BREACHED')), 0) * 100,
        2
    ) AS compliance_rate,
    AVG(st.actual_value) FILTER (WHERE st.compliance_status IN ('MET', 'BREACHED')) AS avg_actual_value,
    AVG(st.performance_score) AS avg_performance_score
FROM sla_tracking st
JOIN sla_definitions sd ON st.sla_id = sd.sla_id
GROUP BY
    st.sla_id,
    sd.sla_code,
    sd.sla_name,
    sd.sla_category,
    st.organization_id,
    st.branch_id,
    DATE_TRUNC('day', st.tracking_started_at);
```

---

## Materialized Views

### Daily Production Metrics

```sql
CREATE MATERIALIZED VIEW mv_daily_production_metrics AS
SELECT
    DATE(l.funded_date) AS metric_date,
    l.organization_id,
    l.branch_id,
    l.channel,
    l.loan_type,
    COUNT(*) AS funded_count,
    SUM(l.loan_amount) AS funded_volume,
    AVG(l.loan_amount) AS avg_loan_size,
    AVG(l.interest_rate) AS avg_rate,
    AVG(DATE_PART('day', l.funded_date - l.application_date)) AS avg_cycle_time
FROM loans l
WHERE l.status = 'FUNDED'
    AND l.funded_date >= CURRENT_DATE - INTERVAL '2 years'
GROUP BY
    DATE(l.funded_date),
    l.organization_id,
    l.branch_id,
    l.channel,
    l.loan_type;

CREATE UNIQUE INDEX idx_mv_daily_production ON mv_daily_production_metrics(
    metric_date,
    COALESCE(organization_id, '00000000-0000-0000-0000-000000000000'::UUID),
    COALESCE(branch_id, '00000000-0000-0000-0000-000000000000'::UUID),
    COALESCE(channel, 'UNKNOWN'),
    COALESCE(loan_type, 'UNKNOWN')
);

-- Refresh schedule
-- REFRESH MATERIALIZED VIEW CONCURRENTLY mv_daily_production_metrics;
```

---

## Indexes Summary

| Table | Index Name | Columns | Type | Purpose |
|-------|------------|---------|------|---------|
| report_definitions | idx_report_def_code | report_code | B-tree | Code lookup |
| report_definitions | idx_report_def_regulatory | is_regulatory | Partial | Regulatory reports |
| report_schedules | idx_schedule_next_exec | next_execution_at | Partial | Job scheduling |
| report_executions | idx_execution_queued | queued_at | B-tree | Execution history |
| dashboard_widgets | idx_widget_dashboard | dashboard_id | B-tree | Dashboard loading |
| analytics_metrics | idx_metric_unique | (composite) | Unique | Upsert operations |
| kpi_snapshots | idx_kpi_snapshot_unique | (composite) | Unique | Prevent duplicates |
| sla_tracking | idx_sla_tracking_active | (composite) | Partial | Active SLA monitoring |

---

## Data Retention Policies

| Table | Retention Period | Archive Strategy |
|-------|-----------------|------------------|
| report_executions | 90 days active, 7 years archived | Move to cold storage |
| report_outputs | 90 days default, 7 years regulatory | S3 lifecycle policy |
| report_access_log | 2 years | Monthly partitions |
| analytics_metrics | 3 years active | Yearly aggregation |
| kpi_snapshots | 5 years | Monthly partitions |
| sla_tracking | 3 years active, 7 years archived | Partition pruning |

---

## Migration Scripts

### Initial Schema Creation

```sql
-- Create extension for UUID generation
CREATE EXTENSION IF NOT EXISTS "pgcrypto";

-- Create tables in dependency order
-- 1. report_definitions (no dependencies)
-- 2. report_schedules (depends on report_definitions)
-- 3. report_executions (depends on report_definitions, report_schedules)
-- 4. report_outputs (depends on report_executions)
-- 5. dashboard_definitions (no dependencies)
-- 6. dashboard_widgets (depends on dashboard_definitions)
-- 7. user_dashboards (depends on dashboard_definitions)
-- 8. saved_filters (no dependencies)
-- 9. data_exports (no dependencies)
-- 10. export_schedules (depends on data_exports)
-- 11. analytics_metrics (no dependencies)
-- 12. kpi_definitions (no dependencies)
-- 13. kpi_snapshots (depends on kpi_definitions)
-- 14. sla_definitions (no dependencies)
-- 15. sla_tracking (depends on sla_definitions)
```

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-01-15 | System Architect | Initial data model |
| 1.1 | 2024-02-01 | System Architect | Added SLA tracking enhancements |
| 1.2 | 2024-02-15 | System Architect | Added regulatory export support |
