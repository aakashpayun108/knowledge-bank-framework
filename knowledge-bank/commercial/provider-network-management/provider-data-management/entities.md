```markdown

# Entities

## Purpose
Define all business entities relevant to Provider Data Management and their attributes. This ensures clarity for data modeling and Knowledge Graph generation.

---

## Entity Structure
For each entity, include:
- **Entity Name**
- **Description**
- **Attributes** (with data type and constraints)

---

### Example Format
**Entity: Provider**
- Description: A healthcare professional or organization delivering services.
- Attributes:
  - ProviderID (String, Unique)
  - Name (String)
  - NPI (String, Must be valid)
  - Specialty (String)
  - Location (String)
  - CredentialStatus (Enum: Active, Expired)

**Entity: Credential**
- Description: Certification or license details for a provider.
- Attributes:
  - CredentialID (String, Unique)
  - Type (String)
  - IssueDate (Date)
  - ExpiryDate (Date)

```
