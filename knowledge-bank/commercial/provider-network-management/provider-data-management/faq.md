# FAQ

## Purpose
Answers common questions about Provider Data Management operations, processes, and compliance expectations.

---

### Q1: What is the authoritative source for provider data?
The Provider Management System (PMS) is the single source of truth for provider demographics, status, and locations. Credentialing System is authoritative for credential status and PSV evidence.

### Q2: How often must credentialing be repeated?
Every 36 months per [SOURCE: NCQA Standards]; also triggered immediately upon adverse action or significant credential change.

### Q3: What triggers an urgent update (2-hour SLA)?
License status change, DEA suspension/expiration for prescribers, provider termination, or critical directory corrections impacting member safety or access.

### Q4: When are providers published to the directory?
After initial credentialing approval and Active network status with at least one active location. Suspended/Terminated providers are removed within 24 hours.

### Q5: Which data elements are required for publication?
Tier 1 and Tier 2 fields: NPI, name, specialty, license number/state, status, primary location address/phone, languages, accessibility flags. Sensitive data (DOB, SSN) is never published.

### Q6: How are provider updates submitted?
Via provider portal or service desk. Requests are logged, validated for completeness and authority, PSV performed if required, then published per SLA.

### Q7: How is NPI validated?
NPI is validated against NPPES weekly and during onboarding; invalid or deactivated NPIs block activation and trigger provider outreach.

### Q8: How are adverse actions handled?
Adverse action reports trigger investigation, Medical Director review, possible suspension/termination, regulatory reporting (state boards, CMS/OIG as required), and documentation in credentialing file.

### Q9: What are the main KPIs tracked?
Directory accuracy (≥95%), Tier 1 accuracy (≥98%), routine update cycle time (≤5 days), urgent update cycle time (≤2 hours), credentialing turnaround (≤45 days), re-credentialing on-time rate (≥95%).

### Q10: How is data security enforced?
RBAC with least privilege, MFA, encryption in transit (TLS 1.2+) and at rest (AES-256), audit logging (6-year retention), BAAs with vendors, quarterly access reviews.

### Q11: What evidence must be retained for credentialing?
PSV evidence (license, DEA, board), background check results, Medical Director decision, attestation forms, and audit logs—retained for 10 years per [SOURCE: NCQA Standards].

### Q12: How are duplicates prevented?
NPI uniqueness enforced; fuzzy matching on name + DOB + address; manual review queue; merge workflow with full audit trail.

### Q13: Which standards apply to APIs?
FHIR R4 preferred for external interoperability; internal REST uses OAuth 2.0; data minimization enforced; audit logging required for all calls.

### Q14: What happens if a provider misses re-credentialing?
Escalation at T-30; if not completed by due date, provider is suspended and removed from directory/claims until completion.

### Q15: How do we handle member complaints about directory inaccuracies?
Log complaint, verify against PMS, correct at source, republish directory, confirm resolution with member-facing team; track complaints as a KPI.

---

## References
- [SOURCE: NCQA Standards]
- [SOURCE: HIPAA Privacy Rule]
- [SOURCE: HIPAA Security Rule]
- [SOURCE: CAQH CORE]
- [SOURCE: CMS Network Adequacy]
