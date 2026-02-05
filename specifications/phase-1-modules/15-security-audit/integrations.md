# Module 15: Security & Audit - Integrations

## Overview

This document defines the integration specifications for the Security & Audit module with external security services, key management systems, SIEM platforms, and compliance tools. These integrations form the foundation of the enterprise security infrastructure.

---

## 1. AWS KMS Integration

### 1.1 Overview

AWS Key Management Service (KMS) provides centralized key management for encryption operations across the LOS platform.

### 1.2 Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          AWS KMS Integration Architecture                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│    ┌─────────────────┐         ┌─────────────────┐         ┌──────────────┐ │
│    │   LOS Services  │────────▶│  KMS Service    │────────▶│   AWS KMS    │ │
│    │                 │         │    Wrapper      │         │              │ │
│    └─────────────────┘         └─────────────────┘         └──────────────┘ │
│            │                            │                          │        │
│            │                            │                          │        │
│            ▼                            ▼                          ▼        │
│    ┌─────────────────┐         ┌─────────────────┐         ┌──────────────┐ │
│    │  Encryption     │         │  Key Registry   │         │  CloudWatch  │ │
│    │  Operations     │         │    (Local)      │         │   Logging    │ │
│    └─────────────────┘         └─────────────────┘         └──────────────┘ │
│                                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.3 Configuration

```yaml
aws_kms:
  # Primary Region Configuration
  primary_region: us-east-1

  # Multi-Region Keys for DR
  multi_region:
    enabled: true
    replica_regions:
      - us-west-2
      - eu-west-1

  # Key Types
  keys:
    master_key:
      alias: "alias/los-master-key"
      key_spec: "SYMMETRIC_DEFAULT"
      key_usage: "ENCRYPT_DECRYPT"
      origin: "AWS_KMS"
      multi_region: true
      rotation:
        enabled: true
        period_days: 365

    data_encryption_key:
      alias: "alias/los-data-key"
      key_spec: "SYMMETRIC_DEFAULT"
      key_usage: "ENCRYPT_DECRYPT"
      origin: "AWS_KMS"
      multi_region: true
      rotation:
        enabled: true
        period_days: 90

    pii_encryption_key:
      alias: "alias/los-pii-key"
      key_spec: "SYMMETRIC_DEFAULT"
      key_usage: "ENCRYPT_DECRYPT"
      origin: "AWS_KMS"
      multi_region: true
      rotation:
        enabled: true
        period_days: 90

    signing_key:
      alias: "alias/los-signing-key"
      key_spec: "RSA_4096"
      key_usage: "SIGN_VERIFY"
      origin: "AWS_KMS"
      multi_region: false

  # Access Policies
  policies:
    key_administrators:
      - "arn:aws:iam::ACCOUNT:role/SecurityAdminRole"
    key_users:
      - "arn:aws:iam::ACCOUNT:role/LOSApplicationRole"
      - "arn:aws:iam::ACCOUNT:role/LOSServiceRole"

  # Encryption Context
  encryption_context:
    required: true
    keys:
      - "environment"
      - "service"
      - "data_classification"

  # Audit Configuration
  auditing:
    cloudtrail_enabled: true
    cloudwatch_metrics: true
    alarm_on_key_deletion: true
```

### 1.4 Service Interface

```typescript
interface AWSKMSService {
  // Key Management
  createKey(config: KeyConfig): Promise<KeyMetadata>;
  rotateKey(keyId: string): Promise<RotationResult>;
  scheduleKeyDeletion(keyId: string, pendingWindowDays: number): Promise<void>;
  cancelKeyDeletion(keyId: string): Promise<void>;

  // Encryption Operations
  encrypt(params: EncryptParams): Promise<EncryptResult>;
  decrypt(params: DecryptParams): Promise<DecryptResult>;

  // Data Key Operations (for envelope encryption)
  generateDataKey(params: DataKeyParams): Promise<DataKeyResult>;
  generateDataKeyWithoutPlaintext(params: DataKeyParams): Promise<EncryptedDataKey>;

  // Signing Operations
  sign(params: SignParams): Promise<SignResult>;
  verify(params: VerifyParams): Promise<VerifyResult>;

  // Key Information
  describeKey(keyId: string): Promise<KeyMetadata>;
  listKeys(params: ListKeysParams): Promise<KeyList>;
  getKeyRotationStatus(keyId: string): Promise<RotationStatus>;
}

interface EncryptParams {
  keyId: string;
  plaintext: Buffer;
  encryptionContext: Record<string, string>;
  algorithm?: EncryptionAlgorithm;
}

interface EncryptResult {
  ciphertextBlob: Buffer;
  keyId: string;
  encryptionAlgorithm: string;
}

interface DataKeyParams {
  keyId: string;
  keySpec: 'AES_256' | 'AES_128';
  encryptionContext: Record<string, string>;
}

interface DataKeyResult {
  plaintext: Buffer;  // Must be wiped after use
  ciphertextBlob: Buffer;
  keyId: string;
}
```

