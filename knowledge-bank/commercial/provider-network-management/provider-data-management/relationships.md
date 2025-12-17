# Relationships

- Provider → Person : Many-to-One (provider links to a Person record for demographic info). Source: `Provider.java`
- Provider → ProviderAttribute : One-to-Many (custom attributes). Source: `Provider.hbm.xml` and `ProviderAttribute.java`
- Provider ↔ Encounter : Many-to-Many (via `EncounterProvider`). Source: `EncounterProvider.java`
- Provider → ProviderRole : Many-to-One (domain role). Source: `ProviderRole.java`