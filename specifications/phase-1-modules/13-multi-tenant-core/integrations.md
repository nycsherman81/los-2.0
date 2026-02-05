# Module 13: Multi-Tenant Core - Integrations Specification

## Overview

This document defines all external integrations required by the Multi-Tenant Core module, including billing (Stripe), infrastructure provisioning (AWS), domain management (DNS providers), and internal event publishing for system-wide coordination.

---

## 1. Stripe Integration for Billing

### 1.1 Integration Overview

The platform uses Stripe as the primary payment processor and subscription management system.

**Integration Scope:**
- Customer management
- Subscription lifecycle
- Usage-based billing
- Invoice generation
- Payment processing
- Dunning management

### 1.2 Stripe Customer Management

#### Create Customer

Called during tenant provisioning (Step 6: setup_billing).

```go
// CreateStripeCustomer creates a Stripe customer for a new tenant
func (s *BillingService) CreateStripeCustomer(ctx context.Context, tenant *Tenant) (*stripe.Customer, error) {
    params := &stripe.CustomerParams{
        Name:  stripe.String(tenant.LegalName),
        Email: stripe.String(tenant.BillingContact.Email),
        Description: stripe.String(fmt.Sprintf("LOS Tenant: %s", tenant.Slug)),
        Metadata: map[string]string{
            "tenant_id":     tenant.ID.String(),
            "tenant_slug":   tenant.Slug,
            "external_id":   tenant.ExternalID,
            "environment":   tenant.Environment,
        },
        Address: &stripe.AddressParams{
            Line1:      stripe.String(tenant.Address.Line1),
            Line2:      stripe.String(tenant.Address.Line2),
            City:       stripe.String(tenant.Address.City),
            State:      stripe.String(tenant.Address.StateProvince),
            PostalCode: stripe.String(tenant.Address.PostalCode),
            Country:    stripe.String(tenant.Address.CountryCode),
        },
        InvoiceSettings: &stripe.CustomerInvoiceSettingsParams{
            DefaultPaymentMethod: nil, // Set later
            CustomFields: []*stripe.CustomerInvoiceSettingsCustomFieldParams{
                {Name: stripe.String("Tenant ID"), Value: stripe.String(tenant.ExternalID)},
            },
        },
        TaxExempt: stripe.String(string(stripe.CustomerTaxExemptNone)),
    }

    return customer.New(params)
}
```

#### Update Customer

Called when tenant information changes.

```go
// UpdateStripeCustomer syncs tenant info to Stripe
func (s *BillingService) UpdateStripeCustomer(ctx context.Context, tenant *Tenant) error {
    params := &stripe.CustomerParams{
        Name:  stripe.String(tenant.LegalName),
        Email: stripe.String(tenant.BillingContact.Email),
        Metadata: map[string]string{
            "subscription_tier": tenant.SubscriptionTier,
            "updated_at":        time.Now().Format(time.RFC3339),
        },
    }

    _, err := customer.Update(tenant.StripeCustomerID, params)
    return err
}
```

### 1.3 Subscription Management

#### Create Subscription

```go
// CreateSubscription creates a new Stripe subscription
func (s *BillingService) CreateSubscription(ctx context.Context, tenant *Tenant, plan *SubscriptionPlan) (*stripe.Subscription, error) {
    params := &stripe.SubscriptionParams{
        Customer: stripe.String(tenant.StripeCustomerID),
        Items: []*stripe.SubscriptionItemsParams{
            {
                Price: stripe.String(plan.StripePriceID),
                Quantity: stripe.Int64(1),
            },
        },
        Metadata: map[string]string{
            "tenant_id":   tenant.ID.String(),
            "plan_id":     plan.ID,
            "tier":        tenant.SubscriptionTier,
        },
        PaymentBehavior:      stripe.String("default_incomplete"),
        CollectionMethod:     stripe.String(string(stripe.SubscriptionCollectionMethodChargeAutomatically)),
        ProrationBehavior:    stripe.String(string(stripe.SubscriptionProrationBehaviorCreateProrations)),
        BillingCycleAnchor:   stripe.Int64(calculateBillingAnchor(plan.BillingCycle)),
        PaymentSettings: &stripe.SubscriptionPaymentSettingsParams{
            SaveDefaultPaymentMethod: stripe.String("on_subscription"),
        },
    }

    // Add trial if applicable
    if plan.TrialDays > 0 {
        params.TrialPeriodDays = stripe.Int64(int64(plan.TrialDays))
        params.TrialSettings = &stripe.SubscriptionTrialSettingsParams{
            EndBehavior: &stripe.SubscriptionTrialSettingsEndBehaviorParams{
                MissingPaymentMethod: stripe.String("cancel"),
            },
        }
    }

    return subscription.New(params)
}
```

#### Update Subscription (Plan Change)

```go
// ChangeSubscriptionPlan handles upgrades and downgrades
func (s *BillingService) ChangeSubscriptionPlan(ctx context.Context, tenant *Tenant, newPlan *SubscriptionPlan, immediate bool) (*stripe.Subscription, error) {
    sub, err := subscription.Get(tenant.StripSubscriptionID, nil)
    if err != nil {
        return nil, err
    }

    params := &stripe.SubscriptionParams{
        Items: []*stripe.SubscriptionItemsParams{
            {
                ID:    stripe.String(sub.Items.Data[0].ID),
                Price: stripe.String(newPlan.StripePriceID),
            },
        },
        Metadata: map[string]string{
            "plan_id": newPlan.ID,
            "tier":    newPlan.Tier,
        },
    }

    if immediate {
        params.ProrationBehavior = stripe.String(string(stripe.SubscriptionProrationBehaviorAlwaysInvoice))
    } else {
        params.ProrationBehavior = stripe.String(string(stripe.SubscriptionProrationBehaviorNone))
        // Schedule change for next billing cycle
        params.BillingCycleAnchorNow = stripe.Bool(false)
    }

    return subscription.Update(tenant.StripeSubscriptionID, params)
}
```

