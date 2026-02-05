# Module 13: Multi-Tenant Core - Security Specification

## Overview

This document defines the comprehensive security architecture, controls, and compliance mappings for the Multi-Tenant Core module. As the foundation of the entire SaaS platform, this module implements defense-in-depth security measures to ensure complete tenant isolation, data protection, and regulatory compliance.

---

## 1. Tenant Isolation Verification

### 1.1 Isolation Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ISOLATION LAYERS                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  Layer 1: Network Isolation                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  - VPC segmentation for dedicated instances                          │   │
│  │  - Security groups with tenant-specific rules                        │   │
│  │  - Network policies in Kubernetes                                    │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  Layer 2: Application Isolation                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  - Tenant context validation on every request                        │   │
│  │  - Service-level tenant scoping                                      │   │
│  │  - Cache key namespacing                                             │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  Layer 3: Database Isolation                                                 │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  - Schema-per-tenant model                                           │   │
│  │  - Row-Level Security policies                                       │   │
│  │  - Connection-level tenant binding                                   │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
│  Layer 4: Storage Isolation                                                  │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │  - Tenant-prefixed S3 paths                                          │   │
│  │  - Bucket policies enforcing tenant boundaries                       │   │
│  │  - Per-tenant encryption keys (Enterprise+)                          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Tenant Context Validation

#### Request Flow with Isolation Checks

```go
// TenantContextMiddleware validates and sets tenant context
func TenantContextMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        ctx := r.Context()

        // 1. Extract tenant identifier
        tenantID, err := extractTenantID(r)
        if err != nil {
            respondError(w, http.StatusUnauthorized, "SEC-001", "Invalid tenant context")
            auditSecurityEvent(ctx, "tenant_context_invalid", nil, r)
            return
        }

        // 2. Validate tenant exists and is active
        tenant, err := tenantService.GetTenant(ctx, tenantID)
        if err != nil {
            respondError(w, http.StatusUnauthorized, "SEC-002", "Tenant not found")
            auditSecurityEvent(ctx, "tenant_not_found", tenantID, r)
            return
        }

        if tenant.Status != "active" && tenant.Status != "trial" {
            respondError(w, http.StatusForbidden, "SEC-003", "Tenant suspended")
            auditSecurityEvent(ctx, "tenant_suspended_access", tenantID, r)
            return
        }

        // 3. Validate user belongs to tenant
        userID := getUserIDFromContext(ctx)
        if !tenantService.UserBelongsToTenant(ctx, userID, tenantID) {
            respondError(w, http.StatusForbidden, "SEC-004", "Access denied")
            auditSecurityEvent(ctx, "cross_tenant_access_attempt", tenantID, r)
            return
        }

        // 4. Set tenant context for downstream use
        ctx = context.WithValue(ctx, TenantIDKey, tenantID)
        ctx = context.WithValue(ctx, TenantSchemaKey, tenant.SchemaName)

        // 5. Set database search path
        if err := setDatabaseContext(ctx, tenant.SchemaName); err != nil {
            respondError(w, http.StatusInternalServerError, "SEC-005", "Database context error")
            auditSecurityEvent(ctx, "database_context_error", tenantID, r)
            return
        }

        next.ServeHTTP(w, r.WithContext(ctx))
    })
}
```

#### Tenant ID Extraction Methods

```go
// extractTenantID extracts tenant identifier from request
func extractTenantID(r *http.Request) (uuid.UUID, error) {
    // Priority 1: JWT claim
    if claims := getJWTClaims(r); claims != nil {
        if tenantID, ok := claims["tenant_id"].(string); ok {
            return uuid.Parse(tenantID)
        }
    }

    // Priority 2: Custom domain resolution
    host := r.Host
    if tenant := resolveTenantByDomain(host); tenant != nil {
        return tenant.ID, nil
    }

    // Priority 3: Subdomain extraction
    if strings.HasSuffix(host, ".loanorigination.io") {
        slug := strings.TrimSuffix(host, ".loanorigination.io")
        if tenant := getTenantBySlug(slug); tenant != nil {
            return tenant.ID, nil
        }
    }

    // Priority 4: API key header
    if apiKey := r.Header.Get("X-API-Key"); apiKey != "" {
        if tenant := getTenantByAPIKey(apiKey); tenant != nil {
            return tenant.ID, nil
        }
    }

    return uuid.Nil, errors.New("no valid tenant identifier found")
}
```

### 1.3 Database Isolation Implementation

#### Schema-Level Isolation

```sql
-- Create tenant schema with proper isolation
CREATE OR REPLACE FUNCTION platform.create_tenant_schema(
    p_tenant_id UUID,
    p_schema_name VARCHAR(100)
) RETURNS VOID AS $$
DECLARE
    v_role_name VARCHAR(100);
BEGIN
    -- Create schema
    EXECUTE format('CREATE SCHEMA IF NOT EXISTS %I', p_schema_name);

    -- Create tenant-specific role
    v_role_name := 'tenant_' || replace(p_tenant_id::text, '-', '_');
    EXECUTE format('CREATE ROLE %I', v_role_name);

    -- Grant schema ownership to tenant role
    EXECUTE format('ALTER SCHEMA %I OWNER TO %I', p_schema_name, v_role_name);

    -- Revoke default public access
    EXECUTE format('REVOKE ALL ON SCHEMA %I FROM PUBLIC', p_schema_name);

    -- Grant usage to application role
    EXECUTE format('GRANT USAGE ON SCHEMA %I TO los_app', p_schema_name);

    -- Set default search path to prevent cross-schema access
    EXECUTE format(
        'ALTER ROLE %I SET search_path TO %I, platform, public',
        v_role_name, p_schema_name
    );

    -- Log schema creation
    INSERT INTO platform.tenant_audit_log (
        tenant_id, event_type, event_category, resource_type,
        action, action_result, context
    ) VALUES (
        p_tenant_id, 'SCHEMA_CREATED', 'configuration', 'schema',
        'create', 'success', jsonb_build_object('schema_name', p_schema_name)
    );
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

#### Row-Level Security Policies

```sql
-- RLS policy for tenant data tables
CREATE OR REPLACE FUNCTION platform.create_tenant_rls_policy(
    p_schema_name VARCHAR(100),
    p_table_name VARCHAR(100)
) RETURNS VOID AS $$
BEGIN
    -- Enable RLS on table
    EXECUTE format('ALTER TABLE %I.%I ENABLE ROW LEVEL SECURITY', p_schema_name, p_table_name);

    -- Create policy for tenant isolation
    EXECUTE format(
        'CREATE POLICY tenant_isolation ON %I.%I
         FOR ALL
         USING (
             current_setting(''app.current_tenant_id'', true)::uuid IS NOT NULL
             AND (
                 tenant_id = current_setting(''app.current_tenant_id'', true)::uuid
                 OR current_setting(''app.is_platform_admin'', true)::boolean = true
             )
         )',
        p_schema_name, p_table_name
    );

    -- Force RLS for table owner (prevents bypass)
    EXECUTE format('ALTER TABLE %I.%I FORCE ROW LEVEL SECURITY', p_schema_name, p_table_name);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

