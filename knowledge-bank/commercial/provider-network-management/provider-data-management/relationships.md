# Relationships

## Overview
This section defines the logical and data relationships between entities in Provider Data Management. Understanding these relationships is essential for data modeling, API design, and knowledge graph construction.

---

## Entity Relationship Diagram

```
┌─────────────┐         ┌──────────────────┐
│  Provider   │ 1 ──── N │   Credential     │
└─────────────┘         └──────────────────┘
       │                        │
       │                        │
     1 │                      1 │
       │                        │
       N                        N
       │                        │
┌──────┴──────┐       ┌─────────┴───────┐
│  Address    │       │ External        │
│             │       │ Verification    │
└─────────────┘       └─────────────────┘
       │
       │ 1 ──── N
       │
┌──────────────────┐
│ Hospital/        │
│ Facility         │
│ Affiliation      │
└──────────────────┘


Provider ──── (1:1) ──── CredentialingFile
```

---

## Core Relationships

### Provider ↔ Credential (1:N)

**Description:** One provider may hold multiple credentials (license, DEA, board certifications, malpractice insurance).

**Cardinality:** 1 Provider : N Credentials

**Relationship Type:** Composition (credentials are part of provider record)

**Mandatory/Optional:** Optional (though each provider must have at least a valid license)

**Properties:**
- When Provider is deleted, all related Credentials are soft-deleted (archived)
- When Credential expires, status is automatically updated
- Primary credential (license) is required; others are optional
- Cascade behavior: Provider termination marks all credentials inactive

**Key Constraints:**
- Each Credential has exactly one ProviderID (foreign key)
- ProviderID must exist in Provider table
- Credential type determines verification requirements

**Example:**
```
Provider: Dr. Sarah Smith (NPI 1234567890)
  ├── Credential: Medical License (State of California)
  ├── Credential: DEA Registration
  ├── Credential: Board Certification (American Board of Internal Medicine)
  └── Credential: Malpractice Insurance (Carrier: ABC Insurance)
```

---

### Provider ↔ Address (1:N)

**Description:** Each provider may have multiple practice locations or address types (primary, secondary, mailing, billing).

**Cardinality:** 1 Provider : N Addresses

**Relationship Type:** Aggregation (addresses are associated with provider)

**Mandatory/Optional:** Required (at least one primary address)

**Properties:**
- At least one address must be marked as "Practice" or primary
- Multiple addresses allowed (e.g., practice, billing, mailing)
- Address changes trigger data quality review
- Geocoding performed for member directory purposes

**Address Type Variants:**
- **Practice Address:** Location where provider delivers clinical services
- **Billing Address:** Address for insurance reimbursement
- **Mailing Address:** Address for correspondence
- **Facility Address:** Hospital or facility location (may be same as practice)

**Verification Rules:**
- USPS verification performed for all new addresses
- Coordinates (latitude/longitude) auto-populated
- Address mismatch with NPPES triggers alert

**Example:**
```
Provider: Dr. James Johnson
  ├── Address (Practice): 123 Main St, San Francisco, CA 94102
  ├── Address (Billing): PO Box 456, San Francisco, CA 94103
  └── Address (Facility): 789 Medical Plaza, San Francisco, CA 94104
```

---

### Provider ↔ CredentialingFile (1:1)

**Description:** Each provider has one active credentialing file representing the current credentialing cycle or status.

**Cardinality:** 1 Provider : 1 CredentialingFile (current active file)

**Relationship Type:** Association (one-to-one for active state)

**Mandatory/Optional:** Required for all network providers

**Properties:**
- Each provider has one "current" credentialing file
- Historical files archived (not deleted)
- File status determines provider network eligibility
- Approval status prerequisite for directory publication

**Workflow States:**
1. Not Started → In Progress → Pending Review → Approved/Denied
2. Initial credentialing follows different path than re-credentialing
3. Adverse actions may open new credentialing files

**Timeline Rules:**
- Initial: Completed before network participation
- Re-credentialing: At most 3-year intervals
- Adverse action: Triggered within 30 days of report

**Example:**
```
Provider: Dr. Michael Chen
  └── CredentialingFile (Current - Active)
      ├── Type: Initial Credentialing
      ├── Status: Approved
      ├── Approval Date: 2024-06-15
      ├── Next Due: 2027-06-15
      └── Assigned To: Sarah Williams (Credentialing Specialist)
```

---

### Credential ↔ ExternalVerification (1:N)

**Description:** Each credential may be verified multiple times against external sources over time (annual, per re-credentialing, on-demand).

**Cardinality:** 1 Credential : N ExternalVerifications

**Relationship Type:** Composition (verifications document credential validity)

**Mandatory/Optional:** Required (at least one verification per credential)

**Properties:**
- Multiple verification attempts recorded (successful and unsuccessful)
- Each verification source verified independently
- Verification history maintained for audit compliance
- Verification dates determine credential "current" status

**Verification Schedule:**
- Initial: Before network participation
- Recurring: Quarterly for licenses; annually for DEA and insurance
- Triggered: On provider request; on adverse action report; on credential changes