### 1.5 Envelope Encryption Flow

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        Envelope Encryption Flow                               │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ENCRYPTION:                                                                  │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐                   │
│  │ Application │─(1)─▶│ KMS Service │─(2)─▶│   AWS KMS   │                   │
│  │             │      │             │      │             │                   │
│  │             │◀─(3)─│             │◀─────│ Data Key    │                   │
│  │             │      │             │      └─────────────┘                   │
│  │             │                                                              │
│  │ Encrypt     │─(4)──▶ Encrypted Data + Encrypted Key                       │
│  │ Locally     │                                                              │
│  └─────────────┘                                                              │
│                                                                               │
│  DECRYPTION:                                                                  │
│  ┌─────────────┐      ┌─────────────┐      ┌─────────────┐                   │
│  │ Application │─(1)─▶│ KMS Service │─(2)─▶│   AWS KMS   │                   │
│  │             │      │             │      │             │                   │
│  │             │◀─(3)─│ Plaintext   │◀─────│ Decrypt Key │                   │
│  │             │      │ Data Key    │      └─────────────┘                   │
│  │             │                                                              │
│  │ Decrypt     │─(4)──▶ Plaintext Data                                       │
│  │ Locally     │                                                              │
│  └─────────────┘                                                              │
│                                                                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

### 1.6 Error Handling

```typescript
enum KMSErrorCode {
  KEY_NOT_FOUND = 'NotFoundException',
  KEY_DISABLED = 'DisabledException',
  KEY_INVALID_STATE = 'KMSInvalidStateException',
  ACCESS_DENIED = 'AccessDeniedException',
  INVALID_CIPHERTEXT = 'InvalidCiphertextException',
  INVALID_GRANT = 'InvalidGrantTokenException',
  RATE_EXCEEDED = 'LimitExceededException',
  INTERNAL_ERROR = 'KMSInternalException'
}

interface KMSErrorHandler {
  handleError(error: KMSError): ErrorResponse;
  shouldRetry(error: KMSError): boolean;
  getRetryDelay(error: KMSError, attemptNumber: number): number;
}

// Retry configuration
const kmsRetryConfig = {
  maxRetries: 3,
  baseDelay: 100,  // ms
  maxDelay: 2000,  // ms
  retryableErrors: [
    'LimitExceededException',
    'KMSInternalException',
    'ServiceUnavailableException'
  ]
};
```

---

## 2. HashiCorp Vault Integration

### 2.1 Overview

HashiCorp Vault provides secrets management, encryption as a service, and dynamic credentials for database and cloud access.

### 2.2 Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      HashiCorp Vault Integration Architecture                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌─────────────────┐                     ┌─────────────────────────────────┐ │
│  │   LOS Services  │                     │        HashiCorp Vault          │ │
│  │                 │◀───────────────────▶│                                 │ │
│  │  ┌───────────┐  │     ┌─────────┐     │  ┌─────────┐  ┌─────────────┐  │ │
│  │  │ Vault     │──│────▶│  Auth   │────▶│  │ Token   │  │   Secret    │  │ │
│  │  │ Agent     │  │     │ Methods │     │  │ Auth    │  │   Engines   │  │ │
│  │  └───────────┘  │     └─────────┘     │  └─────────┘  └─────────────┘  │ │
│  │                 │                     │                                 │ │
│  │  ┌───────────┐  │     ┌─────────┐     │  ┌─────────┐  ┌─────────────┐  │ │
│  │  │ App       │──│────▶│ Transit │────▶│  │ Transit │  │  Database   │  │ │
│  │  │ Service   │  │     │ Engine  │     │  │ Engine  │  │   Engine    │  │ │
│  │  └───────────┘  │     └─────────┘     │  └─────────┘  └─────────────┘  │ │
│  │                 │                     │                                 │ │
│  └─────────────────┘                     └─────────────────────────────────┘ │
│                                                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Configuration

