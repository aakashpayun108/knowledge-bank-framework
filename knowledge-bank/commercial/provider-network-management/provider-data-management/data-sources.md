# Data Sources

## Overview
Provider Data Management relies on internal and external data sources to maintain accurate, comprehensive provider information. These sources support onboarding, validation, enrichment, and verification workflows.

---

## Internal Data Sources

### Provider Management System (PMS)
**Description:** Internal system of record for provider information  
**Data Elements:** Provider ID, name, specialty, credentials, contact information, network status  
**Update Frequency:** Real-time (on-demand), batch (daily)  
**Ownership:** Network Operations Team  
**Retention:** 7 years post-termination  
**Access Controls:** Role-based; restricted to credentialing and operations staff  

---

### Credentialing Management System
**Description:** Dedicated credentialing workflow and documentation repository  
**Data Elements:** Credentialing decisions, verification results, supporting documentation, re-credentialing schedules  
**Update Frequency:** Real-time during credentialing process  
**Ownership:** Credentialing Department  
**Retention:** 10 years per NCQA requirement  
**Access Controls:** Role-based; restricted to credentialing specialists  

---

### Claims Processing System
**Description:** Billing and adjudication system containing provider identifiers and payment information  
**Data Elements:** NPI, provider ID, address, tax ID, payment method, claim volume metrics  
**Update Frequency:** Daily batch  
**Ownership:** Finance and Claims Team  
**Retention:** 7 years per IRS requirements  
**Access Controls:** Role-based; integrated with PMS for validation  

---

### Member Portal Database
**Description:** Consumer-facing directory containing published provider information  
**Data Elements:** Provider name, specialty, location, languages spoken, accepting patients status, ratings/reviews  
**Update Frequency:** Daily from PMS  
**Ownership:** Member Services  
**Retention:** Current data only; archival quarterly  
**Access Controls:** Public read; restricted write from PMS only  

---

### Facility and Hospital Systems
**Description:** Integration with hospital and health system EMR/credentialing systems  
**Data Elements:** Provider credentials, clinical privileges, contract status, facility affiliations  
**Update Frequency:** Real-time API sync or daily batch  
**Ownership:** Hospital Relations Team  
**Retention:** Per facility requirements (typically 3-5 years)  
**Access Controls:** Facility-specific credentials and VPN  

---

## External Data Sources

### NPPES (National Plan and Provider Enumeration System)
**Description:** Federal database of NPI registrations and provider information  
**Data Elements:** NPI, provider name, address, taxonomy code, practice location, enumerator contact info  
**Update Frequency:** Weekly batch import  
**Authority:** CMS (Centers for Medicare & Medicaid Services)  
**Availability:** Public; accessed via REST API  
**Cost:** Free  
**Accuracy:** Primary source for NPI and address verification  

---

### State Medical Boards
**Description:** State-level licensing and disciplinary information repositories  
**Data Elements:** License number, status, issue/expiration dates, disciplinary actions, specialty credentials  
**Update Frequency:** Quarterly or per-request for verification  
**Authority:** State regulatory bodies  
**Access:** Varies by state; some public portals, others require fee-based subscriptions  
**Cost:** $0-500 per state per year  
**Usage:** Primary source verification for license validation  

---

### DEA (Drug Enforcement Administration)
**Description:** Federal database of controlled substance prescriber registrations  
**Data Elements:** DEA registration number, provider name, address, status (active/inactive), specialties  
**Update Frequency:** Real-time API (subscription required)  
**Authority:** U.S. Department of Justice  
**Access:** Fee-based subscription service  
**Cost:** $1,000-3,000 per year  
**Usage:** Verify prescribing authority and controlled substance eligibility  

---

### Medical Specialty Boards
**Description:** Board certification and specialty credentialing repositories  
**Data Elements:** Certification status, issue/expiration dates, specialty, sub-specialty, board maintenance status  
**Update Frequency:** Quarterly per board; real-time for FCVS (Federation Credentials Verification Service)  
**Authority:** American Board of Medical Specialties (ABMS) and specialty-specific boards  
**Access:** FCVS portal (subscription) or individual board portals  
**Cost:** $50-200 per provider verification; $2,000-5,000 for FCVS subscription  
**Usage:** Verify board certification claims in credentialing  

