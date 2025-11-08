## Brief / Purpose

Document the Create Group component user story: building a new group within an organization, selecting field(s), players and coaches, and validating scheduling constraints.

## Business

### Full picture (business perspective)

- Actors: Organization Admin, Group Manager
- Primary outcome: create groups (teams/classes) with assigned players/coaches and an assigned field so group sessions can be scheduled and slots created.

### Description

The component provides a form to create a new OrgGroup. It fetches available players, coaches and fields for selection, allows adding group metadata (name, description, start/end dates, recurring rules if any) and submits a create request to the server.

### Roles

- Organization Admin
- Group Manager

### Acceptance criteria

1. The form fetches and displays available fields, players and coaches scoped to the selected organization.
2. Required fields (groupName, startDate, endDate, at least one player) are validated client-side and server-side.
3. Date ranges are validated (start <= end; start in future if required).
4. The backend returns validation errors if the selected field is unavailable or players are not members of the org.
5. On success, the group is visible in the groups list and details page with assigned members and field.

### Business edge cases

- Attempt to assign players/coaches who belong to other organizations should be blocked or flagged.
- Selecting a field already reserved for the group's schedule should be validated by the server.

## Technical

### Full picture & component location

- Component: `IDOPlay-ForntEnd/angular/src/app/groups/create-group/create-group.component.ts`
- Template: `.../create-group.component.html`

### Frontend APIs used

- OrgGroupService.getAvailablePlayers(orgId) — list available players
- OrgGroupService.getAvailableCoaches(orgId) — list available coaches
- FieldService.getList(input) — available fields
- OrgGroupService.create(input) — create group DTO

### Backend mapping

- App services involved:
  - `OrgGroupAppService.CreateAsync(OrgGroupCreateDto)` — create group, validate members, assign field.
  - `GroupPlayerAppService` / `GroupCoachAppService` — used indirectly for membership operations.
  - `FieldAppService` — to validate field availability if needed.
- Server responsibilities: verify membership, check field availability/time conflicts, persist group and membership entries.

### DB tables / entities referenced

- OrgGroups
- OrgGroupPlayers (GroupPlayers)
- OrgGroupCoaches (GroupCoaches)
- OrgGroupFields or relation table (assigned field)
- Fields and FieldSlots (for availability checks)
- OrganizationMemberships

### Validations

- Frontend: required inputs, date range sanity, selection of at least one player.
- Backend: ensure all selected users are members of organization, ensure selected field is available at scheduled times, and enforce any business rules about group capacity.

### Edge cases & Notes

- Bulk operations that add many players should be transactional or report partial failures with clear summaries.
- If the group creation also needs to create recurring slots, ensure the backend returns a summary of created slots and any conflicts.

### Files referenced

- `.../groups/create-group/create-group.component.ts`
- `src/IDOplay.Application/Groups/OrgGroupAppService.cs`
- `src/IDOplay.Application/Groups/GroupPlayerAppService.cs`
- `src/IDOplay.Application/Fields/FieldAppService.cs`
