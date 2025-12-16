```markdown

# Entities

## Purpose
Define all business entities relevant to Provider Data Management and their attributes. This ensures clarity for data modeling and Knowledge Graph generation.

---

## Entity Structure
For each entity, include:
- **Entity Name**
- **Description**
- **Attributes** (with data type and constraints)

---

### Example Format
**Entity: Provider**
- Description: A healthcare professional or organization delivering services.
- Attributes:
  - ProviderID (String, Unique)
  - Name (String)
  - NPI (String, Must be valid)
  - Specialty (String)
  - Location (String)
  - CredentialStatus (Enum: Active, Expired)

**Client-grounded entities (based on `openmrs-core`)**
Below are canonical entities and attributes extracted from the client repository (`openmrs-core`). Source files: `api/src/main/java/org/openmrs/Provider.java`, `api/src/main/java/org/openmrs/ProviderRole.java`, `api/src/main/java/org/openmrs/ProviderAttribute.java`, `api/src/main/java/org/openmrs/EncounterProvider.java`, `api/src/main/resources/org/openmrs/api/db/hibernate/Provider.hbm.xml`.

### Entity: Provider
**Description:** A healthcare professional who may provide care during an encounter. (See `Provider.java`)

Field | Type | Required | Notes
---|---:|---|---
`providerId` | Integer | Yes | Primary key; corresponds to `provider_id` column in DB (see `Provider.hbm.xml`).
`person` | `Person` | Conditional | Linked person record; recommended to use person.name for display (`getName()` returns person full name).
`identifier` | String | Optional | External identifier; uniqueness enforced via `isProviderIdentifierUnique` checks in `ProviderService`.
`role` | `Concept` | Optional | Clinical role concept (since 2.2 in `Provider.java`).
`speciality` | `Concept` | Optional | Specialty concept (since 2.2 in `Provider.java`).
`providerRole` | `ProviderRole` | Optional | Domain role (since 2.8.0).
`uuid` | String | Yes | Unique UUID column; used for global properties (e.g., `provider.unknownProviderUuid`).
`retired` | Boolean | No | Soft-delete flag. `retireReason` required when retired (validated in `ProviderValidator`).
`attributes` | Set<`ProviderAttribute`> | No | Custom metadata attributes stored in `provider_attribute` table.

### Entity: ProviderRole
**Description:** Business or administrative role (e.g., attending, ordering) associated with a provider.

Field | Type | Required | Notes
---|---:|---|---
`providerRoleId` | Integer | Yes | PK
`name` | String | Yes | Metadata name
`uuid` | String | Yes | Unique identifier

### Entity: ProviderAttribute
**Description:** Key/value metadata for a provider; modeled via `ProviderAttribute` and `ProviderAttributeType`.

Field | Type | Required | Notes
---|---:|---|---
`attributeId` | Integer | Yes | PK
`attributeType` | `ProviderAttributeType` | Yes | Type lookup
`value` | String | Optional | Attribute value

### Entity: EncounterProvider
**Description:** Many-to-many mapping between encounters and providers.

Field | Type | Required | Notes
---|---:|---|---
`encounterProviderId` | Integer | Yes | PK
`encounter` | `Encounter` | Yes | FK to encounter
`provider` | `Provider` | Yes | FK to provider
`encounterRole` | `EncounterRole` | Conditional | Role within the encounter

---

**Notes:**
- Validation rules are enforced in `ProviderValidator.java` (e.g., `Provider.error.personOrName.required`, `Provider.error.retireReason.required`).
- Tests exist demonstrating expected behavior in `api/src/test/java/org/openmrs/validator/ProviderValidatorTest.java` and `api/src/test/java/org/openmrs/api/ProviderServiceTest.java`.

```
