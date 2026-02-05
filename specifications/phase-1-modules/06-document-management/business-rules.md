# Module 06: Document Management System (DMS) - Business Rules

## Overview

This document defines the business rules, policies, and validation logic for the Document Management System module. These rules govern document upload, classification, extraction, version control, eSignature workflows, stacking order management, retention policies, and review queue management.

---

## 1. Document Upload Rules

### 1.1 File Validation

**Rule DU-001: File Size Limits**
```
Default limits by file type:
  - PDF documents: 25 MB
  - Images (JPEG, PNG, TIFF): 10 MB
  - Multi-page TIFF: 50 MB
  - Combined upload per request: 100 MB

Tenant-configurable: Yes (within system maximum of 100 MB)
```

**Rule DU-002: Allowed File Types**
```
Default allowed MIME types:
  - application/pdf
  - image/jpeg
  - image/png
  - image/tiff
  - image/gif (for simple graphics only)

Prohibited file types:
  - Executable files (.exe, .bat, .sh, .ps1)
  - Archive files (.zip, .rar, .7z) - must be expanded first
  - Office macros (.xlsm, .docm)
  - Scripts (.js, .vbs, .py)
```

**Rule DU-003: File Naming**
```
File name requirements:
  - Maximum 255 characters
  - Allowed characters: a-z, A-Z, 0-9, -, _, ., space
  - Must have valid extension matching MIME type
  - Unicode characters allowed but discouraged

Auto-sanitization:
  - Remove leading/trailing whitespace
  - Replace multiple spaces with single space
  - Remove special characters
  - Preserve original name in original_file_name field
```

**Rule DU-004: Duplicate Detection**
```
Duplicate detection based on:
  - SHA-256 file hash
  - Within same loan context

When duplicate detected:
  1. Check if previous document is still active
  2. If active: Warn user, allow override
  3. If deleted/archived: Allow upload, log reference
  4. Store hash for all versions
```

### 1.2 Upload Processing

**Rule DU-005: Upload Workflow**
```
1. Generate pre-signed S3 URL (expires in 15 minutes)
2. Client uploads directly to S3
3. Client calls complete-upload endpoint
4. System validates:
   - S3 object exists
   - File size matches declared
   - ETag matches (if provided)
5. Queue processing jobs:
   - Virus scan (mandatory)
   - Classification (if enabled)
   - Extraction (if applicable)
6. Update document status
```

**Rule DU-006: Upload Failure Handling**
```
If upload not completed within timeout (30 minutes):
  1. Mark document as 'failed'
  2. Schedule cleanup job for orphaned S3 objects
  3. Log failure event
  4. Notify user if UI session active

Retry policy:
  - User can retry with new pre-signed URL
  - Original document record reused if within 30 minutes
  - New document record after 30 minutes
```

**Rule DU-007: Borrower Portal Uploads**
```
Additional restrictions for borrower uploads:
  - File size limit: 10 MB per file
  - Maximum 5 files per upload session
  - Only document types marked as borrower_can_upload
  - Require active document request or open loan
  - Captcha verification after 10 uploads per hour
```

---

## 2. Document Classification Rules

### 2.1 AI Classification

**Rule DC-001: Classification Triggering**
```
Auto-classification triggered when:
  - Document uploaded without document_type_id
  - User requests re-classification
  - Document type has ai_classification_enabled = true

Skip classification when:
  - document_type_id explicitly provided
  - Document type has ai_classification_enabled = false
  - File type not supported (non-image PDF)
```

**Rule DC-002: Confidence Thresholds**
```
Classification confidence levels:
  - High confidence: >= 0.90
    Action: Auto-classify, no review required

  - Medium confidence: 0.75 - 0.89
    Action: Auto-classify, flag for optional review

  - Low confidence: 0.50 - 0.74
    Action: Classify as suggested, require manual review

  - Very low confidence: < 0.50
    Action: Mark as unclassified, require manual classification

Threshold override:
  - Document types can specify custom min_confidence_threshold
  - Tenant can configure global thresholds
```

