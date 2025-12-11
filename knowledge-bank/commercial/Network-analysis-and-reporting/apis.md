# APIs

## Purpose
Document APIs for data ingestion, geospatial services, and report distribution used by network analytics.

---

### Example APIs
**Provider Directory API**
- Description: Retrieve provider and location details.
- Endpoint: `/api/providers`
- Methods: GET
- Auth: OAuth2

**Geospatial Routing API**
- Description: Calculate drive-times and routing for network adequacy.
- Endpoint: `/api/gis/drive-time`
- Methods: POST
- Auth: API Key

**Report Distribution API**
- Description: Deliver reports to downstream systems and distribution lists.
- Endpoint: `/api/reports/publish`
- Methods: POST
- Auth: Service account credentials

**Data Extraction API**
- Description: Trigger data extracts for analytics pipelines.
- Endpoint: `/api/extracts/trigger`
- Methods: POST
- Auth: API Key / OAuth2

---

## Notes
- Document request/response schema, auth, rate limits, and error handling.
- Use placeholders: `[SOURCE: Client API Documentation]`