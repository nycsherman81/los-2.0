# Module 12: Integration Framework - Business Rules Specification

## Overview

This document defines the comprehensive business rules governing the Integration Framework module, including API rate limiting, scope management, webhook policies, connector certification, AI connector generation workflows, field mapping validation, sandbox data management, and API versioning.

---

## 1. API Rate Limiting Rules

### 1.1 Rate Limit Tiers

| Tier | Requests/Second | Requests/Minute | Requests/Hour | Requests/Day | Monthly Limit |
|------|-----------------|-----------------|---------------|--------------|---------------|
| Free | 1 | 30 | 500 | 5,000 | 100,000 |
| Standard | 5 | 100 | 2,000 | 25,000 | 500,000 |
| Professional | 20 | 500 | 10,000 | 100,000 | 2,000,000 |
| Enterprise | 100 | 2,000 | 50,000 | 500,000 | Unlimited |
| Custom | Configurable | Configurable | Configurable | Configurable | Configurable |

### 1.2 Rate Limit Calculation Rules

**RULE RL-001: Sliding Window Algorithm**
```
Rate limits use a sliding window algorithm with 1-second granularity.
- Window slides continuously based on request timestamps
- Provides smoother traffic distribution than fixed windows
- Prevents burst abuse at window boundaries
```

**RULE RL-002: Burst Allowance**
```
Each tier receives a burst allowance for handling traffic spikes:
- Free: 10% burst above limit (max 3 requests/second burst)
- Standard: 15% burst (max 1 request/second burst)
- Professional: 20% burst (max 4 requests/second burst)
- Enterprise: 25% burst (max 25 requests/second burst)
- Burst tokens regenerate at 50% of base rate
```

**RULE RL-003: Rate Limit Scope**
```
Rate limits apply at multiple levels (most restrictive applies):
1. Global tenant limit
2. API client limit
3. API key limit
4. IP address limit (for abuse prevention)
5. Endpoint-specific limits
```

**RULE RL-004: Endpoint-Specific Limits**
```
Certain endpoints have specific rate limits regardless of tier:
- Authentication endpoints: 10 requests/minute per IP
- Bulk operations: 10 requests/minute
- File uploads: 30 requests/minute
- Report generation: 5 requests/minute
- AI generation: 3 requests/minute
```

### 1.3 Rate Limit Enforcement Rules

**RULE RL-005: Response Headers**
```
All API responses MUST include rate limit headers:
- X-RateLimit-Limit: Maximum requests allowed
- X-RateLimit-Remaining: Remaining requests in window
- X-RateLimit-Reset: Unix timestamp when limit resets
- X-RateLimit-Retry-After: Seconds until retry (when limited)
```

**RULE RL-006: Rate Limit Response**
```
When rate limit is exceeded:
- Return HTTP 429 Too Many Requests
- Include Retry-After header
- Log rate limit event for analytics
- Increment rate limit counter for client
- Check for abuse patterns
```

**RULE RL-007: Adaptive Rate Limiting**
```
System MAY dynamically adjust rate limits based on:
- System load (reduce limits during high load)
- Client behavior (reduce for suspicious patterns)
- Error rates (reduce for high error rates)
- Time of day (increase during off-peak)
```

### 1.4 Rate Limit Exemptions

**RULE RL-008: Exemption Criteria**
```
Rate limits MAY be exempted for:
- Health check endpoints (always allowed)
- Internal service-to-service calls (with proper authentication)
- Webhook delivery callbacks (inbound)
- Administrative operations with super-admin scope
```

**RULE RL-009: Fair Use Policy**
```
Clients repeatedly hitting rate limits will receive:
1. First offense: Warning via webhook/email
2. Second offense (within 24h): Temporary 50% rate reduction
3. Third offense (within 7d): Temporary suspension (1 hour)
4. Fourth offense (within 30d): Manual review required
```

---

## 2. Scope Hierarchy and Permissions

### 2.1 Scope Naming Convention

**RULE SC-001: Scope Format**
```
Scope names follow the pattern: {module}:{resource}.{action}

Examples:
- loans:applications.read
- loans:applications.write
- loans:applications.delete
- borrowers:profiles.read
- documents:files.upload
- admin:tenants.manage
```

### 2.2 Scope Hierarchy