---

### CAQH CORE Registry
**Description:** Centralized Online Regulatory and Eligibility (CORE) system for provider credentialing data  
**Data Elements:** Credentialing information, provider demographics, licenses, DEA, NPI, insurance verification, malpractice history  
**Update Frequency:** Real-time (provider-maintained)  
**Authority:** CAQH (Council for Affordable Quality Healthcare)  
**Access:** Web portal with secure login  
**Cost:** $0 (provider-side); integration fees for payers ($500-2,000/year)  
**Usage:** Centralized source for provider self-attested credentialing data and history  

---

### National Directory of Healthcare Providers & Services (NDH)
**Description:** Federal directory of healthcare provider information  
**Data Elements:** Provider credentials, addresses, specialties, facility affiliations, care team structures  
**Update Frequency:** Real-time API submissions  
**Authority:** CMS (newly implemented)  
**Access:** REST API with authentication  
**Cost:** Integration costs only; data submission free  
**Usage:** Publish provider data to federal directory for member access  

---

### Malpractice Insurance Carriers
**Description:** Professional liability insurance verification sources  
**Data Elements:** Coverage amounts, policy status, claims history, carrier information  
**Update Frequency:** Annual verification or per request  
**Authority:** Insurance companies; accessed via request letters  
**Access:** Manual verification process or automated feeds where available  
**Cost:** Staff time and postage  
**Usage:** Verify malpractice insurance requirements for network participation  

---

### AMA PECOS (Physician Enrollment, Chain, and Ownership System)
**Description:** CMS system tracking Medicare provider enrollment and ownership interests  
**Data Elements:** Medicare enrollment status, addresses, tax IDs, ownership relationships, adverse actions  
**Update Frequency:** Real-time (CMS-maintained); downloaded weekly  
**Authority:** CMS  
**Access:** PECOS portal (credential-based); data download files  
**Cost:** Free (requires Medicare enrollment)  
**Usage:** Verify Medicare enrollment status and identify ownership compliance issues  

---

## Data Source Integration Matrix

| Data Element | Source | Frequency | Primary Use |
|---|---|---|---|
| NPI | NPPES | Weekly | Network registration, claims processing |
| License | State Boards | Quarterly | Credentialing verification, compliance |
| DEA Registration | DEA | Real-time | Prescribing authority verification |
| Board Certification | ABMS/FCVS | Quarterly | Specialty credential verification |
| Malpractice Insurance | Carriers | Annual | Coverage verification |
| Medicare Status | PECOS | Weekly | Network eligibility |
| Provider Address | NPPES, Facility Systems | Weekly | Directory accuracy |
| Network Status | Internal PMS | Real-time | Claims processing, member access |
| Credentialing History | CAQH CORE | Real-time | Prior verification data |

---

## Data Quality Governance

**Source Prioritization:**
1. Primary sources (state boards, DEA, specialty boards)
2. Aggregated sources (CAQH, NPPES)
3. Internal systems (PMS, facility systems)
4. Provider self-attested data (verification forms)

**Discrepancy Resolution:**
- Prioritize primary source data when discrepancies exist
- Contact provider for clarification within 5 business days
- Document resolution rationale
- Update internal systems with corrected data

**Refresh Cycles:**
- Critical data (licenses, DEA): Quarterly minimum; real-time for re-credentialing
- Supporting data (addresses, phone): Weekly minimum
- Enrichment data (board cert, malpractice): Annual minimum
- Real-time data: Continuous for API-based sources

---

## Security and Compliance

- All external integrations use encrypted connections (HTTPS/TLS)
- API keys and credentials stored in secure vaults
- Access controls enforced at role and data-element levels
- Audit logs maintained for all data source access
- HIPAA Business Associate Agreements (BAAs) required for all vendors
- Data retention policies aligned with regulatory requirements (7-10 years)
