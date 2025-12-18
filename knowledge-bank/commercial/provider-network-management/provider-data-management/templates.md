# Templates and Checklists

## Overview
This section provides operational templates, checklists, and tools to standardize Provider Data Management processes and ensure consistent execution across the organization.

---

## Provider Onboarding Checklist

**Provider Name:** _________________ **NPI:** _________________ **Date:** _________

### Application Intake Phase
- [ ] Application received and logged in system
- [ ] Completeness check performed (all required fields present)
- [ ] Duplicate check performed (no existing NPI match)
- [ ] Initial data entry completed in provider management system
- [ ] Application assigned to credentialing specialist
- [ ] Provider contacted if information incomplete

**Completeness Check Findings:**
- [ ] Complete – proceed to credentialing
- [ ] Incomplete – returned to provider on _________ (date)
- [ ] Issues/Notes: _________________________________________________________________

---

### Primary Source Verification Phase

**Credentialing Specialist:** _________________ **Start Date:** _________

#### Medical License Verification
- [ ] License number obtained: ________________
- [ ] State medical board accessed
- [ ] License status verified: ☐ Active ☐ Expired ☐ Suspended ☐ Other: _________
- [ ] License issue date: _________ Expiration date: _________
- [ ] Disciplinary actions/sanctions: ☐ None ☐ Yes – Details: ______________
- [ ] Verification source: ☐ State board ☐ CAQH ☐ Primary Source
- [ ] Verification date: _________ Verified by: _________________________

#### DEA Registration (if Prescribing)
- [ ] DEA number obtained: ________________
- [ ] DEA registration status verified: ☐ Active ☐ Expired ☐ Inactive
- [ ] DEA issue date: _________ Expiration date: _________
- [ ] Verification source: ☐ DEA database ☐ Subscription service
- [ ] Verification date: _________ Verified by: _________________________

#### Board Certification (if claimed)
- [ ] Board name: _________________ Specialty: _________________________
- [ ] Certification number: ________________
- [ ] Certification status: ☐ Current ☐ Expired ☐ In Maintenance
- [ ] Certification issue date: _________ Expiration date: _________
- [ ] Verification source: ☐ Board website ☐ FCVS ☐ ABMS
- [ ] Verification date: _________ Verified by: _________________________

#### Malpractice Insurance Verification
- [ ] Insurance carrier: _________________ Policy number: _________________
- [ ] Coverage amount: $_________________ Required minimum: $_________________
- [ ] Policy expiration date: _________
- [ ] Verification letter received: ☐ Yes ☐ No
- [ ] Verification date: _________ Verified by: _________________________

#### Exclusion Screening
- [ ] OIG Exclusions List checked: ☐ Pass ☐ Excluded – STOP/Suspend
- [ ] EPLS (SAM.gov) checked: ☐ Pass ☐ Excluded – STOP/Suspend
- [ ] State Medicaid Exclusion List checked: ☐ Pass ☐ Excluded – STOP/Suspend
- [ ] Screening date: _________ Screened by: _________________________

#### Facility Privileges Verification (if applicable)
- [ ] Facility name: _________________________________________________________________
- [ ] Privileges status verified: ☐ Current ☐ Pending ☐ Restricted ☐ None
- [ ] Verification source: ☐ Facility credentialing ☐ CAQH ☐ Direct contact
- [ ] Verification date: _________ Verified by: _________________________

### Credentialing Decision Phase

**Primary Recommendation:** ☐ Approve ☐ Deny ☐ Defer

**Credentialing Decision Summary:**
All required credentials verified and current. Provider meets network participation requirements.

**Decision Rationale:** ________________________________________________________________
_______________________________________________________________________________________

**Credentialing Decision:** ☐ Approved ☐ Denied ☐ Deferred

**Decision Made By:** _________________________ **Date:** _________ **Signature:** __________

**Appeal Process Communicated:** ☐ Yes ☐ No **Date:** _________

---

### Directory Publication Phase

**Pre-Publication Checklist:**
- [ ] All Tier 1 data fields complete and accurate
- [ ] Data quality score calculated: _________ (target: ≥80)
- [ ] FHIR conformance validated
- [ ] No outstanding compliance flags
- [ ] Credentialing status = Approved
- [ ] Recent primary source verification (within tolerance)
- [ ] Address USPS verified
- [ ] Ready for publication: ☐ Yes ☐ No

**Published By:** _________________________ **Date:** _________

---

## Credential Expiration Tracking Template

**Provider:** _________________ **NPI:** _________

| Credential | Issue Date | Expiration Date | Alert Sent | Renewed Date | Status |
|---|---|---|---|---|---|
| License | | | ☐ 90 days ☐ 60 days ☐ 30 days | | |
| DEA | | | ☐ 90 days ☐ 60 days ☐ 30 days | | |
| Board Cert | | | ☐ 90 days ☐ 60 days ☐ 30 days | | |
| Malpractice | | | ☐ 90 days ☐ 60 days ☐ 30 days | | |

**Renewal Actions:**
- [ ] Alert sent to provider on: _________ (90 days before expiration)
- [ ] Follow-up sent on: _________ (60 days before expiration)
- [ ] Final reminder sent on: _________ (30 days before expiration)
- [ ] Renewal documentation received on: _________ 
- [ ] Re-verification completed on: _________ 
- [ ] Status updated in system on: _________
- [ ] Expiration lapse prevented: ☐ Yes ☐ No

