# Module 09: Communication Hub - Data Model

## Overview

The Communication Hub data model supports multi-channel notifications, secure messaging, task management, and webhook delivery. The design emphasizes audit trails, delivery tracking, and compliance with communication regulations.

---

## Entity Relationship Diagram

```
┌─────────────────────┐       ┌──────────────────────┐
│ notification_       │       │ notification_        │
│ templates           │◄──────│ template_versions    │
└─────────┬───────────┘       └──────────────────────┘
          │
          │ uses
          ▼
┌─────────────────────┐       ┌──────────────────────┐
│ notifications       │──────►│ notification_        │
└─────────┬───────────┘       │ deliveries           │
          │                   └──────────────────────┘
          │
          ▼
┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
│ email_logs          │  │ sms_logs            │  │ push_notification_  │
└─────────────────────┘  └─────────────────────┘  │ logs                │
                                                   └─────────────────────┘

┌─────────────────────┐       ┌──────────────────────┐
│ message_threads     │◄──────│ messages             │
└─────────────────────┘       └──────────┬───────────┘
          │                              │
          │                              ▼
          │                   ┌──────────────────────┐
          │                   │ message_attachments  │
          │                   └──────────────────────┘
          │
          ▼
┌─────────────────────┐
│ thread_participants │
└─────────────────────┘

┌─────────────────────┐       ┌──────────────────────┐
│ tasks               │◄──────│ task_assignments     │
└─────────┬───────────┘       └──────────────────────┘
          │
          ▼
┌─────────────────────┐       ┌──────────────────────┐
│ task_comments       │       │ task_checklists      │
└─────────────────────┘       └──────────────────────┘

┌─────────────────────┐       ┌──────────────────────┐
│ webhook_endpoints   │◄──────│ webhook_deliveries   │
└─────────────────────┘       └──────────────────────┘

┌─────────────────────┐       ┌──────────────────────┐
│ notification_       │       │ communication_       │
│ preferences         │       │ consent_records      │
└─────────────────────┘       └──────────────────────┘
```

---

## Table Definitions

### 1. notification_templates

Stores reusable notification templates for all channels.

```sql
CREATE TABLE notification_templates (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Template identification
    template_code VARCHAR(100) NOT NULL,
    template_name VARCHAR(255) NOT NULL,
    description TEXT,
    category VARCHAR(50) NOT NULL,

    -- Channel support
    channels JSONB NOT NULL DEFAULT '[]',
    -- ["email", "sms", "push", "in_app"]

    -- Template content by channel
    email_subject VARCHAR(500),
    email_body_html TEXT,
    email_body_text TEXT,
    sms_body VARCHAR(1600),
    push_title VARCHAR(100),
    push_body VARCHAR(255),
    push_data JSONB,
    in_app_title VARCHAR(255),
    in_app_body TEXT,
    in_app_action_url VARCHAR(500),
    in_app_action_label VARCHAR(100),

    -- Variable definitions
    variables JSONB NOT NULL DEFAULT '[]',
    -- [{"name": "borrower_name", "type": "string", "required": true, "description": "..."}]

    -- Sender configuration
    email_from_name VARCHAR(255),
    email_from_address VARCHAR(255),
    email_reply_to VARCHAR(255),
    sms_sender_id VARCHAR(20),

    -- Attachments (dynamic)
    attachment_rules JSONB,
    -- {"include_documents": ["loan_estimate"], "generate_pdf": "disclosure_summary"}

    -- Scheduling rules
    default_priority VARCHAR(20) DEFAULT 'normal',
    -- critical, high, normal, low
    can_be_batched BOOLEAN DEFAULT false,
    batch_window_minutes INTEGER,
    respect_quiet_hours BOOLEAN DEFAULT true,

    -- Compliance
    requires_consent BOOLEAN DEFAULT false,
    consent_types JSONB,
    regulatory_category VARCHAR(50),
    -- transactional, marketing, regulatory
    retention_days INTEGER DEFAULT 2555,

    -- Status
    status VARCHAR(20) DEFAULT 'draft',
    -- draft, active, deprecated, archived

    -- Metadata
    tags JSONB DEFAULT '[]',

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID REFERENCES users(id),
    version INTEGER DEFAULT 1,

    CONSTRAINT notification_templates_template_code_unique UNIQUE (template_code),
    CONSTRAINT notification_templates_channels_check CHECK (
        jsonb_array_length(channels) > 0
    ),
    CONSTRAINT notification_templates_priority_check CHECK (
        default_priority IN ('critical', 'high', 'normal', 'low')
    ),
    CONSTRAINT notification_templates_status_check CHECK (
        status IN ('draft', 'active', 'deprecated', 'archived')
    ),
    CONSTRAINT notification_templates_category_check CHECK (
        category IN (
            'loan_status', 'document_request', 'document_received',
            'task_assignment', 'task_reminder', 'approval_request',
            'disclosure', 'closing', 'marketing', 'system',
            'secure_message', 'payment', 'compliance'
        )
    )
);

-- Indexes
CREATE INDEX idx_notification_templates_code ON notification_templates(template_code);
CREATE INDEX idx_notification_templates_category ON notification_templates(category);
CREATE INDEX idx_notification_templates_status ON notification_templates(status);
CREATE INDEX idx_notification_templates_channels ON notification_templates USING gin(channels);
CREATE INDEX idx_notification_templates_tags ON notification_templates USING gin(tags);
```

### 2. notification_template_versions

Version history for notification templates.

```sql
CREATE TABLE notification_template_versions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    template_id UUID NOT NULL REFERENCES notification_templates(id),
    version INTEGER NOT NULL,

    -- Snapshot of template at this version
    template_snapshot JSONB NOT NULL,

    -- Change tracking
    change_summary TEXT,
    change_reason VARCHAR(255),

    -- A/B testing
    is_ab_variant BOOLEAN DEFAULT false,
    ab_test_id UUID,
    variant_name VARCHAR(50),

    -- Performance metrics
    total_sent INTEGER DEFAULT 0,
    total_delivered INTEGER DEFAULT 0,
    total_opened INTEGER DEFAULT 0,
    total_clicked INTEGER DEFAULT 0,
    total_bounced INTEGER DEFAULT 0,
    total_complaints INTEGER DEFAULT 0,

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL REFERENCES users(id),

    CONSTRAINT ntv_template_version_unique UNIQUE (template_id, version)
);

-- Indexes
CREATE INDEX idx_ntv_template_id ON notification_template_versions(template_id);
CREATE INDEX idx_ntv_ab_test ON notification_template_versions(ab_test_id) WHERE ab_test_id IS NOT NULL;
```

### 3. notifications

Central record of all notifications sent.

```sql
CREATE TABLE notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Template reference
    template_id UUID REFERENCES notification_templates(id),
    template_code VARCHAR(100),
    template_version INTEGER,

    -- Recipient information
    recipient_type VARCHAR(50) NOT NULL,
    -- borrower, co_borrower, loan_officer, processor, underwriter,
    -- partner, system, group
    recipient_id UUID,
    recipient_email VARCHAR(255),
    recipient_phone VARCHAR(20),
    recipient_device_tokens JSONB,
    recipient_user_id UUID REFERENCES users(id),

    -- Context
    loan_application_id UUID REFERENCES loan_applications(id),
    entity_type VARCHAR(50),
    entity_id UUID,

    -- Notification content (rendered)
    channels_requested JSONB NOT NULL,
    channels_sent JSONB DEFAULT '[]',

    subject VARCHAR(500),
    body_preview VARCHAR(500),
    full_content JSONB,
    -- Stores rendered content for each channel

    -- Variables used
    variables_used JSONB,

    -- Priority and scheduling
    priority VARCHAR(20) DEFAULT 'normal',
    scheduled_at TIMESTAMP WITH TIME ZONE,
    quiet_hours_delayed BOOLEAN DEFAULT false,
    original_scheduled_at TIMESTAMP WITH TIME ZONE,

    -- Batching
    batch_id UUID,
    batch_position INTEGER,

    -- Status tracking
    status VARCHAR(30) DEFAULT 'pending',
    -- pending, scheduled, processing, sent, partially_sent,
    -- delivered, failed, cancelled, expired

    -- Delivery summary
    delivery_summary JSONB DEFAULT '{}',
    -- {"email": "delivered", "sms": "sent", "push": "failed"}

    -- Timing
    sent_at TIMESTAMP WITH TIME ZONE,
    delivered_at TIMESTAMP WITH TIME ZONE,
    first_opened_at TIMESTAMP WITH TIME ZONE,
    last_opened_at TIMESTAMP WITH TIME ZONE,
    first_clicked_at TIMESTAMP WITH TIME ZONE,

    -- Engagement
    open_count INTEGER DEFAULT 0,
    click_count INTEGER DEFAULT 0,

    -- Error handling
    error_code VARCHAR(50),
    error_message TEXT,
    retry_count INTEGER DEFAULT 0,
    max_retries INTEGER DEFAULT 3,
    next_retry_at TIMESTAMP WITH TIME ZONE,

    -- Compliance
    consent_verified BOOLEAN,
    consent_record_id UUID,
    regulatory_category VARCHAR(50),

    -- Idempotency
    idempotency_key VARCHAR(255),

    -- Correlation
    correlation_id UUID,
    triggered_by_event VARCHAR(100),
    triggered_by_event_id UUID,

    -- Metadata
    metadata JSONB DEFAULT '{}',
    tags JSONB DEFAULT '[]',

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP WITH TIME ZONE,

    CONSTRAINT notifications_recipient_type_check CHECK (
        recipient_type IN (
            'borrower', 'co_borrower', 'loan_officer', 'processor',
            'underwriter', 'closer', 'partner', 'system', 'group', 'external'
        )
    ),
    CONSTRAINT notifications_priority_check CHECK (
        priority IN ('critical', 'high', 'normal', 'low')
    ),
    CONSTRAINT notifications_status_check CHECK (
        status IN (
            'pending', 'scheduled', 'processing', 'sent', 'partially_sent',
            'delivered', 'failed', 'cancelled', 'expired'
        )
    )
);

-- Indexes
CREATE INDEX idx_notifications_template ON notifications(template_id);
CREATE INDEX idx_notifications_recipient ON notifications(recipient_type, recipient_id);
CREATE INDEX idx_notifications_user ON notifications(recipient_user_id);
CREATE INDEX idx_notifications_loan ON notifications(loan_application_id);
CREATE INDEX idx_notifications_status ON notifications(status);
CREATE INDEX idx_notifications_scheduled ON notifications(scheduled_at)
    WHERE status = 'scheduled';
CREATE INDEX idx_notifications_retry ON notifications(next_retry_at)
    WHERE status = 'failed' AND retry_count < max_retries;
CREATE INDEX idx_notifications_created ON notifications(created_at);
CREATE INDEX idx_notifications_correlation ON notifications(correlation_id);
CREATE INDEX idx_notifications_idempotency ON notifications(idempotency_key)
    WHERE idempotency_key IS NOT NULL;
CREATE INDEX idx_notifications_batch ON notifications(batch_id)
    WHERE batch_id IS NOT NULL;
CREATE INDEX idx_notifications_event ON notifications(triggered_by_event, triggered_by_event_id);

-- Partitioning by month for high-volume tables
-- Note: In production, consider partitioning this table
```

