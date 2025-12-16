```markdown

# Provider Data Management Knowledge Bank

## Purpose
Provide an overview of the Knowledge Bank for Provider Data Management under Provider Network Management in Commercial. This file serves as the entry point for understanding the scope, objectives, and references for this function.

---

## Structure
Include:
- **Overview**: High-level description of the business function.
- **Scope**: What is included and excluded.
- **Objectives**: Key goals for this function.
- **References**: Industry standards and client-specific policies.

---

### Example Format
# Provider Data Management Knowledge Bank

## Overview
Provider Data Management ensures accurate provider information for claims processing, member access, and compliance. This KB is grounded in the client repository `openmrs-core` and references concrete implementations for model, validation, persistence, and integration.

## Scope
Includes:
- Provider onboarding (see `ProviderService.saveProvider` and `ProviderValidator`)
- Credentialing and attribute management (`ProviderAttribute`, `ProviderAttributeType`)
- Data validation and quality checks (uniqueness checks in `HibernateProviderDAO`)
- Directory accuracy and search (`ProviderService.getProviders`)
- Incoming integrations (HL7 handlers such as `ORUR01Handler`)

Excludes:
- Claims adjudication
- Member enrollment

## Objectives
- Maintain provider data accuracy ≥ 98% (monitor via `getCountOfProviders` and QA tests)
- Ensure compliance with NCQA and HIPAA standards and platform audit/logging
- Support timely updates for credential changes and provider lifecycle operations (retire/unretire)

## References (client-grounded)
- `api/src/main/java/org/openmrs/Provider.java`
- `api/src/main/java/org/openmrs/api/ProviderService.java`
- `api/src/main/java/org/openmrs/validator/ProviderValidator.java`
- `api/src/main/resources/org/openmrs/api/db/hibernate/Provider.hbm.xml`
- `api/src/main/java/org/openmrs/hl7/handler/ORUR01Handler.java`
- [SOURCE: HL7/FHIR]
- [SOURCE: HIPAA]
- [SOURCE: NCQA Guidelines]

```