**Rule DC-003: Classification Review Queue**
```
Add to classification review queue when:
  - Confidence < configured threshold
  - Alternative classification within 15% of primary
  - Document type is critical (e.g., income, identity)
  - Manual review flag set by AI model

Review queue priority:
  - Priority 90: Loan in underwriting + low confidence
  - Priority 70: Loan in processing + low confidence
  - Priority 50: Standard review
  - Priority 30: Bulk uploads
```

**Rule DC-004: Classification Feedback Loop**
```
When classification is corrected:
  1. Log correction with original vs. corrected type
  2. Mark as training data for model improvement
  3. Update classification record status to 'superseded'
  4. Create new classification record with correction
  5. Publish event for ML pipeline
```

### 2.2 Manual Classification

**Rule DC-005: Manual Classification Requirements**
```
Manual classification required when:
  - AI classification disabled for document type
  - AI model returns error
  - Document type not in classification taxonomy
  - User overrides AI classification

Manual classification tracking:
  - classification_method = 'manual'
  - classified_by = user ID
  - classified_at = timestamp
  - No confidence score (or 1.0)
```

**Rule DC-006: Classification Change Restrictions**
```
Classification can be changed when:
  - Document status is 'active' or 'processing'
  - User has documents:classify permission
  - No dependent processes locked (e.g., signed document)

Classification locked when:
  - Document is part of completed eSign envelope
  - Document has been delivered to investor
  - Document is in compliance hold
```

---

## 3. Document Expiration Rules

### 3.1 Expiration Calculation

**Rule DE-001: Expiration Date Calculation**
```
By expiration_type:

'from_document_date':
  expiration_date = document_date + expiration_days
  Example: Paystub dated 01/15 with 30-day expiration
           expires 02/14

'from_upload_date':
  expiration_date = created_at + expiration_days
  Example: Bank statement uploaded 01/15 with 60-day expiration
           expires 03/16

'from_closing_date':
  expiration_date = loan.closing_date + expiration_days
  Example: VOE with 10-day from closing rule
           recalculated when closing date set/changes

'custom':
  expiration_date set manually or via business logic
```

**Rule DE-002: Standard Expiration Periods**
```
Document Type                  | Expiration Days | Type
-------------------------------|-----------------|--------------------
Pay Stub                       | 30              | from_document_date
Bank Statement                 | 60              | from_document_date
Investment Statement           | 60              | from_document_date
Retirement Statement           | 60              | from_document_date
VOE (Verbal)                   | 10              | from_closing_date
VOE (Written)                  | 30              | from_document_date
Appraisal                      | 120             | from_document_date
Credit Report                  | 120             | from_document_date
Driver's License               | 365             | from_document_date
Title Commitment               | 30              | from_closing_date
Homeowners Insurance           | 365             | from_document_date
```

**Rule DE-003: Expiration Warnings**
```
Warning notifications sent at:
  - expiration_warning_days before expiration (default: 30)
  - 14 days before expiration
  - 7 days before expiration
  - 3 days before expiration
  - Day of expiration

Notifications sent to:
  - Assigned processor/LO
  - Borrower (if trailing document)
  - Queue for replacement
```

**Rule DE-004: Expired Document Handling**
```
When document expires:
  1. Tag document as 'expired'
  2. Create document request for replacement (configurable)
  3. Add to stacking order as missing
  4. Notify relevant parties
  5. Update underwriting conditions if linked
  6. Block loan advancement if document is critical

Document remains readable but flagged:
  - review_status = 'needs_reupload'
  - tag: 'expired'
```

### 3.2 Expiration Extensions

**Rule DE-005: Extension Rules**
```
Extensions allowed when:
  - User has documents:extend_expiration permission
  - Within maximum extension period (90 days default)
  - Justified by business reason
  - Not investor-prohibited

Extension logging:
  - Original expiration date
  - New expiration date
  - Reason for extension
  - Extended by user
  - Extension count (max 2 per document)
```

---

## 4. Version Control Rules

