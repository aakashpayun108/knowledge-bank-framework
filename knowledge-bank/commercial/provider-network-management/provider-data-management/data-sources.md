# Data Sources

## Purpose
This section identifies and documents all internal and external data sources relevant to Provider Data Management. It describes the content, update frequency, ownership, integration methods, and compliance considerations for each source supporting provider data operations.

---

## Internal Data Sources

### Provider Management System (PMS)
**Description:** Authoritative system of record for provider demographic and network information

**Data Elements Provided:**
- Provider ID (unique internal identifier)
- Legal name, aliases, and practice names
- NPI (National Provider Identifier)
- Specialty and sub-specialty codes (NUCC taxonomy)
- Practice locations and facility affiliations
- Contact information (phone, fax, email)
- Network status (Active, Inactive, Suspended, Terminated)
- Contract dates and terms
- Network assignment (medical group, facility, geographic region)
- Languages spoken and accessibility information

**Frequency of Updates:** Real-time for critical changes, daily batch for routine updates

**Integration Method:** Direct database access, batch exports, API endpoints

**Ownership:** Network Operations Team / Provider Data Administrator

**Retention Policy:** 7 years post-termination per compliance requirements

**Access Controls:** Role-based access control (RBAC); restricted to credentialing, operations, and compliance staff

**Compliance Considerations:**
- [SOURCE: HIPAA Privacy Rule] – Provider information is not considered PHI but must be protected
- [SOURCE: NCQA Standards] – Primary source for provider network data
- Audit trail required for all data modifications
- Data backup and disaster recovery mandatory

---

### Credentialing Management System
**Description:** Dedicated system for credentialing workflow, verification results, and documentation storage

**Data Elements Provided:**
- Credentialing workflow status and decisions
- Primary source verification results
- Background screening reports and findings
- Supporting credentialing documentation (scanned files, attestations)
- Credential expiration dates and re-credentialing schedules
- Adverse action records and investigation files
- Credentialing decision rationale and approval signatures
- Credentialing timeline tracking
- Provider appeal and response documentation

**Frequency of Updates:** Real-time during active credentialing processes

**Integration Method:** Direct system access, batch exports for reporting

**Ownership:** Credentialing Department / Credentialing Specialist

**Retention Policy:** 10 years minimum per [SOURCE: NCQA Standards]; some states require longer retention

**Access Controls:** Role-based; credentialing specialists only; medical director review access

**Compliance Considerations:**
- [SOURCE: NCQA Credentialing Standards] – Complete documentation required per 36-month cycle
- [SOURCE: State Medical Board Requirements] – Proof of verification must be retained
- Secure storage of sensitive background information
- Provider access to credentialing file per regulatory requirements

---

## External Data Sources

### NPPES (National Plan and Provider Enumeration System)
**Description:** Federal CMS database of NPI registrations and provider identification

**Data Elements Provided:**
- NPI (National Provider Identifier) – 10-digit unique identifier
- Provider name (legal and assumed names)
- Primary business address and practice locations
- NPI status (Active, Inactive, Deactivated)
- Healthcare provider taxonomy code(s)
- Contact information
- Enumerator contact information

**Frequency of Updates:** Weekly batch import and validation

**Integration Method:** NPPES REST API with secure authentication

**Authority:** Centers for Medicare & Medicaid Services (CMS)

**Availability:** Public database; API access free

**Cost:** Free (requires API registration)

**Compliance Considerations:**
- [SOURCE: CMS NPPES Guidelines] – Primary authoritative source for NPI validation
- NPI is required for all network providers
- Comparison against NPPES data annually minimum for accuracy verification

**References:**
- [SOURCE: CMS NPPES Documentation]
- [SOURCE: HIPAA Administrative Simplification]

---

### State Medical Board Licensure Databases
**Description:** State-level regulatory databases containing provider licensure and disciplinary information

**Data Elements Provided:**
- License number and status (Active, Expired, Suspended, Revoked)
- Issue and expiration dates
- Specialty license(s) and limitations
- Disciplinary actions and complaints
- Malpractice settlements (in some states)
- Continuing medical education compliance
- License verification method (public portal access)

**Frequency of Updates:** Quarterly formal verification; real-time for credentialing events

**Integration Method:** Manual public portal access, automated feeds (where available), third-party aggregators

**Authority:** Individual state medical boards / regulatory agencies

**Access Approach:** Varies by state; public web portals, subscription services, or credentialing vendors

**Cost:** Free (public portals) to $500+/state/year (subscription services)

**Compliance Considerations:**
- [SOURCE: NCQA Standards] – Primary source verification (PSV) required for credentialing
- [SOURCE: State Medical Board Requirements] – Mandatory for network participation
- Documentation of verification attempts and results required
- Some states have specific verification requirements or timelines

