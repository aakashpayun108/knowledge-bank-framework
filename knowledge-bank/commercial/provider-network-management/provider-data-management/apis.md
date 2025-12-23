# APIs and Integrations

## Overview
This section documents all APIs, integrations, and external system connections supporting Provider Data Management, including endpoints, authentication, data formats, and requirements.

---

## Internal APIs

### Provider Data API
**Purpose:** Primary API for provider data access and management  
**Base URL:** `https://api.network.internal/v1/providers`  
**Authentication:** OAuth 2.0 with role-based scopes

**Endpoints:**

| Method | Endpoint | Purpose | Authentication |
|--------|----------|---------|-----------------|
| GET | `/providers` | List all active providers | read:providers |
| GET | `/providers/{provider_id}` | Retrieve specific provider | read:providers |
| POST | `/providers` | Create new provider | write:providers |
| PUT | `/providers/{provider_id}` | Update provider record | write:providers |
| DELETE | `/providers/{provider_id}` | Inactivate provider (soft delete) | admin:providers |
| GET | `/providers/{provider_id}/locations` | Get provider locations | read:providers |
| POST | `/providers/{provider_id}/locations` | Add provider location | write:providers |
| GET | `/providers/{provider_id}/credentialing` | Get credentialing history | read:credentialing |
| POST | `/providers/{provider_id}/verify` | Initiate PSV verification | write:credentialing |

**Request/Response Format:** JSON (application/json)

**Example Request:**
```json
{
  "legal_name": "John Smith",
  "npi": "1234567890",
  "license_number": "MD-123456",
  "license_state": "CA",
  "primary_specialty_code": "207Q00000X",
  "credentials": "MD",
  "network_status": "Active"
}
```

**Response Format:**
```json
{
  "provider_id": 12345,
  "npi": "1234567890",
  "legal_name": "John Smith",
  "network_status": "Active",
  "created_date": "2024-01-15T10:30:00Z",
  "verified_date": "2024-01-20T14:45:00Z"
}
```