```yaml
vault:
  # Connection Settings
  connection:
    address: "https://vault.internal.example.com:8200"
    namespace: "los"
    timeout: 30s
    max_retries: 3

  # Authentication
  auth:
    method: "kubernetes"  # or "aws", "approle"
    kubernetes:
      role: "los-application"
      jwt_path: "/var/run/secrets/kubernetes.io/serviceaccount/token"
    aws:
      role: "los-application"
      type: "iam"
    approle:
      role_id_path: "/vault/role-id"
      secret_id_path: "/vault/secret-id"

  # Secret Engines
  secret_engines:
    kv:
      path: "los-secrets"
      version: 2
    transit:
      path: "los-transit"
    database:
      path: "los-database"
    pki:
      path: "los-pki"

  # Transit Engine Configuration
  transit:
    keys:
      application_data:
        type: "aes256-gcm96"
        exportable: false
        allow_plaintext_backup: false
        min_decryption_version: 1
        min_encryption_version: 0
        auto_rotate_period: "90d"

      pii_data:
        type: "aes256-gcm96"
        exportable: false
        allow_plaintext_backup: false
        min_decryption_version: 1
        min_encryption_version: 0
        auto_rotate_period: "30d"

      audit_signing:
        type: "rsa-4096"
        exportable: false
        allow_plaintext_backup: false

  # Database Secrets Engine
  database:
    postgresql:
      connection_name: "los-primary"
      connection_url: "postgresql://{{username}}:{{password}}@db.internal:5432/los"
      allowed_roles:
        - "los-readonly"
        - "los-readwrite"
        - "los-admin"
      max_ttl: "1h"
      default_ttl: "30m"

    roles:
      los-readonly:
        db_name: "los-primary"
        creation_statements:
          - "CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}';"
          - "GRANT SELECT ON ALL TABLES IN SCHEMA public TO \"{{name}}\";"
        revocation_statements:
          - "DROP ROLE IF EXISTS \"{{name}}\";"
        default_ttl: "30m"
        max_ttl: "1h"

      los-readwrite:
        db_name: "los-primary"
        creation_statements:
          - "CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}';"
          - "GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO \"{{name}}\";"
        default_ttl: "30m"
        max_ttl: "1h"

  # PKI Configuration
  pki:
    root_ca:
      common_name: "LOS Root CA"
      ttl: "87600h"  # 10 years
    intermediate_ca:
      common_name: "LOS Intermediate CA"
      ttl: "43800h"  # 5 years
    roles:
      service-cert:
        allowed_domains:
          - "internal.example.com"
          - "los.internal"
        allow_subdomains: true
        max_ttl: "720h"  # 30 days
        key_type: "rsa"
        key_bits: 4096

  # Audit Logging
  audit:
    enabled: true
    type: "file"
    path: "/var/log/vault/audit.log"
    log_raw: false
```

### 2.4 Service Interface

```typescript
interface VaultService {
  // Secret Management
  readSecret(path: string): Promise<SecretData>;
  writeSecret(path: string, data: Record<string, any>): Promise<void>;
  deleteSecret(path: string): Promise<void>;
  listSecrets(path: string): Promise<string[]>;

  // Transit Engine (Encryption as a Service)
  encrypt(keyName: string, plaintext: string, context?: Buffer): Promise<string>;
  decrypt(keyName: string, ciphertext: string, context?: Buffer): Promise<string>;
  rewrap(keyName: string, ciphertext: string): Promise<string>;
  sign(keyName: string, input: string, algorithm?: string): Promise<string>;
  verify(keyName: string, input: string, signature: string): Promise<boolean>;

  // Database Dynamic Credentials
  getDatabaseCredentials(role: string): Promise<DatabaseCredentials>;

  // PKI Certificates
  generateCertificate(role: string, params: CertParams): Promise<Certificate>;
  revokeCertificate(serial: string): Promise<void>;

  // Token Management
  renewToken(): Promise<TokenInfo>;
  lookupToken(): Promise<TokenInfo>;
}

interface SecretData {
  data: Record<string, any>;
  metadata: {
    created_time: string;
    version: number;
    deletion_time: string;
    destroyed: boolean;
  };
}

interface DatabaseCredentials {
  username: string;
  password: string;
  lease_id: string;
  lease_duration: number;
  renewable: boolean;
}

interface Certificate {
  certificate: string;
  issuing_ca: string;
  ca_chain: string[];
  private_key: string;
  private_key_type: string;
  serial_number: string;
  expiration: number;
}
```

### 2.5 Agent Configuration