#### Connection-Level Tenant Binding

```go
// TenantDBConnection wraps database connection with tenant context
type TenantDBConnection struct {
    db       *sql.DB
    tenantID uuid.UUID
    schema   string
}

// Execute runs a query with tenant context enforced
func (c *TenantDBConnection) Execute(ctx context.Context, query string, args ...interface{}) (sql.Result, error) {
    // Set tenant context before every query
    if _, err := c.db.ExecContext(ctx,
        "SELECT set_config('app.current_tenant_id', $1, true)",
        c.tenantID.String(),
    ); err != nil {
        return nil, fmt.Errorf("failed to set tenant context: %w", err)
    }

    // Set search path
    if _, err := c.db.ExecContext(ctx,
        fmt.Sprintf("SET search_path TO %s, platform, public", c.schema),
    ); err != nil {
        return nil, fmt.Errorf("failed to set search path: %w", err)
    }

    // Execute the actual query
    return c.db.ExecContext(ctx, query, args...)
}

// Query runs a query with tenant context enforced
func (c *TenantDBConnection) Query(ctx context.Context, query string, args ...interface{}) (*sql.Rows, error) {
    // Set tenant context
    if _, err := c.db.ExecContext(ctx,
        "SELECT set_config('app.current_tenant_id', $1, true)",
        c.tenantID.String(),
    ); err != nil {
        return nil, fmt.Errorf("failed to set tenant context: %w", err)
    }

    // Verify query doesn't reference other schemas
    if err := validateQuerySchema(query, c.schema); err != nil {
        return nil, fmt.Errorf("schema validation failed: %w", err)
    }

    return c.db.QueryContext(ctx, query, args...)
}
```

### 1.4 Isolation Verification Tests

```go
// TestTenantIsolation verifies tenant data cannot be accessed cross-tenant
func TestTenantIsolation(t *testing.T) {
    // Create two test tenants
    tenant1 := createTestTenant(t, "tenant-1")
    tenant2 := createTestTenant(t, "tenant-2")

    // Create test data in tenant1
    ctx1 := setTenantContext(context.Background(), tenant1.ID)
    loan1, err := loanService.CreateLoan(ctx1, &LoanInput{Amount: 100000})
    require.NoError(t, err)

    // Attempt to access tenant1's data from tenant2 context
    ctx2 := setTenantContext(context.Background(), tenant2.ID)

    // Direct query should return no results
    loans, err := loanService.ListLoans(ctx2, &ListLoansInput{})
    require.NoError(t, err)
    assert.Empty(t, loans, "Tenant2 should not see Tenant1's loans")

    // Direct ID lookup should fail
    _, err = loanService.GetLoan(ctx2, loan1.ID)
    assert.Error(t, err, "Tenant2 should not access Tenant1's loan by ID")
    assert.Contains(t, err.Error(), "not found")

    // Raw SQL with tenant1's ID should fail
    var count int
    err = db.QueryRowContext(ctx2,
        "SELECT COUNT(*) FROM loans WHERE id = $1",
        loan1.ID,
    ).Scan(&count)
    require.NoError(t, err)
    assert.Equal(t, 0, count, "Raw SQL should not bypass tenant isolation")
}

// TestCrossTenantSchemaAccess verifies schema isolation
func TestCrossTenantSchemaAccess(t *testing.T) {
    tenant1 := createTestTenant(t, "tenant-1")
    tenant2 := createTestTenant(t, "tenant-2")

    ctx1 := setTenantContext(context.Background(), tenant1.ID)

    // Attempt to query tenant2's schema directly
    query := fmt.Sprintf("SELECT * FROM %s.loans LIMIT 1", tenant2.SchemaName)
    _, err := db.QueryContext(ctx1, query)
    assert.Error(t, err, "Cross-schema query should be blocked")
}
```

---

## 2. Cross-Tenant Access Prevention

### 2.1 Access Control Matrix

| Resource Type | Access Check | Enforcement Layer |
|---------------|--------------|-------------------|
| Tenant Data | tenant_id match | Database RLS |
| Documents | tenant_id + path validation | Application + S3 Policy |
| API Endpoints | JWT tenant claim | Middleware |
| Webhooks | tenant_id in payload | Application |
| Cache | tenant-prefixed keys | Application |
| Search Index | tenant filter | Application + Index Alias |
| Background Jobs | explicit tenant context | Application |
| Audit Logs | tenant_id column | Database RLS |

### 2.2 Unauthorized Access Detection

