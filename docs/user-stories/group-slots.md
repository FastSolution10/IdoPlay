````markdown
## Component: Group Slots (List, Remove, Change Time, Bulk Create)

## Business

### Brief
- Purpose: Enable group managers to view and manage a group's scheduled slots — including creating in bulk, removing slots, and adjusting times — while preventing conflicts with bookings.

### Full picture (business perspective)
```
Actors:
  - GroupManager / OrganizationAdmin: schedule slots, perform bulk creation, remove and adjust slot times.
  - Coach: view assigned slots and potentially request time changes.
  - Player / Customer: view available session times and book slots.

Primary flows:
  1. Manager views group slots for a date range -> filters and paginates -> selects slot to edit or delete.
  2. Manager opens change-time modal -> selects new available time -> slot updated if no conflict.
  3. Manager runs bulk creation -> system returns summary of created and conflicted slots.

Business outcomes:
  - Efficient scheduling for groups with minimal conflicts.
  - Clear feedback on bulk scheduling to avoid double-booking and reduce admin effort.
```

### Full picture & component location
```
Frontend (Angular)
  └─ Module: groups
      └─ Component: GroupSlotsComponent (slot list, filters, edit time modal, delete)
          Path: IDOPlay-ForntEnd/angular/src/app/groups/group-slots/group-slots.component.ts

Backend (ASP.NET / ABP)
  └─ Application Service: IDOplay.Groups.GroupSlotAppService
      └─ Methods: GetListByGroupAsync, GetAvailableSlotsAsync, UpdateTimeAsync, DeleteAsync, CreateBulkAsync
          Path: src/IDOplay.Application/Groups/GroupSlotAppService.cs

Database
  └─ Tables: GroupSlots, OrgGroups, Fields, CoachSessions, Bookings
```

### Description
- Angular component: `groups/group-slots`
- Main user-facing responsibilities:
  - Display a pageable list of group slots with filters (date range, status, search).
  - Allow removing a slot (with confirmation) if business rules allow.
  - Provide a modal to change the time of a slot by selecting from available times.
  - Provide quick access to bulk slot creation when the group has a field and date range.

### Roles
- OrganizationAdmin / GroupManager — full management of slots for the group.
- Coach — view; may have limited ability to suggest or update slots depending on permissions.
- Player / RegularUser — view-only.

### Acceptance Criteria
1. The slots list loads and paginates properly for the selected group and applied filters.
2. Filters (dateFrom, dateTo, status, search) update the list and reset paging accordingly.
3. Removing a slot prompts for confirmation and succeeds only when allowed by business rules (e.g., not linked to an active session).
4. Change-time modal shows available time slots for the slot's day and updates the slot on confirm.
5. Bulk create is only enabled when the group has a field assigned and a valid date range; bulk operation returns a summary with successes and failures and UI surfaces it.

### Business Edge Cases
- No field assigned: bulk creation and adding slots should be blocked with a user-visible warning.
- Group date range missing: bulk creation blocked; user prompted to set dates.

## Technical

### Frontend APIs / Services used
- `GroupSlotService.getListByGroup(input)` — fetch paged slots for a group
- `GroupSlotService.delete(id)` — remove a slot
- `GroupSlotService.getAvailableSlots(input)` — compute available slots for a day (excludes conflicts)
- `GroupSlotService.updateTime(id, dto)` — update only the slot time
- `GroupSlotService.createBulk` / `createFlexibleBulk` — bulk creation flows
- `OrgGroupService.get(groupId)` — group details

### Backend implementations (methods)
- `IDOplay.Groups.GroupSlotAppService`
  - `GetListByGroupAsync(GetGroupSlotsInput input)`
  - `DeleteAsync(Guid id)`
  - `GetAvailableSlotsAsync(GetAvailableSlotsInput input)`
  - `UpdateTimeAsync(Guid id, UpdateGroupSlotTimeDto input)`
  - `CreateBulkAsync(CreateBulkGroupSlotsDto input)`
  - `CreateFlexibleBulkAsync(CreateFlexibleBulkGroupSlotsDto input)`

### Impacted database tables (reference only)
- GroupSlots
- OrgGroups
- Fields
- CoachSessions
- Bookings

### Validations and business rules (backend-heavy)
- Booking date must be within group's date range (Group.StartDate / EndDate)
- StartTime < EndTime validation
- Field must exist and be available
- Conflict detection: repository `HasConflictAsync` used to detect overlapping slots or bookings
- Bulk creation will skip/mark conflicting slots and report success/failures per date

### Edge cases
- Partial success on bulk create: ensure detailed per-date failure messages returned and surfaced to UI.

### Files referenced
- Frontend: `angular/src/app/groups/group-slots/*`
- Backend: `src/IDOplay.Application/Groups/GroupSlotAppService.cs`

````