```hcl
# Vault Agent Configuration
pid_file = "/var/run/vault-agent.pid"

vault {
  address = "https://vault.internal.example.com:8200"
  retry {
    num_retries = 5
  }
}

auto_auth {
  method "kubernetes" {
    mount_path = "auth/kubernetes"
    config = {
      role = "los-application"
    }
  }

  sink "file" {
    config = {
      path = "/var/run/vault/token"
      mode = 0640
    }
  }
}

cache {
  use_auto_auth_token = true
}

listener "tcp" {
  address = "127.0.0.1:8100"
  tls_disable = true
}

# Template for database credentials
template {
  source      = "/etc/vault-agent/templates/db-creds.ctmpl"
  destination = "/var/run/secrets/db-creds.json"
  perms       = 0600
  command     = "/usr/local/bin/notify-app.sh"
}
```

---

## 3. SIEM Integration

### 3.1 Overview

Security Information and Event Management (SIEM) integration provides centralized security monitoring, correlation, and alerting.

### 3.2 Splunk Integration

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         Splunk Integration Architecture                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌─────────────────┐                            ┌─────────────────────────┐  │
│  │   LOS Services  │                            │        Splunk           │  │
│  │                 │                            │                         │  │
│  │  ┌───────────┐  │     ┌──────────────┐      │  ┌─────────────────┐   │  │
│  │  │ Audit     │──│────▶│ Splunk HEC   │─────▶│  │   Indexers      │   │  │
│  │  │ Service   │  │     │ (HTTP Event  │      │  │                 │   │  │
│  │  └───────────┘  │     │  Collector)  │      │  └─────────────────┘   │  │
│  │                 │     └──────────────┘      │           │            │  │
│  │  ┌───────────┐  │                           │           ▼            │  │
│  │  │ Security  │──│────▶ Syslog/TCP ─────────▶│  ┌─────────────────┐   │  │
│  │  │ Events    │  │                           │  │   Search Head   │   │  │
│  │  └───────────┘  │                           │  │                 │   │  │
│  │                 │                           │  └─────────────────┘   │  │
│  │  ┌───────────┐  │     ┌──────────────┐      │           │            │  │
│  │  │ Universal │──│────▶│ Splunk       │─────▶│           ▼            │  │
│  │  │ Forwarder │  │     │ Forwarder    │      │  ┌─────────────────┐   │  │
│  │  └───────────┘  │     └──────────────┘      │  │  Dashboards &   │   │  │
│  │                 │                           │  │     Alerts      │   │  │
│  └─────────────────┘                            │  └─────────────────┘   │  │
│                                                 └─────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.3 Splunk Configuration

```yaml
splunk:
  # HTTP Event Collector
  hec:
    endpoint: "https://splunk-hec.example.com:8088"
    token_env_var: "SPLUNK_HEC_TOKEN"
    index: "los_security"
    source: "los"
    sourcetype: "los:audit"
    batch_size: 100
    flush_interval_ms: 1000
    max_retries: 3
    timeout_seconds: 30
    ssl_verify: true

  # Event Types and Sourcetypes
  sourcetypes:
    audit_logs:
      sourcetype: "los:audit"
      index: "los_audit"
    security_events:
      sourcetype: "los:security"
      index: "los_security"
    access_logs:
      sourcetype: "los:access"
      index: "los_access"
    application_logs:
      sourcetype: "los:application"
      index: "los_app"

  # Field Mappings (CIM Compliance)
  field_mappings:
    # Authentication Data Model
    authentication:
      user: "actor_email"
      src: "actor_ip_address"
      dest: "source_system"
      action: "action"
      app: "source_component"
      authentication_method: "auth_method"
      user_agent: "actor_user_agent"

    # Change Data Model
    change:
      user: "actor_email"
      action: "action"
      object: "resource_type"
      object_id: "resource_id"
      object_category: "event_category"
      result: "action_status"

    # Data Access Data Model
    data_access:
      user: "accessor_email"
      src: "accessor_ip"
      dest_zone: "data_classification"
      action: "access_type"
      file_name: "resource_name"
```

### 3.4 Splunk HEC Client

```typescript
interface SplunkHECClient {
  // Event Submission
  sendEvent(event: SplunkEvent): Promise<void>;
  sendBatch(events: SplunkEvent[]): Promise<BatchResult>;

  // Health Check
  healthCheck(): Promise<HealthStatus>;
}

interface SplunkEvent {
  time: number;  // Epoch time
  host: string;
  source: string;
  sourcetype: string;
  index: string;
  event: Record<string, any>;
  fields?: Record<string, string>;
}

interface BatchResult {
  success: boolean;
  eventCount: number;
  errors?: SplunkError[];
}

// Event transformation
function transformAuditLog(log: AuditLog): SplunkEvent {
  return {
    time: log.event_timestamp_ms / 1000,
    host: log.source_system,
    source: 'los',
    sourcetype: 'los:audit',
    index: 'los_audit',
    event: {
      log_id: log.log_id,
      event_type: log.event_type,
      event_category: log.event_category,
      severity: log.severity,
      actor_type: log.actor_type,
      actor_id: log.actor_id,
      actor_email: log.actor_email,
      actor_ip: log.actor_ip_address,
      resource_type: log.resource_type,
      resource_id: log.resource_id,
      action: log.action,
      action_status: log.action_status,
      trace_id: log.trace_id,
      contains_pii: log.contains_pii
    },
    fields: {
      environment: log.source_environment,
      component: log.source_component
    }
  };
}
```