### 4. notification_deliveries

Detailed delivery tracking per channel per notification.

```sql
CREATE TABLE notification_deliveries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    notification_id UUID NOT NULL REFERENCES notifications(id) ON DELETE CASCADE,

    -- Channel
    channel VARCHAR(20) NOT NULL,
    -- email, sms, push, in_app

    -- Delivery details
    delivery_address VARCHAR(255),
    -- Email address, phone number, device token

    -- Provider information
    provider VARCHAR(50) NOT NULL,
    -- sendgrid, ses, twilio, firebase, apns
    provider_message_id VARCHAR(255),
    provider_batch_id VARCHAR(255),

    -- Status tracking
    status VARCHAR(30) DEFAULT 'pending',
    -- pending, queued, sent, delivered, opened, clicked,
    -- bounced, failed, unsubscribed, complained

    -- Timing
    queued_at TIMESTAMP WITH TIME ZONE,
    sent_at TIMESTAMP WITH TIME ZONE,
    delivered_at TIMESTAMP WITH TIME ZONE,
    opened_at TIMESTAMP WITH TIME ZONE,
    clicked_at TIMESTAMP WITH TIME ZONE,
    failed_at TIMESTAMP WITH TIME ZONE,

    -- Engagement (for email/push)
    open_count INTEGER DEFAULT 0,
    click_count INTEGER DEFAULT 0,
    click_details JSONB,
    -- [{"url": "...", "clicked_at": "...", "user_agent": "..."}]

    -- Error details
    error_code VARCHAR(50),
    error_message TEXT,
    error_details JSONB,
    bounce_type VARCHAR(50),
    -- hard, soft, complaint, block

    -- Cost tracking
    cost_units INTEGER,
    cost_currency VARCHAR(3) DEFAULT 'USD',
    cost_amount DECIMAL(10,6),

    -- Provider response
    provider_response JSONB,

    -- Webhook tracking
    webhook_events_received JSONB DEFAULT '[]',

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT nd_channel_check CHECK (
        channel IN ('email', 'sms', 'push', 'in_app', 'webhook')
    ),
    CONSTRAINT nd_provider_check CHECK (
        provider IN (
            'sendgrid', 'ses', 'twilio', 'firebase', 'apns',
            'internal', 'webhook'
        )
    ),
    CONSTRAINT nd_status_check CHECK (
        status IN (
            'pending', 'queued', 'sent', 'delivered', 'opened', 'clicked',
            'bounced', 'failed', 'unsubscribed', 'complained', 'blocked'
        )
    )
);

-- Indexes
CREATE INDEX idx_nd_notification ON notification_deliveries(notification_id);
CREATE INDEX idx_nd_channel ON notification_deliveries(channel);
CREATE INDEX idx_nd_provider ON notification_deliveries(provider);
CREATE INDEX idx_nd_provider_msg ON notification_deliveries(provider_message_id)
    WHERE provider_message_id IS NOT NULL;
CREATE INDEX idx_nd_status ON notification_deliveries(status);
CREATE INDEX idx_nd_delivery_address ON notification_deliveries(delivery_address);
CREATE INDEX idx_nd_created ON notification_deliveries(created_at);
CREATE INDEX idx_nd_bounced ON notification_deliveries(bounce_type)
    WHERE bounce_type IS NOT NULL;
```

### 5. email_logs

Detailed email-specific logging.

```sql
CREATE TABLE email_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    notification_delivery_id UUID REFERENCES notification_deliveries(id) ON DELETE CASCADE,
    notification_id UUID NOT NULL REFERENCES notifications(id) ON DELETE CASCADE,

    -- Email details
    from_address VARCHAR(255) NOT NULL,
    from_name VARCHAR(255),
    to_address VARCHAR(255) NOT NULL,
    to_name VARCHAR(255),
    cc_addresses JSONB,
    bcc_addresses JSONB,
    reply_to VARCHAR(255),

    -- Content
    subject VARCHAR(500) NOT NULL,
    body_html_hash VARCHAR(64),
    body_text_hash VARCHAR(64),
    -- Actual content stored in notification_content_archive

    -- Attachments
    has_attachments BOOLEAN DEFAULT false,
    attachment_count INTEGER DEFAULT 0,
    attachments JSONB,
    -- [{"filename": "...", "content_type": "...", "size_bytes": ...}]
    total_attachment_size_bytes INTEGER DEFAULT 0,

    -- Headers
    custom_headers JSONB,
    message_id_header VARCHAR(255),

    -- Provider details
    provider VARCHAR(50) NOT NULL,
    provider_message_id VARCHAR(255),
    provider_request_id VARCHAR(255),

    -- Tracking pixels and links
    tracking_pixel_included BOOLEAN DEFAULT true,
    link_tracking_enabled BOOLEAN DEFAULT true,
    tracked_links_count INTEGER DEFAULT 0,

    -- IP and infrastructure
    sending_ip VARCHAR(45),
    sending_domain VARCHAR(255),

    -- Status
    status VARCHAR(30) DEFAULT 'pending',

    -- Events timeline
    queued_at TIMESTAMP WITH TIME ZONE,
    accepted_at TIMESTAMP WITH TIME ZONE,
    sent_at TIMESTAMP WITH TIME ZONE,
    delivered_at TIMESTAMP WITH TIME ZONE,
    first_opened_at TIMESTAMP WITH TIME ZONE,
    last_opened_at TIMESTAMP WITH TIME ZONE,
    first_clicked_at TIMESTAMP WITH TIME ZONE,
    unsubscribed_at TIMESTAMP WITH TIME ZONE,
    complained_at TIMESTAMP WITH TIME ZONE,
    bounced_at TIMESTAMP WITH TIME ZONE,

    -- Engagement metrics
    open_count INTEGER DEFAULT 0,
    unique_opens INTEGER DEFAULT 0,
    click_count INTEGER DEFAULT 0,
    unique_clicks INTEGER DEFAULT 0,

    -- Open tracking details
    opens JSONB DEFAULT '[]',
    -- [{"timestamp": "...", "ip": "...", "user_agent": "...", "location": "..."}]

    -- Click tracking details
    clicks JSONB DEFAULT '[]',
    -- [{"timestamp": "...", "url": "...", "ip": "...", "user_agent": "..."}]

    -- Bounce/complaint details
    bounce_type VARCHAR(50),
    bounce_category VARCHAR(50),
    bounce_diagnostic_code VARCHAR(500),
    complaint_feedback_type VARCHAR(50),

    -- Cost
    cost_amount DECIMAL(10,6),

    -- Metadata
    category VARCHAR(100),
    -- maps to SendGrid category
    unique_args JSONB,
    -- maps to SendGrid unique_args

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT email_logs_provider_check CHECK (
        provider IN ('sendgrid', 'ses', 'mailgun', 'internal')
    ),
    CONSTRAINT email_logs_bounce_type_check CHECK (
        bounce_type IS NULL OR bounce_type IN ('hard', 'soft', 'block')
    )
);

-- Indexes
CREATE INDEX idx_email_logs_notification ON email_logs(notification_id);
CREATE INDEX idx_email_logs_delivery ON email_logs(notification_delivery_id);
CREATE INDEX idx_email_logs_to ON email_logs(to_address);
CREATE INDEX idx_email_logs_from ON email_logs(from_address);
CREATE INDEX idx_email_logs_provider_msg ON email_logs(provider_message_id);
CREATE INDEX idx_email_logs_status ON email_logs(status);
CREATE INDEX idx_email_logs_created ON email_logs(created_at);
CREATE INDEX idx_email_logs_bounced ON email_logs(bounce_type)
    WHERE bounce_type IS NOT NULL;
CREATE INDEX idx_email_logs_category ON email_logs(category)
    WHERE category IS NOT NULL;
```

### 6. sms_logs

SMS-specific logging with carrier information.

