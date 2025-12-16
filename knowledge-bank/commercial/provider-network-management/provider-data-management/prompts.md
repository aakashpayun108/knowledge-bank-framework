```markdown

# AI Prompts for Provider Data Management

## Purpose
Provide reusable AI prompts that can generate SDLC artifacts, process documentation, and compliance outputs based on the Knowledge Bank. These prompts will help automate requirements, workflows, wireframes, and prototypes.

---

## Prompt Structure
For each prompt, include:
- **Prompt Title**
- **Description**
- **Use Case**
- **Example Prompt**
- **Expected Output**
- **References**

---

### Example Format
**Prompt Title: Generate Provider Onboarding Workflow**
- Description: Creates a detailed workflow for onboarding a new provider.
- Use Case: Automating process documentation for Provider Network Management.
- Example Prompt:

Generate a step-by-step provider onboarding workflow for Commercial LOB under Provider Network Management. Include credentialing, data validation, and compliance checkpoints. Use `openmrs-core` references where appropriate: validation rule `Provider.error.personOrName.required` (from `ProviderValidator.java`), unique identifier constraint (`isProviderIdentifierUnique` in `ProviderService`), and required retire reason rule.
- Expected Output:
  - A structured workflow with steps, owners, and compliance references (calls out specific validation and sources).
- References:
  - [SOURCE: NCQA Guidelines]
  - `api/src/main/java/org/openmrs/validator/ProviderValidator.java`
  - `api/src/main/java/org/openmrs/api/ProviderService.java`

---

**Prompt Title: Create Provider API Integration Spec (client-grounded)**
- Description: Produce an API integration spec for synchronizing provider records between an external directory and the platform.
- Use Case: Implementation teams integrating NPI/third-party directories with the internal provider store.
- Example Prompt:

Create an API integration spec to synchronize external provider data into the platform's Provider entity. Include conflict handling for `identifier` (use `isProviderIdentifierUnique` behavior), mapping rules to `person` vs `identifier`, and HL7 fallback (parse provider using `ORUR01Handler`). Provide request/response examples, error codes, and a test plan referencing `ProviderService` and `ORUR01Handler`.
- Expected Output:
  - API spec with endpoints, payload examples, error handling, and test cases mapping to `OpenMRS` services.
- References:
  - `api/src/main/java/org/openmrs/api/ProviderService.java`
  - `api/src/main/java/org/openmrs/hl7/handler/ORUR01Handler.java`

---

**Prompt Title: Generate Test Cases for Provider Validator**
- Description: Create unit and integration tests to validate provider create/update rules.
- Example Prompt:

Generate unit test cases that assert `ProviderValidator` rules: when `person` is null and `name` is blank, it should raise `Provider.error.personOrName.required`; when `retired` is true and `retireReason` is blank, it should raise `Provider.error.retireReason.required`. Include input payloads and expected assertions referencing `api/src/test/java/org/openmrs/validator/ProviderValidatorTest.java`.
- Expected Output:
  - A set of JUnit-style test cases, local data fixtures, and assertions matching existing tests.
- References:
  - `api/src/test/java/org/openmrs/validator/ProviderValidatorTest.java`

**Prompt Title: Create Credentialing Checklist**
- Description: Generates a checklist for provider credentialing.
- Use Case: Ensures compliance with NCQA and client-specific standards.
- Example Prompt:
Create a credentialing checklist for providers in Commercial LOB. Include license verification, certification checks, and audit requirements.
- Expected Output:
  - A checklist with items, responsible roles, and timelines.
- References:
  - [SOURCE: NCQA Standards]

**Prompt Title: Generate API Documentation**
- Description: Produces API documentation for provider directory integration.
- Use Case: Supports technical teams in implementing APIs.
- Example Prompt:

Generate API documentation for Provider Directory API including endpoints, request parameters, response format, and authentication details.
- Expected Output:
  - Markdown-formatted API documentation.
- References:
  - [SOURCE: HL7/FHIR Provider Resource]

---

## Notes
- Include prompts for **requirements generation**, **wireframes**, **test cases**, and **risk analysis**.
- Use placeholders where client-specific details are missing: `[SOURCE: Client Policy]`

```
