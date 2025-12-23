# Templates and Checklists

## Purpose
Operational templates and checklists to standardize Provider Data Management activities and ensure compliance with regulatory and internal policies.

---

## Provider Onboarding Checklist (NCQA-Aligned)
- Application received and logged (date/time)
- NPI verified (NPPES lookup)
- State license verified (PSV evidence attached)
- DEA verified (if prescriber)
- Specialty/board certification verified (if applicable)
- Malpractice insurance verified (coverage dates/amounts)
- Background check completed (results filed)
- Hospital privileges verified (if applicable)
- Credentialing committee review completed
- Medical Director approval recorded
- Contract executed and stored
- Provider record created in PMS; status=Active
- Directory publication scheduled/confirmed

---

## Provider Update Checklist (Routine Change)
- Request logged with requester identity verified
- Change type classified (demographic vs credential)
- Required documentation received
- PSV required? (license/DEA/board) → If yes, initiate verification
- Data entry completed in PMS
- Validation run (format, reference, business rules)
- Effective date set and confirmed
- Directory update performed (if applicable)
- Audit trail captured (before/after, user, timestamp)
- Provider notified of completion

---

## Re-Credentialing Checklist (36-Month Cycle)
- Cycle initiated at T-120 days from expiration
- Updated application/attestation received
- License verification completed and documented
- DEA verification completed (if applicable)
- Board certification verification completed (if applicable)
- Malpractice coverage verified
- Background check completed
- Adverse action screening (OIG LEIE, state boards, NPDB if available)
- Medical Director review and decision
- Decision recorded; cycle closed
- Next cycle dates set; alerts scheduled

---

## Directory Publishing Checklist
- Extract active providers only
- Validate Tier 1/Tier 2 fields present and accurate
- Address normalized; phone callable
- Accessibility fields populated (wheelchair_accessible, languages)
- Status not Suspended/Terminated
- Publication job executed; success confirmed
- Post-publication validation vs. master data
- Member portal search test performed
- Errors logged; remediation tracked

---

## Data Migration Checklist
- Source-to-target mapping approved
- Required fields validated (NPI, license, status)
- Reference data aligned (NUCC, states, network status)
- Test load executed in non-prod; results reviewed
- Data quality checks passed (completeness, accuracy)
- Reconciliation counts and hash totals matched
- Backout plan defined and tested
- Production load window approved
- Go/No-Go criteria met
- Post-load validation completed

---

## Incident Response Steps (Data Integrity)
- Detect and log incident (time, reporter, impact)
- Classify severity (Critical/High/Medium/Low)
- Contain (stop publication, lock records if needed)
- Investigate root cause; gather evidence
- Correct data at source; re-run validations
- Communicate to stakeholders (Compliance, Ops, IT)
- Document incident and remediation
- Preventive actions defined and tracked

---

## References
- [SOURCE: NCQA Standards]
- [SOURCE: HIPAA Privacy Rule]
- [SOURCE: HIPAA Security Rule]
- [SOURCE: CAQH CORE]
- [SOURCE: CMS Network Adequacy]
