# Validation and Conformance

## Overview
Validation and Conformance ensures that provider data conforms to required standards, business rules, and regulatory requirements before publication and use. This section defines validation rules, conformance checking mechanisms, and quality gates across the provider data lifecycle.

---

## Validation Framework

### Types of Validation

#### 1. Structural Validation
**Purpose:** Ensure data conforms to format specifications

**Rules:**
- **NPI Format:** 10 digits; numeric only; must start with 80 or 81
- **Phone Format:** E.164 format; 10-digit number with country code (+1 for US)
- **Email Format:** RFC 5322 compliant; domain must be valid
- **Date Format:** ISO 8601 (YYYY-MM-DD); no future dates
- **State Code:** 2-letter USPS abbreviation (uppercase)
- **ZIP Code:** 5 digits or 9 digits with hyphen (XXXXX or XXXXX-XXXX)
- **Gender:** M, F, Other, Unknown (if collected)
- **Specialty Code:** Valid NUCC taxonomy code (10-character code)

**Validation Timing:** Real-time on data entry; batch validation on import

**Rejection Criteria:** Invalid format → reject form/record; alert user

---

#### 2. Referential Validation
**Purpose:** Verify data references valid entities and relationships

**Rules:**
- **NPI:** Must exist in NPPES database (verified weekly)
- **License Number:** Must be valid in state medical board database
- **DEA Number:** Must be valid in DEA database (if present)
- **Specialty Code:** Must be valid NUCC code (reference table)
- **State Code:** Must be valid US state or territory
- **Facility ID:** Must reference valid facility in facility database
- **Organization ID:** Must reference valid organization if group-affiliated

**Validation Timing:** Initial entry; quarterly verification; real-time on change

**Failure Response:** Flag record as "Unverified"; queue for manual investigation; do not publish until resolved

---

#### 3. Business Rule Validation
**Purpose:** Ensure data adheres to business logic and constraints

**Rules:**
- **Age Rule:** Provider age ≥18 years (calculated from DOB)
- **Date Logic:** Issue date < Expiration date (all credentials)
- **Status Consistency:** Network status must align with credentialing status
  - If CredentialingFile.Status = "Approved" AND all credentials active → Network.Status = "Active"
  - If any credential expired → Network.Status = "Suspended"
  - If CredentialingFile.Status = "Denied" → Network.Status = "Inactive"
- **Address Consistency:** City/State/ZIP combinations must be valid (USPS database)
- **Multi-State Rules:** Multi-state providers must comply with most stringent state requirements
- **DEA Rule:** If specialty allows prescribing, DEA is required
- **Insurance Rule:** Malpractice insurance required for all clinical providers
- **Language Rule:** At least one language must be specified (English default)

**Validation Timing:** Real-time on entry; periodic batch validation; continuous monitoring

**Failure Response:** Alert user; prevent publication; queue for remediation

---

#### 4. Primary Source Validation
**Purpose:** Verify data accuracy against authoritative external sources

**Primary Sources by Data Type:**

| Data Element | Primary Source | Frequency | Acceptance Criteria |
|---|---|---|---|
| NPI | NPPES | Weekly | Name and address match |
| License | State Medical Board | Quarterly | Status = Active; not expired |
| DEA | DEA Database | Quarterly | Status = Active; not expired |
| Board Cert | Specialty Board (ABMS/FCVS) | Quarterly | Status = Current; active maintenance |
| Address | NPPES + USPS | Monthly | ZIP code and city match |
| Malpractice | Insurance Carrier | Annual | Coverage amount ≥ minimum threshold |
| Medicare Status | PECOS | Monthly | Status = Enrolled; not excluded |

**Verification Process:**
1. Extract provider data element
2. Query primary source
3. Compare returned data to provider record
4. Document match/mismatch
5. Alert for discrepancies
6. Resolve via provider contact or data correction
7. Update verification date

**Discrepancy Resolution:**
- Mismatch detected → Flag record; notify data governance team
- Contact provider for clarification within 5 business days
- If provider confirms inaccuracy → Update provider record
- If no response → Escalate per escalation policy
- Document resolution in audit trail

---

### Validation Stages in Provider Lifecycle

