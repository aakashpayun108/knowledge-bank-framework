# KPIs

- **Provider Data Accuracy Rate**
  - Formula: (Records passing validation ÷ Total records) × 100
  - Target: ≥ 98%
  - Measurement: Service/DAO queries + validation test suites

- **Duplicate Identifier Rate**
  - Target: ≤ 0.1%
  - Measurement: Nightly DQ dedupe jobs using DAO queries

- **Credentialing Turnaround Time**
  - Target: ≤ 30 days
  - Measurement: timestamps during onboarding workflow and audit logs

References: `ProviderService` and test fixtures in `api/src/test/java/org/openmrs`