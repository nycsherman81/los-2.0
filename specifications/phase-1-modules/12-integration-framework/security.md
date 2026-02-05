# Module 12: Integration Framework - Security Specification

## Overview

This document defines the comprehensive security controls, authentication mechanisms, authorization policies, and data protection measures for the Integration Framework module. Security is paramount as this module handles third-party access to sensitive financial and personal data.

---

## 1. API Authentication

### 1.1 Authentication Methods

The Integration Framework supports multiple authentication methods to accommodate different integration scenarios.

#### 1.1.1 OAuth 2.0 Authentication

**Client Credentials Flow (Machine-to-Machine)**

```
┌──────────────┐                                    ┌──────────────┐
│   Client     │                                    │    Auth      │
│  Application │                                    │   Server     │
└──────┬───────┘                                    └──────┬───────┘
       │                                                    │
       │  POST /oauth/token                                 │
       │  grant_type=client_credentials                     │
       │  client_id=xxx                                     │
       │  client_secret=xxx                                 │
       │  scope=loans:read                                  │
       │─────────────────────────────────────────────────▶│
       │                                                    │
       │                                                    │ Validate
       │                                                    │ credentials
       │                                                    │
       │  {                                                 │
       │    "access_token": "eyJ...",                       │
       │    "token_type": "Bearer",                         │
       │    "expires_in": 3600,                             │
       │    "scope": "loans:read"                           │
       │  }                                                 │
       │◀─────────────────────────────────────────────────│
       │                                                    │
```

**Authorization Code Flow (User-Delegated Access)**

```
┌──────────────┐                  ┌──────────────┐                  ┌──────────────┐
│    User      │                  │   Client     │                  │    Auth      │
│   Browser    │                  │  Application │                  │   Server     │
└──────┬───────┘                  └──────┬───────┘                  └──────┬───────┘
       │                                 │                                 │
       │  Click "Connect"                │                                 │
       │────────────────────────────────▶│                                 │
       │                                 │                                 │
       │  Redirect to /authorize         │                                 │
       │  with PKCE challenge            │                                 │
       │◀────────────────────────────────│                                 │
       │                                 │                                 │
       │  GET /authorize?                │                                 │
       │  response_type=code&            │                                 │
       │  client_id=xxx&                 │                                 │
       │  code_challenge=xxx&            │                                 │
       │  redirect_uri=xxx               │                                 │
       │─────────────────────────────────────────────────────────────────▶│
       │                                 │                                 │
       │  User logs in and consents      │                                 │
       │◀─────────────────────────────────────────────────────────────────│
       │                                 │                                 │
       │  Redirect with code             │                                 │
       │────────────────────────────────▶│                                 │
       │                                 │                                 │
       │                                 │  POST /oauth/token              │
       │                                 │  with code and PKCE verifier    │
       │                                 │────────────────────────────────▶│
       │                                 │                                 │
       │                                 │  Access & Refresh tokens        │
       │                                 │◀────────────────────────────────│
```

**OAuth 2.0 Configuration**

```yaml
oauth2:
  # Token settings
  access_token_ttl: 3600  # 1 hour
  refresh_token_ttl: 2592000  # 30 days
  authorization_code_ttl: 600  # 10 minutes

  # PKCE settings (required for authorization code flow)
  pkce:
    required: true
    methods:
      - S256  # SHA-256 (required)
    code_verifier:
      min_length: 43
      max_length: 128

  # Token format
  token_format: jwt
  signing_algorithm: RS256
  key_rotation_days: 90

  # JWT claims
  required_claims:
    - iss  # Issuer
    - sub  # Subject (client_id or user_id)
    - aud  # Audience
    - exp  # Expiration
    - iat  # Issued at
    - jti  # JWT ID (for revocation)
    - scope  # Granted scopes
    - tenant_id  # Tenant context

  # Token validation
  clock_skew_seconds: 60
  validate_nbf: true
```

#### 1.1.2 API Key Authentication

**API Key Format**

