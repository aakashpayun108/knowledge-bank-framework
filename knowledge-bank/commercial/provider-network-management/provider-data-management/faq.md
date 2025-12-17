# FAQ

Q: Why did my provider save fail with `Provider.error.personOrName.required`?
A: The provider must have either a linked `Person` or a non-blank `name`. See `api/src/main/java/org/openmrs/validator/ProviderValidator.java` for rules.

Q: How do I find the unknown provider used by the system?
A: The global property `provider.unknownProviderUuid` (see `OpenmrsConstants.GP_UNKNOWN_PROVIDER_UUID`) references the unknown provider UUID.

Q: Where are the data model and DB mappings?
A: `api/src/main/java/org/openmrs/Provider.java` and `api/src/main/resources/org/openmrs/api/db/hibernate/Provider.hbm.xml`.

Q: Where are example tests?
A: Check `api/src/test/java/org/openmrs/ProviderServiceTest.java` and `ProviderValidatorTest.java` for expected behaviors and fixtures.