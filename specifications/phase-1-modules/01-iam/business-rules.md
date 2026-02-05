# Module 01: Identity & Access Management (IAM) - Business Rules

## Overview

This document defines the business rules, policies, and validation logic for the Identity & Access Management module. These rules govern user authentication, authorization, session management, and security policies within the multi-tenant Loan Origination System.

---

## 1. Role-Based Access Control (RBAC) Model

### 1.1 Permission Model

The system implements a hierarchical RBAC model with the following components:

**Components:**
- **Users**: Individual accounts with credentials
- **Roles**: Named collections of permissions
- **Permissions**: Granular action grants on resources
- **Scopes**: Context limitations on permissions

**Permission Naming Convention:**
```
{resource}:{action}
```

Examples:
- `loans:create` - Create new loan applications
- `users:read` - View user information
- `reports:export` - Export reports

**Permission Scopes:**

| Scope | Description | Example |
|-------|-------------|---------|
| `global` | Applies across all tenants (super admin only) | `tenants:create` |
| `tenant` | Applies to all resources within a tenant | `users:read` |
| `own` | Applies only to user's own resources | `users:update_own` |

### 1.2 Permission Evaluation Rules

**Rule PE-001: Permission Check Order**
```
1. Check if user is super_admin (bypasses all checks)
2. Check if user has explicit permission grant
3. Check if any assigned role has the permission
4. Check if any parent role in hierarchy has the permission
5. Check permission conditions (if any)
6. Check time-based restrictions
7. Check IP-based restrictions
8. Deny by default
```

**Rule PE-002: Permission Inheritance**
- Permissions flow DOWN the role hierarchy
- Child roles inherit all permissions from parent roles
- Child roles may have additional permissions not in parent
- Child roles CANNOT have fewer permissions than parent (unless explicitly denied)

**Rule PE-003: Permission Conditions**
```json
{
  "field_restrictions": ["ssn", "credit_score"],
  "record_filter": {"status": ["active", "pending"]},
  "time_restrictions": {
    "days": [1, 2, 3, 4, 5],
    "hours": {"start": "09:00", "end": "17:00"},
    "timezone": "America/New_York"
  },
  "ip_restrictions": ["10.0.0.0/8", "192.168.0.0/16"]
}
```

**Rule PE-004: Deny Overrides Grant**
- If a permission is explicitly denied at any level, access is denied
- Explicit denials cannot be overridden by grants
- Denials do not inherit (only apply to specific role)

### 1.3 Resource-Level Access Control

**Rule RA-001: Resource Ownership**
- Resources have an `owner_id` field tracking the creating user
- `own` scope permissions only apply to resources where `owner_id` matches current user

**Rule RA-002: Team-Based Access**
- Users can be organized into teams
- Permissions can be scoped to team-owned resources
- Team membership is managed separately from role assignment

**Rule RA-003: Delegation**
- Users can delegate their permissions to other users temporarily
- Delegated permissions expire after specified duration
- Delegated permissions cannot exceed delegator's permissions
- Delegation creates an audit trail
- Maximum delegation chain depth: 1 (no sub-delegation)

---

## 2. Role Hierarchy

### 2.1 System Roles

The following roles are system-defined and cannot be deleted:

```
Level 0: Super Administrator (Global)
    └── Level 1: Tenant Administrator
            └── Level 2: Custom Roles (configurable per tenant)
```

**Role: Super Administrator (super_admin)**
- Hierarchy Level: 0
- Scope: Global (cross-tenant)
- Capabilities:
  - Manage all tenants
  - Access any tenant's data
  - Create/modify system roles
  - Access system configuration
  - Override any permission
- Restrictions:
  - Cannot be assigned via normal UI
  - Requires separate provisioning process
  - Maximum 5 super admins per system
  - Actions require MFA verification

**Role: Tenant Administrator (tenant_admin)**
- Hierarchy Level: 1
- Scope: Tenant
- Capabilities:
  - Full access within their tenant
  - Manage users, roles, permissions
  - Configure tenant settings
  - View all audit logs
  - Manage API keys