**RULE SC-002: Hierarchical Scopes**
```
Scopes follow a hierarchy where parent scopes grant child permissions:

admin (Level 0)
├── admin:tenants.manage (Level 1)
├── admin:users.manage (Level 1)
└── admin:settings.manage (Level 1)

loans (Level 0)
├── loans:applications (Level 1)
│   ├── loans:applications.read (Level 2)
│   ├── loans:applications.write (Level 2)
│   └── loans:applications.delete (Level 2)
├── loans:documents (Level 1)
│   ├── loans:documents.read (Level 2)
│   └── loans:documents.upload (Level 2)
```

**RULE SC-003: Wildcard Scopes**
```
Wildcard scopes grant broad access:
- `loans:*` grants all loan-related scopes
- `*.read` grants read access to all resources
- `*:*` grants full access (admin only)
```

### 2.3 Scope Assignment Rules

**RULE SC-004: Minimum Tier Requirements**
```
Certain scopes require minimum access tiers:
- Standard tier: Basic read/write scopes
- Professional tier: Bulk operations, exports
- Enterprise tier: Admin scopes, PII access
- Custom tier: Unrestricted scope access
```

**RULE SC-005: Scope Approval Requirements**
```
Sensitive scopes require explicit approval:
- PII access scopes: Requires compliance approval
- Financial data scopes: Requires security review
- Admin scopes: Requires tenant admin approval
- Delete scopes: Requires elevated approval
```

**RULE SC-006: Scope Combination Rules**
```
Certain scope combinations have restrictions:
- Write scopes require corresponding read scope
- Delete scopes require corresponding write scope
- Admin scopes cannot be combined with limited scopes
- PII scopes require audit logging enabled
```

### 2.4 Scope Validation

**RULE SC-007: Runtime Validation**
```
Each API request validates:
1. Token contains required scopes
2. Scopes are valid for resource type
3. Scopes are valid for action performed
4. Scope conditions are met (if any)
5. Client tier supports requested scopes
```

**RULE SC-008: Conditional Scopes**
```
Scopes may have conditions:
- Time restrictions: {"hours": {"start": "09:00", "end": "17:00"}}
- IP restrictions: {"allowed_ips": ["10.0.0.0/8"]}
- Field restrictions: {"allowed_fields": ["status", "amount"]}
- Resource filters: {"loan_types": ["conventional"]}
```

---

## 3. Webhook Retry Policies

### 3.1 Retry Strategy

**RULE WH-001: Exponential Backoff**
```
Default retry strategy: Exponential backoff with jitter

Attempt 1: Immediate
Attempt 2: 30 seconds + jitter (0-10s)
Attempt 3: 1 minute + jitter (0-20s)
Attempt 4: 5 minutes + jitter (0-60s)
Attempt 5: 15 minutes + jitter (0-120s)
Attempt 6: 1 hour + jitter (0-300s)
Attempt 7: 4 hours + jitter (0-600s)
Attempt 8 (final): 12 hours + jitter (0-600s)
```

**RULE WH-002: Retry on Status Codes**
```
Retryable HTTP status codes:
- 408: Request Timeout
- 429: Too Many Requests (with Retry-After)
- 500: Internal Server Error
- 502: Bad Gateway
- 503: Service Unavailable
- 504: Gateway Timeout

Non-retryable (fail immediately):
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 422: Unprocessable Entity
```

**RULE WH-003: Timeout Configuration**
```
Webhook delivery timeouts:
- Connection timeout: 10 seconds
- Read timeout: 30 seconds
- Total request timeout: 45 seconds
- Response size limit: 1 MB
```

### 3.2 Circuit Breaker

**RULE WH-004: Circuit Breaker States**
```
Circuit breaker state machine:
- CLOSED: Normal operation, all requests pass through
- OPEN: Requests fail immediately, no delivery attempted
- HALF_OPEN: Limited requests to test recovery

Transition rules:
- CLOSED -> OPEN: 10 consecutive failures OR >50% failure rate in 5 minutes
- OPEN -> HALF_OPEN: After 5 minutes timeout
- HALF_OPEN -> CLOSED: 3 consecutive successes
- HALF_OPEN -> OPEN: 1 failure
```

**RULE WH-005: Circuit Breaker Actions**
```
When circuit opens:
1. Queue events instead of discarding (max 1000 events)
2. Notify subscription owner via email
3. Log circuit breaker event
4. Continue monitoring endpoint health
5. Auto-close after success recovery
```

