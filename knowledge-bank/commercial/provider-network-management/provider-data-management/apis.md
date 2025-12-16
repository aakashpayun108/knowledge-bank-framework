```markdown

# APIs

## Purpose
Document all APIs relevant to Provider Data Management. This includes internal APIs, external integrations, and standards-based APIs (e.g., HL7/FHIR). These details are critical for interoperability and automation.

---

## API Structure
For each API, include:
- **API Name**
- **Description**
- **Endpoint(s)**
- **Methods** (GET, POST, PUT, DELETE)
- **Request Parameters**
- **Response Format**
- **Authentication** (OAuth2, API Key, etc.)
- **Error Handling**
- **References**

---

### Example Format
**API Name: Provider Service (internal, client-grounded)**
- Description: Internal service methods for provider CRUD and search used throughout the platform. Implementation: `api/src/main/java/org/openmrs/api/ProviderService.java` and `api/src/main/java/org/openmrs/api/impl/ProviderServiceImpl.java`.
- Key Methods (excerpt):
  - `List<Provider> getAllProviders(boolean includeRetired)` — List providers.
  - `Provider getProvider(Integer providerId)` — Get provider by ID.
  - `Provider saveProvider(Provider provider)` — Create/update provider (validation via `ProviderValidator`).
  - `void retireProvider(Provider provider, String reason)` — Soft delete with `retireReason`.
  - `List<Provider> getProviders(String query, Integer start, Integer length, Map<ProviderAttributeType,Object> attributes, boolean includeRetired)` — Search with paging and attribute filters.
  - `boolean isProviderIdentifierUnique(Provider provider)` — Uniqueness check for identifiers.
  - `Provider getProviderByIdentifier(String identifier)` — Lookup by external identifier.
- Authentication/Authorization: Methods annotated with `@Authorized` and privilege constants (e.g., `PrivilegeConstants.GET_PROVIDERS`, `PrivilegeConstants.MANAGE_PROVIDERS`).
- References:
  - `api/src/main/java/org/openmrs/api/ProviderService.java`
  - `api/src/main/java/org/openmrs/api/impl/ProviderServiceImpl.java`
  - `api/src/main/java/org/openmrs/api/db/hibernate/HibernateProviderDAO.java` (DAO implementations)

**API Name: HL7 Integration (provider lookup)**
- Description: The HL7 handler (`ORUR01Handler.java`) resolves provider identifiers from HL7 messages and maps to provider by id/identifier/uuid (`getProvider`, `getProviderByIdentifier`, `getProviderByUuid`). Useful when integrating with legacy systems that push provider info via HL7.
- References:
  - `api/src/main/java/org/openmrs/hl7/handler/ORUR01Handler.java`
  - HL7 constants: `api/src/main/java/org/openmrs/hl7/HL7Constants.java` (e.g., `PROVIDER_ASSIGNING_AUTH_IDENTIFIER`)

**API Name: Global Properties & Config**
- Description: Certain behaviors are controlled with global properties (example: `provider.unknownProviderUuid` in `OpenmrsConstants`). When integrating directories, consider global properties that reference provider UUIDs.
- Reference: `api/src/main/java/org/openmrs/util/OpenmrsConstants.java` (`GP_UNKNOWN_PROVIDER_UUID`)

***

## Notes

* Include both **internal service methods** (as listed above) and **external APIs** (e.g., FHIR Provider resource or platform webservices modules if present).
* Where client-specific REST endpoints are missing, reference service methods and DAO implementations.
* Use placeholders where external vendor docs are needed: `[SOURCE: Client API Documentation]`

```
