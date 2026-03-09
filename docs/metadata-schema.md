# Metadata Schema

## Overview

All document libraries share a consistent set of metadata columns. This ensures uniform records management across all series and supports NARA's requirement for electronic records to include "appropriate metadata" (M-19-21, M-23-07).

Metadata columns are implemented as SharePoint site columns and grouped into a site content type called **"PAGE Official Record"** that is applied to all document libraries.

## Content Type: PAGE Official Record

**Parent**: Document

**Description**: An official agency record managed under NARA-approved retention schedules.

## Column Definitions

### Required Columns

| Column Name | Internal Name | Type | Description | Default |
|-------------|--------------|------|-------------|---------|
| Record Title | RecordTitle | Single line of text | Official title of the record | (none) |
| Record Date | RecordDate | Date only | Date the record was created or received | Today |
| Creator | RecordCreator | Person or Group | Person who created or is responsible for the record | Current user |
| Creating Office | CreatingOffice | Choice | Office or division that originated the record | (none) |
| Record Type | RecordType | Choice | Category of the record | (none) |

### Classification & Scheduling Columns

| Column Name | Internal Name | Type | Description | Default |
|-------------|--------------|------|-------------|---------|
| Records Series | RecordsSeries | Choice | The series this record belongs to | Auto-set per library |
| Retention Schedule | RetentionSchedule | Lookup | Links to the File Plan list; the NARA-approved schedule item | (none) |
| Disposition Action | DispositionAction | Choice | What happens when retention expires | (none) |
| Disposition Date | DispositionDate | Date only | When disposition should occur (Record Date + retention period) | (calculated) |
| Classification Level | ClassificationLevel | Choice | Security classification | Unclassified |
| Vital Record | VitalRecord | Yes/No | Is this record essential for agency continuity? | No |

### Status & Hold Columns

| Column Name | Internal Name | Type | Description | Default |
|-------------|--------------|------|-------------|---------|
| Record Status | RecordStatus | Choice | Current lifecycle status | Active |
| Hold Reason | HoldReason | Multi-line text | Reason for legal or administrative hold | (none) |
| Hold Placed By | HoldPlacedBy | Person or Group | Who placed the hold | (none) |
| Hold Date | HoldDate | Date and time | When the hold was placed | (none) |

### Descriptive Columns

| Column Name | Internal Name | Type | Description | Default |
|-------------|--------------|------|-------------|---------|
| Description | RecordDescription | Multi-line text (plain) | Brief abstract of the record's content | (none) |
| Keywords | RecordKeywords | Managed Metadata | Tags from a managed term set for search and classification | (none) |
| Media Type | MediaType | Choice | How the record originated | Electronic |

## Choice Column Values

### Creating Office
- Office of the Director
- Office of Administration
- Office of the Chief Financial Officer
- Office of Human Resources
- Office of Procurement
- Office of the Chief Information Officer
- Office of General Counsel
- Office of Communications
- Office of Mission Operations
- Office of Facilities Management
- Office of Inspector General

*(Customize to match PAGE's actual organizational structure.)*

### Record Type
- Correspondence
- Memorandum
- Report
- Policy / Directive
- Standard Operating Procedure
- Contract / Agreement
- Financial Statement
- Presentation
- Meeting Minutes
- Form
- Plan
- Other

### Records Series
- 100 - Administrative and Policy
- 200 - Financial and Budget
- 300 - Human Resources
- 400 - Procurement and Acquisition
- 500 - Information Technology
- 600 - Legal
- 700 - Communications and Public Affairs
- 800 - Mission Records
- 900 - Facilities and Property
- 1000 - Inspector General and Oversight

### Disposition Action
- Destroy (temporary records)
- Transfer to NARA (permanent records)
- Review (requires further evaluation)

### Classification Level
- Unclassified
- CUI (Controlled Unclassified Information)
- Confidential
- Secret

### Record Status
- Active
- Inactive
- On Hold
- Pending Disposition
- Destroyed
- Transferred to NARA

### Media Type
- Electronic (born-digital)
- Digitized from Paper
- Digitized from Microform
- Digitized from Audio/Video

## Managed Metadata Term Set

Create a term set called **"PAGE Records Keywords"** under the site collection term group. Suggested top-level terms:

- Budget
- Compliance
- Contracts
- Correspondence
- Employee Relations
- FOIA
- Grants
- Information Security
- Inspections
- Legislation
- Litigation
- Operations
- Performance
- Planning
- Privacy
- Procurement
- Reporting
- Training
- Travel

*(The RMO should maintain and expand this term set over time.)*

## Views

Each document library should include these default views:

| View Name | Columns Shown | Filter / Sort |
|-----------|--------------|---------------|
| All Records | Record Title, Record Date, Creator, Creating Office, Record Status | Sort by Record Date (desc) |
| Active Records | Record Title, Record Date, Creator, Record Type | Status = Active |
| Pending Disposition | Record Title, Record Date, Disposition Date, Disposition Action | Status = Pending Disposition |
| On Hold | Record Title, Record Date, Hold Reason, Hold Placed By, Hold Date | Status = On Hold |
| By Office | Record Title, Record Date, Record Type, Record Status | Group by Creating Office |

## Notes

- **Disposition Date** should be calculated when the retention schedule is assigned. Since SharePoint calculated columns have limitations with lookup columns, use a Power Automate flow to set this value when the Retention Schedule column is updated.
- **Records Series** is pre-set as the default value in each library (e.g., "100 - Administrative and Policy" in the Series100 library) to reduce data entry burden.
- All columns except Description and Keywords are indexed to support filtered views and search.