### 4.1 Version Management

**Rule DV-001: Version Creation**
```
New version created when:
  - User uploads replacement file
  - Document is signed (signed copy = new version)
  - Document is redacted
  - Document is annotated
  - System corrects document (OCR enhancement)

Version numbering:
  - Sequential integers starting at 1
  - Never reused, even if versions deleted
  - Versions archived, not deleted
```

**Rule DV-002: Version Types**
```
change_type values:
  - 'initial': First upload
  - 'replacement': Complete replacement
  - 'annotation': Comments/markups added
  - 'correction': Error correction
  - 'signed': Signed version from eSign
  - 'redacted': PII redacted version
```

**Rule DV-003: Version Access**
```
Access to previous versions:
  - All active users can view version history
  - Download previous versions requires documents:version_download
  - Current version is always accessible
  - Archived versions may require approval for access
```

**Rule DV-004: Version Restoration**
```
Restore previous version:
  1. Create new version with content from previous
  2. New version_number (not revert to old number)
  3. change_type = 'replacement'
  4. change_summary notes restoration
  5. Original version remains archived
```

### 4.2 Storage Lifecycle

**Rule DV-005: Version Storage Classes**
```
Storage class transitions:

Day 0-90: STANDARD
  - Full performance
  - Immediate access

Day 91-365: STANDARD_IA (Infrequent Access)
  - Reduced cost
  - Slightly higher retrieval cost

Day 366+: GLACIER
  - Archive storage
  - Retrieval requires restore (minutes to hours)

Exceptions:
  - Current version always STANDARD
  - Compliance-held documents stay STANDARD
```

---

## 5. eSignature Workflow Rules

### 5.1 Envelope Management

**Rule ES-001: Envelope Creation**
```
Envelope creation requirements:
  - At least one signer recipient
  - At least one document
  - Valid loan association
  - All source documents virus-scanned clean
  - All source documents in 'active' status

Pre-flight validation:
  - All signers have valid email
  - Documents are PDF format
  - Total document size < 25 MB per envelope
  - No more than 100 recipients
```

**Rule ES-002: Signing Order**
```
Signing order types:

'parallel': All signers receive simultaneously
  - Used for: Independent parties, simple packages
  - All signers see full envelope

'sequential': Signers receive in routing_order
  - Used for: Dependent signatures, hierarchical approval
  - Next signer receives after previous completes
  - routing_order determines sequence
```

**Rule ES-003: Recipient Types**
```
Recipient types and capabilities:

'signer': Must sign/initial
  - Required to complete envelope
  - Can decline

'carbon_copy': Receives completed copy
  - No action required
  - Gets documents after completion

'certified_delivery': Must acknowledge receipt
  - Confirms document received
  - Doesn't sign

'in_person_signer': Signs in presence of host
  - For physical presence requirements
  - Requires host user

'notary': Notary public
  - For notarized documents
  - Requires notary credentials

'witness': Witnesses signature
  - Secondary verification
  - Signs after primary
```

### 5.2 Envelope Lifecycle

**Rule ES-004: Envelope Status Transitions**
```
Valid status transitions:

created → sent (via send action)
created → voided (via void action)
sent → delivered (automatic, per recipient)
sent → voided (via void action)
delivered → signed (per recipient)
delivered → declined (per recipient)
signed → completed (when all signers complete)
sent → expired (automatic, after expiration)

Invalid transitions:
- completed → any
- voided → any
- declined → any (envelope level)
- expired → any
```

**Rule ES-005: Expiration Rules**
```
Envelope expiration:
  - Default: 30 days from send
  - Configurable: 7-180 days
  - Warning sent: 7 days before, 3 days before, day of

On expiration:
  1. Status changes to 'expired'
  2. Signing links become invalid
  3. Notification sent to sender
  4. Documents remain accessible
  5. Can be resent as new envelope
```

