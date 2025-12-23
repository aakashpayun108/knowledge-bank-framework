# Risks and Mitigations

## Purpose
Identifies key risks in Provider Data Management and outlines mitigations, controls, and monitoring to reduce impact and likelihood.

---

## Risk Register

| Risk | Impact | Likelihood | Mitigation | Owner |
|------|--------|------------|------------|-------|
| License expiration not updated | High | Medium | 120/90/60/30-day alerts; monthly PSV; auto-suspend on expiration | Credentialing Lead |
| Directory inaccuracies (address/phone) | High | Medium | Quarterly audits; member feedback queue; USPS validation; SLA for updates | Data Steward |
| DEA status change not captured | High | Low | Quarterly DEA verification; prescriber alerts; suspend prescribing providers | Credentialing Lead |
| Duplicate provider records | Medium | Medium | Fuzzy matching on NPI/name; merge workflow; uniqueness constraints | Data Steward |
| Incomplete credentialing file | High | Low | NCQA checklist; automated completeness checks; audit sampling | Credentialing Lead |
| Unauthorized data access | High | Low | RBAC, MFA, quarterly access review, audit logs; HIPAA training | Compliance Officer |
| API integration failure (NPPES/NDH) | Medium | Medium | Health checks; retries; failover to manual; incident runbook | IT Operations |
| Data migration errors | High | Low | Test loads; reconciliation; backout plan; QA sign-off | IT Delivery |
| Adverse action not acted upon | High | Low | Daily monitoring feeds; compliance alerts; suspension workflow | Compliance Officer |
| SLA breach on urgent updates | High | Medium | Escalation paths; capacity buffers; on-call rotation; real-time alerts | Ops Manager |
| Reference data outdated (NUCC, state rules) | Medium | Medium | Annual NUCC refresh; quarterly rule review; change management | Data Steward |
| BAA/vendor lapse | High | Low | Vendor management calendar; annual reviews; legal checkpoints | Compliance Officer |

---

## Monitoring and Early Warning
- Real-time alerts: license/DEA expirations, NPI deactivations, critical validation failures
- Daily checks: validation exception rate, directory publication success
- Weekly checks: SLA adherence, duplicate candidates, adverse action queue
- Monthly checks: PECOS/OIG exclusion monitoring, access review exceptions
- Quarterly checks: NUCC taxonomy refresh, data quality trend review

---

## Mitigation Playbooks
- **License Expired:** Suspend provider status; notify provider; expedite renewal verification; remove from directory
- **Directory Error:** Re-run validation; correct source; republish; notify member services if high-impact
- **API Outage:** Switch to cached data; queue changes; manual verification for critical providers
- **Data Breach:** Activate incident response; contain; notify per HIPAA timelines; forensic review; corrective actions
- **Migration Failure:** Execute backout; restore from backup; RCA; re-run with fixes

---

## Residual Risks and Acceptance
- Some state boards have lagged updates; residual risk accepted with monthly PSV
- Provider self-attestation may be stale; mitigated via periodic audits
- External API downtime; mitigated with retry/backoff and manual fallback

---

## References
- [SOURCE: HIPAA Security Rule]
- [SOURCE: NCQA Standards]
- [SOURCE: CAQH CORE]
- [SOURCE: CMS Network Adequacy]
