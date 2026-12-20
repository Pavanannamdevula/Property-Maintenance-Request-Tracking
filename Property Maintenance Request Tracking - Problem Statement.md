# Property Maintenance Request Tracking

**Client:** Urbanedge Realty Group (fictional)  
**Industry:** Real Estate & Property Management  
**Platform:** Salesforce Lightning

## Project overview

Urbanedge Realty Group needs a shared workspace to record repair requests raised by tenants, track technician assignments, and confirm completion across managed properties. Staff use Salesforce to capture property details, categorize repairs, assign a technician, track status, and document completed work.

## Problem statement

Repair requests may arrive through calls, messages, and property office visits. Separate records make it difficult to identify outstanding repairs, verify who is responsible, and tell tenants what happened to their request. A centralized tracker helps property staff monitor repairs from intake through completion.

## Objectives

- Record tenant repair requests against the relevant property.
- Categorize requests and communicate urgency through priority.
- Assign each repair to a responsible technician.
- Track requests through New, Assigned, In Progress, and Completed.
- Require a technician and completion notes before recording a repair as complete.

## Epics and user stories

### Epic 1 — Request intake

**US-01 — Register a tenant repair.** As a property coordinator, I want to record a tenant's repair request against a property and unit so the maintenance team knows where the problem occurred.

Acceptance criteria. A request requires a property, tenant reference, category, priority, and description. Salesforce assigns a unique request number and defaults the status to New.

### Epic 2 — Technician assignment

**US-02 — Assign a technician.** As a maintenance coordinator, I want to assign a technician and update the request to Assigned so responsibility for the repair is clear.

Acceptance criteria. A technician name is required for Assigned, In Progress, and Completed requests. Staff can see the assigned technician in the request view.

**US-03 — Update progress.** As a technician, I want to update the request to In Progress so the coordinator can tell that work has started.

Acceptance criteria. The status can be updated and the request remains visible in the Open Requests list until completed.

### Epic 3 — Completion and tracking

**US-04 — Record completed work.** As a technician, I want to record completion notes before marking a request Completed so colleagues can explain how the repair was resolved.

Acceptance criteria. Saving Completed without completion notes is blocked. A completed request is visible in All Requests and excluded from Open Requests.

**US-05 — Review outstanding maintenance.** As a property manager, I want to filter open requests by property, category, and priority so the team can prioritize pending repairs.

Acceptance criteria. Open Requests shows the request number, property, category, priority, assigned technician, and status. Managers can filter the list without losing the stored request history.

[Source project brief, row 104](https://docs.google.com/spreadsheets/d/1MP8Bep7H--_Oa6U8_wEbZNOd_lfFhw6KSd6yKTDOWcM/edit?gid=1249925717#gid=1249925717&range=A104:D104)