```go
// CrossTenantAccessDetector monitors for unauthorized access attempts
type CrossTenantAccessDetector struct {
    alertService *AlertService
    metrics      *Metrics
    threshold    int
    window       time.Duration
}

// RecordAccessAttempt logs and analyzes access attempts
func (d *CrossTenantAccessDetector) RecordAccessAttempt(ctx context.Context, event AccessAttempt) {
    // Record metric
    d.metrics.IncrCounter("security.cross_tenant_access_attempt", map[string]string{
        "source_tenant":  event.SourceTenantID.String(),
        "target_tenant":  event.TargetTenantID.String(),
        "resource_type":  event.ResourceType,
        "blocked":        strconv.FormatBool(event.Blocked),
    })

    // Log security event
    auditLog := &TenantAuditLog{
        TenantID:      event.SourceTenantID,
        EventType:     "CROSS_TENANT_ACCESS_ATTEMPT",
        EventCategory: "security",
        EventSeverity: "warning",
        ActorType:     event.ActorType,
        ActorID:       event.ActorID,
        ResourceType:  event.ResourceType,
        ResourceID:    event.TargetResourceID,
        Action:        "access",
        ActionResult:  "unauthorized",
        Context: map[string]interface{}{
            "target_tenant_id": event.TargetTenantID.String(),
            "request_path":     event.RequestPath,
            "ip_address":       event.IPAddress,
        },
    }
    if err := d.auditRepo.Create(ctx, auditLog); err != nil {
        log.Error("Failed to create audit log", "error", err)
    }

    // Check for attack pattern
    count := d.getRecentAttemptCount(ctx, event.SourceTenantID, event.ActorID)
    if count >= d.threshold {
        d.triggerSecurityAlert(ctx, event, count)
    }
}

// triggerSecurityAlert notifies security team of potential attack
func (d *CrossTenantAccessDetector) triggerSecurityAlert(ctx context.Context, event AccessAttempt, count int) {
    alert := &SecurityAlert{
        Severity: "high",
        Type:     "cross_tenant_access_attack",
        Title:    fmt.Sprintf("Multiple cross-tenant access attempts detected"),
        Details: map[string]interface{}{
            "source_tenant_id": event.SourceTenantID.String(),
            "actor_id":         event.ActorID.String(),
            "attempt_count":    count,
            "time_window":      d.window.String(),
            "latest_target":    event.TargetTenantID.String(),
            "ip_address":       event.IPAddress,
        },
        RecommendedActions: []string{
            "Review user activity logs",
            "Consider temporary account suspension",
            "Investigate IP address origin",
        },
    }

    d.alertService.Send(ctx, alert)

    // Optionally auto-suspend user
    if count >= d.threshold*2 {
        d.suspendUser(ctx, event.ActorID, "Automated: Multiple cross-tenant access attempts")
    }
}
```

### 2.3 API Key Tenant Binding

```go
// APIKey represents a tenant-bound API key
type APIKey struct {
    ID            uuid.UUID
    TenantID      uuid.UUID  // Immutably bound to tenant
    KeyHash       string     // bcrypt hash of the key
    Name          string
    Permissions   []string
    RateLimitTier string
    ExpiresAt     *time.Time
    LastUsedAt    *time.Time
    CreatedAt     time.Time
    CreatedBy     uuid.UUID
    IsActive      bool
}

// ValidateAPIKey verifies key and returns tenant context
func (s *APIKeyService) ValidateAPIKey(ctx context.Context, rawKey string) (*APIKey, error) {
    // Parse key format: los_{tenant_short_id}_{random}
    parts := strings.Split(rawKey, "_")
    if len(parts) != 3 || parts[0] != "los" {
        return nil, ErrInvalidKeyFormat
    }

    // Find key by prefix (first 8 chars of random portion)
    prefix := parts[2][:8]
    candidates, err := s.repo.FindByPrefix(ctx, prefix)
    if err != nil {
        return nil, err
    }

    // Verify against stored hash
    for _, key := range candidates {
        if bcrypt.CompareHashAndPassword([]byte(key.KeyHash), []byte(rawKey)) == nil {
            // Validate key is active and not expired
            if !key.IsActive {
                return nil, ErrKeyInactive
            }
            if key.ExpiresAt != nil && key.ExpiresAt.Before(time.Now()) {
                return nil, ErrKeyExpired
            }

            // Update last used timestamp
            s.repo.UpdateLastUsed(ctx, key.ID)

            return key, nil
        }
    }

    return nil, ErrInvalidAPIKey
}
```

---

## 3. Data Classification

### 3.1 Classification Levels

| Level | Label | Description | Examples |
|-------|-------|-------------|----------|
| 1 | Public | Publicly available | Feature list, pricing tiers |
| 2 | Internal | Business use only | Tenant names, user counts |
| 3 | Confidential | Sensitive business data | Loan amounts, fee structures |
| 4 | Restricted | PII and regulated data | SSN, credit scores, bank accounts |
| 5 | Secret | Security credentials | API keys, encryption keys |

### 3.2 Data Classification by Entity

| Entity | Classification | Handling Requirements |
|--------|---------------|----------------------|
| Tenant.legal_name | Confidential | Encrypt at rest, audit access |
| Tenant.tax_id | Restricted | Encrypt, mask in logs, audit |
| Tenant.stripe_customer_id | Secret | Never log, encrypt, no export |
| TenantBilling.payment_method_* | Secret | Tokenized, never stored raw |
| TenantSettings (general) | Internal | Standard encryption |
| TenantSettings (credentials) | Secret | Envelope encryption |
| TenantAuditLog | Confidential | Immutable, encrypted |
| Loan.borrower_ssn | Restricted | Encrypt, mask, audit, retention |
| Loan.amount | Confidential | Encrypt at rest |
| Document.content | Confidential/Restricted | Encrypt, access control |
| User.email | Confidential | Hash for lookup, encrypt |
| User.password_hash | Secret | bcrypt, never readable |
| APIKey.key | Secret | Hash only, never stored raw |

### 3.3 Classification Enforcement

