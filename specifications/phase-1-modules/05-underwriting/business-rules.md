# Module 05: Underwriting Workstation - Business Rules

## Overview

This document defines the comprehensive business rules governing the Underwriting Workstation module. These rules ensure consistent, compliant, and efficient underwriting decisions across all loan products.

---

## 1. Queue Priority Rules

### 1.1 Priority Score Calculation

The queue priority score is calculated on a scale of 0-1000 to determine work order.

#### Base Score: 500

#### Priority Factors and Weights

| Factor | Points | Condition |
|--------|--------|-----------|
| **Rate Lock Expiration** | | |
| Lock expired | +200 | Lock expiration date <= today |
| Lock expiring <= 3 days | +150 | 1-3 days until expiration |
| Lock expiring <= 7 days | +100 | 4-7 days until expiration |
| Lock expiring <= 14 days | +50 | 8-14 days until expiration |
| **Closing Date** | | |
| Closing in <= 7 days | +150 | 1-7 days until closing |
| Closing in <= 14 days | +100 | 8-14 days until closing |
| Closing in <= 21 days | +50 | 15-21 days until closing |
| **SLA Deadline** | | |
| SLA breached | +100 | SLA deadline passed |
| SLA <= 4 hours | +75 | 0-4 hours until breach |
| SLA <= 8 hours | +50 | 4-8 hours until breach |
| SLA <= 24 hours | +25 | 8-24 hours until breach |
| **Borrower/Loan Factors** | | |
| VIP borrower | +50 | Borrower flagged as VIP |
| Loan officer priority | +5 per level | 0-5 scale (max +25) |
| Return/Rework | +20 per return | Files returned for corrections |
| **Loan Amount** | | |
| Jumbo (>= $1M) | +30 | Large loan size |
| High balance (>= $500K) | +15 | Above average loan size |
| **AUS Recommendation** | | |
| Clean approval | +10 | Approve/Eligible or Accept |
| Complex/Manual | -10 | Refer, Caution, Manual UW |

#### Priority Level Mapping

| Priority Level | Score Range | Visual Indicator |
|----------------|-------------|------------------|
| Critical | 800-1000 | Red |
| High | 650-799 | Orange |
| Normal | 400-649 | Yellow |
| Low | 0-399 | Green |

### 1.2 Priority Override Rules

**BR-QUEUE-001**: Supervisors and above may manually override priority level.

**BR-QUEUE-002**: Priority overrides must include documented reason.

**BR-QUEUE-003**: System shall auto-escalate to Critical when:
- Lock expires within 24 hours
- Closing date is within 48 hours
- SLA is breached

**BR-QUEUE-004**: Priority recalculates automatically:
- Every 15 minutes for active queue items
- Immediately upon data changes affecting priority factors
- When lock or closing dates are modified

---

## 2. Assignment Rules

### 2.1 Workload Balancing

**BR-ASSIGN-001**: Auto-assignment shall distribute work based on:
1. Current queue count vs. capacity (primary factor)
2. Required specialty match (mandatory)
3. Authority level match (mandatory)
4. Historical throughput (secondary factor)

**BR-ASSIGN-002**: Maximum queue capacity by role:

| Role | Default Capacity | Adjustable Range |
|------|------------------|------------------|
| Junior Underwriter | 25 | 15-35 |
| Underwriter | 40 | 30-50 |
| Senior Underwriter | 50 | 40-60 |
| Supervisor | 30 | 20-40 |
| Manager | 15 | 10-25 |

**BR-ASSIGN-003**: Files shall not be auto-assigned to underwriters who:
- Are at or above capacity
- Are marked unavailable
- Are on PTO
- Lack required specialty certification
- Lack required authority level for loan amount/type

### 2.2 Specialty Requirements

**BR-ASSIGN-004**: Specialty certification required for:

| Loan Type | Required Certification |
|-----------|----------------------|
| Conventional | Conventional Underwriting |
| FHA | FHA/HUD Certification |
| VA | VA Underwriting Certification |
| USDA | USDA/RD Certification |
| Jumbo | Jumbo/Non-Conforming |
| Non-QM | Non-QM Certification |
| Renovation | Renovation/203(k) |

