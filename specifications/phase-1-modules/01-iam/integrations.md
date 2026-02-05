# Module 01: Identity & Access Management (IAM) - Integrations

## Overview

This document defines all external integrations for the Identity & Access Management module, including Auth0 Enterprise, SSO providers, event publishing/consumption, and webhook configurations.

---

## 1. Auth0 Enterprise Integration

### 1.1 Auth0 Tenant Configuration

**Environment Setup:**

| Environment | Auth0 Domain | API Audience |
|-------------|--------------|--------------|
| Production | `los-prod.us.auth0.com` | `https://api.los.example.com` |
| Staging | `los-staging.us.auth0.com` | `https://api.staging.los.example.com` |
| Development | `los-dev.us.auth0.com` | `http://localhost:8080` |

**Auth0 Applications:**

| Application | Type | Purpose |
|-------------|------|---------|
| LOS Web App | Single Page Application | Main web application |
| LOS Mobile | Native | iOS and Android apps |
| LOS Backend API | Machine to Machine | Server-side API authentication |
| LOS Management | Machine to Machine | Auth0 Management API access |

### 1.2 OIDC Configuration

**Authorization Endpoint:**
```
GET https://{auth0_domain}/authorize
```

**Token Endpoint:**
```
POST https://{auth0_domain}/oauth/token
```

**OIDC Configuration URL:**
```
https://{auth0_domain}/.well-known/openid-configuration
```

**JWKS URL:**
```
https://{auth0_domain}/.well-known/jwks.json
```

**Supported Flows:**

| Flow | Use Case | Configuration |
|------|----------|---------------|
| Authorization Code + PKCE | Web applications | `response_type=code`, PKCE required |
| Client Credentials | M2M authentication | Service accounts, API keys |
| Refresh Token | Token renewal | Rotating refresh tokens enabled |

**Token Configuration:**

```json
{
  "access_token": {
    "type": "JWT",
    "algorithm": "RS256",
    "expiry": "1 hour",
    "audience": "https://api.los.example.com"
  },
  "id_token": {
    "type": "JWT",
    "algorithm": "RS256",
    "expiry": "1 hour"
  },
  "refresh_token": {
    "type": "opaque",
    "rotation": true,
    "expiry": "30 days",
    "reuse_interval": "60 seconds"
  }
}
```

**Custom Claims:**

```json
{
  "https://los.example.com/tenant_id": "uuid",
  "https://los.example.com/user_id": "uuid",
  "https://los.example.com/roles": ["role_slug_1", "role_slug_2"],
  "https://los.example.com/permissions": ["perm:action"],
  "https://los.example.com/mfa_verified": true
}
```

### 1.3 Auth0 Actions/Rules

**Post-Login Action: Enrich Token with Claims**

```javascript
exports.onExecutePostLogin = async (event, api) => {
  const namespace = 'https://los.example.com';

  // Fetch user metadata from LOS database
  const userInfo = await fetchUserFromLOS(event.user.user_id);

  if (!userInfo) {
    api.access.deny('User not found in system');
    return;
  }

  // Check user status
  if (userInfo.status !== 'active') {
    api.access.deny(`Account is ${userInfo.status}`);
    return;
  }

  // Add custom claims
  api.accessToken.setCustomClaim(`${namespace}/tenant_id`, userInfo.tenant_id);
  api.accessToken.setCustomClaim(`${namespace}/user_id`, userInfo.id);
  api.accessToken.setCustomClaim(`${namespace}/roles`, userInfo.roles);
  api.accessToken.setCustomClaim(`${namespace}/permissions`, userInfo.permissions);

  // Track MFA status
  if (event.authentication.methods.find(m => m.name === 'mfa')) {
    api.accessToken.setCustomClaim(`${namespace}/mfa_verified`, true);
  }
};
```

**Post-Registration Action: Webhook to LOS**

```javascript
exports.onExecutePostUserRegistration = async (event) => {
  const webhookUrl = event.secrets.LOS_WEBHOOK_URL;

  await fetch(webhookUrl, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-Auth0-Webhook-Secret': event.secrets.WEBHOOK_SECRET
    },
    body: JSON.stringify({
      event_type: 'user.registered',
      user_id: event.user.user_id,
      email: event.user.email,
      connection: event.connection.name,
      timestamp: new Date().toISOString()
    })
  });
};
```

**Password Reset Action: Notify LOS**