### 3.3 Dead Letter Queue

**RULE WH-006: Dead Letter Handling**
```
Events enter dead letter queue when:
- Maximum retries exhausted
- Event expired (default: 72 hours)
- Subscription deleted during delivery
- Payload too large for endpoint

Dead letter retention: 30 days
```

**RULE WH-007: Dead Letter Recovery**
```
Dead letter events can be:
1. Manually replayed (with admin permission)
2. Exported for external processing
3. Archived for audit
4. Auto-deleted after retention period
```

### 3.4 Webhook Health Monitoring

**RULE WH-008: Health Status Calculation**
```
Webhook health status determination:

HEALTHY:
- Success rate >= 95% in last 24 hours
- No circuit breaker open in last hour
- Average response time < 10 seconds

DEGRADED:
- Success rate 80-95% in last 24 hours
- OR average response time 10-30 seconds
- OR > 5 retries in last hour

UNHEALTHY:
- Success rate < 80% in last 24 hours
- OR circuit breaker open
- OR average response time > 30 seconds
- OR consecutive failures >= 5
```

---

## 4. Connector Certification Process

### 4.1 Certification Levels

**RULE CN-001: Certification Tiers**
```
Certification Level | Requirements | Badge
--------------------|--------------|-------
Basic               | Passes automated tests | Bronze
Standard            | Basic + security review | Silver
Advanced            | Standard + load testing | Gold
Enterprise          | Advanced + compliance audit | Platinum
```

### 4.2 Certification Requirements

**RULE CN-002: Basic Certification**
```
Basic certification requires:
1. All automated API tests pass (100%)
2. Authentication flow works correctly
3. Error handling covers all documented error codes
4. Response schemas match documentation
5. Rate limiting respects documented limits
6. No security vulnerabilities detected
```

**RULE CN-003: Standard Certification**
```
Standard certification (includes Basic) requires:
1. Security review completed
2. No sensitive data in URLs
3. Proper credential handling
4. TLS 1.2+ enforced
5. No hardcoded credentials
6. Proper error message handling (no sensitive data leakage)
7. Input validation on all parameters
```

**RULE CN-004: Advanced Certification**
```
Advanced certification (includes Standard) requires:
1. Load testing completed (handles 10x expected load)
2. Performance benchmarks met (p99 < 5s)
3. Graceful degradation under load
4. Proper connection pooling
5. Retry logic with circuit breaker
6. Comprehensive logging
7. Monitoring integration
```

**RULE CN-005: Enterprise Certification**
```
Enterprise certification (includes Advanced) requires:
1. Compliance audit completed (SOC2, PCI-DSS as applicable)
2. Data handling review
3. Privacy impact assessment
4. Disaster recovery plan
5. SLA commitment (99.9% uptime)
6. 24/7 support availability
7. Security incident response plan
```

### 4.3 Certification Process

**RULE CN-006: Certification Workflow**
```
1. SUBMISSION
   - Connector submitted for review
   - Automated tests triggered
   - Results logged

2. AUTOMATED REVIEW
   - Schema validation
   - Security scanning
   - Performance baseline

3. MANUAL REVIEW (if required)
   - Code review (for custom connectors)
   - Security assessment
   - Documentation review

4. TESTING
   - Functional testing
   - Integration testing
   - Load testing (if applicable)

5. APPROVAL
   - Certification granted
   - Badge assigned
   - Published to marketplace

6. MONITORING
   - Ongoing health monitoring
   - Periodic re-certification (annual)
```

**RULE CN-007: Certification Expiration**
```
Certifications expire:
- Basic: Never (but can be revoked)
- Standard: 12 months
- Advanced: 12 months
- Enterprise: 12 months

Re-certification required if:
- Major version change
- Security incident reported
- Compliance standards updated
```

### 4.4 Certification Revocation

**RULE CN-008: Revocation Criteria**
```
Certification revoked for:
1. Security vulnerability discovered
2. SLA breach (for Enterprise)
3. Provider non-responsive to incidents
4. Significant API changes without update
5. Compliance violation
6. Customer complaints threshold exceeded
```

---

## 5. AI Connector Generation Workflow

### 5.1 Generation Pipeline

**RULE AI-001: Input Validation**
```
Before generation, validate inputs:
1. API documentation URL accessible (if provided)
2. OpenAPI spec valid (if provided)
3. At least one valid source provided
4. Source content not empty
5. Source content size < 5MB
6. No malicious content detected
```

