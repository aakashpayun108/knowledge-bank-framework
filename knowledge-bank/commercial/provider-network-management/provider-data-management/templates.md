```markdown

# Templates

## Purpose
Provide reusable templates for SDLC artifacts, process documentation, and compliance outputs related to Provider Data Management. These templates ensure consistency and accelerate automation.

---

## Template Structure
For each template, include:
- **Template Name**
- **Description**
- **Use Case**
- **Format** (Markdown, Excel, JSON, etc.)
- **Sections Included**
- **References**

---

### Example Format
**Template Name: Provider Onboarding Form (example fields)**
- Description: Captures provider details for onboarding and credentialing.
- Use Case: Used during provider recruitment and network setup and for automated ingest.
- Format: JSON / Web Form / Markdown
- Sections Included:
  - Provider Name / Person link
  - Identifier(s)
  - Role / Specialty
  - ProviderRole
  - Credential Details (type, issue, expiry)
  - Attributes (key/value)
- References:
  - `api/src/main/java/org/openmrs/Provider.java`

**Template Name: Credentialing Checklist**
- Description: Checklist for verifying provider credentials.
- Use Case: Ensures compliance with NCQA and client-specific standards.
- Format: Excel / Markdown
- Sections Included:
  - License Verification
  - Certification Check
  - Background Screening
  - Expiry Date Validation
- References:
  - [SOURCE: NCQA Standards]

**Template Name: API Documentation Template**
- Description: Standard format for documenting APIs.
- Use Case: Used for Provider Directory and Credentialing APIs.
- Format: Markdown
- Sections Included:
  - API Name
  - Endpoints
  - Request Parameters
  - Response Format
  - Authentication
- References:
  - [SOURCE: HL7/FHIR Provider Resource]

---

## Notes
- Include templates for **requirements**, **wireframes**, **test cases**, and **risk analysis**.
- Use placeholders where client-specific details are missing: `[SOURCE: Client Policy]`

```