```javascript
exports.onExecutePostChangePassword = async (event) => {
  const webhookUrl = event.secrets.LOS_WEBHOOK_URL;

  await fetch(webhookUrl, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-Auth0-Webhook-Secret': event.secrets.WEBHOOK_SECRET
    },
    body: JSON.stringify({
      event_type: 'user.password_changed',
      user_id: event.user.user_id,
      email: event.user.email,
      timestamp: new Date().toISOString()
    })
  });
};
```

### 1.4 Auth0 Management API Integration

**API Permissions Required:**

| Permission | Scope | Purpose |
|------------|-------|---------|
| `read:users` | Users | Fetch user details |
| `update:users` | Users | Update user metadata |
| `delete:users` | Users | Delete users |
| `create:users` | Users | Create users programmatically |
| `read:user_idp_tokens` | Users | Access IdP tokens |
| `update:users_app_metadata` | Users | Update app metadata |
| `create:user_tickets` | Users | Password reset tickets |
| `read:logs` | Logs | Fetch audit logs |
| `read:connections` | Connections | List connections |

**Management API Client Configuration:**

```go
type Auth0Config struct {
    Domain       string `env:"AUTH0_DOMAIN"`
    ClientID     string `env:"AUTH0_MGMT_CLIENT_ID"`
    ClientSecret string `env:"AUTH0_MGMT_CLIENT_SECRET"`
    Audience     string `env:"AUTH0_MGMT_AUDIENCE"` // https://{domain}/api/v2/
}
```

**Common Operations:**

```go
// Create user in Auth0
func (c *Auth0Client) CreateUser(ctx context.Context, req CreateUserRequest) (*User, error)

// Update user metadata
func (c *Auth0Client) UpdateUserMetadata(ctx context.Context, userID string, metadata map[string]interface{}) error

// Block/Unblock user
func (c *Auth0Client) SetUserBlocked(ctx context.Context, userID string, blocked bool) error

// Create password reset ticket
func (c *Auth0Client) CreatePasswordResetTicket(ctx context.Context, userID string) (string, error)

// Delete user
func (c *Auth0Client) DeleteUser(ctx context.Context, userID string) error

// Get user logs
func (c *Auth0Client) GetUserLogs(ctx context.Context, userID string, opts LogOptions) ([]LogEntry, error)
```

### 1.5 Auth0 Webhook Integration

**Webhook Events Received from Auth0:**

| Event | Auth0 Log Type | LOS Handler |
|-------|----------------|-------------|
| Successful Login | `s` | `handleSuccessfulLogin` |
| Failed Login | `f` | `handleFailedLogin` |
| Password Change | `ss` | `handlePasswordChange` |
| Password Reset Request | `fp` | `handlePasswordResetRequest` |
| MFA Enrollment | `gd_enrollment_complete` | `handleMFAEnrollment` |
| User Signup | `ss` | `handleUserSignup` |
| User Blocked | `api_limit` | `handleUserBlocked` |

**Webhook Endpoint:**

```
POST /webhooks/auth0
```

**Webhook Payload Validation:**

```go
func ValidateAuth0Webhook(req *http.Request, secret string) error {
    signature := req.Header.Get("X-Auth0-Webhook-Signature")
    body, _ := io.ReadAll(req.Body)

    expected := hmac.New(sha256.New, []byte(secret))
    expected.Write(body)
    expectedSignature := hex.EncodeToString(expected.Sum(nil))

    if !hmac.Equal([]byte(signature), []byte(expectedSignature)) {
        return ErrInvalidSignature
    }
    return nil
}
```

### 1.6 Auth0 Log Streaming

**Log Stream Configuration:**

```json
{
  "name": "LOS Event Hub",
  "type": "eventgrid",
  "sink": {
    "azureSubscriptionId": "...",
    "azureResourceGroup": "los-prod",
    "azureRegion": "eastus",
    "azurePartnerTopic": "los-auth0-events"
  },
  "filters": [
    { "type": "s" },
    { "type": "f" },
    { "type": "fp" },
    { "type": "ss" },
    { "type": "gd_enrollment_complete" },
    { "type": "seacft" },
    { "type": "feacft" }
  ]
}
```

---

## 2. SSO Provider Integrations

### 2.1 Enterprise SSO Overview

**Supported Protocols:**
- SAML 2.0
- OpenID Connect (OIDC)
- WS-Federation (legacy)

**Supported Identity Providers:**
- Azure Active Directory (Entra ID)
- Okta
- Google Workspace
- OneLogin
- Ping Identity
- ADFS (Active Directory Federation Services)

### 2.2 Azure Active Directory (Entra ID)