**RULE AI-002: Generation Stages**
```
Stage 1: SOURCE_ANALYSIS (15%)
- Parse API documentation
- Extract endpoints
- Identify authentication
- Detect resources

Stage 2: SCHEMA_GENERATION (30%)
- Generate request schemas
- Generate response schemas
- Generate error schemas

Stage 3: ENDPOINT_MAPPING (20%)
- Map to LOS operations
- Generate field mappings
- Identify transformations

Stage 4: AUTH_CONFIGURATION (10%)
- Configure authentication
- Generate OAuth flows
- Setup credential schema

Stage 5: VALIDATION (15%)
- Validate generated config
- Test schemas
- Verify mappings

Stage 6: DOCUMENTATION (10%)
- Generate connector docs
- Create setup guide
- Document limitations
```

### 5.2 Confidence Scoring

**RULE AI-003: Confidence Calculation**
```
Overall confidence = weighted average of:
- Endpoint detection confidence (30%)
- Schema accuracy confidence (25%)
- Mapping accuracy confidence (25%)
- Auth configuration confidence (20%)

Confidence thresholds:
- >= 0.90: High confidence, auto-approve eligible
- 0.70-0.89: Medium confidence, review recommended
- < 0.70: Low confidence, manual review required
```

**RULE AI-004: Confidence Factors**
```
Factors increasing confidence:
- OpenAPI spec provided (+20%)
- Postman collection provided (+15%)
- Sample requests/responses provided (+10%)
- Well-documented API (+10%)
- Standard authentication (+5%)

Factors decreasing confidence:
- Inconsistent documentation (-15%)
- Custom authentication (-10%)
- Complex nested objects (-5%)
- Non-standard error formats (-5%)
```

### 5.3 Human Review Requirements

**RULE AI-005: Mandatory Review**
```
Human review REQUIRED when:
1. Overall confidence < 0.70
2. Authentication type not recognized
3. PII handling detected
4. Financial data endpoints detected
5. More than 20 endpoints generated
6. Complex transformations required
```

**RULE AI-006: Review Workflow**
```
1. Generation completes
2. Notification sent to tenant admin
3. Review dashboard shows generated config
4. Reviewer can:
   - Approve as-is
   - Approve with modifications
   - Request regeneration
   - Reject
5. Approval creates draft connector
6. Testing required before activation
```

### 5.4 Generation Limits

**RULE AI-007: Generation Quotas**
```
Per tenant limits:
- Free tier: 5 generations/month
- Standard tier: 20 generations/month
- Professional tier: 50 generations/month
- Enterprise tier: Unlimited

Per generation limits:
- Max source content: 5 MB
- Max endpoints generated: 100
- Max schemas generated: 200
- Max execution time: 5 minutes
```

**RULE AI-008: Token Usage**
```
AI token tracking:
- Track tokens per generation
- Track tokens per tenant/month
- Alert at 80% of monthly budget
- Throttle at 100% of budget (Enterprise exempt)
```

---

## 6. Field Mapping Validation Rules

### 6.1 Mapping Syntax

**RULE FM-001: Path Syntax**
```
Field paths use dot notation:
- Simple: borrower.firstName
- Nested: borrower.address.street
- Array: borrowers[0].firstName
- Array wildcard: borrowers[*].firstName (all items)
- Conditional: borrower.{primary|secondary}.email
```

### 6.2 Mapping Validation

**RULE FM-002: Source Validation**
```
Source field validation:
1. Path exists in source schema
2. Data type is compatible
3. Field is readable (not write-only)
4. Access permissions granted
```

**RULE FM-003: Target Validation**
```
Target field validation:
1. Path exists in target schema
2. Data type is compatible
3. Field is writable
4. Required fields have mappings
5. Format constraints met
```

**RULE FM-004: Type Compatibility**
```
Compatible type mappings:
- string -> string (always)
- integer -> string (with format)
- integer -> decimal (implicit)
- boolean -> string ("true"/"false")
- date -> string (with format)
- object -> string (JSON serialize)
- array -> string (JSON serialize)

Incompatible (require transform):
- string -> integer (parse required)
- string -> boolean (parse required)
- string -> date (parse required)
- object -> primitive (extract required)
```

