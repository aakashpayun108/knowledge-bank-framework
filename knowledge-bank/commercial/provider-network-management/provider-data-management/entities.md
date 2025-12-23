# Entities and Attributes

## Overview
This section defines the core business entities involved in Provider Data Management and their associated attributes with data types, requirements, and constraints.

---

## Core Entity: Provider

**Description:** Individual healthcare provider (physician, nurse practitioner, physician assistant, etc.)

| Attribute | Data Type | Required | Validation Rules | Notes |
|-----------|-----------|----------|------------------|-------|
| provider_id | Integer (PK) | Yes | System-assigned unique ID | Internal identifier; auto-increment |
| npi | String(10) | Yes | Valid NPI format per NPPES | Must exist in CMS NPPES database |
| legal_name | String(255) | Yes | Non-empty; max 255 chars | Legal name from license; first, last, middle name |
| practice_name | String(255) | No | Non-empty if provided; max 255 chars | Alias/assumed name provider uses professionally |
| credentials | String(100) | Yes | Recognized degree codes (MD, DO, NP, PA, etc.) | Board certification and credentials |
| primary_specialty_code | String(20) | Yes | Valid NUCC taxonomy code | From current NUCC code set; updated annually |
| secondary_specialty_codes | String(500) | No | Comma-separated NUCC codes | Additional specialties for multi-specialty providers |
| gender | String(1) | No | M, F, or null | Optional demographic information |
| date_of_birth | Date | No | Valid past date | Used for identity verification; not published to directory |
| license_number | String(50) | Yes | State-specific format | Must match state medical board records |
| license_state | String(2) | Yes | Valid US state postal code | State issuing medical license |
| license_expiration_date | Date | Yes | Future date; validated monthly | Critical tracking field for credential monitoring |
| dea_number | String(20) | Conditional | Valid DEA format if prescriber | Required only for prescribing providers |
| npi_status | String(20) | Yes | Active, Inactive, Deactivated | Validated against NPPES; triggers deactivation if inactive |
| network_status | String(20) | Yes | Active, Inactive, Suspended, Terminated | Controlled vocabulary; defines network participation |
| status_effective_date | Date | Yes | Valid past or current date | Date status change became effective |
| contract_start_date | Date | Yes | Valid past or current date | Date provider joined network |
| contract_end_date | Date | No | Valid future date or null | Date provider left network (if terminated) |
| languages_spoken | String(500) | No | ISO 639-1 language codes, comma-separated | Examples: en, es, fr, vi, ko, zh |
| accepting_patients | Boolean | No | true, false, null | Current accepting new patient status |
| accepting_appointments | Boolean | No | true, false, null | Currently scheduling new appointments |
| board_certified | Boolean | Yes | true, false | Whether board-certified in primary specialty |
| board_certification_status | String(255) | No | Status details if certified | "Board Certified in Internal Medicine - expires 2025-05-30" |
| malpractice_insurance | Boolean | Yes | true, false | Current malpractice coverage required |
| malpractice_carrier | String(255) | No | Insurance carrier name | Only if malpractice_insurance = true |
| malpractice_coverage_amount | String(50) | No | Amount format: "$XXX,XXX" | Example: "$1,000,000 per claim" |
| created_date | DateTime | Yes | System timestamp | Record creation date |
| created_by | String(100) | Yes | User ID of creator | Audit trail field |
| modified_date | DateTime | Yes | System timestamp | Last modification date |
| modified_by | String(100) | Yes | User ID of last modifier | Audit trail field |
| verified_date | DateTime | No | System timestamp if verified | Date PSV completed for credentialing |
| verified_by | String(100) | No | User ID of credentialing specialist | Audit trail for credentialing |

---

## Core Entity: Provider Location

**Description:** Physical practice location or facility where provider delivers care

| Attribute | Data Type | Required | Validation Rules | Notes |
|-----------|-----------|----------|------------------|-------|
| location_id | Integer (PK) | Yes | System-assigned unique ID | Auto-increment |
| provider_id | Integer (FK) | Yes | Must reference valid Provider.provider_id | Foreign key relationship |
| location_name | String(255) | Yes | Non-empty; max 255 chars | Practice or facility name |
| address_line_1 | String(255) | Yes | Non-empty; max 255 chars | Street address (required) |
| address_line_2 | String(255) | No | Max 255 chars | Suite, apt, unit number |
| city | String(100) | Yes | Non-empty; max 100 chars | City name |
| state | String(2) | Yes | Valid US postal code | Two-letter state abbreviation |
| zip_code | String(10) | Yes | Valid ZIP or ZIP+4 format | XXXXX or XXXXX-XXXX |
| phone | String(20) | Yes | Valid US phone format | (XXX) XXX-XXXX or equivalent |
| phone_extension | String(10) | No | Numeric extension if applicable | Call center extension |
| fax | String(20) | No | Valid fax number format | Alternative contact method |
| email | String(255) | No | Valid email format | For provider communications |
| hours_of_operation | String(500) | No | Text description of hours | Example: "Monday-Friday 9am-5pm, Saturday 9am-1pm" |
| parking_available | Boolean | No | true, false, null | Member convenience information |
| wheelchair_accessible | Boolean | No | true, false, null | ADA accessibility; critical for members |
| type | String(50) | Yes | Primary, Secondary, Telehealth | Primary practice location or satellite office |
| primary_flag | Boolean | Yes | true, false | Designates primary location for provider |
| is_active | Boolean | Yes | true, false | Whether location is operational |
| effective_date | Date | Yes | Valid past or current date | Date location became operational |
| end_date | Date | No | Valid future date or null | Date location ceased operations |

---

## Core Entity: Credentialing Record