**Rule ES-006: Reminder Rules**
```
Reminder configuration:
  - reminder_enabled: true/false
  - reminder_frequency_days: 1-30
  - Reminders stop after 10 total
  - Reminders pause during recipient action

Reminder logic:
  1. Send to pending signers only
  2. Skip if signed within frequency period
  3. Include remaining time until expiration
  4. Link to signing URL
```

### 5.3 Decline and Void Handling

**Rule ES-007: Decline Handling**
```
When recipient declines:
  1. Capture decline reason (required)
  2. Notify sender immediately
  3. Notify other recipients (optional)
  4. Envelope status may continue if not all signers required
  5. Log decline event with reason

Decline options:
  - decline_reason required
  - Can't un-decline
  - Sender can void and resend
```

**Rule ES-008: Void Handling**
```
Void allowed when:
  - Status is 'created' or 'sent'
  - User has esign:void permission
  - Envelope not yet completed

Void process:
  1. Require void_reason
  2. Notify all recipients
  3. Invalidate all signing links
  4. Status changes to 'voided'
  5. Documents remain, marked as voided envelope
```

### 5.4 Signed Document Processing

**Rule ES-009: Signed Document Handling**
```
When envelope completed:
  1. Download signed documents from DocuSign
  2. Create new document records with signed copies
  3. Link to original documents as new versions
  4. Download certificate of completion
  5. Update original documents' esign_status
  6. Publish document.signed event
  7. Update any linked conditions to 'received'
```

---

## 6. Stacking Order Rules

### 6.1 Template Management

**Rule SO-001: Template Selection**
```
Template selection priority:
  1. Investor-specific template if investor assigned
  2. Product type template if specified
  3. Loan purpose template if specified
  4. Default tenant template
  5. System default template

Auto-selection triggers:
  - When investor assigned to loan
  - When loan type/purpose changed
  - When manually triggered
```

**Rule SO-002: Template Application**
```
When applying template to loan:
  1. Create loan_stacking_order entries for each item
  2. Evaluate conditional requirements
  3. Auto-match existing documents by type
  4. Set initial status (required/optional)
  5. Calculate completion percentage
```

**Rule SO-003: Conditional Requirements**
```
Condition rule evaluation:

{
  "required_condition": "conditional",
  "condition_rules": {
    "loanType": ["FHA", "VA"],           // OR within array
    "ltv": {"operator": "gt", "value": 80},
    "propertyType": ["condo", "pud"],
    "subordinateFinancing": true
  }
}

Evaluation:
  - All conditions must be true (AND)
  - Arrays are OR conditions
  - Missing condition = true
  - Recalculate when loan data changes
```

### 6.2 Document Matching

**Rule SO-004: Auto-Matching Rules**
```
Auto-match documents to stacking order when:
  1. Document uploaded with matching document_type_id
  2. Document classified to matching type
  3. Manual link by user

Match priority:
  1. Most recently uploaded
  2. Highest classification confidence
  3. Best expiration date (furthest from expiring)

Multiple documents for same slot:
  - If allow_multiple = true: Add all
  - If allow_multiple = false: Use most recent active
```

**Rule SO-005: Status Transitions**
```
Stacking order item statuses:

'required': Document needed, not received
'optional': Document optional, not received
'received': Document uploaded, not reviewed
'approved': Document reviewed and approved
'waived': Requirement waived
'not_applicable': Does not apply to this loan

Valid transitions:
required → received (document uploaded)
required → waived (by authorized user)
required → not_applicable (condition change)
received → approved (after review)
received → required (document rejected)
waived → required (waiver revoked)
```

**Rule SO-006: Waiver Rules**
```
Waiver requirements:
  - Permission: stacking_orders:waive
  - Reason required
  - Logged with user and timestamp
  - May require supervisor approval for certain types
  - Generates compliance event if investor-required item

Waiver restrictions:
  - Cannot waive legally required documents
  - Cannot waive investor critical documents without override
  - Waiver may trigger price adjustment
```

### 6.3 Stacking Order Reports