### 3.5 Datadog Integration

```yaml
datadog:
  # API Configuration
  api:
    api_key_env_var: "DD_API_KEY"
    app_key_env_var: "DD_APP_KEY"
    site: "datadoghq.com"  # or "datadoghq.eu"

  # Log Configuration
  logs:
    enabled: true
    endpoint: "https://http-intake.logs.datadoghq.com/v1/input"
    service: "los"
    source: "los-security"
    tags:
      - "env:production"
      - "team:security"

  # Security Monitoring
  security_monitoring:
    enabled: true
    rules:
      - name: "Brute Force Detection"
        type: "log_detection"
        query: "source:los-security @event_type:LOGIN_FAILURE"
        group_by:
          - "@actor_ip_address"
        aggregation:
          count: ">= 5"
          timeframe: "5m"
        severity: "high"

      - name: "Privilege Escalation"
        type: "log_detection"
        query: "source:los-security @event_type:ROLE_CHANGE @new_role:admin"
        severity: "critical"

  # Metrics
  metrics:
    enabled: true
    prefix: "los.security"
    custom_metrics:
      - name: "login_failures"
        type: "count"
        tags:
          - "reason"
          - "geo_country"
      - name: "data_access_events"
        type: "count"
        tags:
          - "classification"
          - "access_type"

  # APM Integration
  apm:
    enabled: true
    service_name: "los-security"
    trace_agent_url: "http://localhost:8126"
```

### 3.6 Datadog Client

```typescript
interface DatadogClient {
  // Logging
  sendLog(log: DatadogLog): Promise<void>;
  sendLogs(logs: DatadogLog[]): Promise<void>;

  // Metrics
  gauge(name: string, value: number, tags?: string[]): void;
  count(name: string, value: number, tags?: string[]): void;
  histogram(name: string, value: number, tags?: string[]): void;

  // Events
  sendEvent(event: DatadogEvent): Promise<void>;

  // Security Signals
  createSecuritySignal(signal: SecuritySignal): Promise<string>;
}

interface DatadogLog {
  message: string;
  ddsource: string;
  ddtags: string;
  hostname: string;
  service: string;
  status: 'debug' | 'info' | 'warning' | 'error' | 'critical';
  timestamp?: number;
  attributes?: Record<string, any>;
}

interface SecuritySignal {
  rule_id: string;
  title: string;
  message: string;
  severity: 'info' | 'low' | 'medium' | 'high' | 'critical';
  source: string;
  attributes: Record<string, any>;
  tags: string[];
}
```

---

## 4. Penetration Testing Tools Integration

### 4.1 Overview

Integration with penetration testing tools enables automated security assessments and vulnerability scanning.

### 4.2 Supported Tools

```yaml
penetration_testing:
  # Burp Suite Enterprise
  burp_suite:
    enabled: true
    api_url: "https://burp-enterprise.internal.example.com/api"
    api_key_env_var: "BURP_API_KEY"
    scan_configurations:
      - name: "Full Audit"
        config_id: "full-audit-config"
      - name: "Quick Scan"
        config_id: "quick-scan-config"
      - name: "API Security"
        config_id: "api-security-config"
    scheduled_scans:
      - name: "Weekly Full Scan"
        target: "https://api.los.example.com"
        schedule: "0 0 * * 0"  # Weekly
        config: "full-audit-config"

  # OWASP ZAP
  zap:
    enabled: true
    api_url: "http://zap.internal.example.com:8080"
    api_key_env_var: "ZAP_API_KEY"
    scan_policies:
      - name: "Default"
        policy_id: "default"
      - name: "API"
        policy_id: "api-scan"

  # Nessus
  nessus:
    enabled: true
    api_url: "https://nessus.internal.example.com:8834"
    api_key_env_var: "NESSUS_API_KEY"
    scan_templates:
      - name: "Web Application Tests"
        uuid: "webapp-template-uuid"
      - name: "Infrastructure Scan"
        uuid: "infra-template-uuid"

  # Qualys
  qualys:
    enabled: true
    api_url: "https://qualysapi.qualys.com"
    username_env_var: "QUALYS_USERNAME"
    password_env_var: "QUALYS_PASSWORD"
    web_app_scanning:
      enabled: true
      scan_profiles:
        - "full-audit"
        - "owasp-top-10"
```