- Restrictions:
  - Cannot access other tenants
  - Cannot create super admins
  - Cannot modify system roles
  - Maximum 10 tenant admins per tenant

### 2.2 Role Hierarchy Rules

**Rule RH-001: Role Creation**
- Custom roles must have a parent role
- Custom roles cannot exceed parent's hierarchy level + 1
- Role slug must be unique within tenant
- System roles cannot be created via API

**Rule RH-002: Role Assignment Restrictions**
- Users can only assign roles at their hierarchy level or below
- Users cannot assign roles with more permissions than they have
- Users cannot self-assign roles
- Role assignments require audit justification

**Rule RH-003: Role Modification**
- System roles: Only super admins can modify
- Custom roles: Tenant admins or users with `roles:update` permission
- Modifying a role immediately affects all assigned users
- Version tracking required for all role changes

**Rule RH-004: Role Deletion**
- Cannot delete role with active users assigned
- Must reassign users before deletion or specify reassignment role
- Cannot delete system roles
- Soft delete only (mark as inactive)
- 30-day retention before hard delete

### 2.3 Default Tenant Roles

When a new tenant is provisioned, create these default roles:

| Role Name | Slug | Parent | Level | Description |
|-----------|------|--------|-------|-------------|
| Tenant Administrator | tenant_admin | - | 1 | Full tenant access |
| Manager | manager | tenant_admin | 2 | Team management |
| Senior Loan Officer | senior_loan_officer | manager | 3 | Senior origination staff |
| Loan Officer | loan_officer | senior_loan_officer | 4 | Standard origination staff |
| Loan Processor | loan_processor | manager | 3 | Processing staff |
| Underwriter | underwriter | manager | 3 | Underwriting staff |
| Viewer | viewer | - | 5 | Read-only access |

---

## 3. Password Policies

### 3.1 Password Requirements (Auth0 Enforced)

**Rule PW-001: Password Complexity**
```
Minimum length: 12 characters
Maximum length: 128 characters
Required character types (at least 3 of 4):
  - Uppercase letters (A-Z)
  - Lowercase letters (a-z)
  - Numbers (0-9)
  - Special characters (!@#$%^&*()_+-=[]{}|;:,.<>?)
```

**Rule PW-002: Password History**
- Users cannot reuse last 12 passwords
- Password similarity check: New password cannot be >60% similar to previous
- Common password blocklist enforced

**Rule PW-003: Password Expiration**
- Default expiration: 90 days
- Warning period: 14 days before expiration
- Grace period: 7 days after expiration (limited access)
- Configurable per tenant (minimum 30 days, maximum 365 days)

**Rule PW-004: Password Reset**
- Reset link expiration: 1 hour
- Maximum 5 reset requests per 24 hours per email
- Reset invalidates all active sessions
- Must verify email ownership before reset
- Notify user of reset via secondary channel if available

### 3.2 Password Reset Flow

```
1. User requests password reset
2. System validates email exists
3. System checks rate limits (5/24hr)
4. System generates secure token
5. System sends reset email via Auth0
6. System logs reset attempt
7. User clicks reset link
8. System validates token (not expired, not used)
9. User enters new password
10. System validates password complexity
11. System updates password in Auth0
12. System revokes all active sessions
13. System logs successful reset
14. System sends confirmation email
15. User redirected to login
```

### 3.3 Compromised Password Detection

**Rule PW-005: Breach Detection**
- Passwords checked against known breach databases (via Auth0)
- If compromised password detected:
  1. Block login immediately
  2. Send notification to user
  3. Require password reset
  4. Log security event
  5. Alert tenant admin

---

## 4. Session Management Rules

### 4.1 Session Configuration

| Setting | Default | Minimum | Maximum | Configurable |
|---------|---------|---------|---------|--------------|
| Idle timeout | 30 min | 5 min | 120 min | Yes |
| Absolute timeout | 24 hours | 1 hour | 72 hours | Yes |
| Remember me duration | 30 days | 7 days | 90 days | Yes |
| Max concurrent sessions | 3 | 1 | 10 | Yes |
| Session extension enabled | true | - | - | Yes |

