# APIs and Integrations

## Overview
Provider Data Management leverages multiple APIs and integration points to support data exchange with external systems, member portals, claims processors, and regulatory directories. This section documents all integration patterns, endpoints, and requirements.

---

## Internal APIs

### Provider Data Management API

**Purpose:** Primary API for provider data CRUD operations and queries  
**Base URL:** `https://api.health-network.com/pdm/v1`  
**Authentication:** OAuth 2.0 (Bearer token)  
**Rate Limit:** 10,000 requests/hour per consumer

#### Endpoints

**GET /providers**
```
Description: Retrieve provider directory (paginated)
Query Parameters:
  - status: Active, Inactive, Suspended (optional)
  - specialty: NUCC code (optional)
  - location: City or ZIP code (optional)
  - page: Page number (default 1)
  - pageSize: Results per page (default 50, max 500)
Response: 200 OK
  {
    "providers": [{
      "providerID": "string",
      "npi": "string",
      "name": "string",
      "specialty": "string",
      "location": "string",
      "status": "Active",
      "dataQualityScore": 95
    }],
    "total": 12500,
    "page": 1
  }
```

**GET /providers/{providerID}**
```
Description: Retrieve detailed provider record
Path Parameters:
  - providerID: Provider internal ID
Response: 200 OK (full provider object)
Error: 404 Not Found
```

**POST /providers**
```
Description: Register new provider (onboarding)
Request Body:
  {
    "firstName": "string",
    "lastName": "string",
    "npi": "string",
    "specialty": "string",
    "licenseNumber": "string",
    "licenseState": "string",
    "primaryAddress": { address object },
    "phoneNumber": "string",
    "email": "string"
  }
Response: 201 Created
  { "providerID": "string" }
Error: 400 Bad Request, 409 Conflict (duplicate NPI)
```

**PUT /providers/{providerID}**
```
Description: Update provider information
Path Parameters:
  - providerID: Provider internal ID
Request Body: Provider object (partial updates allowed)
Response: 200 OK
Error: 404 Not Found, 422 Unprocessable Entity
```

**GET /providers/{providerID}/credentials**
```
Description: Retrieve all credentials for a provider
Response: 200 OK
  {
    "credentials": [{
      "credentialID": "string",
      "type": "License",
      "status": "Active",
      "expiryDate": "2025-12-31",
      "verificationStatus": "Verified"
    }]
  }
```

**GET /providers/{providerID}/credentialing-file**
```
Description: Retrieve current credentialing file status
Response: 200 OK
  {
    "fileID": "string",
    "status": "Approved",
    "approvalDate": "2024-06-15",
    "nextDueDate": "2027-06-15"
  }
```

---

### Data Quality API

**Purpose:** Monitor and report on data quality metrics  
**Base URL:** `https://api.health-network.com/quality/v1`  
**Authentication:** OAuth 2.0  
**Rate Limit:** 1,000 requests/hour

**GET /quality/providers**
```
Description: Get data quality scores for providers
Query Parameters:
  - minScore: Minimum quality score threshold (0-100)
  - status: Active, At-Risk, Non-Compliant
Response: 200 OK
  {
    "providers": [{
      "providerID": "string",
      "dataQualityScore": 85,
      "completeness": 95,
      "accuracy": 80,
      "timeliness": 90,
      "issues": ["Missing secondary address", "Insurance expiring in 30 days"]
    }]
  }
```

**GET /quality/summary**
```
Description: Get aggregate quality metrics
Response: 200 OK
  {
    "averageScore": 89.5,
    "providersAboveThreshold": 11250,
    "providersBelow80": 250,
    "topIssues": ["Credential expiration", "Address mismatch", "Insurance lapse"]
  }
```

---

## External Integrations

### NPPES (National Plan and Provider Enumeration System)