### 4.3 Vulnerability Scanner Interface

```typescript
interface VulnerabilityScannerService {
  // Scan Management
  createScan(params: ScanParams): Promise<ScanInfo>;
  startScan(scanId: string): Promise<void>;
  pauseScan(scanId: string): Promise<void>;
  stopScan(scanId: string): Promise<void>;
  getScanStatus(scanId: string): Promise<ScanStatus>;

  // Results
  getScanResults(scanId: string): Promise<ScanResults>;
  getVulnerabilities(scanId: string, filters?: VulnFilters): Promise<Vulnerability[]>;
  exportReport(scanId: string, format: ReportFormat): Promise<Buffer>;

  // Integration
  importToVulnerabilityTracking(scanId: string): Promise<ImportResult>;
}

interface ScanParams {
  name: string;
  targetUrls: string[];
  scanType: 'FULL' | 'QUICK' | 'API' | 'AUTHENTICATED';
  authentication?: AuthConfig;
  excludePatterns?: string[];
  scanPolicy?: string;
  schedule?: string;
}

interface Vulnerability {
  id: string;
  title: string;
  description: string;
  severity: 'INFO' | 'LOW' | 'MEDIUM' | 'HIGH' | 'CRITICAL';
  cvss_score?: number;
  cvss_vector?: string;
  cve_ids?: string[];
  cwe_ids?: string[];
  affected_url: string;
  evidence: string;
  remediation: string;
  references: string[];
}

interface ScanResults {
  scan_id: string;
  status: ScanStatus;
  start_time: Date;
  end_time?: Date;
  urls_scanned: number;
  requests_made: number;
  vulnerabilities_found: number;
  by_severity: Record<string, number>;
  vulnerabilities: Vulnerability[];
}
```

### 4.4 Results Import Flow

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    Penetration Test Results Import Flow                       │
├──────────────────────────────────────────────────────────────────────────────┤
│                                                                               │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐│
│  │   Scan      │────▶│  Results    │────▶│   Normalize │────▶│   Import    ││
│  │   Complete  │     │   Export    │     │   & Enrich  │     │   to DB     ││
│  └─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘│
│                                                   │                          │
│                                                   ▼                          │
│                                          ┌─────────────┐                     │
│                                          │   Create    │                     │
│                                          │ Vuln Records│                     │
│                                          └──────┬──────┘                     │
│                                                 │                            │
│                      ┌──────────────────────────┼──────────────────────────┐ │
│                      │                          │                          │ │
│                      ▼                          ▼                          ▼ │
│               ┌─────────────┐           ┌─────────────┐           ┌─────────┐│
│               │   Dedupe    │           │   Assign    │           │  Alert  ││
│               │   Check     │           │   Owner     │           │ if Crit ││
│               └─────────────┘           └─────────────┘           └─────────┘│
│                                                                               │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. Compliance Tools Integration

### 5.1 Overview

Integration with GRC (Governance, Risk, and Compliance) platforms for automated compliance monitoring and evidence collection.

### 5.2 Supported Platforms

```yaml
compliance_tools:
  # Vanta
  vanta:
    enabled: true
    api_url: "https://api.vanta.com"
    api_key_env_var: "VANTA_API_KEY"
    integrations:
      - aws
      - github
      - okta
      - datadog
    evidence_sync:
      enabled: true
      frequency: "daily"
      evidence_types:
        - "access_reviews"
        - "security_training"
        - "vulnerability_scans"

  # Drata
  drata:
    enabled: true
    api_url: "https://api.drata.com"
    api_key_env_var: "DRATA_API_KEY"
    sync_controls: true
    evidence_collection:
      automated: true
      manual_upload_enabled: true

  # OneTrust
  onetrust:
    enabled: true
    api_url: "https://app.onetrust.com/api"
    client_id_env_var: "ONETRUST_CLIENT_ID"
    client_secret_env_var: "ONETRUST_CLIENT_SECRET"
    modules:
      - privacy_management
      - vendor_risk
      - data_mapping
```

### 5.3 Compliance Platform Interface