```go
// DataClassificationMiddleware enforces data handling rules
func DataClassificationMiddleware(classification string) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            ctx := r.Context()

            switch classification {
            case "restricted":
                // Require additional authentication
                if !hasEnhancedAuth(ctx) {
                    respondError(w, http.StatusForbidden, "SEC-010",
                        "Enhanced authentication required for restricted data")
                    return
                }
                // Audit access
                auditDataAccess(ctx, classification, r)

            case "secret":
                // Block external access entirely
                if !isInternalRequest(r) {
                    respondError(w, http.StatusForbidden, "SEC-011",
                        "Secret data not accessible externally")
                    return
                }
            }

            next.ServeHTTP(w, r)
        })
    }
}

// MaskSensitiveData masks classified data in responses
func MaskSensitiveData(data interface{}, userPermissions []string) interface{} {
    // Use reflection to find and mask sensitive fields
    v := reflect.ValueOf(data)
    if v.Kind() == reflect.Ptr {
        v = v.Elem()
    }

    if v.Kind() != reflect.Struct {
        return data
    }

    result := reflect.New(v.Type()).Elem()
    for i := 0; i < v.NumField(); i++ {
        field := v.Type().Field(i)
        classification := field.Tag.Get("classification")

        // Check if user can view this classification
        if !canViewClassification(userPermissions, classification) {
            // Apply masking based on classification
            switch classification {
            case "restricted":
                // Show last 4 characters
                if v.Field(i).Kind() == reflect.String {
                    val := v.Field(i).String()
                    if len(val) > 4 {
                        result.Field(i).SetString("***" + val[len(val)-4:])
                    }
                }
            case "secret":
                // Completely redact
                result.Field(i).SetString("[REDACTED]")
            default:
                result.Field(i).Set(v.Field(i))
            }
        } else {
            result.Field(i).Set(v.Field(i))
        }
    }

    return result.Interface()
}
```

---

## 4. Encryption at Rest

### 4.1 Encryption Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         ENCRYPTION HIERARCHY                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    AWS KMS (Master Keys)                             │   │
│  │  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐           │   │
│  │  │ Platform Key  │  │ Tenant Key    │  │ Tenant Key    │  ...      │   │
│  │  │ (Shared)      │  │ (Enterprise)  │  │ (Enterprise)  │           │   │
│  │  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘           │   │
│  └──────────┼──────────────────┼──────────────────┼─────────────────────┘   │
│             │                  │                  │                          │
│             ▼                  ▼                  ▼                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Data Encryption Keys (DEKs)                       │   │
│  │  Generated per: Database, Table, Document, Sensitive Field          │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│             │                                                               │
│             ▼                                                               │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Encrypted Data Stores                             │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │   │
│  │  │  PostgreSQL │  │     S3      │  │    Redis    │                 │   │
│  │  │  (TDE/FLE)  │  │  (SSE-KMS)  │  │  (TLS+App)  │                 │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 4.2 Database Encryption

#### Transparent Data Encryption (TDE)

```yaml
# RDS PostgreSQL encryption configuration
rds:
  storage_encrypted: true
  kms_key_id: alias/los-database-key

  # Performance class determines encryption overhead
  instance_class_minimum: db.r6g.large

  # Encryption in transit
  ssl_mode: require
  ca_certificate: rds-ca-2019
```

#### Field-Level Encryption (FLE)

```go
// FieldEncryptor handles encryption of sensitive fields
type FieldEncryptor struct {
    kmsClient  *kms.Client
    keyID      string
    cache      *DEKCache
}

// EncryptField encrypts a sensitive field value
func (e *FieldEncryptor) EncryptField(ctx context.Context, tenantID uuid.UUID, fieldName string, plaintext []byte) ([]byte, error) {
    // Get or generate DEK for this tenant+field
    dek, err := e.getOrCreateDEK(ctx, tenantID, fieldName)
    if err != nil {
        return nil, fmt.Errorf("failed to get DEK: %w", err)
    }

    // Create cipher
    block, err := aes.NewCipher(dek.PlaintextKey)
    if err != nil {
        return nil, err
    }

    gcm, err := cipher.NewGCM(block)
    if err != nil {
        return nil, err
    }

    // Generate nonce
    nonce := make([]byte, gcm.NonceSize())
    if _, err := io.ReadFull(rand.Reader, nonce); err != nil {
        return nil, err
    }

    // Encrypt
    ciphertext := gcm.Seal(nonce, nonce, plaintext, nil)

    // Prepend encrypted DEK identifier
    result := append([]byte{0x01}, dek.KeyID...) // Version byte + key ID
    result = append(result, ciphertext...)

    return result, nil
}

// DecryptField decrypts a sensitive field value
func (e *FieldEncryptor) DecryptField(ctx context.Context, tenantID uuid.UUID, fieldName string, ciphertext []byte) ([]byte, error) {
    // Parse version and key ID
    if len(ciphertext) < 33 { // 1 byte version + 32 byte key ID
        return nil, errors.New("invalid ciphertext format")
    }

    version := ciphertext[0]
    if version != 0x01 {
        return nil, fmt.Errorf("unsupported encryption version: %d", version)
    }

    keyID := ciphertext[1:33]
    encrypted := ciphertext[33:]

    // Get DEK
    dek, err := e.getDEKByID(ctx, keyID)
    if err != nil {
        return nil, fmt.Errorf("failed to get DEK: %w", err)
    }

    // Verify tenant ownership
    if dek.TenantID != tenantID {
        return nil, errors.New("tenant mismatch for encryption key")
    }

    // Create cipher
    block, err := aes.NewCipher(dek.PlaintextKey)
    if err != nil {
        return nil, err
    }

    gcm, err := cipher.NewGCM(block)
    if err != nil {
        return nil, err
    }

    // Extract nonce and decrypt
    if len(encrypted) < gcm.NonceSize() {
        return nil, errors.New("ciphertext too short")
    }

    nonce := encrypted[:gcm.NonceSize()]
    encrypted = encrypted[gcm.NonceSize():]

    return gcm.Open(nil, nonce, encrypted, nil)
}
```

### 4.3 Document Storage Encryption