```sql
CREATE TABLE sms_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    notification_delivery_id UUID REFERENCES notification_deliveries(id) ON DELETE CASCADE,
    notification_id UUID NOT NULL REFERENCES notifications(id) ON DELETE CASCADE,

    -- Phone numbers
    from_number VARCHAR(20) NOT NULL,
    to_number VARCHAR(20) NOT NULL,
    to_number_formatted VARCHAR(25),

    -- Content
    body TEXT NOT NULL,
    body_length INTEGER NOT NULL,
    segment_count INTEGER DEFAULT 1,
    encoding VARCHAR(20) DEFAULT 'GSM-7',
    -- GSM-7, UCS-2

    -- Media (MMS)
    is_mms BOOLEAN DEFAULT false,
    media_urls JSONB,
    media_count INTEGER DEFAULT 0,

    -- Provider details
    provider VARCHAR(50) NOT NULL DEFAULT 'twilio',
    provider_message_sid VARCHAR(50),
    provider_account_sid VARCHAR(50),

    -- Carrier information
    carrier_name VARCHAR(100),
    carrier_type VARCHAR(50),
    -- mobile, landline, voip
    carrier_country VARCHAR(2),
    carrier_network_code VARCHAR(10),

    -- Number lookup
    number_lookup_performed BOOLEAN DEFAULT false,
    number_type VARCHAR(20),
    number_valid BOOLEAN,

    -- Status
    status VARCHAR(30) DEFAULT 'pending',
    -- pending, queued, sending, sent, delivered, failed, undelivered

    -- Timing
    queued_at TIMESTAMP WITH TIME ZONE,
    sent_at TIMESTAMP WITH TIME ZONE,
    delivered_at TIMESTAMP WITH TIME ZONE,
    failed_at TIMESTAMP WITH TIME ZONE,

    -- Error details
    error_code INTEGER,
    error_message TEXT,
    error_details JSONB,

    -- Delivery receipts
    delivery_status VARCHAR(30),
    delivery_timestamp TIMESTAMP WITH TIME ZONE,

    -- Cost tracking
    cost_amount DECIMAL(10,6),
    cost_currency VARCHAR(3) DEFAULT 'USD',
    cost_per_segment DECIMAL(10,6),

    -- Direction (for future inbound support)
    direction VARCHAR(10) DEFAULT 'outbound',
    -- outbound, inbound

    -- Opt-out tracking
    triggered_opt_out BOOLEAN DEFAULT false,
    opt_out_keyword VARCHAR(20),

    -- Metadata
    messaging_service_sid VARCHAR(50),

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT sms_logs_provider_check CHECK (
        provider IN ('twilio', 'bandwidth', 'plivo', 'internal')
    ),
    CONSTRAINT sms_logs_direction_check CHECK (
        direction IN ('outbound', 'inbound')
    ),
    CONSTRAINT sms_logs_encoding_check CHECK (
        encoding IN ('GSM-7', 'UCS-2')
    )
);

-- Indexes
CREATE INDEX idx_sms_logs_notification ON sms_logs(notification_id);
CREATE INDEX idx_sms_logs_delivery ON sms_logs(notification_delivery_id);
CREATE INDEX idx_sms_logs_to ON sms_logs(to_number);
CREATE INDEX idx_sms_logs_from ON sms_logs(from_number);
CREATE INDEX idx_sms_logs_provider_sid ON sms_logs(provider_message_sid);
CREATE INDEX idx_sms_logs_status ON sms_logs(status);
CREATE INDEX idx_sms_logs_created ON sms_logs(created_at);
CREATE INDEX idx_sms_logs_carrier ON sms_logs(carrier_name)
    WHERE carrier_name IS NOT NULL;
```

### 7. push_notification_logs

Push notification logging for mobile and web.

```sql
CREATE TABLE push_notification_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    notification_delivery_id UUID REFERENCES notification_deliveries(id) ON DELETE CASCADE,
    notification_id UUID NOT NULL REFERENCES notifications(id) ON DELETE CASCADE,

    -- Device information
    device_token VARCHAR(500) NOT NULL,
    device_token_hash VARCHAR(64),
    device_type VARCHAR(20) NOT NULL,
    -- ios, android, web
    device_id UUID,
    user_id UUID REFERENCES users(id),

    -- Platform details
    platform VARCHAR(20) NOT NULL,
    -- apns, fcm, web_push
    app_id VARCHAR(100),
    app_version VARCHAR(20),

    -- Notification content
    title VARCHAR(100),
    body VARCHAR(255),
    subtitle VARCHAR(100),

    -- Payload
    data_payload JSONB,

    -- iOS specific
    apns_priority INTEGER,
    -- 5 (normal) or 10 (immediate)
    apns_push_type VARCHAR(20),
    -- alert, background, voip
    apns_collapse_id VARCHAR(64),
    apns_thread_id VARCHAR(255),
    badge_count INTEGER,
    sound VARCHAR(100),
    content_available BOOLEAN DEFAULT false,
    mutable_content BOOLEAN DEFAULT false,
    category VARCHAR(100),

    -- Android/FCM specific
    fcm_priority VARCHAR(10),
    -- normal, high
    fcm_collapse_key VARCHAR(255),
    fcm_ttl_seconds INTEGER,
    android_channel_id VARCHAR(100),
    android_notification_tag VARCHAR(100),
    android_icon VARCHAR(100),
    android_color VARCHAR(10),
    android_click_action VARCHAR(255),

    -- Web push specific
    web_push_urgency VARCHAR(20),
    -- very-low, low, normal, high
    web_push_topic VARCHAR(100),
    web_push_ttl_seconds INTEGER,

    -- Provider details
    provider VARCHAR(20) NOT NULL,
    provider_message_id VARCHAR(255),
    multicast_id VARCHAR(255),

    -- Status
    status VARCHAR(30) DEFAULT 'pending',
    -- pending, sent, delivered, opened, failed, expired, invalid_token

    -- Timing
    sent_at TIMESTAMP WITH TIME ZONE,
    delivered_at TIMESTAMP WITH TIME ZONE,
    opened_at TIMESTAMP WITH TIME ZONE,
    failed_at TIMESTAMP WITH TIME ZONE,

    -- Engagement
    was_opened BOOLEAN DEFAULT false,
    opened_timestamp TIMESTAMP WITH TIME ZONE,
    action_taken VARCHAR(100),

    -- Error details
    error_code VARCHAR(50),
    error_message TEXT,
    error_details JSONB,

    -- Token status (for cleanup)
    token_valid BOOLEAN DEFAULT true,
    token_invalidated_at TIMESTAMP WITH TIME ZONE,
    unregistered BOOLEAN DEFAULT false,

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT pnl_device_type_check CHECK (
        device_type IN ('ios', 'android', 'web')
    ),
    CONSTRAINT pnl_platform_check CHECK (
        platform IN ('apns', 'fcm', 'web_push')
    ),
    CONSTRAINT pnl_provider_check CHECK (
        provider IN ('firebase', 'apns', 'web_push')
    )
);

-- Indexes
CREATE INDEX idx_pnl_notification ON push_notification_logs(notification_id);
CREATE INDEX idx_pnl_delivery ON push_notification_logs(notification_delivery_id);
CREATE INDEX idx_pnl_device_token ON push_notification_logs(device_token_hash);
CREATE INDEX idx_pnl_user ON push_notification_logs(user_id);
CREATE INDEX idx_pnl_device ON push_notification_logs(device_id);
CREATE INDEX idx_pnl_platform ON push_notification_logs(platform);
CREATE INDEX idx_pnl_status ON push_notification_logs(status);
CREATE INDEX idx_pnl_created ON push_notification_logs(created_at);
CREATE INDEX idx_pnl_invalid_tokens ON push_notification_logs(device_token_hash)
    WHERE token_valid = false;
```

### 8. in_app_notifications

In-app notification tracking.

```sql
CREATE TABLE in_app_notifications (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    notification_id UUID REFERENCES notifications(id) ON DELETE CASCADE,

    -- Recipient
    user_id UUID NOT NULL REFERENCES users(id),

    -- Content
    title VARCHAR(255) NOT NULL,
    body TEXT NOT NULL,
    icon VARCHAR(50),
    icon_color VARCHAR(20),

    -- Action
    action_url VARCHAR(500),
    action_label VARCHAR(100),
    action_type VARCHAR(30),
    -- navigate, modal, external, dismiss
    action_data JSONB,

    -- Context
    loan_application_id UUID REFERENCES loan_applications(id),
    entity_type VARCHAR(50),
    entity_id UUID,

    -- Categorization
    category VARCHAR(50) NOT NULL,
    priority VARCHAR(20) DEFAULT 'normal',

    -- Display rules
    persistent BOOLEAN DEFAULT false,
    dismissible BOOLEAN DEFAULT true,
    expires_at TIMESTAMP WITH TIME ZONE,

    -- Status
    status VARCHAR(20) DEFAULT 'unread',
    -- unread, read, archived, dismissed, expired, actioned

    -- Timing
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    read_at TIMESTAMP WITH TIME ZONE,
    archived_at TIMESTAMP WITH TIME ZONE,
    dismissed_at TIMESTAMP WITH TIME ZONE,
    actioned_at TIMESTAMP WITH TIME ZONE,

    -- Grouping
    group_key VARCHAR(100),
    group_count INTEGER DEFAULT 1,

    -- Metadata
    metadata JSONB DEFAULT '{}',

    CONSTRAINT ian_status_check CHECK (
        status IN ('unread', 'read', 'archived', 'dismissed', 'expired', 'actioned')
    ),
    CONSTRAINT ian_category_check CHECK (
        category IN (
            'loan_update', 'document', 'task', 'message', 'approval',
            'system', 'alert', 'reminder', 'milestone'
        )
    )
);

-- Indexes
CREATE INDEX idx_ian_user ON in_app_notifications(user_id);
CREATE INDEX idx_ian_user_status ON in_app_notifications(user_id, status);
CREATE INDEX idx_ian_user_unread ON in_app_notifications(user_id, created_at)
    WHERE status = 'unread';
CREATE INDEX idx_ian_notification ON in_app_notifications(notification_id);
CREATE INDEX idx_ian_loan ON in_app_notifications(loan_application_id);
CREATE INDEX idx_ian_category ON in_app_notifications(category);
CREATE INDEX idx_ian_expires ON in_app_notifications(expires_at)
    WHERE expires_at IS NOT NULL;
CREATE INDEX idx_ian_group ON in_app_notifications(group_key)
    WHERE group_key IS NOT NULL;
```

### 9. notification_preferences

User notification preferences by channel and category.

