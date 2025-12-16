```markdown

# Relationships

## Purpose
Define the relationships between business entities relevant to Provider Data Management. This section is essential for building a Knowledge Graph and understanding data dependencies.

---

## Relationship Structure
For each relationship, include:
- **Entity A**
- **Entity B**
- **Relationship Type** (One-to-One, One-to-Many, Many-to-Many)
- **Description**
- **Cardinality**
- **Constraints**
- **References**

---

### Example Format
**Entity A: Provider**
**Entity B: Person**
- Relationship Type: Many-to-One
- Description: Provider is linked to a `Person` record for demographic and name fields.
- Cardinality: N:1
- References:
  - `api/src/main/java/org/openmrs/Provider.java`

**Entity A: Provider**
**Entity B: ProviderAttribute**
- Relationship Type: One-to-Many
- Description: Providers may have multiple custom attributes stored in `ProviderAttribute`.
- Cardinality: 1:N
- References:
  - `api/src/main/java/org/openmrs/ProviderAttribute.java`
  - `api/src/main/resources/org/openmrs/api/db/hibernate/Provider.hbm.xml` (attributes set mapping)

**Entity A: Provider**
**Entity B: Encounter**
- Relationship Type: Many-to-Many via `EncounterProvider`
- Description: Providers participate in encounters; mapping stored in `EncounterProvider`.
- Cardinality: N:N
- References:
  - `api/src/main/java/org/openmrs/EncounterProvider.java`
  - `api/src/main/resources/org/openmrs/api/db/hibernate/EncounterProvider.hbm.xml`

**Entity A: Provider**
**Entity B: ProviderRole**
- Relationship Type: Many-to-One
- Description: Provider may have a `ProviderRole` (domain-level role introduced in 2.8.x).
- References:
  - `api/src/main/java/org/openmrs/ProviderRole.java`

---

## Notes
- Include **directionality** (e.g., Provider → Credential).
- Define **business rules** for each relationship.
- Use placeholders where client-specific details are missing: `[SOURCE: Client Policy]`

```