**Action if Expired Without Renewal:**
- [ ] Provider suspended on: _________ 
- [ ] Reason: ______________________________________________________________________
- [ ] Reinstatement date: _________ 

---

## Data Quality Issue Remediation Template

**Issue ID:** _________________ **Date Identified:** _________

**Issue Description:**
__________________________________________________________________
__________________________________________________________________

**Data Elements Affected:** ________________________________________

**Number of Records Affected:** _________

**Severity:** ☐ Critical ☐ High ☐ Medium ☐ Low

**Root Cause Analysis:**

**Root Cause:** _____________________________________________________________________

**Why It Occurred:** ________________________________________________________________

**Process/System Deficiency:** ______________________________________________________

**Preventive Measure:** ______________________________________________________________

**Remediation Plan:**

| Action | Owner | Target Date | Status |
|---|---|---|---|
| | | | |
| | | | |

**Remediation Execution:**

- [ ] Affected records identified (count: ________)
- [ ] Correction method: ☐ Manual update ☐ Batch correction ☐ System fix
- [ ] Corrections applied on: _________ 
- [ ] Re-validation completed on: _________ 
- [ ] All records corrected: ☐ Yes ☐ No (if no, explain): _______________________
- [ ] Data quality score verified: Before _________ After _________

**Closure:**

- [ ] Issue resolved
- [ ] Root cause eliminated
- [ ] Preventive measure implemented
- [ ] Closed by: _________________________ **Date:** _________

---

## Re-credentialing Cycle Planning Template

**Re-credentialing Cycle:** ☐ Year 1 ☐ Year 2 ☐ Year 3

**Cycle Start Date:** _________ **Target Completion Date:** _________

**Providers in Cycle:** 
- Total providers due: _________
- Criteria: All providers with last credentialing date before: _________

**Communication Plan:**
- [ ] Initial notification sent on: _________ (90 days before deadline)
- [ ] Reminder notification sent on: _________ (30 days before deadline)
- [ ] Final notification sent on: _________ (7 days before deadline)

**Verification Plan:**
- [ ] License verification scope: ☐ All ☐ Sampled (%) ________
- [ ] DEA verification scope: ☐ All ☐ Sampled (%)
- [ ] Board cert verification scope: ☐ All ☐ Sampled (%)
- [ ] Insurance verification scope: ☐ All ☐ Sampled (%)

**Tracking & Reporting:**
- [ ] Tracking spreadsheet created and maintained
- [ ] Weekly status report prepared (due: _________ )
- [ ] Escalation process defined for non-respondents
- [ ] Documentation archival plan defined

**Cycle Completion:**
- [ ] All verifications completed: _________
- [ ] All providers re-credentialed or suspended: _________
- [ ] 10-year file retention verified: _________
- [ ] Next cycle scheduled for: _________

---

## Compliance Audit Checklist (Internal)

**Audit Date:** _________ **Auditor:** _________________ **Files Reviewed:** _________

### NCQA UM Standard 3 Compliance Review

**Initial Credentialing Elements:** (for initial credentialing files)

- [ ] Current, unrestricted medical license
- [ ] DEA registration (if applicable)
- [ ] Board certification verification (if claimed)
- [ ] Malpractice insurance verification
- [ ] Absence of adverse actions
- [ ] Facility privileges (if applicable)
- [ ] Credentialing decision documented

**Re-credentialing Elements:** (for re-credentialing files)

- [ ] All initial elements re-verified
- [ ] Re-credentialing cycle ≤3 years
- [ ] Provider response to re-credentialing request
- [ ] Credential updates documented
- [ ] Decision documented

**Documentation Requirements:**

- [ ] Credentialing file complete and organized
- [ ] All verification documents attached
- [ ] Decision rationale documented
- [ ] Appeal process documented (if applicable)
- [ ] 10-year retention verified

### Audit Findings:

**Pass Items:** ✓ (No issues found)
__________________________________________________________________

**Fail Items:** ✗ (Deficiencies found)
__________________________________________________________________

**Recommendations for Improvement:**
__________________________________________________________________
__________________________________________________________________

**Overall Compliance Assessment:** ☐ Compliant ☐ Non-Compliant

**Corrective Action Required:** ☐ Yes ☐ No

If yes, describe: __________________________________________________________________

**Audit Sign-Off:**

- [ ] Findings communicated to provider/file owner
- [ ] Corrective action plan (if required) acknowledged
- [ ] Follow-up audit scheduled (if required): _________
- [ ] Audit closed by: _________________________ **Date:** _________

---

## Provider Status Change Log Template

**Provider:** _________________ **NPI:** _________________ **Provider ID:** _________

| Date | Previous Status | New Status | Reason | Approved By | Authorization | Effective Date |
|---|---|---|---|---|---|---|
| | | | | | | |
| | | | | | | |
| | | | | | | |

**Status Definitions:**
- Active: Provider in good standing, eligible for claims processing and member access
- Inactive: Provider not actively participating; historical data maintained
- Suspended: Temporary suspension pending investigation or credential renewal
- Terminated: Provider left network; data archived
- Pending: New provider not yet activated

---

## References

- [SOURCE: NCQA Credentialing Standards]
- [SOURCE: Internal Process Documentation]
- [SOURCE: Compliance Training Materials]