```sql
CREATE TABLE notification_preferences (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Owner
    user_id UUID NOT NULL REFERENCES users(id),

    -- Global settings
    notifications_enabled BOOLEAN DEFAULT true,

    -- Channel preferences (global)
    email_enabled BOOLEAN DEFAULT true,
    sms_enabled BOOLEAN DEFAULT true,
    push_enabled BOOLEAN DEFAULT true,
    in_app_enabled BOOLEAN DEFAULT true,

    -- Quiet hours
    quiet_hours_enabled BOOLEAN DEFAULT false,
    quiet_hours_start TIME,
    quiet_hours_end TIME,
    quiet_hours_timezone VARCHAR(50),
    quiet_hours_days JSONB DEFAULT '[1,2,3,4,5,6,0]',
    -- 0 = Sunday, 6 = Saturday

    -- Critical override
    allow_critical_during_quiet_hours BOOLEAN DEFAULT true,

    -- Frequency preferences
    digest_enabled BOOLEAN DEFAULT false,
    digest_frequency VARCHAR(20),
    -- daily, weekly
    digest_day_of_week INTEGER,
    -- 0-6, for weekly
    digest_time TIME,
    digest_timezone VARCHAR(50),

    -- Category preferences (JSONB for flexibility)
    category_preferences JSONB DEFAULT '{}',
    -- {
    --   "loan_status": {"email": true, "sms": true, "push": true, "in_app": true},
    --   "document_request": {"email": true, "sms": false, "push": true, "in_app": true},
    --   "marketing": {"email": false, "sms": false, "push": false, "in_app": false}
    -- }

    -- Template-specific overrides
    template_overrides JSONB DEFAULT '{}',
    -- {"LOAN_APPROVED": {"sms": false}, "PAYMENT_REMINDER": {"email": false}}

    -- Contact preferences
    preferred_email VARCHAR(255),
    preferred_phone VARCHAR(20),

    -- Language
    preferred_language VARCHAR(10) DEFAULT 'en',

    -- Unsubscribe tokens
    email_unsubscribe_token UUID DEFAULT gen_random_uuid(),
    sms_unsubscribe_token UUID DEFAULT gen_random_uuid(),

    -- Unsubscribe tracking
    email_unsubscribed_at TIMESTAMP WITH TIME ZONE,
    email_unsubscribe_reason TEXT,
    sms_unsubscribed_at TIMESTAMP WITH TIME ZONE,
    sms_unsubscribe_reason TEXT,

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT np_user_unique UNIQUE (user_id),
    CONSTRAINT np_digest_frequency_check CHECK (
        digest_frequency IS NULL OR digest_frequency IN ('daily', 'weekly')
    )
);

-- Indexes
CREATE INDEX idx_np_user ON notification_preferences(user_id);
CREATE INDEX idx_np_email_token ON notification_preferences(email_unsubscribe_token);
CREATE INDEX idx_np_sms_token ON notification_preferences(sms_unsubscribe_token);
CREATE INDEX idx_np_quiet_hours ON notification_preferences(quiet_hours_enabled, quiet_hours_timezone)
    WHERE quiet_hours_enabled = true;
```

### 10. communication_consent_records

Tracks consent for communications (regulatory compliance).

```sql
CREATE TABLE communication_consent_records (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Subject
    user_id UUID REFERENCES users(id),
    email_address VARCHAR(255),
    phone_number VARCHAR(20),

    -- Consent type
    consent_type VARCHAR(50) NOT NULL,
    -- marketing_email, marketing_sms, transactional_email,
    -- transactional_sms, push, automated_calls

    channel VARCHAR(20) NOT NULL,
    -- email, sms, push, voice

    -- Consent status
    consented BOOLEAN NOT NULL,

    -- Consent source
    consent_source VARCHAR(50) NOT NULL,
    -- web_form, application, verbal, written, api, import, preference_center
    source_details JSONB,

    -- Consent capture
    consent_text TEXT,
    consent_document_id UUID,
    ip_address VARCHAR(45),
    user_agent TEXT,

    -- Legal basis (GDPR)
    legal_basis VARCHAR(50),
    -- consent, contract, legal_obligation, vital_interests,
    -- public_task, legitimate_interests

    -- Timing
    consented_at TIMESTAMP WITH TIME ZONE NOT NULL,
    expires_at TIMESTAMP WITH TIME ZONE,
    withdrawn_at TIMESTAMP WITH TIME ZONE,

    -- Withdrawal details
    withdrawal_source VARCHAR(50),
    withdrawal_reason TEXT,
    withdrawal_ip_address VARCHAR(45),

    -- Verification
    double_opt_in_required BOOLEAN DEFAULT false,
    double_opt_in_sent_at TIMESTAMP WITH TIME ZONE,
    double_opt_in_confirmed_at TIMESTAMP WITH TIME ZONE,
    double_opt_in_token VARCHAR(100),

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT ccr_consent_type_check CHECK (
        consent_type IN (
            'marketing_email', 'marketing_sms', 'transactional_email',
            'transactional_sms', 'push', 'automated_calls', 'any_email', 'any_sms'
        )
    ),
    CONSTRAINT ccr_channel_check CHECK (
        channel IN ('email', 'sms', 'push', 'voice')
    ),
    CONSTRAINT ccr_subject_check CHECK (
        user_id IS NOT NULL OR email_address IS NOT NULL OR phone_number IS NOT NULL
    )
);

-- Indexes
CREATE INDEX idx_ccr_user ON communication_consent_records(user_id);
CREATE INDEX idx_ccr_email ON communication_consent_records(email_address)
    WHERE email_address IS NOT NULL;
CREATE INDEX idx_ccr_phone ON communication_consent_records(phone_number)
    WHERE phone_number IS NOT NULL;
CREATE INDEX idx_ccr_type ON communication_consent_records(consent_type);
CREATE INDEX idx_ccr_active ON communication_consent_records(user_id, consent_type, consented)
    WHERE withdrawn_at IS NULL;
CREATE INDEX idx_ccr_double_opt_in ON communication_consent_records(double_opt_in_token)
    WHERE double_opt_in_token IS NOT NULL;
```

### 11. message_threads

Secure messaging threads between participants.

```sql
CREATE TABLE message_threads (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Thread identification
    thread_number VARCHAR(20) NOT NULL,
    subject VARCHAR(255) NOT NULL,

    -- Context
    loan_application_id UUID REFERENCES loan_applications(id),
    entity_type VARCHAR(50),
    entity_id UUID,

    -- Thread type
    thread_type VARCHAR(30) DEFAULT 'conversation',
    -- conversation, support, document_request, task_discussion,
    -- escalation, inquiry

    -- Priority
    priority VARCHAR(20) DEFAULT 'normal',
    -- low, normal, high, urgent

    -- Status
    status VARCHAR(20) DEFAULT 'active',
    -- active, archived, closed, locked

    -- Participants summary
    participant_count INTEGER DEFAULT 0,

    -- Message counts
    message_count INTEGER DEFAULT 0,
    unread_count_total INTEGER DEFAULT 0,

    -- Last activity
    last_message_at TIMESTAMP WITH TIME ZONE,
    last_message_by UUID REFERENCES users(id),
    last_message_preview VARCHAR(255),

    -- Auto-close rules
    auto_close_enabled BOOLEAN DEFAULT false,
    auto_close_after_days INTEGER,
    auto_close_warning_sent_at TIMESTAMP WITH TIME ZONE,

    -- Compliance
    contains_pii BOOLEAN DEFAULT false,
    contains_npi BOOLEAN DEFAULT false,
    retention_category VARCHAR(50) DEFAULT 'standard',
    retention_until TIMESTAMP WITH TIME ZONE,

    -- Metadata
    tags JSONB DEFAULT '[]',
    metadata JSONB DEFAULT '{}',

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    closed_at TIMESTAMP WITH TIME ZONE,
    closed_by UUID REFERENCES users(id),
    archived_at TIMESTAMP WITH TIME ZONE,
    archived_by UUID REFERENCES users(id),

    CONSTRAINT mt_thread_number_unique UNIQUE (thread_number),
    CONSTRAINT mt_type_check CHECK (
        thread_type IN (
            'conversation', 'support', 'document_request',
            'task_discussion', 'escalation', 'inquiry', 'internal'
        )
    ),
    CONSTRAINT mt_priority_check CHECK (
        priority IN ('low', 'normal', 'high', 'urgent')
    ),
    CONSTRAINT mt_status_check CHECK (
        status IN ('active', 'archived', 'closed', 'locked')
    )
);

-- Indexes
CREATE INDEX idx_mt_thread_number ON message_threads(thread_number);
CREATE INDEX idx_mt_loan ON message_threads(loan_application_id);
CREATE INDEX idx_mt_entity ON message_threads(entity_type, entity_id);
CREATE INDEX idx_mt_status ON message_threads(status);
CREATE INDEX idx_mt_last_message ON message_threads(last_message_at DESC);
CREATE INDEX idx_mt_created ON message_threads(created_at);
CREATE INDEX idx_mt_tags ON message_threads USING gin(tags);
```

### 12. thread_participants

Tracks participants in message threads.