#### Cancel Subscription

```go
// CancelSubscription handles subscription cancellation
func (s *BillingService) CancelSubscription(ctx context.Context, tenant *Tenant, immediate bool) error {
    if immediate {
        _, err := subscription.Cancel(tenant.StripeSubscriptionID, nil)
        return err
    }

    // Schedule cancellation at period end
    params := &stripe.SubscriptionParams{
        CancelAtPeriodEnd: stripe.Bool(true),
    }
    _, err := subscription.Update(tenant.StripeSubscriptionID, params)
    return err
}
```

### 1.4 Usage-Based Billing

#### Report Usage

```go
// ReportUsage records metered usage to Stripe
func (s *BillingService) ReportUsage(ctx context.Context, tenant *Tenant, usageType string, quantity int64, timestamp time.Time) error {
    sub, err := subscription.Get(tenant.StripeSubscriptionID, nil)
    if err != nil {
        return err
    }

    // Find the usage-based subscription item
    var usageItemID string
    for _, item := range sub.Items.Data {
        if item.Price.Recurring.UsageType == stripe.PriceRecurringUsageTypeMetered {
            if item.Price.Metadata["usage_type"] == usageType {
                usageItemID = item.ID
                break
            }
        }
    }

    if usageItemID == "" {
        return fmt.Errorf("no metered item found for usage type: %s", usageType)
    }

    params := &stripe.UsageRecordParams{
        SubscriptionItem: stripe.String(usageItemID),
        Quantity:         stripe.Int64(quantity),
        Timestamp:        stripe.Int64(timestamp.Unix()),
        Action:           stripe.String(string(stripe.UsageRecordActionIncrement)),
    }

    _, err = usagerecord.New(params)
    return err
}
```

#### Usage Types Configuration

```yaml
stripe_usage_types:
  additional_users:
    price_id: price_additional_users
    unit: user
    aggregation: max # Maximum users in period

  additional_loans:
    price_id: price_additional_loans
    unit: loan
    aggregation: sum # Total loans processed

  additional_storage:
    price_id: price_additional_storage
    unit: gb
    aggregation: max # Peak storage usage

  api_overage:
    price_id: price_api_overage
    unit: request
    aggregation: sum # Total requests over limit
```

### 1.5 Stripe Webhook Handling

#### Webhook Events

```go
// StripeWebhookHandler processes Stripe webhook events
func (h *WebhookHandler) HandleStripeWebhook(ctx context.Context, event stripe.Event) error {
    switch event.Type {

    // Subscription Events
    case "customer.subscription.created":
        return h.handleSubscriptionCreated(ctx, event)
    case "customer.subscription.updated":
        return h.handleSubscriptionUpdated(ctx, event)
    case "customer.subscription.deleted":
        return h.handleSubscriptionDeleted(ctx, event)
    case "customer.subscription.trial_will_end":
        return h.handleTrialWillEnd(ctx, event)
    case "customer.subscription.paused":
        return h.handleSubscriptionPaused(ctx, event)
    case "customer.subscription.resumed":
        return h.handleSubscriptionResumed(ctx, event)

    // Payment Events
    case "invoice.paid":
        return h.handleInvoicePaid(ctx, event)
    case "invoice.payment_failed":
        return h.handlePaymentFailed(ctx, event)
    case "invoice.upcoming":
        return h.handleUpcomingInvoice(ctx, event)
    case "invoice.finalized":
        return h.handleInvoiceFinalized(ctx, event)

    // Payment Method Events
    case "payment_method.attached":
        return h.handlePaymentMethodAttached(ctx, event)
    case "payment_method.detached":
        return h.handlePaymentMethodDetached(ctx, event)

    // Dispute Events
    case "charge.dispute.created":
        return h.handleDisputeCreated(ctx, event)
    case "charge.dispute.closed":
        return h.handleDisputeClosed(ctx, event)

    default:
        log.Info("Unhandled Stripe event", "type", event.Type)
        return nil
    }
}
```

#### Payment Failed Handler

```go
func (h *WebhookHandler) handlePaymentFailed(ctx context.Context, event stripe.Event) error {
    var invoice stripe.Invoice
    if err := json.Unmarshal(event.Data.Raw, &invoice); err != nil {
        return err
    }

    tenantID, err := uuid.Parse(invoice.Customer.Metadata["tenant_id"])
    if err != nil {
        return err
    }

    // Update tenant billing status
    billing := &TenantBilling{
        TenantID:               tenantID,
        SubscriptionStatus:     "past_due",
        PastDueSince:          time.Now(),
        DunningStage:          1,
    }
    if err := h.billingRepo.Update(ctx, billing); err != nil {
        return err
    }

    // Publish event for dunning workflow
    event := events.PaymentFailed{
        TenantID:     tenantID,
        InvoiceID:    invoice.ID,
        Amount:       invoice.AmountDue,
        Currency:     string(invoice.Currency),
        AttemptCount: int(invoice.AttemptCount),
        NextRetry:    time.Unix(invoice.NextPaymentAttempt, 0),
    }
    return h.eventBus.Publish(ctx, "billing.payment.failed", event)
}
```

### 1.6 Stripe Configuration

