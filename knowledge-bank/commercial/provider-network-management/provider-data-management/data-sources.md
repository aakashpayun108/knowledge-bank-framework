# Data Sources

## Client-grounded sources
- **Relational DB (Provider table)**
  - Mapping: `api/src/main/resources/org/openmrs/api/db/hibernate/Provider.hbm.xml`
  - Fields: provider_id, person_id, identifier, role_id, speciality_id, provider_role_id, uuid, retired
- **Service layer**
  - `ProviderService` / `ProviderServiceImpl` / `HibernateProviderDAO`
- **HL7 integrations**
  - Incoming provider data via `ORUR01Handler` and HL7 constants
- **Liquibase**
  - Schema and data snapshots, including `provider.unknownProviderUuid` global property
- **Tests and fixtures**
  - See `api/src/test/java/org/openmrs/api/ProviderServiceTest.java` and `ProviderValidatorTest.java` for examples used in QA