# Data Quality and Governance

## Overview
Data Quality and Governance establishes the standards, processes, and controls to ensure Provider Data Management maintains accurate, consistent, and timely provider information across all systems. This includes governance structures, data quality metrics, remediation processes, and continuous improvement mechanisms.

---

## Data Governance Framework

### Governance Roles and Responsibilities

**Data Governance Officer (Steward)**
- Establishes data quality standards and metrics
- Defines data ownership and stewardship
- Oversees master data management
- Approves data policy changes
- Reviews compliance metrics monthly
- Escalates data quality issues

**Data Custodian (Operations)**
- Implements data governance policies
- Manages data collection and entry processes
- Performs daily quality monitoring
- Executes remediation procedures
- Maintains data documentation
- Supports compliance audits

**Data Owner (Business)**
- Approves data definitions and standards
- Authorizes data access and use
- Resolves data disputes and escalations
- Signs off on policy changes
- Participates in governance reviews

**Data Quality Analyst**
- Monitors data quality metrics
- Identifies and logs data issues
- Performs root cause analysis
- Recommends process improvements
- Tracks remediation progress
- Reports metrics to governance

---

## Data Quality Dimensions

### 1. Accuracy

**Definition:** Data conforms to actual, authoritative source values

**Measurement:**
- Comparison to primary source data (NPPES, state medical boards, DEA)
- Sampling: Random sample of 100 provider records monthly
- Accuracy rate = (Matching records / Total sample) × 100

**Target:** ≥98% accuracy for Tier 1 data; ≥95% for Tier 2

**Key Data Elements:**
- NPI matches NPPES
- License number matches state board
- License status current
- DEA registration active
- Address matches NPPES or facility records

**Common Accuracy Issues:**
- Name variations (middle name, suffix, maiden name)
- Address discrepancies (ZIP code, apartment number)
- Credential status misalignment (expired but marked active)
- Duplicate records with conflicting data

---

### 2. Completeness

**Definition:** All required data elements are populated with non-null values

**Measurement:**
- Count of null/missing values by field
- Completeness score = (Fields with values / Total required fields) × 100

**Target:** 100% completeness for Tier 1 fields; ≥98% for Tier 2

**Tier 1 Required Fields:**
- NPI, license number, primary specialty, license status, network status, primary address

**Tier 2 Required Fields:**
- First name, last name, phone, email, malpractice insurance status

**Completeness Audit:**
- Monthly report by field and provider
- Root cause analysis for <95% fields
- Remediation plan with ownership and timeline

---

### 3. Consistency

**Definition:** Data is uniform across all systems and representations

**Measurement:**
- Cross-system comparisons (PMS vs. Claims System vs. Member Portal)
- Consistency score = (Matching records / Total records) × 100

**Target:** 99% consistency between systems

**Consistency Checks:**
- Provider name matches across systems
- Address consistent across locations
- NPI matches everywhere it appears
- Specialty codes standardized (NUCC)
- Network status aligned with credentialing status

**Discrepancy Resolution:**
- Identify system of record (PMS is primary)
- Update secondary systems to match
- Document change rationale
- Notify affected systems/users

---

### 4. Timeliness

**Definition:** Data reflects current state and is updated within acceptable intervals

**Measurement:**
- LastUpdatedDate compared to current date
- Update frequency by data type

**Target:** Critical data updated within 24 hours; routine data within 1 week

**Update Frequency Requirements:**
- License status: Quarterly (primary source)
- DEA status: Quarterly (primary source)
- Malpractice insurance: Annual (on-demand as needed)
- Address: Weekly (routine changes)
- Network status: Real-time (credentialing/terminations)
- Board certification: Annual (during re-credentialing)

**Stale Data Monitoring:**
- Data >30 days old flagged for review
- Data >90 days old quarantined from publication
- Automated alerts for approaching expiration dates

---

### 5. Validity

**Definition:** Data conforms to specified format and business rules

