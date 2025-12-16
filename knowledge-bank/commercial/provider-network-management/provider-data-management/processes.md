```markdown

# Core Processes

## Purpose
Document all major workflows and operational processes for Provider Data Management. This section provides clarity on how tasks are executed, dependencies, and compliance checkpoints.

---

## Process Structure
For each process, include:
- **Process Name**
- **Description**
- **Trigger / Input**
- **Steps**
- **Output**
- **Owner**
- **Tools / Systems Used**
- **Compliance Considerations**
- **References**

---

### Example Format
**Process Name: Provider Onboarding**
- Description: Steps to onboard a new provider into the platform using service-layer validation and DAO persistence.
- Trigger / Input: Provider application submission, HL7 message, or external sync.
- Steps:
  1. Intake: Capture application or parse HL7 (HL7 handler `ORUR01Handler`).
  2. Normalize: Map incoming fields to `Provider` fields (person linkage, identifier, role).
  3. Validate: Run `ProviderValidator` (checks `person` or `name`, `retireReason` when retiring, identifier uniqueness via `isProviderIdentifierUnique`).
  4. Persist: Call `ProviderService.saveProvider` which delegates to DAO (`HibernateProviderDAO`).
  5. Post-process: Trigger external directory updates and audit logging (`@Audited`).
  6. Notify: Inform stakeholder teams and schedule credential verification tasks.
- Output: Provider record created/updated with audit trail.
- Owner: Credentialing & Integration Teams
- Tools / Systems Used:
  - Internal ProviderService / DAO (`ProviderService`, `HibernateProviderDAO`)
  - HL7 handlers (`ORUR01Handler`)
  - Liquibase for schema updates and global properties
- Compliance Considerations:
  - Ensure `retireReason` provided when retiring; enforce HIPAA controls.
- References:
  - `api/src/main/java/org/openmrs/validator/ProviderValidator.java`
  - `api/src/main/java/org/openmrs/api/ProviderService.java`
  - `api/src/main/java/org/openmrs/hl7/handler/ORUR01Handler.java`

**Process Name: Provider Retirement / Unretire**
- Description: Controlled deactivation and reactivation of provider records.
- Trigger / Input: Business decision or compliance requirement.
- Steps:
  1. Validate: Ensure `retireReason` is provided.
  2. Update: Call `retireProvider(provider, reason)` or `unretireProvider(provider)`.
  3. Audit: Record changes via audit mechanisms.
  4. Notify downstream systems to reconcile provider usage.
- References:
  - `api/src/main/java/org/openmrs/api/ProviderService.java`

**Process Name: Provider Search & Merge**
- Description: Search providers and handle duplicates.
- Steps:
  1. Search via `getProviders(query, start, length, attributes)`.
  2. If duplicates found, follow merge policy and update identifiers via DAO.
- References:
  - `api/src/main/java/org/openmrs/api/ProviderService.java`

```