```sql
CREATE TABLE thread_participants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    thread_id UUID NOT NULL REFERENCES message_threads(id) ON DELETE CASCADE,

    -- Participant
    user_id UUID REFERENCES users(id),
    participant_type VARCHAR(30) NOT NULL,
    -- borrower, co_borrower, loan_officer, processor, underwriter,
    -- closer, partner, system

    -- External participant (non-user)
    external_name VARCHAR(255),
    external_email VARCHAR(255),
    external_phone VARCHAR(20),
    external_identifier VARCHAR(100),

    -- Role in thread
    role VARCHAR(30) DEFAULT 'participant',
    -- owner, moderator, participant, observer, cc

    -- Permissions
    can_reply BOOLEAN DEFAULT true,
    can_add_attachments BOOLEAN DEFAULT true,
    can_add_participants BOOLEAN DEFAULT false,
    can_close_thread BOOLEAN DEFAULT false,

    -- Read status
    last_read_at TIMESTAMP WITH TIME ZONE,
    last_read_message_id UUID,
    unread_count INTEGER DEFAULT 0,

    -- Notification preferences for this thread
    mute_notifications BOOLEAN DEFAULT false,
    muted_until TIMESTAMP WITH TIME ZONE,
    notification_frequency VARCHAR(20) DEFAULT 'immediate',
    -- immediate, hourly, daily, none

    -- Status
    status VARCHAR(20) DEFAULT 'active',
    -- active, left, removed, blocked

    -- Audit fields
    joined_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    added_by UUID REFERENCES users(id),
    left_at TIMESTAMP WITH TIME ZONE,
    removed_at TIMESTAMP WITH TIME ZONE,
    removed_by UUID REFERENCES users(id),

    CONSTRAINT tp_thread_user_unique UNIQUE (thread_id, user_id),
    CONSTRAINT tp_participant_type_check CHECK (
        participant_type IN (
            'borrower', 'co_borrower', 'loan_officer', 'processor',
            'underwriter', 'closer', 'partner', 'system', 'external'
        )
    ),
    CONSTRAINT tp_role_check CHECK (
        role IN ('owner', 'moderator', 'participant', 'observer', 'cc')
    ),
    CONSTRAINT tp_status_check CHECK (
        status IN ('active', 'left', 'removed', 'blocked')
    ),
    CONSTRAINT tp_participant_check CHECK (
        user_id IS NOT NULL OR external_email IS NOT NULL
    )
);

-- Indexes
CREATE INDEX idx_tp_thread ON thread_participants(thread_id);
CREATE INDEX idx_tp_user ON thread_participants(user_id);
CREATE INDEX idx_tp_user_threads ON thread_participants(user_id, status)
    WHERE status = 'active';
CREATE INDEX idx_tp_unread ON thread_participants(user_id, unread_count)
    WHERE unread_count > 0;
CREATE INDEX idx_tp_external ON thread_participants(external_email)
    WHERE external_email IS NOT NULL;
```

### 13. messages

Individual messages within threads.

```sql
CREATE TABLE messages (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    thread_id UUID NOT NULL REFERENCES message_threads(id) ON DELETE CASCADE,

    -- Message identification
    message_number INTEGER NOT NULL,

    -- Sender
    sender_id UUID REFERENCES users(id),
    sender_type VARCHAR(30) NOT NULL,
    sender_name VARCHAR(255),
    sender_email VARCHAR(255),

    -- Content
    body TEXT NOT NULL,
    body_html TEXT,
    body_format VARCHAR(20) DEFAULT 'plain',
    -- plain, html, markdown

    -- Reply context
    reply_to_message_id UUID REFERENCES messages(id),
    reply_preview VARCHAR(255),

    -- Quoted content
    quoted_message_id UUID REFERENCES messages(id),
    quoted_text VARCHAR(500),

    -- Message type
    message_type VARCHAR(30) DEFAULT 'message',
    -- message, system, notification, auto_reply, forwarded

    -- Status
    status VARCHAR(20) DEFAULT 'active',
    -- draft, active, edited, deleted, hidden, flagged

    -- Delivery
    delivery_status VARCHAR(30) DEFAULT 'sent',
    -- draft, sent, delivered, read

    -- Edit tracking
    is_edited BOOLEAN DEFAULT false,
    edited_at TIMESTAMP WITH TIME ZONE,
    edit_count INTEGER DEFAULT 0,
    original_body TEXT,

    -- Attachments summary
    has_attachments BOOLEAN DEFAULT false,
    attachment_count INTEGER DEFAULT 0,

    -- Mentions
    mentions JSONB DEFAULT '[]',
    -- [{"user_id": "...", "name": "...", "position": 0}]

    -- Reactions (simple)
    reactions JSONB DEFAULT '{}',
    -- {"thumbs_up": ["user_id_1", "user_id_2"], "heart": ["user_id_3"]}

    -- Compliance flags
    contains_pii BOOLEAN DEFAULT false,
    contains_npi BOOLEAN DEFAULT false,
    flagged_for_review BOOLEAN DEFAULT false,
    reviewed_at TIMESTAMP WITH TIME ZONE,
    reviewed_by UUID REFERENCES users(id),

    -- Read receipts summary
    read_by_count INTEGER DEFAULT 0,

    -- Email integration
    originated_from_email BOOLEAN DEFAULT false,
    email_message_id VARCHAR(255),
    email_in_reply_to VARCHAR(255),

    -- Metadata
    metadata JSONB DEFAULT '{}',

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP WITH TIME ZONE,
    deleted_by UUID REFERENCES users(id),

    CONSTRAINT msg_thread_number_unique UNIQUE (thread_id, message_number),
    CONSTRAINT msg_sender_type_check CHECK (
        sender_type IN (
            'borrower', 'co_borrower', 'loan_officer', 'processor',
            'underwriter', 'closer', 'partner', 'system', 'external'
        )
    ),
    CONSTRAINT msg_type_check CHECK (
        message_type IN ('message', 'system', 'notification', 'auto_reply', 'forwarded')
    ),
    CONSTRAINT msg_status_check CHECK (
        status IN ('draft', 'active', 'edited', 'deleted', 'hidden', 'flagged')
    )
);

-- Indexes
CREATE INDEX idx_msg_thread ON messages(thread_id);
CREATE INDEX idx_msg_thread_order ON messages(thread_id, message_number);
CREATE INDEX idx_msg_sender ON messages(sender_id);
CREATE INDEX idx_msg_created ON messages(created_at);
CREATE INDEX idx_msg_reply_to ON messages(reply_to_message_id)
    WHERE reply_to_message_id IS NOT NULL;
CREATE INDEX idx_msg_email ON messages(email_message_id)
    WHERE email_message_id IS NOT NULL;
CREATE INDEX idx_msg_flagged ON messages(flagged_for_review)
    WHERE flagged_for_review = true;
CREATE INDEX idx_msg_status ON messages(status);
CREATE INDEX idx_msg_mentions ON messages USING gin(mentions);
```

### 14. message_read_receipts

Tracks message read status per participant.

```sql
CREATE TABLE message_read_receipts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    message_id UUID NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id),

    read_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    -- Read context
    read_on_device VARCHAR(30),
    -- web, ios, android

    CONSTRAINT mrr_message_user_unique UNIQUE (message_id, user_id)
);

-- Indexes
CREATE INDEX idx_mrr_message ON message_read_receipts(message_id);
CREATE INDEX idx_mrr_user ON message_read_receipts(user_id);
```

### 15. message_attachments

Attachments on messages.

```sql
CREATE TABLE message_attachments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    message_id UUID NOT NULL REFERENCES messages(id) ON DELETE CASCADE,
    thread_id UUID NOT NULL REFERENCES message_threads(id),

    -- File information
    file_name VARCHAR(255) NOT NULL,
    original_file_name VARCHAR(255) NOT NULL,
    file_extension VARCHAR(20),
    mime_type VARCHAR(100) NOT NULL,
    file_size_bytes INTEGER NOT NULL,

    -- Storage
    storage_provider VARCHAR(30) DEFAULT 's3',
    storage_bucket VARCHAR(255),
    storage_key VARCHAR(500),
    storage_region VARCHAR(50),

    -- Encryption
    is_encrypted BOOLEAN DEFAULT true,
    encryption_key_id UUID,

    -- Checksums
    checksum_sha256 VARCHAR(64),

    -- Virus scan
    virus_scan_status VARCHAR(20) DEFAULT 'pending',
    -- pending, clean, infected, error
    virus_scan_completed_at TIMESTAMP WITH TIME ZONE,
    virus_scan_details JSONB,

    -- Preview/thumbnail
    has_preview BOOLEAN DEFAULT false,
    preview_storage_key VARCHAR(500),

    -- Download tracking
    download_count INTEGER DEFAULT 0,
    last_downloaded_at TIMESTAMP WITH TIME ZONE,
    last_downloaded_by UUID REFERENCES users(id),

    -- Access control
    access_level VARCHAR(20) DEFAULT 'thread',
    -- thread (all participants), restricted (explicit list)
    allowed_users JSONB,

    -- Status
    status VARCHAR(20) DEFAULT 'active',
    -- uploading, processing, active, deleted, quarantined

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    uploaded_by UUID NOT NULL REFERENCES users(id),
    deleted_at TIMESTAMP WITH TIME ZONE,
    deleted_by UUID REFERENCES users(id),

    CONSTRAINT ma_storage_provider_check CHECK (
        storage_provider IN ('s3', 'azure_blob', 'gcs')
    ),
    CONSTRAINT ma_virus_status_check CHECK (
        virus_scan_status IN ('pending', 'scanning', 'clean', 'infected', 'error')
    ),
    CONSTRAINT ma_status_check CHECK (
        status IN ('uploading', 'processing', 'active', 'deleted', 'quarantined')
    )
);

-- Indexes
CREATE INDEX idx_ma_message ON message_attachments(message_id);
CREATE INDEX idx_ma_thread ON message_attachments(thread_id);
CREATE INDEX idx_ma_storage ON message_attachments(storage_provider, storage_key);
CREATE INDEX idx_ma_status ON message_attachments(status);
CREATE INDEX idx_ma_virus ON message_attachments(virus_scan_status)
    WHERE virus_scan_status = 'pending';
CREATE INDEX idx_ma_uploaded_by ON message_attachments(uploaded_by);
```

### 16. tasks

Task management for loan processing workflows.

