# Validation and Conformance

## Purpose
Defines validation rules, conformance checks, and testing procedures to ensure provider data meets regulatory, operational, and quality standards throughout its lifecycle.

---

## Validation Framework
- **Scope:** Provider demographic data, licensing/credentialing data, location data, directory publication data
- **Standards:** [SOURCE: NCQA Standards], [SOURCE: HIPAA Security Rule], [SOURCE: HL7/FHIR], [SOURCE: NUCC Taxonomy], [SOURCE: CAQH CORE]
- **Execution Points:** Intake, pre-publication, post-publication audits, re-credentialing cycles
- **Environments:** Dev → Test → Staging → Prod; no direct-to-prod changes

---

## Core Validation Rules

### Identity and Licensing
- NPI must be 10-digit valid per Luhn; verify against NPPES
- License number must exist and be active per state board
- License expiration date must be future-dated; alerts at T-120/T-90/T-60/T-30
- DEA required for prescribers; verify status and expiration

### Demographics and Contact
- Legal name must match license/NPPES; no nulls
- Address must pass USPS format validation; ZIP/ZIP+4 allowed
- Phone must be callable; phone extension optional
- Email format RFC 5322; optional but validated if present

### Specialty and Taxonomy
- Primary specialty must be valid NUCC code; refreshed annually
- Secondary specialties must not conflict with primary license scope
- Board certification status required for board-labeled specialties

### Network and Contract Status
- Network status allowed values: Active, Inactive, Suspended, Terminated
- Contract start date required for Active providers; end date required if Terminated
- Status effective date required for any status change

### Location and Directory
- Active provider must have at least one active location
- Primary location required; contains full address and phone
- Directory publication excludes Suspended/Terminated providers
- Accessibility flags (wheelchair) must be boolean and not null when published

### Credentialing and PSV
- Credentialing cycle must include PSV evidence for license, DEA (if applicable), board certification (if applicable)
- Re-credentialing every 36 months; cycle dates enforced
- Verification events must include source, date, method, result
- Background check completion required before approval

---

## Conformance Testing
- **Unit Tests:** Validation functions for NPI, license, DEA, taxonomy, address, phone, email
- **Integration Tests:** API contracts (FHIR/REST); ensure required fields enforced and error handling correct
- **Data Quality Tests:** Daily automated rule execution; thresholds alert when >1% fail
- **Directory Snapshot Tests:** Compare published directory against master data for accuracy ≥95%
- **Credentialing File Audits:** Monthly sampling against NCQA checklist

---

## Exception Handling
- **Temporary Overrides:** Allowed only with Compliance Officer approval; time-boxed with expiry
- **Logging:** All validation failures logged with provider_id, field, rule, timestamp, user/system
- **Escalation:** Critical failures (license expired, NPI invalid) block publication and trigger incident
- **Remediation:** Fix at source system (PMS/credentialing) then re-validate; no downstream patching

---

## Data Migration/Conversion Checks
- Pre-load profiling; null/format checks on Tier 1 and Tier 2 fields
- Post-load reconciliation against source counts and hash totals
- Spot-check 5% sample with manual review for high-risk fields (license, NPI, status)
- Backout plan for failed migrations; restore from last good backup

---

## Audit and Evidence
- Store validation results and exception logs for ≥6 years
- Maintain evidence of PSV (screenshots, PDFs, API receipts)
- Track attestation dates and sources for CAQH/NDH submissions
- Retain credentialing decision artifacts for 10 years per [SOURCE: NCQA Standards]

---

## References
- [SOURCE: NCQA Standards]
- [SOURCE: HIPAA Security Rule]
- [SOURCE: HL7/FHIR]
- [SOURCE: NUCC]
- [SOURCE: CAQH CORE]