```
Format: los_{env}{random7}__{secret40}
Example: los_p7k8m2n3__a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0

Components:
- Prefix: "los_" (4 chars)
- Environment: p=production, s=sandbox, t=staging (1 char)
- Random ID: alphanumeric (7 chars)
- Separator: "__" (2 chars)
- Secret: cryptographic random (40 chars)

Storage:
- key_prefix: First 12 characters (visible to user)
- key_hash: SHA-256 of full key (for validation)
- key_fingerprint: SHA-256 of key_hash (for audit logs)
```

**API Key Security Controls**

```yaml
api_key_security:
  # Hashing
  hash_algorithm: SHA-256
  iterations: 1  # Single hash (key has high entropy)

  # Rotation
  max_age_days: 365
  rotation_reminder_days: 30
  grace_period_hours: 24

  # Rate limiting
  default_rate_limit:
    per_minute: 60
    per_hour: 1000
    per_day: 10000

  # IP restrictions
  ip_allowlist:
    enabled: true
    max_ranges: 20
    validate_cidr: true

  # Usage limits
  max_keys_per_client: 10
  max_scopes_per_key: 50
```

### 1.2 Authentication Validation

**Token Validation Flow**

```python
class TokenValidator:
    async def validate(self, request: Request) -> AuthContext:
        """Validate authentication and return context"""
        auth_header = request.headers.get('Authorization', '')

        if auth_header.startswith('Bearer '):
            return await self.validate_bearer_token(auth_header[7:])
        elif auth_header.startswith('ApiKey '):
            return await self.validate_api_key(auth_header[7:])
        else:
            raise AuthenticationError('Invalid authorization header')

    async def validate_bearer_token(self, token: str) -> AuthContext:
        """Validate OAuth 2.0 Bearer token"""
        # Decode JWT
        try:
            claims = jwt.decode(
                token,
                key=await self.get_public_key(),
                algorithms=['RS256'],
                audience=self.config.audience,
                issuer=self.config.issuer
            )
        except jwt.ExpiredSignatureError:
            raise AuthenticationError('Token expired', code='TOKEN_EXPIRED')
        except jwt.InvalidTokenError as e:
            raise AuthenticationError(f'Invalid token: {e}')

        # Check if token is revoked
        if await self.is_token_revoked(claims['jti']):
            raise AuthenticationError('Token revoked', code='TOKEN_REVOKED')

        # Check tenant status
        tenant = await self.get_tenant(claims['tenant_id'])
        if tenant.status != 'active':
            raise AuthenticationError('Tenant not active')

        return AuthContext(
            auth_type='bearer',
            tenant_id=claims['tenant_id'],
            client_id=claims.get('client_id'),
            user_id=claims.get('sub'),
            scopes=claims.get('scope', '').split(),
            claims=claims
        )

    async def validate_api_key(self, api_key: str) -> AuthContext:
        """Validate API Key"""
        # Validate format
        if not self.validate_key_format(api_key):
            raise AuthenticationError('Invalid API key format')

        # Extract prefix
        prefix = api_key[:12]

        # Look up key by hash
        key_hash = hashlib.sha256(api_key.encode()).hexdigest()
        key_record = await self.db.get_api_key(key_hash=key_hash)

        if not key_record:
            await self.log_failed_auth(prefix=prefix)
            raise AuthenticationError('Invalid API key')

        # Check key status
        if key_record.status != 'active':
            raise AuthenticationError(f'API key {key_record.status}')

        # Check expiration
        if key_record.expires_at and key_record.expires_at < now():
            raise AuthenticationError('API key expired')

        # Check IP restrictions
        if key_record.enforce_ip_restriction:
            if not self.is_ip_allowed(request.client_ip, key_record.allowed_ip_ranges):
                raise AuthenticationError('IP not allowed', code='IP_NOT_ALLOWED')

        # Update last used
        await self.update_key_usage(key_record.id, request)

        return AuthContext(
            auth_type='api_key',
            tenant_id=key_record.tenant_id,
            client_id=key_record.api_client_id,
            api_key_id=key_record.id,
            scopes=key_record.granted_scopes
        )
```