```sql
CREATE TABLE tasks (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Task identification
    task_number VARCHAR(20) NOT NULL,

    -- Context
    loan_application_id UUID REFERENCES loan_applications(id),
    entity_type VARCHAR(50),
    entity_id UUID,

    -- Task details
    title VARCHAR(255) NOT NULL,
    description TEXT,
    instructions TEXT,

    -- Task type and category
    task_type VARCHAR(50) NOT NULL,
    -- document_collection, review, approval, verification,
    -- data_entry, quality_check, disclosure, closing
    category VARCHAR(50),

    -- Priority and urgency
    priority VARCHAR(20) DEFAULT 'normal',
    -- low, normal, high, critical
    is_urgent BOOLEAN DEFAULT false,
    urgency_reason TEXT,

    -- Source
    source VARCHAR(30) DEFAULT 'manual',
    -- manual, automated, workflow, condition, external
    source_workflow_id UUID,
    source_condition_id UUID,

    -- Parent task (for subtasks)
    parent_task_id UUID REFERENCES tasks(id),
    subtask_order INTEGER,

    -- Template reference
    task_template_id UUID,

    -- Dependencies
    depends_on_task_ids JSONB DEFAULT '[]',
    blocked_by_task_ids JSONB DEFAULT '[]',

    -- Timing
    due_date DATE,
    due_datetime TIMESTAMP WITH TIME ZONE,
    sla_deadline TIMESTAMP WITH TIME ZONE,
    started_at TIMESTAMP WITH TIME ZONE,
    completed_at TIMESTAMP WITH TIME ZONE,

    -- SLA tracking
    sla_rule_id UUID,
    sla_status VARCHAR(20) DEFAULT 'on_track',
    -- on_track, at_risk, breached, paused
    sla_warning_sent_at TIMESTAMP WITH TIME ZONE,
    sla_breach_notified_at TIMESTAMP WITH TIME ZONE,

    -- Status
    status VARCHAR(30) DEFAULT 'pending',
    -- pending, assigned, in_progress, on_hold, blocked,
    -- completed, cancelled, escalated

    -- Progress
    progress_percentage INTEGER DEFAULT 0,

    -- Assignment summary
    assigned_to_count INTEGER DEFAULT 0,
    primary_assignee_id UUID REFERENCES users(id),

    -- Completion
    completed_by UUID REFERENCES users(id),
    completion_notes TEXT,
    completion_outcome VARCHAR(30),
    -- completed, completed_with_issues, not_required, delegated

    -- Escalation
    escalation_level INTEGER DEFAULT 0,
    escalated_at TIMESTAMP WITH TIME ZONE,
    escalated_to UUID REFERENCES users(id),
    escalation_reason TEXT,

    -- Related items
    related_document_ids JSONB DEFAULT '[]',
    related_condition_ids JSONB DEFAULT '[]',

    -- Discussion
    thread_id UUID REFERENCES message_threads(id),
    comment_count INTEGER DEFAULT 0,

    -- Checklist summary
    has_checklist BOOLEAN DEFAULT false,
    checklist_total INTEGER DEFAULT 0,
    checklist_completed INTEGER DEFAULT 0,

    -- Recurring task
    is_recurring BOOLEAN DEFAULT false,
    recurrence_rule JSONB,
    -- {"frequency": "daily", "interval": 1, "end_date": "..."}
    recurrence_parent_id UUID REFERENCES tasks(id),

    -- External reference
    external_system VARCHAR(50),
    external_id VARCHAR(100),

    -- Metadata
    tags JSONB DEFAULT '[]',
    custom_fields JSONB DEFAULT '{}',
    metadata JSONB DEFAULT '{}',

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_by UUID REFERENCES users(id),
    deleted_at TIMESTAMP WITH TIME ZONE,
    deleted_by UUID REFERENCES users(id),

    CONSTRAINT tasks_task_number_unique UNIQUE (task_number),
    CONSTRAINT tasks_type_check CHECK (
        task_type IN (
            'document_collection', 'document_review', 'approval',
            'verification', 'data_entry', 'quality_check', 'disclosure',
            'closing', 'follow_up', 'communication', 'other'
        )
    ),
    CONSTRAINT tasks_priority_check CHECK (
        priority IN ('low', 'normal', 'high', 'critical')
    ),
    CONSTRAINT tasks_status_check CHECK (
        status IN (
            'pending', 'assigned', 'in_progress', 'on_hold', 'blocked',
            'completed', 'cancelled', 'escalated'
        )
    ),
    CONSTRAINT tasks_sla_status_check CHECK (
        sla_status IN ('on_track', 'at_risk', 'breached', 'paused', 'not_applicable')
    ),
    CONSTRAINT tasks_progress_check CHECK (
        progress_percentage >= 0 AND progress_percentage <= 100
    )
);

-- Indexes
CREATE INDEX idx_tasks_number ON tasks(task_number);
CREATE INDEX idx_tasks_loan ON tasks(loan_application_id);
CREATE INDEX idx_tasks_entity ON tasks(entity_type, entity_id);
CREATE INDEX idx_tasks_type ON tasks(task_type);
CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_tasks_assignee ON tasks(primary_assignee_id);
CREATE INDEX idx_tasks_due ON tasks(due_datetime) WHERE status NOT IN ('completed', 'cancelled');
CREATE INDEX idx_tasks_sla ON tasks(sla_deadline, sla_status)
    WHERE sla_deadline IS NOT NULL AND status NOT IN ('completed', 'cancelled');
CREATE INDEX idx_tasks_parent ON tasks(parent_task_id) WHERE parent_task_id IS NOT NULL;
CREATE INDEX idx_tasks_created ON tasks(created_at);
CREATE INDEX idx_tasks_priority ON tasks(priority, due_datetime)
    WHERE status NOT IN ('completed', 'cancelled');
CREATE INDEX idx_tasks_tags ON tasks USING gin(tags);
CREATE INDEX idx_tasks_blocked ON tasks USING gin(blocked_by_task_ids)
    WHERE jsonb_array_length(blocked_by_task_ids) > 0;
```

### 17. task_assignments

Tracks task assignments to users or teams.

```sql
CREATE TABLE task_assignments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id UUID NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,

    -- Assignee
    user_id UUID REFERENCES users(id),
    team_id UUID REFERENCES teams(id),
    role_type VARCHAR(50),
    -- Assign to anyone with this role on the loan

    -- Assignment details
    is_primary BOOLEAN DEFAULT false,
    assignment_type VARCHAR(30) DEFAULT 'assigned',
    -- assigned, delegated, escalated, cc

    -- Assignment source
    assigned_by UUID REFERENCES users(id),
    assigned_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    assignment_reason TEXT,

    -- From delegation
    delegated_from UUID REFERENCES users(id),
    delegation_reason TEXT,

    -- Response tracking
    acknowledged BOOLEAN DEFAULT false,
    acknowledged_at TIMESTAMP WITH TIME ZONE,
    accepted BOOLEAN,
    accepted_at TIMESTAMP WITH TIME ZONE,
    declined_at TIMESTAMP WITH TIME ZONE,
    decline_reason TEXT,

    -- Work tracking
    started_at TIMESTAMP WITH TIME ZONE,
    time_spent_minutes INTEGER DEFAULT 0,

    -- Completion
    completed BOOLEAN DEFAULT false,
    completed_at TIMESTAMP WITH TIME ZONE,
    completion_notes TEXT,

    -- Status
    status VARCHAR(20) DEFAULT 'active',
    -- active, completed, removed, reassigned

    -- Notifications
    notification_sent_at TIMESTAMP WITH TIME ZONE,
    reminder_count INTEGER DEFAULT 0,
    last_reminder_at TIMESTAMP WITH TIME ZONE,

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    removed_at TIMESTAMP WITH TIME ZONE,
    removed_by UUID REFERENCES users(id),

    CONSTRAINT ta_assignment_type_check CHECK (
        assignment_type IN ('assigned', 'delegated', 'escalated', 'cc')
    ),
    CONSTRAINT ta_status_check CHECK (
        status IN ('active', 'completed', 'removed', 'reassigned')
    ),
    CONSTRAINT ta_assignee_check CHECK (
        user_id IS NOT NULL OR team_id IS NOT NULL OR role_type IS NOT NULL
    )
);

-- Indexes
CREATE INDEX idx_ta_task ON task_assignments(task_id);
CREATE INDEX idx_ta_user ON task_assignments(user_id);
CREATE INDEX idx_ta_team ON task_assignments(team_id);
CREATE INDEX idx_ta_user_active ON task_assignments(user_id, status)
    WHERE status = 'active';
CREATE INDEX idx_ta_primary ON task_assignments(task_id)
    WHERE is_primary = true;
CREATE INDEX idx_ta_unacknowledged ON task_assignments(user_id, created_at)
    WHERE acknowledged = false AND status = 'active';
```

### 18. task_comments

Comments and activity on tasks.

```sql
CREATE TABLE task_comments (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id UUID NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,

    -- Author
    user_id UUID NOT NULL REFERENCES users(id),

    -- Content
    comment_type VARCHAR(30) DEFAULT 'comment',
    -- comment, status_change, assignment, note, question, answer
    body TEXT NOT NULL,
    body_html TEXT,

    -- Status change details
    old_status VARCHAR(30),
    new_status VARCHAR(30),
    status_change_reason TEXT,

    -- Assignment change details
    assignment_change JSONB,
    -- {"type": "assigned", "user_id": "...", "user_name": "..."}

    -- Attachments
    has_attachments BOOLEAN DEFAULT false,
    attachments JSONB DEFAULT '[]',
    -- [{"id": "...", "filename": "...", "size": ..., "url": "..."}]

    -- Mentions
    mentions JSONB DEFAULT '[]',
    -- [{"user_id": "...", "name": "..."}]

    -- Visibility
    visibility VARCHAR(20) DEFAULT 'all',
    -- all, internal, assignees_only

    -- Status
    is_edited BOOLEAN DEFAULT false,
    edited_at TIMESTAMP WITH TIME ZONE,
    is_deleted BOOLEAN DEFAULT false,
    deleted_at TIMESTAMP WITH TIME ZONE,
    deleted_by UUID REFERENCES users(id),

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT tc_type_check CHECK (
        comment_type IN (
            'comment', 'status_change', 'assignment', 'note',
            'question', 'answer', 'system'
        )
    ),
    CONSTRAINT tc_visibility_check CHECK (
        visibility IN ('all', 'internal', 'assignees_only')
    )
);

-- Indexes
CREATE INDEX idx_tc_task ON task_comments(task_id);
CREATE INDEX idx_tc_task_order ON task_comments(task_id, created_at);
CREATE INDEX idx_tc_user ON task_comments(user_id);
CREATE INDEX idx_tc_type ON task_comments(comment_type);
CREATE INDEX idx_tc_mentions ON task_comments USING gin(mentions);
```

