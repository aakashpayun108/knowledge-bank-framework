# KPIs and Metrics

## Overview
Key Performance Indicators (KPIs) and Metrics provide quantitative measurement of Provider Data Management effectiveness, efficiency, quality, and compliance. These metrics drive continuous improvement and inform strategic decisions.

---

## Strategic KPIs

### Data Quality and Accuracy

**Average Data Quality Score**
- **Definition:** Overall quality score across all provider records
- **Calculation:** Mean of DataQualityScore field for all active providers
- **Target:** ≥85
- **Frequency:** Daily
- **Dashboard:** Executive, Operations
- **Action Threshold:** <80 triggers remediation review

**Primary Source Verification Rate**
- **Definition:** % of credentials verified against authoritative sources in current cycle
- **Calculation:** (Verified credentials / Total credentials) × 100
- **Target:** 100%
- **Frequency:** Quarterly
- **Breakdown:** By credential type (license, DEA, board cert, insurance)
- **Action:** <95% triggers spot audit

**Data Accuracy Rate**
- **Definition:** % of provider data matching primary source values
- **Calculation:** (Matching records / Sample size) × 100
- **Target:** ≥98%
- **Frequency:** Monthly (100-record sample)
- **Breakdown:** By data element (name, address, specialty, status)
- **Action:** <95% triggers root cause analysis

**Completeness Rate (by Tier)**
- **Definition:** % of required fields populated
- **Target:** Tier 1 = 100%; Tier 2 = ≥98%; Tier 3 = ≥90%
- **Frequency:** Daily
- **Breakdown:** By field; by provider segment
- **Action:** <95% for Tier 1 prevents publication

---

### Operational Efficiency

**Provider Onboarding Cycle Time**
- **Definition:** Average time from application receipt to directory publication
- **Calculation:** Average of (Publication Date - Application Date)
- **Target:** 10 business days
- **Breakdown:** By process stage (data entry, credentialing, publication)
- **Frequency:** Weekly
- **Action:** >15 days triggers process review

**Credentialing Decision Turnaround**
- **Definition:** Average time from credentialing file receipt to decision
- **Calculation:** Average of (Decision Date - File Receipt Date)
- **Target:** 5 business days
- **Frequency:** Weekly
- **Breakdown:** Approved vs. Denied; by specialist
- **Action:** >7 days triggers workload assessment

**Directory Publication SLA Compliance**
- **Definition:** % of publishes completed within SLA window
- **Calculation:** (On-time publishes / Total publishes) × 100
- **Target:** ≥99%
- **Frequency:** Daily
- **SLA:** Same-day publish for approved changes
- **Action:** <95% triggers technical investigation

**Remediation Time**
- **Definition:** Average time from data issue identification to resolution
- **Calculation:** Average of (Resolution Date - Detection Date)
- **Target:** 3 business days
- **Frequency:** Weekly
- **Breakdown:** By issue type (accuracy, completeness, validation)
- **Action:** >5 days triggers process bottleneck review

---

### Compliance and Risk

**NCQA Credentialing Compliance Rate**
- **Definition:** % of providers with current credentialing per NCQA UM Standard 3
- **Calculation:** (Current credentialing files / Active providers) × 100
- **Target:** ≥95% (≥90% within 30 days of due date)
- **Frequency:** Monthly
- **Breakdown:** Initial vs. re-credentialing; by facility
- **Action:** <90% triggers escalation

**Re-Credentialing Currency Rate**
- **Definition:** % of providers current on re-credentialing (within 3-year cycle)
- **Calculation:** (Current providers / Total active providers) × 100
- **Target:** 100% (no lapsed cycles)
- **Frequency:** Monthly
- **Breakdown:** By provider segment; by due date window
- **Action:** Any lapses trigger immediate remediation

**Credential Expiration Prevention Rate**
- **Definition:** % of credentials renewed before expiration
- **Calculation:** (Pre-expiration renewals / Total expiring) × 100
- **Target:** ≥98%
- **Frequency:** Monthly
- **Breakdown:** By credential type
- **Action:** <95% triggers process improvement initiative

