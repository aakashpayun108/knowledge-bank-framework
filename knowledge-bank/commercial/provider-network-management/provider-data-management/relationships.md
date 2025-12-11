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
**Entity B: Specialty**
- Relationship Type: One-to-Many
- Description: A provider can have multiple specialties.
- Cardinality: 1:N
- Constraints:
  - Each specialty must be valid and active.
- References:
  - [SOURCE: HL7/FHIR Provider Resource]

**Entity A: Provider**
**Entity B: Location**
- Relationship Type: One-to-Many
- Description: A provider can practice at multiple locations.
- Cardinality: 1:N
- Constraints:
  - Location must be licensed and approved.
- References:
  - [SOURCE: Client Policy]

**Entity A: Provider**
**Entity B: Credential**
- Relationship Type: One-to-Many
- Description: A provider can hold multiple credentials.
- Cardinality: 1:N
- Constraints:
  - Credential must be verified and not expired.
- References:
  - [SOURCE: NCQA Guidelines]

---

## Notes
- Include **directionality** (e.g., Provider → Credential).
- Define **business rules** for each relationship.
- Use placeholders where client-specific details are missing: `[SOURCE: Client Policy]`

```
