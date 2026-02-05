# Module 09: Communication Hub - Business Rules

## Overview

This document defines the business rules governing the Communication Hub module, including notification triggers, channel routing, message retention, task management, and webhook delivery policies.

---

## Table of Contents

1. [Notification Trigger Rules](#1-notification-trigger-rules)
2. [Template Variable Mapping](#2-template-variable-mapping)
3. [Channel Preference Rules](#3-channel-preference-rules)
4. [Quiet Hours Rules](#4-quiet-hours-rules)
5. [Frequency Capping Rules](#5-frequency-capping-rules)
6. [Message Retention Rules](#6-message-retention-rules)
7. [Task SLA Rules](#7-task-sla-rules)
8. [Escalation Rules](#8-escalation-rules)
9. [Webhook Retry Policies](#9-webhook-retry-policies)
10. [Secure Messaging Rules](#10-secure-messaging-rules)

---

## 1. Notification Trigger Rules

### 1.1 Automatic Notification Triggers

| Event | Template Code | Recipients | Channels | Priority |
|-------|--------------|------------|----------|----------|
| Loan Created | LOAN_CREATED | Borrower, LO | email, in_app | normal |
| Loan Submitted | LOAN_SUBMITTED | Borrower | email, sms, push | high |
| Status Change | LOAN_STATUS_CHANGE | Borrower, LO | email, sms, push, in_app | normal |
| Document Requested | DOCUMENT_REQUEST | Borrower | email, sms, push | high |
| Document Uploaded | DOCUMENT_UPLOADED | LO, Processor | in_app, push | normal |
| Document Verified | DOCUMENT_VERIFIED | Borrower | email, in_app | normal |
| Document Rejected | DOCUMENT_REJECTED | Borrower | email, sms, push | high |
| Condition Added | CONDITION_ADDED | Borrower, LO | email, in_app | normal |
| Condition Cleared | CONDITION_CLEARED | Borrower | email, in_app | normal |
| Approval Required | APPROVAL_NEEDED | Approver | email, push, in_app | high |
| Loan Approved | LOAN_APPROVED | Borrower, LO | email, sms, push | high |
| Loan Denied | LOAN_DENIED | Borrower, LO | email | high |
| Clear to Close | CLEAR_TO_CLOSE | Borrower, LO, Closer | email, sms | high |
| Closing Scheduled | CLOSING_SCHEDULED | Borrower | email, sms | high |
| Loan Funded | LOAN_FUNDED | Borrower | email, sms | high |
| Task Assigned | TASK_ASSIGNED | Assignee | email, push, in_app | normal |
| Task Due Soon | TASK_DUE_REMINDER | Assignee | push, in_app | high |
| Task Overdue | TASK_OVERDUE | Assignee, Manager | email, push | critical |
| New Message | NEW_MESSAGE | Thread Participants | email, push, in_app | normal |
| Disclosure Ready | DISCLOSURE_READY | Borrower | email, sms | high |

### 1.2 Trigger Conditions

```yaml
loan.status_changed:
  conditions:
    - previous_status != new_status
    - loan.is_active = true
  suppress_if:
    - new_status in ['archived', 'test']
    - triggered_by_system_migration = true
  cooldown:
    same_loan: 5 minutes
    same_status: 24 hours

document.requested:
  conditions:
    - document_request.status = 'pending'
    - borrower.notifications_enabled = true
  aggregate:
    window: 15 minutes
    group_by: [loan_application_id, borrower_id]
    max_batch_size: 10
  suppress_if:
    - existing_pending_request_for_same_document = true

task.assigned:
  conditions:
    - assignment.status = 'active'
    - assignee.is_active = true
  delay:
    duration: 30 seconds
    cancel_if: assignment.cancelled_within_delay = true
```

### 1.3 Recipient Determination Rules

```yaml
recipient_rules:
  borrower:
    primary: loan.primary_borrower
    fallback: loan.co_borrower if primary.notifications_disabled

  loan_officer:
    primary: loan.assigned_loan_officer
    fallback: loan.loan_officer_team.on_duty_member
    escalate_to: loan.branch_manager if unavailable > 4 hours

  processor:
    primary: loan.assigned_processor
    fallback: processing_queue.next_available

  underwriter:
    primary: loan.assigned_underwriter
    fallback: underwriting_queue.next_available

  approver:
    determine_by: approval_matrix
    rules:
      - loan_amount < 500000: senior_underwriter
      - loan_amount >= 500000 AND < 1000000: underwriting_manager
      - loan_amount >= 1000000: chief_underwriter
      - exception_required: designated_exception_approver
```

### 1.4 Notification Suppression Rules

```yaml
suppression_rules:
  global:
    - user.do_not_contact = true
    - user.account_status = 'suspended'
    - loan.status = 'test'

  channel_specific:
    email:
      - email in suppression_list (hard_bounce)
      - unsubscribed_from_category
      - email_consent_withdrawn
    sms:
      - phone in suppression_list (opt_out)
      - sms_consent_not_granted
      - phone_type = 'landline'
    push:
      - no_valid_device_tokens
      - push_notifications_disabled

  deduplication:
    window: 5 minutes
    key: [template_code, recipient_id, loan_application_id]

  rate_limiting:
    per_recipient:
      email: 20/hour, 50/day
      sms: 10/hour, 20/day
      push: 30/hour, 100/day
```

---

## 2. Template Variable Mapping

### 2.1 Standard Variable Sources

| Variable | Source | Transform |
|----------|--------|-----------|
| `{{borrower_name}}` | borrower.full_name | Title case |
| `{{borrower_first_name}}` | borrower.first_name | Title case |
| `{{loan_number}}` | loan_application.loan_number | None |
| `{{loan_amount}}` | loan_application.loan_amount | Currency format |
| `{{property_address}}` | property.full_address | None |
| `{{property_city}}` | property.city | Title case |
| `{{loan_officer_name}}` | loan_officer.full_name | Title case |
| `{{loan_officer_phone}}` | loan_officer.phone | Phone format |
| `{{loan_officer_email}}` | loan_officer.email | Lowercase |
| `{{company_name}}` | organization.name | None |
| `{{support_phone}}` | organization.support_phone | Phone format |
| `{{support_email}}` | organization.support_email | Lowercase |
| `{{portal_url}}` | organization.portal_url | None |
| `{{current_status}}` | loan_application.status | Status label |
| `{{closing_date}}` | loan_application.closing_date | Date format |

### 2.2 Dynamic Variable Resolution

```yaml
variable_resolution:
  order:
    1: explicit_variables (passed in request)
    2: loan_context_variables
    3: user_context_variables
    4: organization_defaults
    5: system_defaults

  loan_context:
    auto_resolve:
      - borrower_name
      - co_borrower_name
      - loan_number
      - property_address
      - loan_amount
      - loan_type
      - current_status
      - loan_officer_*
      - processor_*

  transforms:
    currency:
      format: "$#,##0.00"
      locale: en-US
    date:
      format: "MMMM D, YYYY"
      timezone: recipient.timezone OR America/New_York
    phone:
      format: "(###) ###-####"
    percentage:
      format: "#.###%"
      decimals: 3
```

### 2.3 Conditional Content Rules

```yaml
conditional_content:
  loan_type_variations:
    conventional:
      disclosure_text: "Standard conventional loan disclosures apply"
    fha:
      disclosure_text: "FHA loan requires mortgage insurance premium"
      additional_section: fha_mip_disclosure
    va:
      disclosure_text: "VA funding fee may apply"
      additional_section: va_benefits_info

  status_specific_cta:
    application:
      cta_text: "Complete Your Application"
      cta_url: "{{portal_url}}/application/{{loan_id}}"
    document_collection:
      cta_text: "Upload Documents"
      cta_url: "{{portal_url}}/documents/{{loan_id}}"
    closing:
      cta_text: "Review Closing Documents"
      cta_url: "{{portal_url}}/closing/{{loan_id}}"
```

---

## 3. Channel Preference Rules

### 3.1 Channel Selection Matrix

```yaml
channel_selection:
  priority_critical:
    channels: [email, sms, push, in_app]
    required_channels: [email]
    delay_between_channels: 0
    respect_quiet_hours: false

  priority_high:
    channels: [email, sms, push, in_app]
    required_channels: [email OR sms]
    delay_between_channels: 0
    respect_quiet_hours: false

  priority_normal:
    channels: based_on_preference
    required_channels: [in_app]
    delay_between_channels: 0
    respect_quiet_hours: true

  priority_low:
    channels: [email, in_app]
    required_channels: []
    can_be_batched: true
    respect_quiet_hours: true
```

### 3.2 Channel Fallback Rules

```yaml
channel_fallback:
  email:
    on_bounce_soft:
      retry_after: 4 hours
      max_retries: 3
      fallback_to: null
    on_bounce_hard:
      suppress: permanent
      fallback_to: sms if available
      notify: admin

  sms:
    on_undelivered:
      retry_after: 30 minutes
      max_retries: 2
      fallback_to: email
    on_invalid_number:
      suppress: permanent
      fallback_to: email

  push:
    on_invalid_token:
      remove_token: true
      fallback_to: email
    on_unregistered:
      remove_token: true
      fallback_to: in_app
```

### 3.3 Category-Channel Defaults

```yaml
category_channel_defaults:
  loan_status:
    default: [email, push, in_app]
    borrower_configurable: true

  document_request:
    default: [email, sms, push]
    borrower_configurable: [sms]
    force: [email]

  task_assignment:
    default: [email, push, in_app]
    internal_users_only: true

  marketing:
    default: [email]
    requires_consent: true
    borrower_configurable: true

  compliance:
    default: [email]
    borrower_configurable: false
    force: [email]
    track_delivery: required

  secure_message:
    default: [email, push, in_app]
    borrower_configurable: [email, push]
```

---

## 4. Quiet Hours Rules

### 4.1 Quiet Hours Configuration

```yaml
quiet_hours:
  default_settings:
    enabled: false
    start: "22:00"
    end: "08:00"
    timezone: recipient.timezone OR America/New_York
    days: [0, 1, 2, 3, 4, 5, 6]  # All days

  behavior:
    during_quiet_hours:
      critical: send_immediately
      high: send_immediately
      normal: queue_until_end
      low: queue_until_end

    queue_behavior:
      max_queue_time: 12 hours
      batch_queued: true
      send_at: quiet_hours_end + 5 minutes

  channel_specific:
    sms:
      always_respect: true
      hard_limit_start: "21:00"
      hard_limit_end: "09:00"
    push:
      respect_device_settings: true
    email:
      always_send: true  # Email can be read anytime
    in_app:
      always_send: true  # User controls when they open app
```

### 4.2 Holiday Rules

```yaml
holiday_handling:
  federal_holidays:
    - new_years_day
    - mlk_day
    - presidents_day
    - memorial_day
    - independence_day
    - labor_day
    - columbus_day
    - veterans_day
    - thanksgiving
    - christmas

  behavior:
    marketing:
      suppress: true
    transactional:
      send: normal
    task_reminders:
      skip_day: true
      next_reminder: next_business_day
```

---

## 5. Frequency Capping Rules

### 5.1 Per-Recipient Caps

```yaml
frequency_caps:
  per_recipient:
    email:
      max_per_hour: 10
      max_per_day: 30
      max_per_week: 100
      exclude_categories: [compliance, security]

    sms:
      max_per_hour: 5
      max_per_day: 15
      max_per_week: 50
      exclude_categories: [compliance, security]

    push:
      max_per_hour: 10
      max_per_day: 50
      exclude_categories: []

    in_app:
      max_per_hour: 20
      max_per_day: 100
      exclude_categories: []

  per_loan:
    status_change:
      max_per_day: 5
      consolidate_if_exceeded: true
    document_request:
      max_per_day: 3
      aggregate_if_exceeded: true
```

### 5.2 Template-Specific Caps

```yaml
template_caps:
  TASK_DUE_REMINDER:
    max_per_task: 3
    min_interval: 4 hours

  DOCUMENT_REQUEST:
    max_per_loan_per_day: 2
    aggregate_multiple: true

  LOAN_STATUS_CHANGE:
    cooldown_same_status: 24 hours
    max_per_loan_per_day: 5

  MARKETING_PROMO:
    max_per_recipient_per_week: 2
    max_per_recipient_per_month: 5
```

### 5.3 Aggregation Rules

```yaml
aggregation:
  document_request:
    window: 15 minutes
    group_by: [loan_application_id, recipient_id]
    template_for_batch: DOCUMENT_REQUEST_BATCH
    max_items_in_batch: 10

  task_assignment:
    window: 5 minutes
    group_by: [assignee_id]
    template_for_batch: TASK_ASSIGNMENT_BATCH
    max_items_in_batch: 5

  in_app_notifications:
    group_by: [category, entity_type]
    collapse_similar: true
    show_count: true
```

---

## 6. Message Retention Rules

### 6.1 Notification Retention

```yaml
notification_retention:
  default: 7 years

  by_category:
    transactional:
      retention: 7 years
      archive_after: 1 year
      storage: cold_after_archive

    compliance:
      retention: 10 years
      archive_after: 2 years
      immutable: true

    marketing:
      retention: 3 years
      archive_after: 6 months

    system:
      retention: 1 year
      archive_after: 90 days

  content_storage:
    email_body:
      store_full: 90 days
      store_hash_only: after_90_days
    sms_body:
      store_full: 7 years
    attachments:
      store_full: 7 years
      separate_storage: true
```

### 6.2 Secure Message Retention

```yaml
message_retention:
  threads:
    active:
      retention: indefinite
      auto_close_after_inactivity: 90 days
    closed:
      retention: 7 years
      archive_after: 1 year
    with_loan_context:
      retention: matches loan retention (7 years)

  messages:
    retention: matches thread retention

  attachments:
    retention: matches thread retention
    virus_quarantine:
      retention: 30 days then delete

  read_receipts:
    retention: 1 year
    anonymize_after: 90 days
```

### 6.3 Task Retention

```yaml
task_retention:
  completed_tasks:
    retention: 7 years
    archive_after: 6 months
    with_loan_context: matches loan retention

  cancelled_tasks:
    retention: 2 years
    archive_after: 90 days

  task_comments:
    retention: matches task retention

  task_attachments:
    retention: matches task retention
```

---

## 7. Task SLA Rules

### 7.1 SLA Definitions

```yaml
sla_definitions:
  document_review:
    standard:
      target_hours: 24
      warning_threshold: 20  # hours remaining
      critical_threshold: 4
    expedited:
      target_hours: 8
      warning_threshold: 6
      critical_threshold: 2

  underwriting_review:
    standard:
      target_hours: 48
      warning_threshold: 40
      critical_threshold: 8
    complex:
      target_hours: 72
      warning_threshold: 60
      critical_threshold: 16

  condition_clearing:
    target_hours: 24
    warning_threshold: 20
    critical_threshold: 4

  approval_decision:
    standard:
      target_hours: 4
      warning_threshold: 3
      critical_threshold: 1
    exception:
      target_hours: 8
      warning_threshold: 6
      critical_threshold: 2

  disclosure_preparation:
    initial_disclosure:
      target_hours: 24  # Regulatory requirement
      warning_threshold: 20
      critical_threshold: 4
    closing_disclosure:
      target_hours: 72  # 3 business days before closing
      warning_threshold: 48
      critical_threshold: 24
```

### 7.2 SLA Calculation Rules

```yaml
sla_calculation:
  business_hours:
    start: "09:00"
    end: "18:00"
    timezone: organization.timezone
    exclude_weekends: true
    exclude_holidays: true

  pause_conditions:
    - task.status = 'on_hold'
    - task.blocked_by_external = true
    - awaiting_borrower_response = true

  restart_conditions:
    - blocking_condition_resolved
    - borrower_responded
    - hold_released

  sla_breach_handling:
    on_warning:
      notify: [assignee, manager]
      escalation_level: 0
    on_breach:
      notify: [assignee, manager, director]
      escalation_level: 1
      auto_reassign: optional
    on_critical_breach:
      notify: [all_stakeholders, executive]
      escalation_level: 2
      require_justification: true
```

### 7.3 SLA Reporting

```yaml
sla_reporting:
  metrics:
    - sla_compliance_rate
    - average_completion_time
    - breach_count
    - near_miss_count

  aggregation:
    by: [user, team, task_type, loan_type, time_period]

  thresholds:
    acceptable_compliance: >= 95%
    warning_compliance: 90-95%
    critical_compliance: < 90%
```

---

## 8. Escalation Rules

### 8.1 Task Escalation Matrix

```yaml
escalation_matrix:
  level_0:  # Warning
    trigger:
      - sla_warning_threshold_reached
      - high_priority_unacknowledged > 1 hour
    actions:
      - notify_assignee (reminder)
      - notify_team_lead

  level_1:  # First escalation
    trigger:
      - sla_breached
      - critical_priority_unacknowledged > 30 minutes
      - reassignment_requested
    actions:
      - notify_manager
      - add_to_escalation_queue
      - increase_priority_if_not_critical

  level_2:  # Management escalation
    trigger:
      - sla_breached > 2x target
      - level_1_unresolved > 4 hours
      - customer_complaint
    actions:
      - notify_director
      - require_action_plan
      - add_to_executive_dashboard

  level_3:  # Executive escalation
    trigger:
      - sla_breached > 3x target
      - compliance_risk_identified
      - level_2_unresolved > 24 hours
    actions:
      - notify_executive
      - create_incident_report
      - trigger_root_cause_analysis
```

### 8.2 Automatic Reassignment Rules

```yaml
auto_reassignment:
  conditions:
    - assignee.out_of_office = true AND task.due_within < 24 hours
    - assignee.workload_score > threshold
    - sla_breached AND escalation_level >= 1

  assignment_logic:
    priority_order:
      1: backup_assignee if configured
      2: team_member with lowest workload
      3: team_lead
      4: queue for manual assignment

  restrictions:
    max_auto_reassignments: 2
    require_human_approval_after: 2
    preserve_audit_trail: true
```

### 8.3 Message Thread Escalation

```yaml
thread_escalation:
  trigger_conditions:
    - no_response_in: 24 hours
    - borrower_marked_urgent: true
    - keyword_detected: [urgent, complaint, escalate, manager]

  actions:
    - add_supervisor_to_thread
    - increase_thread_priority
    - create_follow_up_task
    - send_escalation_notification
```

---

## 9. Webhook Retry Policies

### 9.1 Retry Configuration

```yaml
retry_policy:
  default:
    max_attempts: 5
    backoff_type: exponential
    initial_delay_seconds: 60
    max_delay_seconds: 7200  # 2 hours
    backoff_multiplier: 2
    jitter: true
    jitter_factor: 0.1

  retry_intervals:
    attempt_1: 1 minute
    attempt_2: 5 minutes
    attempt_3: 15 minutes
    attempt_4: 1 hour
    attempt_5: 2 hours

  by_error_type:
    timeout:
      max_attempts: 5
      increase_timeout: true
    connection_error:
      max_attempts: 5
      standard_backoff: true
    http_5xx:
      max_attempts: 5
      standard_backoff: true
    http_429:  # Rate limited
      max_attempts: 10
      use_retry_after_header: true
      fallback_delay: 60 seconds
    http_4xx:  # Client error (except 429)
      max_attempts: 1
      fail_immediately: true
```

### 9.2 Circuit Breaker Rules

```yaml
circuit_breaker:
  configuration:
    failure_threshold: 10  # Consecutive failures
    success_threshold: 3   # Successes to close
    half_open_max_calls: 5
    open_duration_seconds: 300  # 5 minutes

  states:
    closed:
      behavior: normal_operation
      track_failures: true
    open:
      behavior: reject_immediately
      queue_events: true
      max_queue_size: 1000
      queue_ttl_hours: 24
    half_open:
      behavior: limited_testing
      on_success: transition_to_closed
      on_failure: transition_to_open

  notifications:
    on_open:
      notify: [webhook_owner, admin]
      alert_type: warning
    on_extended_open:
      trigger_after: 1 hour
      notify: [webhook_owner, admin, support]
      alert_type: critical
```

### 9.3 Dead Letter Queue

```yaml
dead_letter_queue:
  conditions:
    - max_retries_exhausted
    - circuit_breaker_timeout > 24 hours
    - endpoint_disabled

  behavior:
    store_events: true
    retention_days: 30
    max_size_per_endpoint: 10000

  recovery:
    manual_retry: available
    bulk_replay: available
    export_format: [json, csv]

  alerting:
    threshold: 100 events
    notify: [webhook_owner, admin]
```

### 9.4 Webhook Event Ordering

```yaml
event_ordering:
  guarantees:
    order: best_effort  # Not strictly ordered
    deduplication: by idempotency_key
    at_least_once: true

  ordering_hints:
    include_timestamp: true
    include_sequence: per_entity

  receiver_recommendations:
    - implement_idempotency
    - handle_out_of_order
    - use_timestamp_for_ordering
```

---

## 10. Secure Messaging Rules

### 10.1 Thread Access Control

```yaml
thread_access:
  visibility_rules:
    participant: full_access
    observer: read_only
    cc: read_only, no_notifications_default
    removed: no_access

  permissions:
    owner:
      - read_messages
      - send_messages
      - add_participants
      - remove_participants (except owner)
      - close_thread
      - reopen_thread

    moderator:
      - read_messages
      - send_messages
      - add_participants
      - remove_participants (except owner/moderator)

    participant:
      - read_messages
      - send_messages
      - add_attachments

    observer:
      - read_messages

  context_based_access:
    loan_assigned_users:
      auto_access: participant
      include: [loan_officer, processor, underwriter, closer]
    borrower_access:
      loan_related_threads: full_participant
      restrict_internal_threads: true
```

### 10.2 Message Content Rules

```yaml
content_rules:
  validation:
    max_message_length: 10000 characters
    max_subject_length: 255 characters
    allowed_formats: [plain, markdown]
    html_allowed: false  # Sanitize if received

  attachments:
    max_size_per_file: 25 MB
    max_files_per_message: 10
    max_total_size_per_message: 50 MB
    allowed_types:
      - application/pdf
      - image/jpeg
      - image/png
      - application/msword
      - application/vnd.openxmlformats-officedocument.wordprocessingml.document
      - application/vnd.ms-excel
      - application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
    virus_scan: required

  pii_handling:
    scan_for_pii: true
    detected_pii_actions:
      ssn: flag_for_review
      account_number: flag_for_review
      credit_card: block_send
    mask_in_notifications: true
```

### 10.3 Thread Lifecycle Rules

```yaml
thread_lifecycle:
  auto_close:
    enabled: true
    inactivity_period: 90 days
    warning_before_close: 7 days
    warning_notification: true

  reopen:
    allowed: true
    reopen_window: 30 days after close
    require_reason: false

  archive:
    auto_archive_closed: 30 days after close
    archived_behavior:
      visible: true
      searchable: true
      editable: false

  deletion:
    soft_delete: true
    hard_delete: admin_only
    retain_audit_trail: true
```

### 10.4 Notification Rules for Messages

```yaml
message_notifications:
  new_message:
    notify: all_participants except sender
    channels: based_on_preference
    aggregate_window: 5 minutes

  mention:
    notify: mentioned_user
    priority: high
    bypass_mute: true

  thread_added:
    notify: added_participant
    include_context: true
    show_history_option: true

  reply_to_my_message:
    notify: original_sender
    if_preference: enabled

  muting:
    respect_mute: true
    mute_duration_options: [1 hour, 8 hours, 24 hours, 1 week, forever]
    unmute_on_mention: configurable
```

---

## Business Rule Validation

### Validation on Notification Send

```yaml
pre_send_validation:
  required_checks:
    - template_exists_and_active
    - recipient_has_valid_contact
    - not_in_suppression_list
    - consent_valid (if required)
    - within_frequency_caps
    - variables_resolved

  warnings:
    - approaching_frequency_cap
    - quiet_hours_delayed
    - fallback_channel_used

  failures:
    - missing_required_variable
    - invalid_recipient
    - suppressed_contact
    - consent_not_granted
```

### Validation on Task Create

```yaml
task_validation:
  required_fields:
    - title
    - task_type
    - at_least_one_assignment

  business_rules:
    - due_date >= today
    - sla_deadline >= due_date (if both set)
    - assignee_has_permission_for_task_type
    - parent_task_exists (if subtask)
    - no_circular_dependencies
```

### Validation on Webhook Register

```yaml
webhook_validation:
  url_validation:
    - valid_url_format
    - https_required (production)
    - not_localhost (production)
    - dns_resolvable

  event_validation:
    - at_least_one_event
    - events_exist

  test_delivery:
    - recommended_before_activation
    - timeout: 30 seconds
```

---

## Audit and Compliance

### Audit Events

```yaml
audit_events:
  notifications:
    - notification_sent
    - notification_delivered
    - notification_failed
    - notification_opened
    - notification_clicked
    - unsubscribe_processed

  messages:
    - thread_created
    - message_sent
    - message_edited
    - message_deleted
    - participant_added
    - participant_removed

  tasks:
    - task_created
    - task_assigned
    - task_status_changed
    - task_escalated
    - task_completed
    - sla_breached

  webhooks:
    - endpoint_created
    - endpoint_updated
    - endpoint_deleted
    - delivery_attempted
    - delivery_failed
    - circuit_breaker_opened
```

### Compliance Requirements

```yaml
compliance:
  can_spam:
    applicable_to: marketing
    requirements:
      - unsubscribe_link_required
      - physical_address_required
      - honor_opt_out_within: 10 business days

  tcpa:
    applicable_to: sms, voice
    requirements:
      - express_written_consent
      - time_restrictions: [8am-9pm recipient local]
      - opt_out_mechanism

  tila_respa:
    applicable_to: disclosures
    requirements:
      - delivery_tracking
      - timing_compliance
      - content_accuracy

  gramm_leach_bliley:
    applicable_to: all
    requirements:
      - npi_protection
      - secure_transmission
      - access_controls
```
