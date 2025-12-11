# Relationships

## Purpose
Define relationships between entities for quality program modeling and Knowledge Graph use.

---

### Example Relationships
**Member → MeasureResult**
- Type: One-to-Many
- Description: A member can contribute to multiple measure results depending on episodes and timeframes.

**Measure → MeasureResult**
- Type: One-to-Many
- Description: A measure can have multiple calculated results across reporting periods.

**Submission → MeasureResult**
- Type: One-to-Many
- Description: A submission packages multiple measure results for CMS reporting.

**Provider → MeasureResult**
- Type: One-to-Many (if provider-level attribution applies)
- Description: Provider-level attribution may apply for certain measures.

---

## Notes
- Include cardinality, constraints, and business rules for attribution and exclusions.
- Use placeholders: `[SOURCE: HEDIS]`, `[SOURCE: CMS Star Ratings]`