### 1.3 Multi-Factor Authentication (MFA)

**Step-Up Authentication for Sensitive Operations**

```yaml
mfa_requirements:
  # Operations requiring MFA step-up
  required_for:
    - api_key.create
    - api_key.rotate
    - webhook.create
    - connector.credentials.update
    - sandbox.production_data
    - admin.scope_grant

  # MFA methods supported
  methods:
    - totp  # Time-based OTP
    - sms   # SMS verification
    - email # Email verification

  # Session MFA validity
  mfa_session_ttl: 3600  # 1 hour
  require_fresh_mfa: true  # For each sensitive operation
```

---

## 2. Webhook Signature Verification

### 2.1 Signature Generation

**HMAC-SHA256 Signature Scheme**

```python
def generate_webhook_signature(
    secret: str,
    timestamp: int,
    body: str
) -> str:
    """Generate webhook signature"""
    # Create message to sign
    message = f"{timestamp}.{body}"

    # Generate HMAC-SHA256
    signature = hmac.new(
        key=secret.encode('utf-8'),
        msg=message.encode('utf-8'),
        digestmod=hashlib.sha256
    ).hexdigest()

    return f"sha256={signature}"
```

**Webhook Request Headers**

```http
X-Webhook-ID: evt_550e8400e29b41d4a716446655440000
X-Webhook-Timestamp: 1705319400
X-Webhook-Signature: sha256=a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9d0e1f2
```

### 2.2 Signature Verification (Recipient Side)

```python
def verify_webhook_signature(
    secret: str,
    timestamp_header: str,
    signature_header: str,
    body: str,
    tolerance_seconds: int = 300
) -> bool:
    """
    Verify webhook signature
    Returns True if signature is valid
    Raises WebhookVerificationError if invalid
    """
    # Validate timestamp freshness
    timestamp = int(timestamp_header)
    current_time = int(time.time())

    if abs(current_time - timestamp) > tolerance_seconds:
        raise WebhookVerificationError(
            'Timestamp outside tolerance window',
            code='TIMESTAMP_EXPIRED'
        )

    # Reconstruct expected signature
    expected_signature = generate_webhook_signature(secret, timestamp, body)

    # Constant-time comparison to prevent timing attacks
    if not hmac.compare_digest(expected_signature, signature_header):
        raise WebhookVerificationError(
            'Signature mismatch',
            code='INVALID_SIGNATURE'
        )

    return True
```

### 2.3 Secret Rotation

**Dual-Secret Support During Rotation**

```yaml
webhook_secret_rotation:
  # Grace period for old secret
  grace_period_hours: 24

  # During rotation, both secrets are valid
  validation_order:
    - new_secret
    - old_secret  # Only during grace period

  # Signature format during rotation
  multiple_signatures: false  # Single signature, try both secrets
```

### 2.4 Replay Protection

```python
class WebhookReplayProtection:
    """Prevent webhook replay attacks"""

    def __init__(self, redis_client, ttl_seconds=3600):
        self.redis = redis_client
        self.ttl = ttl_seconds

    async def check_and_record(self, webhook_id: str) -> bool:
        """
        Check if webhook ID has been seen before.
        Records the ID if not seen.
        Returns True if this is a new webhook.
        """
        key = f"webhook:seen:{webhook_id}"

        # Try to set with NX (only if not exists)
        was_set = await self.redis.set(
            key,
            "1",
            nx=True,
            ex=self.ttl
        )

        if not was_set:
            # Webhook ID already seen - potential replay
            return False

        return True
```

---

## 3. Connector Sandboxing

### 3.1 Execution Isolation

**Connector Execution Security Model**

