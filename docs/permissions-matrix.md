# Permissions Matrix

## Overview

Permissions are managed at the document library level. Each library breaks inheritance from the site to enforce per-series access control. This prevents unauthorized access to sensitive records and ensures that only authorized personnel can modify or delete records.

## Roles

| Role | Description | Typical Users |
|------|-------------|---------------|
| **RMO** (Records Management Officer) | Full control over all libraries and site settings. Approves dispositions. | Agency Records Officer |
| **RLO** (Records Liaison Officer) | Manages records within their assigned series. Can add, edit, and organize records. | Designated staff in each office |
| **Contributor** | Can upload and edit their own records. Cannot delete. | General staff assigned to a series |
| **Viewer** | Read-only access. Cannot upload, edit, or delete. | Auditors, IG staff, cross-office readers |
| **Site Admin** | SharePoint site collection admin. Technical configuration only. | IT staff |

## SharePoint Permission Levels

Map the roles above to custom SharePoint permission levels:

| Permission Level | Base Level | Customizations |
|-----------------|------------|----------------|
| RMO - Full Management | Full Control | No changes needed |
| RLO - Series Manager | Contribute | Add: Manage Lists, Approve Items. Remove: Delete Items, Delete Versions |
| Contributor - Upload Only | Contribute | Remove: Delete Items, Delete Versions |
| Viewer - Read Only | Read | No changes needed |

**Key restriction**: Delete permissions are removed from RLO and Contributor levels. Only the RMO can delete records, and only through the disposition process. This satisfies NARA's requirement that records cannot be destroyed without approved authority.

## Per-Library Permissions

Each document library breaks inheritance and assigns permissions based on the owning office. The RMO and Viewer roles apply across all libraries.

| Library | RMO | RLO | Contributor | Viewer |
|---------|-----|-----|-------------|--------|
| Series 100 - Administrative | RMO | Admin Office RLO | Admin Office Staff | Auditors, IG |
| Series 200 - Financial | RMO | CFO Office RLO | CFO Office Staff | Auditors, IG |
| Series 300 - Human Resources | RMO | HR Office RLO | HR Office Staff | Auditors, IG |
| Series 400 - Procurement | RMO | Procurement Office RLO | Procurement Staff | Auditors, IG |
| Series 500 - Information Technology | RMO | CIO Office RLO | IT Staff | Auditors, IG |
| Series 600 - Legal | RMO | OGC RLO | OGC Staff | Auditors, IG |
| Series 700 - Communications | RMO | Comms Office RLO | Comms Staff | Auditors, IG |
| Series 800 - Mission Records | RMO | Mission Ops RLO | Mission Ops Staff | Auditors, IG |
| Series 900 - Facilities | RMO | Facilities Office RLO | Facilities Staff | Auditors, IG |
| Series 1000 - Inspector General | RMO | IG Office RLO | IG Staff | (restricted) |

**Note on Series 1000 (IG)**: Viewer access may be restricted to IG staff only, since investigation files are sensitive. The RMO retains access for records management purposes but should not access case content without authorization.

## SharePoint Groups

Create SharePoint groups mapped to Entra ID (Azure AD) security groups for maintainability:

| SharePoint Group | Entra ID Group | Permission Level |
|-----------------|----------------|------------------|
| PAGE-Records-RMO | SG-PAGE-RMO | RMO - Full Management |
| PAGE-Records-Auditors | SG-PAGE-Auditors | Viewer - Read Only |
| PAGE-Records-Admin-RLO | SG-PAGE-Admin-RLO | RLO - Series Manager |
| PAGE-Records-Admin-Staff | SG-PAGE-Admin-Staff | Contributor - Upload Only |
| PAGE-Records-CFO-RLO | SG-PAGE-CFO-RLO | RLO - Series Manager |
| PAGE-Records-CFO-Staff | SG-PAGE-CFO-Staff | Contributor - Upload Only |
| *(repeat for each office)* | | |

## Disposition Permissions

Disposition (destruction or transfer) follows a controlled workflow:

| Action | Who Can Do It | How |
|--------|--------------|-----|
| Identify records eligible for disposition | System (automated based on Disposition Date) or RLO | View "Pending Disposition" library view |
| Initiate disposition request | RLO | Update Record Status to "Pending Disposition" |
| Approve disposition | RMO only | Review and approve in Disposition Log list |
| Execute destruction | RMO only | Delete record and log in Disposition Log |
| Initiate transfer to NARA | RMO only | Create entry in Transfer Tracker list |

## Hold Permissions

| Action | Who Can Do It |
|--------|--------------|
| Place a legal hold | RMO or Office of General Counsel RLO |
| Place an administrative hold | RMO |
| Release a hold | RMO only |
| View holds | RMO, applicable RLO, Auditors |

Holds override all disposition actions. A record on hold cannot be destroyed or transferred regardless of its disposition date.

## External Access

| Scenario | Access Level | Method |
|----------|-------------|--------|
| NARA staff reviewing transfer-ready records | Read-only to specific records | SharePoint external sharing (specific people link) with approval |
| Contractors supporting records management | Contributor or Viewer as appropriate | Entra ID B2B guest accounts |

External sharing is disabled at the site level by default. The RMO enables sharing for specific records only when needed for NARA transfers.

## Audit

All permission changes are logged in the SharePoint audit log (via Microsoft Purview). The RMO reviews permission audit reports quarterly to ensure no unauthorized access has been granted.
