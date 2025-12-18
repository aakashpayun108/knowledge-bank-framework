# Compliance

## Overview
Provider Data Management operates under strict regulatory and compliance requirements to protect provider and patient data, maintain network integrity, and ensure adherence to healthcare industry standards. This section documents all applicable compliance frameworks and implementation strategies.

---

## Regulatory Frameworks

### HIPAA (Health Insurance Portability and Accountability Act)

#### Privacy Rule
**Requirements:**
- Notice of Privacy Practices provided to all providers and patients
- Written policies for collection, use, and disclosure of protected health information (PHI)
- Minimum necessary principle: collect and use only data required for stated purpose
- Authorization requirements for uses beyond treatment, payment, healthcare operations
- Provider right to access, amend, and receive accounting of disclosures
- Restrictions on marketing and sale of PHI

**Implementation:**
- Privacy policy reviewed annually and updated as needed
- Privacy training for all staff handling provider data (annual)
- Access controls limiting data access to staff with business need
- Disclosure logs tracking all PHI uses and disclosures
- Processes for handling provider access and amendment requests

**Provider Data Elements Covered:**
- NPI, credentials, contact information, facility affiliations, credentialing decisions

**Storage & Retention:**
- Provider data retained indefinitely while active; 7 years post-termination
- Credentialing files retained 10 years per NCQA requirement
- PHI destroyed or de-identified when retention period expires
- Breach notification procedure if unauthorized disclosure occurs

#### Security Rule

**Administrative Safeguards:**
- Information security officer (ISO) designated with responsibility
- Security risk analysis performed annually
- Workforce security: authorization, access controls, supervision
- Information access management: minimum necessary basis
- Security awareness and training (annual for all staff)
- Security incident procedures and response plan
- Business continuity and disaster recovery planning

**Physical Safeguards:**
- Facility access controls: ID badges, visitor logs, secure rooms
- Workstation use and configuration: policy and monitoring
- Workstation security: screen privacy filters, locked screens
- Media controls: secure disposal of hardware and documents

**Technical Safeguards:**
- Access controls: unique user IDs, emergency access procedures, automatic logoff
- Encryption at rest: AES-256 for stored data
- Encryption in transit: TLS 1.2+ for all data transmission
- Audit controls: logging and monitoring of system access
- Integrity controls: checksums and hashing to detect unauthorized modification
- Transmission security: secure protocols for all data exchange

**Business Associate Agreements (BAAs):**
- Required for all vendors processing PHI
- BAAs include security requirements, breach notification, and liability
- Subcontractor BAAs required for vendors' vendors
- Annual vendor security assessments

---

### NCQA Credentialing Standards

**Standard UM-3: Credentialing**

**Initial Credentialing Requirements:**
- Credential verification completed before provider participation
- Primary source verification for all required credentials:
  1. Current, unrestricted medical license
  2. DEA registration (if prescribing)
  3. Board certification verification (specialty-dependent)
  4. Malpractice insurance verification
  5. Absence of adverse actions (exclusions, sanctions, terminations)
  6. Facility privileges verification (if applicable)
  7. Reference checks or peer evaluations

**Documentation Requirements:**
- Credentialing file maintained with all verification documents
- Credentialing decision documented with justification
- Appeal procedures documented if provider challenges decision
- Files retained for 10 years minimum

**Re-credentialing Cycle:**
- Maximum 3-year interval
- Triggered by policy date or adverse action report
- Verification of all elements repeated
- Documentation maintained same as initial credentialing

**Monitoring Activities:**
- Ongoing monitoring for adverse actions/disciplinary reports
- Credentialing database queried monthly for exclusions
- OIG Exclusions List checked monthly
- CMS adverse action databases monitored quarterly

**Compliance Metrics:**
- ≥95% of providers re-credentialed within 3-year cycle
- Zero lapses in credential coverage for active providers
- 100% of initial credentialing completed before activation
- 100% of adverse actions acted upon within 30 days

---

### State Medical Board Regulations

**Variation by State:**
- Each state medical board has specific credentialing requirements
- Network must comply with most stringent state requirement
- Primary license state determines baseline requirements
- Multi-state providers subject to all applicable state rules

**Key Requirements (varies by state):**
- License verification and status confirmation
- Disciplinary history and sanctions verification
- Scope of practice and restrictions
- Continuing education requirements
- Controlled substance limitations
- Malpractice history disclosure

**Implementation:**
- Regulatory database maintained with state-specific rules
- License verification integrated into credentialing workflow
- Quarterly monitoring of state medical board reports
- Compliance documentation maintained per state requirements

---

## Compliance Monitoring and Auditing

### Exclusions Screening

**Applicable Lists:**
- **OIG Exclusions List** – Excluded providers and suppliers (CMS)
- **EPLS (Excluded Parties List System)** – Federal excluded parties
- **SAM.gov** – System for Award Management
- **State Medicaid Exclusion Lists** – State-specific exclusions
- **GSA Exclusions** – General Services Administration

**Screening Frequency:**
- At initial credentialing (before activation)
- Monthly ongoing monitoring
- Upon adverse action report
- At re-credentialing (3-year cycle)

