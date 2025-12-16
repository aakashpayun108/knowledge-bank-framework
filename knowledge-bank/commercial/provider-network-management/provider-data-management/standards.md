```markdown

# Standards

## Purpose
Document all industry standards, regulatory frameworks, and client-specific policies applicable to Provider Data Management. This section ensures compliance and interoperability across systems and processes.

---

## Standards Structure
For each standard, include:
- **Standard Name**
- **Description**
- **Applicable Scope** (LOB, Business Area, Function)
- **Key Requirements**
- **References**

---

### Example Format
**Standard: HL7 (existing client usage) / FHIR (recommended mapping)**
- Description: HL7 message handlers are used by the platform to ingest provider data (see `ORUR01Handler`). FHIR Provider resource is recommended for REST-based integrations.
- Applicable Scope: Provider data exchange and API integrations.
- Key Requirements:
  - For HL7 ingestion, map segments to `Provider` entity reliably (see `ORUR01Handler`).
  - For RESTful exchange, map to FHIR `Practitioner`/`PractitionerRole` or `Organization` as needed.
- References:
  - `api/src/main/java/org/openmrs/hl7/handler/ORUR01Handler.java`
  - [SOURCE: HL7 Official Documentation]

**Standard: HIPAA Privacy Rule & Auditability**
- Description: Ensure PHI and provider-related data are protected; Provider model uses `@Audited` for change history.
- Key Requirements:
  - Ensure audit logs are enabled and retained per policy.
  - Encrypt sensitive fields in transit and at rest.
- References:
  - `api/src/main/java/org/openmrs/Provider.java` (annotated `@Audited`)
  - [SOURCE: HIPAA Guidelines]

**Standard: Change Management & Schema Evolution**
- Description: Use Liquibase for schema and data migrations (global properties like `provider.unknownProviderUuid`).
- References:
  - `api/src/main/resources/org/openmrs/liquibase/updates/liquibase-update-to-latest-2.0.x.xml`
  - `api/src/main/resources/org/openmrs/liquibase/snapshots/core-data/liquibase-core-data-2.8.x.xml`

---

## Notes
- Include **industry-wide standards** (HL7, HIPAA, NCQA) and **client-specific policies**.
- Use placeholders where client-specific details are missing: `[SOURCE: Client Policy]`

```
