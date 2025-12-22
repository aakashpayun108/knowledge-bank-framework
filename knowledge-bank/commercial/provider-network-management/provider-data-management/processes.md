# Core Processes

## Purpose
This section documents all major workflows and operational processes for Provider Data Management. It provides clarity on how tasks are executed, dependencies, compliance checkpoints, and responsible parties throughout the complete provider data lifecycle.

---

## Process 1: Provider Onboarding and Initial Credentialing

**Process Name:** Provider Onboarding and Initial Credentialing

**Description:** End-to-end workflow for recruiting and onboarding a new provider into the network, including credentialing verification and directory registration.

**Trigger / Input:** 
- Provider application submission via recruitment channel
- Initial provider data submission with supporting documentation

**Key Process Steps:**

1. **Application Reception and Initial Screening** – Receive provider application, verify completeness, perform initial qualification checks
2. **Data Collection and Entry** – Enter provider information into system with all required data elements
3. **Initial Data Validation** – Perform automated and manual validation of data format and completeness
4. **Primary Source Verification (PSV)** – Verify licenses, certifications, DEA with original issuing authorities
5. **Background Screening** – Conduct background check and malpractice/disciplinary history search
6. **Clinical Review and Approval** – Network Medical Director reviews credentials and approves/denies
7. **Provider Database Registration** – Create approved provider record in database with unique ID
8. **Directory Publication** – Publish provider to member-facing directory and internal systems
9. **Provider Notification** – Notify provider of approval and activation
10. **Systems Integration** – Update claims, billing, and member systems with provider information

**Output:** Active provider record in network directory with complete credentialing documentation

**Owner:** Provider Relations Manager (coordination), Credentialing Specialist (credentialing)

**Tools / Systems Used:**
- Provider application management system
- Credentialing platform (CAQH ProView)
- Provider database
- Directory management system
- Claims processing system

**Timeline:** 30-45 business days typical

**Compliance Considerations:**
- [SOURCE: NCQA Standards] – 60-day credentialing timeline requirement
- [SOURCE: CMS Network Adequacy] – ensure specialty availability
- [SOURCE: State Medical Board Requirements]
- [SOURCE: HIPAA Privacy Rule] – secure PHI handling

**References:**
- [SOURCE: NCQA Guidelines]
- [SOURCE: CAQH CORE Standards]
- [SOURCE: Client Onboarding Policy]

---

## Process 2: Provider Data Validation and Quality Assurance

**Process Name:** Provider Data Validation and Quality Assurance Monitoring

**Description:** Routine validation of provider data to ensure accuracy, completeness, and compliance with business rules and standards.

**Trigger / Input:**
- Scheduled validation runs (daily/weekly)
- Manual audit requests from governance team
- Data anomaly alerts from system monitoring
- Provider data update submissions

**Key Process Steps:**

1. **Automated Validation Execution** – Run validation rules against complete provider database
2. **Exception Identification** – Identify records failing validation thresholds
3. **Data Quality Assessment** – Calculate accuracy and completeness metrics
4. **Root Cause Analysis** – Determine causes of data quality issues
5. **Exception Investigation** – Research and categorize identified exceptions
6. **Provider Contact and Correction** – Request updates from providers for incorrect/missing information
7. **Data Correction and Update** – Correct identified errors in database
8. **Verification Documentation** – Document all corrections with audit trail
9. **Metrics Calculation and Reporting** – Calculate quality metrics against targets
10. **Escalation of Critical Issues** – Escalate systemic data quality issues for remediation

**Output:** Clean, accurate provider data with documented corrections and quality metrics

**Owner:** Data Governance Officer (oversight), Provider Data Administrator (operations)

**Tools / Systems Used:**
- Provider database
- Data validation platform/rules engine
- Data quality dashboards
- Reporting and analytics tools
- Issue tracking system

**Frequency:** Daily automated checks, weekly manual review, monthly metrics reporting

**Compliance Considerations:**
- [SOURCE: HIPAA Privacy Rule] – secure handling of PHI
- [SOURCE: NCQA Standards] – data accuracy requirements (≥98%)
- [SOURCE: Client Policy] – data governance standards
- Complete audit trail for all data changes

**References:**
- [SOURCE: NCQA Guidelines]
- [SOURCE: Client Data Quality Standards]
- [SOURCE: HIPAA Security Rule]

---

## Process 3: Provider Data Updates and Maintenance

**Process Name:** Provider-Initiated Data Updates and Maintenance

**Description:** Process for providers to submit updates to demographic, credential, and practice information with timely verification and system updates.

