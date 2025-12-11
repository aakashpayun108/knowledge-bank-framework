# Entities

## Purpose
Define entities used for Star ratings and quality program data modeling.

---

### Example Entities
**Entity: Member**
- Description: Enrolled beneficiary.
- Attributes: MemberID, DOB, EnrollmentStatus, PlanID, Demographics

**Entity: Measure**
- Description: Quality measure definition and metadata.
- Attributes: MeasureID, Name, DenominatorLogic, NumeratorLogic, ReportingPeriod

**Entity: MeasureResult**
- Description: Calculated measure result for a reporting period.
- Attributes: MeasureResultID, MeasureID, Numerator, Denominator, Rate, ReportingPeriod

**Entity: Submission**
- Description: CMS submission package and metadata.
- Attributes: SubmissionID, FilePath, SubmittedDate, Status, AuditTrail

**Entity: Provider**
- Description: Provider participating in measures (if applicable).
- Attributes: ProviderID, NPI, Specialty, PracticeLocation