### 6.3 Transform Functions

**RULE FM-005: Available Transforms**
```
Built-in transform functions:
- uppercase: Convert to uppercase
- lowercase: Convert to lowercase
- trim: Remove whitespace
- phone_format: Format phone number
- ssn_format: Format SSN (with masking option)
- date_format: Convert date format
- currency_format: Format currency
- parse_int: Parse string to integer
- parse_decimal: Parse string to decimal
- parse_bool: Parse string to boolean
- json_encode: Encode to JSON string
- json_decode: Decode from JSON string
- default: Provide default value
- coalesce: First non-null value
- concat: Concatenate values
- split: Split string into array
- join: Join array into string
- map: Map array values
- filter: Filter array values
```

**RULE FM-006: Custom Transforms**
```
Custom transforms can be defined using:
- JSONPath expressions
- JavaScript expressions (sandboxed)
- Regular expressions
- Lookup tables

Restrictions:
- No external calls
- Max 100ms execution time
- No side effects
- Deterministic output required
```

### 6.4 Mapping Coverage

**RULE FM-007: Coverage Requirements**
```
Mapping coverage validation:
- All required target fields MUST be mapped
- Unmapped required fields block activation
- Unmapped optional fields generate warnings
- Coverage percentage reported
```

**RULE FM-008: Bidirectional Mappings**
```
For bidirectional connectors:
- Inbound and outbound mappings required
- Mappings should be reversible where possible
- Data loss on round-trip flagged as warning
```

---

## 7. Sandbox Data Rules

### 7.1 Data Modes

**RULE SB-001: Synthetic Data Mode**
```
Synthetic data generation:
- Realistic but fake data
- Consistent within sandbox session
- Deterministic (same seed = same data)
- Covers edge cases and boundary conditions
- No real PII ever used
```

**RULE SB-002: Snapshot Data Mode**
```
Snapshot data rules:
- Copy of production data at point-in-time
- All PII anonymized before copy
- Financial data randomized
- References maintained
- Refresh available on demand
```

**RULE SB-003: Anonymization Rules**
```
Data anonymization for snapshots:
- SSN: Replaced with format-valid fake
- Names: Replaced with synthetic names
- Addresses: Replaced with synthetic addresses
- Phone numbers: Replaced with 555-xxx-xxxx
- Email: Replaced with synthetic@sandbox.los.example.com
- Account numbers: Replaced with random valid format
- Dates: Shifted by random offset (consistent)
```

### 7.2 Sandbox Isolation

**RULE SB-004: Tenant Isolation**
```
Sandbox isolation requirements:
- Each sandbox has dedicated schema/database
- No data sharing between sandboxes
- No data sharing with production
- API keys only work in designated sandbox
- Webhooks only delivered to sandbox URLs
```

**RULE SB-005: Resource Limits**
```
Sandbox resource limits:
- Max storage: 100 MB (configurable)
- Max records per table: 10,000
- Max API calls per day: 10,000
- Max concurrent requests: 10
- Max webhook capture: 100 events
```

### 7.3 Sandbox Lifecycle

**RULE SB-006: Expiration Rules**
```
Sandbox expiration:
- Default lifetime: 30 days
- Auto-extend: Up to 5 extensions (30 days each)
- Manual extension requires admin approval after 5
- Inactive sandboxes (no API calls in 7 days) expire early
- Warning sent 7 days before expiration
- Data deleted 7 days after expiration
```

**RULE SB-007: Sandbox Reset**
```
Reset operations:
- Full reset: Delete all data, regenerate
- Partial reset: Reset specific entity types
- Preserve configuration: Reset data, keep settings
- Reset requires admin or owner permission
```

### 7.4 Testing Features

**RULE SB-008: Error Simulation**
```
Error simulation configuration:
- Global error rate (0-100%)
- Per-endpoint error rate
- Specific error codes to return
- Latency injection
- Timeout simulation
- Rate limit simulation
```

**RULE SB-009: Request Recording**
```
Request recording rules:
- All requests logged (optionally)
- Request/response pairs captured
- Headers captured (sensitive redacted)
- Max recorded requests: 500
- Auto-rotation when limit reached
- Export available in multiple formats
```

---

## 8. API Versioning Rules

### 8.1 Version Format

