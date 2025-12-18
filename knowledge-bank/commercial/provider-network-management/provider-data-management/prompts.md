# Prompt Library

## Overview
This section provides AI/LLM prompts for automating Provider Data Management tasks, generating SDLC artifacts, conducting analysis, and generating insights. These prompts are designed for use with large language models and support knowledge graph generation, documentation, and automation.

---

## Data Onboarding and Processing Prompts

### Prompt 1: Provider Application Analysis
**Use Case:** Analyze a new provider application and extract structured data

```
Analyze the following provider application and extract the data elements 
in JSON format. Include:
- Name (first, middle, last, suffix)
- NPI and license number
- Primary specialty (NUCC code if known)
- All credentials mentioned (license, DEA, board cert, insurance)
- Addresses (practice, mailing, billing)
- Contact information (phone, email, fax)
- Facility affiliations mentioned
- Any gaps or missing information

Provider Application:
[APPLICATION TEXT HERE]

Output JSON format:
{
  "firstName": "string",
  "lastName": "string",
  "npi": "string",
  "credentials": [
    {
      "type": "string",
      "number": "string",
      "status": "string"
    }
  ],
  "missingFields": ["field1", "field2"],
  "confidenceScore": 0-100
}
```

### Prompt 2: Credential Verification Discrepancy Resolution
**Use Case:** Analyze credential discrepancies and recommend resolution

```
A provider's credentials have been verified against primary sources and 
there are discrepancies. Analyze the situation and recommend a resolution path.

Provider: [NAME]
Claimed Credential: [TYPE] - Number [NUMBER], Expires [DATE]
Primary Source Result: [VERIFICATION RESULT]
Discrepancy: [DESCRIPTION]

Consider:
1. Common reasons for this type of discrepancy
2. Data quality issues vs. provider error vs. system error
3. Recommended next steps
4. Risk assessment if provider is activated with this discrepancy

Provide:
- Root cause analysis (3 most likely causes)
- Recommended resolution (step-by-step)
- Risk mitigation if urgent approval needed
- Audit documentation template
```

### Prompt 3: Network Provider Duplicate Detection
**Use Case:** Identify and propose merge strategy for duplicate provider records

```
I have identified two potential duplicate provider records in the network. 
Analyze the records and recommend a merge strategy.

Record 1:
[PROVIDER DATA 1]

Record 2:
[PROVIDER DATA 2]

Analyze:
1. Confidence level that these are the same provider (0-100%)
2. Data elements that match vs. contradict
3. Which record should be "master" (system of record)
4. How to handle conflicting data elements
5. Facility affiliations and credentialing files impact
6. Impact on directory and claims processing
7. Historical data preservation approach

Provide:
- Merge recommendation (Yes/No/Manual Review)
- Data consolidation plan
- Audit trail entries needed
- Communication to affected systems
```

---

## Compliance and Audit Prompts

### Prompt 4: NCQA Credentialing File Quality Audit
**Use Case:** Review credentialing file for NCQA compliance

```
Conduct an NCQA UM Standard 3 compliance audit on this credentialing file:

Provider: [NAME]
File ID: [ID]
File Contents: [SUMMARY OF DOCUMENTATION]

Evaluate:
1. All required initial credentialing elements present and verified?
   - Current, unrestricted medical license
   - DEA registration (if applicable)
   - Board certification verification
   - Malpractice insurance verification
   - Absence of adverse actions
   - Facility privileges (if applicable)

2. Primary source verification documented for each element?

3. Credentialing decision documented with justification?

4. File retention requirements met? (10 years)

5. Any gaps or deficiencies?

Provide:
- NCQA Compliance Score (0-100%)
- Pass/Fail determination
- Specific gaps (if any)
- Remediation steps required
- Timeline to resolution
- Audit note for file
```

### Prompt 5: Compliance Violation Root Cause Analysis
**Use Case:** Analyze compliance violations and recommend systemic improvements

```
A compliance audit has identified the following violation:

Violation: [DESCRIPTION]
Frequency: [HOW OFTEN DETECTED]
Impact: [BUSINESS/REGULATORY IMPACT]
Provider Examples: [SPECIFIC CASES]

Conduct a root cause analysis:

1. What are the 3-5 most likely root causes?
   - Process gaps
   - System limitations
   - Training deficiencies
   - Data quality issues
   - External factor

2. What is the probability of each cause?

3. What evidence would confirm/refute each cause?

4. What are the systemic improvements needed?
   - Process changes
   - System enhancements
   - Training initiatives
   - Data governance updates
   - Monitoring additions

5. Implementation roadmap:
   - Quick wins (30 days)
   - Medium-term improvements (90 days)
   - Long-term enhancements (1 year)

6. Prevention monitoring:
   - New KPI to track
   - Monitoring frequency
   - Escalation threshold
```

---

## Data Quality and Governance Prompts

### Prompt 6: Data Quality Root Cause Analysis
**Use Case:** Analyze data quality issues and recommend improvements