#### Stage 1: Data Entry Validation (Intake)
**Timing:** During provider application/registration
**Tools:** Form-level validation, real-time error messages
**Rules Applied:** Structural (format), mandatory field checks, basic referential
**Failure Handling:** Reject form submission; require correction before submission

**Example Error Messages:**
- "NPI must be 10 digits"
- "Email address is invalid; please check format"
- "License expiration date must be after issue date"

#### Stage 2: Pre-Processing Validation (Before Credentialing)
**Timing:** Upon receipt of credentialing file
**Rules Applied:** Structural, business logic, data consistency
**Checks:**
- All required Tier 1 fields present
- Data format is valid
- No obvious duplicates
- Basic completeness check
**Failure Handling:** Return to requester for correction; delay credentialing start

#### Stage 3: Credentialing Validation (During Verification)
**Timing:** As credentialing specialist verifies credentials
**Rules Applied:** Primary source validation, accuracy checking
**Checks:**
- License verified with state board
- DEA verified with DEA database (if applicable)
- Board certification verified (if claimed)
- Malpractice insurance verified
- References checked
- Absence of adverse actions confirmed
**Failure Handling:** Document discrepancies; contact provider for resolution; make credentialing decision based on findings

#### Stage 4: Pre-Publication Validation (Before Directory Publish)
**Timing:** Before syndicating to member portal or external directories
**Rules Applied:** All validation types; final quality gate
**Checks:**
- Data quality score ≥80
- All Tier 1 fields complete and accurate
- Credentialing status = Approved
- No compliance flags
- No outstanding discrepancies
- Address verified
- Recent primary source verification (within tolerance)
**Failure Handling:** Quarantine record; do not publish; notify data governance; require remediation before publication

---

## Conformance Checking

### Standards Conformance

#### HL7 FHIR Conformance
**Standard:** FHIR R4 Profiles
**Applicable Resources:**
- `Practitioner` – Individual provider
- `PractitionerRole` – Provider role and specialties
- `Organization` – Facility/Group affiliations

**Conformance Requirements:**
- Required elements present and populated
- Data types match specification
- Value sets (enumerations) match FHIR-defined code systems
- Cardinality constraints met (1:1, 1:N, 0:1)
- Reference relationships valid

**Validation Tool:** FHIR validator (online or integrated)
**Frequency:** Pre-publication; API response validation

**Example Validation:**
```
Practitioner.name
  - FHIR requires: name.use, name.text, name.given, name.family
  - Provider: "Sarah", "Smith" must map to FHIR given/family structure
  - Status: ✓ FHIR-compliant
```

#### NUCC Taxonomy Conformance
**Standard:** NUCC Provider Taxonomy Code Set
**Requirement:** All specialty codes must be valid NUCC codes

**Validation:**
- Primary specialty code: Validate against current NUCC code set
- Secondary specialty codes: Validate each code
- Code structure: 10 characters (3-digit base + 7-character sub-classification)
- Update frequency: NUCC code set updated quarterly; system updated within 1 month

**Non-Conformance:** Invalid codes → Alert; require correction before publication

#### X12 EDI Conformance
**Standard:** ASC X12 Version 005010
**Requirement:** Provider data in EDI must match X12 standards for claims processing

**Validation:**
- Provider ID: 12-character maximum
- NPI: 10 digits in appropriate loop
- Specialty: Valid taxonomy code in required loop
- Address: Required segments present with valid data
- Phone/Email: Valid format per X12 spec

**Non-Conformance:** Claims reject rate increases; revenue cycle delays

---

### Conformance to Business Rules

#### Credentialing Conformance
**Requirement:** All credentialing decisions must conform to NCQA UM Standard 3

**Checks:**
- Initial credentialing completed before network participation ✓/✗
- Primary source verification completed for all required elements ✓/✗
- Credentialing file retention ≥10 years ✓/✗
- Re-credentialing cycle ≤3 years ✓/✗
- Adverse actions monitored and acted upon within 30 days ✓/✗
- Appeal procedures documented and available ✓/✗

**Audit:** Annual review by QA; findings documented

#### State Compliance Conformance
**Requirement:** Compliance with applicable state medical board rules

