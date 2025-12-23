# KPIs and Metrics

## Purpose
Defines key performance indicators to measure the effectiveness, quality, timeliness, and compliance of Provider Data Management.

---

## KPI Catalog

| KPI | Target | Frequency | Owner | Notes |
|-----|--------|-----------|-------|-------|
| Data Accuracy (Tier 1) | ≥98% | Monthly | Data Steward | License, NPI, status, specialty |
| Directory Accuracy | ≥95% | Monthly | Data Steward | Per [SOURCE: NCQA Standards] |
| Update Cycle Time (Routine) | ≤5 business days | Weekly | Ops Manager | From request to publish |
| Urgent Update Cycle Time | ≤2 hours | Weekly | Ops Manager | License/DEA status changes |
| Credentialing Turnaround | ≤45 days | Monthly | Credentialing Lead | Initial and re-credentialing |
| Re-Credentialing On-Time Rate | ≥95% | Monthly | Credentialing Lead | 36-month cycle adherence |
| PSV Completion Rate | 100% | Monthly | Credentialing Lead | License/DEA/board |
| SLA Adherence | ≥95% | Weekly | Ops Manager | All defined SLAs |
| Data Completeness (Tier 2) | ≥98% | Monthly | Data Steward | Address/phone/facility |
| Duplicate Rate | <0.5% | Monthly | Data Steward | Fuzzy match on name+NPI |
| Incident Rate (Data Errors) | <2 per month | Monthly | Ops Manager | Member/provider-facing defects |
| Member Directory Complaints | <5 per month | Monthly | Provider Relations | Accuracy-related complaints |
| Automation Coverage | ≥80% validations | Quarterly | IT Lead | % rules automated |

---

## Monitoring and Reporting
- **Dashboards:** Daily operational dashboard (accuracy, exceptions, SLA breach alerts)
- **Reports:** Weekly operations report; monthly executive summary; quarterly compliance report
- **Drill-down:** Exception list by rule, provider, and source system
- **Alerts:** Real-time alerts for critical failures (license expired, DEA revoked, NPI inactive)

---

## Data Quality Scoring
Overall Data Quality Score = (Accuracy + Completeness + Consistency) / 3
- **Accuracy:** Records passing validation / total
- **Completeness:** Required fields populated / total required fields
- **Consistency:** Cross-system matches / total

Grading: 95-100 Excellent; 90-94 Good; 80-89 Acceptable; 70-79 Poor; <70 Critical

---

## SLA Tracking
- **Routine Updates:** 5 business days; breach escalates to Provider Relations Manager
- **Urgent Compliance Updates:** 2 hours; breach escalates to Compliance Officer
- **Credentialing Turnaround:** 45 days; breach escalates to Credentialing Director
- **Re-Credentialing:** 90-day window; breach triggers suspension review

---

## Benchmarking
- Align with [SOURCE: NCQA Standards] for credentialing timelines
- Compare directory accuracy to CMS/NCQA thresholds (≥95%)
- Monitor error trends against previous quarter; target 10% reduction QoQ

---

## Continuous Improvement
- Quarterly KPI review; adjust targets based on performance and risk appetite
- Root cause analysis for recurring exceptions; implement corrective actions
- Increase automation coverage to reduce manual errors

---

## References
- [SOURCE: NCQA Standards]
- [SOURCE: HIPAA]
- [SOURCE: CAQH CORE]