```yaml
stripe:
  api_version: "2023-10-16"

  webhooks:
    endpoint_secret: "${STRIPE_WEBHOOK_SECRET}"
    tolerance_seconds: 300

  products:
    starter:
      product_id: prod_starter
      prices:
        monthly: price_starter_monthly

    professional:
      product_id: prod_professional
      prices:
        monthly: price_professional_monthly
        annual: price_professional_annual

    enterprise:
      product_id: prod_enterprise
      prices:
        monthly: price_enterprise_monthly
        annual: price_enterprise_annual

  metered_prices:
    additional_users: price_additional_users
    additional_loans: price_additional_loans
    additional_storage: price_additional_storage
    api_overage: price_api_overage

  dunning:
    retry_schedule: [0, 1, 3, 7]
    suspend_after_days: 21
    cancel_after_days: 45
```

---

## 2. AWS APIs for Dedicated Instance Provisioning

### 2.1 Integration Overview

Enterprise customers with dedicated deployment model require dedicated AWS RDS instances.

**AWS Services Used:**
- RDS (PostgreSQL)
- VPC / Security Groups
- KMS (encryption)
- CloudWatch (monitoring)
- IAM (access control)

### 2.2 RDS Instance Provisioning

#### Create Dedicated Instance

```go
// CreateDedicatedInstance provisions a dedicated RDS instance for enterprise tenant
func (p *AWSProvisioner) CreateDedicatedInstance(ctx context.Context, tenant *Tenant, config *DedicatedInstanceConfig) (*DedicatedInstance, error) {
    rdsClient := rds.NewFromConfig(p.awsConfig)

    // Generate secure password
    masterPassword := generateSecurePassword(32)

    input := &rds.CreateDBInstanceInput{
        DBInstanceIdentifier: aws.String(fmt.Sprintf("los-%s-%s", tenant.Slug, tenant.Environment)),
        DBInstanceClass:      aws.String(config.InstanceClass),
        Engine:               aws.String("postgres"),
        EngineVersion:        aws.String("15.4"),

        // Storage
        AllocatedStorage:     aws.Int32(int32(config.StorageSizeGB)),
        StorageType:          aws.String(config.StorageType),
        StorageEncrypted:     aws.Bool(true),
        KmsKeyId:             aws.String(config.KMSKeyID),

        // Credentials
        MasterUsername:       aws.String("los_admin"),
        MasterUserPassword:   aws.String(masterPassword),

        // Network
        DBSubnetGroupName:    aws.String(config.SubnetGroupName),
        VpcSecurityGroupIds:  config.SecurityGroupIDs,
        PubliclyAccessible:   aws.Bool(false),

        // High Availability
        MultiAZ:              aws.Bool(config.MultiAZ),

        // Backup
        BackupRetentionPeriod:    aws.Int32(int32(config.BackupRetentionDays)),
        PreferredBackupWindow:    aws.String(config.BackupWindow),
        PreferredMaintenanceWindow: aws.String(config.MaintenanceWindow),

        // Monitoring
        EnablePerformanceInsights:         aws.Bool(true),
        PerformanceInsightsKMSKeyId:       aws.String(config.KMSKeyID),
        PerformanceInsightsRetentionPeriod: aws.Int32(7),
        MonitoringInterval:                aws.Int32(60),
        MonitoringRoleArn:                 aws.String(config.MonitoringRoleARN),
        EnableCloudwatchLogsExports:       []string{"postgresql", "upgrade"},

        // Authentication
        EnableIAMDatabaseAuthentication: aws.Bool(true),

        // Tagging
        Tags: []types.Tag{
            {Key: aws.String("Environment"), Value: aws.String(tenant.Environment)},
            {Key: aws.String("TenantID"), Value: aws.String(tenant.ID.String())},
            {Key: aws.String("TenantSlug"), Value: aws.String(tenant.Slug)},
            {Key: aws.String("ManagedBy"), Value: aws.String("LOS-Platform")},
            {Key: aws.String("CostCenter"), Value: aws.String(tenant.ExternalID)},
        },

        DeletionProtection: aws.Bool(true),
        CopyTagsToSnapshot: aws.Bool(true),
    }

    result, err := rdsClient.CreateDBInstance(ctx, input)
    if err != nil {
        return nil, fmt.Errorf("failed to create RDS instance: %w", err)
    }

    // Store credentials securely
    if err := p.secretsManager.StoreCredentials(ctx, tenant.ID, masterPassword); err != nil {
        return nil, err
    }

    instance := &DedicatedInstance{
        ID:               uuid.New(),
        TenantID:         tenant.ID,
        InstanceName:     *result.DBInstance.DBInstanceIdentifier,
        InstanceType:     "rds_postgresql",
        AWSRegion:        p.awsConfig.Region,
        AWSInstanceClass: config.InstanceClass,
        AWSRDSIdentifier: *result.DBInstance.DBInstanceIdentifier,
        AWSRDSArn:        *result.DBInstance.DBInstanceArn,
        StorageType:      config.StorageType,
        StorageSizeGB:    config.StorageSizeGB,
        StorageEncrypted: true,
        StorageKMSKeyID:  config.KMSKeyID,
        MultiAZ:          config.MultiAZ,
        Status:           "provisioning",
        ProvisioningStartedAt: time.Now(),
    }

    return instance, nil
}
```

#### Wait for Instance Availability

