# AI Prompts for Provider Data Management (client-grounded)

- **Prompt: Generate Provider Onboarding Workflow**
  - Example: "Generate a step-by-step provider onboarding workflow for Commercial LOB referencing `ProviderValidator` rules (person/name required), `ProviderService.saveProvider`, and HL7 ingestion via `ORUR01Handler`."

- **Prompt: Create API Integration Spec**
  - Example: "Produce an API spec for synchronizing an external provider directory into the platform, including identifier conflict resolution (use `isProviderIdentifierUnique` behavior), mappings to `Person` or `identifier`, and sample HL7 fallback flows." 

- **Prompt: Generate Test Cases from Validator**
  - Example: "Create JUnit test cases that assert behavior described in `ProviderValidator` (person/name required, retireReason required, identifier uniqueness). Include sample fixtures referencing `ProviderServiceTest`"