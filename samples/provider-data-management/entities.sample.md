
# Entities

**Entity: Provider**
- Attributes:
  - ProviderID (String, Unique)
  - Name (String)
  - NPI (String)
  - Specialty (String)
  - Location (String)

**Entity: Credential**
- Attributes:
  - CredentialID (String, Unique)
  - Type (String)
  - IssueDate (Date)
  - ExpiryDate (Date)