**BR-ASSIGN-005**: If no underwriter matches all criteria, escalate to supervisor queue for manual assignment.

### 2.3 Round-Robin Rules

**BR-ASSIGN-006**: Within matched candidates, use weighted round-robin:
1. Underwriter with lowest % of capacity used
2. If tied, underwriter with oldest last assignment
3. If still tied, random selection

**BR-ASSIGN-007**: Files from same borrower/loan officer may be preferentially assigned to same underwriter if available and within capacity.

### 2.4 Reassignment Rules

**BR-ASSIGN-008**: Reassignment allowed when:
- Original underwriter is unavailable for > 24 hours
- Supervisor determines reassignment necessary
- Original underwriter requests reassignment with reason
- File complexity exceeds underwriter authority

**BR-ASSIGN-009**: Upon reassignment:
- All notes and history transfer to new underwriter
- Time tracking resets for new assignment
- Original underwriter receives notification
- Reassignment reason logged for audit

---

## 3. Decision Authority Levels

### 3.1 Authority Matrix

**BR-AUTH-001**: Decision authority by loan characteristics:

| Characteristic | Jr UW | UW | Sr UW | Supervisor | Manager | Director |
|---------------|-------|-----|-------|------------|---------|----------|
| **Loan Amount** | | | | | | |
| Up to $548,250 | Yes | Yes | Yes | Yes | Yes | Yes |
| $548,251 - $822,375 | No | Yes | Yes | Yes | Yes | Yes |
| $822,376 - $1,500,000 | No | No | Yes | Yes | Yes | Yes |
| $1,500,001 - $3,000,000 | No | No | No | Yes | Yes | Yes |
| $3,000,001+ | No | No | No | No | Yes | Yes |
| **LTV** | | | | | | |
| Up to 80% | Yes | Yes | Yes | Yes | Yes | Yes |
| 80.01% - 90% | No | Yes | Yes | Yes | Yes | Yes |
| 90.01% - 95% | No | No | Yes | Yes | Yes | Yes |
| 95.01% - 97% | No | No | No | Yes | Yes | Yes |
| > 97% | No | No | No | No | Yes | Yes |
| **Credit Score** | | | | | | |
| 720+ | Yes | Yes | Yes | Yes | Yes | Yes |
| 680-719 | No | Yes | Yes | Yes | Yes | Yes |
| 640-679 | No | No | Yes | Yes | Yes | Yes |
| 620-639 | No | No | No | Yes | Yes | Yes |
| < 620 | No | No | No | No | Yes | Yes |
| **DTI** | | | | | | |
| Up to 43% | Yes | Yes | Yes | Yes | Yes | Yes |
| 43.01% - 45% | No | Yes | Yes | Yes | Yes | Yes |
| 45.01% - 50% | No | No | Yes | Yes | Yes | Yes |
| > 50% | No | No | No | Yes | Yes | Yes |

### 3.2 Decision Type Authority

**BR-AUTH-002**: Decision type permissions:

| Decision Type | Jr UW | UW | Sr UW | Supervisor | Manager |
|---------------|-------|-----|-------|------------|---------|
| Approve (clean) | Yes | Yes | Yes | Yes | Yes |
| Conditional Approve | Yes | Yes | Yes | Yes | Yes |
| Suspend | Yes | Yes | Yes | Yes | Yes |
| Deny | No | Yes | Yes | Yes | Yes |
| Counter Offer | No | No | Yes | Yes | Yes |
| Approve Exception | No | No | Limited | Yes | Yes |
| Waive Condition | No | No | Limited | Yes | Yes |

### 3.3 Combined Authority Rules

**BR-AUTH-003**: Decision requires authority for ALL applicable factors. If any factor exceeds authority, escalate to next level.

**BR-AUTH-004**: Multiple risk factors compound authority requirements:
- 2 factors at limit: Next authority level required
- 3+ factors at limit: 2 levels above standard required

**BR-AUTH-005**: Layered risk scenarios requiring elevated authority:
- LTV > 90% AND DTI > 45%
- Credit < 680 AND LTV > 80%
- Self-employed AND DTI > 43%
- Investment property AND LTV > 75%

---

## 4. Condition Categories and Timing

### 4.1 Condition Types

**BR-COND-001**: Condition timing categories:

