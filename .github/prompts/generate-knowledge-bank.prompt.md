# generate-knowledge-bank

## 📌 Overview
The `generate-knowledge-bank` command produces a complete **Healthcare Knowledge Bank** for a specified Line of Business (LOB), Business Area, and Business Function.  
It uses hierarchical paths, business catalog metadata, and predefined templates to generate a standardized set of **16 Markdown files**.

---

## 🚀 Command Usage

```bash
/generate-knowledge-bank
  domain=Healthcare
  lob=
  area=
  function=
  outdir=/knowledge-bank////
````

---

## 🧩 Parameters

| Parameter    | Description                     | Default      | Example                            |
| ------------ | ------------------------------- | ------------ | ---------------------------------- |
| **domain**   | Target domain for generation    | `Healthcare` | Healthcare                         |
| **lob**      | Line of Business                | —            | Commercial                         |
| **area**     | Business Area                   | —            | Provider Network Management        |
| **function** | Business Function               | —            | Provider Data Management           |
| **outdir**   | Full hierarchical output folder | —            | /knowledge-bank/commercial/pnm/pdm |

---

## ⚙️ Behavior

### 🔍 Reads From

* `.github/copilot-instructions.md`
* `/templates/kb-format.md`
* `/templates/output-files/*.template.md`
* `/catalog/business-catalog.yaml`
* `/catalog/slugs.csv`

---

### 📁 Creates

#### 📂 Folder Structure

Automatically creates nested folders under `/knowledge-bank/` if missing.

#### 📝 Generated Output Files (16 Markdown Files)

| File               | Description                             |
| ------------------ | --------------------------------------- |
| `README.md`        | Overview of the Knowledge Bank          |
| `stakeholders.md`  | Stakeholder groups and roles            |
| `processes.md`     | End-to-end business processes           |
| `data-sources.md`  | Internal & external system sources      |
| `standards.md`     | Industry & organizational standards     |
| `entities.md`      | Key data entities                       |
| `relationships.md` | Entity-level relationships              |
| `apis.md`          | Relevant APIs & services                |
| `compliance.md`    | Regulatory compliance mapping           |
| `dq-governance.md` | Data quality & governance rules         |
| `validation.md`    | Validation rules & criteria             |
| `kpis.md`          | KPIs and metrics                        |
| `prompts.md`       | Foundational prompts for downstream use |
| `templates.md`     | Reusable templates                      |
| `risks.md`         | Operational and data risks              |
| `faq.md`           | Frequently Asked Questions              |

#### 🧩 Placeholder Insertions

If client-specific sources are unavailable, the generator inserts:

```
[SOURCE: HL7/FHIR]
[SOURCE: HIPAA]
[SOURCE: Client Policy]
```

---

## ✅ Quality Checklist

* [ ] All **16 files** exist in the output folder
* [ ] Section order follows canonical templates
* [ ] Naming and folder paths follow hierarchical policy + slugs
* [ ] Grounding uses workspace materials where available
* [ ] Placeholders appear **only** when actual sources are unavailable
* [ ] No external copyrighted text included

---
