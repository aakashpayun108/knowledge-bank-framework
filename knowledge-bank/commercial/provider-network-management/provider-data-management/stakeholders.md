# Stakeholders

## Roles & Responsibilities (client-grounded)

- **Provider Relations Manager**
  - Oversees provider onboarding, contracting, and data accuracy.
  - References: `api/src/main/java/org/openmrs/api/ProviderService.java`

- **Credentialing Specialist**
  - Verifies licenses and credentials; records evidence as `ProviderAttribute`.
  - References: `api/src/main/java/org/openmrs/ProviderAttribute.java`

- **Data Steward (Provider Data Owner)**
  - Defines validation rules, monitors DQ metrics, approves schema changes (`Provider.hbm.xml`).
  - References: `api/src/main/resources/org/openmrs/api/db/hibernate/Provider.hbm.xml`

- **Integration Engineer**
  - Implements HL7 handlers and directory sync logic (`ORUR01Handler`).

- **Compliance Officer**
  - Ensures auditability and HIPAA controls are in place (audit annotation on `Provider`).