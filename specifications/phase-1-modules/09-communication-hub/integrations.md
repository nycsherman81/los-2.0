# Module 09: Communication Hub - Integrations

## Overview

This document details the external service integrations for the Communication Hub module, including email providers (SendGrid/SES), SMS provider (Twilio), push notification services (Firebase/APNs), and the internal event system.

---

## Table of Contents

1. [SendGrid Integration](#1-sendgrid-integration)
2. [Amazon SES Integration](#2-amazon-ses-integration)
3. [Twilio Integration](#3-twilio-integration)
4. [Firebase Cloud Messaging](#4-firebase-cloud-messaging)
5. [Apple Push Notification Service](#5-apple-push-notification-service)
6. [Events Consumed](#6-events-consumed)
7. [Events Published](#7-events-published)
8. [Integration Architecture](#8-integration-architecture)

---

## 1. SendGrid Integration

### 1.1 Configuration

```yaml
sendgrid:
  base_url: https://api.sendgrid.com/v3
  api_version: v3

  authentication:
    type: api_key
    header: Authorization
    format: "Bearer {{api_key}}"

  environments:
    production:
      api_key: ${SENDGRID_API_KEY_PROD}
      sending_domain: notifications.loanorigination.com
      ip_pool: production-pool
    staging:
      api_key: ${SENDGRID_API_KEY_STAGING}
      sending_domain: staging.notifications.loanorigination.com
      ip_pool: shared
    development:
      api_key: ${SENDGRID_API_KEY_DEV}
      sandbox_mode: true

  rate_limits:
    requests_per_second: 100
    emails_per_day: 100000

  features:
    click_tracking: true
    open_tracking: true
    subscription_tracking: false  # Handled internally
    ganalytics: false
```

### 1.2 Send Email API

**Endpoint:** `POST /mail/send`

**Request Mapping:**

```json
{
  "personalizations": [
    {
      "to": [
        {
          "email": "{{recipient.email}}",
          "name": "{{recipient.name}}"
        }
      ],
      "cc": "{{cc_recipients}}",
      "bcc": "{{bcc_recipients}}",
      "subject": "{{rendered_subject}}",
      "dynamic_template_data": "{{variables}}",
      "custom_args": {
        "notification_id": "{{notification.id}}",
        "loan_application_id": "{{context.loan_application_id}}",
        "environment": "{{environment}}"
      }
    }
  ],
  "from": {
    "email": "{{sender.email}}",
    "name": "{{sender.name}}"
  },
  "reply_to": {
    "email": "{{reply_to.email}}",
    "name": "{{reply_to.name}}"
  },
  "subject": "{{rendered_subject}}",
  "content": [
    {
      "type": "text/plain",
      "value": "{{rendered_body_text}}"
    },
    {
      "type": "text/html",
      "value": "{{rendered_body_html}}"
    }
  ],
  "attachments": [
    {
      "content": "{{base64_encoded_content}}",
      "type": "{{mime_type}}",
      "filename": "{{filename}}",
      "disposition": "attachment"
    }
  ],
  "categories": ["{{template_category}}", "{{loan_type}}"],
  "headers": {
    "X-LOS-Notification-ID": "{{notification.id}}",
    "X-LOS-Loan-ID": "{{context.loan_application_id}}"
  },
  "mail_settings": {
    "sandbox_mode": {
      "enable": "{{is_sandbox}}"
    }
  },
  "tracking_settings": {
    "click_tracking": {
      "enable": true,
      "enable_text": false
    },
    "open_tracking": {
      "enable": true,
      "substitution_tag": "%open_tracking%"
    }
  },
  "asm": {
    "group_id": "{{unsubscribe_group_id}}",
    "groups_to_display": [123, 456]
  }
}
```

**Response Handling:**

```yaml
success_responses:
  202:
    action: mark_as_sent
    extract:
      - x-message-id -> provider_message_id
    log: email_accepted

error_responses:
  400:
    action: fail_notification
    log: invalid_request
    retry: false
  401:
    action: alert_admin
    log: authentication_failed
    retry: false
  403:
    action: check_account_status
    log: forbidden
    retry: false
  413:
    action: split_and_retry
    log: payload_too_large
    retry: true
  429:
    action: backoff_and_retry
    log: rate_limited
    retry: true
    use_retry_after: true
  500:
    action: retry_with_backoff
    log: server_error
    retry: true
  503:
    action: retry_with_backoff
    log: service_unavailable
    retry: true
```

### 1.3 Webhook Events

**Webhook Endpoint:** `POST /api/v1/integrations/sendgrid/webhooks`

**Event Types:**

```yaml
sendgrid_events:
  processed:
    description: Message received by SendGrid
    internal_status: sent

  dropped:
    description: Message not sent (suppression list, invalid)
    internal_status: failed
    extract_reason: true
    update_suppression_list: true

  delivered:
    description: Message delivered to recipient server
    internal_status: delivered

  deferred:
    description: Temporary delivery failure
    internal_status: sent
    track_attempts: true

  bounce:
    description: Permanent delivery failure
    internal_status: bounced
    extract_bounce_type: true
    update_suppression_list: true
    bounce_types:
      - hard: permanent_suppression
      - soft: temporary_suppression_4_hours
      - block: investigate

  open:
    description: Recipient opened email
    internal_status: opened
    increment_counter: true
    track_first_open: true

  click:
    description: Recipient clicked link
    internal_status: clicked
    extract_url: true
    track_all_clicks: true

  spamreport:
    description: Recipient marked as spam
    internal_status: complained
    update_suppression_list: permanent
    notify_admin: true

  unsubscribe:
    description: Recipient unsubscribed
    internal_status: unsubscribed
    update_preferences: true

  group_unsubscribe:
    description: Recipient unsubscribed from group
    internal_status: unsubscribed
    update_category_preference: true
```

**Webhook Security:**

```yaml
webhook_verification:
  method: event_webhook_signing
  signature_header: X-Twilio-Email-Event-Webhook-Signature
  timestamp_header: X-Twilio-Email-Event-Webhook-Timestamp

  verification_steps:
    1: extract_timestamp_and_signature
    2: concatenate_timestamp_and_payload
    3: compute_hmac_sha256_with_verification_key
    4: compare_signatures_timing_safe
    5: reject_if_timestamp_too_old (5 minutes)
```

### 1.4 Suppression Management API

```yaml
suppression_sync:
  schedule: every 1 hour

  endpoints:
    bounces:
      get: GET /v3/suppression/bounces
      delete: DELETE /v3/suppression/bounces/{email}

    spam_reports:
      get: GET /v3/suppression/spam_reports
      delete: DELETE /v3/suppression/spam_reports/{email}

    blocks:
      get: GET /v3/suppression/blocks
      delete: DELETE /v3/suppression/blocks/{email}

    invalid_emails:
      get: GET /v3/suppression/invalid_emails
      delete: DELETE /v3/suppression/invalid_emails/{email}

  sync_behavior:
    import_to_local: true
    local_is_source_of_truth: true
    allow_reactivation: manual_only
```

---

## 2. Amazon SES Integration

### 2.1 Configuration

```yaml
amazon_ses:
  service: ses
  api_version: "2010-12-01"

  authentication:
    type: aws_signature_v4
    access_key_id: ${AWS_ACCESS_KEY_ID}
    secret_access_key: ${AWS_SECRET_ACCESS_KEY}
    region: us-east-1

  environments:
    production:
      region: us-east-1
      configuration_set: production-config
      sending_identity: arn:aws:ses:us-east-1:123456789:identity/notifications.loanorigination.com
    staging:
      region: us-east-1
      configuration_set: staging-config
      sending_identity: arn:aws:ses:us-east-1:123456789:identity/staging.notifications.loanorigination.com

  rate_limits:
    sending_rate: 50  # emails per second
    daily_quota: 50000

  features:
    dedicated_ips: true
    feedback_forwarding: false  # Use SNS
```

### 2.2 Send Email API

**SDK Method:** `ses.sendEmail()` or `ses.sendRawEmail()`

**Request Structure:**

```javascript
const params = {
  Source: `${senderName} <${senderEmail}>`,
  Destination: {
    ToAddresses: [recipientEmail],
    CcAddresses: ccEmails,
    BccAddresses: bccEmails
  },
  Message: {
    Subject: {
      Data: renderedSubject,
      Charset: 'UTF-8'
    },
    Body: {
      Text: {
        Data: renderedBodyText,
        Charset: 'UTF-8'
      },
      Html: {
        Data: renderedBodyHtml,
        Charset: 'UTF-8'
      }
    }
  },
  ReplyToAddresses: [replyToEmail],
  ConfigurationSetName: configurationSet,
  Tags: [
    { Name: 'notification_id', Value: notificationId },
    { Name: 'loan_application_id', Value: loanId },
    { Name: 'template_code', Value: templateCode },
    { Name: 'environment', Value: environment }
  ]
};
```

### 2.3 SNS Event Notifications

**SNS Topic Configuration:**

```yaml
sns_configuration:
  bounce_topic:
    arn: arn:aws:sns:us-east-1:123456789:ses-bounces
    subscription: https://api.loanorigination.com/integrations/ses/bounces

  complaint_topic:
    arn: arn:aws:sns:us-east-1:123456789:ses-complaints
    subscription: https://api.loanorigination.com/integrations/ses/complaints

  delivery_topic:
    arn: arn:aws:sns:us-east-1:123456789:ses-deliveries
    subscription: https://api.loanorigination.com/integrations/ses/deliveries
```

**Event Processing:**

```yaml
ses_events:
  Bounce:
    types:
      Permanent:
        subtypes: [General, NoEmail, Suppressed, OnAccountSuppressionList]
        action: permanent_suppression
      Transient:
        subtypes: [General, MailboxFull, MessageTooLarge, ContentRejected, AttachmentRejected]
        action: temporary_suppression
      Undetermined:
        action: log_and_investigate

  Complaint:
    types:
      abuse:
        action: permanent_suppression
        notify: admin
      auth-failure:
        action: investigate
      fraud:
        action: permanent_suppression
        notify: security
      not-spam:
        action: log_only
      other:
        action: investigate
      virus:
        action: quarantine_and_investigate

  Delivery:
    action: update_status_delivered
    extract:
      - processingTimeMillis
      - reportingMTA
      - remoteMtaIp
```

---

## 3. Twilio Integration

### 3.1 Configuration

```yaml
twilio:
  base_url: https://api.twilio.com/2010-04-01

  authentication:
    type: basic_auth
    account_sid: ${TWILIO_ACCOUNT_SID}
    auth_token: ${TWILIO_AUTH_TOKEN}

  environments:
    production:
      account_sid: ${TWILIO_ACCOUNT_SID_PROD}
      messaging_service_sid: ${TWILIO_MSG_SERVICE_PROD}
      from_numbers:
        - "+15551234567"
        - "+15559876543"
    staging:
      account_sid: ${TWILIO_ACCOUNT_SID_STAGING}
      messaging_service_sid: ${TWILIO_MSG_SERVICE_STAGING}
      from_numbers:
        - "+15550001111"

  rate_limits:
    messages_per_second: 100
    messages_per_phone_per_day: 250

  features:
    status_callback: true
    number_lookup: true
    messaging_service: true
```

### 3.2 Send SMS API

**Endpoint:** `POST /Accounts/{AccountSid}/Messages.json`

**Request Mapping:**

```json
{
  "To": "{{recipient.phone_e164}}",
  "MessagingServiceSid": "{{messaging_service_sid}}",
  "Body": "{{rendered_sms_body}}",
  "StatusCallback": "{{status_callback_url}}",
  "ValidityPeriod": 14400,
  "MaxPrice": "0.10",
  "ProvideFeedback": true,
  "ContentSid": "{{content_template_sid}}",
  "ContentVariables": "{{json_variables}}"
}
```

**Alternative (without Messaging Service):**

```json
{
  "To": "{{recipient.phone_e164}}",
  "From": "{{from_number}}",
  "Body": "{{rendered_sms_body}}",
  "StatusCallback": "{{status_callback_url}}"
}
```

**Response Handling:**

```yaml
success_responses:
  201:
    action: mark_as_queued
    extract:
      - sid -> provider_message_sid
      - status -> initial_status
      - price -> cost_amount
      - num_segments -> segment_count

error_responses:
  400:
    error_codes:
      21211: invalid_to_number
      21610: unverified_number_blocked
      21614: invalid_mobile_number
    action: fail_notification
    retry: false

  429:
    action: backoff_and_retry
    retry: true

  500:
    action: retry_with_backoff
    retry: true
```

### 3.3 Status Callback Webhook

**Endpoint:** `POST /api/v1/integrations/twilio/status`

**Status Mapping:**

```yaml
twilio_statuses:
  queued:
    internal_status: queued
    description: Message queued for sending

  sending:
    internal_status: sending
    description: Message being sent

  sent:
    internal_status: sent
    description: Message sent to carrier

  delivered:
    internal_status: delivered
    description: Carrier confirmed delivery

  undelivered:
    internal_status: failed
    description: Carrier could not deliver
    extract_error_code: true

  failed:
    internal_status: failed
    description: Message failed to send
    extract_error_code: true

error_codes:
  30001:
    description: Queue overflow
    retry: true
  30002:
    description: Account suspended
    notify_admin: true
  30003:
    description: Unreachable destination handset
    retry: false
  30004:
    description: Message blocked
    retry: false
  30005:
    description: Unknown destination handset
    retry: false
    suppress: true
  30006:
    description: Landline or unreachable carrier
    retry: false
  30007:
    description: Carrier violation
    notify_admin: true
  30008:
    description: Unknown error
    retry: true
```

### 3.4 Phone Number Lookup

**Endpoint:** `GET /v2/PhoneNumbers/{PhoneNumber}`

**Use Cases:**

```yaml
number_lookup:
  when_to_use:
    - before_first_sms_to_number
    - when_carrier_type_unknown
    - periodic_revalidation: every 90 days

  lookup_fields:
    - carrier_name
    - carrier_type (mobile, landline, voip)
    - country_code
    - national_format
    - valid

  decisions:
    landline:
      action: block_sms
      fallback: email
      store: phone_type_cache
    voip:
      action: allow_sms
      flag: voip_number
    mobile:
      action: allow_sms
    invalid:
      action: block_all
      notify_user: true
```

### 3.5 Opt-Out Handling

```yaml
opt_out_handling:
  keywords:
    stop: ["STOP", "STOPALL", "UNSUBSCRIBE", "CANCEL", "END", "QUIT"]
    start: ["START", "YES", "UNSTOP"]
    help: ["HELP", "INFO"]

  webhook_endpoint: POST /api/v1/integrations/twilio/inbound

  processing:
    stop_received:
      - add_to_suppression_list
      - update_notification_preferences
      - send_confirmation: "You have been unsubscribed. Reply START to resubscribe."

    start_received:
      - remove_from_suppression_list
      - update_notification_preferences
      - send_confirmation: "You have been resubscribed to messages."

    help_received:
      - send_help_message: "Reply STOP to unsubscribe. For help, call {{support_phone}}."
```

---

## 4. Firebase Cloud Messaging

### 4.1 Configuration

```yaml
firebase:
  project_id: ${FIREBASE_PROJECT_ID}

  authentication:
    type: service_account
    credentials_file: ${FIREBASE_CREDENTIALS_PATH}
    # or
    credentials_json: ${FIREBASE_CREDENTIALS_JSON}

  environments:
    production:
      project_id: los-production
    staging:
      project_id: los-staging
    development:
      project_id: los-development

  api:
    base_url: https://fcm.googleapis.com/v1
    legacy_url: https://fcm.googleapis.com/fcm/send  # Deprecated

  rate_limits:
    messages_per_second: 500
    messages_per_project_per_minute: 12000
```

### 4.2 Send Push Notification (HTTP v1 API)

**Endpoint:** `POST /v1/projects/{project_id}/messages:send`

**Request Structure:**

```json
{
  "message": {
    "token": "{{device_token}}",
    "notification": {
      "title": "{{rendered_push_title}}",
      "body": "{{rendered_push_body}}",
      "image": "{{image_url}}"
    },
    "data": {
      "notification_id": "{{notification.id}}",
      "loan_application_id": "{{context.loan_application_id}}",
      "action": "{{action_type}}",
      "action_data": "{{json_action_data}}",
      "timestamp": "{{timestamp_iso}}"
    },
    "android": {
      "priority": "{{android_priority}}",
      "ttl": "{{ttl_seconds}}s",
      "collapse_key": "{{collapse_key}}",
      "notification": {
        "channel_id": "{{android_channel_id}}",
        "icon": "{{notification_icon}}",
        "color": "{{notification_color}}",
        "click_action": "{{android_click_action}}",
        "tag": "{{notification_tag}}"
      },
      "data": {
        "custom_key": "custom_value"
      }
    },
    "webpush": {
      "headers": {
        "TTL": "{{ttl_seconds}}",
        "Urgency": "{{web_push_urgency}}"
      },
      "notification": {
        "icon": "{{web_notification_icon}}",
        "badge": "{{web_badge_url}}",
        "actions": [
          {
            "action": "view",
            "title": "View"
          },
          {
            "action": "dismiss",
            "title": "Dismiss"
          }
        ]
      },
      "fcm_options": {
        "link": "{{click_action_url}}"
      }
    },
    "fcm_options": {
      "analytics_label": "{{template_code}}"
    }
  }
}
```

### 4.3 Topic Messaging

```yaml
topic_messaging:
  topics:
    loan_updates_{loan_id}:
      description: Updates for specific loan
      subscribers: loan participants

    user_{user_id}:
      description: All notifications for user
      subscribers: user's devices

    broadcast_maintenance:
      description: System maintenance announcements
      subscribers: all users

  subscription_management:
    subscribe:
      endpoint: POST /v1/projects/{project_id}/topics/{topic}:subscribe
    unsubscribe:
      endpoint: POST /v1/projects/{project_id}/topics/{topic}:unsubscribe
    batch_operations: supported
```

### 4.4 Error Handling

```yaml
fcm_errors:
  UNREGISTERED:
    description: Token is no longer valid
    action: invalidate_device_token
    retry: false

  SENDER_ID_MISMATCH:
    description: Token from different sender
    action: remove_token
    retry: false

  QUOTA_EXCEEDED:
    description: Rate limit exceeded
    action: exponential_backoff
    retry: true

  UNAVAILABLE:
    description: FCM servers temporarily unavailable
    action: exponential_backoff
    retry: true

  INTERNAL:
    description: Internal FCM error
    action: exponential_backoff
    retry: true

  INVALID_ARGUMENT:
    description: Invalid request parameters
    action: log_error
    retry: false

  THIRD_PARTY_AUTH_ERROR:
    description: APNs certificate issue
    action: alert_admin
    retry: false
```

---

## 5. Apple Push Notification Service

### 5.1 Configuration

```yaml
apns:
  environments:
    production:
      endpoint: api.push.apple.com
      port: 443
      certificate_path: ${APNS_CERT_PROD}
      team_id: ${APPLE_TEAM_ID}
      key_id: ${APNS_KEY_ID}
      bundle_id: com.loanorigination.app

    sandbox:
      endpoint: api.sandbox.push.apple.com
      port: 443
      certificate_path: ${APNS_CERT_SANDBOX}

  authentication:
    type: token  # or certificate
    private_key_path: ${APNS_AUTH_KEY_PATH}

  connection:
    http_version: 2
    max_concurrent_streams: 500
    connection_timeout: 30s
```

### 5.2 Send Push Notification

**Endpoint:** `POST /3/device/{device_token}`

**Headers:**

```yaml
required_headers:
  :method: POST
  :path: /3/device/{device_token}
  authorization: bearer {jwt_token}
  apns-topic: {bundle_id}

optional_headers:
  apns-push-type: alert  # alert, background, voip, complication, fileprovider, mdm
  apns-expiration: {unix_timestamp}
  apns-priority: 10  # 10 (immediate) or 5 (conserve power)
  apns-collapse-id: {collapse_identifier}
```

**Payload:**

```json
{
  "aps": {
    "alert": {
      "title": "{{rendered_push_title}}",
      "subtitle": "{{rendered_push_subtitle}}",
      "body": "{{rendered_push_body}}",
      "launch-image": "{{launch_image}}"
    },
    "badge": "{{badge_count}}",
    "sound": "{{sound_name}}",
    "thread-id": "{{thread_id}}",
    "category": "{{notification_category}}",
    "content-available": 1,
    "mutable-content": 1,
    "target-content-id": "{{target_content_id}}",
    "interruption-level": "{{interruption_level}}"
  },
  "notification_id": "{{notification.id}}",
  "loan_application_id": "{{context.loan_application_id}}",
  "action": "{{action_type}}",
  "custom_data": "{{custom_payload}}"
}
```

### 5.3 APNs Response Handling

```yaml
apns_responses:
  200:
    action: mark_as_sent
    extract: apns-id

  400:
    reasons:
      BadCollapseId: log_and_retry
      BadDeviceToken: invalidate_token
      BadExpirationDate: fix_and_retry
      BadMessageId: log_error
      BadPriority: fix_and_retry
      BadTopic: fix_configuration
      DeviceTokenNotForTopic: invalidate_token
      DuplicateHeaders: fix_request
      IdleTimeout: reconnect_and_retry
      InvalidPushType: fix_and_retry
      MissingDeviceToken: fail
      MissingTopic: fix_configuration
      PayloadEmpty: fail
      TopicDisallowed: fix_configuration

  403:
    reasons:
      BadCertificate: alert_admin
      BadCertificateEnvironment: fix_environment
      ExpiredProviderToken: refresh_token_and_retry
      Forbidden: investigate
      InvalidProviderToken: refresh_token
      MissingProviderToken: fix_auth
      BadPath: fix_request

  404:
    reasons:
      BadPath: fix_request

  405:
    reasons:
      MethodNotAllowed: fix_request

  410:
    reasons:
      Unregistered: invalidate_token
      ExpiredToken: invalidate_token

  413:
    reasons:
      PayloadTooLarge: truncate_and_retry

  429:
    reasons:
      TooManyRequests: rate_limit_backoff

  500:
    reasons:
      InternalServerError: retry_with_backoff

  503:
    reasons:
      ServiceUnavailable: retry_with_backoff
      Shutdown: reconnect_and_retry
```

---

## 6. Events Consumed

### 6.1 Loan Events

```yaml
loan_events:
  loan.created:
    source: loan-module
    triggers:
      - template: LOAN_CREATED
        recipients: [borrower, loan_officer]
        channels: [email, in_app]
      - webhook: loan.created

  loan.submitted:
    source: loan-module
    triggers:
      - template: LOAN_SUBMITTED
        recipients: [borrower]
        channels: [email, sms, push]
      - template: LOAN_SUBMITTED_INTERNAL
        recipients: [processor, loan_officer]
        channels: [email, in_app]
      - webhook: loan.submitted

  loan.status_changed:
    source: loan-module
    triggers:
      - template: LOAN_STATUS_CHANGE
        recipients: [borrower]
        channels: [email, sms, push, in_app]
        conditions:
          - status_is_borrower_visible
      - webhook: loan.status_changed

  loan.approved:
    source: underwriting-module
    triggers:
      - template: LOAN_APPROVED
        recipients: [borrower, loan_officer]
        channels: [email, sms, push]
        priority: high
      - webhook: loan.approved

  loan.denied:
    source: underwriting-module
    triggers:
      - template: LOAN_DENIED
        recipients: [borrower, loan_officer]
        channels: [email]
        priority: high
      - task: create_denial_follow_up
      - webhook: loan.denied

  loan.clear_to_close:
    source: underwriting-module
    triggers:
      - template: CLEAR_TO_CLOSE
        recipients: [borrower, loan_officer, closer]
        channels: [email, sms, push]
        priority: high
      - webhook: loan.clear_to_close

  loan.funded:
    source: closing-module
    triggers:
      - template: LOAN_FUNDED
        recipients: [borrower]
        channels: [email, sms]
        priority: high
      - webhook: loan.funded
```

### 6.2 Document Events

```yaml
document_events:
  document.requested:
    source: document-module
    triggers:
      - template: DOCUMENT_REQUEST
        recipients: [borrower]
        channels: [email, sms, push]
        priority: high
        aggregate:
          window: 15 minutes
          use_batch_template: DOCUMENT_REQUEST_BATCH
      - webhook: document.requested

  document.uploaded:
    source: document-module
    triggers:
      - template: DOCUMENT_UPLOADED
        recipients: [loan_officer, processor]
        channels: [in_app, push]
      - task: review_uploaded_document
      - webhook: document.uploaded

  document.verified:
    source: document-module
    triggers:
      - template: DOCUMENT_VERIFIED
        recipients: [borrower]
        channels: [email, in_app]
      - webhook: document.verified

  document.rejected:
    source: document-module
    triggers:
      - template: DOCUMENT_REJECTED
        recipients: [borrower]
        channels: [email, sms, push]
        priority: high
      - webhook: document.rejected

  document.expiring:
    source: document-module
    triggers:
      - template: DOCUMENT_EXPIRING
        recipients: [borrower, loan_officer]
        channels: [email, push]
        priority: high
```

### 6.3 Condition Events

```yaml
condition_events:
  condition.added:
    source: underwriting-module
    triggers:
      - template: CONDITION_ADDED
        recipients: [borrower, loan_officer]
        channels: [email, in_app]
      - task: address_condition
      - webhook: condition.added

  condition.cleared:
    source: underwriting-module
    triggers:
      - template: CONDITION_CLEARED
        recipients: [borrower]
        channels: [email, in_app]
      - webhook: condition.cleared

  condition.waived:
    source: underwriting-module
    triggers:
      - webhook: condition.waived
```

### 6.4 Task Events

```yaml
task_events:
  task.created:
    source: task-module
    triggers:
      - webhook: task.created

  task.assigned:
    source: communication-hub
    triggers:
      - template: TASK_ASSIGNED
        recipients: [assignee]
        channels: [email, push, in_app]

  task.due_soon:
    source: scheduler
    triggers:
      - template: TASK_DUE_REMINDER
        recipients: [assignee]
        channels: [push, in_app]
        conditions:
          - task.status not in [completed, cancelled]
          - hours_until_due <= 4

  task.overdue:
    source: scheduler
    triggers:
      - template: TASK_OVERDUE
        recipients: [assignee, manager]
        channels: [email, push]
        priority: critical

  task.completed:
    source: communication-hub
    triggers:
      - template: TASK_COMPLETED
        recipients: [creator]
        channels: [in_app]
        conditions:
          - creator != assignee
      - webhook: task.completed

  task.sla_warning:
    source: scheduler
    triggers:
      - template: TASK_SLA_WARNING
        recipients: [assignee, manager]
        channels: [push, in_app]

  task.sla_breached:
    source: scheduler
    triggers:
      - template: TASK_SLA_BREACHED
        recipients: [assignee, manager, director]
        channels: [email, push]
        priority: critical
```

### 6.5 Approval Events

```yaml
approval_events:
  approval.requested:
    source: approval-module
    triggers:
      - template: APPROVAL_REQUESTED
        recipients: [approver]
        channels: [email, push, in_app]
        priority: high
      - task: review_and_approve

  approval.granted:
    source: approval-module
    triggers:
      - template: APPROVAL_GRANTED
        recipients: [requester]
        channels: [email, in_app]
      - webhook: approval.granted

  approval.denied:
    source: approval-module
    triggers:
      - template: APPROVAL_DENIED
        recipients: [requester]
        channels: [email, in_app]
      - webhook: approval.denied
```

### 6.6 User Events

```yaml
user_events:
  user.created:
    source: user-module
    triggers:
      - template: WELCOME_EMAIL
        recipients: [new_user]
        channels: [email]

  user.password_reset_requested:
    source: auth-module
    triggers:
      - template: PASSWORD_RESET
        recipients: [user]
        channels: [email]
        priority: critical
        rate_limit: 3 per hour

  user.password_changed:
    source: auth-module
    triggers:
      - template: PASSWORD_CHANGED_CONFIRMATION
        recipients: [user]
        channels: [email]
        priority: critical

  user.login_suspicious:
    source: auth-module
    triggers:
      - template: SUSPICIOUS_LOGIN
        recipients: [user]
        channels: [email, sms]
        priority: critical
```

---

## 7. Events Published

### 7.1 Notification Events

```yaml
notification_events:
  notification.queued:
    payload:
      notification_id: uuid
      template_code: string
      recipient_id: uuid
      channels: array
      scheduled_at: timestamp

  notification.sent:
    payload:
      notification_id: uuid
      channel: string
      provider_message_id: string
      sent_at: timestamp

  notification.delivered:
    payload:
      notification_id: uuid
      channel: string
      delivered_at: timestamp

  notification.opened:
    payload:
      notification_id: uuid
      channel: string
      opened_at: timestamp
      open_count: integer

  notification.clicked:
    payload:
      notification_id: uuid
      channel: string
      clicked_url: string
      clicked_at: timestamp

  notification.bounced:
    payload:
      notification_id: uuid
      channel: string
      bounce_type: string
      bounced_at: timestamp

  notification.failed:
    payload:
      notification_id: uuid
      channel: string
      error_code: string
      error_message: string
      failed_at: timestamp

  notification.unsubscribed:
    payload:
      user_id: uuid
      channel: string
      category: string
      unsubscribed_at: timestamp
```

### 7.2 Message Events

```yaml
message_events:
  message.thread_created:
    payload:
      thread_id: uuid
      subject: string
      thread_type: string
      loan_application_id: uuid
      created_by: uuid
      created_at: timestamp

  message.sent:
    payload:
      message_id: uuid
      thread_id: uuid
      sender_id: uuid
      has_attachments: boolean
      sent_at: timestamp

  message.read:
    payload:
      message_id: uuid
      thread_id: uuid
      reader_id: uuid
      read_at: timestamp

  message.thread_closed:
    payload:
      thread_id: uuid
      closed_by: uuid
      closed_at: timestamp
```

### 7.3 Task Events

```yaml
task_events:
  task.created:
    payload:
      task_id: uuid
      task_number: string
      task_type: string
      loan_application_id: uuid
      created_by: uuid
      due_datetime: timestamp

  task.assigned:
    payload:
      task_id: uuid
      assignee_id: uuid
      assigned_by: uuid
      is_primary: boolean
      assigned_at: timestamp

  task.status_changed:
    payload:
      task_id: uuid
      old_status: string
      new_status: string
      changed_by: uuid
      changed_at: timestamp

  task.completed:
    payload:
      task_id: uuid
      completed_by: uuid
      completion_outcome: string
      completed_at: timestamp

  task.escalated:
    payload:
      task_id: uuid
      escalation_level: integer
      escalated_to: uuid
      reason: string
      escalated_at: timestamp

  task.sla_breached:
    payload:
      task_id: uuid
      sla_rule_id: uuid
      target_hours: integer
      actual_hours: integer
      breached_at: timestamp
```

### 7.4 Webhook Events

```yaml
webhook_events:
  webhook.delivery_attempted:
    payload:
      delivery_id: uuid
      endpoint_id: uuid
      event_type: string
      attempt_number: integer
      timestamp: timestamp

  webhook.delivery_succeeded:
    payload:
      delivery_id: uuid
      endpoint_id: uuid
      response_time_ms: integer
      response_status: integer
      timestamp: timestamp

  webhook.delivery_failed:
    payload:
      delivery_id: uuid
      endpoint_id: uuid
      error_type: string
      error_message: string
      will_retry: boolean
      timestamp: timestamp

  webhook.endpoint_disabled:
    payload:
      endpoint_id: uuid
      reason: string
      consecutive_failures: integer
      disabled_at: timestamp
```

---

## 8. Integration Architecture

### 8.1 High-Level Architecture

```
                                    ┌─────────────────┐
                                    │   Event Bus     │
                                    │   (Kafka/SQS)   │
                                    └────────┬────────┘
                                             │
                    ┌────────────────────────┼────────────────────────┐
                    │                        │                        │
                    ▼                        ▼                        ▼
         ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
         │ Notification     │     │   Message        │     │   Task           │
         │ Processor        │     │   Processor      │     │   Processor      │
         └────────┬─────────┘     └────────┬─────────┘     └────────┬─────────┘
                  │                        │                        │
                  ▼                        ▼                        ▼
         ┌──────────────────┐     ┌──────────────────┐     ┌──────────────────┐
         │ Channel Router   │     │   Thread Mgr     │     │   Assignment     │
         └────────┬─────────┘     └──────────────────┘     │   Engine         │
                  │                                        └──────────────────┘
    ┌─────────────┼─────────────┬─────────────┐
    │             │             │             │
    ▼             ▼             ▼             ▼
┌────────┐   ┌────────┐   ┌────────┐   ┌────────┐
│ Email  │   │  SMS   │   │  Push  │   │In-App  │
│ Worker │   │ Worker │   │ Worker │   │ Worker │
└────┬───┘   └────┬───┘   └────┬───┘   └────────┘
     │            │            │
     ▼            ▼            ▼
┌─────────┐  ┌─────────┐  ┌─────────────┐
│SendGrid │  │ Twilio  │  │ FCM / APNs  │
│  / SES  │  │         │  │             │
└─────────┘  └─────────┘  └─────────────┘
```

### 8.2 Message Flow

```yaml
notification_flow:
  1_event_received:
    - validate_event_schema
    - check_trigger_rules
    - determine_template
    - determine_recipients

  2_notification_created:
    - resolve_variables
    - render_templates
    - check_preferences
    - check_suppression
    - apply_frequency_caps

  3_channel_routing:
    - determine_channels
    - apply_quiet_hours
    - schedule_or_queue

  4_delivery:
    - select_provider
    - format_request
    - send_to_provider
    - handle_response

  5_tracking:
    - update_notification_status
    - process_webhooks
    - publish_events
```

### 8.3 Failover Configuration

```yaml
provider_failover:
  email:
    primary: sendgrid
    fallback: ses
    switch_conditions:
      - error_rate > 5% in 5 minutes
      - latency > 5000ms for 3 minutes
      - circuit_breaker_open
    recovery:
      check_interval: 1 minute
      success_threshold: 10 consecutive
      auto_switch_back: true

  sms:
    primary: twilio
    fallback: bandwidth
    switch_conditions:
      - error_rate > 10% in 5 minutes
      - api_unavailable

  push:
    no_failover: true  # FCM handles iOS through APNs
    fallback_channel: email
```

### 8.4 Monitoring Integration

```yaml
monitoring:
  metrics:
    - notification_send_rate
    - notification_delivery_rate
    - channel_error_rate
    - provider_latency
    - queue_depth
    - webhook_success_rate

  alerts:
    high_error_rate:
      condition: error_rate > 5%
      severity: warning
    provider_down:
      condition: consecutive_failures > 10
      severity: critical
    queue_backlog:
      condition: queue_depth > 10000
      severity: warning

  dashboards:
    - notification_overview
    - channel_performance
    - provider_health
    - webhook_delivery
```
