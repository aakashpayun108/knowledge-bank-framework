```markdown

# FAQ

## Purpose
Frequently Asked Questions about Provider Data Management, covering scope, processes, standards, and common troubleshooting steps.

---

## Example Questions
- What is the scope of Provider Data Management in the Commercial LOB?
- How often should provider credentials be re-validated?
- What are the primary data sources for provider information?
- Who owns data quality monitoring and escalation?
- Why did my provider save fail with `Provider.error.personOrName.required`?
- How do I find the "unknown provider" used by the system?

---

## Answers (Example)
- Scope: Provider onboarding, credentialing, data validation, and directory accuracy for Commercial LOB. (See `README.md` and `processes.md`)
- Credential re-validation: Per NCQA guidance; typically every 36 months unless otherwise required.
- Primary data sources: NPPES, CAQH ProView, and the internal provider DB (`Provider` table mapped by `Provider.hbm.xml`).
- Data quality owner: Data Governance Team; escalation to Compliance Officer for PHI issues.
- Why did my provider save fail with `Provider.error.personOrName.required`?
  - The `Provider` must have either a linked `Person` or a non-blank `name`. This rule is enforced by `ProviderValidator`.
  - Reference: `api/src/main/java/org/openmrs/validator/ProviderValidator.java`
- How do I find the "unknown provider" used by the system?
  - The global property `provider.unknownProviderUuid` (see `OpenmrsConstants.GP_UNKNOWN_PROVIDER_UUID`) references the UUID for the unknown provider.
  - Reference: `api/src/main/java/org/openmrs/util/OpenmrsConstants.java`

---

## Notes
- For examples and expected behavior, consult unit tests under `api/src/test/java/org/openmrs/` (e.g., `ProviderServiceTest`, `ProviderValidatorTest`).
- Use placeholders where client-specific policies are needed: `[SOURCE: Client Policy]`

```
