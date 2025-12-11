# Relationships

## Purpose
Define the relationships between business entities relevant to Provider Outreach and Support. This section is essential for building a Knowledge Graph and understanding data dependencies.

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

## Example Format

**Entity A: Provider**
**Entity B: Training Program**
- Relationship Type: Many-to-Many
- Description: A provider can enroll in multiple training programs; a training program can be assigned to multiple providers.
- Cardinality: N:M
- Constraints:
  - Provider must be active in the network to enroll.
  - Training program must be published before assignment.
- References:
  - [SOURCE: Training Standards]

**Entity A: Provider**
**Entity B: Support Ticket**
- Relationship Type: One-to-Many
- Description: A provider can have multiple support tickets; each ticket is associated with one provider.
- Cardinality: 1:N
- Constraints:
  - Provider must exist in the database before creating a ticket.
  - Ticket status must be tracked throughout its lifecycle.
- References:
  - [SOURCE: Support SLA Documentation]

**Entity A: Provider**
**Entity B: Satisfaction Survey**
- Relationship Type: Many-to-Many
- Description: A provider can respond to multiple surveys; a survey can collect responses from multiple providers.
- Cardinality: N:M
- Constraints:
  - Survey must be published before distribution.
  - Provider responses are anonymous and aggregated for analysis.
- References:
  - [SOURCE: Provider Communication Guidelines]

**Entity A: Communication Campaign**
**Entity B: Provider**
- Relationship Type: Many-to-Many
- Description: A campaign can target multiple providers; a provider can receive multiple campaigns.
- Cardinality: N:M
- Constraints:
  - Campaign must respect provider communication preferences.
  - Campaign content must comply with regulatory requirements.
- References:
  - [SOURCE: Provider Communication Guidelines]

**Entity A: Provider**
**Entity B: Contract**
- Relationship Type: One-to-Many
- Description: A provider can have multiple active contracts; each contract pertains to one provider.
- Cardinality: 1:N
- Constraints:
  - Contract must have a valid start and end date.
  - Provider must maintain at least one active contract to participate in network.
- References:
  - [SOURCE: Client Policy]

---

## Notes
- Include **directionality** (e.g., Provider → Support Ticket).
- Define **business rules** for each relationship.
- Use placeholders where client-specific details are missing:
  `[SOURCE: Client Policy]`
