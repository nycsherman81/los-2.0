# Module 04: Credit & Verification Services - Security Specification

## Document Control
- **Version**: 1.0.0
- **Last Updated**: 2025-01-15
- **Author**: Senior Software Architect
- **Status**: Draft
- **Classification**: Confidential - Security Sensitive

---

## Table of Contents
1. [Overview](#overview)
2. [Regulatory Compliance](#regulatory-compliance)
3. [FCRA Compliance Requirements](#fcra-compliance-requirements)
4. [Data Classification and Protection](#data-classification-and-protection)
5. [SSN Protection](#ssn-protection)
6. [Permissible Purpose Documentation](#permissible-purpose-documentation)
7. [Adverse Action Requirements](#adverse-action-requirements)
8. [Audit Logging](#audit-logging)
9. [Data Retention and Disposal](#data-retention-and-disposal)
10. [Access Controls](#access-controls)
11. [Encryption Standards](#encryption-standards)
12. [Incident Response](#incident-response)

---

## Overview

The Credit & Verification Services module handles the most sensitive consumer financial data in the Loan Origination System. This document defines the security controls, compliance requirements, and data protection measures required to protect consumer information and ensure regulatory compliance.

### Security Objectives
1. **Confidentiality**: Protect sensitive consumer data from unauthorized disclosure
2. **Integrity**: Ensure credit data is accurate and unaltered
3. **Availability**: Maintain access to credit services for authorized users
4. **Accountability**: Track all access and actions on credit data
5. **Compliance**: Meet all regulatory requirements (FCRA, ECOA, GLBA, CCPA)

### Threat Model

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              THREAT LANDSCAPE                                    │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│  EXTERNAL THREATS                    INTERNAL THREATS                           │
│  ─────────────────                   ─────────────────                          │
│  • Unauthorized credit pulls         • Excessive data access                    │
│  • Identity theft/SSN theft          • Unauthorized exports                     │
│  • Data exfiltration                 • Privilege abuse                          │
│  • Man-in-the-middle attacks         • Accidental disclosure                    │
│  • API abuse/injection               • Policy violations                        │
│  • Credential compromise             • Insider threat                           │
│                                                                                  │
│  COMPLIANCE RISKS                    OPERATIONAL RISKS                          │
│  ─────────────────                   ─────────────────                          │
│  • FCRA violations                   • Audit trail gaps                         │
│  • Permissible purpose failures      • Retention violations                     │
│  • Adverse action failures           • Key management failures                  │
│  • Consumer rights violations        • Backup/recovery failures                 │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## Regulatory Compliance

### Applicable Regulations

| Regulation | Full Name | Key Requirements |
|------------|-----------|------------------|
| **FCRA** | Fair Credit Reporting Act | Permissible purpose, accuracy, consumer rights |
| **ECOA** | Equal Credit Opportunity Act | Non-discrimination, adverse action notices |
| **GLBA** | Gramm-Leach-Bliley Act | Privacy notices, safeguards |
| **CCPA/CPRA** | California Consumer Privacy Act | Consumer rights, data protection |
| **TILA** | Truth in Lending Act | Disclosure requirements |
| **RESPA** | Real Estate Settlement Procedures Act | Disclosure, anti-kickback |
| **FACTA** | Fair and Accurate Credit Transactions Act | Identity theft protection, disposal |

### Compliance Matrix

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         COMPLIANCE REQUIREMENTS MATRIX                           │
├──────────────────────┬────────┬────────┬────────┬────────┬────────┬────────────┤
│ Requirement          │ FCRA   │ ECOA   │ GLBA   │ CCPA   │ FACTA  │ Module     │
├──────────────────────┼────────┼────────┼────────┼────────┼────────┼────────────┤
│ Permissible Purpose  │   ●    │        │        │        │        │ Enforced   │
│ Consumer Consent     │   ●    │        │   ●    │   ●    │        │ Enforced   │
│ Data Accuracy        │   ●    │   ●    │        │        │        │ Enforced   │
│ Access Logging       │   ●    │        │   ●    │        │        │ Enforced   │
│ Adverse Action       │   ●    │   ●    │        │        │        │ Enforced   │
│ Dispute Resolution   │   ●    │        │        │        │        │ Supported  │
│ Data Minimization    │        │        │   ●    │   ●    │        │ Enforced   │
│ Encryption           │        │        │   ●    │        │        │ Enforced   │
│ Disposal             │   ●    │        │        │        │   ●    │ Enforced   │
│ Identity Protection  │        │        │        │        │   ●    │ Enforced   │
│ Breach Notification  │        │        │        │   ●    │        │ Supported  │
│ Consumer Access      │        │        │        │   ●    │        │ Supported  │
└──────────────────────┴────────┴────────┴────────┴────────┴────────┴────────────┘
Legend: ● = Required by regulation
```

---

## FCRA Compliance Requirements

### Permissible Purpose Enforcement

**Section 604 Requirements:**
Under FCRA Section 604, credit reports may only be obtained for specific permissible purposes.

```python
class PermissiblePurposeValidator:
    """
    Validates and enforces FCRA permissible purpose requirements.
    """

    PERMISSIBLE_PURPOSES = {
        'PP01': {
            'code': '604(a)(2)',
            'description': 'Written instructions of the consumer',
            'requires_authorization': True,
            'authorization_type': 'WRITTEN'
        },
        'PP02': {
            'code': '604(a)(3)(A)',
            'description': 'Credit transaction involving the consumer',
            'requires_authorization': True,
            'authorization_type': 'WRITTEN'
        },
        'PP03': {
            'code': '604(a)(3)(A)',
            'description': 'Review or collection of an account',
            'requires_authorization': False,  # Existing customer
            'authorization_type': None
        },
        'PP04': {
            'code': '604(a)(3)(B)',
            'description': 'Employment purposes',
            'requires_authorization': True,
            'authorization_type': 'SEPARATE_EMPLOYMENT_CONSENT'
        },
        'PP05': {
            'code': '604(a)(3)(C)',
            'description': 'Insurance underwriting',
            'requires_authorization': True,
            'authorization_type': 'WRITTEN'
        },
        'PP06': {
            'code': '604(a)(3)(D)',
            'description': 'Government license/benefit determination',
            'requires_authorization': False,
            'authorization_type': None
        },
        'PP07': {
            'code': '604(a)(3)(F)(i)',
            'description': 'Legitimate business need in transaction initiated by consumer',
            'requires_authorization': True,
            'authorization_type': 'WRITTEN'
        }
    }

    def validate(self, purpose_code: str, authorization: Optional[Authorization]) -> ValidationResult:
        """
        Validates permissible purpose and authorization.
        """
        if purpose_code not in self.PERMISSIBLE_PURPOSES:
            return ValidationResult(
                valid=False,
                error="Invalid permissible purpose code"
            )

        purpose = self.PERMISSIBLE_PURPOSES[purpose_code]

        if purpose['requires_authorization']:
            if not authorization:
                return ValidationResult(
                    valid=False,
                    error=f"Authorization required for purpose {purpose_code}"
                )

            auth_result = self._validate_authorization(authorization, purpose)
            if not auth_result.valid:
                return auth_result

        return ValidationResult(valid=True, purpose=purpose)

    def _validate_authorization(
        self,
        authorization: Authorization,
        purpose: dict
    ) -> ValidationResult:
        """
        Validates authorization meets FCRA requirements.
        """
        # Check authorization type matches purpose
        if purpose['authorization_type'] == 'SEPARATE_EMPLOYMENT_CONSENT':
            if not authorization.is_separate_employment_consent:
                return ValidationResult(
                    valid=False,
                    error="Employment purposes require separate standalone consent"
                )

        # Check authorization is not expired (90 days max per company policy)
        if authorization.age_days > 90:
            return ValidationResult(
                valid=False,
                error="Authorization expired (> 90 days old)"
            )

        # Check authorization has required elements
        required_elements = [
            'consumer_name',
            'consumer_signature',
            'signature_date',
            'purpose_statement'
        ]
        for element in required_elements:
            if not getattr(authorization, element, None):
                return ValidationResult(
                    valid=False,
                    error=f"Authorization missing required element: {element}"
                )

        # Check electronic signature compliance (E-SIGN Act)
        if authorization.signature_type == 'ELECTRONIC':
            esign_result = self._validate_esign_compliance(authorization)
            if not esign_result.valid:
                return esign_result

        return ValidationResult(valid=True)
```

### Consumer Rights (Section 609)

**Required Capabilities:**

| Right | FCRA Section | System Support |
|-------|--------------|----------------|
| Free annual report | 612 | N/A (CRA responsibility) |
| Disclosure of file | 609(a) | Export capability |
| Source disclosure | 609(a)(2) | Tracked in audit log |
| Credit score disclosure | 609(f) | Score factors stored |
| Adverse action notice | 615 | Automated generation |
| Dispute rights | 611 | Dispute tracking |

### Accuracy Requirements (Section 607)

```python
class CreditDataAccuracyValidator:
    """
    Validates credit data accuracy per FCRA Section 607.
    """

    def validate_report_data(self, report: CreditReport) -> AccuracyValidation:
        """
        Validates credit report data for obvious errors.
        """
        issues = []

        # Check for impossible values
        for score in report.scores:
            if score.value < 300 or score.value > 850:
                issues.append(AccuracyIssue(
                    field='credit_score',
                    issue='Score outside valid range (300-850)',
                    severity='CRITICAL'
                ))

        # Check for future dates
        for tradeline in report.tradelines:
            if tradeline.date_opened > date.today():
                issues.append(AccuracyIssue(
                    field='tradeline.date_opened',
                    issue='Future date detected',
                    severity='HIGH'
                ))

        # Check for deceased indicator with active tradelines
        if report.has_deceased_indicator:
            active_tradelines = [t for t in report.tradelines if t.is_open]
            if active_tradelines:
                issues.append(AccuracyIssue(
                    field='deceased_indicator',
                    issue='Deceased indicator with active accounts',
                    severity='CRITICAL'
                ))

        # Check for SSN consistency
        if report.borrower_ssn_hash != self._hash_ssn(report.borrower_ssn_encrypted):
            issues.append(AccuracyIssue(
                field='ssn',
                issue='SSN hash mismatch - possible data corruption',
                severity='CRITICAL'
            ))

        return AccuracyValidation(
            valid=len([i for i in issues if i.severity == 'CRITICAL']) == 0,
            issues=issues
        )
```

---

## Data Classification and Protection

### Data Classification Levels

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           DATA CLASSIFICATION MATRIX                             │
├─────────────────────┬──────────────────────────────────────────────────────────┤
│                     │                    CLASSIFICATION LEVEL                    │
│ Data Element        ├──────────────┬───────────────┬──────────────┬────────────┤
│                     │ PII-CRITICAL │ PII-SENSITIVE │ PII-STANDARD │  INTERNAL  │
├─────────────────────┼──────────────┼───────────────┼──────────────┼────────────┤
│ SSN                 │      ●       │               │              │            │
│ Full Credit XML     │      ●       │               │              │            │
│ Account Numbers     │      ●       │               │              │            │
│ Tax Transcripts     │      ●       │               │              │            │
│ Date of Birth       │              │       ●       │              │            │
│ Name                │              │       ●       │              │            │
│ Address             │              │       ●       │              │            │
│ Employer Info       │              │       ●       │              │            │
│ Income Amount       │              │       ●       │              │            │
│ Credit Score        │              │       ●       │              │            │
│ Loan Amount         │              │               │      ●       │            │
│ Property Address    │              │               │      ●       │            │
│ Request Timestamps  │              │               │              │     ●      │
│ Status Codes        │              │               │              │     ●      │
└─────────────────────┴──────────────┴───────────────┴──────────────┴────────────┘
```

### Protection Requirements by Classification

| Classification | Encryption at Rest | Encryption in Transit | Access Logging | Masking in Logs | Retention |
|----------------|-------------------|----------------------|----------------|-----------------|-----------|
| PII-CRITICAL | AES-256-GCM | TLS 1.3 | All access | Full masking | Per FCRA |
| PII-SENSITIVE | AES-256-GCM | TLS 1.2+ | All access | Partial masking | 7 years |
| PII-STANDARD | AES-256-GCM | TLS 1.2+ | Writes only | None | 7 years |
| INTERNAL | At rest encryption | TLS 1.2+ | None | None | Per policy |

### Data Protection Implementation

```python
class DataProtectionService:
    """
    Implements data protection controls per classification.
    """

    def __init__(self, key_service: KeyManagementService):
        self.key_service = key_service
        self.classifications = {
            'PII_CRITICAL': PIICriticalHandler(key_service),
            'PII_SENSITIVE': PIISensitiveHandler(key_service),
            'PII_STANDARD': PIIStandardHandler(key_service),
            'INTERNAL': InternalHandler()
        }

    def protect_field(
        self,
        field_name: str,
        value: Any,
        classification: str,
        context: ProtectionContext
    ) -> ProtectedValue:
        """
        Applies protection controls based on classification.
        """
        handler = self.classifications.get(classification)
        if not handler:
            raise ValueError(f"Unknown classification: {classification}")

        protected = handler.protect(value, context)

        # Log the protection action for critical data
        if classification == 'PII_CRITICAL':
            self._log_protection_action(field_name, context)

        return protected

    def reveal_field(
        self,
        field_name: str,
        protected_value: ProtectedValue,
        classification: str,
        context: AccessContext
    ) -> Any:
        """
        Reveals protected data with access controls.
        """
        # Validate access authorization
        if classification in ['PII_CRITICAL', 'PII_SENSITIVE']:
            if not self._validate_access(context, classification):
                raise UnauthorizedAccessError(
                    f"Unauthorized access to {classification} data"
                )

        handler = self.classifications.get(classification)
        value = handler.reveal(protected_value, context)

        # Log the access for audit
        self._log_access(field_name, classification, context)

        return value

    def _validate_access(
        self,
        context: AccessContext,
        classification: str
    ) -> bool:
        """
        Validates user has permission to access classified data.
        """
        required_permissions = {
            'PII_CRITICAL': ['credit:read:pii_critical'],
            'PII_SENSITIVE': ['credit:read:pii_sensitive', 'credit:read:pii_critical']
        }

        required = required_permissions.get(classification, [])
        return any(p in context.user_permissions for p in required)
```

---

## SSN Protection

### SSN Handling Requirements

```python
class SSNProtectionService:
    """
    Comprehensive SSN protection service.
    """

    def __init__(self, key_service: KeyManagementService):
        self.key_service = key_service
        self.encryption_algorithm = 'AES-256-GCM'
        self.hash_algorithm = 'SHA-256'

    def store_ssn(self, ssn: str, tenant_id: str) -> SSNStorageResult:
        """
        Securely stores SSN with encryption and hashing.
        """
        # Validate SSN format
        if not self._validate_ssn_format(ssn):
            raise InvalidSSNError("SSN format validation failed")

        # Get tenant-specific encryption key
        dek = self.key_service.get_ssn_key(tenant_id)

        # Generate unique IV
        iv = os.urandom(12)

        # Encrypt SSN
        cipher = Cipher(
            algorithms.AES(dek),
            modes.GCM(iv),
            backend=default_backend()
        )
        encryptor = cipher.encryptor()
        encrypted = encryptor.update(ssn.encode()) + encryptor.finalize()

        # Create hash for lookups (one-way)
        ssn_hash = hashlib.sha256(
            (ssn + tenant_id).encode()  # Tenant-specific hash
        ).hexdigest()

        return SSNStorageResult(
            encrypted_ssn=iv + encrypted + encryptor.tag,  # IV + ciphertext + tag
            ssn_hash=ssn_hash,
            last_four=ssn[-4:]  # For display purposes
        )

    def retrieve_ssn(
        self,
        encrypted_ssn: bytes,
        tenant_id: str,
        access_context: AccessContext
    ) -> str:
        """
        Retrieves and decrypts SSN with access validation.
        """
        # Validate access
        if not self._validate_ssn_access(access_context):
            self._log_unauthorized_access(access_context)
            raise UnauthorizedSSNAccessError(
                "User not authorized to view full SSN"
            )

        # Get decryption key
        dek = self.key_service.get_ssn_key(tenant_id)

        # Extract IV, ciphertext, and tag
        iv = encrypted_ssn[:12]
        tag = encrypted_ssn[-16:]
        ciphertext = encrypted_ssn[12:-16]

        # Decrypt
        cipher = Cipher(
            algorithms.AES(dek),
            modes.GCM(iv, tag),
            backend=default_backend()
        )
        decryptor = cipher.decryptor()
        ssn = decryptor.update(ciphertext) + decryptor.finalize()

        # Log successful access
        self._log_ssn_access(access_context)

        return ssn.decode()

    def mask_ssn(self, ssn: str, mask_level: str = 'STANDARD') -> str:
        """
        Masks SSN for display based on mask level.
        """
        mask_patterns = {
            'FULL': 'XXX-XX-XXXX',           # No digits shown
            'STANDARD': f'XXX-XX-{ssn[-4:]}',  # Last 4 shown
            'PARTIAL': f'{ssn[0]}XX-XX-{ssn[-4:]}',  # First and last 4
            'NONE': ssn                       # Full SSN (requires authorization)
        }
        return mask_patterns.get(mask_level, mask_patterns['STANDARD'])

    def _validate_ssn_access(self, context: AccessContext) -> bool:
        """
        Validates user has permission to view full SSN.
        """
        # Must have explicit SSN viewing permission
        if 'credit:view:ssn' not in context.user_permissions:
            return False

        # Must have valid business justification
        if not context.business_justification:
            return False

        # Must not be blocked
        if context.user_id in self._get_blocked_users():
            return False

        return True

    def _log_ssn_access(self, context: AccessContext):
        """
        Logs SSN access for FCRA compliance.
        """
        audit_log.info(
            "SSN_ACCESS",
            user_id=context.user_id,
            loan_id=context.loan_id,
            borrower_id=context.borrower_id,
            justification=context.business_justification,
            timestamp=datetime.utcnow().isoformat(),
            ip_address=context.ip_address,
            session_id=context.session_id
        )
```

### SSN in Logs and Error Messages

```python
class SSNSanitizer:
    """
    Sanitizes SSN from logs and error messages.
    """

    SSN_PATTERNS = [
        re.compile(r'\b\d{3}-\d{2}-\d{4}\b'),      # Standard format
        re.compile(r'\b\d{3}\s\d{2}\s\d{4}\b'),    # Space separated
        re.compile(r'\b\d{9}\b'),                   # No separators
    ]

    def sanitize(self, text: str) -> str:
        """
        Removes all SSN patterns from text.
        """
        result = text
        for pattern in self.SSN_PATTERNS:
            result = pattern.sub('[SSN REDACTED]', result)
        return result

    def sanitize_dict(self, data: dict) -> dict:
        """
        Recursively sanitizes SSN from dictionary.
        """
        sanitized = {}
        for key, value in data.items():
            # Check if key suggests SSN field
            if self._is_ssn_field(key):
                sanitized[key] = '[SSN REDACTED]'
            elif isinstance(value, dict):
                sanitized[key] = self.sanitize_dict(value)
            elif isinstance(value, str):
                sanitized[key] = self.sanitize(value)
            elif isinstance(value, list):
                sanitized[key] = [
                    self.sanitize_dict(v) if isinstance(v, dict) else v
                    for v in value
                ]
            else:
                sanitized[key] = value
        return sanitized

    def _is_ssn_field(self, field_name: str) -> bool:
        """
        Checks if field name suggests SSN content.
        """
        ssn_indicators = ['ssn', 'social_security', 'taxpayer_id', 'tin']
        field_lower = field_name.lower()
        return any(indicator in field_lower for indicator in ssn_indicators)
```

---

## Permissible Purpose Documentation

### Documentation Requirements

```python
class PermissiblePurposeDocumentation:
    """
    Manages permissible purpose documentation for FCRA compliance.
    """

    def create_documentation(
        self,
        credit_report_id: str,
        loan_id: str,
        borrower_id: str,
        purpose: PermissiblePurpose,
        authorization: Authorization,
        requestor: Requestor
    ) -> PermissiblePurposeRecord:
        """
        Creates immutable permissible purpose documentation.
        """
        record = PermissiblePurposeRecord(
            id=str(uuid.uuid4()),
            credit_report_id=credit_report_id,
            loan_id=loan_id,
            borrower_id=borrower_id,

            # Purpose documentation
            purpose_code=purpose.code,
            purpose_fcra_section=purpose.fcra_section,
            purpose_description=purpose.description,

            # Authorization documentation
            authorization_method=authorization.method,
            authorization_date=authorization.date,
            authorization_document_id=authorization.document_id,
            authorization_ip_address=authorization.ip_address,

            # Requestor documentation
            requestor_user_id=requestor.user_id,
            requestor_name=requestor.name,
            requestor_company=requestor.company,
            requestor_nmls_id=requestor.nmls_id,

            # Certification
            certification_text=self._generate_certification_text(purpose),
            certified_at=datetime.utcnow(),

            # Record metadata
            created_at=datetime.utcnow(),
            is_immutable=True
        )

        # Store with immutability guarantee
        self._store_immutable(record)

        return record

    def _generate_certification_text(self, purpose: PermissiblePurpose) -> str:
        """
        Generates FCRA certification statement.
        """
        return f"""
        FCRA PERMISSIBLE PURPOSE CERTIFICATION

        I hereby certify that the consumer credit report requested is being
        obtained for the following permissible purpose under the Fair Credit
        Reporting Act, 15 U.S.C. § 1681b:

        Purpose Code: {purpose.code}
        FCRA Section: {purpose.fcra_section}
        Description: {purpose.description}

        I certify that:
        1. The credit information will be used only for the stated purpose.
        2. The consumer has provided written authorization for this inquiry.
        3. The information will be handled in accordance with FCRA requirements.
        4. The information will not be used for any impermissible purpose.

        This certification is made under penalty of perjury.
        """

    def verify_documentation(self, credit_report_id: str) -> VerificationResult:
        """
        Verifies permissible purpose documentation exists and is valid.
        """
        record = self._get_record(credit_report_id)

        if not record:
            return VerificationResult(
                valid=False,
                error="No permissible purpose documentation found"
            )

        # Verify record integrity
        if not self._verify_integrity(record):
            return VerificationResult(
                valid=False,
                error="Documentation integrity check failed"
            )

        # Verify authorization not expired
        auth_age = (datetime.utcnow() - record.authorization_date).days
        if auth_age > 90:
            return VerificationResult(
                valid=False,
                error=f"Authorization expired ({auth_age} days old)"
            )

        return VerificationResult(valid=True, record=record)
```

### Documentation Storage

```sql
-- Immutable permissible purpose log
CREATE TABLE permissible_purpose_log (
    id                      UUID PRIMARY KEY,
    credit_report_id        UUID NOT NULL,
    loan_id                 UUID NOT NULL,
    borrower_id             UUID NOT NULL,

    -- Purpose details
    purpose_code            VARCHAR(10) NOT NULL,
    purpose_fcra_section    VARCHAR(20) NOT NULL,
    purpose_description     TEXT NOT NULL,

    -- Authorization details
    authorization_method    VARCHAR(30) NOT NULL,
    authorization_date      TIMESTAMP WITH TIME ZONE NOT NULL,
    authorization_document_id UUID NOT NULL,
    authorization_ip_address INET,

    -- Requestor details
    requestor_user_id       UUID NOT NULL,
    requestor_name          VARCHAR(200) NOT NULL,
    requestor_company       VARCHAR(200),
    requestor_nmls_id       VARCHAR(20),

    -- Certification
    certification_text      TEXT NOT NULL,
    certified_at            TIMESTAMP WITH TIME ZONE NOT NULL,

    -- Record integrity
    record_hash             VARCHAR(64) NOT NULL,  -- SHA-256 of record
    created_at              TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW(),

    -- This table is append-only - no updates or deletes allowed
    CONSTRAINT no_updates CHECK (TRUE)  -- Enforced at application level
);

-- Prevent any modifications
CREATE OR REPLACE FUNCTION prevent_permissible_purpose_modification()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'UPDATE' OR TG_OP = 'DELETE' THEN
        RAISE EXCEPTION 'Permissible purpose log is immutable';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER enforce_immutability
    BEFORE UPDATE OR DELETE ON permissible_purpose_log
    FOR EACH ROW
    EXECUTE FUNCTION prevent_permissible_purpose_modification();
```

---

## Adverse Action Requirements

### Adverse Action Notice Generation

```python
class AdverseActionService:
    """
    Manages adverse action notices per FCRA Section 615 and ECOA.
    """

    def generate_notice(
        self,
        loan_id: str,
        borrower_id: str,
        action_type: str,
        credit_factors: List[CreditFactor],
        credit_report: CreditReport
    ) -> AdverseActionNotice:
        """
        Generates required adverse action notice.
        """
        notice = AdverseActionNotice(
            id=str(uuid.uuid4()),
            loan_id=loan_id,
            borrower_id=borrower_id,
            action_type=action_type,
            action_date=date.today(),

            # Credit score information (required)
            credit_score_used=credit_report.representative_score,
            credit_score_range={
                'minimum': 300,
                'maximum': 850
            },
            credit_score_source=credit_report.score_model,
            credit_score_date=credit_report.report_date,

            # Key factors affecting score (up to 5)
            key_factors=self._extract_key_factors(credit_factors)[:5],

            # Consumer Reporting Agency contact info (required)
            cra_info=self._get_cra_info(credit_report),

            # Consumer rights statement (required)
            consumer_rights_statement=self._generate_rights_statement(),

            # ECOA notice (required)
            ecoa_notice=self._generate_ecoa_notice()
        )

        # Store for compliance
        self._store_notice(notice)

        return notice

    def _generate_rights_statement(self) -> str:
        """
        Generates FCRA consumer rights statement.
        """
        return """
        STATEMENT OF CONSUMER RIGHTS

        Under the Fair Credit Reporting Act, you have the right to:

        1. Request a free copy of your credit report from the consumer
           reporting agency that provided the information used in this
           decision. You must request this within 60 days of receiving
           this notice.

        2. Dispute incomplete or inaccurate information in your credit
           report directly with the consumer reporting agency.

        3. Add a statement to your credit file explaining your position
           on disputed information.

        4. Request that your credit score be disclosed to you by the
           consumer reporting agency.

        For more information about your rights, visit:
        www.consumerfinance.gov/learnmore
        """

    def _generate_ecoa_notice(self) -> str:
        """
        Generates ECOA discrimination notice.
        """
        return """
        NOTICE OF YOUR RIGHT TO PROHIBIT DISCRIMINATION

        The Federal Equal Credit Opportunity Act prohibits creditors from
        discriminating against credit applicants on the basis of race, color,
        religion, national origin, sex, marital status, age (provided the
        applicant has the capacity to enter into a binding contract); because
        all or part of the applicant's income derives from any public assistance
        program; or because the applicant has in good faith exercised any right
        under the Consumer Credit Protection Act.

        The federal agency that administers compliance with this law concerning
        this creditor is:

        Consumer Financial Protection Bureau
        1700 G Street NW
        Washington, DC 20552
        www.consumerfinance.gov
        """

    def _extract_key_factors(
        self,
        credit_factors: List[CreditFactor]
    ) -> List[AdverseFactor]:
        """
        Extracts key factors that affected the credit decision.
        """
        # Sort by impact and return top factors
        sorted_factors = sorted(
            credit_factors,
            key=lambda f: f.impact_score,
            reverse=True
        )

        return [
            AdverseFactor(
                code=f.code,
                description=f.description,
                explanation=f.consumer_explanation
            )
            for f in sorted_factors[:5]
        ]

    def _get_cra_info(self, credit_report: CreditReport) -> dict:
        """
        Returns Consumer Reporting Agency contact information.
        """
        cra_contacts = {
            'EQUIFAX': {
                'name': 'Equifax Information Services, LLC',
                'address': 'P.O. Box 740241, Atlanta, GA 30374',
                'phone': '1-800-685-1111',
                'website': 'www.equifax.com'
            },
            'EXPERIAN': {
                'name': 'Experian',
                'address': 'P.O. Box 2002, Allen, TX 75013',
                'phone': '1-888-397-3742',
                'website': 'www.experian.com'
            },
            'TRANSUNION': {
                'name': 'TransUnion LLC',
                'address': 'P.O. Box 1000, Chester, PA 19016',
                'phone': '1-800-888-4213',
                'website': 'www.transunion.com'
            }
        }

        # Return all CRAs for tri-merge report
        if credit_report.report_type == 'TRI_MERGE':
            return list(cra_contacts.values())

        return [cra_contacts.get(credit_report.primary_bureau, cra_contacts['EQUIFAX'])]
```

---

## Audit Logging

### Comprehensive Audit Trail

```python
class CreditAuditLogger:
    """
    FCRA-compliant audit logging for all credit data access.
    """

    def __init__(self, storage: AuditStorage):
        self.storage = storage

    def log_credit_access(
        self,
        event_type: str,
        entity_type: str,
        entity_id: str,
        user_context: UserContext,
        access_details: dict
    ) -> AuditRecord:
        """
        Logs all credit data access for FCRA compliance.
        """
        record = AuditRecord(
            id=str(uuid.uuid4()),
            timestamp=datetime.utcnow(),

            # Event details
            event_type=event_type,
            entity_type=entity_type,
            entity_id=entity_id,

            # User context
            user_id=user_context.user_id,
            user_email=user_context.email,
            user_name=user_context.name,
            user_role=user_context.role,
            user_ip_address=user_context.ip_address,
            user_device_info=user_context.device_info,
            session_id=user_context.session_id,

            # Access context
            loan_id=access_details.get('loan_id'),
            borrower_id=access_details.get('borrower_id'),
            permissible_purpose=access_details.get('permissible_purpose'),

            # Data classification
            pii_accessed=access_details.get('pii_accessed', False),
            ssn_accessed=access_details.get('ssn_accessed', False),
            credit_score_accessed=access_details.get('credit_score_accessed', False),
            raw_report_accessed=access_details.get('raw_report_accessed', False),

            # Masking applied
            data_masked=access_details.get('data_masked', True),
            fields_unmasked=access_details.get('fields_unmasked', []),

            # Request details
            request_path=access_details.get('request_path'),
            request_method=access_details.get('request_method'),
            response_status=access_details.get('response_status'),

            # Business justification (required for SSN access)
            business_justification=access_details.get('business_justification')
        )

        # Store immutably
        self.storage.store(record)

        # Alert if sensitive access
        if record.ssn_accessed or record.raw_report_accessed:
            self._alert_sensitive_access(record)

        return record

    def _alert_sensitive_access(self, record: AuditRecord):
        """
        Alerts security team of sensitive data access.
        """
        if record.ssn_accessed:
            alert_service.send_alert(
                level='INFO',
                title='SSN Access',
                message=f"User {record.user_email} accessed SSN for borrower {record.borrower_id}",
                details=record.to_dict()
            )

    def query_audit_log(
        self,
        filters: AuditFilters,
        requesting_user: UserContext
    ) -> List[AuditRecord]:
        """
        Queries audit log with access controls.
        """
        # Verify requestor has audit access
        if 'audit:read' not in requesting_user.permissions:
            raise UnauthorizedError("User not authorized to access audit logs")

        # Log the audit query itself
        self.log_credit_access(
            event_type='AUDIT_LOG_QUERY',
            entity_type='audit_log',
            entity_id='query',
            user_context=requesting_user,
            access_details={'filters': filters.to_dict()}
        )

        return self.storage.query(filters)
```

### Audit Log Schema

```sql
-- Partitioned audit log table for performance
CREATE TABLE credit_access_log (
    id                      UUID NOT NULL,
    timestamp               TIMESTAMP WITH TIME ZONE NOT NULL,

    -- Event details
    event_type              VARCHAR(50) NOT NULL,
    entity_type             VARCHAR(50) NOT NULL,
    entity_id               UUID NOT NULL,

    -- User context
    user_id                 UUID NOT NULL,
    user_email              VARCHAR(200),
    user_name               VARCHAR(200),
    user_role               VARCHAR(100),
    user_ip_address         INET,
    user_device_info        JSONB,
    session_id              VARCHAR(100),

    -- Access context
    loan_id                 UUID,
    borrower_id             UUID,
    permissible_purpose     VARCHAR(10),

    -- Data classification flags
    pii_accessed            BOOLEAN DEFAULT FALSE,
    ssn_accessed            BOOLEAN DEFAULT FALSE,
    credit_score_accessed   BOOLEAN DEFAULT FALSE,
    raw_report_accessed     BOOLEAN DEFAULT FALSE,

    -- Masking
    data_masked             BOOLEAN DEFAULT TRUE,
    fields_unmasked         TEXT[],

    -- Request details
    request_path            VARCHAR(500),
    request_method          VARCHAR(10),
    response_status         INTEGER,

    -- Business justification
    business_justification  TEXT,

    PRIMARY KEY (timestamp, id)
) PARTITION BY RANGE (timestamp);

-- Create monthly partitions
CREATE TABLE credit_access_log_y2024m01 PARTITION OF credit_access_log
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

-- Indexes for common queries
CREATE INDEX idx_audit_user_time ON credit_access_log (user_id, timestamp DESC);
CREATE INDEX idx_audit_borrower ON credit_access_log (borrower_id, timestamp DESC);
CREATE INDEX idx_audit_loan ON credit_access_log (loan_id, timestamp DESC);
CREATE INDEX idx_audit_ssn_access ON credit_access_log (timestamp DESC)
    WHERE ssn_accessed = TRUE;
CREATE INDEX idx_audit_sensitive ON credit_access_log (timestamp DESC)
    WHERE raw_report_accessed = TRUE;
```

### Audit Events

| Event Type | Description | Data Captured |
|------------|-------------|---------------|
| `CREDIT_REPORT_ORDERED` | New credit pull initiated | Loan, borrower, purpose |
| `CREDIT_REPORT_VIEWED` | Credit report displayed | User, masking level |
| `CREDIT_SCORE_VIEWED` | Credit score accessed | User, scores viewed |
| `SSN_VIEWED` | Full SSN revealed | User, justification |
| `RAW_REPORT_DOWNLOADED` | XML/PDF downloaded | User, format |
| `TRADELINE_VIEWED` | Tradeline details viewed | User, tradeline IDs |
| `AUS_SUBMITTED` | AUS submission | System, loan data |
| `ADVERSE_ACTION_GENERATED` | Notice created | Borrower, factors |

---

## Data Retention and Disposal

### Retention Requirements

```python
RETENTION_POLICIES = {
    'credit_reports': {
        'active_retention': 'LOAN_LIFE + 7 YEARS',
        'archive_retention': '10 YEARS TOTAL',
        'destruction_method': 'CRYPTO_SHRED',
        'legal_basis': 'FCRA, ECOA, State Laws'
    },
    'credit_tradelines': {
        'active_retention': 'SAME AS PARENT REPORT',
        'destruction_method': 'CASCADE_DELETE',
        'legal_basis': 'FCRA'
    },
    'permissible_purpose_log': {
        'active_retention': 'LOAN_LIFE + 7 YEARS',
        'archive_retention': 'PERMANENT',
        'destruction_method': 'NEVER',
        'legal_basis': 'FCRA Compliance Evidence'
    },
    'credit_access_log': {
        'active_retention': '3 YEARS',
        'archive_retention': '7 YEARS',
        'destruction_method': 'ANONYMIZE_THEN_DELETE',
        'legal_basis': 'GLBA, SOX'
    },
    'adverse_action_notices': {
        'active_retention': '5 YEARS',
        'archive_retention': 'PERMANENT',
        'destruction_method': 'NEVER',
        'legal_basis': 'ECOA, FCRA'
    },
    'ssn_data': {
        'active_retention': 'LOAN_LIFE + 7 YEARS',
        'destruction_method': 'CRYPTO_SHRED_WITH_KEY_ROTATION',
        'legal_basis': 'FACTA'
    }
}
```

### Secure Disposal

```python
class SecureDataDisposal:
    """
    FACTA-compliant secure disposal of consumer data.
    """

    def dispose_credit_data(
        self,
        entity_type: str,
        entity_id: str,
        disposal_reason: str
    ) -> DisposalRecord:
        """
        Securely disposes of credit data per FACTA requirements.
        """
        policy = RETENTION_POLICIES.get(entity_type)
        if not policy:
            raise ValueError(f"No retention policy for {entity_type}")

        method = policy['destruction_method']

        if method == 'CRYPTO_SHRED':
            result = self._crypto_shred(entity_type, entity_id)
        elif method == 'CRYPTO_SHRED_WITH_KEY_ROTATION':
            result = self._crypto_shred_with_key_rotation(entity_type, entity_id)
        elif method == 'ANONYMIZE_THEN_DELETE':
            result = self._anonymize_then_delete(entity_type, entity_id)
        elif method == 'CASCADE_DELETE':
            result = self._cascade_delete(entity_type, entity_id)
        elif method == 'NEVER':
            raise DisposalProhibitedError(
                f"Disposal prohibited for {entity_type}"
            )

        # Create disposal record
        disposal_record = DisposalRecord(
            id=str(uuid.uuid4()),
            entity_type=entity_type,
            entity_id=entity_id,
            disposal_method=method,
            disposal_reason=disposal_reason,
            disposed_at=datetime.utcnow(),
            disposed_by=self.current_user.id,
            verification_hash=result.verification_hash
        )

        self._store_disposal_record(disposal_record)

        return disposal_record

    def _crypto_shred(self, entity_type: str, entity_id: str) -> DisposalResult:
        """
        Performs cryptographic shredding by destroying encryption keys.
        """
        # Get the data encryption key for this entity
        dek_id = self.key_service.get_dek_id(entity_type, entity_id)

        # Destroy the key (makes data unrecoverable)
        self.key_service.destroy_key(dek_id)

        # Overwrite encrypted data with random bytes (defense in depth)
        self._overwrite_with_random(entity_type, entity_id)

        return DisposalResult(
            success=True,
            method='CRYPTO_SHRED',
            verification_hash=self._compute_disposal_hash(entity_type, entity_id)
        )

    def _anonymize_then_delete(
        self,
        entity_type: str,
        entity_id: str
    ) -> DisposalResult:
        """
        Anonymizes PII before deletion for audit trail preservation.
        """
        # Anonymize PII fields
        anonymized_data = self._anonymize_pii(entity_type, entity_id)

        # Store anonymized version for historical reference
        self._store_anonymized(entity_type, entity_id, anonymized_data)

        # Delete original record
        self._delete_record(entity_type, entity_id)

        return DisposalResult(
            success=True,
            method='ANONYMIZE_THEN_DELETE',
            verification_hash=self._compute_disposal_hash(entity_type, entity_id)
        )
```

---

## Access Controls

### Role-Based Access Control (RBAC)

```python
CREDIT_VERIFICATION_ROLES = {
    'loan_officer': {
        'permissions': [
            'credit:order',
            'credit:read',
            'credit:read:scores',
            'verification:order',
            'verification:read',
            'aus:submit',
            'aus:read'
        ],
        'restrictions': {
            'ssn_view': False,
            'raw_report_download': False,
            'bulk_export': False
        }
    },
    'loan_processor': {
        'permissions': [
            'credit:read',
            'credit:read:scores',
            'credit:supplement',
            'verification:order',
            'verification:read',
            'aus:read',
            'fraud:read'
        ],
        'restrictions': {
            'ssn_view': False,
            'raw_report_download': False,
            'bulk_export': False
        }
    },
    'underwriter': {
        'permissions': [
            'credit:read',
            'credit:read:scores',
            'credit:read:tradelines',
            'credit:read:pii_sensitive',
            'verification:read',
            'aus:submit',
            'aus:read',
            'aus:findings:clear',
            'fraud:read',
            'fraud:manage'
        ],
        'restrictions': {
            'ssn_view': 'WITH_JUSTIFICATION',
            'raw_report_download': True,
            'bulk_export': False
        }
    },
    'senior_underwriter': {
        'permissions': [
            'credit:read',
            'credit:read:scores',
            'credit:read:tradelines',
            'credit:read:pii_sensitive',
            'credit:read:pii_critical',
            'credit:view:ssn',
            'verification:read',
            'aus:submit',
            'aus:read',
            'aus:findings:clear',
            'fraud:read',
            'fraud:manage',
            'fraud:escalate'
        ],
        'restrictions': {
            'ssn_view': True,
            'raw_report_download': True,
            'bulk_export': 'WITH_APPROVAL'
        }
    },
    'compliance_officer': {
        'permissions': [
            'credit:read',
            'credit:read:all',
            'credit:view:ssn',
            'verification:read',
            'aus:read',
            'fraud:read',
            'fraud:manage',
            'audit:read',
            'audit:export'
        ],
        'restrictions': {
            'ssn_view': True,
            'raw_report_download': True,
            'bulk_export': True
        }
    },
    'system_admin': {
        'permissions': [
            'credit:admin',
            'verification:admin',
            'aus:admin',
            'audit:admin'
        ],
        'restrictions': {
            'ssn_view': False,  # Admins should not need SSN access
            'raw_report_download': False,
            'bulk_export': False
        }
    }
}
```

### Attribute-Based Access Control (ABAC)

```python
class CreditAccessPolicy:
    """
    ABAC policy engine for credit data access.
    """

    def evaluate(
        self,
        subject: User,
        action: str,
        resource: CreditResource,
        context: AccessContext
    ) -> PolicyDecision:
        """
        Evaluates access request against policy rules.
        """
        # Check basic RBAC permission
        if not self._has_permission(subject, action):
            return PolicyDecision(
                allowed=False,
                reason="User lacks required permission"
            )

        # Check resource ownership (loan assignment)
        if not self._check_loan_assignment(subject, resource):
            return PolicyDecision(
                allowed=False,
                reason="User not assigned to this loan"
            )

        # Check branch/region restrictions
        if not self._check_geographic_access(subject, resource):
            return PolicyDecision(
                allowed=False,
                reason="Resource outside user's geographic scope"
            )

        # Check time-based restrictions
        if not self._check_time_restrictions(subject, action, context):
            return PolicyDecision(
                allowed=False,
                reason="Access not permitted at this time"
            )

        # Check for special restrictions
        restrictions = self._get_restrictions(subject, action)
        if restrictions.requires_justification:
            if not context.business_justification:
                return PolicyDecision(
                    allowed=False,
                    reason="Business justification required",
                    requires_input='business_justification'
                )

        if restrictions.requires_approval:
            if not context.approval_token:
                return PolicyDecision(
                    allowed=False,
                    reason="Manager approval required",
                    requires_input='approval'
                )

        return PolicyDecision(allowed=True)

    def _check_loan_assignment(
        self,
        subject: User,
        resource: CreditResource
    ) -> bool:
        """
        Verifies user is assigned to the loan.
        """
        # Compliance officers can access all loans
        if 'compliance_officer' in subject.roles:
            return True

        # Check direct assignment
        loan_assignments = self._get_user_loan_assignments(subject.id)
        if resource.loan_id in loan_assignments:
            return True

        # Check team assignments
        team_loans = self._get_team_loan_assignments(subject.team_id)
        if resource.loan_id in team_loans:
            return True

        return False
```

---

## Encryption Standards

### Key Management

```python
class CreditKeyManagement:
    """
    Key management for credit data encryption.
    """

    KEY_HIERARCHY = {
        'master_key': {
            'storage': 'HSM',
            'algorithm': 'AES-256',
            'rotation': 'ANNUAL',
            'purpose': 'Encrypt tenant keys'
        },
        'tenant_key': {
            'storage': 'HSM',
            'algorithm': 'AES-256',
            'rotation': 'ANNUAL',
            'purpose': 'Encrypt data encryption keys'
        },
        'ssn_dek': {
            'storage': 'ENCRYPTED_IN_DB',
            'algorithm': 'AES-256-GCM',
            'rotation': 'QUARTERLY',
            'purpose': 'Encrypt SSN data'
        },
        'report_dek': {
            'storage': 'ENCRYPTED_IN_DB',
            'algorithm': 'AES-256-GCM',
            'rotation': 'PER_RECORD',
            'purpose': 'Encrypt credit report XML'
        },
        'pii_dek': {
            'storage': 'ENCRYPTED_IN_DB',
            'algorithm': 'AES-256-GCM',
            'rotation': 'QUARTERLY',
            'purpose': 'Encrypt other PII fields'
        }
    }

    def rotate_keys(self, key_type: str, tenant_id: str):
        """
        Rotates encryption keys with zero-downtime.
        """
        key_config = self.KEY_HIERARCHY.get(key_type)
        if not key_config:
            raise ValueError(f"Unknown key type: {key_type}")

        # Generate new key
        new_key = self._generate_key(key_config['algorithm'])

        # Store new key (encrypted by parent key)
        new_key_id = self._store_key(new_key, tenant_id, key_type)

        # Re-encrypt data with new key (background process)
        self._schedule_re_encryption(
            key_type=key_type,
            old_key_id=self._get_current_key_id(tenant_id, key_type),
            new_key_id=new_key_id,
            tenant_id=tenant_id
        )

        # Mark old key as deprecated (not destroyed until re-encryption complete)
        self._deprecate_key(self._get_current_key_id(tenant_id, key_type))

        # Set new key as current
        self._set_current_key(tenant_id, key_type, new_key_id)

        return new_key_id
```

### Encryption Implementation

```python
class CreditDataEncryption:
    """
    Encryption service for credit data.
    """

    def encrypt_ssn(
        self,
        ssn: str,
        tenant_id: str
    ) -> EncryptedSSN:
        """
        Encrypts SSN with tenant-specific key.
        """
        # Validate SSN format
        if not self._validate_ssn_format(ssn):
            raise InvalidSSNError("Invalid SSN format")

        # Get SSN encryption key
        key = self.key_service.get_key(tenant_id, 'ssn_dek')

        # Generate unique IV
        iv = os.urandom(12)

        # Encrypt with AES-256-GCM
        cipher = Cipher(
            algorithms.AES(key),
            modes.GCM(iv),
            backend=default_backend()
        )
        encryptor = cipher.encryptor()
        ciphertext = encryptor.update(ssn.encode()) + encryptor.finalize()

        # Create hash for lookups
        ssn_hash = self._hash_ssn(ssn, tenant_id)

        return EncryptedSSN(
            ciphertext=base64.b64encode(iv + ciphertext + encryptor.tag),
            hash=ssn_hash,
            key_id=self.key_service.get_current_key_id(tenant_id, 'ssn_dek'),
            algorithm='AES-256-GCM'
        )

    def encrypt_credit_report(
        self,
        report_xml: str,
        tenant_id: str,
        report_id: str
    ) -> EncryptedReport:
        """
        Encrypts credit report XML with per-record key.
        """
        # Generate per-record DEK
        record_key = os.urandom(32)

        # Encrypt DEK with tenant key
        tenant_key = self.key_service.get_key(tenant_id, 'tenant_key')
        encrypted_dek = self._encrypt_key(record_key, tenant_key)

        # Encrypt report with record DEK
        iv = os.urandom(12)
        cipher = Cipher(
            algorithms.AES(record_key),
            modes.GCM(iv),
            backend=default_backend()
        )
        encryptor = cipher.encryptor()

        # Compress before encryption
        compressed = zlib.compress(report_xml.encode())
        ciphertext = encryptor.update(compressed) + encryptor.finalize()

        # Create checksum of original for integrity
        checksum = hashlib.sha256(report_xml.encode()).hexdigest()

        return EncryptedReport(
            ciphertext=base64.b64encode(iv + ciphertext + encryptor.tag),
            encrypted_dek=encrypted_dek,
            checksum=checksum,
            algorithm='AES-256-GCM',
            compression='ZLIB'
        )
```

---

## Incident Response

### Security Incident Classification

```python
INCIDENT_CLASSIFICATIONS = {
    'CRITICAL': {
        'examples': [
            'SSN data breach',
            'Unauthorized credit pulls',
            'Mass data exfiltration',
            'Key compromise'
        ],
        'response_time': '15 MINUTES',
        'escalation': ['CISO', 'Legal', 'Compliance', 'Executive'],
        'regulatory_notification': True
    },
    'HIGH': {
        'examples': [
            'Unauthorized PII access',
            'Audit log tampering attempt',
            'Privilege escalation',
            'Failed breach attempt'
        ],
        'response_time': '1 HOUR',
        'escalation': ['Security Team', 'Compliance'],
        'regulatory_notification': 'CASE_BY_CASE'
    },
    'MEDIUM': {
        'examples': [
            'Multiple failed authentication',
            'Unusual access patterns',
            'Policy violations',
            'Configuration drift'
        ],
        'response_time': '4 HOURS',
        'escalation': ['Security Team'],
        'regulatory_notification': False
    },
    'LOW': {
        'examples': [
            'Single policy violation',
            'Access control misconfiguration',
            'Audit finding'
        ],
        'response_time': '24 HOURS',
        'escalation': ['Team Lead'],
        'regulatory_notification': False
    }
}
```

### Incident Response Procedures

```python
class CreditSecurityIncidentResponse:
    """
    Incident response for credit data security events.
    """

    def handle_incident(
        self,
        incident_type: str,
        severity: str,
        details: dict
    ) -> IncidentTicket:
        """
        Initiates incident response procedures.
        """
        # Create incident ticket
        ticket = IncidentTicket(
            id=str(uuid.uuid4()),
            type=incident_type,
            severity=severity,
            details=details,
            created_at=datetime.utcnow(),
            status='OPEN'
        )

        classification = INCIDENT_CLASSIFICATIONS.get(severity)

        # Immediate containment actions
        if severity in ['CRITICAL', 'HIGH']:
            self._execute_containment(incident_type, details)

        # Notify required parties
        self._notify_escalation_chain(
            ticket,
            classification['escalation']
        )

        # Check regulatory notification requirements
        if classification.get('regulatory_notification'):
            self._assess_regulatory_notification(ticket)

        # Preserve evidence
        self._preserve_evidence(ticket, details)

        return ticket

    def _execute_containment(self, incident_type: str, details: dict):
        """
        Executes immediate containment actions.
        """
        containment_actions = {
            'unauthorized_credit_pull': [
                self._disable_user_access,
                self._revoke_api_credentials,
                self._block_ip_address
            ],
            'ssn_breach': [
                self._disable_user_access,
                self._revoke_all_sessions,
                self._enable_enhanced_logging,
                self._notify_affected_consumers
            ],
            'key_compromise': [
                self._rotate_all_keys,
                self._revoke_affected_tokens,
                self._enable_emergency_encryption
            ]
        }

        actions = containment_actions.get(incident_type, [])
        for action in actions:
            try:
                action(details)
            except Exception as e:
                self._log_containment_failure(action, e)

    def _assess_regulatory_notification(self, ticket: IncidentTicket):
        """
        Assesses need for regulatory breach notification.
        """
        # Check if PII was exposed
        if ticket.details.get('pii_exposed'):
            affected_count = ticket.details.get('affected_consumers', 0)

            # State breach notification thresholds vary
            notifications_required = []

            # Federal notification (GLBA)
            if affected_count > 0:
                notifications_required.append({
                    'agency': 'FTC',
                    'threshold': 500,
                    'deadline': '60 DAYS'
                })

            # State notifications (example: California)
            if self._has_california_residents(ticket):
                notifications_required.append({
                    'agency': 'California AG',
                    'threshold': 500,
                    'deadline': '72 HOURS'
                })

            ticket.regulatory_notifications = notifications_required
```

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-01-15 | Senior Architect | Initial security specification |
