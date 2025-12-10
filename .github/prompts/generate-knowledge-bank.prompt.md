generate-knowledge-bank

Description
	
	Generates a complete Healthcare Knowledge Bank for the specified Line of Business (LOB), Business Area, and Business Function using hierarchical paths and templates. The output includes 16 Markdown files grounded in the current VS Code workspace context.

	/generate-knowledge-bank 
	domain=Healthcare 
	lob= 
	area= 
	function= 
	outdir=/knowledge-bank////
	
Parameters
	domain: Default = Healthcare
	lob: Line of Business (e.g., Commercial)
	area: Business Area (e.g., Provider Network Management)
	function: Business Function (e.g., Provider Data Management)
	outdir: Full hierarchical path for output files
	
Behavior
	- Reads
		- `.github/copilot-instructions.md`
		- `/templates/kb-format.md`
		- `/templates/output-files/*.template.md`
		- `/catalog/business-catalog.yaml`
		- `/catalog/slugs.csv`
	- Creates:
		- Nested folders under `/knowledge-bank/` if missing
		- 16 Markdown files in the target folder:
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
		- Inserts placeholders where client-specific sources are unavailable:
		  `[SOURCE: HL7/FHIR], [SOURCE: HIPAA], [SOURCE: Client Policy]`
		  
Quality Checklist
	- All 16 files exist in the target folder
	- Section order matches canonical templates
	- Path and naming follow hierarchical policy and slugsGrounding uses workspace materials; placeholders only when needed
	- No external copyrighted text