```go
// S3 encryption configuration for document storage
type DocumentStorageConfig struct {
    Bucket             string
    KMSKeyID           string
    ServerSideEncryption string
}

// UploadDocument uploads with server-side encryption
func (s *DocumentStorage) UploadDocument(ctx context.Context, doc *Document) error {
    // Determine KMS key based on tenant tier
    kmsKeyID := s.getKMSKeyForTenant(ctx, doc.TenantID)

    input := &s3.PutObjectInput{
        Bucket: aws.String(s.config.Bucket),
        Key:    aws.String(s.buildKey(doc)),
        Body:   bytes.NewReader(doc.Content),

        // Encryption settings
        ServerSideEncryption: types.ServerSideEncryptionAwsKms,
        SSEKMSKeyId:          aws.String(kmsKeyID),

        // Additional security
        BucketKeyEnabled: aws.Bool(true), // Reduce KMS calls

        // Metadata
        Metadata: map[string]string{
            "tenant-id":     doc.TenantID.String(),
            "document-type": doc.Type,
            "classification": doc.Classification,
        },
    }

    _, err := s.client.PutObject(ctx, input)
    return err
}
```

### 4.4 Key Rotation

```go
// KeyRotationService manages encryption key rotation
type KeyRotationService struct {
    kmsClient   *kms.Client
    keyStore    KeyStore
    notifier    *NotificationService
}

// RotateMasterKey rotates a KMS master key
func (s *KeyRotationService) RotateMasterKey(ctx context.Context, keyID string) error {
    // Enable automatic rotation in KMS
    input := &kms.EnableKeyRotationInput{
        KeyId: aws.String(keyID),
    }

    _, err := s.kmsClient.EnableKeyRotation(ctx, input)
    if err != nil {
        return fmt.Errorf("failed to enable key rotation: %w", err)
    }

    // Log rotation event
    log.Info("Master key rotation enabled", "key_id", keyID)

    return nil
}

// RotateDataEncryptionKeys rotates DEKs for a tenant
func (s *KeyRotationService) RotateDataEncryptionKeys(ctx context.Context, tenantID uuid.UUID) error {
    // Get all active DEKs for tenant
    deks, err := s.keyStore.GetActiveDEKs(ctx, tenantID)
    if err != nil {
        return err
    }

    for _, dek := range deks {
        // Generate new DEK
        newDEK, err := s.generateDEK(ctx, tenantID, dek.Purpose)
        if err != nil {
            return fmt.Errorf("failed to generate new DEK: %w", err)
        }

        // Mark old DEK as rotating
        if err := s.keyStore.MarkRotating(ctx, dek.ID); err != nil {
            return err
        }

        // Re-encrypt data (async process)
        if err := s.scheduleReEncryption(ctx, dek.ID, newDEK.ID); err != nil {
            return err
        }
    }

    // Notify tenant of rotation
    s.notifier.NotifyKeyRotation(ctx, tenantID)

    return nil
}
```

---

## 5. Dedicated Instance Security

### 5.1 Network Isolation

```yaml
# VPC configuration for dedicated instances
dedicated_instance_vpc:
  cidr_block: 10.100.0.0/16

  subnets:
    database:
      - cidr: 10.100.1.0/24
        az: us-east-1a
      - cidr: 10.100.2.0/24
        az: us-east-1b

  security_groups:
    dedicated_rds:
      ingress:
        - protocol: tcp
          from_port: 5432
          to_port: 5432
          source: eks_worker_sg  # Only from EKS workers
      egress:
        - protocol: -1  # All
          destination: 0.0.0.0/0

  network_acls:
    database:
      ingress:
        - rule_number: 100
          protocol: tcp
          action: allow
          cidr: 10.0.0.0/8  # Internal only
          from_port: 5432
          to_port: 5432
        - rule_number: 200
          protocol: -1
          action: deny
          cidr: 0.0.0.0/0
      egress:
        - rule_number: 100
          protocol: tcp
          action: allow
          cidr: 10.0.0.0/8
          from_port: 1024
          to_port: 65535
```

### 5.2 IAM Database Authentication

```go
// DedicatedInstanceAuth handles IAM-based database authentication
type DedicatedInstanceAuth struct {
    rdsClient *rds.Client
    region    string
}

// GetAuthToken generates an IAM authentication token
func (a *DedicatedInstanceAuth) GetAuthToken(ctx context.Context, instance *DedicatedInstance, user string) (string, error) {
    endpoint := fmt.Sprintf("%s:%d", instance.AWSRDSEndpoint, instance.AWSRDSPort)

    token, err := auth.BuildAuthToken(ctx, endpoint, a.region, user, a.rdsClient.Options().Credentials)
    if err != nil {
        return "", fmt.Errorf("failed to build auth token: %w", err)
    }

    return token, nil
}

// ConnectWithIAM establishes a connection using IAM auth
func (a *DedicatedInstanceAuth) ConnectWithIAM(ctx context.Context, instance *DedicatedInstance) (*sql.DB, error) {
    token, err := a.GetAuthToken(ctx, instance, "los_app")
    if err != nil {
        return nil, err
    }

    dsn := fmt.Sprintf(
        "host=%s port=%d user=los_app password=%s dbname=los sslmode=require",
        instance.AWSRDSEndpoint,
        instance.AWSRDSPort,
        url.QueryEscape(token),
    )

    db, err := sql.Open("postgres", dsn)
    if err != nil {
        return nil, err
    }

    // Token expires in 15 minutes, connection pool handles reconnection
    db.SetConnMaxLifetime(14 * time.Minute)

    return db, nil
}
```

### 5.3 Dedicated Instance Monitoring

