# Relationships

## Purpose
Define relationships between network entities to support analytics and Knowledge Graph use.

---

### Example Relationships
**Provider → Location**
- Type: One-to-Many
- Description: A provider can practice at multiple locations.

**Location → MarketArea**
- Type: One-to-One/Many (depending on aggregation)
- Description: A location maps to one or more market areas (ZIP, county, custom polygon).

**Provider → NetworkMetric**
- Type: One-to-Many
- Description: Providers have multiple calculated metrics over time.

**MarketArea → NetworkMetric**
- Type: One-to-Many
- Description: Market areas maintain aggregated metrics for access and capacity.

---

## Notes
- Define cardinality and business rules for attribution and aggregation.
- Use placeholders for client-specific rules: `[SOURCE: Client Policy]`
