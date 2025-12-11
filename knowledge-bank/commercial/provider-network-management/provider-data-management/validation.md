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

## Notes
- Include rules for **data quality**, **regulatory compliance**, and **business logic**.
- Use placeholders where client-specific details are missing:
  `[SOURCE: Client Policy]`

```