```go
// WaitForInstanceAvailable polls until instance is available
func (p *AWSProvisioner) WaitForInstanceAvailable(ctx context.Context, instanceID string) (*DedicatedInstance, error) {
    rdsClient := rds.NewFromConfig(p.awsConfig)

    waiter := rds.NewDBInstanceAvailableWaiter(rdsClient)

    input := &rds.DescribeDBInstancesInput{
        DBInstanceIdentifier: aws.String(instanceID),
    }

    maxWaitTime := 30 * time.Minute
    err := waiter.Wait(ctx, input, maxWaitTime)
    if err != nil {
        return nil, fmt.Errorf("instance failed to become available: %w", err)
    }

    // Get instance details
    result, err := rdsClient.DescribeDBInstances(ctx, input)
    if err != nil {
        return nil, err
    }

    instance := result.DBInstances[0]

    return &DedicatedInstance{
        AWSRDSEndpoint: *instance.Endpoint.Address,
        AWSRDSPort:     int(*instance.Endpoint.Port),
        Status:         "available",
        ProvisioningCompletedAt: aws.Time(time.Now()),
    }, nil
}
```

### 2.3 Instance Modification

```go
// ModifyInstance updates RDS instance configuration
func (p *AWSProvisioner) ModifyInstance(ctx context.Context, instanceID string, changes *InstanceModification) error {
    rdsClient := rds.NewFromConfig(p.awsConfig)

    input := &rds.ModifyDBInstanceInput{
        DBInstanceIdentifier: aws.String(instanceID),
        ApplyImmediately:     aws.Bool(changes.ApplyImmediately),
    }

    if changes.InstanceClass != "" {
        input.DBInstanceClass = aws.String(changes.InstanceClass)
    }
    if changes.StorageSizeGB > 0 {
        input.AllocatedStorage = aws.Int32(int32(changes.StorageSizeGB))
    }
    if changes.StorageIOPS > 0 {
        input.Iops = aws.Int32(int32(changes.StorageIOPS))
    }
    if changes.MultiAZ != nil {
        input.MultiAZ = changes.MultiAZ
    }
    if changes.BackupRetentionDays > 0 {
        input.BackupRetentionPeriod = aws.Int32(int32(changes.BackupRetentionDays))
    }

    _, err := rdsClient.ModifyDBInstance(ctx, input)
    return err
}
```

### 2.4 Instance Deletion

```go
// DeleteInstance removes the dedicated RDS instance
func (p *AWSProvisioner) DeleteInstance(ctx context.Context, instanceID string, createFinalSnapshot bool) error {
    rdsClient := rds.NewFromConfig(p.awsConfig)

    // First, disable deletion protection
    modifyInput := &rds.ModifyDBInstanceInput{
        DBInstanceIdentifier: aws.String(instanceID),
        DeletionProtection:   aws.Bool(false),
        ApplyImmediately:     aws.Bool(true),
    }
    _, err := rdsClient.ModifyDBInstance(ctx, modifyInput)
    if err != nil {
        return fmt.Errorf("failed to disable deletion protection: %w", err)
    }

    // Wait for modification to complete
    time.Sleep(30 * time.Second)

    deleteInput := &rds.DeleteDBInstanceInput{
        DBInstanceIdentifier:   aws.String(instanceID),
        SkipFinalSnapshot:      aws.Bool(!createFinalSnapshot),
        DeleteAutomatedBackups: aws.Bool(false), // Keep automated backups per retention policy
    }

    if createFinalSnapshot {
        snapshotID := fmt.Sprintf("%s-final-%d", instanceID, time.Now().Unix())
        deleteInput.FinalDBSnapshotIdentifier = aws.String(snapshotID)
    }

    _, err = rdsClient.DeleteDBInstance(ctx, deleteInput)
    return err
}
```

### 2.5 Read Replica Management

```go
// CreateReadReplica creates a read replica for the dedicated instance
func (p *AWSProvisioner) CreateReadReplica(ctx context.Context, sourceInstanceID string, replicaConfig *ReplicaConfig) error {
    rdsClient := rds.NewFromConfig(p.awsConfig)

    input := &rds.CreateDBInstanceReadReplicaInput{
        DBInstanceIdentifier:       aws.String(replicaConfig.InstanceID),
        SourceDBInstanceIdentifier: aws.String(sourceInstanceID),
        DBInstanceClass:            aws.String(replicaConfig.InstanceClass),
        AvailabilityZone:           aws.String(replicaConfig.AvailabilityZone),

        EnablePerformanceInsights:  aws.Bool(true),
        MonitoringInterval:         aws.Int32(60),
        MonitoringRoleArn:          aws.String(replicaConfig.MonitoringRoleARN),

        Tags: []types.Tag{
            {Key: aws.String("ReplicaOf"), Value: aws.String(sourceInstanceID)},
            {Key: aws.String("ManagedBy"), Value: aws.String("LOS-Platform")},
        },
    }

    _, err := rdsClient.CreateDBInstanceReadReplica(ctx, input)
    return err
}
```

### 2.6 AWS Configuration

```yaml
aws:
  region: us-east-1

  rds:
    subnet_group_name: los-dedicated-instances
    security_group_ids:
      - sg-dedicated-rds
    monitoring_role_arn: arn:aws:iam::123456789:role/rds-monitoring-role

    instance_classes:
      small: db.r6g.large
      medium: db.r6g.xlarge
      large: db.r6g.2xlarge
      xlarge: db.r6g.4xlarge

    default_config:
      engine_version: "15.4"
      storage_type: gp3
      storage_iops: 3000
      storage_throughput: 125
      backup_retention_days: 35
      backup_window: "03:00-04:00"
      maintenance_window: "Sun:04:00-Sun:05:00"
      multi_az: true
      deletion_protection: true
      performance_insights: true

  kms:
    key_alias: alias/los-dedicated-instances

  secrets_manager:
    prefix: /los/dedicated-instances/

  cloudwatch:
    log_group_prefix: /aws/rds/los-dedicated/
    alarm_sns_topic: arn:aws:sns:us-east-1:123456789:los-rds-alarms
```