**Configuration Type:** OIDC (preferred) or SAML 2.0

**OIDC Configuration:**

```json
{
  "name": "Azure-AD-{tenant_name}",
  "strategy": "waad",
  "options": {
    "client_id": "{azure_application_id}",
    "client_secret": "{azure_client_secret}",
    "domain": "{tenant}.onmicrosoft.com",
    "tenant_domain": "{tenant}.onmicrosoft.com",
    "domain_aliases": ["customdomain.com"],
    "use_wsfed": false,
    "waad_protocol": "openid-connect",
    "waad_common_endpoint": false,
    "api_enable_users": true,
    "scopes": "openid profile email",
    "set_user_root_attributes": "on_first_login"
  }
}
```

**SAML Configuration:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<EntityDescriptor entityID="https://los-prod.us.auth0.com/samlp/{connection_name}">
  <SPSSODescriptor protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol">
    <NameIDFormat>urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress</NameIDFormat>
    <AssertionConsumerService
      Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
      Location="https://los-prod.us.auth0.com/login/callback?connection={connection_name}"
      index="0"/>
  </SPSSODescriptor>
</EntityDescriptor>
```

**Attribute Mappings:**

| Azure AD Claim | LOS Attribute | Required |
|----------------|---------------|----------|
| `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress` | `email` | Yes |
| `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname` | `first_name` | Yes |
| `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname` | `last_name` | Yes |
| `http://schemas.microsoft.com/identity/claims/objectidentifier` | `azure_oid` | No |
| `http://schemas.microsoft.com/ws/2008/06/identity/claims/groups` | `groups` | No |

**Group-to-Role Mapping:**

```json
{
  "azure_group_id_1": "loan_officer",
  "azure_group_id_2": "underwriter",
  "azure_group_id_3": "tenant_admin"
}
```

### 2.3 Okta

**Configuration Type:** OIDC

**Connection Configuration:**

```json
{
  "name": "Okta-{tenant_name}",
  "strategy": "okta",
  "options": {
    "client_id": "{okta_client_id}",
    "client_secret": "{okta_client_secret}",
    "domain": "{org}.okta.com",
    "authorization_endpoint": "https://{org}.okta.com/oauth2/v1/authorize",
    "token_endpoint": "https://{org}.okta.com/oauth2/v1/token",
    "userinfo_endpoint": "https://{org}.okta.com/oauth2/v1/userinfo",
    "scopes": ["openid", "profile", "email", "groups"],
    "set_user_root_attributes": "on_first_login"
  }
}
```

**Attribute Mappings:**

| Okta Claim | LOS Attribute | Required |
|------------|---------------|----------|
| `email` | `email` | Yes |
| `given_name` | `first_name` | Yes |
| `family_name` | `last_name` | Yes |
| `sub` | `okta_id` | No |
| `groups` | `groups` | No |

### 2.4 Google Workspace

**Configuration Type:** OIDC

**Connection Configuration:**

```json
{
  "name": "Google-{tenant_name}",
  "strategy": "google-oauth2",
  "options": {
    "client_id": "{google_client_id}",
    "client_secret": "{google_client_secret}",
    "allowed_audiences": "{google_client_id}.apps.googleusercontent.com",
    "scope": ["openid", "email", "profile"],
    "set_user_root_attributes": "on_first_login"
  },
  "enabled_clients": ["{los_web_app_client_id}"]
}
```

**Domain Restrictions:**

```json
{
  "options": {
    "allowed_domains": [
      "customerdomain.com",
      "customersubsidiary.com"
    ]
  }
}
```

### 2.5 SSO Connection Management API

**Create SSO Connection:**

```
POST /iam/sso/connections
```

```json
{
  "name": "ACME Corp Azure AD",
  "strategy": "waad",
  "domains": ["acmecorp.com"],
  "options": {
    "client_id": "...",
    "client_secret": "...",
    "tenant_domain": "acmecorp.onmicrosoft.com"
  },
  "auto_provision": true,
  "default_role_id": "role-uuid-1",
  "group_mappings": {
    "group-id-1": "role-uuid-2"
  }
}
```

**Test SSO Connection:**

```
POST /iam/sso/connections/{connection_id}/test
```

**List Tenant SSO Connections:**

```
GET /iam/sso/connections
```

### 2.6 Just-in-Time (JIT) Provisioning

**JIT Provisioning Flow:**

