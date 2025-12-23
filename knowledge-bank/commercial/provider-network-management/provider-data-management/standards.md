# Standards and Operating Rules

## Overview
Provider Data Management adheres to industry standards, regulatory requirements, and internal operating policies to ensure consistency, compliance, and interoperability across the healthcare network.

---

## Industry Standards

### HL7 FHIR (Fast Healthcare Interoperability Resources)
**Standard:** HL7 Version 2.5.1 and FHIR R4 (Preferred)  
**Application:** Provider data exchange and API specifications  
**Key Resources:**
- `Practitioner` – Individual healthcare provider
- `PractitionerRole` – Provider role and facility affiliation
- `Organization` – Provider organizations
- `Endpoint` – Contact and service delivery endpoints

**Compliance Requirement:** All API responses must conform to FHIR R4 schemas; legacy HL7 v2 supported for EDI/claims

---

### X12 EDI Standards
**Standard:** ASC X12N Version 005010  
**Application:** Claims processing and provider eligibility verification  
**Relevant Segments:**
- 271/272 – Eligibility and claim status
- 820 – Healthcare payment/remittance advice
- 834 – Benefit enrollment and maintenance

**Compliance Requirement:** All provider data in claims must match X12 taxonomy and provider identification standards

---

### NUCC (National Uniform Claim Committee) Taxonomy
**Standard:** NUCC Provider Taxonomy Code Set  
**Application:** Provider specialty classification and taxonomy assignment  
**Requirements:**
- Primary taxonomy code assigned at onboarding
- Secondary taxonomy codes for multi-specialty providers
- Annual validation against current NUCC code set
- Mandatory for all network providers

**Example Codes:**
- 207Q00000X – Family Medicine Physician
- 207R00000X – Internal Medicine Physician
- 208000000X – Pediatrics Physician

---

### HIPAA Compliance Standards

#### Privacy Rule
**Requirements:**
- Written policies for provider data collection and use
- Minimum necessary principle applied to data access
- Provider authorization for sensitive data disclosure
- Right to access, amendment, and accounting of disclosures

**Implementation:**
- Role-based access controls
- Data minimization in external disclosures
- Annual privacy training for staff
- Privacy impact assessments for new processes

#### Security Rule
**Requirements:**
- Administrative safeguards (policies, risk assessments, workforce security)
- Physical safeguards (facility access controls, workstation security)
- Technical safeguards (access controls, encryption, audit controls)

**Implementation:**
- Encryption at rest (AES-256) and in transit (TLS 1.2+)
- Multi-factor authentication for system access
- Audit logs retained for minimum 6 years
- Business Associate Agreements (BAAs) with all vendors
- Annual security risk assessments

---

### NCQA (National Committee for Quality Assurance) Standards

#### Credentialing Standards (NCQA UM Standard 3)
**Requirements:**
- Initial credentialing completed before provider joins network
- Primary source verification for all credentials
- Re-credentialing cycle maximum of 3 years
- Credentialing files maintained for 10 years
- Documented credentialing decisions and appeals process

**Key Credentialing Elements:**
1. Current, valid license
2. DEA registration (if prescribing)
3. Board certification verification (specialty-dependent)
4. Malpractice insurance verification
5. Absence of adverse actions (exclusions, sanctions)
6. Facility privileges verification (if applicable)
7. References or peer evaluations

**Cycle Timing:**
- Initial: Before network participation
- Ongoing: Every 3 years maximum
- Triggered: Within 30 days of adverse action report

---

### State Medical Board Requirements

**Variations by State:**
- Scope of credentialing requirements
- Re-credentialing frequency (typically 2-3 years)
- Specific data elements required
- Disclosure requirements for adverse actions
- Reporting requirements for suspensions/terminations

**Applicable States:**
- Primary network states governed by specific requirements
- All providers must comply with license state regulations
- Multi-state providers subject to most stringent requirements

---

### CAQH CORE Operating Rules