**Measurement:**
- Validation test pass rate
- Validity score = (Valid records / Total records) × 100

**Target:** 99% validity for all data

**Format Validation:**
- NPI: 10 digits only
- Phone: 10 digits + area code (E.164 format)
- Email: RFC 5322 format
- Date: YYYY-MM-DD format, no future dates
- State code: 2-letter USPS abbreviation
- ZIP code: 5 or 9 digits (USPS format)

**Business Rule Validation:**
- License issue date < expiration date
- Network join date < current date
- Provider age ≥18 years (from DOB)
- At least one address required
- At least one language specified
- DEA date < expiration date

---

## Data Quality Monitoring

### Real-Time Monitoring

**Automated Checks:**
- Validation checks on data entry (form submission)
- Mandatory field checks (prevents incomplete records)
- Format validation (phone, email, dates)
- Cross-field validation (address city/state/ZIP consistency)
- Duplicate detection (NPI, license number)

**Alert Triggers:**
- Invalid format: Alert data entry staff immediately
- Missing required field: Reject form submission
- Duplicate record: Flag for merge review
- Credential expiration: Automatic alert at 90 days pre-expiration

### Periodic Monitoring

**Daily Batch Quality Checks:**
- Run automated validation suite against all provider records
- Generate quality report: valid, at-risk, non-compliant
- Queue at-risk records for remediation
- Alert quality team of new issues

**Weekly Quality Review:**
- Analyze trends in data quality issues
- Identify patterns (e.g., data entry errors by user)
- Prioritize remediation efforts
- Assess impact on directory publication

**Monthly Quality Audit:**
- Detailed analysis of accuracy against primary sources
- Sample-based verification (100 records minimum)
- Completeness and consistency assessment
- Trend analysis and reporting

### Quality Dashboards

**Real-Time Dashboard (Operations):**
- Current quality score by provider
- Issues by category (accuracy, completeness, timeliness)
- Records ready for publication
- Quarantined/at-risk records
- Remediation status tracking

**Executive Dashboard (Leadership):**
- Trend chart: Quality score over time
- Comparison to targets and SLAs
- Issue hot spots (top 10 recurring issues)
- Remediation progress by category
- Impact metrics (records affected, publication delays)

---

## Data Quality Standards

### Data Quality Score Calculation

```
DQS = (Completeness × 0.40) + (Accuracy × 0.40) + (Timeliness × 0.20)

Where:
  Completeness = (Fields with values / Required fields) × 100
  Accuracy = (Primary source matches / Verified fields) × 100
  Timeliness = (Recent updates / Required update frequency) × 100
```

**Score Interpretation:**
- 80-100: Publishable; ready for directory
- 70-79: Publishable with caution; flag for review
- <70: Not publishable; quarantine and remediate

### Quality Thresholds by Data Type

| Data Type | Tier | Completeness | Accuracy | Timeliness |
|---|---|---|---|---|
| NPI | 1 | 100% | 100% | 1 week |
| License | 1 | 100% | 100% | 3 months |
| Specialty | 1 | 100% | 100% | 1 year |
| Address | 2 | 100% | 95% | 1 week |
| Phone | 2 | 100% | 95% | 1 month |
| DEA | 1 | 95% | 100% | 3 months |
| Malpractice | 1 | 100% | 100% | 1 year |

---

## Data Quality Issues and Remediation

### Common Data Quality Issues

1. **Duplicate Records**
   - Cause: Multiple entries for same provider (NPI)
   - Detection: Automated duplicate detection on NPI, license #
   - Resolution: Merge records, consolidate history
   - Prevention: Pre-submission duplicate check

2. **Credential Expiration**
   - Cause: Lapsed renewal or provider failure to submit
   - Detection: Automated 90-day pre-expiration alert
   - Resolution: Follow up with provider; suspend if expired
   - Prevention: Proactive renewal notifications

