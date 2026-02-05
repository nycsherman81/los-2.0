# Module 11: Reporting & Analytics - API Contract

## Overview

This document defines the complete REST API contract for the Reporting & Analytics module, including endpoints for dashboards, reports, KPIs, SLA tracking, and data exports.

---

## API Standards

### Base URL
```
Production: https://api.los.example.com/v1/reporting
Staging:    https://api-staging.los.example.com/v1/reporting
```

### Authentication
All endpoints require OAuth 2.0 Bearer token authentication.
```
Authorization: Bearer {access_token}
```

### Common Headers
```
Content-Type: application/json
Accept: application/json
X-Request-ID: {uuid}
X-Organization-ID: {organization_uuid}
X-Correlation-ID: {correlation_uuid}
```

### Pagination
```json
{
  "page": 1,
  "page_size": 20,
  "total_items": 150,
  "total_pages": 8,
  "has_next": true,
  "has_previous": false
}
```

### Standard Error Response
```json
{
  "error": {
    "code": "REPORT_NOT_FOUND",
    "message": "The requested report does not exist",
    "details": {
      "report_id": "123e4567-e89b-12d3-a456-426614174000"
    },
    "request_id": "req_abc123",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

---

## Dashboard APIs

### 1. List Dashboards

Retrieves available dashboards for the current user.

**Endpoint:** `GET /dashboards`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| category | string | No | Filter by category |
| type | string | No | Filter by dashboard type |
| status | string | No | Filter by status (default: PUBLISHED) |
| include_templates | boolean | No | Include template dashboards |
| page | integer | No | Page number (default: 1) |
| page_size | integer | No | Items per page (default: 20) |

**Response:** `200 OK`
```json
{
  "data": [
    {
      "dashboard_id": "123e4567-e89b-12d3-a456-426614174000",
      "dashboard_code": "PIPELINE_OVERVIEW",
      "dashboard_name": "Pipeline Overview",
      "dashboard_description": "Real-time view of loan pipeline status",
      "dashboard_category": "OPERATIONAL",
      "dashboard_type": "OVERVIEW",
      "layout_type": "GRID",
      "widget_count": 8,
      "default_time_range": "LAST_30_DAYS",
      "auto_refresh": true,
      "default_refresh_interval": 300,
      "is_template": false,
      "is_favorite": true,
      "is_default": false,
      "last_accessed_at": "2024-01-15T10:30:00Z",
      "access_count": 45,
      "status": "PUBLISHED",
      "created_at": "2024-01-01T00:00:00Z",
      "updated_at": "2024-01-10T15:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total_items": 12,
    "total_pages": 1
  }
}
```

---

### 2. Get Dashboard by ID

Retrieves a specific dashboard with full configuration.

**Endpoint:** `GET /dashboards/{dashboard_id}`

**Path Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| dashboard_id | UUID | Yes | Dashboard identifier |

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| include_widgets | boolean | No | Include widget definitions (default: true) |
| include_data | boolean | No | Include widget data (default: false) |

**Response:** `200 OK`
```json
{
  "data": {
    "dashboard_id": "123e4567-e89b-12d3-a456-426614174000",
    "dashboard_code": "PIPELINE_OVERVIEW",
    "dashboard_name": "Pipeline Overview",
    "dashboard_description": "Real-time view of loan pipeline status",
    "dashboard_category": "OPERATIONAL",
    "dashboard_type": "OVERVIEW",
    "layout_type": "GRID",
    "layout_config": {
      "columns": 12,
      "row_height": 100,
      "margin": [10, 10],
      "breakpoints": {
        "lg": 1200,
        "md": 996,
        "sm": 768
      }
    },
    "global_filters": [
      {
        "filter_id": "date_range",
        "filter_type": "DATE_RANGE",
        "label": "Date Range",
        "default_value": "LAST_30_DAYS"
      },
      {
        "filter_id": "branch",
        "filter_type": "MULTI_SELECT",
        "label": "Branch",
        "source": "/api/branches",
        "default_value": null
      }
    ],
    "widgets": [
      {
        "widget_id": "widget-001",
        "widget_code": "PIPELINE_VOLUME",
        "widget_name": "Pipeline Volume",
        "widget_type": "KPI",
        "position": { "x": 0, "y": 0, "w": 3, "h": 2 },
        "visualization_type": "NUMBER",
        "visualization_config": {
          "format": "CURRENCY",
          "show_trend": true,
          "trend_period": "WEEK"
        },
        "data_source_config": {
          "type": "METRIC",
          "metric_code": "PIPELINE_TOTAL_VOLUME"
        },
        "accepts_global_filters": true,
        "refresh_interval": 60
      },
      {
        "widget_id": "widget-002",
        "widget_code": "STATUS_DISTRIBUTION",
        "widget_name": "Loans by Status",
        "widget_type": "CHART",
        "position": { "x": 3, "y": 0, "w": 6, "h": 4 },
        "visualization_type": "DONUT",
        "visualization_config": {
          "legend_position": "right",
          "show_percentages": true,
          "color_palette": "STATUS_COLORS"
        },
        "data_source_config": {
          "type": "QUERY",
          "query_id": "pipeline_status_distribution"
        },
        "drill_down_enabled": true,
        "drill_down_config": {
          "target_report": "PIPELINE_DETAIL",
          "parameters": ["status"]
        }
      }
    ],
    "theme": "LIGHT",
    "auto_refresh": true,
    "default_refresh_interval": 300,
    "status": "PUBLISHED",
    "version_number": 3,
    "created_at": "2024-01-01T00:00:00Z",
    "created_by": "user-001",
    "updated_at": "2024-01-10T15:30:00Z",
    "updated_by": "user-002"
  }
}
```

---

### 3. Create Dashboard

Creates a new custom dashboard.

**Endpoint:** `POST /dashboards`

**Request Body:**
```json
{
  "dashboard_code": "MY_CUSTOM_DASHBOARD",
  "dashboard_name": "My Custom Dashboard",
  "dashboard_description": "Custom view for my workflow",
  "dashboard_category": "CUSTOM",
  "dashboard_type": "OVERVIEW",
  "layout_type": "GRID",
  "layout_config": {
    "columns": 12,
    "row_height": 100,
    "margin": [10, 10]
  },
  "global_filters": [
    {
      "filter_id": "date_range",
      "filter_type": "DATE_RANGE",
      "label": "Date Range",
      "default_value": "LAST_30_DAYS"
    }
  ],
  "default_time_range": "LAST_30_DAYS",
  "auto_refresh": true,
  "default_refresh_interval": 300,
  "theme": "LIGHT",
  "visibility_scope": "PRIVATE"
}
```

**Response:** `201 Created`
```json
{
  "data": {
    "dashboard_id": "new-dashboard-uuid",
    "dashboard_code": "MY_CUSTOM_DASHBOARD",
    "dashboard_name": "My Custom Dashboard",
    "status": "DRAFT",
    "created_at": "2024-01-15T10:30:00Z"
  },
  "links": {
    "self": "/dashboards/new-dashboard-uuid",
    "widgets": "/dashboards/new-dashboard-uuid/widgets"
  }
}
```

---

### 4. Update Dashboard

Updates an existing dashboard configuration.

**Endpoint:** `PUT /dashboards/{dashboard_id}`

**Request Body:**
```json
{
  "dashboard_name": "Updated Dashboard Name",
  "dashboard_description": "Updated description",
  "layout_config": {
    "columns": 12,
    "row_height": 120
  },
  "global_filters": [],
  "auto_refresh": false
}
```

**Response:** `200 OK`
```json
{
  "data": {
    "dashboard_id": "123e4567-e89b-12d3-a456-426614174000",
    "dashboard_name": "Updated Dashboard Name",
    "version_number": 4,
    "updated_at": "2024-01-15T11:00:00Z"
  }
}
```

---

### 5. Delete Dashboard

Deletes a dashboard (soft delete for system dashboards).

**Endpoint:** `DELETE /dashboards/{dashboard_id}`

**Response:** `204 No Content`

---

### 6. Get Dashboard Widget Data

Retrieves data for a specific widget.

**Endpoint:** `GET /dashboards/{dashboard_id}/widgets/{widget_id}/data`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| date_range | string | No | Time range filter |
| start_date | date | No | Custom start date |
| end_date | date | No | Custom end date |
| filters | string | No | JSON-encoded filter criteria |

**Response:** `200 OK`
```json
{
  "data": {
    "widget_id": "widget-001",
    "widget_code": "PIPELINE_VOLUME",
    "data_timestamp": "2024-01-15T10:30:00Z",
    "values": {
      "current_value": 45750000,
      "formatted_value": "$45,750,000",
      "previous_value": 42300000,
      "change": 3450000,
      "change_percentage": 8.16,
      "trend": "UP"
    },
    "metadata": {
      "record_count": 156,
      "data_as_of": "2024-01-15T10:00:00Z"
    }
  },
  "cache": {
    "cached": true,
    "cached_at": "2024-01-15T10:25:00Z",
    "ttl_seconds": 300
  }
}
```

---

### 7. Add Widget to Dashboard

Adds a new widget to an existing dashboard.

**Endpoint:** `POST /dashboards/{dashboard_id}/widgets`

**Request Body:**
```json
{
  "widget_code": "NEW_WIDGET",
  "widget_name": "New Widget",
  "widget_type": "CHART",
  "position": { "x": 0, "y": 4, "w": 6, "h": 4 },
  "visualization_type": "LINE",
  "visualization_config": {
    "series": [
      {
        "name": "Applications",
        "field": "application_count",
        "color": "#1f77b4"
      }
    ],
    "x_axis": {
      "field": "date",
      "type": "datetime"
    }
  },
  "data_source_config": {
    "type": "QUERY",
    "query": "SELECT date, COUNT(*) as application_count FROM applications GROUP BY date"
  },
  "accepts_global_filters": true,
  "refresh_interval": 300
}
```

**Response:** `201 Created`
```json
{
  "data": {
    "widget_id": "new-widget-uuid",
    "widget_code": "NEW_WIDGET",
    "widget_name": "New Widget",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

---

### 8. Update Widget

Updates a widget configuration.

**Endpoint:** `PUT /dashboards/{dashboard_id}/widgets/{widget_id}`

**Request Body:**
```json
{
  "widget_name": "Updated Widget Name",
  "position": { "x": 0, "y": 0, "w": 4, "h": 3 },
  "visualization_config": {
    "show_legend": false
  }
}
```

**Response:** `200 OK`

---

### 9. Delete Widget

Removes a widget from a dashboard.

**Endpoint:** `DELETE /dashboards/{dashboard_id}/widgets/{widget_id}`

**Response:** `204 No Content`

---

### 10. User Dashboard Preferences

#### Get User Dashboard Settings

**Endpoint:** `GET /dashboards/{dashboard_id}/preferences`

**Response:** `200 OK`
```json
{
  "data": {
    "user_dashboard_id": "pref-uuid",
    "dashboard_id": "123e4567-e89b-12d3-a456-426614174000",
    "is_favorite": true,
    "is_default": false,
    "theme_override": null,
    "saved_filter_state": {
      "date_range": "LAST_7_DAYS",
      "branch": ["branch-001", "branch-002"]
    },
    "widget_overrides": {
      "widget-001": {
        "visible": true,
        "position": { "x": 0, "y": 0, "w": 4, "h": 2 }
      }
    },
    "last_accessed_at": "2024-01-15T10:30:00Z"
  }
}
```

#### Update User Dashboard Settings

**Endpoint:** `PUT /dashboards/{dashboard_id}/preferences`

**Request Body:**
```json
{
  "is_favorite": true,
  "is_default": true,
  "theme_override": "DARK",
  "saved_filter_state": {
    "date_range": "LAST_7_DAYS"
  }
}
```

**Response:** `200 OK`

---

## Report APIs

### 11. List Reports

Retrieves available report definitions.

**Endpoint:** `GET /reports`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| category | string | No | Filter by category |
| type | string | No | Filter by report type |
| is_regulatory | boolean | No | Filter regulatory reports |
| search | string | No | Search by name/description |
| page | integer | No | Page number |
| page_size | integer | No | Items per page |

**Response:** `200 OK`
```json
{
  "data": [
    {
      "report_id": "report-uuid-001",
      "report_code": "PIPELINE_DETAIL",
      "report_name": "Pipeline Detail Report",
      "report_description": "Detailed view of all loans in pipeline",
      "report_category": "PIPELINE",
      "report_type": "DETAIL",
      "supported_formats": ["PDF", "EXCEL", "CSV"],
      "default_format": "EXCEL",
      "is_regulatory": false,
      "access_level": "STANDARD",
      "status": "ACTIVE"
    },
    {
      "report_id": "report-uuid-002",
      "report_code": "HMDA_LAR",
      "report_name": "HMDA Loan Application Register",
      "report_description": "HMDA compliance report for regulatory submission",
      "report_category": "REGULATORY",
      "report_type": "REGULATORY_SUBMISSION",
      "supported_formats": ["PIPE_DELIMITED", "EXCEL"],
      "default_format": "PIPE_DELIMITED",
      "is_regulatory": true,
      "regulatory_type": "HMDA",
      "regulatory_version": "2024",
      "access_level": "RESTRICTED",
      "status": "ACTIVE"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total_items": 45,
    "total_pages": 3
  }
}
```

---

### 12. Get Report Definition

Retrieves a specific report definition with full configuration.

**Endpoint:** `GET /reports/{report_id}`

**Response:** `200 OK`
```json
{
  "data": {
    "report_id": "report-uuid-001",
    "report_code": "PIPELINE_DETAIL",
    "report_name": "Pipeline Detail Report",
    "report_description": "Detailed view of all loans in pipeline",
    "report_category": "PIPELINE",
    "report_type": "DETAIL",
    "column_definitions": [
      {
        "column_id": "loan_number",
        "display_name": "Loan Number",
        "data_field": "loan_number",
        "data_type": "STRING",
        "width": 120,
        "sortable": true,
        "filterable": true
      },
      {
        "column_id": "borrower_name",
        "display_name": "Borrower Name",
        "data_field": "borrower_name",
        "data_type": "STRING",
        "width": 200,
        "sortable": true,
        "filterable": true
      },
      {
        "column_id": "loan_amount",
        "display_name": "Loan Amount",
        "data_field": "loan_amount",
        "data_type": "CURRENCY",
        "width": 120,
        "alignment": "RIGHT",
        "format": {
          "type": "CURRENCY",
          "currency": "USD"
        },
        "aggregation": "SUM"
      }
    ],
    "available_filters": [
      {
        "filter_id": "status",
        "filter_name": "Loan Status",
        "filter_type": "MULTI_SELECT",
        "options_source": "ENUM",
        "options": ["PROCESSING", "UNDERWRITING", "APPROVED", "CLOSING"]
      },
      {
        "filter_id": "date_range",
        "filter_name": "Application Date",
        "filter_type": "DATE_RANGE"
      },
      {
        "filter_id": "loan_officer",
        "filter_name": "Loan Officer",
        "filter_type": "MULTI_SELECT",
        "options_source": "API",
        "options_endpoint": "/api/users?role=LOAN_OFFICER"
      }
    ],
    "default_sort_columns": [
      { "column": "application_date", "direction": "DESC" }
    ],
    "supported_formats": ["PDF", "EXCEL", "CSV"],
    "aggregation_config": {
      "show_totals": true,
      "total_columns": ["loan_amount", "loan_count"]
    },
    "status": "ACTIVE",
    "version_number": 2
  }
}
```

---

### 13. Execute Report

Executes a report with specified parameters.

**Endpoint:** `POST /reports/{report_id}/execute`

**Request Body:**
```json
{
  "parameters": {
    "date_range_start": "2024-01-01",
    "date_range_end": "2024-01-31"
  },
  "filters": [
    {
      "field": "status",
      "operator": "IN",
      "value": ["PROCESSING", "UNDERWRITING"]
    },
    {
      "field": "loan_officer_id",
      "operator": "EQUALS",
      "value": "lo-uuid-001"
    }
  ],
  "sort": [
    { "column": "loan_amount", "direction": "DESC" }
  ],
  "output_format": "EXCEL",
  "execution_mode": "ASYNC",
  "notification": {
    "notify_on_complete": true,
    "email": "user@example.com"
  }
}
```

**Response:** `202 Accepted`
```json
{
  "data": {
    "execution_id": "exec-uuid-001",
    "report_id": "report-uuid-001",
    "status": "QUEUED",
    "queued_at": "2024-01-15T10:30:00Z",
    "estimated_completion": "2024-01-15T10:32:00Z"
  },
  "links": {
    "status": "/reports/executions/exec-uuid-001",
    "cancel": "/reports/executions/exec-uuid-001/cancel"
  }
}
```

---

### 14. Execute Report (Synchronous)

Executes a report synchronously for smaller datasets.

**Endpoint:** `POST /reports/{report_id}/execute-sync`

**Request Body:**
```json
{
  "parameters": {
    "date_range_start": "2024-01-01",
    "date_range_end": "2024-01-31"
  },
  "filters": [],
  "output_format": "JSON",
  "limit": 1000
}
```

**Response:** `200 OK`
```json
{
  "data": {
    "execution_id": "exec-uuid-002",
    "report_id": "report-uuid-001",
    "status": "COMPLETED",
    "executed_at": "2024-01-15T10:30:00Z",
    "duration_ms": 1250,
    "row_count": 156,
    "columns": [
      { "id": "loan_number", "name": "Loan Number", "type": "STRING" },
      { "id": "borrower_name", "name": "Borrower Name", "type": "STRING" },
      { "id": "loan_amount", "name": "Loan Amount", "type": "CURRENCY" }
    ],
    "rows": [
      {
        "loan_number": "LN-2024-001234",
        "borrower_name": "John Smith",
        "loan_amount": 450000
      },
      {
        "loan_number": "LN-2024-001235",
        "borrower_name": "Jane Doe",
        "loan_amount": 325000
      }
    ],
    "totals": {
      "loan_amount": 45750000,
      "row_count": 156
    }
  }
}
```

---

### 15. Get Execution Status

Retrieves the status of a report execution.

**Endpoint:** `GET /reports/executions/{execution_id}`

**Response:** `200 OK`
```json
{
  "data": {
    "execution_id": "exec-uuid-001",
    "report_id": "report-uuid-001",
    "report_name": "Pipeline Detail Report",
    "status": "COMPLETED",
    "progress_percentage": 100,
    "queued_at": "2024-01-15T10:30:00Z",
    "started_at": "2024-01-15T10:30:05Z",
    "completed_at": "2024-01-15T10:31:45Z",
    "duration_ms": 100000,
    "rows_processed": 15678,
    "output": {
      "output_id": "output-uuid-001",
      "format": "EXCEL",
      "file_name": "pipeline_detail_20240115_103145.xlsx",
      "file_size_bytes": 2458624,
      "download_url": "/reports/outputs/output-uuid-001/download",
      "expires_at": "2024-01-22T10:31:45Z"
    },
    "requested_by": {
      "user_id": "user-uuid-001",
      "user_name": "John Smith"
    }
  }
}
```

---

### 16. Download Report Output

Downloads a generated report file.

**Endpoint:** `GET /reports/outputs/{output_id}/download`

**Response:** `200 OK`
- Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet (or appropriate MIME type)
- Content-Disposition: attachment; filename="pipeline_detail_20240115.xlsx"

---

### 17. List Executions

Lists report executions for the current user.

**Endpoint:** `GET /reports/executions`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| report_id | UUID | No | Filter by report |
| status | string | No | Filter by status |
| start_date | datetime | No | Filter by execution date |
| end_date | datetime | No | Filter by execution date |
| page | integer | No | Page number |
| page_size | integer | No | Items per page |

**Response:** `200 OK`
```json
{
  "data": [
    {
      "execution_id": "exec-uuid-001",
      "report_id": "report-uuid-001",
      "report_name": "Pipeline Detail Report",
      "status": "COMPLETED",
      "output_format": "EXCEL",
      "row_count": 156,
      "queued_at": "2024-01-15T10:30:00Z",
      "completed_at": "2024-01-15T10:31:45Z",
      "has_output": true
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total_items": 45
  }
}
```

---

### 18. Cancel Execution

Cancels a running or queued report execution.

**Endpoint:** `POST /reports/executions/{execution_id}/cancel`

**Response:** `200 OK`
```json
{
  "data": {
    "execution_id": "exec-uuid-001",
    "status": "CANCELLED",
    "cancelled_at": "2024-01-15T10:31:00Z"
  }
}
```

---

## Report Schedule APIs

### 19. List Schedules

Lists report schedules.

**Endpoint:** `GET /reports/schedules`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| report_id | UUID | No | Filter by report |
| status | string | No | Filter by status |
| frequency | string | No | Filter by frequency |

**Response:** `200 OK`
```json
{
  "data": [
    {
      "schedule_id": "schedule-uuid-001",
      "schedule_name": "Daily Pipeline Report",
      "report_id": "report-uuid-001",
      "report_name": "Pipeline Detail Report",
      "frequency": "DAILY",
      "run_time": "06:00:00",
      "timezone": "America/New_York",
      "next_execution_at": "2024-01-16T06:00:00-05:00",
      "last_execution_at": "2024-01-15T06:00:00-05:00",
      "last_execution_status": "COMPLETED",
      "distribution_type": "EMAIL",
      "recipient_count": 5,
      "status": "ACTIVE"
    }
  ],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total_items": 12
  }
}
```

---

### 20. Create Schedule

Creates a new report schedule.

**Endpoint:** `POST /reports/schedules`

**Request Body:**
```json
{
  "schedule_name": "Weekly Production Report",
  "report_id": "report-uuid-001",
  "frequency": "WEEKLY",
  "day_of_week": [1],
  "run_time": "08:00:00",
  "timezone": "America/New_York",
  "date_range_type": "RELATIVE",
  "relative_range": "LAST_WEEK",
  "report_parameters": {},
  "filter_criteria": [
    {
      "field": "status",
      "operator": "EQUALS",
      "value": "FUNDED"
    }
  ],
  "output_format": "PDF",
  "distribution_type": "EMAIL",
  "distribution_config": {
    "recipients": [
      {
        "type": "TO",
        "email": "manager@example.com",
        "name": "Branch Manager"
      },
      {
        "type": "CC",
        "email": "executive@example.com",
        "name": "VP Sales"
      }
    ],
    "subject_template": "Weekly Production Report - {{date_range}}",
    "body_template": "Please find attached the weekly production report.",
    "include_inline_summary": true
  },
  "notify_on_failure": true,
  "effective_date": "2024-01-01"
}
```

**Response:** `201 Created`
```json
{
  "data": {
    "schedule_id": "schedule-uuid-002",
    "schedule_name": "Weekly Production Report",
    "status": "ACTIVE",
    "next_execution_at": "2024-01-22T08:00:00-05:00",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

---

### 21. Update Schedule

Updates an existing schedule.

**Endpoint:** `PUT /reports/schedules/{schedule_id}`

**Request Body:**
```json
{
  "schedule_name": "Updated Schedule Name",
  "run_time": "07:00:00",
  "status": "PAUSED"
}
```

**Response:** `200 OK`

---

### 22. Delete Schedule

Deletes a report schedule.

**Endpoint:** `DELETE /reports/schedules/{schedule_id}`

**Response:** `204 No Content`

---

### 23. Execute Schedule Now

Triggers immediate execution of a scheduled report.

**Endpoint:** `POST /reports/schedules/{schedule_id}/execute`

**Response:** `202 Accepted`
```json
{
  "data": {
    "execution_id": "exec-uuid-003",
    "schedule_id": "schedule-uuid-001",
    "status": "QUEUED",
    "queued_at": "2024-01-15T10:30:00Z"
  }
}
```

---

## Custom Report Builder APIs

### 24. Get Available Data Sources

Lists available data sources for custom reports.

**Endpoint:** `GET /reports/builder/data-sources`

**Response:** `200 OK`
```json
{
  "data": [
    {
      "source_id": "loans",
      "source_name": "Loans",
      "source_type": "TABLE",
      "description": "Loan application and funding data",
      "fields": [
        {
          "field_id": "loan_number",
          "field_name": "Loan Number",
          "data_type": "STRING",
          "filterable": true,
          "sortable": true,
          "aggregatable": false
        },
        {
          "field_id": "loan_amount",
          "field_name": "Loan Amount",
          "data_type": "CURRENCY",
          "filterable": true,
          "sortable": true,
          "aggregatable": true,
          "aggregations": ["SUM", "AVG", "MIN", "MAX", "COUNT"]
        },
        {
          "field_id": "application_date",
          "field_name": "Application Date",
          "data_type": "DATE",
          "filterable": true,
          "sortable": true,
          "aggregatable": false
        }
      ],
      "relationships": [
        {
          "related_source": "borrowers",
          "relationship_type": "ONE_TO_MANY",
          "join_field": "loan_id"
        }
      ]
    }
  ]
}
```

---

### 25. Validate Report Query

Validates a custom report query before saving.

**Endpoint:** `POST /reports/builder/validate`

**Request Body:**
```json
{
  "data_sources": ["loans", "borrowers"],
  "selected_fields": [
    { "source": "loans", "field": "loan_number" },
    { "source": "loans", "field": "loan_amount" },
    { "source": "borrowers", "field": "full_name" }
  ],
  "filters": [
    {
      "source": "loans",
      "field": "status",
      "operator": "IN",
      "value": ["PROCESSING", "UNDERWRITING"]
    }
  ],
  "grouping": [
    { "source": "loans", "field": "status" }
  ],
  "aggregations": [
    {
      "source": "loans",
      "field": "loan_amount",
      "function": "SUM",
      "alias": "total_amount"
    }
  ]
}
```

**Response:** `200 OK`
```json
{
  "data": {
    "valid": true,
    "estimated_rows": 1500,
    "estimated_execution_time_ms": 2500,
    "warnings": [],
    "generated_sql": "SELECT l.loan_number, l.loan_amount, b.full_name..."
  }
}
```

---

### 26. Preview Report

Executes a preview of a custom report (limited rows).

**Endpoint:** `POST /reports/builder/preview`

**Request Body:**
```json
{
  "data_sources": ["loans"],
  "selected_fields": [
    { "source": "loans", "field": "loan_number" },
    { "source": "loans", "field": "loan_amount" }
  ],
  "filters": [],
  "limit": 100
}
```

**Response:** `200 OK`
```json
{
  "data": {
    "columns": [
      { "id": "loan_number", "name": "Loan Number", "type": "STRING" },
      { "id": "loan_amount", "name": "Loan Amount", "type": "CURRENCY" }
    ],
    "rows": [
      { "loan_number": "LN-2024-001234", "loan_amount": 450000 },
      { "loan_number": "LN-2024-001235", "loan_amount": 325000 }
    ],
    "total_rows": 100,
    "truncated": true,
    "actual_row_count": 1567
  }
}
```

---

### 27. Save Custom Report

Saves a custom report definition.

**Endpoint:** `POST /reports/builder/save`

**Request Body:**
```json
{
  "report_code": "MY_CUSTOM_REPORT",
  "report_name": "My Custom Report",
  "report_description": "Custom report for tracking specific metrics",
  "report_category": "CUSTOM",
  "data_sources": ["loans", "borrowers"],
  "selected_fields": [
    { "source": "loans", "field": "loan_number", "display_name": "Loan #" },
    { "source": "loans", "field": "loan_amount", "display_name": "Amount" }
  ],
  "filters": [],
  "default_filters": [],
  "grouping": [],
  "aggregations": [],
  "sort": [
    { "field": "loan_amount", "direction": "DESC" }
  ],
  "supported_formats": ["PDF", "EXCEL", "CSV"],
  "default_format": "EXCEL",
  "visibility": "PRIVATE"
}
```

**Response:** `201 Created`
```json
{
  "data": {
    "report_id": "report-uuid-custom-001",
    "report_code": "MY_CUSTOM_REPORT",
    "status": "ACTIVE",
    "created_at": "2024-01-15T10:30:00Z"
  }
}
```

---

## Data Export APIs

### 28. List Export Definitions

Lists available data export configurations.

**Endpoint:** `GET /exports`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| type | string | No | Filter by export type |
| category | string | No | Filter by category |
| is_regulatory | boolean | No | Filter regulatory exports |

**Response:** `200 OK`
```json
{
  "data": [
    {
      "export_id": "export-uuid-001",
      "export_code": "HMDA_LAR_EXPORT",
      "export_name": "HMDA Loan Application Register Export",
      "export_type": "REGULATORY",
      "export_category": "HMDA",
      "is_regulatory": true,
      "regulatory_type": "HMDA",
      "regulatory_agency": "CFPB",
      "regulatory_version": "2024",
      "output_format": "PIPE_DELIMITED",
      "status": "ACTIVE"
    },
    {
      "export_id": "export-uuid-002",
      "export_code": "INVESTOR_DELIVERY",
      "export_name": "Investor Loan Delivery File",
      "export_type": "INTEGRATION",
      "export_category": "INVESTOR",
      "is_regulatory": false,
      "output_format": "MISMO_XML",
      "status": "ACTIVE"
    }
  ]
}
```

---

### 29. Get Export Definition

Retrieves a specific export configuration.

**Endpoint:** `GET /exports/{export_id}`

**Response:** `200 OK`
```json
{
  "data": {
    "export_id": "export-uuid-001",
    "export_code": "HMDA_LAR_EXPORT",
    "export_name": "HMDA Loan Application Register Export",
    "export_description": "Generates HMDA LAR file for CFPB submission",
    "export_type": "REGULATORY",
    "export_category": "HMDA",
    "is_regulatory": true,
    "regulatory_type": "HMDA",
    "regulatory_agency": "CFPB",
    "regulatory_version": "2024",
    "field_mappings": [
      {
        "output_position": 1,
        "output_field": "activity_year",
        "source_field": "activity_year",
        "data_type": "INTEGER",
        "length": 4,
        "required": true
      },
      {
        "output_position": 2,
        "output_field": "lei",
        "source_field": "organization.lei_number",
        "data_type": "STRING",
        "length": 20,
        "required": true
      }
    ],
    "output_format": "PIPE_DELIMITED",
    "output_config": {
      "delimiter": "|",
      "quote_character": null,
      "include_header": false,
      "line_ending": "CRLF",
      "encoding": "UTF-8"
    },
    "validation_rules": [
      {
        "rule_id": "lei_format",
        "field": "lei",
        "rule_type": "FORMAT",
        "pattern": "^[A-Z0-9]{20}$",
        "error_message": "LEI must be 20 alphanumeric characters"
      }
    ],
    "status": "ACTIVE"
  }
}
```

---

### 30. Execute Export

Executes a data export.

**Endpoint:** `POST /exports/{export_id}/execute`

**Request Body:**
```json
{
  "parameters": {
    "activity_year": 2024,
    "quarter": "Q1"
  },
  "filters": [
    {
      "field": "action_taken_date",
      "operator": "BETWEEN",
      "value": ["2024-01-01", "2024-03-31"]
    }
  ],
  "validation_mode": "STRICT",
  "output_options": {
    "include_validation_report": true
  }
}
```

**Response:** `202 Accepted`
```json
{
  "data": {
    "execution_id": "export-exec-uuid-001",
    "export_id": "export-uuid-001",
    "status": "QUEUED",
    "queued_at": "2024-01-15T10:30:00Z"
  },
  "links": {
    "status": "/exports/executions/export-exec-uuid-001"
  }
}
```

---

### 31. Get Export Execution Status

Retrieves the status of an export execution.

**Endpoint:** `GET /exports/executions/{execution_id}`

**Response:** `200 OK`
```json
{
  "data": {
    "execution_id": "export-exec-uuid-001",
    "export_id": "export-uuid-001",
    "export_name": "HMDA Loan Application Register Export",
    "status": "COMPLETED",
    "progress_percentage": 100,
    "started_at": "2024-01-15T10:30:05Z",
    "completed_at": "2024-01-15T10:35:00Z",
    "duration_ms": 295000,
    "records_processed": 15678,
    "records_exported": 15650,
    "records_failed": 28,
    "validation_results": {
      "total_errors": 28,
      "total_warnings": 145,
      "error_summary": [
        {
          "error_code": "INVALID_LEI",
          "error_count": 15,
          "sample_records": ["LN-001", "LN-002"]
        }
      ]
    },
    "output": {
      "output_id": "export-output-uuid-001",
      "file_name": "hmda_lar_2024q1_20240115.txt",
      "file_size_bytes": 4567890,
      "download_url": "/exports/outputs/export-output-uuid-001/download"
    },
    "validation_report": {
      "output_id": "export-output-uuid-002",
      "file_name": "hmda_validation_report_20240115.xlsx",
      "download_url": "/exports/outputs/export-output-uuid-002/download"
    }
  }
}
```

---

### 32. Download Export File

Downloads an export file.

**Endpoint:** `GET /exports/outputs/{output_id}/download`

**Response:** `200 OK`
- Binary file stream with appropriate Content-Type

---

### 33. Create Export Schedule

Creates a scheduled export.

**Endpoint:** `POST /exports/schedules`

**Request Body:**
```json
{
  "schedule_name": "Monthly HMDA Export",
  "export_id": "export-uuid-001",
  "frequency": "MONTHLY",
  "day_of_month": [5],
  "run_time": "02:00:00",
  "timezone": "America/New_York",
  "date_range_type": "RELATIVE",
  "relative_range": "PREVIOUS_MONTH",
  "export_parameters": {
    "activity_year": 2024
  },
  "delivery_method": "SFTP",
  "delivery_config": {
    "server": "sftp.cfpb.gov",
    "port": 22,
    "username": "org_submitter",
    "credential_reference": "vault://sftp/cfpb_creds",
    "remote_path": "/submissions/hmda/"
  },
  "notify_on_success": true,
  "notify_on_failure": true,
  "notification_emails": ["compliance@example.com"]
}
```

**Response:** `201 Created`

---

## KPI APIs

### 34. List KPI Definitions

Lists available KPI definitions.

**Endpoint:** `GET /kpis`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| category | string | No | Filter by category |
| status | string | No | Filter by status |

**Response:** `200 OK`
```json
{
  "data": [
    {
      "kpi_id": "kpi-uuid-001",
      "kpi_code": "PULL_THROUGH_RATE",
      "kpi_name": "Pull-Through Rate",
      "kpi_description": "Percentage of applications that fund",
      "kpi_category": "EFFICIENCY",
      "calculation_type": "PERCENTAGE",
      "result_type": "PERCENTAGE",
      "target_value": 75.00,
      "target_direction": "HIGHER",
      "threshold_config": {
        "thresholds": [
          { "level": "RED", "max_value": 60 },
          { "level": "YELLOW", "max_value": 70 },
          { "level": "GREEN", "min_value": 70 }
        ]
      },
      "supports_drill_down": true,
      "status": "ACTIVE"
    }
  ]
}
```

---

### 35. Get KPI Current Value

Retrieves the current value of a KPI.

**Endpoint:** `GET /kpis/{kpi_id}/current`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| organization_id | UUID | No | Filter by organization |
| branch_id | UUID | No | Filter by branch |
| user_id | UUID | No | Filter by user |
| period | string | No | Time period (default: MTD) |

**Response:** `200 OK`
```json
{
  "data": {
    "kpi_id": "kpi-uuid-001",
    "kpi_code": "PULL_THROUGH_RATE",
    "kpi_name": "Pull-Through Rate",
    "period": "MTD",
    "period_start": "2024-01-01",
    "period_end": "2024-01-15",
    "current_value": 72.5,
    "formatted_value": "72.5%",
    "target_value": 75.0,
    "variance_from_target": -2.5,
    "threshold_level": "YELLOW",
    "previous_period_value": 68.2,
    "period_change": 4.3,
    "period_change_pct": 6.3,
    "year_over_year_value": 70.1,
    "yoy_change": 2.4,
    "trend": {
      "direction": "UP",
      "strength": 0.75,
      "periods": 6
    },
    "components": {
      "numerator": 145,
      "numerator_label": "Funded Loans",
      "denominator": 200,
      "denominator_label": "Total Applications"
    },
    "data_as_of": "2024-01-15T10:00:00Z"
  }
}
```

---

### 36. Get KPI History

Retrieves historical KPI values.

**Endpoint:** `GET /kpis/{kpi_id}/history`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| period | string | No | Aggregation period (DAILY, MONTHLY, etc.) |
| start_date | date | No | Start date |
| end_date | date | No | End date |
| organization_id | UUID | No | Filter by organization |

**Response:** `200 OK`
```json
{
  "data": {
    "kpi_id": "kpi-uuid-001",
    "kpi_code": "PULL_THROUGH_RATE",
    "period": "MONTHLY",
    "values": [
      {
        "period_date": "2024-01-01",
        "period_label": "January 2024",
        "value": 72.5,
        "target": 75.0,
        "threshold_level": "YELLOW"
      },
      {
        "period_date": "2023-12-01",
        "period_label": "December 2023",
        "value": 74.2,
        "target": 75.0,
        "threshold_level": "YELLOW"
      },
      {
        "period_date": "2023-11-01",
        "period_label": "November 2023",
        "value": 76.1,
        "target": 75.0,
        "threshold_level": "GREEN"
      }
    ],
    "statistics": {
      "min": 68.5,
      "max": 78.2,
      "average": 73.1,
      "std_deviation": 2.8
    }
  }
}
```

---

### 37. Get KPI Drill-Down

Retrieves drill-down data for a KPI.

**Endpoint:** `GET /kpis/{kpi_id}/drill-down`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| dimension | string | Yes | Drill-down dimension |
| period | string | No | Time period |
| limit | integer | No | Number of results |

**Response:** `200 OK`
```json
{
  "data": {
    "kpi_id": "kpi-uuid-001",
    "kpi_code": "PULL_THROUGH_RATE",
    "dimension": "LOAN_OFFICER",
    "period": "MTD",
    "breakdown": [
      {
        "dimension_id": "lo-uuid-001",
        "dimension_name": "John Smith",
        "value": 82.5,
        "target": 75.0,
        "variance": 7.5,
        "threshold_level": "GREEN",
        "record_count": 40
      },
      {
        "dimension_id": "lo-uuid-002",
        "dimension_name": "Jane Doe",
        "value": 68.2,
        "target": 75.0,
        "variance": -6.8,
        "threshold_level": "YELLOW",
        "record_count": 35
      }
    ],
    "total_records": 10
  }
}
```

---

### 38. Get KPI Scorecard

Retrieves a scorecard with multiple KPIs.

**Endpoint:** `GET /kpis/scorecard`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| scorecard_type | string | No | Type of scorecard |
| organization_id | UUID | No | Filter by organization |
| period | string | No | Time period |

**Response:** `200 OK`
```json
{
  "data": {
    "scorecard_type": "PRODUCTION",
    "period": "MTD",
    "overall_score": 78.5,
    "overall_grade": "B+",
    "kpis": [
      {
        "kpi_id": "kpi-uuid-001",
        "kpi_code": "PULL_THROUGH_RATE",
        "kpi_name": "Pull-Through Rate",
        "category": "EFFICIENCY",
        "weight": 0.25,
        "value": 72.5,
        "target": 75.0,
        "score": 72.5,
        "weighted_score": 18.125,
        "threshold_level": "YELLOW",
        "trend": "UP"
      },
      {
        "kpi_id": "kpi-uuid-002",
        "kpi_code": "AVG_CYCLE_TIME",
        "kpi_name": "Average Cycle Time",
        "category": "VELOCITY",
        "weight": 0.25,
        "value": 28,
        "target": 30,
        "score": 93.3,
        "weighted_score": 23.325,
        "threshold_level": "GREEN",
        "trend": "FLAT"
      }
    ]
  }
}
```

---

## SLA Tracking APIs

### 39. List SLA Definitions

Lists available SLA definitions.

**Endpoint:** `GET /slas`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| category | string | No | Filter by category |
| entity_type | string | No | Filter by entity type |
| status | string | No | Filter by status |

**Response:** `200 OK`
```json
{
  "data": [
    {
      "sla_id": "sla-uuid-001",
      "sla_code": "INITIAL_DISCLOSURE",
      "sla_name": "Initial Disclosure Delivery",
      "sla_description": "LE must be delivered within 3 business days of application",
      "sla_category": "DISCLOSURE",
      "sla_type": "DEADLINE",
      "measurement_type": "BUSINESS_DAYS",
      "target_value": 3,
      "warning_threshold": 2,
      "critical_threshold": 2.5,
      "applies_to_entity": "LOAN",
      "is_regulatory": true,
      "regulatory_requirement": "TRID",
      "status": "ACTIVE"
    }
  ]
}
```

---

### 40. Get SLA Tracking Summary

Retrieves SLA compliance summary.

**Endpoint:** `GET /slas/summary`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| organization_id | UUID | No | Filter by organization |
| branch_id | UUID | No | Filter by branch |
| start_date | date | No | Start date |
| end_date | date | No | End date |

**Response:** `200 OK`
```json
{
  "data": {
    "period": {
      "start_date": "2024-01-01",
      "end_date": "2024-01-15"
    },
    "overall_compliance_rate": 94.5,
    "total_tracked": 1250,
    "met": 1181,
    "breached": 45,
    "in_progress": 24,
    "by_category": [
      {
        "category": "DISCLOSURE",
        "compliance_rate": 98.2,
        "total": 450,
        "met": 442,
        "breached": 8
      },
      {
        "category": "PROCESSING",
        "compliance_rate": 92.1,
        "total": 380,
        "met": 350,
        "breached": 30
      }
    ],
    "at_risk": [
      {
        "tracking_id": "tracking-uuid-001",
        "sla_name": "Initial Disclosure Delivery",
        "entity_type": "LOAN",
        "entity_id": "loan-uuid-001",
        "loan_number": "LN-2024-001234",
        "due_timestamp": "2024-01-16T17:00:00Z",
        "hours_remaining": 6.5,
        "assigned_to": "processor-uuid-001"
      }
    ]
  }
}
```

---

### 41. Get SLA Tracking for Entity

Retrieves SLA tracking records for a specific entity.

**Endpoint:** `GET /slas/tracking`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| entity_type | string | Yes | Entity type (LOAN, TASK, etc.) |
| entity_id | UUID | Yes | Entity identifier |

**Response:** `200 OK`
```json
{
  "data": [
    {
      "tracking_id": "tracking-uuid-001",
      "sla_id": "sla-uuid-001",
      "sla_code": "INITIAL_DISCLOSURE",
      "sla_name": "Initial Disclosure Delivery",
      "entity_type": "LOAN",
      "entity_id": "loan-uuid-001",
      "sla_start_event": "APPLICATION_RECEIVED",
      "sla_start_timestamp": "2024-01-12T10:30:00Z",
      "sla_due_timestamp": "2024-01-17T17:00:00Z",
      "sla_end_event": "DISCLOSURE_DELIVERED",
      "sla_end_timestamp": "2024-01-14T14:30:00Z",
      "target_value": 3,
      "actual_value": 2.17,
      "variance": -0.83,
      "compliance_status": "MET",
      "threshold_level": "GREEN",
      "performance_score": 100,
      "assigned_user_id": "processor-uuid-001"
    }
  ]
}
```

---

### 42. Get At-Risk SLAs

Retrieves SLAs that are at risk of breach.

**Endpoint:** `GET /slas/at-risk`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| organization_id | UUID | No | Filter by organization |
| hours_remaining | integer | No | Filter by hours until due (default: 24) |

**Response:** `200 OK`
```json
{
  "data": [
    {
      "tracking_id": "tracking-uuid-002",
      "sla_id": "sla-uuid-001",
      "sla_name": "Initial Disclosure Delivery",
      "sla_category": "DISCLOSURE",
      "entity_type": "LOAN",
      "entity_id": "loan-uuid-002",
      "loan_number": "LN-2024-001235",
      "borrower_name": "John Smith",
      "sla_due_timestamp": "2024-01-16T17:00:00Z",
      "hours_remaining": 4.5,
      "compliance_status": "AT_RISK",
      "threshold_level": "YELLOW",
      "assigned_to": {
        "user_id": "processor-uuid-001",
        "user_name": "Jane Processor"
      },
      "escalation_level": 1,
      "recommended_actions": [
        "Contact borrower to collect missing documents",
        "Escalate to supervisor if not resolved within 2 hours"
      ]
    }
  ],
  "summary": {
    "total_at_risk": 12,
    "critical_count": 3,
    "warning_count": 9
  }
}
```

---

### 43. Get SLA Breach Report

Retrieves SLA breach details.

**Endpoint:** `GET /slas/breaches`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| start_date | date | No | Start date |
| end_date | date | No | End date |
| sla_id | UUID | No | Filter by SLA |
| organization_id | UUID | No | Filter by organization |

**Response:** `200 OK`
```json
{
  "data": [
    {
      "tracking_id": "tracking-uuid-003",
      "sla_id": "sla-uuid-002",
      "sla_name": "Underwriting Decision",
      "entity_type": "LOAN",
      "entity_id": "loan-uuid-003",
      "loan_number": "LN-2024-001200",
      "breach_timestamp": "2024-01-10T17:00:00Z",
      "target_value": 48,
      "actual_value": 72,
      "variance": 24,
      "variance_percentage": 50,
      "root_cause": "PENDING_DOCUMENTS",
      "notes": "Borrower delayed in providing tax returns",
      "assigned_to": "underwriter-uuid-001"
    }
  ],
  "summary": {
    "total_breaches": 45,
    "by_sla": [
      { "sla_name": "Underwriting Decision", "count": 20 },
      { "sla_name": "Condition Clearing", "count": 15 }
    ],
    "by_root_cause": [
      { "cause": "PENDING_DOCUMENTS", "count": 25 },
      { "cause": "VOLUME_OVERLOAD", "count": 12 }
    ]
  }
}
```

---

## Saved Filter APIs

### 44. List Saved Filters

Lists saved filters for the current user.

**Endpoint:** `GET /filters`

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| scope | string | No | Filter scope |
| entity_type | string | No | Entity type |

**Response:** `200 OK`
```json
{
  "data": [
    {
      "filter_id": "filter-uuid-001",
      "filter_name": "My Pipeline - Processing",
      "filter_description": "My loans currently in processing",
      "filter_scope": "REPORT",
      "scope_entity_type": "PIPELINE_REPORT",
      "filter_criteria": {
        "conditions": [
          {
            "field": "status",
            "operator": "IN",
            "value": ["PROCESSING"]
          },
          {
            "field": "loan_officer_id",
            "operator": "EQUALS",
            "value": "{{current_user_id}}"
          }
        ]
      },
      "is_default": true,
      "is_shared": false,
      "usage_count": 45
    }
  ]
}
```

---

### 45. Create Saved Filter

Creates a new saved filter.

**Endpoint:** `POST /filters`

**Request Body:**
```json
{
  "filter_name": "High Value Loans",
  "filter_description": "Loans over $500,000",
  "filter_scope": "GLOBAL",
  "filter_criteria": {
    "conditions": [
      {
        "field": "loan_amount",
        "operator": "GREATER_THAN",
        "value": 500000
      }
    ]
  },
  "visibility": "TEAM",
  "is_quick_filter": true
}
```

**Response:** `201 Created`

---

### 46. Update Saved Filter

Updates an existing saved filter.

**Endpoint:** `PUT /filters/{filter_id}`

**Request Body:**
```json
{
  "filter_name": "Updated Filter Name",
  "is_default": true
}
```

**Response:** `200 OK`

---

### 47. Delete Saved Filter

Deletes a saved filter.

**Endpoint:** `DELETE /filters/{filter_id}`

**Response:** `204 No Content`

---

## Subscription APIs

### 48. List Report Subscriptions

Lists user's report subscriptions.

**Endpoint:** `GET /subscriptions`

**Response:** `200 OK`
```json
{
  "data": [
    {
      "subscription_id": "sub-uuid-001",
      "schedule_id": "schedule-uuid-001",
      "report_name": "Daily Pipeline Report",
      "frequency": "DAILY",
      "next_delivery": "2024-01-16T06:00:00Z",
      "delivery_type": "EMAIL",
      "format_preference": "PDF",
      "status": "ACTIVE"
    }
  ]
}
```

---

### 49. Subscribe to Report

Subscribes to a scheduled report.

**Endpoint:** `POST /subscriptions`

**Request Body:**
```json
{
  "schedule_id": "schedule-uuid-002",
  "subscription_type": "EMAIL",
  "format_preference": "EXCEL",
  "include_summary": true
}
```

**Response:** `201 Created`

---

### 50. Unsubscribe from Report

Unsubscribes from a scheduled report.

**Endpoint:** `DELETE /subscriptions/{subscription_id}`

**Response:** `204 No Content`

---

## Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| REPORT_NOT_FOUND | 404 | Report definition not found |
| DASHBOARD_NOT_FOUND | 404 | Dashboard not found |
| EXECUTION_NOT_FOUND | 404 | Report execution not found |
| INVALID_PARAMETERS | 400 | Invalid report parameters |
| PERMISSION_DENIED | 403 | Insufficient permissions |
| EXECUTION_TIMEOUT | 408 | Report execution timed out |
| EXECUTION_FAILED | 500 | Report execution failed |
| EXPORT_VALIDATION_FAILED | 422 | Export validation failed |
| SCHEDULE_CONFLICT | 409 | Schedule timing conflict |
| QUOTA_EXCEEDED | 429 | Execution quota exceeded |

---

## Rate Limits

| Endpoint Category | Rate Limit | Window |
|-------------------|------------|--------|
| Dashboard Read | 100 | 1 minute |
| Report Execute (Sync) | 10 | 1 minute |
| Report Execute (Async) | 50 | 1 hour |
| Export Execute | 20 | 1 hour |
| KPI Read | 200 | 1 minute |

---

## Webhook Events

The reporting module publishes the following events:

| Event | Description |
|-------|-------------|
| report.execution.completed | Report execution completed |
| report.execution.failed | Report execution failed |
| export.execution.completed | Export completed |
| export.execution.failed | Export failed |
| sla.breach.occurred | SLA breach detected |
| sla.at_risk.detected | SLA at risk of breach |
| schedule.execution.failed | Scheduled job failed |

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-01-15 | API Team | Initial API contract |
| 1.1 | 2024-02-01 | API Team | Added KPI drill-down endpoints |
| 1.2 | 2024-02-15 | API Team | Added custom report builder APIs |
