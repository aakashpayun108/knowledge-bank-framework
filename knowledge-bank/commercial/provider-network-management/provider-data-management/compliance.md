```markdown

# Compliance

## Purpose
Document all regulatory, legal, and contractual compliance requirements for Provider Data Management. This ensures adherence to industry standards and client-specific mandates.

---

## Compliance Structure
For each compliance requirement, include:
- **Regulation/Standard Name**
- **Description**
- **Applicable Scope** (LOB, Business Area, Function)
- **Key Requirements**
- **Audit Frequency**
- **References**

---

### Example Format
**Regulation: HIPAA Privacy Rule & Auditability Requirements**
- Description: Protects PHI and requires auditable trails. The platform uses `@Audited` in the `Provider` model to help meet auditability requirements.
- Applicable Scope: All provider data handling that touches PHI or sensitive identifiers.
- Key Requirements:
  - Maintain audit logs for create/update/retire operations (`@Audited` on `Provider`).
  - Enforce access controls (authZ via `@Authorized` on service methods).
- Audit Frequency: As defined by client policy; monitor audit trails and retention.
- References:
  - `api/src/main/java/org/openmrs/Provider.java`
  - `api/src/main/java/org/openmrs/api/ProviderService.java`

**Regulation: NCQA Credentialing Standards**
- Description: Standards for provider credentialing and re-credentialing.
- Applicable Scope: Provider onboarding and credential verification.
- Key Requirements:
  - Keep credential evidence and perform periodic re-credentialing.
- References:
  - [SOURCE: NCQA Guidelines]

**Platform Controls**
- Use `ProviderValidator` to enforce business rules (e.g., `Provider.error.personOrName.required`, `Provider.error.retireReason.required`).
- Use global properties for behavior (e.g., `provider.unknownProviderUuid` in `OpenmrsConstants`).
- References:
  - `api/src/main/java/org/openmrs/validator/ProviderValidator.java`
  - `api/src/main/java/org/openmrs/util/OpenmrsConstants.java`

---

## Notes
- Include both **industry-wide standards** (HIPAA, HL7/FHIR, NCQA) and **client-specific policies**.
- Use placeholders where client-specific details are missing:
  `[SOURCE: Client Policy]`

```