**References:**
- [SOURCE: Federation of State Medical Boards (FSMB)]
- [SOURCE: State-specific Medical Board Regulations]

---

### DEA (Drug Enforcement Administration) Database
**Description:** Federal database of controlled substance prescriber registrations and authority

**Data Elements Provided:**
- DEA registration number
- Provider name and address
- Registration status (Active, Revoked, Suspended, Expired)
- Registrant type (physician, PA, NP, etc.)
- Prescribing authority status
- Dispensing authority (if applicable)
- Registration issue and expiration dates
- Special registrations (research, methadone, etc.)

**Frequency of Updates:** Real-time API (subscription required); manual verification available

**Integration Method:** DEA Practitioner Verification Service (secure API), manual CSOS lookup

**Authority:** U.S. Department of Justice, Drug Enforcement Administration

**Access Approach:** Fee-based subscription service or free manual lookup via CSOS

**Cost:** $1,000-3,000/year for API access; free for manual lookups (limited transactions)

**Compliance Considerations:**
- [SOURCE: DEA Requirements] – Verification required for all prescribers
- DEA registration affects network participation eligibility (especially for specialty pharmacies)
- Expiration tracking critical for credentialing re-credentialing cycles
- Immediate notification required for DEA registration changes

**References:**
- [SOURCE: DEA Practitioner Verification Service]
- [SOURCE: CMS PECOS]

---

### CAQH CORE (Centralized Online Regulatory and Eligibility)
**Description:** Centralized provider credentialing data repository managed by Council for Affordable Quality Healthcare

**Data Elements Provided:**
- Provider-attested demographic information
- License and certification details
- DEA and NPI information
- Insurance verification and malpractice history summary
- Education and training credentials
- Hospital privileges summary
- Application attestations and signatures
- Provider approval for data sharing
- Historical credentialing information and prior verifications

**Frequency of Updates:** Real-time (provider-maintained within CAQH); API feeds to authorized users

**Integration Method:** CAQH CORE web portal, secure API integration, credentialing vendor connectors

**Authority:** CAQH (Council for Affordable Quality Healthcare) – Multi-payer collaborative

**Access Approach:** Web portal login or API integration with secure credentials

**Cost:** Free for providers; $500-2,000/year for payer/credentialing organization integration

**Compliance Considerations:**
- [SOURCE: CAQH CORE Standards] – Industry standard for centralized credentialing data
- Reduces duplication of provider credentialing submissions
- Provider authorization required for data access and use
- Supports streamlined re-credentialing processes

**References:**
- [SOURCE: CAQH CORE Standards and Documentation]

---

### National Directory of Healthcare Providers & Services (NDH)
**Description:** Federal directory of healthcare provider information established under CMS regulations

**Data Elements Provided:**
- Provider credentials and qualifications
- Practice locations and contact information
- Specialties and care team relationships
- Insurance acceptance information
- Languages and accessibility services
- Hospital and facility affiliations
- Care coordination and referral information

**Frequency of Updates:** Real-time API submissions; distributed to multiple systems

**Integration Method:** FHIR-compliant REST APIs with OAuth 2.0 authentication

**Authority:** Centers for Medicare & Medicaid Services (CMS)

**Access Approach:** Certified FHIR API integration; testing environment available

**Cost:** Integration costs only; data submission free for covered entities

**Compliance Considerations:**
- [SOURCE: 21st Century Cures Act] – Mandatory provider directory participation
- FHIR interoperability standards compliance required
- Real-time data accuracy and update requirements
- National directory access for consumers and care coordination

**References:**
- [SOURCE: CMS NDH Technical Documentation]
- [SOURCE: FHIR Provider Directory Standards]

---

## Data Source Integration and Prioritization

### Source Priority for Data Conflicts
1. **Primary Sources** (official issuers): State Medical Boards, DEA, Specialty Boards, CMS PECOS
2. **Aggregated Sources** (curated): CAQH CORE, NPPES, NDH
3. **Internal Systems** (authoritative for network): PMS, Credentialing System
4. **Secondary Sources** (supporting): Insurance carriers, Facility Systems
5. **Provider Self-Attested** (verification pending): Application forms, Provider Portal data

### Integration Standards
- All external integrations use encrypted connections ([SOURCE: HIPAA Security Rule] – HTTPS/TLS 1.2+)
- API authentication via OAuth 2.0 or equivalent; API keys stored in secure vaults
- Role-based access controls enforced at individual data element level
- Comprehensive audit logging of all data source access and modifications
- HIPAA Business Associate Agreements (BAAs) required for all vendor data sources
- Data retention policies aligned with regulatory retention requirements (7-10 years minimum)

**References:**
- [SOURCE: HIPAA Privacy Rule]
- [SOURCE: HIPAA Security Rule]
- [SOURCE: HL7 FHIR Standards]
- [SOURCE: NCQA Standards]
- [SOURCE: Client Data Security Standards]