### 4.2 Session Rules

**Rule SE-001: Session Creation**
- New session created on successful authentication
- Session ID is cryptographically random (256 bits)
- Session token hashed before storage (SHA-256)
- Session metadata captured:
  - IP address
  - User agent
  - Device fingerprint
  - Geolocation (if available)

**Rule SE-002: Session Validation**
```
On each request:
1. Extract session token from Authorization header
2. Hash token and lookup in sessions table
3. Verify session status = 'active'
4. Verify session not expired (both idle and absolute)
5. Verify session user is active
6. Verify session tenant matches request tenant
7. Update last_activity_at timestamp
8. Evaluate risk score based on context
```

**Rule SE-003: Idle Timeout**
- Session becomes inactive after idle_timeout_minutes of no activity
- Activity = any authenticated API request
- Inactive sessions can be reactivated within grace period (5 min)
- After grace period, session is expired and requires re-authentication

**Rule SE-004: Absolute Timeout**
- Session expires absolutely after absolute_timeout_hours
- Cannot be extended beyond absolute timeout
- Requires full re-authentication (including MFA if enabled)

**Rule SE-005: Concurrent Session Handling**
```
When new session would exceed concurrent_session_limit:
1. Identify oldest session by last_activity_at
2. Mark oldest session as 'superseded'
3. Notify user of session termination (if push enabled)
4. Create new session
5. Log security event
```

**Rule SE-006: Session Termination**
- User logout: Mark session as 'revoked'
- Admin revocation: Mark session as 'revoked'
- Timeout: Mark session as 'expired'
- Superseded: Mark session as 'superseded'
- Security event: Immediate revocation of all user sessions

**Rule SE-007: Session Risk Scoring**
```
Risk factors and weights:
  - new_device: +0.20
  - new_location: +0.30
  - new_country: +0.40
  - unusual_time: +0.10
  - rapid_location_change: +0.50 (impossible travel)
  - failed_mfa_attempt: +0.25
  - concurrent_sessions: +0.05 per session

Risk thresholds:
  - 0.00 - 0.29: Low risk (no action)
  - 0.30 - 0.59: Medium risk (log, optional notification)
  - 0.60 - 0.79: High risk (require MFA step-up)
  - 0.80 - 1.00: Critical risk (terminate session, require re-auth)
```

### 4.3 Remember Me Functionality

**Rule SE-008: Remember Me**
- Creates persistent refresh token
- Stored with device fingerprint
- Allows session recreation without full auth
- Still requires MFA on sensitive operations
- Can be revoked individually or en masse

---

## 5. API Key Rules

### 5.1 API Key Types

| Type | Use Case | Default Rate Limit | Max Expiry |
|------|----------|-------------------|------------|
| `integration` | Third-party integrations | 60/min | 1 year |
| `service` | Service-to-service | 300/min | 90 days |
| `webhook` | Webhook delivery | 10/min | 1 year |
| `readonly` | Read-only access | 100/min | 1 year |

### 5.2 API Key Generation Rules

**Rule AK-001: Key Format**
```
Format: los_{type}_{random}
  - Prefix: los_ (4 chars)
  - Type: 4 character type identifier (e.g., intg, svc_, whbk, rdol)
  - Random: 32 character cryptographically secure random string

Example: los_intg_a3b8c9d0e1f2g3h4i5j6k7l8m9n0o1p2
```

**Rule AK-002: Key Storage**
- Full key shown only once at creation
- Only key_prefix stored for identification
- Key hash (SHA-256) stored for validation
- Key cannot be recovered if lost (must regenerate)

### 5.3 API Key Scoping Rules

**Rule AK-003: Scope Restrictions**
- API keys can only be granted permissions that the creator has
- Scopes must be explicitly listed (no wildcard grants)
- Readonly keys cannot have write scopes
- Service keys require explicit resource restrictions