---

## 3. DNS Provider Integration for Custom Domains

### 3.1 Integration Overview

The platform supports custom domain configuration with multiple DNS verification methods and automated SSL certificate provisioning.

**Supported DNS Providers:**
- AWS Route 53 (primary)
- CloudFlare
- Generic DNS (any provider via verification)

### 3.2 Route 53 Integration

#### Create Hosted Zone Record

```go
// CreateDNSRecord adds a DNS record for tenant domain
func (d *DNSManager) CreateDNSRecord(ctx context.Context, domain *TenantDomain) error {
    r53Client := route53.NewFromConfig(d.awsConfig)

    // Determine hosted zone
    hostedZoneID, err := d.getHostedZoneID(domain.DomainName)
    if err != nil {
        return err
    }

    input := &route53.ChangeResourceRecordSetsInput{
        HostedZoneId: aws.String(hostedZoneID),
        ChangeBatch: &types.ChangeBatch{
            Comment: aws.String(fmt.Sprintf("LOS tenant domain: %s", domain.TenantID)),
            Changes: []types.Change{
                {
                    Action: types.ChangeActionUpsert,
                    ResourceRecordSet: &types.ResourceRecordSet{
                        Name: aws.String(domain.DomainName),
                        Type: types.RRTypeCname,
                        TTL:  aws.Int64(300),
                        ResourceRecords: []types.ResourceRecord{
                            {Value: aws.String(d.customDomainTarget)},
                        },
                    },
                },
            },
        },
    }

    result, err := r53Client.ChangeResourceRecordSets(ctx, input)
    if err != nil {
        return err
    }

    // Wait for propagation
    return d.waitForChange(ctx, *result.ChangeInfo.Id)
}
```

#### Verify DNS Configuration

```go
// VerifyDNSConfiguration checks if DNS is properly configured
func (d *DNSManager) VerifyDNSConfiguration(ctx context.Context, domain *TenantDomain) (*DNSVerificationResult, error) {
    result := &DNSVerificationResult{
        DomainName: domain.DomainName,
        CheckedAt:  time.Now(),
    }

    // Check TXT verification record
    txtRecords, err := d.lookupTXT(fmt.Sprintf("_los-verify.%s", domain.DomainName))
    if err == nil {
        for _, txt := range txtRecords {
            if txt == domain.VerificationValue {
                result.TXTVerified = true
                break
            }
        }
    }

    // Check CNAME configuration
    cname, err := d.lookupCNAME(domain.DomainName)
    if err == nil && cname == d.customDomainTarget+"." {
        result.CNAMEConfigured = true
    }

    // Check A record (if applicable)
    aRecords, err := d.lookupA(domain.DomainName)
    if err == nil {
        for _, ip := range d.loadBalancerIPs {
            for _, a := range aRecords {
                if a == ip {
                    result.ARecordConfigured = true
                    break
                }
            }
        }
    }

    // Determine overall status
    if result.TXTVerified && (result.CNAMEConfigured || result.ARecordConfigured) {
        result.Status = "verified"
    } else if result.TXTVerified {
        result.Status = "partial"
        result.PendingSteps = append(result.PendingSteps, "Configure CNAME or A record")
    } else {
        result.Status = "pending"
        result.PendingSteps = append(result.PendingSteps, "Add TXT verification record")
    }

    return result, nil
}
```

### 3.3 CloudFlare Integration

```go
// CloudFlareDNSManager manages DNS via CloudFlare API
type CloudFlareDNSManager struct {
    client *cloudflare.API
    zoneID string
}

func (c *CloudFlareDNSManager) CreateRecord(ctx context.Context, domain *TenantDomain) error {
    record := cloudflare.DNSRecord{
        Type:    "CNAME",
        Name:    domain.DomainName,
        Content: c.customDomainTarget,
        TTL:     300,
        Proxied: cloudflare.BoolPtr(true), // Enable CloudFlare proxy
    }

    _, err := c.client.CreateDNSRecord(ctx, c.zoneID, record)
    return err
}
```

### 3.4 SSL Certificate Management

#### AWS Certificate Manager Integration

```go
// RequestCertificate requests an SSL certificate for custom domain
func (c *CertificateManager) RequestCertificate(ctx context.Context, domain *TenantDomain) (*CertificateRequest, error) {
    acmClient := acm.NewFromConfig(c.awsConfig)

    input := &acm.RequestCertificateInput{
        DomainName: aws.String(domain.DomainName),
        SubjectAlternativeNames: []string{
            domain.DomainName,
            fmt.Sprintf("www.%s", domain.DomainName),
        },
        ValidationMethod: types.ValidationMethodDns,
        Options: &types.CertificateOptions{
            CertificateTransparencyLoggingPreference: types.CertificateTransparencyLoggingPreferenceEnabled,
        },
        Tags: []types.Tag{
            {Key: aws.String("TenantID"), Value: aws.String(domain.TenantID.String())},
            {Key: aws.String("ManagedBy"), Value: aws.String("LOS-Platform")},
        },
    }

    result, err := acmClient.RequestCertificate(ctx, input)
    if err != nil {
        return nil, err
    }

    // Get validation records
    descInput := &acm.DescribeCertificateInput{
        CertificateArn: result.CertificateArn,
    }

    // Wait for validation options to be available
    time.Sleep(5 * time.Second)

    cert, err := acmClient.DescribeCertificate(ctx, descInput)
    if err != nil {
        return nil, err
    }

    var validationRecords []DNSValidationRecord
    for _, option := range cert.Certificate.DomainValidationOptions {
        if option.ResourceRecord != nil {
            validationRecords = append(validationRecords, DNSValidationRecord{
                Name:  *option.ResourceRecord.Name,
                Type:  string(option.ResourceRecord.Type),
                Value: *option.ResourceRecord.Value,
            })
        }
    }

    return &CertificateRequest{
        CertificateARN:    *result.CertificateArn,
        Status:            "pending_validation",
        ValidationRecords: validationRecords,
    }, nil
}
```