**Purpose:** Verify NPI and retrieve authoritative provider data  
**Endpoint:** `https://npiregistry.cms.hhs.gov/api/`  
**Authentication:** API key (obtain from CMS)  
**Rate Limit:** 100 requests/second (per NPPES SLA)

**Integration Pattern:** Batch weekly sync + real-time on-demand verification

**Request:**
```
GET /api/v2/providers?number=<NPI>&pretty=yes
```

**Response:**
```json
{
  "results": [{
    "number": "1234567890",
    "first_name": "John",
    "last_name": "Smith",
    "sole_proprietor": "No",
    "practices": [{
      "primary_address": true,
      "address_1": "123 Main Street",
      "city": "Boston",
      "state": "MA",
      "postal_code": "02101"
    }],
    "taxonomies": [{
      "code": "207Q00000X",
      "primary": true,
      "desc": "Family Medicine Physician"
    }]
  }]
}
```

**Error Handling:**
- 404: NPI not found → Provider data unverified
- 200 with empty results: NPI exists but data unavailable → Flag for manual review

---

### State Medical Boards

**Purpose:** Primary source verification of provider licenses  
**Endpoints:** Vary by state (database of URLs maintained internally)  
**Authentication:** Manual lookup or API (where available)  
**Frequency:** Quarterly or on-demand

**Integration Pattern:** Mix of web scraping, API where available, manual verification

**States with APIs:**
- California: `https://search.dca.ca.gov/...`
- Texas: `https://www.tdlr.texas.gov/api/...`
- Florida: `https://appsmqa.doh.state.fl.us/...`

**Data Extracted:**
- License number
- Status (Active, Expired, Suspended, Revoked)
- Issue/expiration dates
- Specialties
- Disciplinary actions

---

### DEA (Drug Enforcement Administration)

**Purpose:** Verify DEA registrations for prescribing providers  
**Endpoint:** `https://www.deadiversion.usdoj.gov/` (REST API - subscription)  
**Authentication:** Username/password (proprietary)  
**Rate Limit:** 100 queries/day (subscription-dependent)  
**Frequency:** Real-time for verification; weekly batch for monitoring

**Request:**
```
POST /deaapi/query/dearegistration
{
  "registrationNumber": "BC1234567"
}
```

**Response:**
```json
{
  "status": "Active",
  "registrationExpiration": "2025-12-31",
  "specialties": ["Prescriber", "Practitioner"],
  "address": "123 Medical Plaza, Boston, MA 02101"
}
```

---

### CAQH CORE Registry

**Purpose:** Centralized credentialing data repository and verification source  
**Endpoint:** `https://coredirect.caqh.org/api/`  
**Authentication:** API key + credentials  
**Rate Limit:** 500 requests/minute  
**Frequency:** Real-time lookups; daily sync for roster data

**CORE Direct API Integration:**
```
GET /providers/search
Parameters:
  - firstName: Provider first name
  - lastName: Provider last name
  - npi: NPI
  - dateOfBirth: DOB (MMDDYYYY format)

Response:
  {
    "corerID": "string",
    "name": "string",
    "credentials": [...],
    "lastUpdated": "timestamp",
    "verificationDate": "timestamp"
  }
```

**Use Cases:**
- Lookup prior credentialing history
- Retrieve provider self-attested data
- Verify source documents
- Track re-credentialing readiness

---

### National Directory of Healthcare Providers & Services (NDH)

**Purpose:** Publish provider data to federal directory  
**Endpoint:** `https://ndh.data.cms.gov/api/`  
**Authentication:** SMART on FHIR  
**Frequency:** Daily publication; real-time updates for urgent changes

**FHIR Resources Published:**
- `Practitioner` (provider demographics)
- `PractitionerRole` (specialties, affiliations)
- `Organization` (facility information)
- `Endpoint` (contact and service endpoints)

**Publication Workflow:**
1. Query internal database for publishable providers
2. Convert to FHIR format
3. Submit via FHIR REST API
4. Track publication status
5. Monitor for validation errors
6. Retry failed submissions