**Example:**
```
Credential: DEA Registration (Provider: Dr. Johnson)
  ├── ExternalVerification (2024-01-15, DEA, Match)
  ├── ExternalVerification (2023-10-22, DEA, Match)
  └── ExternalVerification (2023-07-08, DEA, Match)
```

---

## Derived and Computed Relationships

### Provider ↔ NetworkStatus (Computed)

**Description:** Provider's network status is derived from credentialing file status and credential expiration dates.

**Derivation Logic:**
```
IF CredentialingFile.Status = "Approved" 
   AND ALL Credentials.Status = "Active" 
   AND ALL Credentials.ExpiryDate > TODAY()
THEN Provider.NetworkStatus = "Active"
ELSE Provider.NetworkStatus = "Inactive" or "Suspended"
```

**Recalculation Frequency:** Real-time on credential/credentialing changes; nightly batch for expiration checks

---

### Provider ↔ DataQualityScore (Computed)

**Description:** Quality score calculated based on data completeness, accuracy, and timeliness.

**Scoring Components:**
- **Completeness:** 40% – All required Tier 1/Tier 2 fields populated
- **Accuracy:** 40% – External verification matches (NPPES, state board)
- **Timeliness:** 20% – LastUpdatedDate within acceptable interval

**Score Calculation:**
```
DataQualityScore = 
  (CompletionRate × 0.4) + (AccuracyRate × 0.4) + (TimelinessScore × 0.2)
```

**Quality Thresholds:**
- ≥80: Publishable to member directory
- 70-79: Publishable with caution; flagged for review
- <70: Not publishable; quarantine and remediate

---

## Cross-Entity Relationships

### Provider → Hospital/Facility Affiliations (N:N)

**Description:** Providers may have privileges at multiple hospitals; hospitals have multiple providers.

**Cardinality:** N Providers : N Facilities

**Bridge Entity:** `ProviderFacilityAffiliation`

**Attributes:**
- ProviderID (FK)
- FacilityID (FK)
- AffiliationType (Enum: Privileges, Employment, Credentialed, Staff)
- PrivilegeStatus (Active, Inactive, Pending)
- AffiliationStartDate
- AffiliationEndDate

**Business Logic:**
- Active provider can have multiple facility affiliations
- Facility changes require credentialing verification
- Hospital privileges verification mandatory for network participation

---

### Provider → Group/Organization (N:1)

**Description:** Solo practitioners or group-affiliated providers; groups manage multiple providers.

**Cardinality:** N Providers : 1 Organization

**Relationship Type:** Association (providers may belong to groups)

**Mandatory/Optional:** Optional

**Properties:**
- GroupAffiliation attribute links provider to organization
- Group-level data may inherit to individual providers
- Tax ID and billing address may be group-level
- Credentialing may be at group or individual level

---

## Temporal Relationships

### Credential Lifecycle Timeline

```
Timeline: Credential Issuance → Active Period → Expiration → Renewal/Termination

IssueDate ──────────── [Active Period] ──────────── ExpiryDate
          ↑                                                ↑
     Verification                                  Re-verification Due
```

**Key Temporal Properties:**
- IssueDate: Start of credential validity
- ExpiryDate: End of credential validity
- VerificationDate: When credential was last verified
- RenewalDeadline: Deadline for renewal submission
- NextVerificationDue: When re-verification is scheduled

**Alert Triggers:**
- 90 days before ExpiryDate: Renewal alert to provider
- At ExpiryDate: Status automatically marked "Expired"
- 30 days after ExpiryDate: Network suspension if not renewed
- NextVerificationDue reached: Schedule re-verification

---

## Relationship Integrity Constraints

### Referential Integrity
- Foreign key constraints enforced at database level
- Orphaned records prevented (no address without provider)
- Cascade deletes for dependent records

### Business Rule Constraints
- Provider must have valid license before network activation
- At least one address required for practice location
- Re-credentialing cycle cannot exceed 3 years
- No future-dated credentials allowed (ExpiryDate > IssueDate)

### Consistency Constraints
- Provider.DataQualityScore must reflect actual data state
- CredentialingFile.Status must be consistent with credential status
- NetworkStatus must reflect credentialing status and credential validity
- Address must have valid city/state/postal code combination

---

## Relationship Dependency Matrix

| From Entity | To Entity | Type | Required | Cardinality | Constraint |
|---|---|---|---|---|---|
| Provider | Credential | Composition | Yes | 1:N | At least 1 (license) |
| Provider | Address | Aggregation | Yes | 1:N | At least 1 |
| Provider | CredentialingFile | Association | Yes | 1:1 | Active file only |
| Credential | ExternalVerification | Composition | Yes | 1:N | At least 1 |
| Provider | Facility | Association | No | N:N | Via bridge table |
| Provider | Organization | Reference | No | N:1 | Optional group |
| CredentialingFile | Credential | Reference | No | 1:N | Links verified creds |

---

## References

- [SOURCE: HL7 FHIR] – Resource relationships and references
- [SOURCE: HIPAA] – Data element linkages for privacy compliance
- [SOURCE: Database Design Best Practices] – Referential integrity and normalization