**RULE VR-001: Version Identification**
```
API version format: v{major}
Examples: v1, v2, v3

Version specified via:
1. URL path (primary): /v1/loans/applications
2. Header (override): X-Api-Version: v2
3. Query parameter (deprecated): ?api_version=v1
```

### 8.2 Compatibility Rules

**RULE VR-002: Backward Compatibility**
```
Changes that ARE backward compatible:
- Adding new endpoints
- Adding optional parameters
- Adding new response fields
- Adding new enum values to response
- Relaxing validation rules
- Increasing rate limits
```

**RULE VR-003: Breaking Changes**
```
Changes that ARE NOT backward compatible:
- Removing endpoints
- Removing or renaming fields
- Changing field data types
- Adding required parameters
- Changing authentication
- Reducing rate limits
- Changing error formats
```

### 8.3 Deprecation Policy

**RULE VR-004: Deprecation Timeline**
```
Deprecation process:
1. ANNOUNCEMENT (D-0)
   - Deprecation notice published
   - API returns X-Deprecation-Notice header
   - Documentation updated

2. WARNING PERIOD (D+0 to D+6 months)
   - API continues to function
   - Deprecation warnings in responses
   - Migration guides published

3. REDUCED SUPPORT (D+6 to D+12 months)
   - Bug fixes only
   - No new features
   - More aggressive warnings

4. END OF LIFE (D+12 months)
   - API disabled
   - Returns 410 Gone
   - Data migration deadline
```

**RULE VR-005: Deprecation Headers**
```
Deprecation headers in responses:
- X-Deprecation-Notice: Human-readable message
- X-Deprecation-Date: ISO 8601 sunset date
- X-Deprecation-Doc: URL to migration guide
- X-Suggested-Version: Recommended version
```

### 8.4 Version Support

**RULE VR-006: Support Matrix**
```
Support levels:
- CURRENT: Full support, new features
- SUPPORTED: Maintained, bug fixes, security
- DEPRECATED: Bug fixes only, sunset scheduled
- SUNSET: No longer available

Minimum supported versions: 2
Example: v1 (deprecated), v2 (supported), v3 (current)
```

**RULE VR-007: Emergency Breaking Changes**
```
Emergency breaking changes allowed for:
- Critical security vulnerabilities
- Legal/compliance requirements
- Data protection requirements

Emergency change process:
1. Immediate patch for security
2. Communication to all clients
3. Grace period (minimum 72 hours)
4. Full rollout with monitoring
```

---

## 9. Additional Business Rules

### 9.1 Client Registration

**RULE CR-001: Registration Requirements**
```
New client registration requires:
1. Valid contact email (verified)
2. Organization name
3. Acceptance of terms of service
4. Acceptance of privacy policy
5. Valid use case description
```

**RULE CR-002: Approval Workflow**
```
Client approval workflow:
- Automatic approval for Free tier (basic scopes only)
- Manual approval for Standard+ tiers
- Manual approval for sensitive scopes
- SLA: 2 business days for standard review
- Rejection requires documented reason
```

### 9.2 Key Management

**RULE KM-001: Key Rotation**
```
Key rotation requirements:
- Recommended: Every 90 days
- Maximum age: 365 days (enforced for Enterprise)
- Grace period: 24 hours (default)
- Old key remains valid during grace period
- Notification sent before forced rotation
```

**RULE KM-002: Key Revocation**
```
Immediate key revocation for:
- Security incident reported
- Client requests revocation
- Suspicious activity detected
- Terms of service violation
- Account suspension
```

### 9.3 Audit Requirements

**RULE AU-001: Mandatory Audit Events**
```
Events that MUST be audited:
- Client registration/modification
- API key creation/rotation/revocation
- Scope changes
- Webhook configuration changes
- Connector configuration changes
- Failed authentication attempts
- Rate limit violations
- Data access (PII)
```

**RULE AU-002: Audit Retention**
```
Audit log retention:
- Standard: 2 years
- Compliance-relevant: 7 years
- Security events: 7 years
- PII access: 7 years
```

### 9.4 Compliance Rules

**RULE CO-001: Data Residency**
```
Data residency enforcement:
- Tenant can specify data region
- Connector executions honor residency
- Webhook deliveries from specified region
- Audit logs stored in specified region
```

**RULE CO-002: Data Minimization**
```
Data minimization requirements:
- Only request necessary scopes
- Only store necessary data
- Implement field-level redaction
- Honor data deletion requests
```