**Exclusion Screening Pass Rate**
- **Definition:** % of providers passing OIG, state, and federal exclusion screening
- **Calculation:** (Non-excluded providers / Total screened) × 100
- **Target:** 100% (any exclusions = immediate suspension)
- **Frequency:** Monthly (ongoing monitoring)
- **Breakdown:** By exclusion list
- **Action:** Any non-pass triggers immediate action

**Compliance Audit Findings**
- **Definition:** Number of compliance findings and severity
- **Tracking:** Critical, High, Medium, Low
- **Target:** Zero Critical; <5 High per year
- **Frequency:** Annual audit (monthly KPI tracking)
- **Action:** Any Critical findings require immediate correction

---

### Member and Provider Experience

**Member Directory Accuracy**
- **Definition:** % of providers in member portal with accurate, current data
- **Calculation:** (Accurate records in portal / Total published records) × 100
- **Target:** ≥98%
- **Frequency:** Monthly (sample validation)
- **Breakdown:** By data element
- **Action:** <95% triggers syndication investigation

**Provider Onboarding Satisfaction**
- **Definition:** Provider satisfaction with onboarding process
- **Measurement:** Survey of onboarded providers (NPS or Likert scale)
- **Target:** ≥80% satisfied
- **Frequency:** Quarterly
- **Action:** <70% triggers process review

**Provider Support Request Response Time**
- **Definition:** Average time to respond to provider data update requests
- **Calculation:** Average of (Response Date - Request Date)
- **Target:** 24 hours
- **Frequency:** Weekly
- **Action:** >48 hours triggers staffing review

**Provider Data Correction Request Accuracy**
- **Definition:** % of provider-requested corrections correctly implemented
- **Calculation:** (Correctly applied / Total requests) × 100
- **Target:** 99%
- **Frequency:** Monthly
- **Action:** <95% triggers quality review

---

### Business Impact

**Network Growth Metrics**
- **Definition:** New provider additions supporting network growth
- **Metrics:**
  - New providers onboarded (monthly)
  - Onboarded vs. plan (%)
  - Credential approval rate (%)
  - Network terminations (monthly)
- **Target:** Plan-to-actual ≥95% for onboarding; <2% termination rate
- **Frequency:** Monthly

**Provider Directory Coverage**
- **Definition:** % of network providers in published directory
- **Calculation:** (Published providers / Active contracted) × 100
- **Target:** ≥99%
- **Frequency:** Daily
- **Action:** <95% triggers missing provider investigation

**Claims Processing Enablement**
- **Definition:** % of provider data errors causing claims rejects
- **Calculation:** (Claims rejected for provider data issues / Total claims) × 100
- **Target:** <0.5%
- **Frequency:** Weekly
- **Action:** >1% triggers data quality investigation

**Audit and Legal Expense Reduction**
- **Definition:** Reduction in audit findings and legal disputes due to data issues
- **Tracking:** Number of audit findings; number of legal disputes related to credentialing
- **Target:** Zero critical findings; <2 disputes per year
- **Frequency:** Annual
- **Action:** Any critical finding requires remediation

---

## Operational Metrics

### Workload and Capacity

**Provider Data Entry Volume**
- **Definition:** Number of new provider applications processed
- **Tracking:** Daily volume; weekly total
- **Target:** Based on network growth plan
- **Breakdown:** By source (portal, paper, direct)

**Credentialing Workload**
- **Definition:** Number of credentialing files in progress
- **Tracking:** Daily; by status (not started, in progress, pending review, completed)
- **Target:** Average processing time <5 days
- **Breakdown:** By specialist; by provider type

**Data Quality Issue Queue**
- **Definition:** Number of records with outstanding data quality issues
- **Tracking:** Daily; by priority and issue type
- **Target:** <1% of active provider base
- **Breakdown:** By severity (critical, high, medium, low)

**Staffing Utilization**
- **Definition:** FTE productivity and capacity
- **Metrics:**
  - Providers processed per FTE
  - Credentialing decisions per FTE
  - Issues resolved per FTE
