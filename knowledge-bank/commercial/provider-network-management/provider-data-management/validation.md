# Validation Rules

- **Person or Name Required**
  - If `person` is null and `name` is blank => error `Provider.error.personOrName.required` (from `ProviderValidator`).
- **Retire Reason Required**
  - If `retired == true` and `retireReason` blank => `Provider.error.retireReason.required`.
- **Identifier Uniqueness**
  - `isProviderIdentifierUnique(provider)` must return true to save.

References: `api/src/main/java/org/openmrs/validator/ProviderValidator.java`, `api/src/main/java/org/openmrs/api/db/hibernate/HibernateProviderDAO.java`