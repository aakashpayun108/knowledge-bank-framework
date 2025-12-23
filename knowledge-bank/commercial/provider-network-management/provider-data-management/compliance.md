# Compliance

## Overview
This section documents privacy, security, and regulatory compliance requirements governing Provider Data Management operations.

---

## Regulatory Framework

### HIPAA Privacy Rule
**Applicability:** Provider information (not technically PHI, but must be protected)

**Requirements:**
- Written privacy policies and procedures
- Limited use and disclosure of provider data
- Provider access rights to their own records
- Accounting of disclosures (for sensitive uses)
- Business Associate Agreements (BAAs) with all vendors

**Implementation:**
- Access controls limited to need-to-know basis
- Provider relations staff: Full access
- Claims staff: Limited to essential identifiers (NPI, name)
- Public directory: Only published information
- Member portal: Active providers only; no sensitive data

**Prohibited Disclosures:**
- Provider phone numbers to members (except provider's own office)
- SSN, DOB to any external party without authorization
- Credentialing details beyond published credential status
- Adverse action details (except as required by law)

**Required Disclosures:**
- State medical board regulatory actions (mandatory reporting)
- CMS adverse action reporting (PECOS/OIG exclusions)
- Law enforcement requests (warrant required)
- Regulatory audit and inspection

---

### HIPAA Security Rule
**Applicability:** Protection of provider data in systems and transmissions

**Administrative Safeguards:**
- Information security program with designated security officer
- Risk assessments (annual minimum)
- Workforce security policies (access, role definitions, termination procedures)
- Sanctions/discipline for security violations
- Employee security awareness and training (annual)

**Physical Safeguards:**
- Facility access controls (badge access, visitor logs)
- Workstation use policies (locked when unattended)
- Workstation security (screen privacy, device encryption)
- Device and media controls (destruction of decommissioned equipment)

**Technical Safeguards:**
- Access controls: Unique user IDs, emergency access procedures, role-based access
- Encryption: AES-256 at rest; TLS 1.2+ in transit; VPN for remote access
- Audit controls: Comprehensive audit logs (6-year retention minimum)
- Integrity verification: Data integrity checks, transmission security

**Breach Notification:**
- Detection and investigation within 60 days
- Notification to affected providers within 60 days
- Notification to regulators and media (if >500 records)
- Documentation of breach assessment and remediation

---

### NCQA Standards
**Applicability:** Network adequacy, credentialing, and directory accuracy

**Credentialing Standards:**
- Initial credentialing completed within 60 days before network participation
- Primary source verification (PSV) of all credentials
- Re-credentialing maximum 36-month cycle
- Credentialing files maintained for 10 years
- Network Medical Director approval required
- Documented appeals process and due process rights
- Tracking of recredentialing timeline milestones

**Directory Standards:**
- Provider directory accuracy ≥95%
- Information currency: Updated within 30 days of change
- Accessible to members (multiple formats/languages)
- Includes all network providers
- Contact information verified (phone/address valid)
- Specialty and facility affiliation accurate
- Removal of terminated providers within 30 days

**Implementation:**
- Directory accuracy audits (quarterly)
- Member feedback mechanism and resolution tracking
- Auditable credentialing files with complete documentation
- Regular training on credentialing standards for staff

---

### CMS Network Adequacy
**Applicability:** Participation requirements for Medicare Advantage networks

**Requirements:**
- Adequate number and types of providers for member access
- Geographic distribution meeting time/distance standards
- Specialty availability (PCP, cardiology, OB/GYN, etc.)
- Accessible to members with disabilities
- Multi-language support in large communities

**PECOS (Provider Enrollment, Chains, and Ownership System):**
- All providers must be enrolled in PECOS
- Verify provider status monthly in PECOS
- OIG Exclusion List check required
- Monitor for enrollment status changes
- Document all verification attempts

**CMS Exclusion Monitoring:**
- Check against OIG List of Excluded Individuals/Entities (LEIE)
- List of Excluded Parties (SAM.gov)
- Terminated Medicare provider list
- Frequency: Monthly minimum

---

### State Medical Board Requirements
**Variations by State:**

**Licensing Requirements:**
- Current, active medical license required for network participation
- License verification from primary state (primary license state)
- Reciprocal state licenses (secondary states) validated
- Expired licenses result in immediate network termination

**Adverse Action Reporting:**
- Mandatory reporting of adverse actions to state board
- Suspension/revocation of license
- Disciplinary actions
- Malpractice settlements (state-specific requirements)
- Controlled substance violations

**Data Retention:**
- License verification documentation (minimum 7 years)
- Credentialing files (minimum 10 years, some states require longer)
- Adverse action records (indefinite)

---

## Data Minimization and Purpose Limitation

**Collected Data Categories:**

**Essential (Tier 1 - Must Collect):**
- NPI, name, license number, specialty
- Contact information (office phone, fax, email)
- Network status and contract dates

**Required (Tier 2 - Should Collect):**
- Demographics (age, gender, language, location)
- Board certification status
- Hospital privileges
- Practice location details

**Optional (Tier 3 - May Collect with Consent):**
- Photo/biography
- Clinical interests
- Special certifications
- Patient acceptance status

**Use Restrictions:**
- Network operations only (credentialing, directory, claims)
- No commercial use without explicit consent
- No data sharing with third parties without BAA
- Marketing use prohibited without provider consent
- Research use requires de-identification or consent

---

## Data Security Measures

### Technical Controls
- **Encryption:** AES-256 encryption for sensitive data at rest
- **TLS 1.2+:** All data transmissions encrypted
- **VPN:** Required for remote access to production systems
- **MFA:** Multi-factor authentication for all administrative access
- **API Security:** OAuth 2.0, API key rotation every 90 days
- **Firewalls:** Network segmentation; DMZ for external integrations
- **IDS/IPS:** Intrusion detection and prevention systems

### Administrative Controls
- **Access Control:** Role-based access control (RBAC)
- **User Management:** Unique user IDs, automatic account lockout, password policies
- **Audit Logging:** Comprehensive logging of all data access and modifications
- **Training:** Annual HIPAA training; quarterly security awareness
- **Incident Response:** Documented incident response plan; testing annually
- **Vendor Management:** BAA requirements; annual vendor audits

### Physical Controls
- **Facility Access:** Card-based access; visitor logs; video surveillance
- **Device Security:** Workstation locks; full-disk encryption; device management
- **Clean Desk:** Confidential documents secured; no PHI visible
- **Destruction:** Certified data destruction; documented equipment decommissioning

---

## Audit and Compliance Monitoring

### Internal Auditing
- **Frequency:** Quarterly internal audits
- **Scope:** Data quality, access controls, compliance adherence
- **Documentation:** Audit reports with findings and remediation
- **Follow-up:** Tracked remediation of identified issues

### External Audits
- **Annual:** SOC 2 Type II audit (security controls)
- **Periodic:** HIPAA compliance audit (HIPAA risk assessment firm)
- **Regulatory:** CMS network adequacy audits; state insurance commissioner audits
- **Accreditation:** NCQA accreditation audit (if applicable)

### Monitoring Controls
- **Daily:** Data quality metrics monitoring
- **Weekly:** Security event log review
- **Monthly:** PECOS enrollment status verification; Exclusion List check
- **Quarterly:** Credentialing compliance review; directory accuracy audit
- **Annually:** Risk assessment; access control review; BAA renewal

---

## Incident Response and Breach Notification

### Incident Response Plan
- **Detection:** System alerts, user reports, monitoring detection
- **Investigation:** Determine scope, affected data, cause
- **Containment:** Halt unauthorized access; preserve evidence
- **Documentation:** Complete incident record; timeline; findings
- **Notification:** Affected parties, regulators, law enforcement (if applicable)
- **Remediation:** Corrective actions; system hardening

### Breach Notification (HIPAA)
- **Timeline:** Affected parties notified within 60 days
- **Content:** Nature of breach, data affected, mitigation steps, contact info
- **Regulatory:** State attorney general (if >500 residents); HHS (always)
- **Media:** Press release if >500 residents affected

### Business Continuity
- **Backup:** Daily encrypted backups; tested recovery annually
- **Disaster Recovery:** RTO <4 hours; RPO <1 hour
- **Failover:** Automated failover to secondary data center
- **Testing:** Annual disaster recovery drill

---

## Third-Party Compliance

### Business Associate Agreements (BAAs)
**Required for:**
- Data hosting providers
- Claims processing vendors
- Directory publishing services
- Credentialing platforms (CAQH, Verify, etc.)
- Background screening services
- Specialty verification services

**Agreements Include:**
- Purpose and scope of use
- Security safeguards required
- Subcontractor requirements
- Audit and compliance rights
- Breach notification procedures
- Data return/destruction upon termination

### Vendor Management
- **Evaluation:** Security questionnaires; SOC 2 reports; references
- **Onboarding:** BAA execution; security configuration
- **Monitoring:** Annual compliance reviews; security updates
- **Offboarding:** Data return; contract termination; audit trail

---

## Regulatory Reporting

### CMS Adverse Action Reporting
**Report:** OIG Exclusion List submissions (if applicable)
- Timely reporting of terminations/restrictions
- Documentation: Effective date, reason for action
- PECOS updates reflecting exclusion status

### State Medical Board Reporting
**Mandatory Adverse Action Reports:**
- License suspension/revocation
- Malpractice settlements (state-dependent)
- Denial of network participation
- Timeline: Varies by state (typically 30-90 days)

### NCQA Reporting
**Accreditation Surveys:**
- Credentialing file review and verification
- Directory accuracy testing
- Member complaint follow-up
- Compliance documentation

---

## References

- [SOURCE: HIPAA Privacy Rule] – 45 CFR § 164.500 et seq.
- [SOURCE: HIPAA Security Rule] – 45 CFR § 164.300 et seq.
- [SOURCE: HIPAA Breach Notification] – 45 CFR § 164.400 et seq.
- [SOURCE: NCQA Standards] – UM Standard 3 (Credentialing)
- [SOURCE: CMS Network Adequacy] – Medicare Advantage network requirements
- [SOURCE: NCQA Directory Standards] – Provider directory accuracy requirements
- [SOURCE: OIG Exclusion List] – sam.gov LEIE database
- [SOURCE: State Medical Board Laws] – Jurisdiction-specific requirements