```go
// DedicatedInstanceMonitor monitors security metrics
type DedicatedInstanceMonitor struct {
    cloudwatchClient *cloudwatch.Client
    alertService     *AlertService
}

// SecurityMetrics to monitor
var dedicatedSecurityMetrics = []string{
    "NetworkReceiveThroughput",
    "NetworkTransmitThroughput",
    "DatabaseConnections",
    "FailedLoginAttempts",
    "DiskQueueDepth",
    "FreeStorageSpace",
}

// MonitorInstance checks security metrics for anomalies
func (m *DedicatedInstanceMonitor) MonitorInstance(ctx context.Context, instance *DedicatedInstance) error {
    for _, metric := range dedicatedSecurityMetrics {
        input := &cloudwatch.GetMetricStatisticsInput{
            Namespace:  aws.String("AWS/RDS"),
            MetricName: aws.String(metric),
            Dimensions: []types.Dimension{
                {
                    Name:  aws.String("DBInstanceIdentifier"),
                    Value: aws.String(instance.AWSRDSIdentifier),
                },
            },
            StartTime:  aws.Time(time.Now().Add(-5 * time.Minute)),
            EndTime:    aws.Time(time.Now()),
            Period:     aws.Int32(60),
            Statistics: []types.Statistic{types.StatisticAverage, types.StatisticMaximum},
        }

        result, err := m.cloudwatchClient.GetMetricStatistics(ctx, input)
        if err != nil {
            return err
        }

        // Check for anomalies
        for _, datapoint := range result.Datapoints {
            if m.isAnomaly(metric, datapoint) {
                m.alertService.Send(ctx, &SecurityAlert{
                    Severity: "medium",
                    Type:     "dedicated_instance_anomaly",
                    Title:    fmt.Sprintf("Anomaly detected: %s", metric),
                    Details: map[string]interface{}{
                        "instance_id": instance.AWSRDSIdentifier,
                        "tenant_id":   instance.TenantID.String(),
                        "metric":      metric,
                        "value":       *datapoint.Maximum,
                    },
                })
            }
        }
    }

    return nil
}
```

---

## 6. SOC 2 Control Mappings

### 6.1 Trust Service Criteria Mapping

| SOC 2 Criteria | Control | Multi-Tenant Implementation |
|----------------|---------|----------------------------|
| CC6.1 | Logical access controls | Schema-per-tenant isolation, RLS policies |
| CC6.2 | User registration and authorization | Tenant-bound user accounts, RBAC |
| CC6.3 | Access removal | Cascading delete on tenant cancellation |
| CC6.6 | Encryption of data | TDE, FLE, S3 SSE-KMS |
| CC6.7 | Data disposal | Secure deletion workflow with verification |
| CC7.1 | Configuration management | Infrastructure as Code, immutable deployments |
| CC7.2 | Change management | Automated schema migrations with rollback |
| CC7.3 | Vulnerability management | Automated scanning, dependency updates |
| CC8.1 | Incident management | Security alert system, audit logging |

### 6.2 Control Evidence Collection

```go
// SOC2EvidenceCollector gathers evidence for SOC 2 audits
type SOC2EvidenceCollector struct {
    tenantRepo     TenantRepository
    auditRepo      AuditRepository
    configRepo     ConfigRepository
}

// CollectCC6_1Evidence collects logical access control evidence
func (c *SOC2EvidenceCollector) CollectCC6_1Evidence(ctx context.Context, period DateRange) (*SOC2Evidence, error) {
    evidence := &SOC2Evidence{
        ControlID:   "CC6.1",
        Description: "Logical access controls",
        Period:      period,
    }

    // 1. Schema isolation verification
    schemas, err := c.tenantRepo.ListSchemas(ctx)
    if err != nil {
        return nil, err
    }

    evidence.Artifacts = append(evidence.Artifacts, Artifact{
        Type:        "schema_list",
        Description: "List of tenant schemas showing isolation",
        Data:        schemas,
    })

    // 2. RLS policy configuration
    rlsPolicies, err := c.configRepo.GetRLSPolicies(ctx)
    if err != nil {
        return nil, err
    }

    evidence.Artifacts = append(evidence.Artifacts, Artifact{
        Type:        "rls_policies",
        Description: "Row-Level Security policies",
        Data:        rlsPolicies,
    })

    // 3. Access denial logs
    denials, err := c.auditRepo.GetAccessDenials(ctx, period)
    if err != nil {
        return nil, err
    }

    evidence.Artifacts = append(evidence.Artifacts, Artifact{
        Type:        "access_denials",
        Description: "Log of blocked cross-tenant access attempts",
        Data:        denials,
    })

    // 4. Isolation test results
    testResults, err := c.runIsolationTests(ctx)
    if err != nil {
        return nil, err
    }

    evidence.Artifacts = append(evidence.Artifacts, Artifact{
        Type:        "isolation_tests",
        Description: "Automated isolation verification test results",
        Data:        testResults,
    })

    return evidence, nil
}

// CollectCC6_6Evidence collects encryption evidence
func (c *SOC2EvidenceCollector) CollectCC6_6Evidence(ctx context.Context, period DateRange) (*SOC2Evidence, error) {
    evidence := &SOC2Evidence{
        ControlID:   "CC6.6",
        Description: "Encryption of data at rest and in transit",
        Period:      period,
    }

    // 1. KMS key configuration
    kmsConfig, err := c.configRepo.GetKMSConfiguration(ctx)
    if err != nil {
        return nil, err
    }

    evidence.Artifacts = append(evidence.Artifacts, Artifact{
        Type:        "kms_configuration",
        Description: "AWS KMS key configuration",
        Data:        kmsConfig,
    })

    // 2. RDS encryption status
    rdsEncryption, err := c.configRepo.GetRDSEncryptionStatus(ctx)
    if err != nil {
        return nil, err
    }

    evidence.Artifacts = append(evidence.Artifacts, Artifact{
        Type:        "rds_encryption",
        Description: "RDS instance encryption configuration",
        Data:        rdsEncryption,
    })

    // 3. S3 bucket encryption policies
    s3Policies, err := c.configRepo.GetS3EncryptionPolicies(ctx)
    if err != nil {
        return nil, err
    }

    evidence.Artifacts = append(evidence.Artifacts, Artifact{
        Type:        "s3_encryption",
        Description: "S3 bucket encryption policies",
        Data:        s3Policies,
    })

    // 4. TLS configuration
    tlsConfig, err := c.configRepo.GetTLSConfiguration(ctx)
    if err != nil {
        return nil, err
    }

    evidence.Artifacts = append(evidence.Artifacts, Artifact{
        Type:        "tls_configuration",
        Description: "TLS 1.3 enforcement configuration",
        Data:        tlsConfig,
    })

    // 5. Key rotation logs
    rotationLogs, err := c.auditRepo.GetKeyRotationLogs(ctx, period)
    if err != nil {
        return nil, err
    }

    evidence.Artifacts = append(evidence.Artifacts, Artifact{
        Type:        "key_rotation_logs",
        Description: "Encryption key rotation audit trail",
        Data:        rotationLogs,
    })

    return evidence, nil
}
```

