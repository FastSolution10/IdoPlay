````markdown
## Component: Group Details (View / Edit / Manage Players & Coaches / Change Field)

## Business

### Brief
- Purpose: Allow group owners/managers to view and maintain group metadata, assign fields, and manage group membership (players and coaches).

### Full picture (business perspective)
```
Actors:
  - GroupManager / OrganizationAdmin: manage group metadata, assign fields, add/remove players/coaches.
  - Coach: be assigned to groups and view membership; not typically authorized to change membership.
  - Player: be added/removed from groups by privileged users; view group information.

Primary flows:
  1. Manager views group details -> sees members and assigned field.
  2. Manager enters edit mode -> updates group name, dates, or field -> saves; changes are validated and published.
  3. Manager adds/removes players or coaches using available lists -> membership updated and reflected in UI.

Business outcomes:
  - Accurate group membership and schedule foundations for bookings and sessions.
  - Prevent inconsistent state (e.g., group without valid field or invalid date ranges).
```

### Full picture & component location
```
Frontend (Angular)
  └─ Module: groups
      └─ Component: GroupDetailsComponent (view/edit group, manage players/coaches, change field)
          Path: IDOPlay-ForntEnd/angular/src/app/groups/group-details/group-details.component.ts

Backend (ASP.NET / ABP)
  └─ Application Service: IDOplay.Groups.OrgGroupAppService
      └─ Methods: GetAsync, GetAvailablePlayersAsync, GetAvailableCoachesAsync, GetAvailableFieldsAsync, CreateAsync, UpdateAsync
          Path: src/IDOplay.Application/Groups/OrgGroupAppService.cs

Database
  └─ Tables: OrgGroups, GroupPlayers, GroupCoaches, OrganizationMemberships, Fields, IdentityUsers
```

### Description
- Angular component: `groups/group-details`
- Main user-facing responsibilities:
  - Display group information including players and coaches.
  - Enter edit mode to change group name, description, date range, and assigned field.
  - Add/remove players and coaches via modal pickers of available users.
  - Provide a quick link to manage slots for the group.

### Roles
- OrganizationAdmin / GroupManager — can edit group info, assign fields, add/remove coaches/players.
- Coach — can be assigned to groups; typically not authorized to change group membership.
- Player — typically added/removed by privileged users.
- SystemAdmin — full control.

### Acceptance Criteria
1. The group details page renders group info and membership lists accurately.
2. Edit mode validates date ranges (end date > start date) and requires at least one coach when saving updates.
3. Adding a player or coach uses the available lists and updates the group membership on success.
4. Changing the group field validates field availability and updates UI after save.
5. Errors are displayed to the user in a readable way (e.g., "Selected field not available").

### Business Edge Cases
- Missing organization claims: operations should fail with a clear error message.
- Attempt to add a user already in the group: backend prevents duplicates and UI should handle the returned error.

## Technical

### Frontend APIs / Services used
- `OrgGroupService.get(groupId)` — get full group details (includes players and coaches)
- `OrgGroupService.getAvailablePlayers()` — fetch players available to add
- `OrgGroupService.getAvailableCoaches()` — fetch coaches available to add
- `FieldService.getList(...)` — used to load available fields
- `GroupPlayerService.create/delete` — add/remove players
- `GroupCoachService.create/delete` — add/remove coaches
- `OrgGroupService.update(id, dto)` — update group metadata (field assignment, dates, name)

### Backend implementations (methods)
- `IDOplay.Groups.OrgGroupAppService`
  - `GetAsync(Guid id)`
  - `GetAvailablePlayersAsync()`
  - `GetAvailableCoachesAsync()`
  - `GetAvailableFieldsAsync()`
  - `CreateAsync(CreateUpdateOrgGroupDto input)`
  - `UpdateAsync(Guid id, CreateUpdateOrgGroupDto input)`
  - `AssignFieldAsync(Guid groupId, AssignFieldToGroupDto input)`
  - `RemoveFieldAsync(Guid groupId)`
- `IDOplay.Groups.GroupPlayerAppService` (CrudAppService)
- `IDOplay.Groups.GroupCoachAppService` (CrudAppService)

### Impacted database tables (reference only)
- OrgGroups
- GroupPlayers
- GroupCoaches
- OrganizationMembership(s)
- Fields
- IdentityUsers

### Validations and business rules
- Group must belong to an organization (derived from CurrentUser claims)
- When updating, at least one coach must be provided (backend enforces this in Update)
- Field assigned must be available
- StartDate/EndDate: if both provided, EndDate must be after StartDate; if one provided, both required
- When adding players/coaches, backend ensures they are active and belong to organization via membership repository checks

### Edge cases
- No organization in user claims: operations fail with OrganizationNotFound error.
- Trying to add a coach/player already in group: backend prevents duplicates and returns a meaningful error.
- Attempt to assign unavailable field: backend rejects and UI shows message.

### Files referenced
- Frontend: `angular/src/app/groups/group-details/*`
- Backend: `src/IDOplay.Application/Groups/OrgGroupAppService.cs`, `GroupPlayerAppService.cs`, `GroupCoachAppService.cs`

````