**Trigger / Input:**
- Provider-submitted update requests (demographic, credential, location changes)
- System notifications for credential expiration
- Compliance audit findings requiring updates
- Directory accuracy complaints

**Key Process Steps:**

1. **Update Submission and Receipt** – Provider submits updates via portal, mail, or phone
2. **Request Intake and Logging** – Log update request and required documentation
3. **Completeness Validation** – Verify all required information and documentation provided
4. **Authority Verification** – Confirm requester authority to submit updates
5. **Update Type Assessment** – Determine if changes require PSV or clinical review
6. **Primary Source Verification (if required)** – Verify credential changes with issuing authorities
7. **Update Approval** – Provider Relations Manager or Medical Director approves update
8. **System Updates** – Update provider database, directory, and related systems
9. **Effective Dating** – Set appropriate effective date for changes
10. **Provider Notification** – Confirm update processing with provider
11. **Directory Refresh** – Update member-facing directory if applicable
12. **Audit Documentation** – Create comprehensive audit trail of all changes

**Output:** Updated provider information across all systems with documentation and audit trail

**Owner:** Provider Relations Manager (coordination), Provider Data Administrator (operations)

**Tools / Systems Used:**
- Provider portal or ticketing system
- Provider database
- Directory system
- Claims system
- Credentialing platform
- Audit trail system

**Timeline:** 5 business days for non-credential updates, 15-30 days for credential updates with PSV

**Compliance Considerations:**
- [SOURCE: NCQA Standards] – 30-day update requirement
- [SOURCE: HIPAA Privacy Rule] – secure handling of provider PHI
- Complete audit trail for all modifications
- Provider identity verification before processing

**References:**
- [SOURCE: NCQA Guidelines]
- [SOURCE: CAQH CORE Standards]
- [SOURCE: Client Update Policy]

---

## Process 4: Credential Monitoring and Re-Credentialing

**Process Name:** Credential Monitoring and 36-Month Re-Credentialing Cycle

**Description:** Ongoing monitoring of provider credentials and management of re-credentialing requirements per NCQA 36-month cycle standards.

**Trigger / Input:**
- Credential expiration dates tracked in system
- Re-credentialing cycle milestones (36 months per NCQA)
- Adverse action reports requiring credentialing review
- Provider status changes or updates

**Key Process Steps:**

1. **Credential Expiration Monitoring** – System monitors all credential expiration dates automatically
2. **Expiration Alert Generation** – Generate alerts 120 days before credential expiration
3. **Re-Credentialing Initiation** – Send formal re-credentialing request to provider
4. **Documentation Collection** – Provider submits updated credential information
5. **Primary Source Verification** – Conduct comprehensive PSV of all renewed credentials
6. **Updated Background Screening** – Perform background check for adverse findings
7. **Medical Director Review** – Network Medical Director reviews complete re-credentialing file
8. **Re-Credentialing Decision** – Approve or place restrictions on credential status
9. **System Update** – Update credential verification dates and set new re-credentialing due date
10. **Status Communication** – Notify provider of re-credentialing decision
11. **Non-Compliance Management** – For providers failing to submit, escalate and potentially suspend network participation

**Output:** Updated credential verification records and re-credentialing documentation

**Owner:** Credentialing Specialist (operations), Network Medical Director (approval)

**Tools / Systems Used:**
- Credentialing platform
- Provider database
- Credential tracking system
- Background screening service
- Reporting and tracking tools

**Timeline:** 90-day re-credentialing cycle (initiation to completion)

**Compliance Considerations:**
- [SOURCE: NCQA Standards] – 36-month re-credentialing requirement
- [SOURCE: CMS Requirements] – credential monitoring standards
- [SOURCE: State Medical Board] – re-credentialing frequency
- Complete documentation of credentialing decisions
- Audit trail of all credential status changes

**References:**
- [SOURCE: NCQA Standards]
- [SOURCE: CAQH CORE Standards]
- [SOURCE: CMS Network Adequacy Guidelines]
- [SOURCE: Client Credentialing Policy]

---

## Process 5: Adverse Action and Network Termination

**Process Name:** Provider Adverse Action and Network Termination

**Description:** Process for investigating adverse actions, managing credentialing denials, and handling provider network termination while maintaining regulatory compliance and provider due process.

**Trigger / Input:**
- Adverse action report (malpractice settlement, disciplinary action, license issues)
- Provider credential verification failures
- Provider voluntary network exit request
- Termination notice from contracting team
- Network performance issues requiring termination

**Key Process Steps:**