```
┌────────────────────────────────────────────────────────────────────────────┐
│                        Connector Execution Environment                      │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │                    Security Boundary (Container)                      │  │
│  │                                                                       │  │
│  │  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐              │  │
│  │  │  Request    │    │  Transform  │    │  Response   │              │  │
│  │  │  Validator  │───▶│   Engine    │───▶│  Sanitizer  │              │  │
│  │  └─────────────┘    └─────────────┘    └─────────────┘              │  │
│  │         │                  │                  │                      │  │
│  │         ▼                  ▼                  ▼                      │  │
│  │  ┌─────────────────────────────────────────────────────────────┐   │  │
│  │  │                    Credential Vault                          │   │  │
│  │  │  (Encrypted, Tenant-Isolated, Short-Lived Access)           │   │  │
│  │  └─────────────────────────────────────────────────────────────┘   │  │
│  │                                                                       │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                    │                                       │
│                                    ▼                                       │
│                         ┌─────────────────┐                               │
│                         │   Egress Proxy  │                               │
│                         │  (URL Allowlist)│                               │
│                         └────────┬────────┘                               │
│                                  │                                         │
└──────────────────────────────────┼─────────────────────────────────────────┘
                                   │
                                   ▼
                          External Partner APIs
```

### 3.2 Network Security

**Egress Controls**

```yaml
connector_network_security:
  # Egress proxy configuration
  egress_proxy:
    enabled: true
    url: http://egress-proxy.internal:8080

  # URL allowlist
  url_allowlist:
    enabled: true
    rules:
      - pattern: "*.equifax.com"
        ports: [443]
        protocols: [https]
      - pattern: "*.experian.com"
        ports: [443]
      - pattern: "*.transunion.com"
        ports: [443]

  # Blocked destinations
  blocklist:
    - "*.internal"
    - "localhost"
    - "127.0.0.1"
    - "169.254.169.254"  # AWS metadata
    - "10.0.0.0/8"       # Private networks
    - "172.16.0.0/12"
    - "192.168.0.0/16"

  # TLS requirements
  tls:
    minimum_version: "TLS1.2"
    verify_certificates: true
    allowed_cipher_suites:
      - TLS_AES_256_GCM_SHA384
      - TLS_CHACHA20_POLY1305_SHA256
      - TLS_AES_128_GCM_SHA256
```

### 3.3 Resource Limits

```yaml
connector_resource_limits:
  # CPU limits
  cpu:
    request: "100m"
    limit: "500m"

  # Memory limits
  memory:
    request: "128Mi"
    limit: "512Mi"

  # Execution time
  timeout:
    connection_ms: 10000
    request_ms: 30000
    total_ms: 60000

  # Concurrent executions
  max_concurrent_per_tenant: 50
  max_concurrent_per_connector: 20

  # Payload limits
  max_request_size_mb: 10
  max_response_size_mb: 50
```

### 3.4 Credential Security

**Credential Encryption**

```yaml
credential_security:
  # Encryption algorithm
  encryption:
    algorithm: AES-256-GCM
    key_derivation: HKDF-SHA256

  # Key management
  key_management:
    provider: aws_kms
    key_rotation_days: 90
    envelope_encryption: true

  # Access controls
  access:
    require_audit_log: true
    max_access_duration_seconds: 300
    single_use_tokens: true

  # Storage
  storage:
    credentials_encrypted: true
    never_log_credentials: true
    never_include_in_responses: true
```

**Credential Access Pattern**

```python
class CredentialVault:
    """Secure credential access for connector execution"""

    async def get_credentials(
        self,
        config_id: str,
        execution_id: str,
        purpose: str
    ) -> DecryptedCredentials:
        """
        Retrieve credentials for connector execution.
        Implements short-lived access pattern.
        """
        # Verify execution context
        execution = await self.verify_execution(execution_id)
        if not execution.is_active:
            raise SecurityError('Execution not active')

        # Get encrypted credentials
        config = await self.db.get_connector_config(config_id)

        # Decrypt using envelope encryption
        data_key = await self.kms.decrypt(config.credentials_key_id)
        credentials = self.decrypt_credentials(
            config.credentials_encrypted,
            data_key
        )

        # Audit log
        await self.audit_log.record(
            event='credential_access',
            config_id=config_id,
            execution_id=execution_id,
            purpose=purpose
        )

        # Return with auto-expiry
        return DecryptedCredentials(
            credentials=credentials,
            expires_at=datetime.utcnow() + timedelta(seconds=300),
            execution_id=execution_id
        )

    async def destroy_credentials(self, execution_id: str):
        """Securely destroy credentials after use"""
        # Clear from memory
        await self.memory_cache.delete(f"creds:{execution_id}")

        # Audit log
        await self.audit_log.record(
            event='credential_destroyed',
            execution_id=execution_id
        )
```