```typescript
interface CompliancePlatformService {
  // Control Management
  listControls(framework?: string): Promise<Control[]>;
  getControlStatus(controlId: string): Promise<ControlStatus>;
  updateControlStatus(controlId: string, status: ControlStatusUpdate): Promise<void>;

  // Evidence Management
  uploadEvidence(controlId: string, evidence: Evidence): Promise<string>;
  listEvidence(controlId: string): Promise<EvidenceItem[]>;
  getEvidenceUrl(evidenceId: string): Promise<string>;

  // Test Results
  submitTestResult(controlId: string, result: TestResult): Promise<void>;
  getTestHistory(controlId: string): Promise<TestResult[]>;

  // Findings
  createFinding(finding: Finding): Promise<string>;
  updateFinding(findingId: string, update: FindingUpdate): Promise<void>;
  listFindings(filters?: FindingFilters): Promise<Finding[]>;

  // Reports
  generateComplianceReport(framework: string, period: DateRange): Promise<Report>;
}

interface Control {
  id: string;
  code: string;
  name: string;
  description: string;
  framework: string;
  category: string;
  status: 'NOT_STARTED' | 'IN_PROGRESS' | 'IMPLEMENTED' | 'EFFECTIVE';
  owner: string;
  evidence_required: string[];
  test_frequency: string;
  last_tested: Date;
  next_test_due: Date;
}

interface Evidence {
  type: 'SCREENSHOT' | 'DOCUMENT' | 'LOG_EXPORT' | 'CONFIGURATION' | 'ATTESTATION';
  title: string;
  description: string;
  file?: Buffer;
  file_name?: string;
  mime_type?: string;
  url?: string;
  period_start: Date;
  period_end: Date;
  collected_by: string;
  collection_method: 'AUTOMATED' | 'MANUAL';
}

interface TestResult {
  control_id: string;
  test_date: Date;
  tester: string;
  result: 'PASS' | 'FAIL' | 'PARTIAL' | 'NOT_APPLICABLE';
  procedure_followed: string;
  observations: string;
  evidence_ids: string[];
  exceptions: string[];
  recommendations: string[];
}
```

### 5.4 Automated Evidence Collection

```typescript
interface AutomatedEvidenceCollector {
  // Collection Jobs
  scheduleCollection(config: CollectionConfig): Promise<string>;
  runCollection(jobId: string): Promise<CollectionResult>;
  getCollectionStatus(jobId: string): Promise<CollectionStatus>;

  // Evidence Sources
  collectAccessLogs(params: AccessLogParams): Promise<Evidence>;
  collectConfigurationSnapshot(params: ConfigParams): Promise<Evidence>;
  collectSecurityScanResults(scanId: string): Promise<Evidence>;
  collectTrainingRecords(params: TrainingParams): Promise<Evidence>;
  collectAccessReviews(reviewId: string): Promise<Evidence>;
}

interface CollectionConfig {
  control_ids: string[];
  evidence_types: string[];
  schedule: string;  // Cron expression
  notification_recipients: string[];
  auto_upload: boolean;
}

// Example: Automated access review evidence collection
async function collectAccessReviewEvidence(reviewId: string): Promise<Evidence> {
  const review = await accessReviewService.getReview(reviewId);
  const report = await accessReviewService.generateReport(reviewId);

  return {
    type: 'DOCUMENT',
    title: `Access Review - ${review.name}`,
    description: `Quarterly access review completed on ${review.completed_at}`,
    file: report,
    file_name: `access_review_${reviewId}.pdf`,
    mime_type: 'application/pdf',
    period_start: review.period_start,
    period_end: review.period_end,
    collected_by: 'system',
    collection_method: 'AUTOMATED'
  };
}
```

---

## 6. Identity Provider Integration

### 6.1 SAML/OIDC Integration

```yaml
identity_providers:
  # Primary IdP (Okta)
  okta:
    enabled: true
    type: "OIDC"
    issuer: "https://los.okta.com"
    client_id_env_var: "OKTA_CLIENT_ID"
    client_secret_env_var: "OKTA_CLIENT_SECRET"
    authorization_endpoint: "https://los.okta.com/oauth2/default/v1/authorize"
    token_endpoint: "https://los.okta.com/oauth2/default/v1/token"
    userinfo_endpoint: "https://los.okta.com/oauth2/default/v1/userinfo"
    jwks_uri: "https://los.okta.com/oauth2/default/v1/keys"
    scopes:
      - "openid"
      - "profile"
      - "email"
      - "groups"
    claims_mapping:
      user_id: "sub"
      email: "email"
      name: "name"
      groups: "groups"
      roles: "los_roles"

  # Backup IdP (Azure AD)
  azure_ad:
    enabled: true
    type: "OIDC"
    tenant_id: "tenant-id"
    client_id_env_var: "AZURE_CLIENT_ID"
    client_secret_env_var: "AZURE_CLIENT_SECRET"
    issuer: "https://login.microsoftonline.com/{tenant}/v2.0"
```