```
The following data quality issue has been identified affecting providers:

Issue Type: [ACCURACY / COMPLETENESS / CONSISTENCY / TIMELINESS]
Description: [SPECIFIC ISSUE]
Number of Records Affected: [COUNT]
Business Impact: [DESCRIBES IMPACT]
Affected Data Elements: [LIST]

Conduct analysis:

1. What are the most likely causes?
   - Data entry errors
   - System integration issues
   - Primary source data mismatch
   - Process gap
   - External data provider error

2. Process improvement recommendations:
   - Input validation improvements
   - Process redesign
   - Automation opportunities
   - Training needs
   - Monitoring additions

3. Data remediation plan:
   - How to identify all affected records
   - Correction approach
   - Validation after correction
   - Timeline to completion

4. Prevention measures:
   - Enhanced validation rules
   - Automated detection
   - Process changes
   - Staffing/training needs
   - Technology enhancements

5. Implementation plan:
   - Priority (Critical/High/Medium)
   - Effort estimate (hours)
   - Dependencies
   - Timeline
   - Success criteria
```

### Prompt 7: Master Data Management Strategy
**Use Case:** Define master data strategy for provider information

```
Our organization needs to establish master data management (MDM) for 
provider data across multiple systems. The systems include:
[LIST: PMS, Claims, Portal, Facility Systems, EDI]

Data elements of concern:
[LIST: Name, NPI, Specialty, Address, Phone, Credentials]

Define an MDM strategy:

1. System of Record (SoR) recommendation
   - Which system should be authoritative for each data element?
   - Justification for each assignment
   - Governance structure needed

2. Data synchronization approach
   - Real-time vs. batch
   - Frequency requirements
   - Conflict resolution rules
   - Error handling and alerting

3. Data quality framework
   - Quality standards for each element
   - Validation rules for each system
   - Monitoring and alerting
   - Remediation procedures

4. Governance model
   - Data ownership
   - Roles and responsibilities
   - Change management process
   - Compliance tracking

5. Implementation roadmap
   - Phase 1: Foundation
   - Phase 2: Integration
   - Phase 3: Governance
   - Timeline and dependencies

6. Technology platform options
   - Enterprise MDM platforms
   - Custom solution
   - Hybrid approach
   - Cost-benefit analysis
```

---

## Analysis and Insights Prompts

### Prompt 8: Network Risk Assessment
**Use Case:** Assess data quality risks to network participation

```
Conduct a comprehensive risk assessment for network provider data quality:

Network Characteristics:
- Total providers: [NUMBER]
- New provider volume: [MONTHLY]
- Data quality score: [AVERAGE]
- High-risk areas: [IDENTIFIED AREAS]

Analyze risks:

1. Operational Risks
   - Claims processing delays due to data quality
   - Provider termination delays
   - Onboarding delays
   - Credentialing cycle gaps

2. Compliance Risks
   - NCQA credentialing non-compliance
   - HIPAA data security breaches
   - State medical board violations
   - Network participation violations

3. Financial Risks
   - Claims rejections
   - Rework costs
   - Audit remediation
   - Potential fines/penalties

4. Reputational Risks
   - Provider satisfaction impact
   - Member directory accuracy
   - Network quality perception
   - Regulatory standing

5. Risk Mitigation Recommendations
   - Priority (Critical/High/Medium/Low)
   - Owner assignment
   - Timeline
   - Success metrics
   - Investment required

6. Monitoring Framework
   - KPIs to track risks
   - Alert thresholds
   - Reporting frequency
   - Escalation path
```

### Prompt 9: Benchmarking and Performance Analysis
**Use Case:** Compare performance to industry benchmarks

```
Compare our Provider Data Management performance to industry benchmarks:

Our Current Metrics:
- Onboarding cycle time: [X] days
- Credentialing decision time: [X] days
- Data accuracy: [X]%
- Directory coverage: [X]%
- NCQA compliance: [X]%
- Re-credentialing compliance: [X]%

Benchmark Analysis:

1. How do we compare to industry averages?
   - Better/worse/aligned for each metric
   - Percentile ranking (if available)

2. Performance gaps analysis
   - Largest gaps to benchmarks
   - Importance of each gap
   - Root causes of underperformance

3. Improvement opportunities
   - Quick wins (30 days)
   - Medium-term improvements (90 days)
   - Strategic investments (1+ year)
   - Expected results for each

4. Best practice insights
   - What are high-performing organizations doing differently?
   - Process improvements to consider
   - Technology investments
   - Staffing models

5. Implementation priorities
   - Which improvements yield best ROI?
   - Which are critical for compliance?
   - Dependencies between improvements
   - Phased implementation plan
```

---

## Automation and Workflow Prompts

### Prompt 10: Workflow Automation Opportunity Assessment
**Use Case:** Identify automation opportunities in provider data workflows

