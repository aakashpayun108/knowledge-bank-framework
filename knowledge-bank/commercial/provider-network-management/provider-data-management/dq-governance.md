```markdown

# Data Quality & Governance

## Purpose
Define the rules, policies, and processes that ensure data accuracy, completeness, timeliness, and compliance for Provider Data Management. This section is critical for maintaining trust in data used for operations, analytics, and regulatory reporting.

---

## Data Quality Dimensions
For each dimension, include:
- **Dimension Name** (Accuracy, Completeness, Timeliness, Consistency)
- **Definition**
- **Measurement Criteria**
- **Thresholds**
- **Monitoring Frequency**

---

### Example Format
**Dimension: Accuracy**
- Definition: Degree to which provider data reflects real-world values.
- Measurement Criteria:
  - Identifier uniqueness (checked via `isProviderIdentifierUnique`/DAO queries).
  - Person linkage correctness (`Provider.getName()` should reflect `Person` full name when linked).
- Threshold: ≥ 98%
- Monitoring Frequency: Monthly
- References:
  - `api/src/main/java/org/openmrs/api/ProviderService.java`

**Dimension: Completeness**
- Definition: Required fields are populated for active providers.
- Measurement Criteria:
  - `person` or `name` exists (enforced by `ProviderValidator`).
  - Credential attributes exist for active providers.
- Threshold: ≥ 95%
- Monitoring Frequency: Quarterly
- References:
  - `api/src/main/java/org/openmrs/validator/ProviderValidator.java`

**Governance Policies**
- Policy: Identifier Uniqueness
  - Enforcement: DAO-level checks in `HibernateProviderDAO.isProviderIdentifierUnique`.
  - Remediation: Merge records or update identifiers.
- Policy: Retire/Unretire Process
  - Enforcement: `retireReason` required; audit entries created via `@Audited`.

**Testing & QA**
- Use tests in `api/src/test/java/org/openmrs/validator/ProviderValidatorTest.java` and `ProviderServiceTest.java` as templates for DQ tests and continuous checks.

---

## Governance Policies
For each policy, include:
- **Policy Name**
- **Description**
- **Owner**
- **Enforcement Mechanism**
- **References**

---

### Example Format
**Policy: Provider Data Update Policy**
- Description: Providers must update their information within 30 days of any change.
- Owner: Network Management Team
- Enforcement Mechanism:
  - Automated alerts for stale records.
  - Manual audits for compliance.
- References:
  - [SOURCE: NCQA Guidelines]
  - [SOURCE: Client Policy]

---

## Notes
- Include **data stewardship roles** (e.g., Data Owner, Data Steward).
- Define escalation procedures for data quality issues.
- Use placeholders where client-specific details are missing:
  `[SOURCE: Client Policy]`

```
