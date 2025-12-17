# Templates

- **Provider Onboarding Form (JSON template)**
  - Fields: person, identifier, role, speciality, providerRole, attributes, credentials
  - Reference: `api/src/main/java/org/openmrs/Provider.java`

- **Credentialing Checklist (Markdown/CSV)**
  - Steps for verification and evidence, link to audit trails (`@Audited`)

- **API Documentation Template**
  - Sections: Method signature, parameters, validation rules, examples, error codes
  - Example: Document `ProviderService.saveProvider` and `ORUR01Handler` mapping rules