**Rule AK-004: IP Restrictions**
- Optional CIDR-based IP allowlist
- If IP restrictions set, requests from non-allowed IPs rejected
- IPv4 and IPv6 supported
- Empty allowlist = all IPs allowed

**Rule AK-005: Origin Restrictions**
- Optional origin/referrer allowlist
- For browser-based integrations
- CORS validation applied

### 5.4 API Key Lifecycle Rules

**Rule AK-006: Key Rotation**
- Grace period during rotation (old key remains valid)
- Default grace period: 24 hours
- Maximum grace period: 168 hours (7 days)
- Old key automatically revoked after grace period

**Rule AK-007: Key Expiration**
- Keys must have expiration date
- Maximum expiration: 1 year from creation
- Warning emails sent at: 30 days, 7 days, 1 day before expiry
- Expired keys cannot be renewed (must create new)

**Rule AK-008: Key Revocation**
- Revocation is immediate and permanent
- Revoked keys cannot be reinstated
- All active requests using revoked key fail immediately
- Revocation triggers audit log entry

### 5.5 API Key Rate Limiting

**Rule AK-009: Rate Limit Enforcement**
```
Rate limiting applied per:
  - Per minute (sliding window)
  - Per day (rolling 24 hours)

When limit exceeded:
  1. Return 429 Too Many Requests
  2. Include Retry-After header
  3. Log rate limit event
  4. If repeated (>10x in hour), alert tenant admin
```

---

## 6. User Invitation Flow

### 6.1 Invitation Process

**Rule UI-001: Invitation Initiation**
```
Prerequisites:
  - Inviter has users:invite permission
  - Invitee email not already registered in tenant
  - Invitee email domain not blocklisted
  - Tenant has not exceeded user limit

Process:
1. Validate invitee email format
2. Validate invitee not already in system
3. Generate secure invitation token (64 bytes, base64)
4. Store invitation record with expiration
5. Send invitation email via Auth0 or internal SMTP
6. Log invitation event
```

**Rule UI-002: Invitation Content**
- Personalized welcome message (optional)
- Clear call-to-action button
- Invitation expiration date
- Inviter name and organization
- Link to privacy policy and terms

### 6.2 Invitation Constraints

| Constraint | Default | Configurable |
|------------|---------|--------------|
| Expiration period | 7 days | Yes (1-30 days) |
| Maximum resends | 3 | Yes (1-10) |
| Resend cooldown | 24 hours | Yes (1-72 hours) |
| Pending invitations per tenant | 100 | Yes |

### 6.3 Invitation Acceptance Rules

**Rule UI-003: Acceptance Flow**
```
1. User clicks invitation link
2. System validates token:
   - Token exists
   - Token not expired
   - Token not already used
   - Token not revoked
3. User redirected to Auth0 for account creation
4. Auth0 handles:
   - Email verification (pre-verified via invitation)
   - Password setup
   - MFA enrollment (if required)
5. On Auth0 callback:
   - Create user record
   - Assign roles from invitation
   - Mark invitation as accepted
   - Create initial session
   - Log user creation event
6. Redirect to application
```

**Rule UI-004: Invitation Revocation**
- Inviters can revoke pending invitations
- Tenant admins can revoke any invitation
- Revoked invitations cannot be reinstated
- Revocation requires reason

### 6.4 Domain-Based Auto-Provisioning

**Rule UI-005: Domain Verification**
- Tenants can verify ownership of email domains
- Verified domains enable auto-provisioning
- Auto-provisioned users get default role

**Rule UI-006: Auto-Provisioning Rules**
```
If user's email domain matches verified tenant domain:
1. On first login, auto-create user account
2. Assign default role for domain
3. Notify tenant admin of new user
4. User can immediately access system

Restrictions:
  - Only for verified domains
  - Only for SSO logins (not password-based)
  - Tenant can disable auto-provisioning
  - User limits still apply
```

---

## 7. MFA Enforcement Rules

