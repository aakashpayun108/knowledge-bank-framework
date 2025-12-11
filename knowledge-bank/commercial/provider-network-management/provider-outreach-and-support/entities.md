# Entities

## Purpose
Define all business entities relevant to Provider Outreach and Support and their attributes. This ensures clarity for data modeling and Knowledge Graph generation.

---

## Entity Structure
For each entity, include:
- **Entity Name**
- **Description**
- **Attributes** (with data type and constraints)

---

## Example Format

**Entity: Provider**
- Description: A healthcare professional or organization participating in the network.
- Attributes:
  - ProviderID (String, Unique)
  - Name (String)
  - ContactEmail (String)
  - ContactPhone (String)
  - Specialty (String)
  - EngagementStatus (Enum: Active, Inactive, Prospective)
  - CommunicationPreference (Enum: Email, Phone, Portal)

**Entity: Training Program**
- Description: Educational curriculum delivered to providers.
- Attributes:
  - TrainingID (String, Unique)
  - Title (String)
  - Description (Text)
  - Type (Enum: Onboarding, Compliance, Clinical, Administrative)
  - Duration (Integer, in minutes)
  - CreatedDate (Date)
  - LastUpdatedDate (Date)

**Entity: Support Ticket**
- Description: Record of provider inquiry or issue.
- Attributes:
  - TicketID (String, Unique)
  - ProviderID (String, Foreign Key)
  - Category (String)
  - Description (Text)
  - Status (Enum: Open, In Progress, Resolved, Closed)
  - CreatedDate (DateTime)
  - ResolvedDate (DateTime)
  - Priority (Enum: Low, Medium, High, Urgent)

**Entity: Communication Campaign**
- Description: Organized outreach to providers through multiple channels.
- Attributes:
  - CampaignID (String, Unique)
  - Title (String)
  - Objective (Text)
  - StartDate (Date)
  - EndDate (Date)
  - Channels (List: Email, Portal, Print, Webinar)
  - TargetAudience (String)
  - Status (Enum: Planned, Active, Completed)

**Entity: Satisfaction Survey**
- Description: Provider feedback and satisfaction measurement instrument.
- Attributes:
  - SurveyID (String, Unique)
  - Name (String)
  - DeliveryMethod (Enum: Email, Online, Phone)
  - Questions (Array of String)
  - CreatedDate (Date)
  - FrequencySchedule (Enum: Quarterly, Annual)