```
1. User initiates SSO login
2. Auth0 authenticates with IdP
3. Auth0 Action checks if user exists in LOS
4. If not exists and auto_provision enabled:
   a. Create user record in LOS
   b. Assign default role
   c. Map IdP groups to roles (if configured)
   d. Log provisioning event
   e. Continue authentication
5. If not exists and auto_provision disabled:
   a. Deny access
   b. Log denied provisioning attempt
6. If exists:
   a. Sync attributes (if configured)
   b. Update group/role mappings
   c. Continue authentication
```

**JIT Configuration:**

```json
{
  "jit_provisioning": {
    "enabled": true,
    "auto_create_users": true,
    "default_role_id": "role-uuid-viewer",
    "sync_attributes": ["first_name", "last_name", "department"],
    "sync_groups": true,
    "require_email_verification": false,
    "notify_admins": true
  }
}
```

---

## 3. Event Publishing (Outbound)

### 3.1 Event Bus Configuration

**Supported Transports:**
- Apache Kafka
- Amazon SNS/SQS
- Azure Event Hub
- Google Pub/Sub
- RabbitMQ
- Webhook (HTTP POST)

**Event Format:**

```json
{
  "id": "evt_01H3XYZ...",
  "type": "user.created",
  "source": "iam-service",
  "specversion": "1.0",
  "time": "2024-01-15T10:30:00Z",
  "datacontenttype": "application/json",
  "subject": "/tenants/tenant-123/users/user-456",
  "data": {
    "tenant_id": "tenant-123",
    "user_id": "user-456",
    "email": "user@example.com",
    "created_by": "admin-789"
  },
  "correlationid": "req-abc-123",
  "metadata": {
    "environment": "production",
    "version": "1.0"
  }
}
```

### 3.2 Published Events

#### User Events

| Event Type | Trigger | Payload |
|------------|---------|---------|
| `user.created` | New user created | `{user_id, email, tenant_id, created_by, roles}` |
| `user.updated` | User details modified | `{user_id, changes, updated_by}` |
| `user.deleted` | User deactivated | `{user_id, deleted_by, reason}` |
| `user.activated` | User account activated | `{user_id, activated_at}` |
| `user.suspended` | User suspended | `{user_id, reason, suspended_by}` |
| `user.locked` | Account locked | `{user_id, reason, locked_until}` |
| `user.unlocked` | Account unlocked | `{user_id, unlocked_by}` |

**Event: user.created**

```json
{
  "type": "user.created",
  "data": {
    "user_id": "550e8400-e29b-41d4-a716-446655440001",
    "tenant_id": "tenant-uuid",
    "email": "newuser@example.com",
    "first_name": "New",
    "last_name": "User",
    "status": "pending_activation",
    "roles": ["loan_officer"],
    "created_by": "admin-uuid",
    "created_at": "2024-01-15T10:30:00Z",
    "invitation_id": "invitation-uuid"
  }
}
```

**Event: user.updated**

```json
{
  "type": "user.updated",
  "data": {
    "user_id": "550e8400-e29b-41d4-a716-446655440001",
    "tenant_id": "tenant-uuid",
    "changes": {
      "job_title": {
        "old": "Loan Officer",
        "new": "Senior Loan Officer"
      },
      "department": {
        "old": "Sales",
        "new": "Originations"
      }
    },
    "updated_by": "admin-uuid",
    "updated_at": "2024-01-15T14:00:00Z"
  }
}
```

#### Authentication Events

| Event Type | Trigger | Payload |
|------------|---------|---------|
| `auth.login.success` | Successful login | `{user_id, session_id, ip, device}` |
| `auth.login.failed` | Failed login attempt | `{email, reason, ip}` |
| `auth.logout` | User logout | `{user_id, session_id}` |
| `auth.mfa.enrolled` | MFA enrolled | `{user_id, method}` |
| `auth.mfa.removed` | MFA removed | `{user_id, method, removed_by}` |
| `auth.password.changed` | Password changed | `{user_id}` |
| `auth.password.reset` | Password reset | `{user_id, reset_by}` |

**Event: auth.login.success**

```json
{
  "type": "auth.login.success",
  "data": {
    "user_id": "user-uuid",
    "tenant_id": "tenant-uuid",
    "session_id": "session-uuid",
    "ip_address": "192.168.1.100",
    "device": {
      "type": "web",
      "browser": "Chrome",
      "os": "Windows"
    },
    "location": {
      "country": "US",
      "region": "NY",
      "city": "New York"
    },
    "mfa_used": true,
    "mfa_method": "totp",
    "logged_in_at": "2024-01-15T10:30:00Z"
  }
}
```