**Rule SO-007: Completion Tracking**
```
Completion calculation:
  - Total items: All items where status != 'not_applicable'
  - Completed items: approved + waived
  - Completion % = (completed / total) * 100

By section:
  - Calculate per section for granular tracking
  - Report critical sections separately

Milestones:
  - 80% complete: Ready for submission review
  - 100% complete: Ready for delivery
```

---

## 7. Document Request Rules

### 7.1 Request Management

**Rule DR-001: Request Creation**
```
Request creation rules:
  - Loan must be active
  - Borrower must be associated with loan
  - At least one item required
  - Due date must be in future

Auto-request generation:
  - From underwriting conditions
  - From stacking order gaps
  - From expired document detection
```

**Rule DR-002: Delivery Methods**
```
Delivery methods:
  - 'email': Email with portal link
  - 'sms': SMS with short link
  - 'portal': Available in portal only
  - 'both': Email and SMS

Delivery requirements:
  - Email: Must have borrower email
  - SMS: Must have borrower phone, tenant SMS enabled
  - Portal: Access code generated
```

**Rule DR-003: Portal Access**
```
Borrower portal access:
  - Unique link per request
  - Access code required (if configured)
  - Link expires with request
  - Rate limit: 10 failed access attempts = lock

Portal capabilities:
  - View requested items
  - Upload documents
  - See status of uploads
  - Request assistance
```

### 7.2 Reminder Rules

**Rule DR-004: Reminder Schedule**
```
Reminder configuration:
  - reminder_enabled: true/false
  - reminder_frequency_days: 1-7 (default: 3)
  - max_reminders: 1-10 (default: 5)

Reminder timing:
  - First reminder: After frequency_days
  - Subsequent: Every frequency_days
  - Stop: When complete, cancelled, or max reached
  - Escalate: After 3 reminders with no response
```

**Rule DR-005: Escalation**
```
Escalation triggers:
  - No response after 3 reminders
  - Due date passed
  - Priority upgrade to 'urgent'

Escalation actions:
  1. Notify assigned processor/LO
  2. Notify borrower of escalation
  3. Add to management report
  4. Update loan status notes
```

### 7.3 Request Completion

**Rule DR-006: Completion Logic**
```
Request status determination:

'partially_received': At least one item received, not all
'completed': All required items received
'expired': Due date passed, not all required received
'cancelled': Manually cancelled

Item status affects request:
  - pending items: Incomplete
  - received items: Count toward completion
  - waived items: Count as complete
  - approved items: Count as complete
  - rejected items: Count as incomplete (need re-upload)
```

**Rule DR-007: Document Linking**
```
When document received for request:
  1. Validate document matches requested type
  2. Link document to request item
  3. Update item status to 'received'
  4. Trigger classification if not already done
  5. Update request status
  6. Notify processor/LO
  7. Link to stacking order if applicable
```

---

## 8. Review Queue Rules

### 8.1 Queue Management

**Rule RQ-001: Queue Types**
```
Queue types:
  - classification_review: AI classification needs confirmation
  - extraction_review: OCR extraction needs verification
  - compliance_review: Compliance team review required
  - quality_review: QC review required
  - condition_review: Underwriting condition review
  - general: Other review types
```

**Rule RQ-002: Priority Scoring**
```
Priority score calculation (0-100):

Base priority: 50

Modifiers:
  + 20: Loan in underwriting
  + 15: Loan in processing
  + 10: Document is income/asset type
  + 10: Classification confidence < 0.70
  + 10: Due date within 48 hours
  + 20: SLA breach imminent (within 1 hour)
  + 30: SLA breached

Example:
  Loan in underwriting (70) + low confidence (80) = Priority 80
```

**Rule RQ-003: SLA Configuration**
```
SLA targets by queue type:

classification_review: 2 hours
extraction_review: 2 hours
compliance_review: 4 hours
quality_review: 4 hours
condition_review: 1 hour
general: 4 hours

SLA breach handling:
  1. Flag item as sla_breached
  2. Notify supervisor
  3. Increase priority to 95
  4. Add to management dashboard
```

### 8.2 Assignment Rules

