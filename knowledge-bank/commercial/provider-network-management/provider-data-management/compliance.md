# Compliance

- **HIPAA**: Ensure PHI protection in all provider interactions and auditability.
  - Platform usage: `@Audited` on `Provider` model for traceability.
- **NCQA**: Credentialing and revalidation standards (e.g., re-credentialing intervals).
- **Platform Controls**:
  - Authorization annotations (`@Authorized`) on `ProviderService` methods.
  - Global properties (e.g., `provider.unknownProviderUuid`) for critical behaviors.

References: `Provider.java`, `ProviderService.java`, `OpenmrsConstants.java`