**Standard:** CORE Documentation and Enrollment Requirements  
**Application:** Standardized credentialing data collection and validation  
**Requirements:**
- Standard data elements for all credentialing providers
- Attestation requirements for historical accuracy
- Verification source documentation standards
- Timeline and timeliness requirements

**CORE Level Compliance:**
- CORE 1: Basic operating rules for credentialing data
- CORE 2: Enhanced requirements for data completeness
- CORE 3: Advanced requirements for integration and automation

---

## Internal Operating Rules

### Provider Data Classification

**Tier 1 (Critical):** Must be 100% accurate; impacts claims processing, member access, regulatory compliance
- NPI, license number, DEA, specialty codes, network status, primary location

**Tier 2 (Required):** Must be ≥98% accurate; impacts member experience and operational efficiency
- Name, address, phone, contact person, facility affiliations, languages spoken

**Tier 3 (Enrichment):** Must be ≥90% accurate; enhances functionality but non-critical
- Biography, photo, hospital affiliations, clinical interests, accepting patients status

---

### Data Governance Policies

**Data Quality Standards:**
- Completeness: All Tier 1 and Tier 2 fields required; Tier 3 optional
- Accuracy: ≥98% verified against primary sources before publication
- Consistency: Single source of truth maintained; cross-system validation performed
- Timeliness: Updates published within SLA (real-time for urgent, 24 hours for routine)
- Validity: Data conforms to format standards and business rules

**Data Retention:**
- Active provider records: Maintained indefinitely while active
- Terminated provider records: Retained for 7 years post-termination
- Credentialing files: Retained for 10 years per NCQA requirement
- Audit logs: Retained for minimum 6 years (HIPAA requirement)
- Archived records: Encrypted and isolated from production systems

---

### Change Management

**Change Categories:**
1. **Critical Changes** (regulatory/compliance): Approved by Compliance Officer; published within 4 hours
2. **Standard Changes** (provider requests): Approved by Credentialing Specialist; published within 24 hours
3. **Routine Changes** (batch updates): Approved by Operations; published in daily batch
4. **System Changes** (infrastructure): Approved by IT Director; tested in staging first

**Change Request Process:**
1. Submit change request with justification
2. Quality assurance review
3. Approval per change category
4. System update and validation
5. Publication per SLA
6. Audit log capture
7. Stakeholder notification (if required)

---

### SLA (Service Level Agreements)

| Process | Target | Threshold |
|---------|--------|-----------|
| Provider Onboarding | 10 business days | 95% within SLA |
| Credentialing Decision | 5 business days | 98% within SLA |
| Urgent Provider Update | 2 hours | 100% within SLA |
| Routine Provider Update | 24 hours | 95% within SLA |
| Directory Publication | Same-day | 99% within SLA |
| Re-credentialing Cycle | 90 days | 95% completion |
| Data Quality Score | ≥80/100 | 98% of records |

---

### Escalation and Exception Handling

**Escalation Triggers:**
- SLA breach: Escalate to Team Lead
- Compliance violation: Escalate to Compliance Officer
- Data quality issue (>1% error rate): Escalate to Data Governance Officer
- System outage: Escalate to IT Director
- Provider dispute: Escalate to Provider Relations Manager

**Documentation Requirements:**
- All exceptions documented with justification
- Resolution tracked and communicated
- Root cause analysis performed for systemic issues
- Preventive measures implemented

---

## References

- [SOURCE: HL7 FHIR] – FHIR R4 Specification
- [SOURCE: HIPAA] – Privacy and Security Rules
- [SOURCE: NCQA] – Credentialing Standards (UM Standard 3)
- [SOURCE: NUCC] – Provider Taxonomy Code Set
- [SOURCE: CAQH CORE] – Operating Rules for credentialing
- [SOURCE: X12] – EDI Standards and Healthcare Claims
- [SOURCE: State Medical Boards] – Licensing and credentialing requirements