#### Role & Permission Events

| Event Type | Trigger | Payload |
|------------|---------|---------|
| `role.created` | New role created | `{role_id, name, permissions, created_by}` |
| `role.updated` | Role modified | `{role_id, changes, updated_by}` |
| `role.deleted` | Role deleted | `{role_id, deleted_by}` |
| `role.assigned` | Role assigned to user | `{user_id, role_id, assigned_by}` |
| `role.revoked` | Role revoked from user | `{user_id, role_id, revoked_by, reason}` |

**Event: role.assigned**

```json
{
  "type": "role.assigned",
  "data": {
    "user_id": "user-uuid",
    "tenant_id": "tenant-uuid",
    "role_id": "role-uuid",
    "role_name": "Senior Loan Officer",
    "assignment_type": "permanent",
    "effective_from": "2024-01-15T00:00:00Z",
    "effective_until": null,
    "assigned_by": "admin-uuid",
    "assigned_at": "2024-01-15T10:30:00Z"
  }
}
```

#### Session Events

| Event Type | Trigger | Payload |
|------------|---------|---------|
| `session.created` | New session started | `{session_id, user_id, device}` |
| `session.expired` | Session timed out | `{session_id, user_id, reason}` |
| `session.revoked` | Session manually revoked | `{session_id, user_id, revoked_by}` |
| `session.superseded` | Session replaced | `{old_session_id, new_session_id}` |

#### API Key Events

| Event Type | Trigger | Payload |
|------------|---------|---------|
| `apikey.created` | API key created | `{key_id, name, scopes, created_by}` |
| `apikey.revoked` | API key revoked | `{key_id, revoked_by, reason}` |
| `apikey.rotated` | API key rotated | `{key_id, rotated_by}` |
| `apikey.expired` | API key expired | `{key_id}` |

#### Security Events

| Event Type | Trigger | Payload |
|------------|---------|---------|
| `security.suspicious_login` | Suspicious login detected | `{user_id, risk_factors, ip}` |
| `security.brute_force` | Brute force detected | `{email, ip, attempt_count}` |
| `security.impossible_travel` | Impossible travel detected | `{user_id, locations, time_diff}` |
| `security.account_takeover` | Account takeover suspected | `{user_id, indicators}` |

### 3.3 Event Publishing Configuration

**Kafka Configuration:**

```yaml
events:
  publisher:
    type: kafka
    kafka:
      brokers:
        - "kafka-1.los.internal:9092"
        - "kafka-2.los.internal:9092"
        - "kafka-3.los.internal:9092"
      topic: "los.iam.events"
      partition_key: "tenant_id"
      acks: "all"
      retries: 3
      compression: "snappy"
      security_protocol: "SASL_SSL"
      sasl_mechanism: "PLAIN"
```

**Webhook Configuration:**

```yaml
events:
  publisher:
    type: webhook
    webhook:
      url: "https://integrations.customer.com/webhooks/los"
      method: "POST"
      headers:
        Content-Type: "application/json"
      authentication:
        type: "hmac"
        secret_env: "WEBHOOK_SECRET"
      retry:
        max_attempts: 3
        backoff: "exponential"
        initial_delay: "1s"
        max_delay: "30s"
      timeout: "10s"
```

### 3.4 Event Delivery Guarantees

**At-Least-Once Delivery:**
- Events may be delivered more than once
- Consumers must be idempotent
- Event `id` field ensures deduplication

**Ordering Guarantees:**
- Events for same entity (e.g., user) delivered in order
- Kafka: Same partition key = same partition = ordered
- Webhook: Sequential delivery per tenant

**Retry Policy:**

```
Attempt 1: Immediate
Attempt 2: 1 second delay
Attempt 3: 5 seconds delay
Attempt 4: 30 seconds delay
Attempt 5: 2 minutes delay
Dead Letter: After 5 failed attempts
```

---

## 4. Event Consumption (Inbound)

### 4.1 Consumed Events

The IAM module consumes events from other modules and external systems.

#### From Tenant Management Module

| Event Type | Source | Handler | Action |
|------------|--------|---------|--------|
| `tenant.created` | Tenant Service | `handleTenantCreated` | Provision default roles, create admin user |
| `tenant.suspended` | Tenant Service | `handleTenantSuspended` | Suspend all users, revoke sessions |
| `tenant.activated` | Tenant Service | `handleTenantActivated` | Reactivate users |
| `tenant.deleted` | Tenant Service | `handleTenantDeleted` | Archive/delete all IAM data |

**Handler: tenant.created**