### 7.1 MFA Methods

| Method | Priority | Availability |
|--------|----------|--------------|
| Hardware key (FIDO2/WebAuthn) | 1 | Enterprise only |
| Authenticator app (TOTP) | 2 | All users |
| SMS OTP | 3 | Optional (less secure) |
| Email OTP | 4 | Backup only |
| Recovery codes | 5 | Backup only |

### 7.2 MFA Enrollment Rules

**Rule MF-001: Mandatory Enrollment**
```
MFA required for:
  - All tenant administrators
  - Users with sensitive permissions (configurable)
  - Users accessing from new devices
  - Users with elevated risk scores
  - All users (if tenant setting enabled)
```

**Rule MF-002: Enrollment Grace Period**
- New users: 7 days to enroll MFA
- During grace period: Access limited to profile and MFA setup
- After grace period: Account locked until MFA enrolled
- Grace period not applicable if MFA mandatory at creation

**Rule MF-003: Recovery Codes**
- 10 single-use recovery codes generated at enrollment
- Codes are 8 alphanumeric characters
- User must acknowledge viewing codes
- Codes can be regenerated (invalidates old codes)
- Using last recovery code triggers MFA re-enrollment

### 7.3 MFA Verification Rules

**Rule MF-004: TOTP Verification**
- 6-digit code
- 30-second validity window
- Tolerance: +-1 window (90 seconds total)
- Maximum 5 failed attempts before lockout
- Lockout duration: 5 minutes

**Rule MF-005: SMS OTP Verification**
- 6-digit code
- 5-minute validity
- Maximum 3 SMS sends per hour
- Maximum 3 failed attempts before lockout
- Lockout duration: 15 minutes

**Rule MF-006: WebAuthn Verification**
- Challenge expires in 120 seconds
- User verification required (biometric/PIN)
- Attestation validated against trusted roots
- Maximum 3 registered security keys

### 7.4 Step-Up Authentication

**Rule MF-007: Step-Up Triggers**
```
Require MFA step-up for:
  - Accessing PII data
  - Financial transactions
  - Changing security settings
  - Viewing audit logs
  - Impersonating users
  - Exporting sensitive data
  - Deleting resources
  - Modifying permissions
```

**Rule MF-008: Step-Up Duration**
- MFA verification valid for 15 minutes (default)
- Configurable per permission (5-60 minutes)
- Invalidated on session change
- Invalidated on risk score increase

---

## 8. Account Security Rules

### 8.1 Account Lockout

**Rule AS-001: Login Failure Lockout**
```
Thresholds:
  - 5 failed attempts: 5-minute lockout
  - 10 failed attempts: 15-minute lockout
  - 15 failed attempts: 60-minute lockout
  - 20 failed attempts: Account suspended (admin unlock required)

Lockout counter:
  - Resets after successful login
  - Resets after lockout period expires
  - Does NOT reset on password reset
```

**Rule AS-002: Lockout Scope**
- Lockout applies to specific user, not IP
- IP-based rate limiting applied separately
- Lockout notification sent to user email
- Admin notification at 15+ failed attempts

### 8.2 Suspicious Activity Detection

**Rule AS-003: Suspicious Activity Triggers**
```
Automatic detection:
  - Login from new country
  - Multiple failed MFA attempts
  - Impossible travel (logins from distant locations in short time)
  - Login at unusual hours
  - Multiple password reset requests
  - Concurrent logins from different locations
  - Rapid permission changes
```

**Rule AS-004: Suspicious Activity Response**
```
Low severity:
  - Log event
  - Increase risk score

Medium severity:
  - Log event
  - Require MFA step-up
  - Send user notification

High severity:
  - Terminate all sessions
  - Lock account
  - Notify user and admin
  - Require admin intervention to unlock
```

### 8.3 Device Trust

