# PAGE Agency - NARA-Compliant Records Management Repository

A SharePoint Online records management site for the PAGE agency, designed to comply with NARA regulations (36 CFR Chapter XII), OMB Memoranda M-19-21 and M-23-07, and federal electronic records management requirements.

## Purpose

This repository contains the documentation needed to build and configure a SharePoint Online site that serves as PAGE's official electronic records repository. The site manages the full records lifecycle: creation, classification, retention scheduling, disposition, and transfer to NARA.

## What's Included

| Document | Description |
|----------|-------------|
| [Site Architecture](docs/site-architecture.md) | Site structure, landing page layout, navigation, and document libraries |
| [Metadata Schema](docs/metadata-schema.md) | Column definitions for each document library |
| [Permissions Matrix](docs/permissions-matrix.md) | Role-based access control per records series |
| [Retention Schedule](docs/retention-schedule.md) | File plan mapping records series to NARA-approved schedule items |
| [Compliance Checklist](docs/compliance-checklist.md) | Implementation tracking checklist for NARA compliance |

## Compliance Summary

This site is designed to meet the following requirements:

- **M-19-21 / M-23-07**: All permanent records managed electronically with appropriate metadata
- **36 CFR 1220-1236**: Records creation, maintenance, scheduling, and disposition
- **NARA General Records Schedules (GRS)**: Retention periods mapped to applicable GRS items
- **NARA Universal ERM Requirements (UERM)**: Metadata capture, audit trails, disposition controls

## Records Series

The site organizes records into 10 series:

| Series | Name |
|--------|------|
| 100 | Administrative / Policy |
| 200 | Financial / Budget |
| 300 | Human Resources / Personnel |
| 400 | Procurement / Acquisition |
| 500 | Information Technology |
| 600 | Legal |
| 700 | Communications / Public Affairs |
| 800 | Mission Records |
| 900 | Facilities / Property |
| 1000 | Inspector General / Oversight |

## Key Contacts

| Role | Responsibility |
|------|---------------|
| Records Management Officer (RMO) | Site administration, disposition approval, NARA liaison |
| Records Liaison Officers (RLOs) | Per-series records management within their office |
| Agency SAORM | Senior Agency Official for Records Management |

## References

- [NARA Records Management Policy](https://www.archives.gov/records-mgmt/policy)
- [M-23-07 Memorandum](https://www.whitehouse.gov/wp-content/uploads/2022/12/M_23_07-M-Memo-Electronic-Records_final.pdf)
- [NARA General Records Schedules](https://www.archives.gov/records-mgmt/grs)
- [36 CFR Chapter XII](https://www.ecfr.gov/current/title-36/chapter-XII)
- [NARA FERMI Initiative](https://www.archives.gov/records-mgmt/policy/fermi)