---

## 4. Rate Limiting as Security Control

### 4.1 Rate Limiting for Security

Rate limiting serves as a critical security control beyond just resource management.

**Security-Focused Rate Limits**

```yaml
security_rate_limits:
  # Authentication endpoints (brute force protection)
  authentication:
    oauth_token:
      per_ip_per_minute: 10
      per_client_per_minute: 30
      lockout_threshold: 10
      lockout_duration_minutes: 15

  # Failed authentication
  failed_auth:
    per_ip_per_hour: 20
    lockout_threshold: 10
    lockout_duration_minutes: 60
    alert_threshold: 5

  # API key validation
  api_key_validation:
    per_ip_per_minute: 100
    invalid_key_per_ip_per_hour: 10
    alert_threshold: 5

  # Webhook creation (prevent abuse)
  webhook_creation:
    per_tenant_per_hour: 50
    per_client_per_hour: 20

  # Connector execution (cost control)
  connector_execution:
    per_tenant_per_minute: 100
    per_connector_per_minute: 50
    expensive_operations_per_hour: 100

  # AI generation (cost control)
  ai_generation:
    per_tenant_per_hour: 5
    per_tenant_per_day: 20
```

### 4.2 Abuse Detection

**Pattern-Based Abuse Detection**

```python
class AbuseDetector:
    """Detect and respond to abuse patterns"""

    patterns = {
        'credential_stuffing': {
            'condition': 'failed_auth > 10 in 5 minutes from same IP',
            'action': 'block_ip_30_minutes',
            'severity': 'high'
        },
        'api_enumeration': {
            'condition': '404_responses > 50 in 10 minutes',
            'action': 'throttle_to_10_per_minute',
            'severity': 'medium'
        },
        'scraping': {
            'condition': 'requests > 1000 in 5 minutes to read endpoints',
            'action': 'captcha_challenge',
            'severity': 'low'
        },
        'webhook_bombing': {
            'condition': 'webhook_subscriptions > 20 in 1 hour',
            'action': 'block_webhook_creation',
            'severity': 'medium'
        }
    }

    async def check(self, request: Request, response: Response):
        """Check for abuse patterns after request"""
        for pattern_name, pattern in self.patterns.items():
            if await self.matches_pattern(request, response, pattern):
                await self.handle_abuse(
                    pattern_name,
                    pattern,
                    request
                )

    async def handle_abuse(
        self,
        pattern_name: str,
        pattern: dict,
        request: Request
    ):
        """Handle detected abuse"""
        # Log security event
        await self.security_log.record(
            event='abuse_detected',
            pattern=pattern_name,
            severity=pattern['severity'],
            client_ip=request.client_ip,
            tenant_id=request.tenant_id
        )

        # Apply action
        action = pattern['action']
        if action.startswith('block_ip'):
            await self.block_ip(request.client_ip, action)
        elif action.startswith('throttle'):
            await self.apply_throttle(request.client_id, action)

        # Alert security team for high severity
        if pattern['severity'] == 'high':
            await self.alert_security_team(pattern_name, request)
```

### 4.3 Distributed Rate Limiting

**Redis-Based Rate Limiter**