3. **Address Mismatch**
   - Cause: Provider moves; data entry error
   - Detection: Compare to NPPES quarterly
   - Resolution: Verify with provider; update if accurate
   - Prevention: USPS verification on entry

4. **Missing Secondary Data**
   - Cause: Optional fields not completed during onboarding
   - Detection: Completeness score <100% for Tier 2 fields
   - Resolution: Follow up with provider for supplemental data
   - Prevention: Provide data entry assistance; clear instructions

5. **Status Misalignment**
   - Cause: Provider network status not updated per credentialing status
   - Detection: Automated consistency checks
   - Resolution: Manual status update with documentation
   - Prevention: Automated status updates based on credentialing

### Remediation Process

**Step 1: Detection & Classification**
- Identify data quality issue via automated checks or manual review
- Classify by type and severity
- Assess impact (directory publication, claims processing, member access)
- Determine priority (critical, high, medium, low)

**Step 2: Root Cause Analysis**
- Investigate source of issue (data entry error, system failure, external data mismatch)
- Determine if systemic (affecting many records) or isolated
- Document findings
- Assign ownership for remediation

**Step 3: Remediation Planning**
- Develop remediation approach (data correction, process change, training)
- Estimate effort and timeline
- Identify required approvals
- Communicate plan to stakeholders

**Step 4: Execution**
- Implement remediation per plan
- Document all changes with justification
- Verify corrections (re-verify against primary source if accuracy issue)
- Update audit trail

**Step 5: Validation & Closure**
- Re-test data quality score post-remediation
- Confirm target thresholds met
- Document completion
- Close issue tracking ticket

**Step 6: Prevention**
- Assess process improvements to prevent recurrence
- Update data entry forms, validation rules, training
- Implement systematic control if applicable

---

## Data Governance Policies

### Data Ownership

**Provider Data Ownership:** Chief Medical Officer
- Responsible for accuracy and completeness of provider information
- Approves major data model changes
- Escalates regulatory compliance issues

**Credentialing Data Ownership:** Director of Credentialing
- Owns credentialing files and verification documentation
- Approves credentialing decisions and workflows
- Maintains 10-year retention compliance

**Data Quality Ownership:** Data Governance Officer
- Establishes quality standards and metrics
- Owns quality monitoring and reporting
- Drives continuous improvement initiatives

### Data Access and Authorization

- Only staff with documented business need may access provider data
- Access levels: Read, Write (update), Delete (restricted)
- Role-based access controls (RBAC) enforced
- Access reviewed quarterly; revoked when role changes
- Audit logging of all data access

### Data Retention Policy

- **Active Provider Records:** Maintained indefinitely
- **Credentialing Files:** 10 years (NCQA requirement)
- **Historical Records:** 7 years post-termination
- **Audit Logs:** 6 years minimum (HIPAA requirement)
- **Archived Data:** Encrypted and segregated from production

---

## Continuous Improvement

### Quality Improvement Initiatives

**Annual Quality Goals:**
- Reduce data quality issues by 20%
- Increase accuracy from 96% to 98%
- Reduce remediation time by 25%
- Achieve 99% consistency across systems

**Process Improvements:**
- Enhance validation rules to catch errors earlier
- Improve data entry training and tools
- Automate manual verification steps
- Expand real-time data quality checks

### Performance Metrics and Reporting

**KPIs Tracked:**
- Average data quality score
- % Records above quality thresholds
- Accuracy by data type
- Completeness by field
- Time to remediate issues
- Recurring issue trends
- Publication readiness rate

**Reporting Frequency:**
- Daily: Quality score updates, at-risk records
- Weekly: Quality trends, remediation status
- Monthly: Comprehensive audit and analysis
- Quarterly: Executive dashboard and trend analysis

---

## References

- [SOURCE: Data Management Association (DAMA)] – Data governance framework
- [SOURCE: ISO 8601] – Date and time format standards
- [SOURCE: NIST] – Data quality and governance practices
- [SOURCE: HIPAA] – Data retention and access controls