### 6.3 Continuous Compliance Monitoring

```go
// ComplianceMonitor continuously verifies SOC 2 controls
type ComplianceMonitor struct {
    checks     []ComplianceCheck
    alerter    *AlertService
    evidenceDB EvidenceStore
}

// ComplianceCheck defines an automated compliance verification
type ComplianceCheck struct {
    ControlID   string
    Name        string
    Frequency   time.Duration
    Check       func(context.Context) (*CheckResult, error)
    Remediation string
}

// Standard compliance checks
var standardChecks = []ComplianceCheck{
    {
        ControlID:   "CC6.1",
        Name:        "Schema Isolation Verification",
        Frequency:   1 * time.Hour,
        Check:       checkSchemaIsolation,
        Remediation: "Review RLS policies and schema permissions",
    },
    {
        ControlID:   "CC6.1",
        Name:        "Cross-Tenant Access Prevention",
        Frequency:   15 * time.Minute,
        Check:       checkCrossTenantBlocking,
        Remediation: "Review middleware and audit cross-tenant access logs",
    },
    {
        ControlID:   "CC6.6",
        Name:        "Database Encryption Enabled",
        Frequency:   24 * time.Hour,
        Check:       checkDatabaseEncryption,
        Remediation: "Enable TDE on all RDS instances",
    },
    {
        ControlID:   "CC6.6",
        Name:        "S3 Encryption Enforcement",
        Frequency:   24 * time.Hour,
        Check:       checkS3Encryption,
        Remediation: "Enable default encryption on all S3 buckets",
    },
    {
        ControlID:   "CC6.7",
        Name:        "Data Retention Compliance",
        Frequency:   24 * time.Hour,
        Check:       checkDataRetention,
        Remediation: "Execute data deletion for expired retention periods",
    },
    {
        ControlID:   "CC8.1",
        Name:        "Audit Log Integrity",
        Frequency:   1 * time.Hour,
        Check:       checkAuditLogIntegrity,
        Remediation: "Investigate and report potential log tampering",
    },
}

// RunChecks executes all compliance checks
func (m *ComplianceMonitor) RunChecks(ctx context.Context) error {
    for _, check := range m.checks {
        result, err := check.Check(ctx)
        if err != nil {
            log.Error("Compliance check failed", "control", check.ControlID, "name", check.Name, "error", err)
            continue
        }

        // Store evidence
        evidence := &ComplianceEvidence{
            ControlID:  check.ControlID,
            CheckName:  check.Name,
            Timestamp:  time.Now(),
            Status:     result.Status,
            Details:    result.Details,
        }
        if err := m.evidenceDB.Store(ctx, evidence); err != nil {
            log.Error("Failed to store compliance evidence", "error", err)
        }

        // Alert on failures
        if result.Status == "failed" {
            m.alerter.Send(ctx, &SecurityAlert{
                Severity: "high",
                Type:     "compliance_violation",
                Title:    fmt.Sprintf("Compliance Check Failed: %s", check.Name),
                Details: map[string]interface{}{
                    "control_id":  check.ControlID,
                    "check_name":  check.Name,
                    "details":     result.Details,
                    "remediation": check.Remediation,
                },
            })
        }
    }

    return nil
}
```

---

## 7. Security Audit Logging

### 7.1 Security Event Categories

| Category | Events | Retention |
|----------|--------|-----------|
| Authentication | login, logout, mfa_challenge, password_reset | 1 year |
| Authorization | access_granted, access_denied, permission_change | 7 years |
| Data Access | read_restricted, export_data, bulk_query | 7 years |
| Configuration | setting_change, feature_toggle, api_key_create | 7 years |
| Security | cross_tenant_attempt, anomaly_detected, key_rotation | 7 years |
| Billing | subscription_change, payment_processed | 7 years |

### 7.2 Audit Log Immutability

```sql
-- Audit log protection
CREATE OR REPLACE FUNCTION platform.protect_audit_log()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'UPDATE' OR TG_OP = 'DELETE' THEN
        RAISE EXCEPTION 'Audit log records are immutable';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_log_immutable
    BEFORE UPDATE OR DELETE ON platform.tenant_audit_log
    FOR EACH ROW
    EXECUTE FUNCTION platform.protect_audit_log();

-- Prevent TRUNCATE
REVOKE TRUNCATE ON platform.tenant_audit_log FROM PUBLIC;
REVOKE TRUNCATE ON platform.tenant_audit_log FROM los_app;
```

### 7.3 Security Event Correlation

