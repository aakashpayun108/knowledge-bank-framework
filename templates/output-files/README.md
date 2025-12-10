
# README for /templates/output-files/

## Purpose
This folder contains **16 canonical templates** that define the structure and content guidelines for each section of a Healthcare Knowledge Bank. These templates ensure consistency, completeness, and compliance across all generated Knowledge Banks.

---

## Why Templates Are Important
- Provide a **standardized format** for all Knowledge Bank sections.
- Enable **AI-driven automation** by serving as grounding references.
- Ensure **regulatory compliance** and alignment with industry standards (HL7, HIPAA, NCQA).
- Reduce manual effort and accelerate SDLC automation.

---

## How to Use These Templates
1. Each template corresponds to one of the 16 Knowledge Bank files:
   - README.template.md
   - stakeholders.template.md
   - processes.template.md
   - data-sources.template.md
   - standards.template.md
   - entities.template.md
   - relationships.template.md
   - apis.template.md
   - compliance.template.md
   - dq-governance.template.md
   - validation.template.md
   - kpis.template.md
   - prompts.template.md
   - templates.template.md
   - risks.template.md
   - faq.template.md

2. When generating a Knowledge Bank:
   - Replace placeholders like `[Business Function]`, `[Business Area]`, `[LOB]` with actual values.
   - Use provided **example formats** as guidance for structuring content.
   - Include references such as `[SOURCE: HL7/FHIR]`, `[SOURCE: HIPAA]`, `[SOURCE: Client Policy]`.

3. Maintain **consistency** across all sections:
   - Headings and subheadings should follow the template.
   - Include **Purpose**, **Structure**, and **Examples** in each file.

---

## Guidelines for Customization
- Add client-specific details where placeholders exist.
- Expand examples with real-world data and workflows.
- Ensure compliance references are accurate and up-to-date.

---

## Next Steps
- Use these templates with the `/generate-knowledge-bank` prompt to automate Knowledge Bank creation.
- Validate generated files against these templates for completeness and accuracy.
