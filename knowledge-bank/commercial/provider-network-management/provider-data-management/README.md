# Provider Data Management Knowledge Bank

## Purpose
This Knowledge Bank documents Provider Data Management for the Commercial LOB (Provider Network Management area). It is grounded in the client repository `openmrs-core` (models, services, validators, persistence mappings, HL7 handlers) and follows the canonical KB format.

## Scope
- Provider onboarding and lifecycle (create, retire, unretire)
- Credentialing metadata and attributes
- Provider search, deduplication, and directory accuracy
- Ingest integrations (HL7, external directory sync)

## Objectives
- Maintain provider data accuracy ≥ 98%
- Ensure regulatory and audit readiness (HIPAA, NCQA)
- Provide clear API/service contracts and DQ rules for engineering

## Client grounding (examples)
- `api/src/main/java/org/openmrs/Provider.java`
- `api/src/main/java/org/openmrs/api/ProviderService.java`
- `api/src/main/java/org/openmrs/validator/ProviderValidator.java`
- `api/src/main/resources/org/openmrs/api/db/hibernate/Provider.hbm.xml`
- `api/src/main/java/org/openmrs/hl7/handler/ORUR01Handler.java`

---

(See other files for Stakeholders, Processes, Entities, APIs, Data Sources, Validation, Prompts.)