```python
class DistributedRateLimiter:
    """
    Redis-based distributed rate limiter using sliding window.
    """

    def __init__(self, redis_client):
        self.redis = redis_client

    async def check_rate_limit(
        self,
        key: str,
        limit: int,
        window_seconds: int
    ) -> RateLimitResult:
        """
        Check rate limit using sliding window algorithm.
        Returns result with remaining quota and reset time.
        """
        now = time.time()
        window_start = now - window_seconds

        # Lua script for atomic rate limiting
        lua_script = """
        local key = KEYS[1]
        local now = tonumber(ARGV[1])
        local window = tonumber(ARGV[2])
        local limit = tonumber(ARGV[3])

        -- Remove old entries
        redis.call('ZREMRANGEBYSCORE', key, '-inf', now - window)

        -- Get current count
        local count = redis.call('ZCARD', key)

        if count < limit then
            -- Add new request
            redis.call('ZADD', key, now, now .. ':' .. math.random())
            redis.call('EXPIRE', key, window + 1)
            return {count + 1, limit - count - 1, 0}
        else
            -- Rate limited
            local oldest = redis.call('ZRANGE', key, 0, 0, 'WITHSCORES')
            local retry_after = oldest[2] + window - now
            return {count, 0, math.ceil(retry_after)}
        end
        """

        result = await self.redis.eval(
            lua_script,
            keys=[key],
            args=[now, window_seconds, limit]
        )

        return RateLimitResult(
            current_count=result[0],
            remaining=result[1],
            retry_after=result[2],
            limited=result[1] == 0
        )
```

---

## 5. Partner Data Isolation

### 5.1 Tenant Isolation Model

**Multi-Tenant Data Isolation**

```
┌───────────────────────────────────────────────────────────────────────────┐
│                          Integration Framework                             │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│   ┌─────────────────────────────────────────────────────────────────────┐ │
│   │                    Request Processing Layer                          │ │
│   │                                                                       │ │
│   │  1. Extract tenant_id from auth token                                │ │
│   │  2. Set PostgreSQL session variable: SET app.current_tenant_id      │ │
│   │  3. All queries filtered by RLS policies                            │ │
│   │                                                                       │ │
│   └─────────────────────────────────────────────────────────────────────┘ │
│                                                                            │
│   ┌────────────────┐  ┌────────────────┐  ┌────────────────┐            │
│   │   Tenant A     │  │   Tenant B     │  │   Tenant C     │            │
│   │   Schema       │  │   Schema       │  │   Schema       │            │
│   ├────────────────┤  ├────────────────┤  ├────────────────┤            │
│   │ • API Clients  │  │ • API Clients  │  │ • API Clients  │            │
│   │ • API Keys     │  │ • API Keys     │  │ • API Keys     │            │
│   │ • Webhooks     │  │ • Webhooks     │  │ • Webhooks     │            │
│   │ • Connectors   │  │ • Connectors   │  │ • Connectors   │            │
│   │ • Executions   │  │ • Executions   │  │ • Executions   │            │
│   └────────────────┘  └────────────────┘  └────────────────┘            │
│                                                                            │
│   ┌─────────────────────────────────────────────────────────────────────┐ │
│   │                    Shared Schema (Platform)                          │ │
│   │                                                                       │ │
│   │  • Connector Catalog (read-only for tenants)                        │ │
│   │  • Integration Templates (read-only)                                 │ │
│   │  • API Scopes (read-only)                                           │ │
│   │  • Rate Limit Configurations                                         │ │
│   │                                                                       │ │
│   └─────────────────────────────────────────────────────────────────────┘ │
│                                                                            │
└───────────────────────────────────────────────────────────────────────────┘
```

### 5.2 Row-Level Security Policies

**PostgreSQL RLS Implementation**

```sql
-- Enable RLS on all tenant tables
ALTER TABLE integration.api_clients ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.api_keys ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.webhook_subscriptions ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration.connector_configurations ENABLE ROW LEVEL SECURITY;

-- API Clients policy
CREATE POLICY api_clients_tenant_isolation ON integration.api_clients
    FOR ALL
    USING (
        tenant_id = current_setting('app.current_tenant_id', true)::UUID
        OR current_setting('app.is_platform_admin', true)::BOOLEAN = true
    );

-- API Keys policy (includes user restriction)
CREATE POLICY api_keys_tenant_isolation ON integration.api_keys
    FOR ALL
    USING (
        tenant_id = current_setting('app.current_tenant_id', true)::UUID
        AND (
            user_id IS NULL  -- Tenant-level key
            OR user_id = current_setting('app.current_user_id', true)::UUID
            OR current_setting('app.has_permission_keys_read_all', true)::BOOLEAN = true
        )
    );

-- Connector Configurations policy
CREATE POLICY connector_configs_tenant_isolation ON integration.connector_configurations
    FOR ALL
    USING (
        tenant_id = current_setting('app.current_tenant_id', true)::UUID
        OR current_setting('app.is_platform_admin', true)::BOOLEAN = true
    );

-- Prevent cross-tenant queries
CREATE POLICY prevent_cross_tenant ON integration.connector_executions
    FOR ALL
    USING (
        tenant_id = current_setting('app.current_tenant_id', true)::UUID
    );
```

