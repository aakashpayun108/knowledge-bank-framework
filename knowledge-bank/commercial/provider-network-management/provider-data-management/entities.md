# Entities and Attributes

## Overview
This section defines the primary business entities in Provider Data Management and their attributes. These entities form the foundation of data modeling, validation, and knowledge graph generation.

---

## Entity: Provider

**Description:** Individual healthcare professional or solo practitioner delivering clinical services within the network.

| Attribute | Type | Required | Format/Constraints | Notes |
|-----------|------|----------|-------------------|-------|
| ProviderID | String | Yes | Unique identifier (alphanumeric, max 20 chars) | Internal system identifier; auto-generated |
| NPI | String | Yes | 10-digit numeric; validated against NPPES | National Provider Identifier; primary key |
| FirstName | String | Yes | Min 2, max 50 chars; alphabetic | Birth name or current legal name |
| LastName | String | Yes | Min 2, max 50 chars; alphabetic | Birth name or current legal name |
| MiddleName | String | No | Max 50 chars | Optional middle name |
| NameSuffix | String | No | Jr, Sr, II, III, IV | Generational suffix |
| Gender | Enum | Yes | M, F, Other, Unknown | Biological sex at birth |
| DateOfBirth | Date | Yes | YYYY-MM-DD; past date | Age validation for licensing |
| PrimarySpecialty | String | Yes | NUCC taxonomy code | Primary clinical specialty |
| SecondarySpecialties | Array | No | NUCC taxonomy codes | Additional specialties or sub-specialties |
| LicenseNumber | String | Yes | State-specific format | State medical board identifier |
| LicenseState | String | Yes | 2-letter state code | State where primary license issued |
| LicenseStatus | Enum | Yes | Active, Inactive, Expired, Suspended, Revoked | Current license status |
| LicenseIssueDate | Date | Yes | YYYY-MM-DD | Date license issued |
| LicenseExpiryDate | Date | Yes | YYYY-MM-DD | Date license expires or expired |
| DEANumber | String | Conditional | 9-character alphanumeric | Required if prescribing medications |
| DEAStatus | Enum | Conditional | Active, Inactive, Expired | Status of DEA registration |
| DEAExpiryDate | Date | Conditional | YYYY-MM-DD | When DEA registration expires |
| BoardCertification | Boolean | No | True/False | Whether board-certified in specialty |
| CertifyingBoard | String | Conditional | Board organization name | If board-certified, certifying board |
| CertificationNumber | String | Conditional | Board-specific format | Board certification identifier |
| CertificationStatus | Enum | Conditional | Current, Expired, In Process | Status of board certification |
| MalpracticeInsurance | Boolean | Yes | True/False | Active malpractice coverage required |
| InsuranceCarrier | String | Conditional | Carrier company name | Name of insurance company |
| InsurancePolicyNumber | String | Conditional | Policy identifier | Policy number or ID |
| InsuranceCoverageAmount | Decimal | Conditional | Numeric amount (min threshold varies) | Coverage limit amount |
| InsuranceExpiryDate | Date | Conditional | YYYY-MM-DD | Policy expiration date |
| PrimaryAddress | Address | Yes | Valid street address | Physical practice location |
| SecondaryAddresses | Array | No | Valid street addresses | Additional practice locations |
| PrimaryPhoneNumber | Phone | Yes | 10-digit with area code; E.164 format | Main contact number |
| SecondaryPhoneNumber | Phone | No | 10-digit with area code; E.164 format | Alternative contact number |
| EmailAddress | String | Yes | Valid email format (RFC 5322) | Primary contact email |
| SecondaryEmailAddress | String | No | Valid email format | Alternative email |
| Languages | Array | Yes | ISO 639-1 codes (min 1; English default) | Languages spoken by provider |
| NetworkStatus | Enum | Yes | Active, Inactive, Suspended, Terminated, Pending | Current network participation status |
| AcceptingNewPatients | Boolean | Yes | True/False | Whether accepting new patient enrollments |
| NetworkJoinDate | Date | Yes | YYYY-MM-DD | Date provider joined network |
| TerminationDate | Date | Conditional | YYYY-MM-DD | Date provider left network (if applicable) |
| TerminationReason | String | Conditional | Free-text or standard reason codes | Reason for network termination |
| TaxID | String | Yes | EIN or SSN format; 9-digit | Federal tax identifier |
| GroupAffiliation | String | No | Organization name | Medical group or practice affiliation |
| HospitalAffiliations | Array | No | Hospital/facility names | Hospitals with privileges |
| CredentialingStatus | Enum | Yes | Approved, Denied, Pending, Re-credentialing | Credentialing workflow status |
| LastCredentialingDate | Date | No | YYYY-MM-DD | Date of most recent credentialing |
| NextCredentialingDueDate | Date | Yes | YYYY-MM-DD | Scheduled re-credentialing date |
| DataQualityScore | Decimal | Yes | 0-100; numeric | Overall data quality rating |
| LastUpdatedDate | DateTime | Yes | ISO 8601 format | Last modification timestamp |
| UpdatedByUser | String | Yes | System user ID | User who made last update |