**Rule RQ-004: Auto-Assignment**
```
Auto-assignment logic:
  1. Check for skill-based matching (doc type expertise)
  2. Check for loan ownership (same processor)
  3. Balance workload across available users
  4. Consider current queue depth per user

Assignment caps:
  - Max 20 items per user
  - Max 5 high-priority items per user
  - Re-distribute when at cap
```

**Rule RQ-005: Manual Assignment**
```
Manual assignment rules:
  - Requires review_queue:assign permission
  - Can assign to any user with review capability
  - Logged with assigner and reason
  - Overrides auto-assignment
```

**Rule RQ-006: Reassignment**
```
Reassignment triggers:
  - User unavailable (out of office)
  - SLA breach
  - User request for reassignment
  - Supervisor override

Reassignment process:
  1. Unassign from current user
  2. Return to queue or assign to new user
  3. Log reassignment with reason
  4. Notify both users
```

### 8.3 Review Actions

**Rule RQ-007: Review Completion**
```
Review actions:

'approved': Document passes review
  - Updates document review_status to 'approved'
  - Clears from queue
  - May auto-update stacking order

'rejected': Document fails review
  - Updates document review_status to 'rejected'
  - Creates document request for replacement
  - Notifies relevant parties

'corrected': Minor corrections made
  - Review notes capture corrections
  - May create new version with corrections

'escalated': Needs higher-level review
  - Assigns to escalation target
  - Logs escalation reason
  - Increases priority

'deferred': Review postponed
  - Returns to queue
  - Scheduled for future review
  - Must have deferral reason
```

---

## 9. Document Retention Rules

### 9.1 Retention Periods

**Rule RT-001: Standard Retention**
```
Retention periods by document category:

Loan Documents (closed loans):
  - Regulatory requirement: 7 years from closing
  - Industry standard: 10 years
  - Default: 7 years

Withdrawn/Denied Applications:
  - ECOA requirement: 25 months
  - Industry standard: 3 years
  - Default: 3 years

Active Loan Documents:
  - Retain indefinitely while loan active
  - Start retention clock at loan payoff/termination

Investor-Specific:
  - Follow investor guidelines if more restrictive
  - Fannie Mae: 7 years
  - FHA: 7 years minimum
  - VA: 6 years
```

**Rule RT-002: Retention Assignment**
```
Retention calculation:
  1. Determine document category
  2. Check investor requirements
  3. Check regulatory requirements
  4. Apply longest required period
  5. Set retention_until = calculation date + period
```

### 9.2 Document Destruction

**Rule RT-003: Pre-Destruction Validation**
```
Before document destruction:
  1. Verify retention period expired
  2. Check for legal holds
  3. Check for active litigation
  4. Check for compliance investigations
  5. Verify no investor delivery pending
  6. Obtain destruction approval (if required)
```

**Rule RT-004: Destruction Process**
```
Document destruction workflow:
  1. Flag for destruction (30 days before)
  2. Generate destruction report
  3. Obtain necessary approvals
  4. Execute destruction:
     - Delete from S3 (versioned delete)
     - Update database status
     - Log destruction event
  5. Retain audit log entry (permanent)
```

**Rule RT-005: Legal Hold**
```
Legal hold implementation:
  - Suspends all destruction for affected documents
  - Applied at loan, borrower, or document level
  - Requires explicit release to resume destruction
  - Tracked in separate legal_holds table
  - Notifies document owner when applied
```

---

## 10. Trailing Document Rules

### 10.1 Trailing Document Identification

**Rule TD-001: Trailing Document Types**
```
Documents commonly trailing (post-close):
  - Final Payoff Statement
  - Final HUD-1/Closing Disclosure
  - Recorded Deed of Trust
  - Final Title Policy
  - Recorded Assignment
  - Borrower Signed Note (wet ink)
  - Trailing Tax Transcripts

Trailing document window:
  - Standard: 30-60 days post-closing
  - Investor-specific requirements vary
```

