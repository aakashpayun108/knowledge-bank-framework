```markdown

# Stakeholders

## Purpose
Identify all key stakeholders involved in Provider Data Management. This section ensures clarity on roles, responsibilities, and accountability for processes and compliance.

---

## Stakeholder Structure
For each stakeholder, include:
- **Role**
- **Description**
- **Responsibilities**
- **Associated Processes**
- **References**

---

### Example Format
**Role: Provider Relations Manager**
- Description: Oversees provider onboarding and relationship management.
- Responsibilities:
  - Manage provider recruitment, contracting, and primary data accuracy.
  - Coordinate with Credentialing Specialists and Data Stewards.
- Associated Processes:
  - Provider onboarding (calls `ProviderService.saveProvider`)
- References:
  - `api/src/main/java/org/openmrs/api/ProviderService.java`

**Role: Credentialing Specialist**
- Description: Handles provider credential verification and compliance.
- Responsibilities:
  - Validate licenses and certifications (use CAQH/NPPES where applicable).
  - Maintain credentialing records as `ProviderAttribute` entries.
- Associated Processes:
  - Credentialing workflow (validation and status updates)
- References:
  - `api/src/main/java/org/openmrs/ProviderAttribute.java`
  - [SOURCE: NCQA Guidelines]

**Role: Data Steward (Provider Data Owner)**
- Description: Ensures data quality and governance for Provider entities.
- Responsibilities:
  - Define validation rules and DQ thresholds.
  - Approve schema changes (Hibernate mapping and Liquibase migrations).
- Associated Processes:
  - Data quality monitoring, retire/merge policies
- References:
  - `api/src/main/resources/org/openmrs/api/db/hibernate/Provider.hbm.xml`

**Role: Integration Engineer**
- Description: Implements integrations and handles HL7 ingestion and external syncs.
- Responsibilities:
  - Map external provider identifiers to internal `Provider` records.
  - Implement HL7 handlers and mapping logic (see `ORUR01Handler`).
- References:
  - `api/src/main/java/org/openmrs/hl7/handler/ORUR01Handler.java`

**Role: Compliance Officer**
- Description: Ensures adherence to regulatory and contractual compliance.
- Responsibilities:
  - Audit audit logs (`@Audited` annotations) and ensure HIPAA controls.
- References:
  - `api/src/main/java/org/openmrs/Provider.java` (annotated `@Audited`)
  - [SOURCE: HIPAA Privacy Rule]

---

## Notes
- Include **internal roles** (e.g., Data Governance Team) and **external stakeholders** (e.g., Providers, Regulatory Bodies).
- Use placeholders where client-specific details are missing:
  `[SOURCE: Client Policy]`

```
