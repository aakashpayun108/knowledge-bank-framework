```markdown

# Data Sources

## Purpose
Identify all internal and external data sources relevant to Provider Data Management. This ensures proper data integration, validation, and governance for accurate operations and analytics.

---

## Data Source Structure
For each data source, include:
- **Source Name**
- **Type** (Internal, External, Third-Party)
- **Description**
- **Data Elements Provided**
- **Frequency of Updates**
- **Integration Method** (API, Batch, Manual)
- **Compliance Considerations**
- **References**

---

### Example Format
**Source Name: NPPES (National Plan & Provider Enumeration System)**
- Type: External
- Description: Provides provider identifiers and basic demographic information.
- Data Elements Provided:
  - NPI
  - Provider Name
  - Specialty
  - Address
- Frequency of Updates: Weekly
- Integration Method: API
- Compliance Considerations:
  - Ensure HIPAA compliance for PHI
- References:
  - [SOURCE: CMS NPPES Documentation]

**Source Name: CAQH ProView**
- Type: External
- Description: Credentialing data for providers.
- Data Elements Provided:
  - License details
  - Certification status
  - Credential expiration dates
- Frequency of Updates: Monthly
- Integration Method: Secure API
- Compliance Considerations:
  - NCQA credentialing standards
- References:
  - [SOURCE: CAQH Guidelines]

**Source Name: Internal Provider Database**
- Type: Internal
- Description: Stores provider records for claims and directory accuracy.
- Data Elements Provided:
  - ProviderID
  - Contract details
  - Credential status
- Frequency of Updates: Real-time
- Integration Method: Direct DB connection
- Compliance Considerations:
  - HIPAA Privacy Rule
- References:
  - [SOURCE: Client Policy]

---

## Client-grounded data sources (from `openmrs-core`)
- **Relational DB (Provider table)**
  - Type: Internal
  - Description: Primary persistence for provider metadata and attributes. Mapping and schema are defined in `api/src/main/resources/org/openmrs/api/db/hibernate/Provider.hbm.xml` and Liquibase changelogs.
  - Data Elements: `provider_id`, `person_id`, `identifier`, `role_id`, `speciality_id`, `provider_role_id`, `uuid`, `retired`, `retire_reason`.
  - Integration: Accessed via `ProviderDAO` / `HibernateProviderDAO` and `ProviderService`.
  - References:
    - `api/src/main/resources/org/openmrs/api/db/hibernate/Provider.hbm.xml`
    - `api/src/main/java/org/openmrs/api/db/hibernate/HibernateProviderDAO.java`
    - `api/src/main/java/org/openmrs/api/db/ProviderDAO.java`

- **Service Layer (ProviderService)**
  - Type: Internal API
  - Description: Methods to query, create, update, retire, and search providers. Use service APIs for integration where direct DB access is not recommended.
  - References:
    - `api/src/main/java/org/openmrs/api/ProviderService.java`
    - `api/src/main/java/org/openmrs/api/impl/ProviderServiceImpl.java`

- **HL7 messages (incoming integrations)**
  - Type: External integration
  - Description: HL7 handlers parse provider identifiers and map to provider records during message handling. Example: `ORUR01Handler` resolves providers by id/identifier/uuid.
  - References:
    - `api/src/main/java/org/openmrs/hl7/handler/ORUR01Handler.java`
    - `api/src/main/java/org/openmrs/hl7/HL7Constants.java`

- **Global properties / configuration**
  - Description: Important global properties such as `provider.unknownProviderUuid` are stored via Liquibase or global property mechanisms and used across the platform.
  - References:
    - `api/src/main/java/org/openmrs/util/OpenmrsConstants.java`
    - Liquibase snapshots: `api/src/main/resources/org/openmrs/liquibase/snapshots/core-data/liquibase-core-data-2.8.x.xml`

- **Tests & Fixtures**
  - Description: Unit and integration tests provide examples of expected provider payloads and behaviors (useful for QA/test case generation).
  - References:
    - `api/src/test/java/org/openmrs/api/ProviderServiceTest.java`
    - `api/src/test/java/org/openmrs/validator/ProviderValidatorTest.java`

```