**Error Handling:**
- 400: Bad Request (invalid data)
- 401: Unauthorized (invalid credentials)
- 403: Forbidden (insufficient permissions)
- 404: Not Found (resource doesn't exist)
- 409: Conflict (duplicate NPI)
- 500: Internal Server Error
- 503: Service Unavailable

**Rate Limiting:** 1,000 requests/hour per API key

**Documentation:** [SOURCE: Internal API Documentation]

---

### Directory Publishing API
**Purpose:** Publish provider data to member-facing directory systems  
**Base URL:** `https://api.directory.internal/v1`  
**Authentication:** Service-to-service OAuth 2.0

**Key Endpoints:**
- POST `/publish` – Trigger directory publication
- GET `/publish-status/{batch_id}` – Check publication status
- GET `/validation-errors` – Retrieve data quality validation errors

**Data Published:**
- Active providers only
- Tier 1 and Tier 2 fields only (no sensitive data)
- Real-time updates via message queue

**SLA:** 99.9% uptime; <5 minute update latency

---

### Credentialing Workflow API
**Purpose:** Manage credentialing processes and status tracking  
**Base URL:** `https://api.credentialing.internal/v1`  
**Authentication:** OAuth 2.0

**Key Endpoints:**
- POST `/credentialing/initiate` – Start credentialing cycle
- PUT `/credentialing/{credential_id}/status` – Update status
- POST `/credentialing/{credential_id}/verify` – Record verification
- POST `/credentialing/{credential_id}/review` – Submit for medical director review

---

## External System Integrations

### NPPES (National Plan and Provider Enumeration System)
**Purpose:** Validate NPI and retrieve authoritative provider information  
**Integration Type:** REST API (read-only)  
**Frequency:** Weekly batch; real-time during onboarding  
**Authentication:** Public access (no authentication required)

**API Endpoint:** `https://npiregistry.cms.hhs.gov/api`

**Key Operations:**
- Search providers by NPI
- Retrieve provider name, address, taxonomy code
- Validate NPI status (Active/Inactive)
- Monitor NPI status changes

**Data Reconciliation:**
- Weekly comparison of internal NPI with NPPES
- Alert on discrepancies (name, address, status)
- Automatic update if NPPES shows newer address
- Provider notification for NPI deactivation

**Error Handling:**
- NPI not found: Alert credentialing team
- Status mismatch: Escalate to provider relations
- Data discrepancies: Manual review required

---

### State Medical Board Integration
**Purpose:** Primary source verification (PSV) of provider licenses  
**Integration Type:** Manual portal + automated feeds (varies by state)  
**Frequency:** Quarterly formal verification; real-time during credentialing

**Authentication Methods:**
- Public web portal access
- Automated feeds (select states)
- Third-party aggregator services (CAQH ProView, Verify, etc.)

**Key States & Sources:**
- California Medical Board (cmb.ca.gov)
- Texas Medical Board (tmb.texas.gov)
- Florida Board of Medicine (flboardofmedicine.gov)
- [Additional state boards as network expands]

**Verification Elements:**
- License number validation
- License status (Active, Expired, Suspended, Revoked)
- License expiration dates
- Disciplinary history and adverse actions
- Specialty certifications

**Data Exchange:**
- Manual: Web portal search; document download/storage
- Automated: State-provided feeds (XML/HL7) via secure SFTP
- Aggregator: Third-party credential verification services

**Documentation:** All verifications documented with:
- Verification date and method
- Source system accessed
- Result and any findings
- Expiration dates extracted

---

### DEA (Drug Enforcement Administration)
**Purpose:** Verify controlled substance prescribing authority  
**Integration Type:** API (subscription) + Manual verification  
**Frequency:** Quarterly formal verification; real-time during credentialing

**API Integration:**
- **Service:** Practitioner Verification Service (subscription-based)
- **Authentication:** API key + OTP (one-time password)
- **Endpoint:** Secure HTTPS connection

**Manual Verification:**
- Free option: CSOS (Controlled Substance Ordering System) lookup
- Limited to public records; manual search interface

**Verification Elements:**
- DEA registration number
- Registrant name and address
- Registration status (Active, Expired, Revoked, Suspended)
- Prescribing authority level
- Dispensing authority (if applicable)
- Registration issue/expiration dates

**Integration Points:**
- Credentialing workflow: Mandatory for MDs, DOs, NPs, PAs with prescribing authority
- Alerting: Expiration tracking; 90-day renewal reminders
- Escalation: Immediate notification of DEA deactivations

---

### CAQH CORE Integration
**Purpose:** Centralized provider credentialing data repository; streamlined credentialing  
**Integration Type:** Web portal + FHIR API  
**Frequency:** Real-time provider-maintained; daily sync pull

**Authentication:**
- Portal login with user credentials
- API authentication via OAuth 2.0

**API Endpoints:**
- GET `/providers/{caqh_id}/profile` – Retrieve provider credentialing profile
- POST `/providers/{caqh_id}/attest` – Request provider attestation
- GET `/providers/{caqh_id}/attestation-status` – Check attestation status
- PUT `/providers/{caqh_id}/demographics` – Update demographic data

**Data Synchronized:**
- Demographics (name, address, NPI, DEA)
- License and certification details
- Education and training credentials
- Insurance verification summaries
- Malpractice history summary
- References

**Benefits:**
- Reduces duplicate credentialing submissions across payers
- Leverages provider-maintained current data
- Streamlines re-credentialing cycles
- Supports automated credentialing workflows

**Authorization:** Requires explicit provider consent via CAQH authorization

---

### National Directory of Healthcare Providers & Services (NDH)
**Purpose:** Federal directory publication; interoperability and referral support  
**Integration Type:** FHIR-compliant REST API  
**Frequency:** Real-time updates via FHIR Bulk Data API

**Authentication:** OAuth 2.0 with scopes

**FHIR Resources Exchanged:**
- Practitioner (provider information)
- PractitionerRole (role and facility affiliation)
- Organization (healthcare organization information)
- Endpoint (contact endpoints for care delivery)
- Location (practice location information)

**API Endpoints:**
- POST `/Practitioner` – Create provider record
- PUT `/Practitioner/{id}` – Update provider
- GET `/Practitioner?_lastUpdated=2024-01-01` – Query recent updates
- POST `/$export` – Bulk data export

**Publication Requirements:**
- FHIR R4 conformance mandatory
- Real-time API publication capability
- Consumer directory access via CMS standards
- Compliance with 21st Century Cures Act

**Data Elements Published:**
- NPI and identifiers
- Name and credentials
- Specialties
- Locations and contact information
- Languages and accessibility
- Insurance acceptance (if available)

---

### Malpractice Insurance Carrier Integration
**Purpose:** Verify malpractice coverage; identify claims and settlements  
**Integration Type:** Portal access + fee-based data feeds  
**Frequency:** Quarterly formal verification; real-time alerts

**Verification Methods:**
- Direct carrier portal searches
- Third-party aggregators (e.g., CAQH malpractice module)
- Certificate of insurance validation

**Elements Verified:**
- Current coverage status
- Coverage amounts (per claim and aggregate)
- Policy effective dates
- Carrier contact information
- Occurrence-based vs. claims-made coverage

**Claims/Settlement Monitoring:**
- National Practitioner Data Bank (NPDB) query
- Malpractice settlement databases
- State-reported adverse actions

**Integration Points:**
- Credentialing: Mandatory verification before approval
- Ongoing monitoring: Quarterly checks for large claims/settlements
- Alerting: Notification of policy lapse

---

### Specialty Board Certification Integration
**Purpose:** Verify specialty board certifications and standing  
**Integration Type:** Manual portal + aggregator services  
**Frequency:** At credentialing; annual random audit

**Certification Verification Sources:**
- American Board of Medical Specialties (ABMS) – Verify Board Certified
- State-specific specialty boards (varies by specialty)
- CAQH certification module
- Board self-verification portals

**Elements Verified:**
- Board certification status (Board Certified, In Training, Not Certified)
- Certification dates (issue and expiration)
- Subspecialty certifications
- Maintenance of Certification (MOC) status

**Integration:**
- Credentialing workflow: Specialty-dependent requirement
- Directory notation: "Board Certified in [Specialty]"
- Expiration alerting: Annual review

---

## Message Queue Integration

### Provider Data Event Stream
**Purpose:** Publish provider data changes to downstream systems  
**Technology:** Apache Kafka or equivalent  
**Topic:** `provider-events`

**Event Types:**
- `provider.created` – New provider registered
- `provider.updated` – Provider data changed
- `provider.status_changed` – Network status change
- `credential.verified` – Credentialing verified
- `location.added` – New location added
- `location.updated` – Location information changed

**Subscribers:**
- Directory system
- Claims processing
- Member portal
- Referral network
- Analytics/reporting

**Event Schema:**
```json
{
  "event_id": "evt_12345",
  "event_type": "provider.updated",
  "timestamp": "2024-01-15T10:30:00Z",
  "provider_id": 12345,
  "changed_fields": ["network_status", "specialty_code"],
  "previous_values": {"network_status": "Pending", "specialty_code": "207R00000X"},
  "new_values": {"network_status": "Active", "specialty_code": "207Q00000X"},
  "user_id": "usr_admin_123"
}
```

---

## Integration Security

**Standard Security Requirements:**
- HTTPS/TLS 1.2+ for all external connections
- OAuth 2.0 or equivalent for authentication
- API key rotation every 90 days
- No credentials stored in code; use secure vaults
- Business Associate Agreements (BAAs) for all vendor integrations
- [SOURCE: HIPAA Security Rule] – Encryption at rest and in transit
- Audit logging of all API access
- Rate limiting to prevent abuse
- IP whitelisting where applicable

**Data Protection:**
- Sensitive data (SSN, DOB) encrypted in transit and at rest
- PII minimal in external API calls
- Provider authorization required for CAQH/directory data sharing
- Regulatory reporting restricted to authorized personnel

---

## Error Handling and Monitoring

**Monitoring:**
- Real-time API health checks
- Integration status dashboards
- Automated alerts for API failures
- Monthly reconciliation reports
- Data quality metrics reporting

**Recovery Procedures:**
- Automatic retry logic (exponential backoff)
- Fallback to manual processes for critical paths
- Incident escalation procedures
- Disaster recovery testing (annual)

---

## References

- [SOURCE: HL7 FHIR] – FHIR R4 API standards
- [SOURCE: OAuth 2.0] – API authentication standard
- [SOURCE: CMS NDH API Documentation]
- [SOURCE: CAQH CORE API Documentation]
- [SOURCE: Internal API Standards]
- [SOURCE: HIPAA Security Rule]