```go
func (h *EventHandler) handleTenantCreated(ctx context.Context, event TenantCreatedEvent) error {
    // 1. Create tenant schema
    if err := h.db.CreateSchema(ctx, event.TenantID); err != nil {
        return err
    }

    // 2. Run IAM migrations
    if err := h.migrator.RunMigrations(ctx, event.TenantID, "iam"); err != nil {
        return err
    }

    // 3. Create default roles
    if err := h.roleService.CreateDefaultRoles(ctx, event.TenantID); err != nil {
        return err
    }

    // 4. Create admin user from event data
    adminReq := CreateUserRequest{
        TenantID:  event.TenantID,
        Email:     event.AdminEmail,
        FirstName: event.AdminFirstName,
        LastName:  event.AdminLastName,
        Roles:     []string{"tenant_admin"},
    }

    if _, err := h.userService.CreateUser(ctx, adminReq); err != nil {
        return err
    }

    return nil
}
```

#### From Auth0 (via Webhook/Log Stream)

| Event Type | Auth0 Type | Handler | Action |
|------------|------------|---------|--------|
| `auth0.login_success` | `s` | `handleAuth0Login` | Update last login, create session record |
| `auth0.login_failed` | `f` | `handleAuth0LoginFailed` | Log attempt, check lockout |
| `auth0.password_changed` | `ss` | `handleAuth0PasswordChanged` | Update user record, notify |
| `auth0.mfa_enrolled` | `gd_enrollment_complete` | `handleAuth0MFAEnrolled` | Update MFA status |
| `auth0.user_blocked` | `api_limit` | `handleAuth0UserBlocked` | Sync block status |

#### From HR/Employee Systems

| Event Type | Source | Handler | Action |
|------------|--------|---------|--------|
| `employee.hired` | HR System | `handleEmployeeHired` | Create user invitation |
| `employee.terminated` | HR System | `handleEmployeeTerminated` | Deactivate user |
| `employee.department_changed` | HR System | `handleDepartmentChanged` | Update user department, review roles |
| `employee.manager_changed` | HR System | `handleManagerChanged` | Update reporting structure |

### 4.2 Event Consumer Configuration

**Kafka Consumer:**

```yaml
events:
  consumer:
    type: kafka
    kafka:
      brokers:
        - "kafka-1.los.internal:9092"
      topics:
        - "los.tenant.events"
        - "auth0.events"
        - "hr.employee.events"
      group_id: "iam-service"
      auto_offset_reset: "earliest"
      enable_auto_commit: false
      max_poll_records: 100
```

**Event Handler Registry:**

```go
func (h *EventHandler) RegisterHandlers() {
    h.Register("tenant.created", h.handleTenantCreated)
    h.Register("tenant.suspended", h.handleTenantSuspended)
    h.Register("auth0.login_success", h.handleAuth0Login)
    h.Register("auth0.login_failed", h.handleAuth0LoginFailed)
    h.Register("employee.hired", h.handleEmployeeHired)
    h.Register("employee.terminated", h.handleEmployeeTerminated)
}
```

---

## 5. Webhook Delivery

### 5.1 Outbound Webhook Configuration

Tenants can configure webhooks to receive IAM events.

**Webhook Endpoint Configuration:**

```json
{
  "id": "webhook-uuid-1",
  "tenant_id": "tenant-uuid",
  "name": "HR System Integration",
  "url": "https://hr.customer.com/api/webhooks/los",
  "events": [
    "user.created",
    "user.updated",
    "user.deleted",
    "role.assigned",
    "role.revoked"
  ],
  "secret": "whsec_...",
  "active": true,
  "created_at": "2024-01-15T10:00:00Z"
}
```

### 5.2 Webhook Delivery Format

**Request Headers:**

```
POST /api/webhooks/los HTTP/1.1
Host: hr.customer.com
Content-Type: application/json
X-LOS-Webhook-ID: evt_01H3XYZ...
X-LOS-Webhook-Timestamp: 1705316400
X-LOS-Webhook-Signature: sha256=abc123...
User-Agent: LOS-Webhook/1.0
```

**Signature Generation:**

```go
func GenerateWebhookSignature(secret, timestamp, payload string) string {
    message := fmt.Sprintf("%s.%s", timestamp, payload)
    h := hmac.New(sha256.New, []byte(secret))
    h.Write([]byte(message))
    return fmt.Sprintf("sha256=%s", hex.EncodeToString(h.Sum(nil)))
}
```

**Signature Verification (Customer Side):**