### 6.2 SCIM Provisioning

```yaml
scim:
  enabled: true
  endpoint: "/scim/v2"
  bearer_token_env_var: "SCIM_BEARER_TOKEN"

  # User Provisioning
  users:
    create_enabled: true
    update_enabled: true
    delete_enabled: false  # Deactivate instead
    attribute_mapping:
      userName: "email"
      name.givenName: "first_name"
      name.familyName: "last_name"
      emails[primary].value: "email"
      active: "is_active"
      groups: "role_assignments"

  # Group Provisioning
  groups:
    sync_enabled: true
    attribute_mapping:
      displayName: "name"
      members: "user_ids"
```

---

## 7. Alert and Notification Integration

### 7.1 PagerDuty Integration

```yaml
pagerduty:
  enabled: true
  api_key_env_var: "PAGERDUTY_API_KEY"
  routing_key_env_var: "PAGERDUTY_ROUTING_KEY"

  # Service Configuration
  services:
    security_critical:
      service_id: "P123ABC"
      escalation_policy_id: "POLICYID"
      urgency: "high"
    security_high:
      service_id: "P456DEF"
      escalation_policy_id: "POLICYID"
      urgency: "high"
    security_medium:
      service_id: "P789GHI"
      escalation_policy_id: "POLICYID"
      urgency: "low"

  # Event Routing
  routing:
    - severity: "CRITICAL"
      service: "security_critical"
    - severity: "HIGH"
      service: "security_high"
    - severity: "MEDIUM"
      service: "security_medium"
```

### 7.2 Slack Integration

```yaml
slack:
  enabled: true
  bot_token_env_var: "SLACK_BOT_TOKEN"

  # Channel Configuration
  channels:
    security_alerts: "#security-alerts"
    security_incidents: "#security-incidents"
    compliance_updates: "#compliance"
    audit_notifications: "#audit-log"

  # Message Templates
  templates:
    security_event:
      title: "Security Event: {event_type}"
      color_by_severity:
        CRITICAL: "#FF0000"
        HIGH: "#FFA500"
        MEDIUM: "#FFFF00"
        LOW: "#00FF00"
      fields:
        - "Severity"
        - "Source IP"
        - "User"
        - "Description"
```

### 7.3 Email Integration

```yaml
email:
  enabled: true
  provider: "ses"  # or "sendgrid", "smtp"

  # AWS SES Configuration
  ses:
    region: "us-east-1"
    from_address: "security@los.example.com"
    reply_to: "security-team@example.com"

  # Distribution Lists
  distribution_lists:
    security_team: "security-team@example.com"
    compliance_team: "compliance@example.com"
    executive_team: "executives@example.com"
    legal_team: "legal@example.com"

  # Templates
  templates:
    security_incident:
      subject: "[{severity}] Security Incident: {title}"
      template_id: "security-incident-v1"
    compliance_alert:
      subject: "Compliance Alert: {control_code} - {status}"
      template_id: "compliance-alert-v1"
    breach_notification:
      subject: "[URGENT] Data Breach Notification Required"
      template_id: "breach-notification-v1"
```

---

## 8. Integration Health Monitoring

### 8.1 Health Check Configuration

```yaml
integration_health:
  check_interval_seconds: 60

  health_checks:
    aws_kms:
      type: "api"
      endpoint: "describe-key"
      timeout_seconds: 5
      critical: true

    vault:
      type: "api"
      endpoint: "/v1/sys/health"
      timeout_seconds: 5
      critical: true

    splunk_hec:
      type: "http"
      endpoint: "/services/collector/health"
      timeout_seconds: 5
      critical: false

    datadog:
      type: "api"
      endpoint: "/api/v1/validate"
      timeout_seconds: 5
      critical: false

    pagerduty:
      type: "api"
      endpoint: "/abilities"
      timeout_seconds: 5
      critical: true

  alerting:
    consecutive_failures: 3
    notification_channels:
      - "pagerduty"
      - "slack"
```

### 8.2 Circuit Breaker Configuration

```yaml
circuit_breakers:
  default:
    failure_threshold: 5
    success_threshold: 2
    timeout_seconds: 30
    half_open_max_calls: 3

  overrides:
    aws_kms:
      failure_threshold: 3
      timeout_seconds: 60

    vault:
      failure_threshold: 3
      timeout_seconds: 60

    splunk_hec:
      failure_threshold: 10
      timeout_seconds: 10
```

---

## Integration Version Control

| Attribute | Value |
|-----------|-------|
| Version | 1.0.0 |
| Last Updated | 2024-01-15 |
| Authors | LOS Security Architecture Team |
| Status | Draft |
