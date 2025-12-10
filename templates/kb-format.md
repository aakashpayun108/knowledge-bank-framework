
# Knowledge Bank Format

##  Purpose
This file defines the **canonical structure for a Healthcare Knowledge Bank**.  
All generated Knowledge Banks must follow this format to ensure **consistency**, **interoperability**, and **alignment** with Knowledge Graph requirements.

---

##  Structure Overview
Each Knowledge Bank consists of **16 Markdown files** in the following required order:

### 1. `README.md`
**Overview** of the LOB, Business Area, and Business Function.

### 2. `stakeholders.md`
Key roles, responsibilities, and organizational hierarchy.

### 3. `processes.md`
Core business processes and workflows.

### 4. `data-sources.md`
Internal and external data sources (e.g., EHR, claims).

### 5. `standards.md`
Industry standards (e.g., HL7, FHIR, HIPAA) and client-specific policies.

### 6. `entities.md`
Business entities and their attributes.

### 7. `relationships.md`
Entity relationships and cardinality.

### 8. `apis.md`
APIs and integration points.

### 9. `compliance.md`
Regulatory and compliance requirements.

### 10. `dq-governance.md`
Data quality and governance rules.

### 11. `validation.md`
Validation rules for data and processes.

### 12. `kpis.md`
Key performance indicators and metrics.

### 13. `prompts.md`
AI prompts for generating SDLC artifacts.

### 14. `templates.md`
Templates for requirements, wireframes, and prototypes.

### 15. `risks.md`
Risks and mitigation strategies.

### 16. `faq.md`
Frequently asked questions.

---

##  Guidelines

### Placeholder Usage
Use placeholders when client-specific details are missing:

```

[SOURCE: HL7/FHIR]
[SOURCE: HIPAA]
[SOURCE: Client Policy]

```

### Naming Rules
- Use **slug-based naming** (kebab-case) for folders and files.  
  Example:
```

provider-data-management

```

### Grounding Rules
- All sections **must be grounded in workspace materials**, not external copyrighted text.
- Prefer information from:
- `/docs/`
- `/standards/`
- `/apis/`
- `/compliance/`
- Client-provided materials

---