### 5.3 API Client Isolation

**Cross-Client Data Protection**

```yaml
client_isolation:
  # Each API client only sees their own data
  data_visibility:
    api_keys: "own_client_only"
    webhooks: "own_client_only"
    executions: "own_client_only"
    analytics: "own_client_only"

  # Shared data (read-only)
  shared_resources:
    connectors: "all_published"
    templates: "all_published"
    scopes: "all_active"

  # Cross-client restrictions
  restrictions:
    cannot_access_other_client_keys: true
    cannot_access_other_client_webhooks: true
    cannot_see_other_client_usage: true
```

### 5.4 Partner API Data Handling

**Data Flow Security**

```yaml
partner_data_security:
  # Inbound data (from partner APIs)
  inbound:
    encryption_in_transit: required
    validation: strict
    sanitization: enabled
    pii_detection: enabled
    logging: sanitized_only

  # Outbound data (to partner APIs)
  outbound:
    encryption_in_transit: required
    minimum_necessary: true
    pii_masking: configurable
    audit_logging: enabled

  # Data storage
  storage:
    cache_ttl_minutes: 15
    encrypt_at_rest: required
    pii_encryption: separate_key
    retention_policy: per_connector

  # Data in logs
  logging:
    never_log: [credentials, tokens, ssn, full_account_numbers]
    mask_pii: true
    mask_pattern: "****{last4}"
```

### 5.5 Webhook Data Protection

**Webhook Payload Security**

```yaml
webhook_security:
  # Payload encryption (optional, for sensitive data)
  encryption:
    available: true
    algorithm: AES-256-GCM
    key_exchange: per_subscription

  # Payload filtering
  filtering:
    pii_fields:
      - borrower.ssn
      - borrower.credit_score
      - financial.account_numbers
    masking_options:
      - full_mask  # ****
      - partial_mask  # ***1234
      - exclude  # Remove field

  # Delivery security
  delivery:
    https_required: true
    tls_minimum: "1.2"
    verify_certificate: true
    ip_allowlist_optional: true
```

---

## 6. Additional Security Controls

### 6.1 Audit Logging

**Security Audit Events**

```yaml
audit_events:
  authentication:
    - auth.token.issued
    - auth.token.refreshed
    - auth.token.revoked
    - auth.failed_attempt
    - auth.mfa.challenged
    - auth.mfa.verified

  authorization:
    - authz.scope.granted
    - authz.scope.denied
    - authz.permission.checked

  api_keys:
    - key.created
    - key.rotated
    - key.revoked
    - key.used

  connectors:
    - connector.credentials.accessed
    - connector.credentials.rotated
    - connector.execution.started
    - connector.execution.completed

  security:
    - security.rate_limit.exceeded
    - security.abuse.detected
    - security.ip.blocked
    - security.circuit_breaker.opened
```

**Audit Log Format**

```json
{
  "event_id": "evt_123456",
  "event_type": "auth.token.issued",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "tenant_id": "tenant-uuid",
  "actor": {
    "type": "api_client",
    "id": "client-uuid",
    "ip": "192.168.1.100",
    "user_agent": "IntegrationClient/1.0"
  },
  "resource": {
    "type": "oauth_token",
    "id": "token-jti"
  },
  "action": {
    "name": "issue",
    "result": "success"
  },
  "context": {
    "scopes_granted": ["loans:read"],
    "token_ttl": 3600,
    "grant_type": "client_credentials"
  },
  "request": {
    "id": "req-uuid",
    "correlation_id": "corr-uuid"
  }
}
```

