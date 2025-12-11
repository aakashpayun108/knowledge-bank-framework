# Data Sources

## Purpose
List internal and external data sources required for Network analysis and reporting.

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
**Provider Master / Directory**
- Type: Internal
- Description: Consolidated provider records (locations, specialties, capacity).
- Data Elements: NPI, Practice addresses, specialties, panel size
- Frequency: Real-time / daily
- Integration: DB extracts / API
- References: [SOURCE: Client Policy]

**Claims Data**
- Type: Internal
- Description: Claims for utilization and performance measures.
- Frequency: Daily / batch
- Integration: ETL
- References: [SOURCE: Client Policy]

**Geospatial Data / GIS**
- Type: External
- Description: Road networks, drive-time calculations, census demographics.
- Frequency: Periodic updates
- Integration: GIS services / files
- References: [SOURCE: Census / GIS Vendor]

**Third-party Provider Data (NPPES, CAQH)**
- Type: External
- Description: Supplemental provider demographics and credentialing meta-data.
- Frequency: Weekly / monthly
- Integration: API
- References: [SOURCE: NPPES]

**Member Enrollment / Demographics**
- Type: Internal
- Description: Member residence, enrollment date, plan product details.
- Frequency: Daily
- Integration: ETL
- References: [SOURCE: Client Policy]
