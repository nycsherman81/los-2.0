# Module 10: Closing & Funding - Security Specification

## Overview

This document defines the security controls, fraud prevention measures, and audit requirements for the Closing & Funding module. Given the significant financial risk involved in wire transfers and loan funding, this module requires the most stringent security controls in the LOS.

**CRITICAL**: Wire fraud and closing fraud represent the highest financial risk in mortgage origination. All security controls in this document are mandatory and non-negotiable.

---

## Table of Contents

1. [Wire Fraud Prevention](#1-wire-fraud-prevention)
2. [Closing Document Security](#2-closing-document-security)
3. [Fund Disbursement Controls](#3-fund-disbursement-controls)
4. [Access Control](#4-access-control)
5. [Data Protection](#5-data-protection)
6. [Audit Requirements](#6-audit-requirements)
7. [Incident Response](#7-incident-response)

---

## 1. Wire Fraud Prevention

### 1.1 Wire Instruction Security Controls

```yaml
WireInstructionSecurity:
  Verification:
    CallbackRequired: MANDATORY
    DualVerificationRequired: MANDATORY
    MinimumVerifiers: 2
    VerifierSeparation: Different individuals required

  CallbackRules:
    - UseIndependentPhoneNumber: true
    - NeverUseNumberFromWireInstructions: true
    - DocumentCallbackDetails: true
    - RecordVerificationTimestamp: true

  ChangeDetection:
    MonitoredFields:
      - routingNumber
      - accountNumber
      - beneficiaryName
      - bankName
      - wireAmount
    AlertOnAnyChange: true
    RequireReVerificationOnChange: true

  ExpirationPolicy:
    MaxValidityDays: 5
    AutoExpireEnabled: true
    RenewalRequiresNewVerification: true
```

### 1.2 Business Email Compromise (BEC) Protection

```yaml
BECProtection:
  EmailSecurityChecks:
    - VerifySenderDomain: true
    - CheckForSpoofing: true
    - FlagFreeEmailProviders: true
    - AlertOnDomainMismatch: true

  ContentAnalysis:
    RedFlags:
      - UrgentLanguage
      - LastMinuteChanges
      - RequestToBypassVerification
      - UnusualTimingRequests
      - PressureToActQuickly

  ResponseProtocol:
    - NeverRespondToWireRequestsViaEmail
    - AlwaysVerifyViaIndependentChannel
    - DocumentAllVerificationAttempts
    - EscalateAnyRedFlags
```

### 1.3 Wire Fraud Detection Rules

```yaml
FraudDetectionRules:
  HighRiskIndicators:
    Critical:
      - RoutingNumberChange: "Block - Require manager approval + re-verification"
      - AccountNumberChange: "Block - Require manager approval + re-verification"
      - BeneficiaryNameChange: "Alert - Enhanced verification required"
      - LastMinuteChange: "Alert - Additional scrutiny required"
      - FirstTimeRecipient: "Alert - Full verification protocol"

    Warning:
      - AmountChangeGreaterThan5Percent: "Review required"
      - BankStateMismatch: "Verify with callback"
      - ContactPersonChanged: "Verify new contact"
      - RushRequest: "Enhanced scrutiny"

  AutomatedChecks:
    - ValidateRoutingNumber: true
    - CheckOFACList: true
    - VerifyBankExists: true
    - CrossReferenceKnownAccounts: true

  RiskScoring:
    Enabled: true
    FactorsWeighted:
      - RecipientHistory: 20
      - ChangeFrequency: 25
      - TimingAnomaly: 20
      - RequestSource: 15
      - AmountAnomaly: 10
      - GeographicAnomaly: 10
    ThresholdForHold: 70
    ThresholdForBlock: 85
```

### 1.4 Wire Verification Workflow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    WIRE INSTRUCTION VERIFICATION FLOW                    │
└─────────────────────────────────────────────────────────────────────────┘

┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Receive    │────▶│   Fraud      │────▶│   Primary    │
│ Instructions │     │   Check      │     │ Verification │
└──────────────┘     └──────────────┘     └──────────────┘
                            │                     │
                     ┌──────┴──────┐       ┌──────┴──────┐
                     │  Red Flags  │       │  Callback   │
                     │  Detected?  │       │  Required   │
                     └──────┬──────┘       └──────┬──────┘
                            │                     │
                     ┌──────▼──────┐       ┌──────▼──────┐
                     │   HOLD      │       │  Document   │
                     │  For Review │       │  Results    │
                     └──────┬──────┘       └──────┬──────┘
                            │                     │
                     ┌──────▼──────┐       ┌──────▼──────┐
                     │  Manager    │       │  Secondary  │
                     │  Approval   │       │ Verification│
                     └──────┬──────┘       └──────┬──────┘
                            │                     │
                            └──────────┬──────────┘
                                       │
                                ┌──────▼──────┐
                                │   Approve   │
                                │   for Use   │
                                └──────┬──────┘
                                       │
                                ┌──────▼──────┐
                                │   Execute   │
                                │   Wire      │
                                └─────────────┘
```

### 1.5 Wire Instruction Hash Verification

```sql
-- Wire instruction integrity verification using cryptographic hash
CREATE OR REPLACE FUNCTION verify_wire_instruction_integrity(
    p_instruction_id UUID
) RETURNS BOOLEAN AS $$
DECLARE
    v_stored_hash VARCHAR(64);
    v_computed_hash VARCHAR(64);
    v_instruction RECORD;
BEGIN
    SELECT
        instruction_hash,
        beneficiary_name,
        beneficiary_aba_routing,
        beneficiary_account_number,
        wire_amount,
        reference_number
    INTO v_instruction
    FROM wire_instructions
    WHERE id = p_instruction_id;

    -- Compute hash from current values
    v_computed_hash := encode(
        sha256(
            (COALESCE(v_instruction.beneficiary_name, '') ||
             COALESCE(v_instruction.beneficiary_aba_routing, '') ||
             COALESCE(v_instruction.beneficiary_account_number, '') ||
             COALESCE(v_instruction.wire_amount::TEXT, '') ||
             COALESCE(v_instruction.reference_number, ''))::bytea
        ),
        'hex'
    );

    -- Compare with stored hash
    RETURN v_instruction.instruction_hash = v_computed_hash;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

---

## 2. Closing Document Security

### 2.1 Document Access Controls

```yaml
DocumentAccessControl:
  ClosingPackage:
    ViewPermission: closing:read
    EditPermission: closing:write
    ApprovePermission: closing:manage

  SensitiveDocuments:
    Categories:
      - Note
      - DeedOfTrust
      - ClosingDisclosure
      - WireInstructions
    AdditionalControls:
      - RequireExplicitAccess: true
      - LogAllAccess: true
      - WatermarkOnView: true
      - PreventDownloadWithoutPermission: true

  DocumentRetention:
    ClosingDocuments: 7 years
    WireInstructions: 7 years
    AuditLogs: 7 years
    FundingRecords: 7 years
```

### 2.2 Document Integrity Protection

```yaml
DocumentIntegrity:
  HashingAlgorithm: SHA-256
  SignatureRequirements:
    ClosingDocuments:
      - DigitalSignatureRequired: true
      - TimestampRequired: true
      - SignerIdentityVerification: true

  TamperDetection:
    Enabled: true
    CheckOnAccess: true
    AlertOnTamper: true

  VersionControl:
    TrackAllVersions: true
    PreventUnauthorizedOverwrite: true
    MaintainAuditTrail: true
```

### 2.3 eSignature Security

```yaml
eSignatureSecurity:
  Provider: DocuSign

  AuthenticationMethods:
    Standard:
      - EmailVerification
      - AccessCode
    Enhanced:
      - KnowledgeBasedAuthentication
      - PhoneAuthentication
      - IDVerification

  SigningRequirements:
    Borrowers:
      - MinimumAuthentication: EmailVerification
      - HighValueLoans: KnowledgeBasedAuthentication
    Witnesses:
      - Authentication: EmailVerification
    Notary:
      - Authentication: IDVerification + Certificate

  CertificateManagement:
    StorageLocation: HSM
    Rotation: Annual
    BackupRequired: true
```

### 2.4 Note Security (eNote/Paper)

```yaml
NoteSecurity:
  PaperNote:
    Storage:
      - SecureVault: Required
      - DualControl: Required for access
      - ChainOfCustody: Documented
    Transfer:
      - BaileeLetterRequired: true
      - InsuredShipping: true
      - TrackingRequired: true

  eNote:
    Registry: MERS eRegistry
    Storage: UETA-compliant eVault
    Controls:
      - AuthoritativeControl: Single controller
      - TransferProtocol: Secure electronic transfer
      - TamperEvident: Sealed with hash
    Compliance:
      - UETACompliant: true
      - ESIGNActCompliant: true
```

---

## 3. Fund Disbursement Controls

### 3.1 Funding Authorization Controls

```yaml
FundingAuthorizationControls:
  ApprovalHierarchy:
    Tier1:
      MaxAmount: 500000
      RequiredApprovers: 1
      MinimumRole: FundingCoordinator

    Tier2:
      MaxAmount: 1000000
      RequiredApprovers: 1
      MinimumRole: SeniorFunder
      ManagerReview: Required

    Tier3:
      MaxAmount: 2000000
      RequiredApprovers: 2
      MinimumRole: FundingManager
      VPReview: Required

    Tier4:
      MaxAmount: Unlimited
      RequiredApprovers: 2
      MinimumRole: VP
      SVPReview: Required

  ConditionVerification:
    AllConditionsMustBeSatisfied: true
    VerificationTimestamp: Required
    VerifierIdentity: Logged

  FundingChecklist:
    MandatoryItems:
      - ClosingConfirmed
      - AllDocumentsExecuted
      - WireInstructionsVerified
      - TitleClear
      - InsuranceVerified
      - ComplianceCleared
    AllItemsMustBeChecked: true
```

### 3.2 Wire Transfer Authorization

```yaml
WireTransferAuthorization:
  DualControl:
    Required: true
    Initiator: Cannot be approver
    Approver: Must be different individual

  AmountLimits:
    SingleWireLimit: 5000000
    DailyLimit: 25000000
    RequireOverrideAboveLimit: true
    OverrideAuthority: SVP or above

  TimingControls:
    CutoffTime: "14:00 local"
    AfterHoursWire: Requires VP approval
    WeekendWire: Prohibited without CEO approval

  SystemIntegration:
    TreasurySystem: Direct API
    DualApprovalInSystem: Required
    AuditTrailInSystem: Required
```

### 3.3 Reconciliation Controls

```yaml
ReconciliationControls:
  DailyReconciliation:
    Required: true
    Items:
      - WiresSentVsConfirmed
      - FundingRequestsVsActual
      - WarehouseAdvancesVsPayoffs

  VarianceHandling:
    AlertThreshold: 0.01
    InvestigationRequired: Any variance
    ResolutionDeadline: 24 hours
    EscalationPath:
      - FundingManager
      - Controller
      - CFO

  MonthEndControls:
    BankReconciliation: Required
    WarehouseReconciliation: Required
    InvestorReconciliation: Required
    IndependentReview: Required
```

---

## 4. Access Control

### 4.1 Role-Based Access Control (RBAC)

```yaml
ClosingFundingRoles:
  ClosingCoordinator:
    Permissions:
      - closing:read
      - closing:write
      - title:read
      - title:write
    Restrictions:
      - Cannot approve CTC
      - Cannot approve funding
      - Cannot execute wire

  Closer:
    Permissions:
      - closing:read
      - closing:write
      - closing:manage
      - title:read
      - title:write
      - wire:read
    Restrictions:
      - Cannot approve funding
      - Cannot execute wire above Tier1

  FundingCoordinator:
    Permissions:
      - funding:read
      - funding:write
      - wire:read
      - wire:write
      - wire:verify
    Restrictions:
      - Cannot approve funding
      - Cannot execute wire above Tier1

  FundingManager:
    Permissions:
      - funding:read
      - funding:write
      - funding:approve
      - wire:read
      - wire:write
      - wire:verify
      - wire:approve
    Restrictions:
      - Wire approval limited to Tier2

  VP_Funding:
    Permissions:
      - funding:*
      - wire:*
      - closing:*
    Restrictions:
      - Wire approval limited to Tier3

  QCReviewer:
    Permissions:
      - qc:read
      - qc:write
      - closing:read
      - funding:read
    Restrictions:
      - Read-only access to closing/funding

  InvestorDeliverySpecialist:
    Permissions:
      - delivery:read
      - delivery:write
      - closing:read
      - qc:read
    Restrictions:
      - No wire access
      - No funding approval
```

### 4.2 Segregation of Duties

```yaml
SegregationOfDuties:
  MandatorySegreagation:
    - Rule: WireInitiatorCannotApprove
      Description: Person initiating wire cannot approve it
      Enforcement: SystemEnforced

    - Rule: FundingRequestorCannotApprove
      Description: Person creating funding request cannot approve it
      Enforcement: SystemEnforced

    - Rule: QCReviewerCannotBeOriginator
      Description: QC reviewer cannot have touched loan during origination
      Enforcement: SystemEnforced

    - Rule: WireVerifiersMustBeDifferent
      Description: Primary and secondary verifiers must be different
      Enforcement: SystemEnforced

  ConflictPrevention:
    DetectConflicts: true
    AlertOnConflict: true
    BlockConflictingActions: true
```

### 4.3 Elevated Access Controls

```yaml
ElevatedAccessControls:
  WireInstructionAccess:
    FullAccountNumberView:
      RequiresJustification: true
      TimeLimit: 15 minutes
      AuditLogged: true

  FundingApproval:
    HighValueLoans:
      AdditionalApproval: Required
      Threshold: 1000000

  EmergencyAccess:
    BreakGlass: Available
    RequiresApproval: SecurityTeam
    TimeLimit: 2 hours
    FullAuditTrail: true
    PostIncidentReview: Required
```

---

## 5. Data Protection

### 5.1 Encryption Requirements

```yaml
EncryptionRequirements:
  AtRest:
    Algorithm: AES-256
    KeyManagement: AWS KMS
    SensitiveFields:
      - wire_instructions.beneficiary_account_number
      - wire_instructions.beneficiary_aba_routing
      - funding_confirmations.fed_reference_number

  InTransit:
    Protocol: TLS 1.3
    CertificateRequirement: Valid CA-signed

  ApplicationLevel:
    WireInstructions:
      AccountNumber: Encrypted + Masked in UI
      RoutingNumber: Encrypted + Masked in UI
    FundingData:
      BankAccountNumbers: Encrypted
      ConfirmationNumbers: Encrypted
```

### 5.2 Data Masking

```yaml
DataMasking:
  WireInstructions:
    AccountNumber:
      DisplayFormat: "****{last4}"
      FullAccessRole: wire:view_full_account
      AuditOnFullView: true

    RoutingNumber:
      DisplayFormat: "***{last4}"
      FullAccessRole: wire:view_full_routing
      AuditOnFullView: true

  FundingConfirmations:
    FedReference:
      DisplayFormat: "{first6}****{last4}"
      FullAccessRole: funding:view_full_reference
```

### 5.3 Data Retention and Disposal

```yaml
DataRetention:
  RetentionPeriods:
    ClosingPackages: 7 years
    WireInstructions: 7 years
    WireTransfers: 7 years
    FundingRecords: 7 years
    QCReviews: 7 years
    InvestorDelivery: 7 years
    AuditLogs: 7 years

  DisposalRequirements:
    Method: Secure deletion
    Verification: Required
    Certificate: Generated
    AuditTrail: Maintained 3 years post-disposal
```

---

## 6. Audit Requirements

### 6.1 Comprehensive Audit Logging

```yaml
AuditLogging:
  MandatoryEvents:
    WireInstructions:
      - Created
      - Viewed
      - Modified
      - Verified
      - Approved
      - Rejected
      - Expired
      - AccountNumberViewed

    WireTransfers:
      - Initiated
      - Sent
      - Completed
      - Failed
      - Reversed
      - Reconciled

    Funding:
      - RequestCreated
      - RequestSubmitted
      - RequestApproved
      - FundingExecuted
      - FundingConfirmed
      - VarianceDetected

    ClosingPackage:
      - Created
      - CTCRequested
      - CTCApproved
      - ClosingScheduled
      - ClosingCompleted
      - DocumentsGenerated

    QCReview:
      - ReviewCreated
      - FindingAdded
      - FindingResolved
      - ReviewCompleted
      - EscalationTriggered

  AuditLogSchema:
    RequiredFields:
      - eventId: UUID
      - eventType: String
      - timestamp: ISO8601
      - tenantId: UUID
      - entityType: String
      - entityId: UUID
      - actorId: UUID
      - actorType: Enum
      - actorIP: IPAddress
      - action: String
      - result: Enum
      - previousState: JSON
      - newState: JSON
      - securityFlags: Array
```

### 6.2 Audit Log Protection

```yaml
AuditLogProtection:
  Immutability:
    Enabled: true
    PreventDelete: true
    PreventModify: true

  Storage:
    Primary: PostgreSQL with RULE restrictions
    Secondary: AWS CloudWatch Logs
    Archive: S3 Glacier (after 1 year)

  AccessControl:
    ReadAccess: audit:read
    NoWriteAccess: true (system only)
    ExportAccess: audit:export

  IntegrityVerification:
    Enabled: true
    Method: Merkle tree hash chain
    VerificationSchedule: Daily
    AlertOnTamper: Immediate
```

### 6.3 Regulatory Reporting

```yaml
RegulatoryReporting:
  WireTransferReporting:
    CTRThreshold: 10000
    SARTriggers:
      - UnusualWirePatterns
      - SuspectedFraud
      - StructuringAttempts
    ReportingDeadline: 30 days

  FundingReporting:
    WarehouseReporting: Daily
    InvestorReporting: Per commitment
    HMDAReporting: Annual

  AuditRequirements:
    InternalAudit: Quarterly
    ExternalAudit: Annual
    SOC2Compliance: Required
    PenetrationTesting: Annual
```

### 6.4 Audit Trail Queries

```sql
-- View wire instruction audit trail
CREATE VIEW vw_wire_instruction_audit AS
SELECT
    al.event_id,
    al.occurred_at,
    al.event_type,
    al.action,
    al.result,
    al.actor_id,
    u.email as actor_email,
    al.actor_ip,
    al.entity_id as wire_instruction_id,
    wi.instruction_number,
    wi.wire_amount,
    al.changes,
    al.security_flags
FROM closing_funding_audit_log al
LEFT JOIN users u ON al.actor_id = u.id
LEFT JOIN wire_instructions wi ON al.entity_id = wi.id
WHERE al.entity_type = 'wire_instruction'
ORDER BY al.occurred_at DESC;

-- Security incident query
CREATE VIEW vw_security_incidents AS
SELECT
    al.event_id,
    al.occurred_at,
    al.event_type,
    al.entity_type,
    al.entity_id,
    al.actor_id,
    al.actor_ip,
    al.security_flags,
    al.result,
    al.result_reason
FROM closing_funding_audit_log al
WHERE al.security_flags IS NOT NULL
   OR al.result = 'blocked'
   OR al.event_category = 'fraud_alert'
ORDER BY al.occurred_at DESC;
```

---

## 7. Incident Response

### 7.1 Wire Fraud Incident Response

```yaml
WireFraudIncidentResponse:
  ImmediateActions:
    TimeframeMinutes: 15
    Steps:
      1. STOP all pending wires to affected beneficiary
      2. Notify Security Team
      3. Preserve all evidence (emails, logs, communications)
      4. Initiate callback to known contacts
      5. Document timeline of events

  EscalationPath:
    Level1:
      Trigger: Suspected fraud
      Notify:
        - FundingManager
        - SecurityTeam
      TimeframeMinutes: 15

    Level2:
      Trigger: Confirmed fraud attempt
      Notify:
        - VP_Funding
        - CIO
        - LegalTeam
      TimeframeMinutes: 30

    Level3:
      Trigger: Successful fraudulent wire
      Notify:
        - CEO
        - CFO
        - GeneralCounsel
        - BoardIfMaterial
      TimeframeMinutes: 60

  RecoveryActions:
    WireRecall:
      InitiateImmediately: true
      ContactReceivingBank: true
      FileReport: true

    LawEnforcement:
      FBIIC3Report: Required
      LocalLawEnforcement: As appropriate

    Insurance:
      NotifyCyberInsurance: Within 24 hours
      DocumentAllLosses: Required

  PostIncidentReview:
    RootCauseAnalysis: Required
    ProcessImprovements: Documented
    TrainingUpdates: As needed
    PolicyReview: Required
```

### 7.2 Funding Error Response

```yaml
FundingErrorResponse:
  IncorrectAmount:
    Detection: Automated reconciliation
    Actions:
      1. Identify variance
      2. Determine cause
      3. Initiate correction
      4. Document resolution
    TimeframeHours: 24

  DuplicateFunding:
    Prevention: Idempotency controls
    Detection: Daily reconciliation
    Recovery: Wire recall procedure
    EscalationRequired: Yes

  FailedWire:
    Notification: Immediate
    Investigation: Required
    Retry: With approval
    Documentation: Complete audit trail
```

### 7.3 Security Incident Classification

```yaml
IncidentClassification:
  Severity1_Critical:
    Definition: Active fraud, successful unauthorized access, data breach
    Examples:
      - Successful wire fraud
      - Unauthorized fund transfer
      - Closing document theft
    ResponseTime: Immediate
    Notification: Executive team

  Severity2_High:
    Definition: Attempted fraud, suspicious activity, policy violation
    Examples:
      - Attempted wire fraud blocked
      - Unauthorized access attempt
      - Verification bypass attempt
    ResponseTime: 1 hour
    Notification: Security team + Management

  Severity3_Medium:
    Definition: Anomalous activity, minor policy deviation
    Examples:
      - Unusual wire pattern
      - Failed verification attempts
      - Minor process deviation
    ResponseTime: 4 hours
    Notification: Security team

  Severity4_Low:
    Definition: Informational, process improvement opportunity
    Examples:
      - Verification reminder
      - Training opportunity identified
    ResponseTime: 24 hours
    Notification: Team lead
```

### 7.4 Business Continuity

```yaml
BusinessContinuity:
  FundingOperations:
    RPO: 0 (no data loss)
    RTO: 4 hours
    BackupProcedures:
      - Manual wire processing capability
      - Backup treasury contacts
      - Alternative funding sources

  DocumentStorage:
    RPO: 15 minutes
    RTO: 1 hour
    BackupLocation: Cross-region replication

  DisasterRecovery:
    TestingFrequency: Quarterly
    FailoverTime: 2 hours
    DataReplication: Real-time
```

---

## Appendix A: Security Checklist

### Pre-Funding Security Checklist

```markdown
## Wire Instruction Verification
- [ ] Wire instructions received from verified source
- [ ] Phone callback completed using independent number
- [ ] All wire details verbally confirmed
- [ ] Primary verification documented with timestamp
- [ ] Secondary verification completed by different person
- [ ] No red flags identified (or red flags addressed)
- [ ] Wire instructions not expired
- [ ] Amount matches funding request
- [ ] Beneficiary information verified
- [ ] Routing number validated

## Funding Authorization
- [ ] All funding conditions satisfied
- [ ] Closing confirmed complete
- [ ] All documents executed and reviewed
- [ ] Compliance audit passed
- [ ] Wire instructions approved
- [ ] Funding amount verified
- [ ] Appropriate approval obtained for amount tier
- [ ] Treasury availability confirmed

## Document Security
- [ ] All closing documents in system
- [ ] Document integrity verified
- [ ] eSignatures validated
- [ ] Recording instructions prepared
- [ ] Note secured appropriately
```

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