```python
import hmac
import hashlib

def verify_webhook(payload, signature, timestamp, secret):
    message = f"{timestamp}.{payload}"
    expected = "sha256=" + hmac.new(
        secret.encode(),
        message.encode(),
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(signature, expected)
```

### 5.3 Webhook Retry Policy

```
Attempt | Delay      | Total Wait
--------|------------|------------
1       | Immediate  | 0s
2       | 30s        | 30s
3       | 2min       | 2min 30s
4       | 10min      | 12min 30s
5       | 30min      | 42min 30s
6       | 1hr        | 1hr 42min
7       | 2hr        | 3hr 42min
8       | 4hr        | 7hr 42min (Final)
```

**Success Criteria:**
- HTTP 2xx response within 30 seconds
- Response body can include `{"received": true}` (optional)

**Failure Handling:**
- HTTP 4xx (except 429): No retry, log error
- HTTP 429: Respect Retry-After header
- HTTP 5xx: Retry with backoff
- Timeout: Retry with backoff
- Connection error: Retry with backoff

### 5.4 Webhook Management API

**Create Webhook:**

```
POST /iam/webhooks
```

**List Webhooks:**

```
GET /iam/webhooks
```

**Test Webhook:**

```
POST /iam/webhooks/{webhook_id}/test
```

**View Webhook Deliveries:**

```
GET /iam/webhooks/{webhook_id}/deliveries
```

**Retry Delivery:**

```
POST /iam/webhooks/{webhook_id}/deliveries/{delivery_id}/retry
```

---

## 6. External System Connectors

### 6.1 LDAP/Active Directory Sync

**Configuration:**

```yaml
ldap:
  enabled: true
  url: "ldaps://ldap.customer.com:636"
  base_dn: "dc=customer,dc=com"
  bind_dn: "cn=los-service,ou=services,dc=customer,dc=com"
  bind_password_env: "LDAP_BIND_PASSWORD"
  user_filter: "(objectClass=person)"
  user_search_base: "ou=users,dc=customer,dc=com"
  group_filter: "(objectClass=group)"
  group_search_base: "ou=groups,dc=customer,dc=com"
  sync_interval: "1h"
  attribute_mappings:
    email: "mail"
    first_name: "givenName"
    last_name: "sn"
    employee_id: "employeeID"
    department: "department"
    manager: "manager"
```

**Sync Operations:**

| Operation | Trigger | Behavior |
|-----------|---------|----------|
| Full Sync | Scheduled (daily) | Compare all users, update differences |
| Incremental Sync | Scheduled (hourly) | Sync changes since last sync |
| Real-time Sync | LDAP Change Notification | Immediate sync on change |

### 6.2 SCIM 2.0 Provisioning

**SCIM Endpoint:**

```
https://api.los.example.com/scim/v2
```

**Supported Resources:**
- `/Users` - User provisioning
- `/Groups` - Group/role provisioning

**Supported Operations:**

| Operation | Method | Endpoint |
|-----------|--------|----------|
| Create User | POST | `/Users` |
| Get User | GET | `/Users/{id}` |
| Update User | PUT | `/Users/{id}` |
| Patch User | PATCH | `/Users/{id}` |
| Delete User | DELETE | `/Users/{id}` |
| List Users | GET | `/Users` |
| Search Users | GET | `/Users?filter=...` |

**SCIM User Schema:**

```json
{
  "schemas": ["urn:ietf:params:scim:schemas:core:2.0:User"],
  "id": "user-uuid",
  "externalId": "employee-123",
  "userName": "jdoe@example.com",
  "name": {
    "givenName": "John",
    "familyName": "Doe"
  },
  "emails": [
    {
      "value": "jdoe@example.com",
      "primary": true
    }
  ],
  "active": true,
  "groups": [
    {
      "value": "group-uuid",
      "display": "Loan Officers"
    }
  ]
}
```

### 6.3 Audit Log Export (SIEM Integration)

**Supported SIEM Platforms:**
- Splunk
- Elastic Security (ELK)
- Microsoft Sentinel
- Sumo Logic
- Datadog

**Export Formats:**
- JSON Lines (JSONL)
- CEF (Common Event Format)
- Syslog (RFC 5424)

**Splunk HEC Configuration:**

```yaml
siem:
  type: splunk
  splunk:
    hec_url: "https://splunk.customer.com:8088"
    hec_token_env: "SPLUNK_HEC_TOKEN"
    index: "los_iam_audit"
    source: "los:iam"
    sourcetype: "los:iam:audit"
    batch_size: 100
    flush_interval: "5s"
```

