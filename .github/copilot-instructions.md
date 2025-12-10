# Copilot Repository Instructions — Knowledge Bank Generator

## Purpose
- This file defines the rules and structure for generating and maintaining Knowledge Banks for Healthcare business functions.  
- The Knowledge Bank is the **canonical source of truth** that feeds the Knowledge Graph, ensuring all outputs share a **uniform format, section order, naming conventions**, and alignment with the business catalog and templates.

---

## Behavior Rules

- Generate the Knowledge Bank in **Markdown** with the canonical sections listed in this file.  
- Follow the **required section order exactly**.  
- Save outputs using **kebab-case** under the chosen hierarchical path:

```

/knowledge-bank/{lob}/{area}/{function}/

```

- Prefer **client/workspace materials** when available.  
- Otherwise insert **placeholder citations** instead of external text:

```

[SOURCE: HL7/FHIR], [SOURCE: US Core], [SOURCE: NDH],
[SOURCE: CAQH CORE], [SOURCE: HIPAA], [SOURCE: NUCC]

```

- Keep each section concise (generally **300–500 words**) and use **tables** where appropriate (e.g., Entities and Attributes).  
- If files already exist, **append or propose diffs** rather than overwriting silently.

---

## Required Sections  
**(Order Matters — Must Follow Exactly)**

1. Executive Summary  
2. Stakeholders  
3. Processes (intake → normalization → verification → publishing → lifecycle)  
4. Data Sources  
5. Standards and Operating Rules  
6. Entities and Attributes  
7. Relationships  
8. APIs and Integrations  
9. Compliance (Privacy/Security/Regulatory)  
10. Data Quality and Governance  
11. Validation and Conformance  
12. KPIs and Metrics  
13. Prompt Library  
14. Templates and Checklists  
15. Risks and Mitigations  
16. FAQ  

---

## Formatting Rules

- Use **Markdown only**.  
- Headings must use **ATX style**: `#`, `##`, `###`.  
- Use concise paragraphs, bullet lists, and tables.  
- Insert placeholder citations for external standards (do **not** paste copyrighted text).  
- Keep sections within **300–500 words**, unless workspace materials require more.  
- Use **kebab-case** for folders and filenames:

```

provider-data-management

```

---

## File Manifest (per Business Function)

The following files **must** exist for each Knowledge Bank:

- `README.md` — Executive Summary + Table of Contents  
- `stakeholders.md`  
- `processes.md`  
- `data-sources.md`  
- `standards.md`  
- `entities.md`  
- `relationships.md`  
- `apis.md`  
- `compliance.md`  
- `dq-governance.md`  
- `validation.md`  
- `kpis.md`  
- `prompts.md`  
- `templates.md`  
- `risks.md`  
- `faq.md`  

**Location:**
```

/knowledge-bank/{lob}/{area}/{function}/

```

---

## Grounding Instructions

- **Templates:** Follow `/templates/kb-format.md` for section structure and intent.  
- **Output templates:** If present, use `/templates/output-files/*.template.md` as the canonical skeleton for each file.  
- **Business Catalog:**  
  - Validate the hierarchy against `/catalog/business-catalog.yaml`.  
  - Use slugs from `/catalog/slugs.csv` for folder names.  
- **Workspace Context:**  
  Prefer client-specific materials found in:
  - `/docs`  
  - `/standards`  
  - `/apis`  
  - `/compliance`  
  - Attached or referenced files  
- **Samples:**  
  `/samples/...` are **reference only** and must **not** be used as generation inputs.

---

## Quality Checklist

- All **16 files** exist for the Business Function.  
- Sections appear in the **required order** and follow template headings.  
- Folder path matches the catalog hierarchy and uses **kebab-case slugs**.  
- Content is **workspace-grounded**; placeholders used only when client materials are missing.  
- No external copyrighted text is included.  
- `entities.md` contains tables using:

```

Field | Type | Required | Notes

```

---

## Maintainers’ Notes

- **Ownership:** Assign a steward for `copilot-instructions.md` who reviews changes and notifies teams.  
- **Versioning:** Track changes in a changelog; version templates in `/templates/` (e.g., `v1`, `v1.1`).  
- **Evolution:** When standards or business needs change, update:
- `copilot-instructions.md`
- `/templates/kb-format.md`
- `/catalog/business-catalog.yaml`  
together to maintain alignment.  
- **Discoverability:**  
Reference this file in the **playbook** and repository `README.md` so teams know this is the **single source of truth** for Knowledge Bank generation.
