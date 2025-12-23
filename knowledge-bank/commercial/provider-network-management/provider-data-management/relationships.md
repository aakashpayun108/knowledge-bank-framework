# Relationships

## Overview
This section documents entity relationships, data dependencies, and integrity constraints within Provider Data Management. It defines how provider entities relate to each other and to external systems.

---

## Entity-Relationship Diagram (Conceptual)

```
Provider (1) ─── (0..*)  Provider Location
    │
    ├─── (1) Credentialing Record
    │
    ├─── (0..*) Facility Affiliation ─── (1) Facility
    │
    ├─── (0..*) Provider Verification Event
    │
    └─── (0..*) Adverse Action Record
```

---

## Relationship 1: Provider to Provider Location

**Relationship Type:** One-to-Many (1:M)  
**Cardinality:** One provider can have multiple locations; each location belongs to exactly one provider

**Relationship Details:**
- **Primary Key:** Provider.provider_id
- **Foreign Key:** Provider_Location.provider_id
- **Referential Integrity:** Delete provider → cascade delete locations (or inactivate)
- **Uniqueness:** Combination of (provider_id, location_name, zip_code) should be unique

**Business Rules:**
1. At least one active location required to maintain Active provider status
2. Primary location (location_type = 'Primary') must exist and be active
3. Telehealth locations don't require physical address validation
4. Location address changes trigger directory update and member notification
5. Archive inactive locations but retain for historical tracking (7-year retention)

**Use Cases:**
- Multi-specialty practice with multiple office locations
- Provider with primary office + satellite locations
- Telehealth-only practices
- Hospital-based providers with multiple affiliations

**Data Quality Rules:**
- Zip code must match city/state
- At least one phone number required per location
- Primary location must have complete address
- Address accuracy verified quarterly against USPS and directory services

---

## Relationship 2: Provider to Credentialing Record

**Relationship Type:** One-to-Many (1:M)  
**Cardinality:** One provider can have multiple credentialing cycles; each cycle links to one provider

**Relationship Details:**
- **Primary Key:** Provider.provider_id
- **Foreign Key:** Credentialing_Record.provider_id
- **Referential Integrity:** Cannot delete provider with active credentialing record
- **Uniqueness:** (provider_id, cycle_number) must be unique

**Business Rules:**
1. Initial credentialing record created at provider onboarding
2. New credentialing record created every 36 months per NCQA standards
3. Most recent credentialing cycle status reflects current provider credential status
4. All credentialing records retained for minimum 10 years (NCQA requirement)
5. Provider status in network depends on latest credentialing decision
6. Previous cycles archived after new cycle initiated

**Use Cases:**
- Initial credentialing at network entry
- 36-month re-credentialing cycles
- Adverse action investigation (new credentialing cycle triggered)
- Appeal of credentialing denial (reopened credentialing cycle)

**Data Quality Rules:**
- cycle_end_date must be 36 months after cycle_start_date
- Status progression must follow workflow: Pending → In Progress → Approved/Denied
- Medical Director review must occur before final decision
- All credentialing records must have complete PSV documentation

---

## Relationship 3: Provider to Facility Affiliation

**Relationship Type:** Many-to-Many (M:M)  
**Cardinality:** One provider can affiliate with multiple facilities; one facility can affiliate with multiple providers

**Implementation:**
- Junction table: Provider_Facility_Affiliation
- **Primary Keys:** affiliation_id (surrogate) or (provider_id, facility_id)
- **Foreign Keys:** provider_id (→ Provider), facility_id (→ Facility)

**Relationship Details:**
- Multiple privileges records possible per affiliation
- Privileges can change independent of affiliation status
- Hospital affiliations critical for specialist providers
- Surgery center credentials affect surgical case eligibility

**Business Rules:**
1. Facility affiliation verified as part of credentialing process
2. Privileges expiration tracked monthly; expiration triggers alert
3. Loss of privileges or facility affiliation must be immediately reported
4. Specialty privileges must align with provider's licensed specialty
5. Primary facility designation used for preferred directory listing
6. Multi-facility affiliation supports referral and case coordination

**Use Cases:**
- Surgeon with operating privileges at 2-3 hospitals
- Hospitalist with admitting privileges
- Specialist with surgical center credentials
- Primary care with hospital privileges

**Data Quality Rules:**
- privileges_expiration_date ≥ current date for active privileges
- specialty_privileges must align with Provider.primary_specialty_code
- affiliation_status changes require documented justification
- Facility NPI must be valid and current

---

## Relationship 4: Provider to Verification Events

**Relationship Type:** One-to-Many (1:M)  
**Cardinality:** One credentialing record can have multiple verification events; each verification belongs to one credentialing cycle

**Relationship Details:**
- **Primary Key:** Credentialing_Record.credential_id
- **Foreign Key:** Provider_Verification_Event.credential_id
- **Referential Integrity:** Delete credentialing record → delete related verification events
- **Uniqueness:** (credential_id, verification_type, source_system) combination typically unique

**Business Rules:**
1. Minimum verification events required per credentialing standards:
   - License verification (primary source)
   - DEA verification (if prescriber)
   - Specialty board certification (if applicable)
   - Facility privileges (if applicable)
2. Verification results must pass before credentialing approval
3. Failed verifications require investigation and resolution
4. Expiration dates extracted from verification events trigger re-credentialing
5. All verification attempts logged for audit trail