**Checks vary by state:**
- License status verification per state board
- Continuing education requirements met (where applicable)
- Disciplinary action reporting per state rules
- Malpractice insurance minimum coverage met
- Controlled substance limitations observed (if applicable)

**Validation:** Per-provider state board verification quarterly

#### Network Policy Conformance
**Requirement:** Adherence to internal network policies

**Key Policies:**
- Credentialing workflow followed per policy
- Data quality standards met before publication
- Access controls and role definitions respected
- Change management process followed
- Compliance documentation complete

**Audit:** Monthly process audit; findings escalated if >5% non-conformance

---

## Quality Gates

### Gate 1: Application Intake Gate
**Criteria:**
- All required fields populated (NPI, name, license)
- Data format is valid (phone, email, dates)
- No obvious duplicates
**Owner:** Data entry staff
**Action if Failed:** Return to applicant; request correction
**Action if Passed:** Route to credentialing team

---

### Gate 2: Credentialing Approval Gate
**Criteria:**
- Primary source verification complete
- All credentialing elements verified
- Credentialing decision documented
- Discrepancies resolved
**Owner:** Credentialing specialist
**Action if Failed:** Document issues; contact provider; remediate
**Action if Passed:** Approve provider; proceed to publication gate

---

### Gate 3: Publication Quality Gate
**Criteria:**
- Data quality score ≥80
- All Tier 1 fields complete and accurate
- Credentialing status = Approved
- No outstanding discrepancies or compliance flags
- Recent primary source verification
- FHIR conformance validated
**Owner:** Quality assurance
**Action if Failed:** Quarantine record; remediate; retry
**Action if Passed:** Release for directory publication

---

### Gate 4: Post-Publication Monitoring Gate
**Criteria (ongoing after publication):**
- Data quality score maintained ≥80
- Credentials current (not expired)
- Primary source verifications up-to-date
- No adverse action reports filed
- Directory syndication successful
**Owner:** Operations monitoring
**Action if Failed:** Alert; investigate; suspend if necessary
**Action if Passed:** Maintain active status

---

## Validation Rules Engine

### Rule Categories

**Mandatory Rules** (must pass)
- NPI format valid
- License number present and valid
- DOB present; provider age ≥18
- Primary address present and valid
- Network status defined

**High-Priority Rules** (should pass)
- DEA present if prescribing specialty
- Malpractice insurance current
- License current (not expired)
- Address verified against NPPES
- Board certification verified (if claimed)

**Medium-Priority Rules** (important)
- Phone number format valid
- Email format valid
- All address fields valid
- Specialty code valid NUCC
- Status consistency maintained

**Low-Priority Rules** (nice to have)
- Secondary address present
- Biography populated
- Secondary phone/email present
- Photo uploaded
- Hospital affiliations documented

### Rule Execution
- **Timing:** Real-time on entry; batch at scheduled intervals; continuous monitoring
- **Order:** Mandatory → High → Medium → Low (stop on first failure if mandatory)
- **Reporting:** Failed rules logged; alerts generated per severity
- **Thresholds:** Mandatory must be 100% pass; High ≥95%; Medium ≥90%

---

## Conformance Reporting

### Conformance Metrics

| Metric | Target | Frequency | Action if Below |
|---|---|---|---|
| Data Quality Score | ≥85 | Daily | Remediation plan |
| FHIR Conformance | 100% | Pre-publish | Block publication |
| Primary Source Verification | 100% | Quarterly | Re-verify |
| Standards Compliance | 99% | Monthly | Audit and remediate |
| Credentialing Conformance | 100% | Annually | Corrective action |
| State Compliance | 100% | Quarterly | Compliance review |

### Conformance Dashboard

- Real-time view of validation failures by type
- Records in various stages of remediation
- Trend analysis: improving vs. deteriorating
- Bottleneck identification
- Performance by user/team
- Published records that lost conformance (monitoring gate)

---

## References

- [SOURCE: HL7 FHIR] – FHIR validation and conformance profiles
- [SOURCE: NUCC] – Provider taxonomy standards
- [SOURCE: X12] – EDI standards and validation rules
- [SOURCE: NCQA] – Credentialing conformance standards
- [SOURCE: ISO 8601] – Date/time format standards
