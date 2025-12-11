# Data Quality & Governance

## Purpose
Define data quality principles, monitoring, and governance processes to ensure trust in network analytics and reports.

---

## Dimensions and Controls
**Accuracy**: Validate provider attributes (specialty, address, capacity).
**Completeness**: Ensure all locations and active providers are represented.
**Timeliness**: Data available per reporting cadence.
**Consistency**: Cross-system reconciliation (provider directory vs claims).

---

## Policies
**Provider Data Reconciliation**
- Owner: Data Engineer
- Description: Regular reconciliation between provider master and external sources (NPPES, CAQH).

**Report Approval Policy**
- Owner: Network Analytics Lead
- Description: Approval workflow before report publication, including data sign-off and business review.

---

## Notes
- Define monitoring thresholds and automated alerts for data anomalies.
- Use placeholders: `[SOURCE: Client Policy]`