- **Target:** Based on historical benchmarks
- **Action:** >20% variance from baseline triggers review

---

### System and Data Quality

**System Uptime**
- **Definition:** % of time provider data systems available
- **Calculation:** (Uptime hours / Total hours) × 100
- **Target:** 99.5% (4 hours downtime per month maximum)
- **Frequency:** Real-time monitoring; monthly reporting
- **Action:** <99% triggers incident response

**Data Synchronization Success Rate**
- **Definition:** % of successful integrations with external systems
- **Calculation:** (Successful syncs / Total sync attempts) × 100
- **Target:** 99.5%
- **Frequency:** Daily (after each sync cycle)
- **Breakdown:** By system (NPPES, state boards, claims, portal)
- **Action:** <95% triggers integration investigation

**Data Validation Pass Rate**
- **Definition:** % of records passing all validation checks
- **Calculation:** (Valid records / Total records) × 100
- **Target:** ≥99%
- **Frequency:** Daily
- **Breakdown:** By validation type (structural, referential, business rule)
- **Action:** <97% triggers rules engine review

**Duplicate Record Detection Rate**
- **Definition:** Number of duplicate records identified and merged
- **Tracking:** Monthly; by cause (data entry error, system import)
- **Target:** <0.5% of new records
- **Frequency:** Monthly
- **Action:** >1% triggers process improvement

---

### External Data Quality

**NPPES Data Match Rate**
- **Definition:** % of provider records matching NPPES data
- **Calculation:** (Matching records / Queried records) × 100
- **Target:** ≥98%
- **Frequency:** Weekly
- **Breakdown:** By data element (name, address, specialty)
- **Action:** <95% triggers investigation

**State Board License Verification Rate**
- **Definition:** % of licenses successfully verified through state boards
- **Calculation:** (Verified / Attempted) × 100
- **Target:** 100%
- **Frequency:** Quarterly
- **Action:** <99% triggers board-specific investigation

**External Data Latency**
- **Definition:** Time from external source change to internal update
- **Tracking:** Average days to detect and update changes
- **Target:** <30 days for quarterly sources; <7 days for primary changes
- **Frequency:** Monthly
- **Action:** >60 days triggers data refresh initiative

---

## Executive Dashboard Summary

| KPI | Target | Current | Status | Trend |
|---|---|---|---|---|
| Data Quality Score | ≥85 | 87.3 | ✓ | ↑ |
| Verification Rate | 100% | 99.8% | ✓ | → |
| Accuracy Rate | ≥98% | 97.5% | ⚠ | ↓ |
| Onboarding Cycle | 10 days | 11.2 days | ⚠ | ↑ |
| Credentialing Decision | 5 days | 4.8 days | ✓ | ↑ |
| NCQA Compliance | ≥95% | 97.2% | ✓ | → |
| Member Directory | ≥98% | 98.7% | ✓ | ↑ |
| Exclusion Pass Rate | 100% | 100% | ✓ | → |
| System Uptime | 99.5% | 99.8% | ✓ | → |

---

## KPI Monitoring and Reporting

### Reporting Frequency
- **Real-Time:** System uptime, publication SLA, exclusion screening
- **Daily:** Data quality score, validation pass rate, remediation queue
- **Weekly:** Onboarding cycle, credentialing turnaround, workload volume
- **Monthly:** Accuracy audit, compliance metrics, expense tracking
- **Quarterly:** Satisfaction surveys, external data quality, trend analysis
- **Annually:** NCQA audit findings, cost per onboarded provider, ROI

### Escalation Triggers
- **Critical:** Any metric <80% of target → Immediate escalation
- **High:** Any metric 80-90% of target → Daily monitoring
- **Medium:** Any metric 90-95% of target → Weekly review
- **Low:** Any metric >95% of target → Monthly review

---

## References

- [SOURCE: NCQA] – Credentialing metric standards
- [SOURCE: HEALTHCARE OPERATIONS] – Industry benchmarking data
- [SOURCE: BALANCED SCORECARD] – KPI framework methodology
