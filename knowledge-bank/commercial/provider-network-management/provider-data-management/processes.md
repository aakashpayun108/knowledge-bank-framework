# Processes

## Overview
Provider Data Management comprises five core processes: intake, normalization, verification, publishing, and lifecycle management. Each process has defined triggers, steps, acceptance criteria, and outputs.

---

## 1. Provider Onboarding (Intake)

**Purpose:** Register new providers into the network and establish initial data records

**Trigger:** Provider application submission via online portal, paper form, or direct contact

**Process Steps:**
1. **Application Receipt** – Capture provider application and supporting documents
2. **Initial Data Entry** – Enter provider information into the system (name, specialty, location, credentials)
3. **Completeness Check** – Verify all required fields are populated
4. **Assignment** – Route application to appropriate credentialing specialist
5. **Initial Validation** – Check for data completeness and format compliance
6. **Primary Source Verification** – Verify credentials (license, DEA, board certification, liability insurance)
7. **Credentialing Decision** – Approve or deny based on verification results
8. **Notification** – Communicate decision to provider and provider relations team
9. **Directory Update** – Add approved provider to network directory
10. **Facility Integration** – Update facility/hospital systems with provider information

**Acceptance Criteria:**
- All required provider data fields are complete
- Primary source verification completed within 5 business days
- Credentialing decision documented with justification
- Provider added to directory within 2 business days of approval
- No data quality issues in initial record

**Output:** Active provider record in network directory; credentialing file with documentation

**Timeline:** 10-15 business days from application to directory publication

---

## 2. Data Normalization and Enrichment

**Purpose:** Standardize provider data formats and enrich with external data sources

**Trigger:** Scheduled daily process OR provider data modification request

**Process Steps:**
1. **Data Extraction** – Pull provider records from source systems
2. **Format Standardization** – Apply naming conventions, phone number formatting, address standardization
3. **Deduplication** – Identify and merge duplicate provider records
4. **External Data Enrichment** – Fetch data from NPPES, state medical boards, CAQH
5. **Validation Against Standards** – Check against FHIR, HL7, and internal standards
6. **Data Cleansing** – Correct identified inconsistencies and errors
7. **Quality Scoring** – Assign data quality score to each record
8. **Update Records** – Persist normalized data
9. **Audit Logging** – Log all changes for compliance and audit trails

**Acceptance Criteria:**
- 100% of provider records standardized to naming conventions
- Duplicate records merged with zero data loss
- External data enrichment successful for ≥95% of active providers
- Data quality score ≥80 for all published records

**Output:** Normalized, enriched provider records; audit trail of changes

**Timeline:** Nightly batch process; real-time updates for urgent changes

---

## 3. Data Verification and Validation

**Purpose:** Ensure provider data accuracy through scheduled and event-triggered verification

**Trigger:** Scheduled quarterly cycle OR annual re-credentialing cycle OR data modification

**Process Steps:**
1. **Verification Plan Creation** – Define scope and timing for verification cycle
2. **Provider Notification** – Send re-credentialing or verification requests to providers
3. **Response Collection** – Gather provider responses and supporting documentation
4. **Primary Source Verification** – Verify credentials against original issuing authorities
   - License verification via state medical boards
   - DEA registration verification via DEA database
   - Board certification verification via specialty boards
   - Liability insurance verification via insurance carriers
5. **Data Comparison** – Compare submitted vs. system data for discrepancies
6. **Discrepancy Resolution** – Contact provider for clarification and updates
7. **Approval or Suspension** – Make credential status decisions
8. **Status Update** – Update provider credential status in system
9. **Notification** – Communicate verification results to provider
10. **Audit Closure** – Close verification cycle with documentation

**Acceptance Criteria:**
- Verification responses received from ≥95% of providers
- Primary source verification completed for 100% of re-credentialing providers
- All discrepancies documented and resolved within 30 days
- Provider status accurately reflects verification results
- Zero lapses in credential coverage

**Output:** Updated provider credentials; verification documentation; status audit trail

**Timeline:** Annual re-credentialing cycle; quarterly spot checks

---

## 4. Directory Publishing and Syndication

**Purpose:** Publish accurate, verified provider data to internal systems and external directories

**Trigger:** Scheduled daily publish OR urgent provider data change

**Process Steps:**
1. **Pre-Publish Validation** – Run final validation checks on publishing candidates
2. **Data Quality Assessment** – Verify data quality score and completeness
3. **Compliance Check** – Ensure HIPAA, NCQA, and regulatory compliance
4. **Publish to Internal Directory** – Update internal provider database
5. **Syndicate to Member Portals** – Push data to member-facing directories and apps
6. **Syndicate to External Directories** – Update CAQH, NDH, and partner directories
7. **Syndicate to EDI Systems** – Update claims processing and billing systems
8. **Verify Syndication** – Confirm successful publication to all targets
9. **Version Control** – Maintain version history with timestamps and change logs
10. **Monitoring** – Monitor for data mismatches across systems

**Acceptance Criteria:**
- All publishing quality gates passed
- Syndication successful to 100% of target systems
- No discrepancies between internal and syndicated data
- Member-facing directory reflects current, verified data
- Change audit trail complete

**Output:** Published provider directory; syndication confirmation logs; version control records

**Timeline:** Daily publish cycles; urgent publishes within 2 hours

---

## 5. Credential Lifecycle Management

**Purpose:** Monitor credential expiration and manage credential renewal cycles

**Trigger:** Scheduled 90-day look-ahead OR credential expiration event

**Process Steps:**
1. **Expiration Monitoring** – Identify credentials expiring within 90 days
2. **Alert Generation** – Generate renewal alerts and send to providers
3. **Renewal Tracking** – Monitor provider renewal submissions
4. **Follow-Up** – Send reminder notifications at 60, 30, and 14 days pre-expiration
5. **Verification** – Verify renewed credentials through primary sources
6. **Status Update** – Update credential status and expiration dates
7. **Active Status Maintenance** – Maintain active status for current credentials
8. **Suspension Process** – Suspend provider access if credentials lapse
9. **Reinstatement** – Process provider reinstatement when credentials are renewed
10. **Reporting** – Generate compliance reports on credential currency

**Acceptance Criteria:**
- ≥95% of credentials renewed before expiration
- Zero gaps in credential coverage for active providers
- Provider suspension/reinstatement within 1 business day of status change
- Audit trail captures all lifecycle events
- No lapses that would prevent claims processing

**Output:** Updated credential records; expiration tracking reports; suspension/reinstatement logs

**Timeline:** Continuous monitoring; proactive 90-day cycle

---

## Process Interactions and Dependencies

```
Provider Onboarding
    ↓
Data Normalization & Enrichment
    ↓
Data Verification & Validation
    ↓
Directory Publishing & Syndication
    ↓
Credential Lifecycle Management (Continuous)
    ↓
Provider Data Available Across Network
```

---

## End-to-End Timeline Example

| Activity | Day | Duration |
|----------|-----|----------|
| Application Received | 1 | - |
| Initial Data Entry & Validation | 1-2 | 2 days |
| Primary Source Verification | 3-5 | 3-5 days |
| Credentialing Decision | 6 | 1 day |
| Data Normalization | 6-7 | 1 day |
| Final Quality Check | 7 | 1 day |
| Directory Publication | 8 | 1 day |
| Provider Active in Directory | 8+ | - |

Total: 8-10 business days from application to directory publication
