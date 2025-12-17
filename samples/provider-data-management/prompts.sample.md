
# Sample Prompt for Generating Knowledge Bank

## Purpose
This file provides an example of how to use the `/generate-knowledge-bank` command to create a complete Knowledge Bank for a specific Line of Business (LOB), Business Area, and Business Function.

---

## Sample Command
```

/generate-knowledge-bank   
domain=Healthcare   
lob=Commercial   
area=Provider Network Management   
function=Provider Data Management   
outdir=/knowledge-bank/commercial/provider-network-management/provider-data-management/

```

---

## Explanation of Parameters
- **domain**: The industry context. Default = Healthcare.
- **lob**: Line of Business (e.g., Commercial, Medicare, Medicaid, ACA).
- **area**: Business Area under the LOB (e.g., Provider Network Management).
- **function**: Specific Business Function (e.g., Provider Data Management).
- **outdir**: Hierarchical folder path where the generated files will be stored.

---

## Expected Output
The command will:
- Create nested folders under `/knowledge-bank/{lob}/{area}/{function}/`.
- Generate **16 Markdown files** in the target folder:
  - README.md
  - stakeholders.md
  - processes.md
  - data-sources.md
  - standards.md
  - entities.md
  - relationships.md
  - apis.md
  - compliance.md
  - dq-governance.md
  - validation.md
  - kpis.md
  - prompts.md
  - templates.md
  - risks.md
  - faq.md

---

## References
- Templates: `/templates/output-files/*.template.md`
- Format: `/templates/kb-format.md`
- Catalog: `/catalog/business-catalog.yaml`
- Slugs: `/catalog/slugs.csv`

---

## Notes
- Replace placeholders with actual values for LOB, Business Area, and Business Function.
- Ensure compliance references are included in generated files:
  `[SOURCE: HL7/FHIR]`, `[SOURCE: HIPAA]`, `[SOURCE: Client Policy]`.
```