**CEF Format Example:**

```
CEF:0|LOS|IAM|1.0|user.login.success|User Login Success|3|src=192.168.1.100 suser=jdoe@example.com duser=jdoe@example.com outcome=success msg=Successful login cs1=tenant-123 cs1Label=TenantID cs2=session-456 cs2Label=SessionID
```

---

## 7. Integration Error Handling

### 7.1 Circuit Breaker Pattern

```go
type CircuitBreaker struct {
    Name            string
    MaxFailures     int           // 5
    ResetTimeout    time.Duration // 30s
    HalfOpenMax     int           // 3
    State           CircuitState
    FailureCount    int
    SuccessCount    int
    LastFailure     time.Time
}

// States: Closed -> Open -> HalfOpen -> Closed
```

**Circuit Breaker Configuration per Integration:**

| Integration | Max Failures | Reset Timeout | Half-Open Max |
|-------------|--------------|---------------|---------------|
| Auth0 Management API | 5 | 30s | 3 |
| SSO Provider | 3 | 60s | 2 |
| Webhook Delivery | 10 | 120s | 5 |
| LDAP Sync | 3 | 300s | 2 |
| SIEM Export | 5 | 60s | 3 |

### 7.2 Fallback Strategies

| Integration | Fallback Strategy |
|-------------|-------------------|
| Auth0 Token Validation | Use cached JWKS, fall back to local key cache |
| Auth0 Management API | Queue operations for retry, use local cache |
| SSO Provider | Display error, allow password fallback (if enabled) |
| Webhook Delivery | Queue to dead letter, alert admin |
| LDAP Sync | Skip sync cycle, alert, retry next cycle |

### 7.3 Health Check Endpoints

**Auth0 Health:**

```
GET /health/auth0
```

```json
{
  "status": "healthy",
  "checks": {
    "oidc_discovery": "ok",
    "jwks_endpoint": "ok",
    "management_api": "ok",
    "token_endpoint": "ok"
  },
  "latency_ms": 45
}
```

**SSO Connections Health:**

```
GET /health/sso
```

```json
{
  "status": "degraded",
  "connections": {
    "Azure-AD-ACME": "healthy",
    "Okta-ACME": "unhealthy"
  },
  "unhealthy_count": 1
}
```

---

## 8. Integration Testing

### 8.1 Test Endpoints

**Auth0 Test Mode:**

```yaml
auth0:
  test_mode: true
  test_users:
    - email: "test@example.com"
      auth0_id: "auth0|test123"
      roles: ["loan_officer"]
```

**Webhook Test Delivery:**

```
POST /iam/webhooks/{id}/test
```

Sends a test event to the configured webhook URL.

### 8.2 Integration Test Scenarios

| Scenario | Test Steps |
|----------|------------|
| Auth0 Login Flow | 1. Initiate login, 2. Complete Auth0 auth, 3. Verify callback, 4. Verify session created |
| SSO Login Flow | 1. Initiate SSO, 2. Redirect to IdP, 3. SAML assertion, 4. Verify user provisioned |
| Webhook Delivery | 1. Trigger event, 2. Verify delivery, 3. Verify signature, 4. Verify retry on failure |
| SCIM Provisioning | 1. Create user via SCIM, 2. Verify user created, 3. Update via SCIM, 4. Verify update |

---

## 9. Integration Monitoring

### 9.1 Metrics

| Metric | Type | Labels |
|--------|------|--------|
| `iam_auth0_requests_total` | Counter | `operation`, `status` |
| `iam_auth0_request_duration_seconds` | Histogram | `operation` |
| `iam_sso_logins_total` | Counter | `provider`, `status` |
| `iam_webhook_deliveries_total` | Counter | `event_type`, `status` |
| `iam_webhook_delivery_duration_seconds` | Histogram | `event_type` |
| `iam_event_publish_total` | Counter | `event_type`, `status` |
| `iam_event_consume_total` | Counter | `event_type`, `status` |

### 9.2 Alerts

| Alert | Condition | Severity |
|-------|-----------|----------|
| Auth0 API Errors | Error rate > 5% for 5min | Warning |
| Auth0 API Down | No successful requests for 2min | Critical |
| SSO Provider Unhealthy | Health check failed 3x | Warning |
| Webhook Delivery Failures | Failure rate > 10% for 10min | Warning |
| Event Publishing Backlog | Queue size > 10000 | Warning |
| Event Consuming Lag | Lag > 5min | Warning |
