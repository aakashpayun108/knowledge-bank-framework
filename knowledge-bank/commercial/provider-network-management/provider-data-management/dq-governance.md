# Data Quality & Governance

## Goals
- Accuracy: provider records should accurately represent real-world entities.
- Completeness: required fields (person/name, identifier) must be present.
- Timeliness: updates applied within SLA.

## Rules & Enforcement
- **Person or Name Required**: enforced by `ProviderValidator` (`Provider.error.personOrName.required`).
- **Retire Reason Required**: enforced by `ProviderValidator` when retiring.
- **Identifier Uniqueness**: checked by `isProviderIdentifierUnique` and DAO queries.

## Monitoring
- Use tests and DQ pipelines referencing `ProviderService` queries and validator rules.
- QA test references: `api/src/test/java/org/openmrs/validator/ProviderValidatorTest.java`