#### Certificate Renewal

```go
// MonitorCertificates checks for expiring certificates
func (c *CertificateManager) MonitorCertificates(ctx context.Context) error {
    acmClient := acm.NewFromConfig(c.awsConfig)

    input := &acm.ListCertificatesInput{
        CertificateStatuses: []types.CertificateStatus{
            types.CertificateStatusIssued,
        },
    }

    paginator := acm.NewListCertificatesPaginator(acmClient, input)

    for paginator.HasMorePages() {
        page, err := paginator.NextPage(ctx)
        if err != nil {
            return err
        }

        for _, cert := range page.CertificateSummaryList {
            // Check if expiring within 30 days
            if cert.NotAfter != nil && cert.NotAfter.Before(time.Now().AddDate(0, 0, 30)) {
                // ACM auto-renews, but we should notify
                if err := c.notifyCertificateExpiring(ctx, *cert.CertificateArn, *cert.NotAfter); err != nil {
                    log.Error("Failed to notify certificate expiring", "arn", *cert.CertificateArn, "error", err)
                }
            }
        }
    }

    return nil
}
```

### 3.5 DNS Configuration

```yaml
dns:
  providers:
    route53:
      hosted_zone_id: Z1234567890ABC

    cloudflare:
      api_token: "${CLOUDFLARE_API_TOKEN}"
      zone_id: abc123def456

  custom_domain_target: custom.loanorigination.io

  load_balancer_ips:
    - 203.0.113.10
    - 203.0.113.11

  verification:
    token_prefix: los-verify-
    token_length: 32
    max_attempts: 288  # 48 hours at 10-minute intervals
    check_interval: 10m

  ssl:
    provider: acm
    auto_renew: true
    renewal_days_before: 30
    notification_days: [30, 14, 7, 3]
```

---

## 4. Event Publishing

### 4.1 Event Bus Architecture

The platform uses an event-driven architecture with the following components:

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Multi-Tenant   │────▶│   Event Bus     │────▶│   Consumers     │
│     Core        │     │  (AWS SNS/SQS)  │     │                 │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                              │
                              ▼
                        ┌─────────────────┐
                        │  Event Store    │
                        │  (PostgreSQL)   │
                        └─────────────────┘
```

### 4.2 Event Definitions

#### Tenant Lifecycle Events

```go
// TenantCreated published when a new tenant is created
type TenantCreated struct {
    EventID        string    `json:"event_id"`
    EventType      string    `json:"event_type"`
    EventVersion   string    `json:"event_version"`
    Timestamp      time.Time `json:"timestamp"`

    TenantID       uuid.UUID `json:"tenant_id"`
    Slug           string    `json:"slug"`
    LegalName      string    `json:"legal_name"`
    Tier           string    `json:"subscription_tier"`
    DeploymentModel string   `json:"deployment_model"`
    Environment    string    `json:"environment"`

    PrimaryContact struct {
        Email string `json:"email"`
        Name  string `json:"name"`
    } `json:"primary_contact"`

    TrialInfo *struct {
        EndsAt time.Time `json:"ends_at"`
    } `json:"trial_info,omitempty"`
}

// TenantProvisioned published when provisioning completes
type TenantProvisioned struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    SchemaName   string    `json:"schema_name"`
    DatabaseHost string    `json:"database_host"`
    AdminUserID  uuid.UUID `json:"admin_user_id"`

    ProvisioningDuration time.Duration `json:"provisioning_duration_ms"`
}

// TenantSuspended published when a tenant is suspended
type TenantSuspended struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    Reason       string    `json:"reason"`
    SuspendedBy  uuid.UUID `json:"suspended_by"`
    ScheduledEnd *time.Time `json:"scheduled_end,omitempty"`

    SuspensionType string  `json:"suspension_type"` // payment, policy, security
}

// TenantReactivated published when a suspended tenant is reactivated
type TenantReactivated struct {
    EventID       string    `json:"event_id"`
    EventType     string    `json:"event_type"`
    Timestamp     time.Time `json:"timestamp"`

    TenantID      uuid.UUID `json:"tenant_id"`
    ReactivatedBy uuid.UUID `json:"reactivated_by"`
    Reason        string    `json:"reason"`

    SuspensionDuration time.Duration `json:"suspension_duration_ms"`
}

// TenantCancellationRequested published when cancellation is requested
type TenantCancellationRequested struct {
    EventID       string    `json:"event_id"`
    EventType     string    `json:"event_type"`
    Timestamp     time.Time `json:"timestamp"`

    TenantID      uuid.UUID `json:"tenant_id"`
    RequestedBy   uuid.UUID `json:"requested_by"`
    Reason        string    `json:"reason"`
    EffectiveAt   time.Time `json:"effective_at"`
    DataDeletionAt time.Time `json:"data_deletion_at"`
}

