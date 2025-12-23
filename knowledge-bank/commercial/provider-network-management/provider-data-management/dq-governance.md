# Data Quality and Governance

## Overview
This section establishes data quality standards, governance policies, and procedures to ensure provider data accuracy, consistency, completeness, and compliance across all systems and processes.

---

## Data Quality Framework

### Data Quality Dimensions

**Accuracy:** Data correctly represents the real-world entity  
**Completeness:** All required data elements are populated  
**Consistency:** Data is uniform across systems and processes  
**Timeliness:** Data reflects current information within defined SLAs  
**Validity:** Data conforms to format and business rule standards  
**Uniqueness:** No duplicate records for same provider

### Data Quality Standards by Tier

**Tier 1 (Critical) - 100% Accuracy Target:**
- NPI – must be valid per NPPES
- License number – must match state medical board records exactly
- License status – must reflect current state board status
- Network status – must be accurate representation of participation
- Primary specialty code – must be valid NUCC code

**Tier 2 (Required) - 98% Accuracy Target:**
- Provider name – must match license or NPPES exactly
- Address – must match current address on file
- Phone number – must be working, current number
- Credential status – must accurately reflect current credentials
- Facility affiliation – must accurately reflect current privileges

**Tier 3 (Enrichment) - 90% Accuracy Target:**
- Biography/description – informational; less critical
- Languages spoken – helpful but non-critical
- Hospital affiliations – supporting information
- Photo – visual enhancement only
- Accepting patients status – best-effort

---

## Data Governance Structure

### Data Governance Roles

**Data Steward (Provider Data Governance Officer)**
- Develop and maintain data quality standards
- Monitor data quality metrics and trends
- Lead data audit and remediation efforts
- Establish data governance policies
- Manage master data definitions
- Escalate critical data quality issues
- Report to: Chief Data Officer

**Data Owner (Network Operations Director)**
- Accountable for data quality
- Approve data governance policies
- Allocate resources for data management
- Receive quality metrics reporting
- Approve remediation exceptions
- Report to: VP of Operations

**Data Custodian (Provider Data Administrator)**
- Execute data governance policies
- Perform data validation and cleansing
- Investigate data quality issues
- Document corrections and audit trail
- Maintain data systems and infrastructure
- Report to: Manager of Provider Operations

**Data Users (Clinical and Operational Staff)**
- Use data according to policies
- Report data quality issues
- Provide feedback on data usability
- Comply with data security requirements
- Participate in data quality training

### Data Governance Meetings

**Weekly Operations Review:**
- Review data quality metrics from previous week
- Identify emerging issues or trends
- Discuss urgent remediation items
- Participants: Data Custodians, Operations Manager

**Monthly Steering Committee:**
- Strategic data quality review
- Discuss systemic issues and root causes
- Approve policy changes
- Review compliance status
- Participants: Data Steward, Data Owner, Operations Manager, IT Director

**Quarterly Business Review:**
- Executive-level data quality reporting
- Trend analysis and forecasting
- Risk assessment and mitigation
- Budget and resource planning
- Participants: Data Owner, Executive Leadership, Finance

---

## Data Quality Rules and Validation

### Automated Validation Rules

**Rule Type: Format Validation**
- NPI: Exactly 10 numeric digits
- License Number: State-specific format (e.g., CA: "A" + 6 digits)
- Phone: US format (XXX) XXX-XXXX
- ZIP Code: 5-digit or ZIP+4 format
- Email: Standard email format (RFC 5322)

**Rule Type: Reference Data Validation**
- Specialty code: Must exist in current NUCC taxonomy
- State code: Must be valid US postal abbreviation
- Network status: Must be in approved enumeration
- License status: Must be current or recently expired (<90 days)

**Rule Type: Business Rule Validation**
- At least one active location per active provider
- License expiration cannot be in past (triggers alerts at 120 days)
- Primary location must have complete address
- Board certification status requires specialty code matching
- Facility affiliation must have valid NPI

**Rule Type: Cross-System Consistency**
- Provider name consistent across PMS and credentialing system
- Address matches between NPPES and internal system
- License number matches state medical board records
- DEA status matches federal database
- Network status aligns with contract dates

### Manual Review Processes

**Escalation Triggers:**
- >1% failure rate on validation rules (investigate root cause)
- Data quality score <80/100 (initiate remediation)
- Critical data missing (license expiration, network status)
- Conflicting data between systems
- Provider dispute or complaint
- Regulatory audit findings

**Investigation Process:**
1. Data quality alert generated and logged
2. Data Analyst investigates root cause
3. Determine if provider, system, or process issue
4. Document findings and evidence
5. Implement correction or process improvement
6. Monitor for recurrence

---

## Master Data Management

### Provider Master Data Hierarchy

**Single Source of Truth:**
- Provider Management System (PMS) = primary authoritative system
- Credentialing System = authoritative for credential status only
- Directory System = published/distribution only (read-only)
- Claims System = read-only reference copy

**Master Record Maintenance:**
- All provider updates flow through PMS first
- Changes propagate to secondary systems via APIs
- Audit trail maintained in PMS for all changes
- Historic changes preserved (not overwritten)
- Soft deletes used (status change, not deletion)

### Data Lineage and Audit Trail

**Audit Trail Requirements:**
- All create, update, delete operations logged
- User ID captured for each operation
- Timestamp recorded (yyyy-MM-dd HH:mm:ss with timezone)
- Before/after values captured for modifications
- Business justification or change reason (required)
- System or user initiated (tracked separately)