---

### Member Portal Integration

**Purpose:** Syndicate provider directory to member-facing applications  
**Integration Type:** Nightly batch file export + real-time API for urgent updates  
**Format:** JSON or CSV export  
**Frequency:** Daily (incremental updates); real-time for urgent changes

**Export Format (JSON):**
```json
{
  "providers": [{
    "providerID": "string",
    "npi": "string",
    "name": "string",
    "specialty": "string",
    "primaryAddress": { address object },
    "phoneNumber": "string",
    "acceptingNewPatients": true,
    "languages": ["English", "Spanish"],
    "rating": 4.5,
    "reviewCount": 150
  }],
  "lastUpdated": "2024-12-18T15:30:00Z",
  "totalRecords": 12500
}
```

**Validation Before Publishing:**
- Data quality score ≥80
- All Tier 1 fields populated
- No compliance flags
- Credentialing status = Approved

---

### EDI/Claims System Integration

**Purpose:** Supply provider data to claims processing systems  
**Formats Supported:**
- X12 270/271 (Eligibility)
- X12 820 (Healthcare Payments)
- Custom EDI formats (legacy systems)

**Integration Pattern:**
- Daily batch file containing updated/new provider records
- Real-time updates for critical changes (terminations, suspensions)
- Provider ID and NPI mapping maintained
- Taxonomy codes normalized to X12 standards

**Data Elements Provided:**
- Provider ID, NPI, Name
- Specialty (NUCC taxonomy)
- Network status
- Address (primary and secondary)
- Phone/email contact

---

### Facility and Hospital System Integrations

**Purpose:** Synchronize provider information with hospital credentialing systems  
**Integration Pattern:** SFTP file transfer or HL7 messages (varies by facility)

**Data Exchanged:**
- **Outbound:** Provider credentials, network status, facility affiliations
- **Inbound:** Hospital privileges, clinical privileges, facility-specific constraints

**Typical Partners:**
- Epic EHR systems
- Cerner EHR systems
- Athena Health
- eClinicalWorks

**Update Frequency:** Daily batch; real-time for urgent changes (new affiliations, terminations)

---

## Integration Requirements and Standards

### Authentication & Security
- All integrations use HTTPS/TLS 1.2+
- OAuth 2.0 for internal APIs
- API keys stored in secure vaults (AWS Secrets Manager)
- IP whitelisting for sensitive integrations
- Audit logging for all API calls

### Data Validation
- Input validation for all API requests
- Output validation before publication to external systems
- Discrepancy detection and alerting
- Data transformation and normalization
- Error handling with detailed logging

### Monitoring & Alerting
- API health checks every 5 minutes
- Integration failure alerts within 15 minutes
- Data freshness monitoring
- SLA tracking per integration
- Incident response procedures

### Disaster Recovery
- Failover integration endpoints
- Data replication and backup
- Manual fallback procedures
- Recovery time objective (RTO): 4 hours
- Recovery point objective (RPO): 1 hour

---

## API Rate Limits and SLAs

| Integration | Rate Limit | Availability SLA | Response Time SLA |
|---|---|---|---|
| NPPES | 100/sec | 99.5% | <2 sec |
| State Medical Boards | Varies | 95% | <5 sec |
| DEA | 100/day | 99% | <3 sec |
| CAQH CORE | 500/min | 99.9% | <1 sec |
| NDH | No limit | 99.9% | <2 sec |
| Member Portal | 10,000/hr | 99.9% | <500 ms |

---

## References

- [SOURCE: FHIR R4] – FHIR API and resource specifications
- [SOURCE: CMS NPPES] – NPPES API documentation
- [SOURCE: HL7 v2] – EDI message standards
- [SOURCE: CAQH CORE] – CORE operating rules and API specs
- [SOURCE: OAuth 2.0] – Authorization framework
