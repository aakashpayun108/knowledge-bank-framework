# Data Sources

## Purpose
Identify internal and external data sources used to calculate and report Star measures and quality programs.

---

## Data Source Structure
For each data source, include:
- **Source Name**
- **Type**
- **Description**
- **Data Elements Provided**
- **Frequency of Updates**
- **Integration Method**
- **Compliance Considerations**
- **References**

---

### Example Sources
**Claims Data (Internal)**
- Type: Internal
- Description: Claims data for measure numerator/denominator calculations.
- Frequency: Daily/Batch
- Integration: ETL pipelines
- References: [SOURCE: Client Policy]

**EHR/Clinical Systems**
- Type: Internal/External
- Description: Clinical encounter data, lab results, vitals.
- Frequency: Near real-time
- Integration: APIs or scheduled extracts
- References: [SOURCE: HEDIS]

**CAHPS Survey Vendor**
- Type: External
- Description: Patient experience survey data used in select measures.
- Frequency: Periodic
- Integration: Vendor API or files
- References: [SOURCE: CAHPS]

**NCQA/HEDIS Specifications**
- Type: External (Standards)
- Description: Measure definitions and technical specifications.
- References: [SOURCE: HEDIS]

**CMS Submission Portal / Vendor**
- Type: External
- Description: Official channel for Star submissions and results.
- References: [SOURCE: CMS Star Ratings]
