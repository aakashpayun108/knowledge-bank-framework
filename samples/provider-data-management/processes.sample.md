
# Core Processes

**Provider Onboarding**
- Trigger: Provider application submission.
- Steps:
  1. Receive application.
  2. Validate credentials via CAQH.
  3. Update provider database.
  4. Notify provider of approval.
- Output: Provider added to network directory.

**Provider Data Validation**
- Trigger: Scheduled data quality check.
- Steps:
  1. Extract provider records.
  2. Validate NPI against NPPES.
  3. Check credential expiration dates.
  4. Update discrepancies.
- Output: Updated and accurate provider records.