```go
// SecurityEventCorrelator identifies attack patterns
type SecurityEventCorrelator struct {
    eventStore  EventStore
    alerter     *AlertService
}

// CorrelationRules define patterns to detect
var correlationRules = []CorrelationRule{
    {
        Name:        "Credential Stuffing",
        Events:      []string{"login_failed"},
        Threshold:   10,
        Window:      5 * time.Minute,
        Condition:   "distinct(ip_address) >= 3",
        Severity:    "high",
    },
    {
        Name:        "Enumeration Attack",
        Events:      []string{"tenant_not_found", "user_not_found"},
        Threshold:   50,
        Window:      10 * time.Minute,
        Condition:   "same(ip_address)",
        Severity:    "high",
    },
    {
        Name:        "Privilege Escalation Attempt",
        Events:      []string{"access_denied"},
        Threshold:   5,
        Window:      1 * time.Minute,
        Condition:   "same(actor_id) AND distinct(resource_type) >= 3",
        Severity:    "critical",
    },
    {
        Name:        "Data Exfiltration",
        Events:      []string{"export_data", "bulk_query"},
        Threshold:   3,
        Window:      1 * time.Hour,
        Condition:   "same(actor_id)",
        Severity:    "high",
    },
}

// Correlate analyzes events for attack patterns
func (c *SecurityEventCorrelator) Correlate(ctx context.Context, event *SecurityEvent) error {
    for _, rule := range correlationRules {
        if !contains(rule.Events, event.EventType) {
            continue
        }

        // Query for matching events in window
        matches, err := c.eventStore.QueryEvents(ctx, EventQuery{
            EventTypes: rule.Events,
            StartTime:  time.Now().Add(-rule.Window),
            EndTime:    time.Now(),
            Filter:     rule.Condition,
        })
        if err != nil {
            return err
        }

        if len(matches) >= rule.Threshold {
            c.alerter.Send(ctx, &SecurityAlert{
                Severity: rule.Severity,
                Type:     "correlated_attack",
                Title:    fmt.Sprintf("Attack Pattern Detected: %s", rule.Name),
                Details: map[string]interface{}{
                    "rule_name":   rule.Name,
                    "event_count": len(matches),
                    "window":      rule.Window.String(),
                    "sample_events": matches[:min(5, len(matches))],
                },
            })
        }
    }

    return nil
}
```

---

## 8. Security Configuration Reference

### 8.1 Security Headers

```go
// SecurityHeaders middleware adds security headers to all responses
func SecurityHeaders(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        // Prevent clickjacking
        w.Header().Set("X-Frame-Options", "DENY")

        // Enable XSS filter
        w.Header().Set("X-XSS-Protection", "1; mode=block")

        // Prevent MIME sniffing
        w.Header().Set("X-Content-Type-Options", "nosniff")

        // Strict Transport Security (HSTS)
        w.Header().Set("Strict-Transport-Security", "max-age=31536000; includeSubDomains; preload")

        // Content Security Policy
        w.Header().Set("Content-Security-Policy",
            "default-src 'self'; "+
            "script-src 'self'; "+
            "style-src 'self' 'unsafe-inline'; "+
            "img-src 'self' data: https:; "+
            "font-src 'self'; "+
            "connect-src 'self' https://api.stripe.com; "+
            "frame-ancestors 'none';")

        // Referrer Policy
        w.Header().Set("Referrer-Policy", "strict-origin-when-cross-origin")

        // Permissions Policy
        w.Header().Set("Permissions-Policy",
            "accelerometer=(), "+
            "camera=(), "+
            "geolocation=(), "+
            "gyroscope=(), "+
            "magnetometer=(), "+
            "microphone=(), "+
            "payment=(), "+
            "usb=()")

        next.ServeHTTP(w, r)
    })
}
```

### 8.2 Rate Limiting Configuration

```yaml
rate_limiting:
  global:
    requests_per_second: 100
    burst: 200

  per_tenant:
    starter:
      requests_per_minute: 60
      requests_per_hour: 1000
    professional:
      requests_per_minute: 600
      requests_per_hour: 10000
    enterprise:
      requests_per_minute: 6000
      requests_per_hour: 100000

  per_endpoint:
    /api/v1/auth/login:
      requests_per_minute: 10
      lockout_after: 5
      lockout_duration: 15m

    /api/v1/credit-reports:
      requests_per_minute: 20

    /api/v1/documents/upload:
      requests_per_minute: 30
      max_size: 50MB

  response_headers:
    X-RateLimit-Limit: true
    X-RateLimit-Remaining: true
    X-RateLimit-Reset: true
    Retry-After: true
```

### 8.3 Security Monitoring Alerts

```yaml
security_alerts:
  channels:
    critical:
      - pagerduty
      - slack_security
      - email_security_team
    high:
      - slack_security
      - email_security_team
    medium:
      - slack_security
    low:
      - slack_monitoring

  rules:
    - name: cross_tenant_access_attempt
      severity: high
      threshold: 1
      message: "Cross-tenant access attempt detected"

    - name: multiple_auth_failures
      severity: high
      threshold: 5
      window: 5m
      message: "Multiple authentication failures from same source"

    - name: data_export_unusual
      severity: medium
      condition: "export_size > 1GB OR export_count > 10/day"
      message: "Unusual data export activity detected"

    - name: api_key_compromise_suspected
      severity: critical
      condition: "key_used_from_multiple_countries"
      message: "Possible API key compromise"

    - name: schema_isolation_breach
      severity: critical
      threshold: 1
      message: "Schema isolation breach detected"
```

---

## 9. Incident Response Procedures

### 9.1 Security Incident Classification

| Severity | Response Time | Examples |
|----------|---------------|----------|
| Critical | 15 minutes | Data breach, schema isolation failure |
| High | 1 hour | Successful unauthorized access, API key compromise |
| Medium | 4 hours | Failed attack attempts, anomalous activity |
| Low | 24 hours | Policy violations, minor misconfigurations |

### 9.2 Incident Response Workflow

```
1. Detection
   └── Automated monitoring
   └── User report
   └── Third-party notification

2. Triage (15 min)
   └── Classify severity
   └── Identify affected tenants
   └── Assign incident commander

3. Containment (varies by severity)
   └── Isolate affected systems
   └── Revoke compromised credentials
   └── Enable enhanced logging

4. Investigation
   └── Preserve evidence
   └── Timeline reconstruction
   └── Root cause analysis

5. Eradication
   └── Remove threat
   └── Patch vulnerabilities
   └── Update controls

6. Recovery
   └── Restore services
   └── Verify integrity
   └── Monitor for recurrence

7. Post-Incident
   └── Document findings
   └── Update procedures
   └── Notify affected parties
   └── File compliance reports
```

### 9.3 Tenant Notification Requirements

| Incident Type | Notification Required | Timeline |
|---------------|----------------------|----------|
| Data breach affecting tenant | Yes | 72 hours |
| Unauthorized access to tenant data | Yes | 72 hours |
| Service disruption > 4 hours | Yes | During incident |
| Vulnerability affecting tenant | Conditional | Upon fix |
| Security enhancement | Optional | Release notes |
