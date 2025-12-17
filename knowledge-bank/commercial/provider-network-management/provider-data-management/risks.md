# Risks

- **Missing Person or Name**
  - Impact: High — leads to display and matching issues. Enforced by `ProviderValidator`.

- **Duplicate Identifiers**
  - Impact: High — causes operational conflicts and duplicate records. Mitigation: DAO uniqueness checks and dedupe workflows.

- **HL7 Mapping Failures**
  - Impact: Medium — ingestion errors can produce orphan or duplicate records. Mitigation: robust parsing and test coverage for `ORUR01Handler`.

- **Incomplete Audit Trails**
  - Impact: High — affects compliance investigations. Mitigation: ensure `@Audited` and retention policies are configured.