### 19. task_checklists

Checklist items within tasks.

```sql
CREATE TABLE task_checklists (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    task_id UUID NOT NULL REFERENCES tasks(id) ON DELETE CASCADE,

    -- Checklist item
    item_order INTEGER NOT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT,

    -- Status
    is_completed BOOLEAN DEFAULT false,
    completed_at TIMESTAMP WITH TIME ZONE,
    completed_by UUID REFERENCES users(id),

    -- Required
    is_required BOOLEAN DEFAULT true,

    -- Assignment (optional)
    assigned_to UUID REFERENCES users(id),

    -- Due date (optional)
    due_date DATE,

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID NOT NULL REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_tcl_task ON task_checklists(task_id);
CREATE INDEX idx_tcl_task_order ON task_checklists(task_id, item_order);
CREATE INDEX idx_tcl_assigned ON task_checklists(assigned_to)
    WHERE assigned_to IS NOT NULL;
CREATE INDEX idx_tcl_incomplete ON task_checklists(task_id)
    WHERE is_completed = false;
```

### 20. webhook_endpoints

Partner webhook endpoint registration.

```sql
CREATE TABLE webhook_endpoints (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Owner
    partner_id UUID REFERENCES partners(id),
    organization_id UUID REFERENCES organizations(id),
    created_by_user_id UUID REFERENCES users(id),

    -- Endpoint details
    name VARCHAR(255) NOT NULL,
    description TEXT,
    url VARCHAR(2000) NOT NULL,

    -- HTTP configuration
    http_method VARCHAR(10) DEFAULT 'POST',
    content_type VARCHAR(100) DEFAULT 'application/json',
    custom_headers JSONB DEFAULT '{}',

    -- Authentication
    auth_type VARCHAR(30) DEFAULT 'none',
    -- none, basic, bearer, hmac, oauth2, api_key
    auth_config JSONB,
    -- Encrypted credentials stored separately
    auth_credentials_id UUID,

    -- Signing
    signing_enabled BOOLEAN DEFAULT true,
    signing_algorithm VARCHAR(20) DEFAULT 'hmac-sha256',
    signing_secret_id UUID,
    -- Reference to encrypted secret
    signature_header_name VARCHAR(100) DEFAULT 'X-Webhook-Signature',

    -- Event subscriptions
    subscribed_events JSONB NOT NULL,
    -- ["loan.status_changed", "document.uploaded", "*"]
    event_filters JSONB,
    -- {"loan_application_id": ["uuid1", "uuid2"]}

    -- Delivery settings
    timeout_seconds INTEGER DEFAULT 30,
    max_retries INTEGER DEFAULT 5,
    retry_backoff_type VARCHAR(20) DEFAULT 'exponential',
    -- linear, exponential, fixed
    retry_intervals_seconds JSONB DEFAULT '[60, 300, 900, 3600, 7200]',

    -- Rate limiting
    rate_limit_per_minute INTEGER DEFAULT 60,
    rate_limit_per_hour INTEGER DEFAULT 1000,

    -- Batching
    batching_enabled BOOLEAN DEFAULT false,
    batch_max_size INTEGER DEFAULT 100,
    batch_max_wait_seconds INTEGER DEFAULT 60,

    -- Status
    status VARCHAR(20) DEFAULT 'active',
    -- active, paused, disabled, failed
    disabled_reason TEXT,
    disabled_at TIMESTAMP WITH TIME ZONE,

    -- Health monitoring
    last_success_at TIMESTAMP WITH TIME ZONE,
    last_failure_at TIMESTAMP WITH TIME ZONE,
    consecutive_failures INTEGER DEFAULT 0,
    total_deliveries INTEGER DEFAULT 0,
    successful_deliveries INTEGER DEFAULT 0,
    failed_deliveries INTEGER DEFAULT 0,

    -- Circuit breaker
    circuit_breaker_enabled BOOLEAN DEFAULT true,
    circuit_breaker_threshold INTEGER DEFAULT 10,
    circuit_breaker_open BOOLEAN DEFAULT false,
    circuit_breaker_opened_at TIMESTAMP WITH TIME ZONE,
    circuit_breaker_reset_at TIMESTAMP WITH TIME ZONE,

    -- IP restrictions
    allowed_ips JSONB,
    -- ["192.168.1.0/24", "10.0.0.1"]

    -- Testing
    test_mode BOOLEAN DEFAULT false,
    test_url VARCHAR(2000),

    -- Metadata
    metadata JSONB DEFAULT '{}',
    tags JSONB DEFAULT '[]',

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP WITH TIME ZONE,
    deleted_by UUID REFERENCES users(id),

    CONSTRAINT we_http_method_check CHECK (
        http_method IN ('POST', 'PUT', 'PATCH')
    ),
    CONSTRAINT we_auth_type_check CHECK (
        auth_type IN ('none', 'basic', 'bearer', 'hmac', 'oauth2', 'api_key', 'custom')
    ),
    CONSTRAINT we_status_check CHECK (
        status IN ('active', 'paused', 'disabled', 'failed')
    ),
    CONSTRAINT we_retry_backoff_check CHECK (
        retry_backoff_type IN ('linear', 'exponential', 'fixed')
    )
);

-- Indexes
CREATE INDEX idx_we_partner ON webhook_endpoints(partner_id);
CREATE INDEX idx_we_org ON webhook_endpoints(organization_id);
CREATE INDEX idx_we_status ON webhook_endpoints(status);
CREATE INDEX idx_we_events ON webhook_endpoints USING gin(subscribed_events);
CREATE INDEX idx_we_circuit_breaker ON webhook_endpoints(circuit_breaker_open)
    WHERE circuit_breaker_open = true;
CREATE INDEX idx_we_failures ON webhook_endpoints(consecutive_failures)
    WHERE consecutive_failures > 0;
```

### 21. webhook_deliveries

Individual webhook delivery attempts.

```sql
CREATE TABLE webhook_deliveries (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    endpoint_id UUID NOT NULL REFERENCES webhook_endpoints(id),

    -- Event information
    event_type VARCHAR(100) NOT NULL,
    event_id UUID NOT NULL,
    event_timestamp TIMESTAMP WITH TIME ZONE NOT NULL,

    -- Payload
    payload JSONB NOT NULL,
    payload_size_bytes INTEGER,

    -- Request details
    request_url VARCHAR(2000) NOT NULL,
    request_method VARCHAR(10) NOT NULL,
    request_headers JSONB,
    request_timestamp TIMESTAMP WITH TIME ZONE,

    -- Response details
    response_status_code INTEGER,
    response_headers JSONB,
    response_body TEXT,
    response_body_truncated BOOLEAN DEFAULT false,
    response_timestamp TIMESTAMP WITH TIME ZONE,
    response_time_ms INTEGER,

    -- Signature
    signature_included BOOLEAN,
    signature_value VARCHAR(255),

    -- Status
    status VARCHAR(20) DEFAULT 'pending',
    -- pending, queued, sending, delivered, failed, retrying, abandoned

    -- Retry tracking
    attempt_number INTEGER DEFAULT 1,
    max_attempts INTEGER NOT NULL,
    next_retry_at TIMESTAMP WITH TIME ZONE,

    -- Error details
    error_type VARCHAR(50),
    -- timeout, connection_error, ssl_error, http_error, parse_error
    error_message TEXT,
    error_details JSONB,

    -- Idempotency
    idempotency_key VARCHAR(255) NOT NULL,

    -- Batch information
    batch_id UUID,
    batch_position INTEGER,

    -- Processing time
    queued_at TIMESTAMP WITH TIME ZONE,
    started_at TIMESTAMP WITH TIME ZONE,
    completed_at TIMESTAMP WITH TIME ZONE,

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT wd_status_check CHECK (
        status IN (
            'pending', 'queued', 'sending', 'delivered',
            'failed', 'retrying', 'abandoned'
        )
    ),
    CONSTRAINT wd_error_type_check CHECK (
        error_type IS NULL OR error_type IN (
            'timeout', 'connection_error', 'ssl_error',
            'http_error', 'parse_error', 'rate_limited', 'unknown'
        )
    )
);

-- Indexes
CREATE INDEX idx_wd_endpoint ON webhook_deliveries(endpoint_id);
CREATE INDEX idx_wd_event ON webhook_deliveries(event_type, event_id);
CREATE INDEX idx_wd_status ON webhook_deliveries(status);
CREATE INDEX idx_wd_retry ON webhook_deliveries(next_retry_at)
    WHERE status = 'retrying';
CREATE INDEX idx_wd_idempotency ON webhook_deliveries(idempotency_key);
CREATE INDEX idx_wd_created ON webhook_deliveries(created_at);
CREATE INDEX idx_wd_endpoint_status ON webhook_deliveries(endpoint_id, status);
CREATE INDEX idx_wd_batch ON webhook_deliveries(batch_id)
    WHERE batch_id IS NOT NULL;

-- Partitioning recommendation for high volume
-- Consider partitioning by created_at monthly
```

### 22. webhook_event_log

Audit log of all events eligible for webhooks.

```sql
CREATE TABLE webhook_event_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Event details
    event_type VARCHAR(100) NOT NULL,
    event_version VARCHAR(10) DEFAULT '1.0',

    -- Source
    source_type VARCHAR(50) NOT NULL,
    -- loan_application, document, task, borrower, etc.
    source_id UUID NOT NULL,

    -- Context
    loan_application_id UUID REFERENCES loan_applications(id),
    organization_id UUID,

    -- Payload (the actual event data)
    payload JSONB NOT NULL,

    -- Actor
    triggered_by_user_id UUID REFERENCES users(id),
    triggered_by_system VARCHAR(50),

    -- Processing
    endpoints_matched INTEGER DEFAULT 0,
    deliveries_created INTEGER DEFAULT 0,

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT wel_event_type_check CHECK (
        event_type ~ '^[a-z]+\.[a-z_]+$'
    )
);

-- Indexes
CREATE INDEX idx_wel_event_type ON webhook_event_log(event_type);
CREATE INDEX idx_wel_source ON webhook_event_log(source_type, source_id);
CREATE INDEX idx_wel_loan ON webhook_event_log(loan_application_id);
CREATE INDEX idx_wel_created ON webhook_event_log(created_at);
CREATE INDEX idx_wel_org ON webhook_event_log(organization_id);
```