1. **Adverse Action Receipt and Documentation** – External source reports adverse action; document details
2. **Immediate Notification** – Alert Network Medical Director and Compliance Officer
3. **Investigation Initiation** – Begin credentialing investigation process
4. **Evidence Collection** – Gather documentation of adverse action from all sources
5. **Credentialing Review** – Medical Director assesses impact on network participation
6. **Decision Development** – Determine outcome (continue, continue with restrictions, or terminate)
7. **Due Process Notification** – Provide written notice to provider with opportunity to respond/appeal
8. **Appeal Process (if applicable)** – Allow provider to respond to findings if contested
9. **Final Determination** – Issue final decision on network participation status
10. **System Deactivation** – Update provider status in database and remove from directory
11. **Claims System Update** – Notify claims processing of termination
12. **Regulatory Reporting** – File required adverse action reports with regulators
13. **Documentation Archival** – Archive complete credentialing file for regulatory retention

**Output:** Terminated provider record with complete adverse action and regulatory documentation

**Owner:** Credentialing Specialist (investigation), Network Medical Director (decision)

**Tools / Systems Used:**
- Credentialing platform
- Provider database
- Directory system
- Claims processing system
- Regulatory reporting system
- Document management system

**Timeline:** 30-60 days for investigation and decision

**Compliance Considerations:**
- [SOURCE: NCQA Standards] – adverse action requirements
- [SOURCE: HIPAA Privacy Rule] – confidential handling
- [SOURCE: Due Process Rights] – opportunity for appeal
- [SOURCE: CMS Adverse Action Reporting] – timely regulatory notification
- [SOURCE: State Board Requirements] – mandatory reporting

**References:**
- [SOURCE: NCQA Standards]
- [SOURCE: CMS Adverse Action Reporting Guidance]
- [SOURCE: Client Termination Policy]
- [SOURCE: Regulatory Requirements]

---

## Process 6: Provider Directory Publishing and Member Access

**Process Name:** Provider Directory Publishing and Updates

**Description:** Publication of accurate, verified provider directory information to member-facing systems, ensuring members have current access to network providers.

**Trigger / Input:**
- Provider data updates requiring directory refresh
- Scheduled directory publication cycles (weekly/monthly)
- Directory accuracy audit or member feedback
- New provider onboarding completion
- Provider terminations or status changes

**Key Process Steps:**

1. **Directory Data Extraction** – Extract authoritative provider data from master database
2. **Active Provider Filtering** – Filter to include only active, in-network providers
3. **Data Formatting** – Format data according to directory specification requirements
4. **Quality Validation** – Validate data completeness and accuracy
5. **Directory Review** – Data Governance Officer reviews dataset quality
6. **Member Directory Update** – Publish to member portal and online search tools
7. **Alternate Channel Distribution** – Distribute print and alternative format directories (if applicable)
8. **External Directory Publishing** – Update public/partner directory systems
9. **Directory Verification** – Verify successful publication across all systems
10. **Member Notification** – Notify members of directory updates
11. **Accuracy Monitoring** – Monitor member feedback and directory accuracy complaints
12. **Compliance Reporting** – Document directory accuracy metrics per regulatory requirements

**Output:** Published, accurate provider directory accessible to members across all channels

**Owner:** Provider Data Administrator (operations), Data Governance Officer (oversight)

**Tools / Systems Used:**
- Provider database
- Directory management system
- Member portal
- Directory publishing platform
- External directory services
- Reporting and analytics tools

**Frequency:** Weekly or monthly publication cycles with urgent updates within 2 hours

**Compliance Considerations:**
- [SOURCE: CMS Directory Requirements] – directory accuracy (≥95%) and timeliness
- [SOURCE: HIPAA Privacy Rule] – appropriate use of provider information
- [SOURCE: Network Adequacy Requirements] – specialty/geographic availability
- [SOURCE: State Directory Requirements] – accessibility standards

**References:**
- [SOURCE: CMS Network Adequacy Guidelines]
- [SOURCE: Client Directory Standards]
- [SOURCE: Client Publication Policy]

---

## End-to-End Process Integration

The provider data lifecycle integrates all processes in sequence:

**Intake → Verification → Maintenance → Publishing → Lifecycle Management**

1. **Intake & Registration** – Provider Onboarding
2. **Verification** – Initial Credentialing with PSV
3. **Maintenance & Monitoring** – Data Validation, Updates, Credential Monitoring
4. **Publishing** – Directory Publishing to members and systems
5. **Lifecycle Management** – Re-credentialing, Adverse Actions, Termination

All processes require compliance checkpoints, complete audit trails, and regulatory alignment per [SOURCE: HIPAA], [SOURCE: NCQA Standards], and [SOURCE: CMS Guidelines].
