# Processes

## Provider Onboarding
- Trigger: Provider application or external sync (HL7/other).
- Steps:
  1. Intake (form or HL7 parsing by `ORUR01Handler`).
  2. Normalize and map to `Provider` fields.
  3. Validate via `ProviderValidator` (person or name required; retireReason when retiring).
  4. Persist via `ProviderService.saveProvider`.
  5. Post-process (credential verification, notifications).
- References: `api/src/main/java/org/openmrs/validator/ProviderValidator.java`, `api/src/main/java/org/openmrs/api/ProviderService.java`.

## Provider Search & Merge
- Use `getProviders(query, start, length, attributes)` to search; follow merge policies for duplicates.
- References: `api/src/main/java/org/openmrs/api/ProviderService.java`.

## Retirement & Lifecycle
- Retire/unretire via `retireProvider(provider, reason)` and `unretireProvider(provider)`; ensure `retireReason` validation.
- References: `api/src/main/java/org/openmrs/api/ProviderService.java`.