### 23. suppression_list

Email and SMS suppression management.

```sql
CREATE TABLE suppression_list (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Contact
    contact_type VARCHAR(20) NOT NULL,
    -- email, phone
    contact_value VARCHAR(255) NOT NULL,
    contact_value_hash VARCHAR(64) NOT NULL,
    -- For faster lookups

    -- Suppression type
    suppression_type VARCHAR(30) NOT NULL,
    -- bounce_hard, bounce_soft, complaint, unsubscribe,
    -- invalid, block, manual

    channel VARCHAR(20) NOT NULL,
    -- email, sms

    -- Source
    source VARCHAR(50) NOT NULL,
    -- provider_webhook, user_request, admin, import, api
    source_details JSONB,

    -- Related notification
    notification_id UUID REFERENCES notifications(id),

    -- Bounce/complaint details
    bounce_type VARCHAR(20),
    bounce_code VARCHAR(50),
    complaint_type VARCHAR(50),

    -- Scope
    scope VARCHAR(20) DEFAULT 'global',
    -- global, organization, category
    organization_id UUID,
    category VARCHAR(50),

    -- Expiration (for soft bounces)
    expires_at TIMESTAMP WITH TIME ZONE,

    -- Reactivation
    can_reactivate BOOLEAN DEFAULT false,
    reactivation_token UUID,
    reactivated_at TIMESTAMP WITH TIME ZONE,
    reactivated_by VARCHAR(50),

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    created_by UUID REFERENCES users(id),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT sl_contact_type_check CHECK (
        contact_type IN ('email', 'phone')
    ),
    CONSTRAINT sl_suppression_type_check CHECK (
        suppression_type IN (
            'bounce_hard', 'bounce_soft', 'complaint', 'unsubscribe',
            'invalid', 'block', 'manual', 'opt_out'
        )
    ),
    CONSTRAINT sl_scope_check CHECK (
        scope IN ('global', 'organization', 'category')
    )
);

-- Indexes
CREATE INDEX idx_sl_contact ON suppression_list(contact_type, contact_value_hash);
CREATE INDEX idx_sl_type ON suppression_list(suppression_type);
CREATE INDEX idx_sl_channel ON suppression_list(channel);
CREATE INDEX idx_sl_expires ON suppression_list(expires_at)
    WHERE expires_at IS NOT NULL;
CREATE INDEX idx_sl_org ON suppression_list(organization_id)
    WHERE organization_id IS NOT NULL;
CREATE INDEX idx_sl_reactivation ON suppression_list(reactivation_token)
    WHERE reactivation_token IS NOT NULL;

-- Unique constraint to prevent duplicates
CREATE UNIQUE INDEX idx_sl_unique ON suppression_list(
    contact_type, contact_value_hash, channel, scope,
    COALESCE(organization_id, '00000000-0000-0000-0000-000000000000'::uuid)
) WHERE expires_at IS NULL OR expires_at > CURRENT_TIMESTAMP;
```

### 24. device_tokens

Push notification device token management.

```sql
CREATE TABLE device_tokens (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- User
    user_id UUID NOT NULL REFERENCES users(id),

    -- Device identification
    device_id VARCHAR(255),
    -- Unique device identifier
    device_name VARCHAR(255),
    device_model VARCHAR(100),
    device_os VARCHAR(20) NOT NULL,
    -- ios, android, web
    device_os_version VARCHAR(20),

    -- App info
    app_id VARCHAR(100) NOT NULL,
    app_version VARCHAR(20),
    app_build VARCHAR(20),

    -- Token
    token VARCHAR(500) NOT NULL,
    token_hash VARCHAR(64) NOT NULL,
    token_type VARCHAR(20) NOT NULL,
    -- apns, fcm, web_push

    -- Token validity
    is_valid BOOLEAN DEFAULT true,
    invalidated_at TIMESTAMP WITH TIME ZONE,
    invalidation_reason VARCHAR(50),

    -- Sandbox (for iOS)
    is_sandbox BOOLEAN DEFAULT false,

    -- Activity
    last_used_at TIMESTAMP WITH TIME ZONE,
    notification_count INTEGER DEFAULT 0,
    failed_count INTEGER DEFAULT 0,

    -- Preferences
    notifications_enabled BOOLEAN DEFAULT true,

    -- Audit fields
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT dt_os_check CHECK (
        device_os IN ('ios', 'android', 'web')
    ),
    CONSTRAINT dt_token_type_check CHECK (
        token_type IN ('apns', 'fcm', 'web_push')
    )
);

-- Indexes
CREATE INDEX idx_dt_user ON device_tokens(user_id);
CREATE INDEX idx_dt_user_valid ON device_tokens(user_id)
    WHERE is_valid = true;
CREATE INDEX idx_dt_token_hash ON device_tokens(token_hash);
CREATE INDEX idx_dt_device ON device_tokens(device_id)
    WHERE device_id IS NOT NULL;
CREATE INDEX idx_dt_invalid ON device_tokens(invalidated_at)
    WHERE is_valid = false;

-- Only one valid token per device per user
CREATE UNIQUE INDEX idx_dt_unique ON device_tokens(user_id, device_id, token_type)
    WHERE is_valid = true AND device_id IS NOT NULL;
```

---

## Supporting Functions

### Generate Thread Number

```sql
CREATE OR REPLACE FUNCTION generate_thread_number()
RETURNS VARCHAR(20) AS $$
DECLARE
    v_number VARCHAR(20);
    v_exists BOOLEAN;
BEGIN
    LOOP
        v_number := 'THR-' || TO_CHAR(CURRENT_DATE, 'YYYYMMDD') || '-' ||
                    UPPER(SUBSTRING(gen_random_uuid()::TEXT, 1, 6));

        SELECT EXISTS(
            SELECT 1 FROM message_threads WHERE thread_number = v_number
        ) INTO v_exists;

        EXIT WHEN NOT v_exists;
    END LOOP;

    RETURN v_number;
END;
$$ LANGUAGE plpgsql;
```

### Generate Task Number

```sql
CREATE OR REPLACE FUNCTION generate_task_number()
RETURNS VARCHAR(20) AS $$
DECLARE
    v_number VARCHAR(20);
    v_exists BOOLEAN;
BEGIN
    LOOP
        v_number := 'TSK-' || TO_CHAR(CURRENT_DATE, 'YYYYMMDD') || '-' ||
                    UPPER(SUBSTRING(gen_random_uuid()::TEXT, 1, 6));

        SELECT EXISTS(
            SELECT 1 FROM tasks WHERE task_number = v_number
        ) INTO v_exists;

        EXIT WHEN NOT v_exists;
    END LOOP;

    RETURN v_number;
END;
$$ LANGUAGE plpgsql;
```

### Update Thread Statistics

```sql
CREATE OR REPLACE FUNCTION update_thread_stats()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        -- Update message count and last message info
        UPDATE message_threads
        SET
            message_count = message_count + 1,
            last_message_at = NEW.created_at,
            last_message_by = NEW.sender_id,
            last_message_preview = LEFT(NEW.body, 255),
            updated_at = CURRENT_TIMESTAMP
        WHERE id = NEW.thread_id;

        -- Update unread counts for all participants except sender
        UPDATE thread_participants
        SET
            unread_count = unread_count + 1,
            updated_at = CURRENT_TIMESTAMP
        WHERE thread_id = NEW.thread_id
          AND user_id != NEW.sender_id
          AND status = 'active';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_thread_stats
    AFTER INSERT ON messages
    FOR EACH ROW
    EXECUTE FUNCTION update_thread_stats();
```

### Update Task Checklist Progress

```sql
CREATE OR REPLACE FUNCTION update_task_checklist_progress()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE tasks
    SET
        checklist_total = (
            SELECT COUNT(*) FROM task_checklists WHERE task_id = COALESCE(NEW.task_id, OLD.task_id)
        ),
        checklist_completed = (
            SELECT COUNT(*) FROM task_checklists
            WHERE task_id = COALESCE(NEW.task_id, OLD.task_id) AND is_completed = true
        ),
        updated_at = CURRENT_TIMESTAMP
    WHERE id = COALESCE(NEW.task_id, OLD.task_id);

    RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_task_checklist
    AFTER INSERT OR UPDATE OR DELETE ON task_checklists
    FOR EACH ROW
    EXECUTE FUNCTION update_task_checklist_progress();
```

---

## Data Retention Policies

| Table | Retention Period | Archive Strategy |
|-------|-----------------|------------------|
| notifications | 7 years | Archive to cold storage after 1 year |
| notification_deliveries | 7 years | Archive with parent notification |
| email_logs | 7 years | Archive after 90 days |
| sms_logs | 7 years | Archive after 90 days |
| push_notification_logs | 2 years | Delete after retention |
| in_app_notifications | 1 year | Delete after retention |
| messages | 7 years | Archive based on loan status |
| message_attachments | 7 years | Archive with thread |
| tasks | 7 years | Archive with loan |
| webhook_deliveries | 90 days | Delete after retention |
| webhook_event_log | 90 days | Delete after retention |

---

## Migration Notes

1. **Large Tables**: Consider partitioning `notifications`, `notification_deliveries`, and `webhook_deliveries` by `created_at` for better performance
2. **Content Storage**: For high-volume deployments, consider storing email body content in object storage with references
3. **Token Encryption**: Device tokens and webhook secrets should be encrypted at rest
4. **Read Replicas**: Route read-heavy queries (notification history, message threads) to read replicas
5. **Indexes**: Monitor and adjust indexes based on actual query patterns
