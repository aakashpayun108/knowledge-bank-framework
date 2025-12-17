# Standards

## Industry & Platform Standards

- **HL7/FHIR** — recommended for RESTful exchanges and mappings (map to Practitioner/PractitionerRole or Organization where appropriate).
  - Client example: `api/src/main/java/org/openmrs/hl7/handler/ORUR01Handler.java` for HL7 ingestion.

- **HIPAA** — privacy and security controls for PHI. Platform uses audit and authorization annotations for key actions.
  - Example: `@Audited` usage on `api/src/main/java/org/openmrs/Provider.java`.

- **NCQA** — credentialing and periodic re-validation norms (e.g., 36 months).

- **Change management / Schema** — use Liquibase for schema/data migrations (global properties like `provider.unknownProviderUuid`).
  - References: `api/src/main/resources/org/openmrs/liquibase/`