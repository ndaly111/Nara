# Site Architecture

## Overview

The PAGE Records Management site is a single SharePoint Online modern team site with multiple document libraries (one per records series). This flat structure avoids sub-site complexity while maintaining clear separation between records series through per-library permissions and metadata.

**Site URL pattern**: `https://<tenant>.sharepoint.com/sites/PAGE-Records`

## Landing Page

The landing page serves as the central hub for records management activities.

### Page Layout

```
+------------------------------------------------------------------+
|  [PAGE Logo]   PAGE Records Management Repository                |
|  Navigation: Home | Series | File Plan | Policies | Help         |
+------------------------------------------------------------------+
|                                                                   |
|  Welcome / Mission Statement                                     |
|  "Official electronic records repository for the PAGE agency,    |
|   managed in compliance with NARA regulations."                  |
|                                                                   |
+------------------------------------------------------------------+
|                        |                                          |
|  RECORDS SERIES        |  QUICK STATS                            |
|  (Quick Links)         |  - Total records: [count]               |
|                        |  - Records pending disposition: [count] |
|  > Administrative      |  - Unscheduled records: [count]         |
|  > Financial           |  - Records on hold: [count]             |
|  > Human Resources     |                                         |
|  > Procurement         +------------------------------------------+
|  > Information Tech    |                                          |
|  > Legal               |  RECENT ACTIVITY                         |
|  > Communications      |  - [Record Title] added to [Series]      |
|  > Mission Records     |  - [Record Title] modified by [User]     |
|  > Facilities          |  - Disposition review due: [Series]      |
|  > Inspector General   |                                          |
|                        |                                          |
+------------------------+------------------------------------------+
|                                                                   |
|  ANNOUNCEMENTS                                                    |
|  - [Date] NARA Bulletin 2024-XX released                         |
|  - [Date] Annual records inventory due [date]                    |
|  - [Date] Records management training available                  |
|                                                                   |
+------------------------------------------------------------------+
|  Contact: Records Management Officer | [email] | [phone]         |
+------------------------------------------------------------------+
```

### SharePoint Web Parts Used

| Web Part | Purpose |
|----------|---------|
| Hero / Banner | Agency branding and site title |
| Quick Links | Links to each document library (records series) |
| List (filtered view) | Quick stats from a "Records Dashboard" list |
| Highlighted Content | Recently modified records across all libraries |
| News | Announcements from the RMO |
| Text | Mission statement, contact information |

## Navigation

**Top Navigation (Hub)**:
- Home
- Records Series (dropdown to each library)
- File Plan
- Policies & Training
- Help / FAQ

**Left Navigation**:
- Disabled (use top nav only for a clean, modern look)

## Document Libraries

One document library per records series. All libraries share the same metadata schema (see [Metadata Schema](metadata-schema.md)) but have independent permissions (see [Permissions Matrix](permissions-matrix.md)).

| Library Name | Internal Name | Description |
|-------------|---------------|-------------|
| Administrative and Policy | Series100 | Agency directives, policies, SOPs, org charts |
| Financial and Budget | Series200 | Budget documents, audit reports, financial statements |
| Human Resources | Series300 | Position descriptions, training records, workforce data |
| Procurement and Acquisition | Series400 | Contracts, purchase orders, SOWs, vendor files |
| Information Technology | Series500 | System documentation, ATO packages, IT plans |
| Legal | Series600 | Legal opinions, litigation files, FOIA requests |
| Communications and Public Affairs | Series700 | Press releases, publications, speeches, media files |
| Mission Records | Series800 | PAGE-specific mission records |
| Facilities and Property | Series900 | Space management, equipment inventories, lease files |
| Inspector General | Series1000 | Audit findings, investigation files, oversight reports |

## Supporting Lists

In addition to document libraries, the site includes SharePoint lists for tracking and compliance:

| List Name | Purpose |
|-----------|---------|
| File Plan | Master file plan mapping series to NARA schedule items |
| Disposition Log | Tracks all disposition actions (destroy, transfer) with approval chain |
| Transfer Tracker | Tracks records being transferred to NARA (status, accession number) |
| Holds | Active legal and administrative holds with reason and authority |
| Announcements | RMO communications to staff |

## Search Configuration

- **Managed Properties**: Map all custom metadata columns (Record Date, Creating Office, Retention Schedule, Status, etc.) to managed properties for search refinement
- **Refiners**: Enable search refiners for Series, Creating Office, Record Date, Status, and Classification Level
- **Result Sources**: Create a result source scoped to the PAGE Records site

## Site Settings

| Setting | Value |
|---------|-------|
| Site template | Team site (no Microsoft 365 Group) |
| External sharing | Disabled |
| Versioning | Major versions enabled (all libraries) |
| Check-out required | Yes (all libraries) |
| Content approval | Yes (for official records) |
| Audit logging | Enabled via Microsoft Purview |
| Information Rights Management | Enabled for CUI and above |
