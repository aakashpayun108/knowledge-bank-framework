# APIs

## Purpose
Document APIs used for data exchange, measure retrieval, submission, and integrations with vendors and CMS.

---

### Example APIs
**Measure Data API**
- Description: Retrieve measure definitions and metadata.
- Endpoint: `/api/measures`
- Methods: GET
- Auth: OAuth2
- References: [SOURCE: HEDIS]

**Data Extraction API**
- Description: Pull member-level data for measure calculation.
- Endpoint: `/api/extracts/members`
- Methods: POST
- Auth: API Key/OAuth2
- References: [SOURCE: Client Policy]

**Submission API / Vendor Interface**
- Description: Submit packaged results to CMS via vendor interface.
- Endpoint: Vendor-specific
- Methods: POST
- Auth: Vendor credentials
- References: [SOURCE: CMS Star Ratings]

**CAHPS Vendor API**
- Description: Retrieve survey results and metadata.
- Endpoint: Vendor-specific
- Methods: GET
- Auth: API Key
- References: [SOURCE: CAHPS]

---

## Notes
- Document endpoints, parameters, response formats, authentication, and error handling for each API.