**Non-Compliance Response:**
- Immediate provider suspension if exclusion discovered
- Investigation and documentation
- Notification to network leadership
- Potential network termination
- Audit trail of discovery and actions

### Compliance Audits

**Annual Internal Audits:**
- Sample-based audit of credentialing files (minimum 30 files)
- Verification of all required documentation
- Compliance with NCQA standards
- Identification of gaps and remediation

**External Audit:**
- Third-party auditor review every 3 years (NCQA or equivalent)
- Comprehensive assessment against standards
- Rating and findings communicated to network
- Corrective action plan required if deficiencies found

**Audit Findings:**
- Documentation of all findings and corrective actions
- Root cause analysis performed
- Preventive measures implemented
- Follow-up audit to verify remediation

### Data Breach Notification

**Breach Definition:**
- Unauthorized acquisition, access, use, or disclosure of PHI
- Loss of confidentiality, integrity, or availability

**Breach Assessment:**
- Evaluation of breach scope and risk
- Determination if breach requires notification
- Risk factors: type of data, unauthorized party, misuse, mitigation

**Notification Requirements (if breach confirmed):**
- Individual notification within 60 calendar days
- Media notification if >500 residents affected
- HHS notification
- Documentation of breach and notification

**Prevention Measures:**
- Encryption of all PHI
- Access controls limiting exposure
- Audit logging and monitoring
- Vendor security assessments
- Incident response procedures

---

## Data Protection and Privacy Controls

### Data Classification

**Tier 1 (Confidential):** NPI, credentials, credentialing decisions, malpractice history
- Restricted access (credentialing and operations staff only)
- Encrypted at rest and in transit
- Audit logging of all access
- No external disclosure without authorization

**Tier 2 (Internal):** Name, address, phone, specialty, network status
- Internal systems access
- Encrypted in transit
- Audit logging
- Limited external disclosure (members, facilities)

**Tier 3 (Public):** Provider name, specialty, location, accepting patients status
- Public member directory
- No encryption requirement
- Public access
- Regulatory directory publication

### Access Controls

**Role-Based Access Control (RBAC):**
- **Credentialing Specialist:** Full access to credentialing files and credentials
- **Operations Staff:** Read-only access to provider directory
- **Data Analyst:** Query-only access to non-sensitive fields
- **Executive:** Summary dashboards and metrics
- **IT Administrator:** System-level access (log access, audit changes)

**Principle of Least Privilege:**
- Users granted minimum access necessary for role
- Access reviewed quarterly; revoked when role changes
- Termination process immediately revokes access
- Emergency access procedures documented and audited

### Data Minimization

**Collection:**
- Collect only data necessary for credentialing and network operations
- Forms and portals capture required fields only
- External data sourcing limited to verification needs

**Use & Sharing:**
- Provider data used only for stated purposes (credentialing, claims processing, directory)
- Sharing with facilities limited to necessary provider information
- Syndication to member portals includes only public data
- Third-party access requires BAAs and specific authorization

**Retention & Disposal:**
- Active provider records maintained indefinitely
- Credentialing files retained 10 years
- Other records retained per compliance requirements
- Secure destruction: shredding, secure deletion, encryption key destruction

---

## Regulatory Compliance Checklist

| Requirement | Owner | Frequency | Evidence |
|---|---|---|---|
| HIPAA Privacy Notice | Compliance | Annual | Documented notice; provider acknowledgment |
| HIPAA Security Training | HR | Annual | Training completion records |
| Privacy Impact Assessment | Compliance | Per new process | Documentation on file |
| Risk Analysis | IT | Annual | Risk assessment report; remediation plan |
| Exclusions Screening | Operations | Monthly | Screening reports; action logs |
| NCQA Credentialing Audit | Quality | Annual | Audit findings; corrective actions |
| External Audit | Quality | 3 years | Auditor report; certification |
| Breach Notification | Compliance | On event | Notification records; investigation notes |
| Vendor BAA Review | Legal | Annual | BAA on file; vendor assessment |
| State Regulatory Review | Compliance | Annual | Regulatory requirements documentation |

---

## Compliance Governance

### Compliance Committee
- Meets monthly
- Members: Compliance Officer, Chief Medical Officer, IT Director, Operations Manager
- Reviews audit findings, adverse events, policy changes
- Escalates issues and approves remediation plans

### Policy Review Cycle
- Privacy Policy: Annual review
- Security Policy: Annual review
- Credentialing Policy: Every 3 years or per regulatory change
- Data Retention Policy: Annual review
- Breach Notification Policy: Annual review

### Training and Awareness
- Annual privacy and security training for all staff
- Role-specific training (credentialing, IT, operations)
- Quarterly compliance updates via email or webinar
- Incident response drills annually

---

## References

- [SOURCE: HIPAA] – Privacy Rule and Security Rule regulations
- [SOURCE: 45 CFR Parts 160, 162, 164] – HIPAA regulatory text
- [SOURCE: NCQA UM Standard 3] – Credentialing standards
- [SOURCE: OIG Exclusions List] – Excluded providers database
- [SOURCE: State Medical Boards] – State-specific regulations
- [SOURCE: CAQH CORE] – Credentialing operating rules