**Rule AS-005: Device Fingerprinting**
```
Device fingerprint components:
  - Browser type and version
  - Operating system
  - Screen resolution
  - Timezone
  - Language settings
  - Installed fonts
  - Canvas fingerprint

Device trust levels:
  - Trusted: Previously used device with MFA verification
  - Known: Previously used device
  - Unknown: New device
```

**Rule AS-006: Device Management**
- Users can view their trusted devices
- Users can revoke device trust
- Admins can revoke all user devices
- Device trust expires after 90 days of inactivity

---

## 9. Tenant Isolation Rules

### 9.1 Data Isolation

**Rule TI-001: Schema Isolation**
- Each tenant has dedicated PostgreSQL schema
- Cross-schema queries prohibited at application level
- Database roles enforce schema boundaries
- Connection string includes schema search path

**Rule TI-002: Request Tenant Context**
```
Every request must:
1. Include X-Tenant-ID header
2. Validate tenant exists and is active
3. Validate user belongs to tenant
4. Set session tenant context
5. Apply RLS policies based on tenant
```

**Rule TI-003: Cross-Tenant Access**
- Only super_admin can access multiple tenants
- Cross-tenant operations require explicit audit justification
- Cross-tenant data copy/move prohibited
- Shared resources (permissions) are read-only to tenants

### 9.2 Tenant Configuration

**Rule TI-004: Tenant Settings Override**
```
Configurable per tenant:
  - Password policy (within global minimums)
  - Session timeouts
  - MFA requirements
  - API key limits
  - Rate limits
  - Allowed SSO providers
  - IP whitelists/blocklists
```

---

## 10. Audit Requirements

### 10.1 Auditable Events

**All IAM operations must be logged:**

| Event Category | Events |
|----------------|--------|
| Authentication | login_success, login_failure, logout, mfa_challenge, mfa_success, mfa_failure |
| User Management | user_created, user_updated, user_deleted, user_suspended, user_activated |
| Role Management | role_created, role_updated, role_deleted, role_assigned, role_revoked |
| Permission Management | permission_assigned, permission_revoked |
| Session Management | session_created, session_terminated, session_extended |
| API Key Management | apikey_created, apikey_updated, apikey_revoked, apikey_rotated |
| Security | password_changed, password_reset, mfa_enrolled, mfa_removed, account_locked |

### 10.2 Audit Log Content

**Rule AU-001: Minimum Audit Fields**
```
Required for all events:
  - event_id (unique identifier)
  - event_type
  - occurred_at (timestamp with timezone)
  - actor_id (who performed action)
  - actor_type (user, system, api_key)
  - actor_ip
  - result (success, failure, partial)
  - tenant_id (if applicable)
  - request_id (for correlation)
```

**Rule AU-002: Change Tracking**
```
For modification events:
  - target_type
  - target_id
  - previous_state (relevant fields)
  - new_state (relevant fields)
  - changes (diff of modified fields)
```

### 10.3 Audit Log Integrity

**Rule AU-003: Immutability**
- Audit logs are append-only
- No update or delete operations allowed
- Database-level protection via rules/triggers
- Hash chain for tamper detection (optional, enterprise)

**Rule AU-004: Retention**
- Minimum retention: 7 years (SOC 2 compliance)
- Configurable per tenant (7-10 years)
- Archived to cold storage after 1 year
- Deletion requires compliance officer approval

---

## 11. Validation Rules

### 11.1 Email Validation

**Rule VL-001: Email Format**
```
Valid email patterns:
  - Standard format: user@domain.tld
  - Plus addressing: user+tag@domain.tld
  - Subdomain: user@sub.domain.tld

Invalid:
  - Missing @ symbol
  - Missing domain
  - Invalid TLD
  - Consecutive dots
  - Leading/trailing dots
  - Spaces in address
```

**Rule VL-002: Email Normalization**
- Convert to lowercase
- Trim whitespace
- Validate domain has MX record (optional)
- Check against disposable email blocklist (optional)

### 11.2 Phone Validation