// TenantCancelled published when cancellation is finalized
type TenantCancelled struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    FinalInvoiceID string  `json:"final_invoice_id,omitempty"`

    TenantDuration time.Duration `json:"tenant_duration_ms"`
    TotalRevenue   float64       `json:"total_revenue"`
}

// TenantDataDeleted published when tenant data is permanently deleted
type TenantDataDeleted struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    DeletedItems struct {
        SchemaDropped      bool   `json:"schema_dropped"`
        DocumentsDeleted   int64  `json:"documents_deleted"`
        StorageBytesFreed  int64  `json:"storage_bytes_freed"`
    } `json:"deleted_items"`
}
```

#### Billing Events

```go
// SubscriptionCreated published when subscription is created
type SubscriptionCreated struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    PlanID       string    `json:"plan_id"`
    Tier         string    `json:"tier"`
    BillingCycle string    `json:"billing_cycle"`

    StripeSubscriptionID string `json:"stripe_subscription_id"`

    IsTrial      bool       `json:"is_trial"`
    TrialEndsAt  *time.Time `json:"trial_ends_at,omitempty"`
}

// SubscriptionChanged published when subscription plan changes
type SubscriptionChanged struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`

    PreviousPlan struct {
        ID   string `json:"id"`
        Tier string `json:"tier"`
    } `json:"previous_plan"`

    NewPlan struct {
        ID   string `json:"id"`
        Tier string `json:"tier"`
    } `json:"new_plan"`

    ChangeType   string     `json:"change_type"` // upgrade, downgrade
    EffectiveAt  time.Time  `json:"effective_at"`
    Proration    float64    `json:"proration"`
}

// PaymentSucceeded published when payment is successful
type PaymentSucceeded struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    InvoiceID    string    `json:"invoice_id"`
    Amount       float64   `json:"amount"`
    Currency     string    `json:"currency"`

    PaymentMethod struct {
        Type  string `json:"type"`
        Last4 string `json:"last4"`
    } `json:"payment_method"`
}

// PaymentFailed published when payment fails
type PaymentFailed struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    InvoiceID    string    `json:"invoice_id"`
    Amount       float64   `json:"amount"`
    Currency     string    `json:"currency"`

    FailureReason string    `json:"failure_reason"`
    AttemptCount  int       `json:"attempt_count"`
    NextRetry     *time.Time `json:"next_retry,omitempty"`
}

// TrialEnding published when trial is about to end
type TrialEnding struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    TrialEndsAt  time.Time `json:"trial_ends_at"`
    DaysRemaining int      `json:"days_remaining"`

    HasPaymentMethod bool   `json:"has_payment_method"`
}

// TrialConverted published when trial converts to paid
type TrialConverted struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    PlanID       string    `json:"plan_id"`

    TrialDuration time.Duration `json:"trial_duration_ms"`
}
```

#### Feature Events

```go
// FeatureEnabled published when a feature is enabled
type FeatureEnabled struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    FeatureCode  string    `json:"feature_code"`
    FeatureName  string    `json:"feature_name"`

    EnabledBy    uuid.UUID `json:"enabled_by"`
    Reason       string    `json:"reason"`
    IsOverride   bool      `json:"is_override"`
    ExpiresAt    *time.Time `json:"expires_at,omitempty"`

    Configuration map[string]interface{} `json:"configuration,omitempty"`
}

// FeatureDisabled published when a feature is disabled
type FeatureDisabled struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    FeatureCode  string    `json:"feature_code"`

    DisabledBy   uuid.UUID `json:"disabled_by"`
    Reason       string    `json:"reason"`
}

// FeatureLimitReached published when usage limit is reached
type FeatureLimitReached struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    FeatureCode  string    `json:"feature_code"`

    Limit        int64     `json:"limit"`
    CurrentUsage int64     `json:"current_usage"`
    Period       string    `json:"period"`

    OverageAllowed bool    `json:"overage_allowed"`
}
```

#### Domain Events

```go
// DomainVerified published when domain verification succeeds
type DomainVerified struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    DomainID     uuid.UUID `json:"domain_id"`
    DomainName   string    `json:"domain_name"`

    VerificationMethod string `json:"verification_method"`
}

// DomainActivated published when domain is fully activated
type DomainActivated struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    DomainID     uuid.UUID `json:"domain_id"`
    DomainName   string    `json:"domain_name"`
    IsPrimary    bool      `json:"is_primary"`

    SSLCertificateID string `json:"ssl_certificate_id"`
}

// DomainDeactivated published when domain is deactivated
type DomainDeactivated struct {
    EventID      string    `json:"event_id"`
    EventType    string    `json:"event_type"`
    Timestamp    time.Time `json:"timestamp"`

    TenantID     uuid.UUID `json:"tenant_id"`
    DomainID     uuid.UUID `json:"domain_id"`
    DomainName   string    `json:"domain_name"`

    Reason       string    `json:"reason"`
}
```

### 4.3 Event Publisher Implementation

