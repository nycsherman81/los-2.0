# Module 09: Communication Hub - Security

## Overview

This document defines the security requirements, controls, and best practices for the Communication Hub module. Given that this module handles sensitive communications related to financial transactions, security is paramount.

---

## Table of Contents

1. [Message Encryption](#1-message-encryption)
2. [PII Protection in Notifications](#2-pii-protection-in-notifications)
3. [Webhook Security](#3-webhook-security)
4. [Access Control](#4-access-control)
5. [Audit and Compliance](#5-audit-and-compliance)
6. [Infrastructure Security](#6-infrastructure-security)
7. [Incident Response](#7-incident-response)

---

## 1. Message Encryption

### 1.1 Encryption at Rest

```yaml
encryption_at_rest:
  database:
    method: AES-256-GCM
    key_management: AWS KMS
    key_rotation: automatic, every 365 days

    encrypted_fields:
      messages:
        - body
        - body_html
      message_attachments:
        - storage_key
      notifications:
        - full_content
        - variables_used
      email_logs:
        - body_html_hash (reference to encrypted content)
      sms_logs:
        - body

  file_storage:
    s3:
      encryption: SSE-KMS
      kms_key: dedicated per environment
      bucket_policy: deny_unencrypted_uploads

    attachments:
      additional_encryption: application-level AES-256
      key_derivation: per-attachment from master key
      key_storage: separate from encrypted data

  search_indexes:
    encrypt_sensitive_fields: true
    tokenization: for PII fields
```

### 1.2 Encryption in Transit

```yaml
encryption_in_transit:
  external_apis:
    tls_version: "1.2 minimum, 1.3 preferred"
    cipher_suites:
      - TLS_AES_256_GCM_SHA384
      - TLS_CHACHA20_POLY1305_SHA256
      - TLS_AES_128_GCM_SHA256
    certificate_validation: strict
    certificate_pinning: enabled for critical services

  internal_services:
    service_mesh: enabled
    mtls: required
    certificate_rotation: automatic

  database_connections:
    ssl_mode: verify-full
    ssl_certificate: required

  webhook_delivery:
    https_only: true
    tls_verification: strict
    reject_self_signed: true (production)
```

### 1.3 End-to-End Encryption for Secure Messaging

```yaml
e2e_encryption:
  availability: optional, per-organization setting

  implementation:
    algorithm: X25519 for key exchange
    encryption: AES-256-GCM
    signature: Ed25519

  key_management:
    key_generation: client-side
    key_storage: encrypted in database
    key_escrow: optional (for compliance)

  message_flow:
    1: sender_retrieves_recipient_public_keys
    2: generate_ephemeral_key_pair
    3: derive_shared_secret (X25519)
    4: encrypt_message (AES-256-GCM)
    5: sign_ciphertext (Ed25519)
    6: store_encrypted_message
    7: recipient_decrypts_with_private_key

  limitations:
    - server cannot read message content
    - search requires client-side decryption
    - message preview not available
```

---

## 2. PII Protection in Notifications

### 2.1 PII Classification

```yaml
pii_classification:
  high_sensitivity:
    fields:
      - social_security_number
      - bank_account_number
      - credit_card_number
      - tax_id
      - passport_number
      - driver_license_number
    handling:
      - never_include_in_notifications
      - mask_completely_in_logs
      - encrypt_always

  medium_sensitivity:
    fields:
      - full_name
      - email_address
      - phone_number
      - date_of_birth
      - home_address
      - income_amount
      - loan_amount
      - credit_score
    handling:
      - mask_in_external_notifications
      - truncate_in_logs
      - encrypt_at_rest

  low_sensitivity:
    fields:
      - loan_number
      - application_status
      - loan_type
      - property_type
    handling:
      - allowed_in_notifications
      - full_logging
```

### 2.2 PII Masking Rules

```yaml
masking_rules:
  email_address:
    pattern: show first 2 characters and domain
    example: "jo***@example.com"

  phone_number:
    pattern: show last 4 digits
    example: "***-***-4567"

  name:
    pattern: show first initial and last name
    example: "J. Smith"

  ssn:
    pattern: show last 4 digits only
    example: "***-**-1234"
    note: never include in notifications

  account_number:
    pattern: show last 4 digits
    example: "****4567"

  address:
    pattern: show city and state only
    example: "Anytown, ST"

  loan_amount:
    pattern: show range
    example: "$300,000 - $350,000"

  credit_score:
    pattern: never expose
    substitute: "meets requirements" or "does not meet requirements"
```

### 2.3 Channel-Specific PII Rules

```yaml
channel_pii_rules:
  email:
    allowed_pii:
      - full_name
      - loan_number
      - property_address
      - loan_amount (with consent)
    required_security:
      - tls_in_transit
      - clear_to_sensitive_link (for detailed info)

  sms:
    allowed_pii:
      - first_name
      - loan_number
      - masked_phone (for verification)
    max_message_length: 160 characters
    required_security:
      - link_to_secure_portal
      - no_sensitive_details

  push:
    allowed_pii:
      - first_name
    max_content_length: 100 characters
    required_security:
      - generic_notification_text
      - details_in_app_only
      - device_authentication_required

  in_app:
    allowed_pii:
      - full_details (user authenticated)
    required_security:
      - session_validation
      - screen_protection_recommended
```

### 2.4 PII Detection and Prevention

```yaml
pii_detection:
  automated_scanning:
    enabled: true
    scan_points:
      - before_template_render
      - before_notification_send
      - in_message_content

  detection_patterns:
    ssn:
      regex: '\b\d{3}-\d{2}-\d{4}\b'
      regex_alt: '\b\d{9}\b'
    credit_card:
      regex: '\b(?:\d{4}[-\s]?){3}\d{4}\b'
      luhn_check: true
    bank_account:
      regex: '\b\d{8,17}\b'
      context_required: ["account", "routing", "bank"]
    email:
      regex: '\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b'
    phone:
      regex: '\b(?:\+1[-.\s]?)?\(?[0-9]{3}\)?[-.\s]?[0-9]{3}[-.\s]?[0-9]{4}\b'

  actions_on_detection:
    high_sensitivity:
      action: block_send
      alert: security_team
      log: full_audit

    medium_sensitivity:
      action: warn
      require_confirmation: true
      log: audit_entry

  false_positive_handling:
    allow_override: with_justification
    approval_required: manager
    audit_overrides: true
```

---

## 3. Webhook Security

### 3.1 Webhook Signature Generation

```yaml
signature_generation:
  algorithm: HMAC-SHA256

  signed_content:
    format: "{timestamp}.{payload}"
    timestamp_format: unix_epoch_seconds
    payload_format: raw_json_string

  signature_process:
    1: concatenate timestamp and payload with "."
    2: compute HMAC-SHA256 using signing secret
    3: hex encode the signature
    4: format as "sha256={signature}"

  example:
    timestamp: "1705329000"
    payload: '{"event_type":"loan.status_changed",...}'
    signed_string: '1705329000.{"event_type":"loan.status_changed",...}'
    signature: "sha256=a1b2c3d4e5f6..."

  headers_sent:
    - "X-Webhook-Signature: sha256=a1b2c3d4..."
    - "X-Webhook-Timestamp: 1705329000"
    - "X-Webhook-ID: uuid"
```

### 3.2 Signature Verification (Receiver Side)

```python
# Recommended verification implementation
import hmac
import hashlib
import time

def verify_webhook_signature(
    payload: bytes,
    signature_header: str,
    timestamp_header: str,
    signing_secret: str,
    tolerance_seconds: int = 300
) -> bool:
    # 1. Check timestamp freshness
    try:
        timestamp = int(timestamp_header)
        if abs(time.time() - timestamp) > tolerance_seconds:
            return False  # Replay attack prevention
    except ValueError:
        return False

    # 2. Compute expected signature
    signed_payload = f"{timestamp}.{payload.decode('utf-8')}"
    expected_signature = hmac.new(
        signing_secret.encode('utf-8'),
        signed_payload.encode('utf-8'),
        hashlib.sha256
    ).hexdigest()

    # 3. Extract signature from header
    if not signature_header.startswith('sha256='):
        return False
    received_signature = signature_header[7:]

    # 4. Constant-time comparison
    return hmac.compare_digest(expected_signature, received_signature)
```

### 3.3 Webhook Secret Management

```yaml
secret_management:
  generation:
    algorithm: cryptographically_secure_random
    length: 32 bytes
    encoding: base64
    prefix: "whsec_"

  storage:
    location: secrets_manager (AWS/Vault)
    encryption: AES-256
    access: role_based

  rotation:
    automatic: optional
    manual: supported
    overlap_period: 24 hours (both secrets valid)
    notification: before_rotation

  exposure_prevention:
    - never_log_secrets
    - mask_in_api_responses
    - encrypt_in_database
    - audit_all_access
```

### 3.4 Webhook Endpoint Security Requirements

```yaml
endpoint_requirements:
  url_validation:
    - https_required (production)
    - valid_ssl_certificate
    - no_ip_addresses (must be domain)
    - no_localhost_or_private_ips
    - dns_resolvable

  blocked_destinations:
    - internal_ip_ranges (10.x, 172.16-31.x, 192.168.x)
    - localhost (127.0.0.1, ::1)
    - metadata_endpoints (169.254.169.254)
    - known_malicious_domains

  rate_limiting:
    per_endpoint:
      default: 60 requests/minute
      max: 1000 requests/minute
    global:
      max: 10000 requests/minute

  timeout_policy:
    connect_timeout: 5 seconds
    read_timeout: 30 seconds
    total_timeout: 60 seconds
```

### 3.5 Webhook Authentication Options

```yaml
authentication_options:
  hmac_signature:
    description: "HMAC-SHA256 signature in header"
    recommended: true
    configuration:
      secret: auto_generated_or_provided
      header: "X-Webhook-Signature"
      include_timestamp: true

  basic_auth:
    description: "HTTP Basic Authentication"
    recommended: false (legacy support)
    configuration:
      username: provided_by_partner
      password: provided_by_partner
    security_note: "Credentials sent with every request"

  bearer_token:
    description: "Bearer token in Authorization header"
    recommended: false
    configuration:
      token: provided_by_partner
    security_note: "Static token, consider rotation"

  mutual_tls:
    description: "Client certificate authentication"
    recommended: for_high_security
    configuration:
      client_cert: uploaded_by_partner
      client_key: uploaded_by_partner
      ca_cert: optional

  oauth2:
    description: "OAuth 2.0 client credentials"
    recommended: for_complex_integrations
    configuration:
      token_endpoint: partner_oauth_url
      client_id: provided
      client_secret: encrypted_storage
      scope: optional
```

---

## 4. Access Control

### 4.1 Role-Based Access Control (RBAC)

```yaml
roles:
  system_admin:
    permissions:
      - manage_notification_templates
      - manage_webhook_endpoints_global
      - view_all_notifications
      - view_all_messages
      - manage_suppression_lists
      - view_audit_logs
      - configure_integrations

  organization_admin:
    permissions:
      - manage_notification_templates (org)
      - manage_webhook_endpoints (org)
      - view_notifications (org)
      - view_messages (org)
      - manage_notification_preferences (org)

  loan_officer:
    permissions:
      - view_notifications (assigned_loans)
      - view_messages (assigned_loans)
      - send_messages (assigned_loans)
      - create_tasks (assigned_loans)
      - view_tasks (assigned_loans)

  processor:
    permissions:
      - view_notifications (assigned_loans)
      - view_messages (assigned_loans)
      - send_messages (assigned_loans)
      - manage_tasks (assigned_loans)

  underwriter:
    permissions:
      - view_notifications (assigned_loans)
      - view_messages (assigned_loans)
      - send_messages (assigned_loans)
      - create_tasks
      - manage_tasks (assigned)

  borrower:
    permissions:
      - view_notifications (own)
      - manage_notification_preferences (own)
      - view_messages (participating)
      - send_messages (participating)
      - view_tasks (assigned)

  partner:
    permissions:
      - manage_webhook_endpoints (own)
      - view_webhook_deliveries (own)
      - receive_webhooks (subscribed_events)
```

### 4.2 Resource-Level Access Control

```yaml
resource_access:
  notifications:
    rules:
      - recipient can view own notifications
      - loan team can view loan-related notifications
      - admin can view all notifications
    filters:
      - by recipient_user_id
      - by loan_application_id with loan access check

  messages:
    rules:
      - only thread participants can view messages
      - only thread participants with can_reply can send
      - only thread owner/moderator can manage participants
    checks:
      - participant_status = 'active'
      - thread_status != 'locked'

  tasks:
    rules:
      - assignees can view and update assigned tasks
      - creator can view created tasks
      - loan team can view loan-related tasks
    checks:
      - assignment_status = 'active'
      - user has role permission for task_type

  webhook_endpoints:
    rules:
      - owner can manage endpoint
      - organization admin can manage org endpoints
      - system admin can manage all
    checks:
      - partner_id or organization_id match
```

### 4.3 API Authentication

```yaml
api_authentication:
  jwt_tokens:
    algorithm: RS256
    issuer: auth.loanorigination.com
    audience: api.loanorigination.com
    expiration: 1 hour
    refresh_enabled: true

  required_claims:
    - sub (user_id)
    - org (organization_id)
    - roles (array of roles)
    - permissions (array of permissions)
    - exp (expiration)
    - iat (issued at)

  validation:
    - verify_signature
    - check_expiration
    - validate_issuer
    - validate_audience
    - check_revocation_list

  special_endpoints:
    unsubscribe:
      authentication: token_in_url
      token_type: single_use
      expiration: 30 days
    webhook_callbacks:
      authentication: signature_verification
```

### 4.4 Session Security

```yaml
session_security:
  session_management:
    storage: redis_cluster
    encryption: AES-256
    max_duration: 8 hours
    idle_timeout: 30 minutes
    concurrent_sessions: 3 per user

  session_binding:
    bind_to_ip: optional (configurable)
    bind_to_user_agent: true
    detect_anomalies: true

  sensitive_operations:
    require_reauthentication:
      - change_notification_preferences
      - add_webhook_endpoint
      - export_data
    reauthentication_validity: 5 minutes
```

---

## 5. Audit and Compliance

### 5.1 Audit Logging

```yaml
audit_events:
  notification_events:
    - notification.created
    - notification.sent
    - notification.delivered
    - notification.failed
    - notification.opened
    - notification.clicked
    - notification.bounced
    - notification.unsubscribed

  message_events:
    - thread.created
    - thread.participant_added
    - thread.participant_removed
    - thread.closed
    - message.sent
    - message.edited
    - message.deleted
    - attachment.uploaded
    - attachment.downloaded

  task_events:
    - task.created
    - task.assigned
    - task.status_changed
    - task.escalated
    - task.completed
    - task.deleted

  webhook_events:
    - endpoint.created
    - endpoint.updated
    - endpoint.deleted
    - endpoint.secret_rotated
    - delivery.attempted
    - delivery.failed

  admin_events:
    - template.created
    - template.updated
    - template.activated
    - preferences.changed
    - suppression.added
    - suppression.removed

audit_log_format:
  timestamp: ISO8601
  event_type: string
  actor:
    user_id: uuid
    ip_address: string
    user_agent: string
    session_id: string
  resource:
    type: string
    id: uuid
  action: string
  details: json
  outcome: success|failure
  metadata:
    request_id: uuid
    correlation_id: uuid
```

### 5.2 Audit Log Protection

```yaml
audit_log_security:
  immutability:
    append_only: true
    no_updates: true
    no_deletes: true

  integrity:
    hash_chain: sha256
    each_entry_includes_previous_hash: true
    periodic_integrity_verification: hourly

  storage:
    primary: postgresql (audit schema)
    archive: s3 (immutable bucket)
    archive_after: 90 days
    retention: 7 years

  access:
    read_only_for_auditors: true
    no_direct_database_access: true
    api_only: true
    require_justification: true

  monitoring:
    alert_on_access_attempt: true
    alert_on_integrity_failure: critical
```

### 5.3 Compliance Requirements

```yaml
regulatory_compliance:
  glba:
    requirements:
      - encrypt_npi_at_rest
      - encrypt_npi_in_transit
      - access_controls
      - audit_trails
      - employee_training
    implementation:
      - aes_256_encryption
      - tls_1.2_minimum
      - rbac_with_loan_context
      - comprehensive_audit_logging

  tcpa:
    requirements:
      - express_written_consent_for_marketing_sms
      - opt_out_mechanism
      - time_restrictions
      - caller_id_requirements
    implementation:
      - consent_tracking_table
      - stop_keyword_handling
      - quiet_hours_enforcement
      - verified_sender_ids

  can_spam:
    requirements:
      - accurate_header_information
      - relevant_subject_lines
      - identify_as_advertisement
      - physical_address
      - opt_out_mechanism
      - honor_opt_out_promptly
    implementation:
      - email_template_validation
      - unsubscribe_link_required
      - 10_day_opt_out_processing

  ccpa:
    requirements:
      - right_to_know
      - right_to_delete
      - right_to_opt_out
      - non_discrimination
    implementation:
      - data_export_api
      - deletion_workflow
      - consent_management
      - preference_center

  gdpr:
    requirements:
      - lawful_basis_for_processing
      - data_minimization
      - purpose_limitation
      - storage_limitation
      - data_subject_rights
    implementation:
      - consent_records
      - data_retention_policies
      - anonymization_capabilities
      - dsar_handling_workflow
```

### 5.4 Data Retention and Disposal

```yaml
data_retention:
  notification_records:
    retention: 7 years
    archive_after: 1 year
    deletion_method: secure_delete

  message_content:
    retention: 7 years (loan-related)
    retention_marketing: 3 years
    archive_after: 1 year
    deletion_method: crypto_shred

  attachments:
    retention: 7 years
    archive_after: 6 months
    deletion_method: secure_overwrite

  audit_logs:
    retention: 7 years
    archive_after: 90 days
    deletion_method: not_applicable (permanent)

  webhook_delivery_logs:
    retention: 90 days
    archive: none
    deletion_method: standard_delete

disposal_procedures:
  secure_delete:
    method: overwrite_3_times
    verification: checksum_after_overwrite

  crypto_shred:
    method: destroy_encryption_key
    key_destruction: secure_erase

  archival:
    destination: s3_glacier
    encryption: kms_encrypted
    access: restricted
```

---

## 6. Infrastructure Security

### 6.1 Network Security

```yaml
network_security:
  segmentation:
    communication_hub:
      vpc: isolated_vpc
      subnets: private_only
      nat_gateway: for_outbound
      no_direct_internet_ingress: true

    api_layer:
      load_balancer: alb_with_waf
      ssl_termination: at_alb
      internal_only_endpoints: separate_alb

  firewall_rules:
    inbound:
      - https_443_from_alb_only
      - internal_services_on_service_mesh
    outbound:
      - https_to_providers (sendgrid, twilio, fcm)
      - https_to_webhook_endpoints
      - database_connections

  ddos_protection:
    aws_shield: advanced
    waf_rules: enabled
    rate_limiting: per_ip_and_token
```

### 6.2 Secret Management

```yaml
secret_management:
  provider: aws_secrets_manager

  secrets_stored:
    - sendgrid_api_key
    - twilio_account_credentials
    - firebase_service_account
    - apns_auth_key
    - webhook_signing_secrets
    - database_credentials
    - encryption_keys

  access_policy:
    application: read_only
    deployment: read_write (for rotation)
    humans: emergency_only

  rotation:
    api_keys: every 90 days
    webhook_secrets: on_demand
    database_credentials: every 30 days
    encryption_keys: yearly

  audit:
    log_all_access: true
    alert_on_human_access: true
```

### 6.3 Container Security

```yaml
container_security:
  base_images:
    source: verified_registry
    scanning: on_build_and_deploy
    update_frequency: weekly

  runtime_security:
    read_only_filesystem: true
    no_root_user: true
    drop_all_capabilities: true
    seccomp_profile: default

  vulnerability_scanning:
    on_build: required
    in_registry: continuous
    in_production: weekly
    block_critical: true

  image_signing:
    sign_all_images: true
    verify_on_deploy: true
```

### 6.4 Monitoring and Alerting

```yaml
security_monitoring:
  log_aggregation:
    destination: siem
    real_time: true
    retention: 1 year

  alerts:
    authentication_failures:
      threshold: 5 in 5 minutes
      action: lock_account, notify_security

    unusual_data_access:
      pattern: bulk_export, after_hours
      action: alert_security, require_justification

    privilege_escalation:
      pattern: role_change, permission_grant
      action: alert_security, require_approval

    webhook_abuse:
      pattern: high_failure_rate, unusual_endpoints
      action: disable_endpoint, investigate

  intrusion_detection:
    network_ids: enabled
    host_ids: enabled
    application_ids: enabled

  threat_intelligence:
    feed_integration: true
    ip_reputation: check_on_webhook_registration
    domain_reputation: check_on_webhook_registration
```

---

## 7. Incident Response

### 7.1 Security Incident Classification

```yaml
incident_classification:
  critical:
    examples:
      - data_breach_confirmed
      - mass_pii_exposure
      - credential_compromise
      - active_intrusion
    response_time: immediate
    notification: security_team, management, legal

  high:
    examples:
      - suspected_data_access
      - authentication_bypass_attempt
      - webhook_endpoint_compromise
      - provider_credentials_exposed
    response_time: 1 hour
    notification: security_team, management

  medium:
    examples:
      - multiple_failed_auth_attempts
      - unusual_api_patterns
      - suppression_list_manipulation
      - template_injection_attempt
    response_time: 4 hours
    notification: security_team

  low:
    examples:
      - single_failed_auth
      - rate_limit_triggered
      - invalid_webhook_signature
    response_time: next_business_day
    notification: logged_only
```

### 7.2 Incident Response Procedures

```yaml
incident_response:
  detection:
    automated:
      - siem_alerts
      - anomaly_detection
      - provider_notifications
    manual:
      - user_reports
      - audit_review

  containment:
    immediate_actions:
      - isolate_affected_systems
      - revoke_compromised_credentials
      - disable_affected_webhooks
      - pause_notification_delivery (if needed)

  investigation:
    steps:
      - preserve_evidence
      - analyze_logs
      - identify_scope
      - determine_root_cause
    tools:
      - siem_queries
      - database_forensics
      - network_captures

  eradication:
    actions:
      - remove_malicious_access
      - patch_vulnerabilities
      - rotate_all_credentials
      - update_security_controls

  recovery:
    steps:
      - restore_normal_operations
      - verify_system_integrity
      - monitor_for_recurrence
      - resume_notification_delivery

  lessons_learned:
    timeline: within 1 week of resolution
    documentation:
      - incident_timeline
      - impact_assessment
      - root_cause_analysis
      - improvement_recommendations
```

### 7.3 Data Breach Response

```yaml
breach_response:
  notification_requirements:
    regulatory:
      - state_attorneys_general (varies by state)
      - federal_regulators (if applicable)
      - deadline: typically 30-60 days

    affected_individuals:
      - notification_method: certified_mail, email
      - content: nature_of_breach, data_affected, steps_to_protect
      - deadline: as_per_state_law

    credit_bureaus:
      - if_breach_exceeds: 500 individuals (some states)

  breach_notification_template:
    required_elements:
      - description_of_incident
      - types_of_information_involved
      - steps_taken_in_response
      - steps_individual_can_take
      - contact_information
      - credit_monitoring_offer (if applicable)

  communication_channels:
    do_not_use_for_breach_notification:
      - regular_notification_system (may be compromised)
      - sms (insufficient detail)
      - push (insufficient detail)
    use:
      - dedicated_breach_communication_system
      - certified_mail
      - secure_portal
```

### 7.4 Business Continuity

```yaml
business_continuity:
  notification_system:
    redundancy:
      - multi_provider (sendgrid + ses)
      - multi_region_deployment
      - automatic_failover

    recovery_objectives:
      rto: 1 hour
      rpo: 5 minutes

    backup_procedures:
      - database_backups: continuous
      - configuration_backups: daily
      - template_backups: on_change

  degraded_mode_operations:
    if_email_provider_down:
      - failover_to_secondary
      - queue_messages_if_both_down
      - prioritize_critical_notifications

    if_sms_provider_down:
      - fallback_to_email
      - alert_operations

    if_database_unavailable:
      - queue_to_message_broker
      - process_when_recovered
```

---

## Security Checklist

### Pre-Deployment Checklist

- [ ] All secrets stored in secrets manager
- [ ] TLS certificates valid and auto-renewing
- [ ] RBAC policies configured and tested
- [ ] Audit logging enabled and verified
- [ ] PII detection rules configured
- [ ] Webhook signature verification tested
- [ ] Rate limiting configured
- [ ] WAF rules deployed
- [ ] Vulnerability scan passed
- [ ] Penetration test completed
- [ ] Incident response plan documented
- [ ] Data retention policies configured
- [ ] Backup and recovery tested

### Operational Security Checklist

- [ ] Monitor authentication failures
- [ ] Review access logs weekly
- [ ] Rotate credentials on schedule
- [ ] Update security patches promptly
- [ ] Review and update WAF rules
- [ ] Conduct security awareness training
- [ ] Test incident response quarterly
- [ ] Review third-party integrations annually
- [ ] Audit RBAC permissions quarterly
