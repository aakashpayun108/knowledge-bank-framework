# Validation and Conformance

## Purpose
Document validation checks and conformance tests for network metrics, reports, and ETL pipelines.

---

## Validation Examples
**Schema Validation**
- Ensure extracts conform to required schemas before loading.

**Range and Sanity Checks**
- Validate metric values fall within expected ranges (e.g., provider-to-pop ratio).

**Cross-System Reconciliation**
- Reconcile provider counts between directory and claims-derived service providers.

**Geospatial Accuracy Tests**
- Verify coordinates and drive-time outputs against known sample cases.

---

## Notes
- Automate validation where possible and maintain test harnesses for measure calculations and GIS routines.
- References: `[SOURCE: Client Policy]`