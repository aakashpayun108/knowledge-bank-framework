# Entities

## Purpose
Define core entities for network analysis and reporting data models.

---

### Example Entities
**Entity: Provider**
- Description: Healthcare professional or facility.
- Attributes: ProviderID, NPI, Name, Specialty, PracticeLocations, PanelCapacity

**Entity: Location**
- Description: Physical site where services are delivered.
- Attributes: LocationID, Address, Coordinates (lat/lon), Hours, LicenseStatus

**Entity: NetworkMetric**
- Description: Calculated metric for network adequacy or performance.
- Attributes: MetricID, Name, Value, CalculationDate, Source

**Entity: MarketArea**
- Description: Geographic aggregation (county, ZIP, custom polygons).
- Attributes: MarketID, Name, Boundaries, Population

**Entity: Report**
- Description: Published analytic artifact.
- Attributes: ReportID, Name, Frequency, Owner, DistributionList
