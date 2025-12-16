```markdown

# Key Performance Indicators (KPIs)

## Purpose
Define measurable indicators that track the performance and effectiveness of Provider Data Management. KPIs help monitor operational efficiency, compliance, and quality outcomes.

---

## KPI Structure
For each KPI, include:
- **KPI Name**
- **Description**
- **Formula / Calculation**
- **Target / Threshold**
- **Frequency of Measurement**
- **Owner**
- **References**

---

### Example Format
**KPI: Provider Data Accuracy Rate**
- Description: Percentage of provider records that meet accuracy rules (identifier uniqueness, required fields populated).
- Formula: (Number of provider records passing validation ÷ Total provider records) × 100
- Target: ≥ 98%
- Frequency: Monthly
- Measurement: Use service/DAO queries (e.g., `getCountOfProviders(query)` and validation test suites) and DQ pipelines.
- References:
  - `api/src/main/java/org/openmrs/api/ProviderService.java`

**KPI: Duplicate Identifier Rate**
- Description: Percentage of providers with duplicate or conflicting `identifier` values.
- Formula: (Number of duplicate identifiers ÷ Total records) × 100
- Target: ≤ 0.1%
- Frequency: Monthly
- Measurement: DAO queries and nightly DQ job that uses `HibernateProviderDAO` behavior.

**KPI: Credentialing Turnaround Time**
- Description: Average time to complete credential verification and onboarding.
- Target: ≤ 30 days
- Frequency: Weekly
- Measurement: Timestamped events during onboarding workflow and audit logs (`@Audited` entries).
- References:
  - `api/src/main/java/org/openmrs/Provider.java`
  - `api/src/test/java/org/openmrs/api/ProviderServiceTest.java`

**KPI: Directory Update SLA Compliance**
- Description: Percentage of directory updates completed within SLA.
- Formula: (Updates within SLA ÷ Total updates) × 100
- Target: ≥ 95%
- Frequency of Measurement: Monthly
- Owner: Network Management Team
- References:
  - [SOURCE: CMS Guidelines]

---

## Notes
- Include KPIs for **data quality**, **process efficiency**, and **regulatory compliance**.
- Use placeholders where client-specific details are missing:
  `[SOURCE: Client Policy]`

```