**Rule TD-002: Trailing Document Tracking**
```
Tracking process:
  1. Identify trailing requirements at closing
  2. Create document requests with post-close dates
  3. Monitor receipt and escalate if overdue
  4. Update stacking order as received
  5. Flag loan as trailing-complete when done
```

### 10.2 Trailing Document Escalation

**Rule TD-003: Escalation Timeline**
```
Trailing document follow-up:

Day 30: First reminder
Day 45: Second reminder + supervisor notification
Day 60: Escalation to management
Day 75: Investor notification (if required)
Day 90: Critical escalation

Each step:
  - Document attempts in loan notes
  - Contact all relevant parties
  - Escalate within organization
```

---

## 11. Virus Scanning Rules

### 11.1 Scan Requirements

**Rule VS-001: Mandatory Scanning**
```
Virus scanning is mandatory for:
  - All uploaded documents
  - All email-received documents
  - All API-uploaded documents
  - All borrower portal uploads

Scan timing:
  - Scan before any processing
  - Block access until scan complete
  - Maximum scan time: 60 seconds
```

**Rule VS-002: Scan Results Handling**
```
Scan result actions:

'clean': Document safe
  - Proceed with processing
  - Allow access

'infected': Malware detected
  - Quarantine document immediately
  - Notify security team
  - Notify uploader
  - Block all access
  - Delete from primary storage
  - Retain quarantine copy for analysis

'error': Scan failed
  - Retry scan (3 attempts)
  - Manual security review if fails
  - Block access until resolved
```

---

## 12. Business Rule Exceptions

### 12.1 Override Capabilities

**Rule EX-001: Document Expiration Override**
```
Override requirements:
  - Permission: documents:override_expiration
  - Written justification required
  - Maximum 90-day extension
  - Supervisor approval for critical documents
  - Logged in audit trail
```

**Rule EX-002: Stacking Order Override**
```
Override capabilities:
  - Waive required items (with permission)
  - Override position in stacking order
  - Add items not in template
  - Mark items as not applicable

Restrictions:
  - Cannot override investor-mandated items
  - Cannot override regulatory requirements
  - All overrides logged with justification
```

---

## 13. Error Handling

### 13.1 Processing Errors

**Rule EH-001: Classification Errors**
```
When classification fails:
  1. Retry classification (2 attempts)
  2. If persistent failure:
     - Mark classification_status = 'failed'
     - Add to manual classification queue
     - Notify user
  3. Log error details for debugging
```

**Rule EH-002: Extraction Errors**
```
When extraction fails:
  1. Retry extraction (2 attempts)
  2. If persistent failure:
     - Mark extraction_status = 'failed'
     - Add to manual review queue
     - Document remains usable
  3. Partial extraction results preserved
```

**Rule EH-003: eSign Errors**
```
When eSign operation fails:
  1. Log error details
  2. Retry if transient error (network, timeout)
  3. Alert user if persistent
  4. Provide manual fallback instructions
  5. Never silently fail sending documents
```

---

## 14. Validation Rules Summary

### 14.1 Document Validation Matrix

| Validation | Trigger | Failure Action |
|------------|---------|----------------|
| File size | Upload | Reject upload |
| File type | Upload | Reject upload |
| Virus scan | Upload complete | Quarantine |
| Classification | After scan | Queue for manual |
| Extraction | After classify | Queue for review |
| Expiration | Daily job | Tag expired |
| Review required | After classify | Add to queue |

---

## Appendix A: Document Type Expiration Reference

| Document Type | Default Expiration | Expiration Type | Extendable |
|---------------|-------------------|-----------------|------------|
| Pay Stub | 30 days | from_document_date | Yes |
| Bank Statement | 60 days | from_document_date | Yes |
| VOE Written | 30 days | from_document_date | Yes |
| VOE Verbal | 10 days | from_closing_date | Limited |
| Appraisal | 120 days | from_document_date | Yes |
| Credit Report | 120 days | from_document_date | No |
| Tax Return | None | - | - |
| W-2 | None | - | - |
| Title Commitment | 30 days | from_closing_date | Yes |

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
