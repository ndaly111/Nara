# NARA Compliance Implementation Checklist

Use this checklist to track progress toward full NARA compliance for the PAGE agency SharePoint Online records management site.

## SharePoint Site Setup

- [ ] Create site collection with Records Management template
- [ ] Configure landing page per [site-architecture.md](site-architecture.md)
- [ ] Create all 10 document libraries (Series 100–1000)
- [ ] Enable versioning and audit logging on each library
- [ ] Configure navigation and hub site integration

## Metadata Configuration

- [ ] Create site columns per [metadata-schema.md](metadata-schema.md)
- [ ] Apply content types to each document library
- [ ] Configure managed metadata term sets (Record Series, Disposition Authority, Classification Level)
- [ ] Set required fields and default values
- [ ] Validate metadata entry forms with sample records

## Permissions & Access Control

- [ ] Create SharePoint groups per [permissions-matrix.md](permissions-matrix.md)
- [ ] Assign Records Management Officer (RMO) as site collection admin
- [ ] Configure per-library permissions for Records Liaison Officers (RLOs)
- [ ] Restrict delete permissions to RMO and Agency SAORM
- [ ] Enable and test audit trail for access and modifications

## Retention & Disposition

- [ ] Create retention labels mapped to NARA GRS items per [retention-schedule.md](retention-schedule.md)
- [ ] Publish retention labels to all document libraries
- [ ] Configure auto-apply retention labels using metadata conditions
- [ ] Set up disposition review workflow for permanent records
- [ ] Test disposition hold and release process

## NARA Transfer Readiness

- [ ] Validate export format meets NARA transfer requirements (ERA 2.0)
- [ ] Confirm metadata fields map to NARA Bulletin 2014-04 requirements
- [ ] Test bulk export with metadata preservation
- [ ] Document transfer procedures for permanent records
- [ ] Schedule initial transfer date with NARA

## Ongoing Compliance

- [ ] Schedule annual records management training for all staff
- [ ] Configure quarterly disposition review reminders
- [ ] Set up compliance dashboard for RMO oversight
- [ ] Document records management policy and distribute agency-wide
- [ ] Prepare for NARA annual Records Management Self-Assessment (RMSA)

## Regulatory References

| Requirement | Status |
|-------------|--------|
| M-19-21 (Transition to Electronic Records) | Pending |
| M-23-07 (Update to M-19-21) | Pending |
| 36 CFR 1220-1236 | Pending |
| NARA General Records Schedules | Pending |
| NARA UERM Requirements | Pending |
