
# README for business-catalog.yaml

## What is business-catalog.yaml?
This file defines the **hierarchical taxonomy** for the Healthcare domain. It acts as the **source of truth** for:
- Lines of Business (LOBs)
- Business Areas under each LOB
- Business Functions under each Business Area

This taxonomy ensures that every generated Knowledge Bank follows a consistent structure and naming convention.

---

## Sections Explained
- **domain**: The industry context (Healthcare).
- **lob**: A list of Lines of Business such as Commercial, Medicare, Medicaid, ACA.
- **areas**: Operational areas under each LOB (e.g., Provider Network Management, Claims Administration).
- **functions**: Detailed business functions under each area (e.g., Credentialing, Claims Adjudication).

---

## Why is this important?
- Provides a **single source of truth** for folder hierarchy and Knowledge Bank generation.
- Ensures consistency across all LOBs and functions.
- Enables automation by validating user inputs against this catalog.
- Supports scalability for adding new LOBs or areas without breaking the structure.

---

## How it is used
- The `/generate-knowledge-bank` prompt reads this file to:
  - Validate LOB, Business Area, and Business Function inputs.
  - Create hierarchical folders under `/knowledge-bank/{lob}/{area}/{function}/`.
  - Generate 16 Markdown files for each function using templates.

---

## Next Steps
- Expand the catalog as new LOBs or functions are identified.
- Maintain alignment with regulatory and industry standards.
- Use this file along with `slugs.csv` for consistent naming conventions.

---

## Example LOBs Included
- **Commercial**: Product & Plan Management, Sales & Enrollment, Billing, Provider Network Management, Claims Administration, Utilization Management, Customer Service, Quality & Performance.
- **Medicare**: Enrollment & Eligibility, Care Management, Compliance & Reporting, Claims & Payment.
- **Medicaid**: Enrollment & Eligibility, Care Management, Compliance & Reporting, Claims & Payment.
- **ACA**: Product & Plan Management, Sales & Enrollment, Billing, Provider Network Management, Claims Administration, Customer Service, Compliance & Reporting.