| Type | Code | Timing | Blocking |
|------|------|--------|----------|
| Prior to Approval | PTA | Before approval decision | Yes - Decision |
| Prior to Documents | PTD | Before doc drawing | Yes - Docs |
| Prior to Clear to Close | PTCTC | Before CTC status | Yes - CTC |
| Prior to Funding | PTF | Before funding | Yes - Funding |
| Prior to Purchase | PTP | Before investor purchase | Yes - Purchase |
| Post Closing | PC | After closing, before sale | No |

### 4.2 Condition Categories

**BR-COND-002**: Standard condition categories:

| Category | Description | Default Timing |
|----------|-------------|----------------|
| Credit | Credit history items | PTD |
| Income | Income verification | PTD |
| Employment | Employment verification | PTD |
| Assets | Asset verification | PTD |
| Property | Property/collateral items | PTF |
| Title | Title/ownership items | PTF |
| Insurance | Insurance requirements | PTF |
| Legal | Legal/compliance items | PTD |
| Compliance | Regulatory compliance | PTD |
| Appraisal | Appraisal-related | PTD |
| Documentation | General documentation | PTD |

### 4.3 Condition Severity

**BR-COND-003**: Severity levels and handling:

| Severity | Description | Response Time | Escalation |
|----------|-------------|---------------|------------|
| Critical | Must be resolved immediately | 24 hours | Auto-escalate if not resolved |
| High | Significant issue | 48 hours | Auto-escalate at 36 hours |
| Standard | Normal condition | 5 business days | Alert at 4 days |
| Low | Minor item | 10 business days | Alert at 8 days |

### 4.4 Blocking Rules

**BR-COND-004**: Blocking condition enforcement:
- PTD conditions block document drawing
- PTCTC conditions block Clear to Close status
- PTF conditions block funding
- PTP conditions block investor delivery
- Post-closing conditions do not block

**BR-COND-005**: Blocking override:
- Supervisor approval required to override blocking status
- Must document reason and accept risk
- System logs override for audit

---

## 5. Condition Clearing Requirements

### 5.1 Clearing Methods

**BR-CLEAR-001**: Valid clearing methods:

| Method | Requirements | Authority |
|--------|--------------|-----------|
| Document Received | Document in file satisfying condition | Processor+ |
| Verbal Verification | Written record of verbal confirmation | Underwriter+ |
| System Verified | Automated verification completed | System |
| Waived | Condition requirement waived | Sr UW+ (limited) |
| Not Applicable | Condition does not apply to loan | Underwriter+ |
| Exception Approved | Approved exception in lieu of clearing | Per exception authority |

### 5.2 Document Review Standards

**BR-CLEAR-002**: Document acceptance criteria:

| Criterion | Requirement |
|-----------|-------------|
| Legibility | Document must be fully readable |
| Completeness | All required pages present |
| Currency | Within required timeframe |
| Authenticity | No signs of alteration |
| Relevance | Addresses specific condition |

**BR-CLEAR-003**: Document rejection requires:
- Specific rejection reason
- Clear instructions for resubmission
- Notification to responsible party

### 5.3 Clearing Authority

**BR-CLEAR-004**: Clearing authority by condition type:

| Condition Type | Processor | Underwriter | Sr UW | Supervisor |
|----------------|-----------|-------------|-------|------------|
| Income/Employment | No | Yes | Yes | Yes |
| Credit | No | Yes | Yes | Yes |
| Assets | Yes | Yes | Yes | Yes |
| Property | No | Yes | Yes | Yes |
| Title | No | Yes | Yes | Yes |
| Insurance | Yes | Yes | Yes | Yes |
| Compliance | No | Yes | Yes | Yes |
| Appraisal | No | Yes | Yes | Yes |

### 5.4 Waiver Requirements

**BR-CLEAR-005**: Condition waiver requirements:

| Factor | Requirement |
|--------|-------------|
| Authority | Sr Underwriter or higher |
| Documentation | Written justification required |
| Compensating Factors | Must cite alternative evidence |
| Risk Assessment | Must assess impact on file |
| Approval | May require supervisor concurrence |