---

## Entity: Credential

**Description:** Certification, license, or qualification validating provider eligibility and competency.

| Attribute | Type | Required | Format/Constraints | Notes |
|-----------|------|----------|-------------------|-------|
| CredentialID | String | Yes | Unique identifier | Auto-generated |
| ProviderID | String | Yes | FK to Provider | Links to provider record |
| CredentialType | Enum | Yes | License, DEA, Board Cert, Malpractice, Other | Classification of credential |
| IssuingAuthority | String | Yes | State board, DEA, specialty board, insurer | Organization issuing credential |
| CredentialNumber | String | Yes | Authority-specific format | Unique credential identifier |
| IssueDate | Date | Yes | YYYY-MM-DD | Date credential issued |
| ExpiryDate | Date | Yes | YYYY-MM-DD | Date credential expires |
| Status | Enum | Yes | Active, Expired, Suspended, Revoked | Current credential status |
| VerificationStatus | Enum | Yes | Verified, Unverified, In Progress | Primary source verification status |
| VerificationDate | Date | Conditional | YYYY-MM-DD | Date verification performed |
| VerificationMethod | String | Yes | Primary Source, CAQH, Self-Attested | How credential was verified |
| VerificationSource | String | Yes | Specific authority or system | Details of verification source |
| VerificationDocument | String | No | Document reference or file path | Proof of verification |
| RenewalRequired | Boolean | Yes | True/False | Whether renewal is needed |
| RenewalDeadline | Date | Conditional | YYYY-MM-DD | Last date for renewal submission |
| AttachmentCount | Integer | Yes | Numeric; ≥0 | Number of supporting documents |
| Notes | Text | No | Max 500 chars | Additional credential information |
| LastUpdatedDate | DateTime | Yes | ISO 8601 format | Last modification timestamp |

---

## Entity: Address

**Description:** Physical location information for provider practice or facility.

| Attribute | Type | Required | Format/Constraints | Notes |
|-----------|------|----------|-------------------|-------|
| AddressID | String | Yes | Unique identifier | Auto-generated |
| AddressType | Enum | Yes | Practice, Billing, Mailing, Facility | Classification of address |
| StreetAddress1 | String | Yes | Max 100 chars | Street address line 1 |
| StreetAddress2 | String | No | Max 100 chars | Street address line 2 (apt, suite) |
| City | String | Yes | Max 50 chars | City name |
| StateProvince | String | Yes | 2-letter state code or province | State or province |
| PostalCode | String | Yes | 5-digit or 9-digit with hyphen (USPS) | ZIP code |
| CountryCode | String | Yes | 2-letter ISO 3166 code | Country (default: US) |
| GeocodeLatitude | Decimal | No | -90 to 90; 6 decimal places | Geographic latitude |
| GeocodeLongitude | Decimal | No | -180 to 180; 6 decimal places | Geographic longitude |
| IsVerified | Boolean | Yes | True/False | Address verified against authoritative source |
| VerificationDate | Date | Conditional | YYYY-MM-DD | Date address verified |
| VerificationSource | String | Conditional | USPS, Google Maps, NPPES | Source of verification |

---

## Entity: CredentialingFile

**Description:** Credentialing documentation and workflow state for a provider.

