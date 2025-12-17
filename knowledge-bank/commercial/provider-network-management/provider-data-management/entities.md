# Entities

## Purpose
List business entities for Provider Data Management and map to client model artifacts.

### Provider
- Description: Person or account that provides clinical services.
- Fields:
  - `providerId` (Integer, PK) — `provider_id` column
  - `person` (Person) — linked person record
  - `identifier` (String) — external identifier
  - `role`, `speciality` (Concept)
  - `providerRole` (ProviderRole)
  - `uuid` (String, unique)
  - `retired`, `retireReason` (soft delete fields)
- Source: `api/src/main/java/org/openmrs/Provider.java`, `api/src/main/resources/org/openmrs/api/db/hibernate/Provider.hbm.xml`

### ProviderRole
- Description: Domain role assigned to a provider.
- Source: `api/src/main/java/org/openmrs/ProviderRole.java`

### ProviderAttribute / ProviderAttributeType
- Description: Key-value metadata for providers.
- Source: `api/src/main/java/org/openmrs/ProviderAttribute.java`, `ProviderAttributeType.java`

### EncounterProvider
- Description: Mapping between Encounters and Providers.
- Source: `api/src/main/java/org/openmrs/EncounterProvider.java`