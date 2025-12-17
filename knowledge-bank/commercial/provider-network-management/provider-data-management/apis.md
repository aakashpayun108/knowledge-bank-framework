# APIs

## Internal service methods (client-grounded)
- `List<Provider> getAllProviders(boolean includeRetired)` — list providers. Source: `ProviderService.java`
- `Provider getProvider(Integer providerId)` — retrieve provider by ID
- `Provider saveProvider(Provider provider)` — create/update provider (validator enforced)
- `void retireProvider(Provider provider, String reason)` — retire provider
- `List<Provider> getProviders(String query, Integer start, Integer length, Map<ProviderAttributeType, Object> attributes, boolean includeRetired)` — search providers
- `boolean isProviderIdentifierUnique(Provider provider)` — uniqueness check

## Integration
- HL7 ingestion: `ORUR01Handler` maps incoming provider identifiers to internal records.
- Global properties affecting behavior: `OpenmrsConstants.GP_UNKNOWN_PROVIDER_UUID`