| Attribute | Type | Required | Format/Constraints | Notes |
|-----------|------|----------|-------------------|-------|
| FileID | String | Yes | Unique identifier | Auto-generated |
| ProviderID | String | Yes | FK to Provider | Links to provider |
| CredentialingType | Enum | Yes | Initial, Re-credentialing, Adverse Action | Type of credentialing cycle |
| CycleStartDate | Date | Yes | YYYY-MM-DD | When credentialing cycle began |
| CycleTargetDate | Date | Yes | YYYY-MM-DD | Expected completion date |
| CycleCompletionDate | Date | Conditional | YYYY-MM-DD | Actual completion date |
| WorkflowStatus | Enum | Yes | Not Started, In Progress, Pending Review, Approved, Denied, On Hold | Current workflow state |
| AssignedSpecialist | String | Yes | User ID | Credentialing specialist assigned |
| CredentialingDecision | Enum | Conditional | Approved, Denied, Deferred | Final credentialing decision |
| DecisionDate | Date | Conditional | YYYY-MM-DD | Date decision made |
| DecisionRationale | Text | Conditional | Max 1000 chars | Justification for decision |
| AppealStatus | Enum | No | No Appeal, Appeal Pending, Appeal Approved, Appeal Denied | Status of credentialing appeal (if any) |
| AppealDate | Date | Conditional | YYYY-MM-DD | Date appeal filed |
| DocumentCount | Integer | Yes | Numeric; ≥0 | Number of supporting documents |
| VerificationCount | Integer | Yes | Numeric; ≥0 | Number of verifications completed |
| ComplianceFlags | Array | No | Standard flags or custom codes | Noted compliance issues |
| LastUpdatedDate | DateTime | Yes | ISO 8601 format | Last modification timestamp |

---

## Entity: ExternalVerification

**Description:** Record of verification against external authoritative sources.

| Attribute | Type | Required | Format/Constraints | Notes |
|-----------|------|----------|-------------------|-------|
| VerificationID | String | Yes | Unique identifier | Auto-generated |
| CredentialID | String | Yes | FK to Credential | Links to credential |
| SourceSystem | String | Yes | NPPES, DEA, State Board, Specialty Board, CAQH, Malpractice Carrier | External verification source |
| VerificationDate | Date | Yes | YYYY-MM-DD | Date verification performed |
| VerificationResult | Enum | Yes | Match, Mismatch, Not Found, Inconclusive | Outcome of verification |
| VerificationDetails | Text | No | Max 500 chars | Specific findings from verification |
| DocumentReference | String | No | File path or document ID | Proof document |
| VerifiedByUser | String | Yes | User ID | Staff member performing verification |
| NextVerificationDue | Date | No | YYYY-MM-DD | When re-verification is due |

---

## Data Type Specifications

### Address Complex Type
```
{
  "addressID": "string",
  "addressType": "enum",
  "streetAddress1": "string",
  "streetAddress2": "string",
  "city": "string",
  "stateProvince": "string",
  "postalCode": "string (regex: ^\d{5}(?:-\d{4})?$)",
  "countryCode": "string",
  "geocodeLatitude": "number",
  "geoCodeLongitude": "number",
  "isVerified": "boolean"
}
```

### Phone Complex Type
```
{
  "phoneNumber": "string (regex: ^(\+1)?(\d{3})[-.\s]?(\d{3})[-.\s]?(\d{4})$)",
  "phoneType": "enum (Mobile, Landline, Fax)",
  "isPreferred": "boolean",
  "isPrimary": "boolean"
}
```

---

## Entity Validation Rules

**Provider Validations:**
- NPI must be 10 digits; verified against NPPES
- LicenseExpiryDate must be after IssueDate
- NetworkJoinDate must be before or equal to current date
- At least one language must be specified (English default)
- DataQualityScore calculated based on field completeness and accuracy

**Credential Validations:**
- ExpiryDate must be after IssueDate
- CredentialType must match the kind of credential
- VerificationDate must be on or after IssueDate
- Status must be updated when ExpiryDate is reached

**Address Validations:**
- PostalCode must match state/city
- StreetAddress1 is required; StreetAddress2 optional
- CountryCode defaults to "US" if not provided
- GeocodeLatitude must be between -90 and 90

---

## References

- [SOURCE: HL7 FHIR] – Practitioner and PractitionerRole resources
- [SOURCE: HIPAA] – Minimum necessary data elements for privacy compliance
- [SOURCE: NCQA] – Required credentialing data elements
- [SOURCE: NUCC] – Provider taxonomy classification standards