**Rule VL-003: Phone Format**
```
Required format: E.164
  - Starts with +
  - Country code (1-3 digits)
  - National number (remaining digits)
  - Total length: 8-15 digits

Examples:
  - +1-555-123-4567 -> +15551234567
  - +44 20 7946 0958 -> +442079460958
```

### 11.3 Name Validation

**Rule VL-004: Name Constraints**
```
First name / Last name:
  - Required
  - 1-100 characters
  - Allowed: Letters (Unicode), spaces, hyphens, apostrophes
  - Not allowed: Numbers, special characters, emojis

Display name:
  - Auto-generated: first_name + ' ' + last_name
  - Or custom (if allowed by tenant)
  - Maximum 255 characters
```

---

## 12. Error Handling Rules

### 12.1 Authentication Errors

**Rule ER-001: Error Messages**
```
Security principle: Never reveal whether username exists

Invalid login:
  - Message: "Invalid email or password"
  - Never: "User not found" or "Incorrect password"

Account locked:
  - Message: "Account temporarily locked. Please try again later."
  - Never: Reveal lockout duration

MFA required:
  - Message: "Additional verification required"
  - Return mfa_token for second step
```

### 12.2 Authorization Errors

**Rule ER-002: Permission Denied**
```
Standard response:
  - HTTP 403 Forbidden
  - Message: "You do not have permission to perform this action"
  - Include: Required permission (optional, configurable)
  - Never: List what permissions user has
```

### 12.3 Rate Limit Errors

**Rule ER-003: Rate Limit Response**
```
Response:
  - HTTP 429 Too Many Requests
  - Retry-After header (seconds)
  - X-RateLimit-* headers
  - Message: "Rate limit exceeded. Please retry after {n} seconds."
```

---

## 13. Business Rule Exceptions

### 13.1 Emergency Access

**Rule EX-001: Break Glass Procedure**
```
For emergency access when normal authentication unavailable:
1. Requires two tenant admins approval
2. Creates temporary bypass credential
3. All actions logged with emergency flag
4. Session expires in 4 hours maximum
5. Mandatory incident report required
6. Notifies all tenant admins
```

### 13.2 Service Account Rules

**Rule EX-002: Service Accounts**
```
Service accounts:
  - Do not use password authentication
  - Authenticate via API keys only
  - Cannot login via UI
  - Cannot be impersonated
  - Have explicit rate limits
  - Require annual review
```

---

## 14. Rule Priority

When rules conflict, apply in this order:

1. Security rules (always highest priority)
2. Compliance rules (SOC 2, regulatory)
3. Tenant configuration rules
4. System default rules
5. User preference rules

---

## Appendix A: Permission Matrix

See `security.md` for the complete permission access control matrix.

## Appendix B: State Diagrams

### User Status State Machine

```
                    ┌────────────────────────────────────┐
                    │                                    │
                    ▼                                    │
┌─────────────────────────┐                             │
│   pending_activation    │                             │
└───────────┬─────────────┘                             │
            │ accept_invitation                         │
            ▼                                           │
┌─────────────────────────┐    suspend     ┌──────────────────┐
│        active           │───────────────►│    suspended     │
└───────────┬─────────────┘                └────────┬─────────┘
            │                                       │
            │ lock                                  │ reactivate
            ▼                                       │
┌─────────────────────────┐                         │
│        locked           │◄────────────────────────┘
└───────────┬─────────────┘
            │ unlock
            ▼
┌─────────────────────────┐
│        active           │
└───────────┬─────────────┘
            │ deactivate
            ▼
┌─────────────────────────┐
│      deactivated        │ (terminal state)
└─────────────────────────┘
```

### Session Status State Machine

```
┌─────────────────────────┐
│        active           │
└───────────┬─────────────┘
            │
    ┌───────┼───────┬───────────────┐
    │       │       │               │
    ▼       ▼       ▼               ▼
┌───────┐ ┌───────┐ ┌──────────┐ ┌───────┐
│expired│ │revoked│ │superseded│ │active │
└───────┘ └───────┘ └──────────┘ └───────┘
(timeout) (logout/  (new session)
          admin)
```