**Description:** Documentation and status of provider credentialing and re-credentialing cycle

| Attribute | Data Type | Required | Validation Rules | Notes |
|-----------|-----------|----------|------------------|-------|
| credential_id | Integer (PK) | Yes | System-assigned unique ID | Auto-increment |
| provider_id | Integer (FK) | Yes | Must reference valid Provider.provider_id | Links to provider record |
| cycle_number | Integer | Yes | Positive integer | Initial=1; increments with each 3-year cycle |
| cycle_start_date | Date | Yes | Valid past or current date | Date cycle initiated |
| cycle_end_date | Date | Yes | 36 months from start date | Due date for re-credentialing completion |
| status | String(50) | Yes | Pending, In Progress, Approved, Denied, Suspended | Credentialing status |
| status_effective_date | Date | Yes | Valid date | Date status change became effective |
| primary_source_verified | Boolean | Yes | true, false | All credentials verified with original sources |
| psv_completion_date | Date | No | Valid past or current date | Date PSV was completed |
| psv_verified_by | String(100) | No | User ID of credentialing specialist | Audit trail |
| background_screening_completed | Boolean | Yes | true, false | Background check performed |
| background_screening_date | Date | No | Valid past date | Date screening was completed |
| adverse_actions_found | Boolean | Yes | true, false | Any disciplinary actions discovered |
| adverse_action_details | Text | No | Detailed description if applicable | Description of any findings; severity assessment |
| medical_director_review_date | Date | No | Valid past date | Date Medical Director reviewed file |
| medical_director_reviewer | String(100) | No | Provider name | Name of Medical Director who reviewed |
| credentialing_decision | String(50) | No | Approved, Approved with Restrictions, Denied | Final credentialing decision |
| credentialing_decision_date | Date | No | Valid past date | Date decision was made |
| restrictions_details | Text | No | Detailed description if restrictions | Specific restrictions or limitations |
| documents_on_file | Integer | No | Positive integer | Count of supporting documents archived |
| notes | Text | No | Any length | Internal notes or special circumstances |
| archived_flag | Boolean | Yes | true, false | Whether file is archived (no longer active) |
| archive_date | Date | No | Valid past date | Date file was archived |

---

## Core Entity: Facility Affiliation

**Description:** Provider affiliation with hospitals, surgery centers, or other healthcare facilities

| Attribute | Data Type | Required | Validation Rules | Notes |
|-----------|-----------|----------|------------------|-------|
| affiliation_id | Integer (PK) | Yes | System-assigned unique ID | Auto-increment |
| provider_id | Integer (FK) | Yes | Must reference valid Provider.provider_id | Links to provider |
| facility_id | Integer (FK) | Yes | References Facility entity | Links to facility record |
| facility_name | String(255) | Yes | Non-empty | Primary facility identifier |
| npi_facility | String(10) | Yes | Valid NPI format if applicable | Facility NPI for validation |
| privileges_type | String(50) | Yes | Active, Inactive, Limited, Denied | Current status of privileges |
| privileges_start_date | Date | Yes | Valid past or current date | Date privileges granted |
| privileges_expiration_date | Date | No | Valid future date | When privileges expire (if applicable) |
| primary_privileges_flag | Boolean | Yes | true, false | Whether primary privileges holder |
| specialty_privileges | String(255) | No | Specialty description | Specific privileges granted (e.g., "Cardiovascular Surgery") |
| affiliation_status | String(50) | Yes | Active, Inactive, Resigned, Suspended | Status of facility affiliation |
| status_effective_date | Date | Yes | Valid date | When status change became effective |

---

## Supporting Entity: Provider Verification Event

**Description:** Record of verification attempts and results for credentialing

| Attribute | Data Type | Required | Validation Rules | Notes |
|-----------|-----------|----------|------------------|-------|
| verification_id | Integer (PK) | Yes | System-assigned unique ID | Auto-increment |
| credential_id | Integer (FK) | Yes | References Credentialing Record | Links to credentialing cycle |
| verification_type | String(50) | Yes | License, DEA, Specialty Board, Facility, Insurance | Type of verification |
| source_system | String(100) | Yes | State Medical Board, DEA, NPPES, CAQH, etc. | Source of verification |
| verification_date | Date | Yes | Valid past or current date | Date verification was performed |
| verification_method | String(100) | Yes | Manual, API, Portal Access, Phone | How verification was performed |
| result | String(50) | Yes | Pass, Fail, Inconclusive, Warning | Verification result |
| result_details | Text | No | Any length | Description of findings |
| credential_number | String(100) | No | From source system | License/credential number verified |
| expiration_date | Date | No | Valid date | Expiration date per source |
| verified_by | String(100) | Yes | User ID | Staff who performed verification |

---

## Data Quality Metrics Table

| Metric | Entity | Target | Monitoring Frequency |
|--------|--------|--------|----------------------|
| NPI Completeness | Provider | 100% | Daily |
| License Number Match | Provider | 100% | Weekly |
| Address Accuracy | Provider Location | ≥98% | Monthly |
| Specialty Code Validity | Provider | 100% | Monthly |
| Credentialing Status Current | Credentialing Record | 100% | Real-time |
| PSV Documentation | Credentialing Record | 100% | At completion |
| Facility Affiliation Accuracy | Facility Affiliation | ≥95% | Quarterly |

---

## References

- [SOURCE: HL7 FHIR] – Practitioner and PractitionerRole resources
- [SOURCE: NUCC] – Provider Taxonomy Code Set
- [SOURCE: NCQA Standards] – Credentialing documentation requirements
- [SOURCE: CMS NPPES] – NPI validation standards
- [SOURCE: HIPAA] – Data element privacy requirements