**Use Cases:**
- License verification with state medical board
- DEA registration verification with DEA
- Specialty board certification with board
- Hospital privileges verification with facilities
- Malpractice insurance verification with carrier

**Data Quality Rules:**
- verification_date must be within credentialing cycle dates
- result must align with verification_details
- expiration_date consistency with primary source data
- Complete audit trail of all verification attempts

---

## Relationship 5: Provider to Adverse Action Records

**Relationship Type:** One-to-Many (1:M)  
**Cardinality:** One provider can have multiple adverse actions; each adverse action links to one provider

**Relationship Details:**
- **Primary Key:** Provider.provider_id
- **Foreign Key:** Adverse_Action_Record.provider_id
- **Historical Tracking:** Never delete; maintain full history
- **Status Tracking:** Current and historical status both retained

**Business Rules:**
1. Any adverse action immediately triggers credentialing review
2. Adverse actions may result in network termination or restrictions
3. Adverse action records maintained for regulatory reporting (minimum 10 years)
4. Disclosure of adverse actions subject to state medical board requirements
5. Provider has right to respond/appeal per due process
6. Documented investigation required before final determination

**Use Cases:**
- Malpractice settlement/judgment
- License suspension or revocation
- DEA registration denial/suspension
- Hospital privilege revocation
- Insurance coverage denial
- Credentialing denial
- Regulatory sanctions

**Data Quality Rules:**
- adverse_action_date must precede investigation_date
- Complete supporting documentation required
- Investigation conclusion dates must be set
- Regulatory reporting status tracked and audited

---

## Relationship 6: Provider to Master Data Reference Sets

**Relationship Type:** Many-to-One (M:1)  
**Cardinality:** All providers reference standard reference sets (read-only)

**Reference Sets:**
- **Specialty Codes:** NUCC Taxonomy (maintained separately)
- **State Codes:** USPS state postal abbreviations
- **License Types:** MD, DO, NP, PA, CRNA, etc.
- **Network Status:** Active, Inactive, Suspended, Terminated
- **Credential Status:** Approved, Denied, Suspended, etc.

**Business Rules:**
1. Reference set values must be current per maintaining authority
2. NUCC codes updated annually; obsolete codes retired with mapping
3. Invalid reference set values cause data quality alerts
4. All controlled vocabulary validated against reference sets

**Data Quality Rules:**
- Specialty codes validated against current NUCC
- State codes must be valid 2-letter abbreviations
- Network status must be from approved enumeration
- Regular reconciliation with authoritative reference sources

---

## External System Relationships

### Relationship to NPPES (National Plan and Provider Enumeration System)
- **Type:** Read-only sync relationship
- **Frequency:** Weekly validation
- **Key Fields:** NPI, legal name, primary address, taxonomy code
- **Conflict Resolution:** Internal PMS considered authoritative for network purposes

### Relationship to State Medical Boards
- **Type:** Read-only PSV relationship
- **Frequency:** Quarterly validation; real-time during credentialing
- **Key Fields:** License number, license status, expiration date
- **Conflict Resolution:** State board authoritative for license status

### Relationship to DEA Database
- **Type:** Read-only verification relationship
- **Frequency:** Quarterly validation; real-time during credentialing
- **Key Fields:** DEA number, registration status, expiration date
- **Conflict Resolution:** DEA authoritative for prescribing authority

### Relationship to CAQH CORE
- **Type:** Bi-directional sync relationship
- **Frequency:** Real-time when provider updates; provider maintains CAQH
- **Key Fields:** Provider demographics, credentials, education
- **Conflict Resolution:** Provider responsible for CAQH currency

### Relationship to Directory Systems
- **Type:** One-to-Many publish relationship
- **Frequency:** Daily or real-time updates
- **Key Fields:** All Tier 1 and Tier 2 data elements
- **Distribution:** Member portal, provider portal, external directory partners

---

## Data Dependency Map

**Tier 1 Dependencies (Critical):**
- Provider.npi → NPPES validation
- Provider.license_number → State Medical Board validation
- Provider.license_expiration_date → Credential cycle triggering
- Credentialing_Record.status → Provider network status determination

**Tier 2 Dependencies (Required):**
- Provider_Location.zip_code → USPS address validation
- Provider.specialty_code → NUCC taxonomy validation
- Facility_Affiliation.privileges_expiration_date → Credential alert triggering

**Tier 3 Dependencies (Enrichment):**
- Provider.board_certification_status → Specialty board verification
- Provider.malpractice_insurance → Insurance carrier verification
- Provider_Location.parking_available → Member convenience info

---

## Referential Integrity and Cascade Rules

| Source | Target | Delete Action | Update Action | Notes |
|--------|--------|---------------|----------------|-------|
| Provider | Location | Cascade delete | Cascade update | Locations depend on provider existence |
| Provider | Credentialing | Restrict delete | Cascade update | Cannot delete provider with active credentialing |
| Provider | Facility Affiliation | Cascade delete | Cascade update | Affiliations deleted with provider |
| Credentialing | Verification Events | Cascade delete | Cascade update | Verification events belong to credentialing |
| Facility | Affiliation | Restrict delete | Cascade update | Facilities must exist; affiliations don't |

---

## References

- [SOURCE: HL7 FHIR] – Relationship definitions for healthcare entities
- [SOURCE: NCQA Standards] – Data relationships for credentialing requirements
- [SOURCE: CMS NPPES] – NPI relationship standards
- [SOURCE: Database Design Best Practices] – Entity relationships and integrity constraints