### 6.2 Secret Management

**Secret Storage and Rotation**

```yaml
secret_management:
  # Storage provider
  provider: aws_secrets_manager

  # Secret types
  secrets:
    oauth_client_secrets:
      rotation_days: 90
      notification_days: 14
      auto_rotate: false
      version_history: 3

    webhook_secrets:
      rotation_days: 180
      notification_days: 30
      auto_rotate: false

    connector_credentials:
      rotation_policy: per_connector
      notification_days: 14
      encryption_key_rotation: 90

  # Emergency rotation
  emergency:
    available: true
    requires_mfa: true
    audit_level: high
```

### 6.3 Input Validation

**Security-Focused Input Validation**

```yaml
input_validation:
  # URL validation
  urls:
    allowed_schemes: [https]
    blocked_schemes: [file, ftp, data, javascript]
    blocked_hosts:
      - localhost
      - "127.0.0.1"
      - "0.0.0.0"
      - "*.internal"
      - metadata.google.internal
      - 169.254.169.254
    validate_dns: true
    follow_redirects: false

  # JSON validation
  json:
    max_depth: 20
    max_string_length: 1000000
    max_array_length: 10000
    reject_duplicate_keys: true

  # Header validation
  headers:
    max_header_size: 8192
    max_headers: 100
    blocked_headers:
      - X-Forwarded-For  # Set by proxy
      - X-Real-IP

  # Payload validation
  payload:
    max_size_mb: 10
    validate_content_type: true
    sanitize_html: true
```

### 6.4 Security Headers

**Response Security Headers**

```yaml
security_headers:
  # Always included
  Strict-Transport-Security: "max-age=31536000; includeSubDomains; preload"
  X-Content-Type-Options: "nosniff"
  X-Frame-Options: "DENY"
  X-XSS-Protection: "1; mode=block"
  Content-Security-Policy: "default-src 'none'"
  Cache-Control: "no-store, no-cache, must-revalidate"
  Pragma: "no-cache"

  # API-specific
  X-Request-ID: "{request_id}"
  X-Correlation-ID: "{correlation_id}"

  # Removed headers
  remove:
    - Server
    - X-Powered-By
    - X-AspNet-Version
```

### 6.5 Security Monitoring

**Real-Time Security Monitoring**

```yaml
security_monitoring:
  # Metrics to collect
  metrics:
    - auth_failures_per_minute
    - rate_limit_hits_per_minute
    - invalid_api_keys_per_minute
    - suspicious_patterns_detected
    - blocked_ips_count

  # Alerting thresholds
  alerts:
    auth_failures:
      threshold: 100
      window_minutes: 5
      severity: high

    rate_limit_abuse:
      threshold: 1000
      window_minutes: 15
      severity: medium

    invalid_keys:
      threshold: 50
      window_minutes: 10
      severity: medium

  # Integration with SIEM
  siem_integration:
    enabled: true
    format: CEF
    destination: splunk
```

---

## 7. Compliance and Certification

### 7.1 Compliance Requirements

```yaml
compliance:
  soc2:
    enabled: true
    controls:
      - access_control
      - audit_logging
      - encryption
      - monitoring

  pci_dss:
    enabled: conditional  # When processing payment data
    controls:
      - secure_transmission
      - access_restriction
      - audit_trail
      - encryption

  gdpr:
    enabled: true
    controls:
      - data_minimization
      - consent_tracking
      - right_to_erasure
      - data_portability

  ccpa:
    enabled: true
    controls:
      - data_inventory
      - opt_out_mechanism
      - disclosure_tracking
```

### 7.2 Security Certifications

```yaml
certifications:
  integration_framework:
    - SOC 2 Type II
    - ISO 27001
    - PCI DSS Level 1 (for payment connectors)

  connector_requirements:
    basic:
      - HTTPS only
      - Input validation
      - Error handling

    enterprise:
      - SOC 2 compliance
      - Penetration testing
      - Security review
```