```go
// EventPublisher handles publishing events to SNS
type EventPublisher struct {
    snsClient *sns.Client
    topicARN  string
    store     EventStore
}

// Publish sends an event to SNS and stores it
func (p *EventPublisher) Publish(ctx context.Context, eventType string, payload interface{}) error {
    // Generate event envelope
    event := EventEnvelope{
        EventID:      uuid.New().String(),
        EventType:    eventType,
        EventVersion: "1.0",
        Timestamp:    time.Now().UTC(),
        Source:       "multi-tenant-core",
        Payload:      payload,
    }

    // Serialize event
    eventJSON, err := json.Marshal(event)
    if err != nil {
        return fmt.Errorf("failed to marshal event: %w", err)
    }

    // Store event first (outbox pattern)
    if err := p.store.Save(ctx, &event); err != nil {
        return fmt.Errorf("failed to store event: %w", err)
    }

    // Publish to SNS
    input := &sns.PublishInput{
        TopicArn: aws.String(p.topicARN),
        Message:  aws.String(string(eventJSON)),
        MessageAttributes: map[string]types.MessageAttributeValue{
            "event_type": {
                DataType:    aws.String("String"),
                StringValue: aws.String(eventType),
            },
        },
    }

    _, err = p.snsClient.Publish(ctx, input)
    if err != nil {
        // Mark event as failed for retry
        p.store.MarkFailed(ctx, event.EventID, err.Error())
        return fmt.Errorf("failed to publish event: %w", err)
    }

    // Mark event as published
    p.store.MarkPublished(ctx, event.EventID)

    return nil
}
```

### 4.4 Event Topics Configuration

```yaml
events:
  sns:
    topic_arn: arn:aws:sns:us-east-1:123456789:los-platform-events

  topics:
    tenant_lifecycle:
      - tenant.created
      - tenant.provisioned
      - tenant.suspended
      - tenant.reactivated
      - tenant.cancellation_requested
      - tenant.cancelled
      - tenant.data_deleted

    billing:
      - subscription.created
      - subscription.changed
      - subscription.cancelled
      - payment.succeeded
      - payment.failed
      - trial.ending
      - trial.converted
      - invoice.created
      - invoice.paid

    features:
      - feature.enabled
      - feature.disabled
      - feature.limit_reached
      - feature.limit_warning

    domains:
      - domain.added
      - domain.verified
      - domain.activated
      - domain.deactivated
      - domain.ssl_expiring

    infrastructure:
      - instance.provisioning_started
      - instance.provisioning_completed
      - instance.provisioning_failed
      - instance.modified
      - instance.deleted

  consumers:
    notification_service:
      queue: los-notifications
      events:
        - tenant.created
        - tenant.suspended
        - payment.failed
        - trial.ending
        - feature.limit_warning

    analytics_service:
      queue: los-analytics
      events:
        - "*"  # All events

    audit_service:
      queue: los-audit
      events:
        - "*"  # All events

  retry:
    max_attempts: 5
    initial_delay: 1s
    max_delay: 5m
    multiplier: 2
```

---

## 5. Integration Health Monitoring

### 5.1 Health Checks

```go
// HealthChecker monitors integration health
type HealthChecker struct {
    stripe      *BillingService
    aws         *AWSProvisioner
    dns         *DNSManager
    eventBus    *EventPublisher
}

// CheckAll performs health checks on all integrations
func (h *HealthChecker) CheckAll(ctx context.Context) *HealthReport {
    report := &HealthReport{
        Timestamp: time.Now(),
        Overall:   "healthy",
    }

    // Check Stripe
    stripeHealth := h.checkStripe(ctx)
    report.Integrations = append(report.Integrations, stripeHealth)

    // Check AWS
    awsHealth := h.checkAWS(ctx)
    report.Integrations = append(report.Integrations, awsHealth)

    // Check DNS
    dnsHealth := h.checkDNS(ctx)
    report.Integrations = append(report.Integrations, dnsHealth)

    // Check Event Bus
    eventHealth := h.checkEventBus(ctx)
    report.Integrations = append(report.Integrations, eventHealth)

    // Determine overall status
    for _, integration := range report.Integrations {
        if integration.Status == "unhealthy" {
            report.Overall = "degraded"
        }
    }

    return report
}

func (h *HealthChecker) checkStripe(ctx context.Context) IntegrationHealth {
    start := time.Now()

    // Attempt to list customers (lightweight API call)
    params := &stripe.CustomerListParams{}
    params.Limit = stripe.Int64(1)

    iter := customer.List(params)
    if iter.Err() != nil {
        return IntegrationHealth{
            Name:     "stripe",
            Status:   "unhealthy",
            Latency:  time.Since(start),
            Error:    iter.Err().Error(),
        }
    }

    return IntegrationHealth{
        Name:    "stripe",
        Status:  "healthy",
        Latency: time.Since(start),
    }
}
```

### 5.2 Circuit Breaker Configuration

```yaml
circuit_breakers:
  stripe:
    failure_threshold: 5
    success_threshold: 2
    timeout: 30s
    half_open_requests: 3

  aws_rds:
    failure_threshold: 3
    success_threshold: 2
    timeout: 60s
    half_open_requests: 1

  dns:
    failure_threshold: 5
    success_threshold: 3
    timeout: 10s
    half_open_requests: 2

  sns:
    failure_threshold: 3
    success_threshold: 2
    timeout: 5s
    half_open_requests: 3
```

---

## 6. Integration Error Handling

### 6.1 Retry Policies

| Integration | Max Retries | Initial Delay | Max Delay | Backoff |
|-------------|-------------|---------------|-----------|---------|
| Stripe API | 5 | 100ms | 10s | Exponential |
| AWS RDS | 3 | 5s | 60s | Exponential |
| DNS Lookup | 10 | 1s | 5m | Linear |
| SNS Publish | 5 | 100ms | 30s | Exponential |

### 6.2 Fallback Strategies

| Integration | Fallback Strategy |
|-------------|-------------------|
| Stripe | Queue for retry, notify ops |
| AWS RDS | Use shared instance temporarily |
| DNS | Manual verification option |
| SNS | Store in outbox, async retry |