**Audit Log Content:**
```
Timestamp: 2024-01-15T14:30:00Z
User: usr_admin_123
Operation: Update
Entity: Provider
Record ID: provider_12345
Changed Fields:
  - network_status: "Pending" → "Active"
  - verified_date: null → "2024-01-15T14:30:00Z"
  - verified_by: null → "usr_credential_456"
Justification: Credentialing approved by Medical Director
```

**Log Retention:** Minimum 6 years per HIPAA; longer for compliance cases

---

## Data Quality Metrics and Reporting

### Key Performance Indicators (KPIs)

| Metric | Target | Frequency | Owner |
|--------|--------|-----------|-------|
| Data Completeness | 100% Tier 1, 98% Tier 2 | Daily | Data Custodian |
| Data Accuracy | 100% Tier 1, 98% Tier 2 | Daily | Data Custodian |
| NPI Validation Rate | 100% active providers | Weekly | Data Custodian |
| License Verification Current | 100% | Monthly | Credentialing |
| Directory Accuracy | ≥95% per NCQA | Monthly | Data Steward |
| Validation Pass Rate | ≥99% | Daily | Data Custodian |
| Average Time to Fix | <24 hours | Weekly | Operations Manager |
| Exception Rate | <1% | Weekly | Data Custodian |

### Quality Score Calculation

**Overall Data Quality Score = (Accuracy + Completeness + Consistency) / 3**

- Accuracy Score = (Records passing validation / Total records) × 100
- Completeness Score = (Fields populated / Required fields) × 100
- Consistency Score = (Cross-system matches / Total records) × 100

**Grading Scale:**
- 95-100: Excellent (minimal issues)
- 90-94: Good (minor issues; routine remediation)
- 80-89: Acceptable (moderate issues; attention needed)
- 70-79: Poor (significant issues; remediation required)
- <70: Unacceptable (critical issues; immediate action required)

### Reporting

**Daily Dashboard:**
- Real-time quality metrics
- Exception count and severity
- Validation failure rates
- Correction in-flight status

**Weekly Report:**
- Quality score and trend
- Top exception types and root causes
- Remediation actions and completion status
- Upcoming data quality initiatives

**Monthly Executive Summary:**
- Quality performance vs. targets
- Trend analysis (3-month moving average)
- Risk assessment and mitigation
- Staffing and resource needs

---

## Data Quality Improvement Plan

### Continuous Improvement Process

**PDCA Cycle (Plan-Do-Check-Act):**

**Plan:**
- Identify data quality issues or improvement opportunities
- Analyze root causes
- Develop improvement plan with specific actions
- Define success metrics and timeline

**Do:**
- Implement improvement actions
- Update processes or systems
- Monitor implementation progress
- Document changes

**Check:**
- Measure results against success metrics
- Verify process changes are working
- Collect feedback from users
- Assess impact on data quality

**Act:**
- Standardize if successful
- Adjust if needed
- Document lessons learned
- Share best practices

### Common Quality Issues and Remediation

**Issue: Duplicate Provider Records**
- Root Cause: Same provider enrolled multiple times
- Detection: Automated fuzzy matching on name + NPI
- Resolution: Merge records; consolidate locations; audit trail
- Prevention: Enhanced validation on onboarding; CAQH matching

**Issue: Outdated License Expiration Dates**
- Root Cause: Provider doesn't notify of renewal; system not updated
- Detection: Monthly license status check against state boards
- Resolution: Send provider notice; request renewal verification
- Prevention: 120-day alert before expiration; automated renewal verification

**Issue: Specialty Code Mismatches**
- Root Cause: NUCC code set changes annually; outdated codes in system
- Detection: Quarterly NUCC update; validation against current codes
- Resolution: Update provider specialty codes; Medical Director review
- Prevention: Annual NUCC update; change management process

**Issue: Address/Contact Accuracy**
- Root Cause: Provider relocates; doesn't notify; system not updated
- Detection: Quarterly address validation via USPS; member feedback
- Resolution: Contact provider; request confirmation/update
- Prevention: Annual provider attestation; change notification requirement

---

## Data Governance Policies

### Policy 1: Data Entry Standards
- **Requirement:** All data entered must follow defined formats and business rules
- **Responsibility:** Data entry staff must follow validation protocols
- **Training:** Annual data entry training; quarterly refresher
- **Enforcement:** Weekly quality audits; performance metrics tied to accuracy

### Policy 2: Change Management
- **Requirement:** All data changes must follow change control process
- **Request:** Submit change request with justification
- **Approval:** Manager approval for standard changes; Director approval for critical
- **Validation:** QA review before publication; testing in staging environment
- **Documentation:** Complete change log with before/after values

### Policy 3: Access Control
- **Principle:** Principle of least privilege; access only what needed for job
- **Role-Based:** Access granted based on job role and responsibility
- **Monitoring:** Quarterly access reviews; unused access removed
- **Audit:** All access logged; suspicious activity escalated

### Policy 4: Data Retention and Archival
- **Active Records:** Maintained in production system indefinitely while active
- **Terminated Records:** Retained for 7 years per compliance requirements
- **Credentialing Files:** Retained for 10 years per NCQA
- **Archived Records:** Moved to secure archive; encrypted; isolated from production

---

## References

- [SOURCE: HIPAA Privacy Rule] – Data protection requirements
- [SOURCE: NCQA Standards] – Data accuracy and directory standards
- [SOURCE: ISO 8601] – Date/time format standards
- [SOURCE: Data Quality Frameworks] – Industry best practices
- [SOURCE: Master Data Management] – MDM governance standards