**BR-CLEAR-006**: Conditions that CANNOT be waived:
- Compliance/regulatory requirements
- Investor hard requirements
- Fraud detection findings
- Material misrepresentation items
- TRID timing conditions

---

## 6. Standard Conditions Library

### 6.1 Conventional Loan Conditions

**BR-STDCOND-001**: Standard PTD conditions for Conventional:

| Code | Condition | Trigger |
|------|-----------|---------|
| CONV-PTD-001 | Final paystub within 30 days of closing | All employed borrowers |
| CONV-PTD-002 | VOE or verbal VOE | DU finding or policy |
| CONV-PTD-003 | Final bank statement | Asset verification |
| CONV-PTD-004 | Gift letter (if applicable) | Gift funds present |
| CONV-PTD-005 | Explanation letter for credit inquiries | Recent inquiries |
| CONV-PTD-006 | 4506-C tax transcript | Income verification |
| CONV-PTD-007 | HOA certification (if applicable) | Condo/PUD |

### 6.2 FHA Loan Conditions

**BR-STDCOND-002**: Additional FHA conditions:

| Code | Condition | Trigger |
|------|-----------|---------|
| FHA-PTD-001 | CAIVRS clearance | All FHA loans |
| FHA-PTD-002 | SSA-89 verification | Social Security income |
| FHA-PTD-003 | VOR (12 months) | Rental history required |
| FHA-PTF-001 | Updated UFMIP disclosure | Before funding |
| FHA-PTF-002 | Final inspection (new construction) | New construction |

### 6.3 VA Loan Conditions

**BR-STDCOND-003**: Additional VA conditions:

| Code | Condition | Trigger |
|------|-----------|---------|
| VA-PTD-001 | COE or SAR | All VA loans |
| VA-PTD-002 | VA Loan Comparison | Refinance transactions |
| VA-PTD-003 | Residual income worksheet | All VA loans |
| VA-PTF-001 | VA NOV | Before funding |
| VA-PTF-002 | Termite inspection | When required by region |

### 6.4 Non-QM Loan Conditions

**BR-STDCOND-004**: Standard Non-QM conditions:

| Code | Condition | Trigger |
|------|-----------|---------|
| NQM-PTD-001 | 12-24 months bank statements | Bank statement program |
| NQM-PTD-002 | CPA letter | Self-employed |
| NQM-PTD-003 | DSCR calculation | DSCR program |
| NQM-PTD-004 | Asset depletion worksheet | Asset depletion program |
| NQM-PTD-005 | ATR documentation | All Non-QM |

### 6.5 Auto-Generation Rules

**BR-STDCOND-005**: Conditions auto-generated from:
- AUS findings (DU/LPA messages)
- Underwriting checklist failures
- Compliance checks
- Investor requirements
- Product matrix requirements

---

## 7. Exception Approval Workflow

### 7.1 Exception Types and Thresholds

**BR-EXCEPT-001**: Exception categories and approval requirements:

| Exception Type | Sr UW Limit | Supervisor Limit | Manager Limit | Committee |
|----------------|-------------|------------------|---------------|-----------|
| **LTV Exception** | | | | |
| Up to 1% over guideline | Yes | Yes | Yes | Yes |
| 1.01% - 2% over | No | Yes | Yes | Yes |
| 2.01% - 5% over | No | No | Yes | Yes |
| > 5% over | No | No | No | Yes |
| **DTI Exception** | | | | |
| Up to 2% over guideline | Yes | Yes | Yes | Yes |
| 2.01% - 5% over | No | Yes | Yes | Yes |
| 5.01% - 7% over | No | No | Yes | Yes |
| > 7% over | No | No | No | Yes |
| **Credit Score** | | | | |
| 1-19 points below | Yes | Yes | Yes | Yes |
| 20-39 points below | No | Yes | Yes | Yes |
| 40-59 points below | No | No | Yes | Yes |
| 60+ points below | No | No | No | Yes |
| **Reserves** | | | | |
| 1-2 months short | Yes | Yes | Yes | Yes |
| 3-4 months short | No | Yes | Yes | Yes |
| 5-6 months short | No | No | Yes | Yes |
| > 6 months short | No | No | No | Yes |

### 7.2 Exception Documentation Requirements

**BR-EXCEPT-002**: Required documentation for all exceptions:

1. **Guideline Reference**
   - Specific guideline section violated
   - Exact requirement being excepted
   - Actual loan characteristic value

2. **Business Justification**
   - Why exception is warranted
   - Borrower-specific circumstances
   - Market/property factors (if applicable)

3. **Compensating Factors**
   - Minimum 2 significant compensating factors required
   - Must be documented and verifiable
   - Must directly offset the risk

4. **Risk Assessment**
   - Default probability impact
   - Loss severity impact
   - Comparison to similar exceptions

### 7.3 Compensating Factors Framework

**BR-EXCEPT-003**: Recognized compensating factors:

| Factor | Significance | Weight |
|--------|--------------|--------|
| Credit score > 720 | Significant | 1.5x |
| Credit score > 760 | Very Significant | 2.0x |
| Reserves > 6 months | Significant | 1.5x |
| Reserves > 12 months | Very Significant | 2.0x |
| DTI < 36% | Moderate | 1.0x |
| DTI < 30% | Significant | 1.5x |
| LTV < 70% | Significant | 1.5x |
| LTV < 60% | Very Significant | 2.0x |
| Employment tenure > 5 years | Moderate | 1.0x |
| Employment tenure > 10 years | Significant | 1.5x |
| No housing payment shock | Moderate | 1.0x |
| Housing payment decrease | Significant | 1.5x |
| Residual income > 125% | Significant | 1.5x |

### 7.4 Exception Workflow Rules

**BR-EXCEPT-004**: Exception workflow stages:

1. **Request** (Underwriter)
   - Document exception request
   - Attach supporting documentation
   - Calculate required approval level

2. **Review** (Assigned Approver)
   - Validate documentation
   - Assess risk
   - Decision within SLA

3. **Escalation** (If Required)
   - Automatic if no response within SLA
   - Manual escalation if approver cannot decide

4. **Decision**
   - Approve, Conditionally Approve, or Deny
   - Document rationale
   - Add any conditions

### 7.5 Exception SLAs

**BR-EXCEPT-005**: Response time requirements:

| Approval Level | Standard SLA | Expedited SLA |
|----------------|--------------|---------------|
| Senior Underwriter | 4 hours | 2 hours |
| Supervisor | 8 hours | 4 hours |
| Manager | 24 hours | 8 hours |
| Committee | 48 hours | 24 hours |

---

## 8. Risk Scoring Algorithm

### 8.1 Overall Risk Score Calculation

**BR-RISK-001**: Risk score components and weights:

| Component | Weight | Score Range |
|-----------|--------|-------------|
| Credit Risk | 25% | 0-1000 |
| Capacity Risk | 25% | 0-1000 |
| Collateral Risk | 20% | 0-1000 |
| Capital Risk | 15% | 0-1000 |
| Compliance Risk | 10% | 0-1000 |
| Fraud Risk | 5% | 0-1000 |

**Formula**: Overall Score = Σ (Component Score × Weight)

### 8.2 Credit Risk Scoring

**BR-RISK-002**: Credit risk factors:

| Factor | Points | Condition |
|--------|--------|-----------|
| **FICO Score** | | |
| 760+ | 950-1000 | Excellent |
| 720-759 | 850-949 | Very Good |
| 680-719 | 700-849 | Good |
| 640-679 | 550-699 | Fair |
| 620-639 | 400-549 | Poor |
| < 620 | 0-399 | Very Poor |
| **Delinquencies** | | |
| None in 24 months | +100 | Clean history |
| 1 x 30 day | -50 | Minor delinquency |
| 2+ x 30 day | -100 | Pattern |
| 60+ day | -200 | Serious delinquency |
| 90+ day | -300 | Severe delinquency |
| **Bankruptcy/Foreclosure** | | |
| None | 0 | No events |
| > 7 years | -100 | Aged event |
| 4-7 years | -200 | Seasoned event |
| 2-4 years | -400 | Recent event |
| < 2 years | -600 | Very recent |

### 8.3 Capacity Risk Scoring

**BR-RISK-003**: Capacity (DTI) risk factors:

| DTI Range | Base Score | Adjustment |
|-----------|------------|------------|
| < 30% | 950-1000 | None |
| 30-36% | 850-949 | None |
| 36-43% | 700-849 | -50 if self-employed |
| 43-45% | 550-699 | -100 if self-employed |
| 45-50% | 400-549 | -150 if self-employed |
| > 50% | 0-399 | -200 if self-employed |

Additional factors:
- Stable income history: +50 to +100
- Income trending down: -100 to -200
- Single income source: -50
- Commission > 25%: -75

### 8.4 Collateral Risk Scoring

**BR-RISK-004**: Collateral risk factors:

| Factor | Points | Condition |
|--------|--------|-----------|
| **LTV** | | |
| < 60% | 950-1000 | Very Low Risk |
| 60-70% | 850-949 | Low Risk |
| 70-80% | 700-849 | Moderate Risk |
| 80-90% | 550-699 | Elevated Risk |
| 90-95% | 400-549 | High Risk |
| > 95% | 0-399 | Very High Risk |
| **Property Type** | | |
| SFR | 0 | No adjustment |
| Condo/Townhouse | -25 | Minor adjustment |
| 2-4 Unit | -50 | Moderate adjustment |
| Manufactured | -100 | Higher risk |
| Non-warrantable Condo | -150 | Elevated risk |
| **Occupancy** | | |
| Primary | 0 | No adjustment |
| Second Home | -75 | Moderate adjustment |
| Investment | -150 | Higher risk |

### 8.5 Risk Rating Mapping

**BR-RISK-005**: Risk score to rating mapping:

| Score Range | Rating | Action |
|-------------|--------|--------|
| 850-1000 | Very Low | Auto-approve eligible |
| 700-849 | Low | Standard underwrite |
| 550-699 | Moderate | Enhanced review |
| 400-549 | Elevated | Senior underwriter required |
| 250-399 | High | Supervisor approval required |
| 0-249 | Very High | Exception/decline |

---

## 9. AI Recommendation Confidence Thresholds

### 9.1 Confidence Levels

**BR-AI-001**: AI confidence level definitions:

| Confidence Level | Score Range | Interpretation |
|------------------|-------------|----------------|
| Very High | 0.90-1.00 | Strong recommendation |
| High | 0.75-0.89 | Good recommendation |
| Medium | 0.60-0.74 | Moderate confidence |
| Low | 0.40-0.59 | Weak recommendation |
| Very Low | 0.00-0.39 | Not reliable |

### 9.2 AI Recommendation Usage Rules

**BR-AI-002**: Confidence-based action requirements:

| Confidence | Approval Rec | Denial Rec | Other |
|------------|--------------|------------|-------|
| Very High | May accept without review | Requires UW review | Standard review |
| High | Quick review sufficient | Requires UW review | Standard review |
| Medium | Standard review | Requires Sr UW review | Enhanced review |
| Low | Enhanced review | Requires supervisor review | Senior review |
| Very Low | Ignore recommendation | Ignore recommendation | Ignore |

### 9.3 AI Override Documentation

**BR-AI-003**: When overriding AI recommendation:

| Confidence Overridden | Documentation Required |
|-----------------------|------------------------|
| Very High | Detailed explanation required |
| High | Explanation with specific factors |
| Medium | Brief explanation |
| Low/Very Low | No documentation required |

### 9.4 AI Feedback Requirements

**BR-AI-004**: Feedback requirements for model improvement:

- All Very High confidence overrides require feedback
- Random sample of High confidence decisions require feedback
- All denial recommendations that were approved require feedback
- All approval recommendations that were denied require feedback

---

## 10. Counter-Offer Rules

### 10.1 Counter-Offer Eligibility

**BR-COUNTER-001**: Counter-offer allowed when:
- Loan does not meet program requirements as submitted
- Modification to terms would make loan eligible
- Borrower financial capacity supports modified terms
- Property supports modified loan structure

**BR-COUNTER-002**: Counter-offer NOT allowed when:
- Fundamental eligibility issue (not resolvable by term changes)
- Fraud or material misrepresentation
- Regulatory/compliance violation
- Borrower unable to qualify under any program

### 10.2 Counter-Offer Parameters

**BR-COUNTER-003**: Allowable counter-offer modifications:

| Parameter | Maximum Modification |
|-----------|---------------------|
| Loan Amount | Reduction up to 20% |
| Interest Rate | Increase up to 0.50% |
| Down Payment | Increase requirement |
| Loan Term | Standard terms only |
| LTV | Reduction to program max |
| DTI | Reduction via amount adjustment |

### 10.3 Counter-Offer Authority

**BR-COUNTER-004**: Authority requirements:

| Modification Type | Authority |
|-------------------|-----------|
| Loan amount reduction < 10% | Senior Underwriter |
| Loan amount reduction 10-20% | Supervisor |
| Rate increase | Manager |
| Program change | Supervisor |
| Multiple modifications | Manager |

### 10.4 Counter-Offer Expiration

**BR-COUNTER-005**: Counter-offer timing:
- Standard expiration: 7 calendar days
- Expedited (rate lock): 3 calendar days
- Maximum extension: 14 calendar days total
- Extension requires supervisor approval

### 10.5 Counter-Offer Response Handling

**BR-COUNTER-006**: Response processing:

| Response | Action |
|----------|--------|
| Accepted | Proceed with modified terms |
| Rejected | Move to denial workflow |
| Modified | Requires new underwrite |
| Expired | Move to denial workflow |
| No Response | Follow up then expire |

---

## 11. Second Review Requirements

### 11.1 Mandatory Second Review Triggers

**BR-REVIEW-001**: Second review required for:

| Trigger | Reviewer Level |
|---------|----------------|
| Loan amount > $1,000,000 | Senior Underwriter |
| LTV > 95% | Senior Underwriter |
| DTI > 48% | Senior Underwriter |
| Credit score < 640 | Senior Underwriter |
| Manual underwrite | Supervisor |
| Exception approved | Per exception level |
| Non-QM product | Supervisor |
| Investment property > $750K | Supervisor |
| New underwriter (< 6 months) | Assigned mentor |
| Prior fraud flag on file | Compliance |
| Fair lending flag | Compliance |

### 11.2 Second Review Process

**BR-REVIEW-002**: Second review requirements:
- Review decision and supporting documentation
- Verify calculations and findings
- Confirm authority compliance
- Validate conditions are appropriate
- Concur, override, or escalate

### 11.3 Override Rules

**BR-REVIEW-003**: Second reviewer override:
- Must have equal or higher authority
- Must document override reason
- Override becomes primary decision
- Original underwriter notified

---

## 12. Underwriter Performance Metrics

### 12.1 Key Performance Indicators

**BR-PERF-001**: Tracked metrics:

| Metric | Target | Measurement |
|--------|--------|-------------|
| Decisions per day | 6-8 | Daily average |
| SLA compliance | > 95% | % within SLA |
| Decision quality | > 98% | QC pass rate |
| Condition accuracy | > 95% | No invalid conditions |
| Pull-through rate | > 85% | Approvals that fund |
| First touch resolution | > 70% | Complete on first review |

### 12.2 Quality Metrics

**BR-PERF-002**: Quality measurements:

| Quality Indicator | Target | Impact |
|-------------------|--------|--------|
| QC defects | < 2% | Performance rating |
| Early payment default | < 0.5% | Bonus eligibility |
| Investor suspense | < 5% | Authority review |
| Buyback rate | < 0.25% | Authority review |
| Fraud miss rate | 0% | Immediate review |

---

## 13. Audit and Compliance Rules

### 13.1 Documentation Requirements

**BR-AUDIT-001**: All decisions must include:
- Complete loan analysis
- Clear decision rationale
- Condition justification
- Risk assessment
- Compensating factor documentation (if applicable)
- Exception documentation (if applicable)

### 13.2 Retention Requirements

**BR-AUDIT-002**: Record retention:

| Record Type | Retention Period |
|-------------|------------------|
| Decision records | 7 years minimum |
| Credit memos | Permanent |
| Exception requests | Permanent |
| Condition history | 7 years |
| Underwriter notes | 7 years |
| AI recommendations | 5 years |

### 13.3 Fair Lending Compliance

**BR-AUDIT-003**: Fair lending requirements:
- Consistent application of criteria
- Document all discretionary decisions
- Regular statistical analysis of decisions
- Training documentation
- Exception pattern monitoring

---

## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-01-15 | System Architect | Initial specification |