```
Assess automation opportunities in our Provider Data Management workflows:

Current State:
- Processes: [LIST]
- Manual steps: [PERCENTAGE]
- Staff time invested: [HOURS/MONTH]
- Error rates: [BY PROCESS]
- System integrations: [DESCRIBE]

Identify automation opportunities:

1. High-impact automation candidates
   - Data entry and validation
   - Credential verification
   - Primary source lookups
   - Data quality monitoring
   - Notification/alerting
   - Reporting

2. For each candidate:
   - Current state (manual process)
   - Automation approach
   - Technology options (RPA, API, AI/ML)
   - Implementation effort
   - Cost-benefit analysis
   - Risk mitigation
   - Timeline to implementation

3. ROI Analysis
   - Cost savings (staff time)
   - Quality improvements
   - Cycle time reduction
   - Error reduction
   - Compliance improvement
   - Overall ROI

4. Phased Implementation Plan
   - Phase 1: Quick wins
   - Phase 2: Medium complexity
   - Phase 3: Strategic automation
   - Dependencies and sequencing
   - Resource requirements

5. Success Metrics
   - Quality improvements
   - Time savings
   - Cost reduction
   - Staff satisfaction
   - Compliance improvement
```

### Prompt 11: API Integration Design
**Use Case:** Design new API integration for provider data exchange

```
We need to integrate with [EXTERNAL SYSTEM/PARTNER] to exchange 
provider data. Design the integration:

Integration Requirements:
- Data exchange: [DESCRIBE]
- Direction: [INBOUND/OUTBOUND/BIDIRECTIONAL]
- Frequency: [REAL-TIME/BATCH]
- Volume: [ESTIMATED RECORDS/TIME PERIOD]
- Critical SLA: [REQUIRED AVAILABILITY/LATENCY]

Design the API integration:

1. Data mapping
   - Source data elements
   - Target data elements
   - Transformation rules
   - Validation rules
   - Error handling

2. Integration pattern
   - REST API, SOAP, FTP, other
   - Authentication method
   - Rate limiting and throttling
   - Pagination approach
   - Error codes and responses

3. API specification (OpenAPI/Swagger format)
   - Endpoints
   - Request/response schemas
   - Authentication headers
   - Error responses
   - Rate limits

4. Data quality approach
   - Validation checks
   - Discrepancy detection
   - Error notification
   - Remediation procedures

5. Security and compliance
   - Data encryption
   - Access controls
   - Audit logging
   - HIPAA compliance
   - Data retention

6. Testing and rollout plan
   - Unit testing
   - Integration testing
   - Performance testing
   - Security testing
   - Phased rollout
   - Rollback procedures

7. Monitoring and operations
   - Health checks
   - Alerting
   - Performance monitoring
   - Incident response
   - SLA tracking
```

---

## Documentation and Knowledge Graph Prompts

### Prompt 12: FHIR Resource Documentation
**Use Case:** Generate FHIR documentation for provider resources

```
Generate FHIR R4 resource documentation for [PRACTITIONER/PRACTITIONER_ROLE]:

Include:
1. Resource overview and use cases
2. Profile definition (required vs. optional elements)
3. Element descriptions with data types
4. Cardinality and terminology bindings
5. Example resource in JSON format
6. Conformance rules and constraints
7. Implementation notes for [CONTEXT]
8. Relationship to other resources
9. Search parameters and filters
10. Mapping to internal data model

Format as: 
- Markdown for documentation
- JSON examples
- Profile constraint table
```

### Prompt 13: Knowledge Graph Entity Definition
**Use Case:** Define provider-related entities for knowledge graph

```
Define the following entities and relationships for a healthcare knowledge graph:

Entities to define:
- Provider (individual practitioner)
- Credential (license, certification)
- Facility (hospital, practice location)
- Network (provider network)
- Specialty (clinical specialty)

For each entity:
1. Attributes and data types
2. Relationships to other entities
3. Primary identifiers
4. Business rules and constraints
5. Privacy/sensitivity classification
6. Data lineage and sources

Output format:
- Entity-relationship diagram
- Entity definitions (table format)
- Relationship definitions with cardinality
- Constraint specifications
- Example instances
```

---

## Change Management and Communication Prompts

### Prompt 14: Policy Change Communication
**Use Case:** Generate communication for process/policy changes

```
Communicate the following process change to stakeholders:

Change: [POLICY/PROCESS CHANGE DESCRIPTION]
Effective Date: [DATE]
Affected Stakeholders: [LIST]
Impact: [DESCRIBE]
Requirements/Training: [DESCRIBE]

Generate:
1. Executive summary (1 paragraph)
2. Detailed change description
3. Reason for change (business driver)
4. Impact analysis by stakeholder group
5. Implementation timeline
6. Training and support plan
7. FAQs addressing common concerns
8. Contact information for questions
9. Escalation path for issues

Tone: Professional, clear, supportive
```

---

## References

- [SOURCE: Prompt Engineering Best Practices]
- [SOURCE: FHIR Documentation] 
- [SOURCE: Healthcare Data Standards]
- [SOURCE: Knowledge Graph Development]
