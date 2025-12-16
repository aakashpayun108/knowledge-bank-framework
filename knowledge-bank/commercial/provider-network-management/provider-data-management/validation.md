```markdown

# Validation Rules

## Purpose
Define all validation rules for data, processes, and compliance related to Provider Data Management. This section ensures data integrity, operational accuracy, and adherence to regulatory standards.

---

## Validation Rule Structure
For each rule, include:
- **Rule Name**
- **Description**
- **Validation Criteria**
- **Data Elements Involved**
- **Error Handling**
- **References**

---

### Example Format
**Rule Name: Validate NPI**
- Description: Ensure the National Provider Identifier (NPI) is valid and active.
- Validation Criteria:
  - NPI must be 10 digits.
  - Must exist in NPPES database.
- Data Elements Involved:
  - ProviderID
  - NPI
- Error Handling:
  - Reject record if NPI is invalid.
  - Log error for manual review.
- References:
  - [SOURCE: CMS NPPES Guidelines]

**Rule Name: Credential Expiry Check**
- Description: Validate that provider credentials are current.
- Validation Criteria:
  - Expiry date must be greater than today’s date.
- Data Elements Involved:
  - CredentialID
  - ExpiryDate
- Error Handling:
  - Flag provider for re-credentialing.
- References:
  - [SOURCE: NCQA Standards]

**Rule Name: Address Format Validation**
- Description: Ensure provider address follows standard format.
- Validation Criteria:
  - Must include street, city, state, ZIP.
- Data Elements Involved:
  - Address
- Error Handling:
  - Prompt correction before saving.
- References:
  - [SOURCE: USPS Address Standards]

---

### Client-grounded Validation Rules (from `openmrs-core`)
**Rule Name: Person or Name Required**
- Description: A Provider must be linked to a `Person` or have a non-blank `name`.
- Validation Criteria:
  - If `person` is null and `name` is blank => validation error `Provider.error.personOrName.required`.
- Data Elements Involved: `person`, `name`
- Error Handling: Reject save; surface validation error for UI and APIs.
- References:
  - `api/src/main/java/org/openmrs/validator/ProviderValidator.java`

**Rule Name: Retire Reason Required**
- Description: If a provider is retired (`retired=true`) then `retireReason` must be provided.
- Validation Criteria:
  - `retired == true && retireReason == blank` => validation error `Provider.error.retireReason.required`.
- Data Elements Involved: `retired`, `retireReason`
- Error Handling: Reject retire operation; return descriptive message.
- References:
  - `api/src/main/java/org/openmrs/validator/ProviderValidator.java`

**Rule Name: Identifier Uniqueness**
- Description: Provider `identifier` values should be unique (excluding retired providers as per the DAO checks).
- Validation Criteria:
  - `isProviderIdentifierUnique(provider)` must return true to allow save.
- Data Elements Involved: `identifier`, `providerId`
- Error Handling: Reject save with uniqueness violation; provide instructions to merge or change identifier.
- References:
  - `api/src/main/java/org/openmrs/api/ProviderService.java`
  - `api/src/main/java/org/openmrs/api/db/hibernate/HibernateProviderDAO.java`

---

## Notes
- Include rules for **data quality**, **regulatory compliance**, and **business logic**.
- Use placeholders where client-specific details are missing:
  `[SOURCE: Client Policy]`

```
