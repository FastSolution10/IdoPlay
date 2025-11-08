````markdown
## Component: Field List (Search, Toggle Availability, Navigate)

## Business

### Brief
- Purpose: Provide a searchable, paged view of Fields where authorized users can filter, navigate to edit, and toggle availability.

### Full picture (business perspective)
```
Actors:
  - OrganizationAdmin / SystemAdmin: search, filter, edit fields and toggle availability.
  - RegularUser / Customer: browse/search fields and view availability.

Primary flows:
  1. User applies filters (name/city/area/organization) -> paged results returned -> user navigates to a field's details or edit.
  2. Admin toggles availability on a field -> availability updated and reflected to customers.
  3. User navigates to edit to update field information; changes are published to the listing.

Business outcomes:
  - Fast discovery of fields for customers leading to bookings.
  - Accurate availability state exposed to booking flows.
```

### Full picture & component location
```
Frontend (Angular)
  └─ Module: fields
      └─ Component: FieldListComponent (List UI, filters, paging, toggle availability)
          Path: IDOPlay-ForntEnd/angular/src/app/fields/field-list/field-list.component.ts

Backend (ASP.NET / ABP)
  └─ Application Service: IDOplay.Fields.FieldAppService
      └─ Methods: GetListAsync, GetOrganizationListAsync, GetDetailsAsync, UpdateAsync
          Path: src/IDOplay.Application/Fields/FieldAppService.cs

Database
  └─ Tables: Fields, Organizations
```

### Description
- Angular component: `fields/field-list`
- Main user-facing responsibilities:
  - Present a pageable list of fields.
  - Support search and filters (name, city, area, organization, availability).
  - Allow navigation to edit a field and toggle availability (activate/deactivate).

### Roles
- Admin / SystemAdmin — full permissions to manage fields.
- OrganizationAdmin — manage fields within their organization.
- RegularUser — view-only access to field listings (cannot toggle or edit unless permitted).

### Acceptance Criteria
1. The page shows a list of fields matching applied filters and correct paging info.
2. Search and filter inputs refresh the list and reset paging appropriately.
3. Edit button navigates to the field edit form for authorized users.
4. Toggle availability calls the backend update and, on success, refreshes the list and shows a success notification.
5. Backend errors are surfaced to the user through NotificationService.

## Technical

### Frontend APIs / Services used
- `FieldService.getOrganizationList()` — populate organization filter
- `FieldService.getList(input)` — fetch paged list of fields
- `FieldService.getDetails(id)` — retrieve a field when toggling availability
- `FieldService.update(id, dto)` — update field (toggle isAvailable)

### Backend implementations (methods)
- `IDOplay.Fields.FieldAppService`
  - `GetListAsync(GetFieldListInput input)` -> list/paged result of fields
  - `GetOrganizationListAsync()` -> organizations
  - `GetDetailsAsync(Guid id)` -> field details
  - `UpdateAsync(Guid id, UpdateFieldDto input)` -> update field

### Impacted database tables (reference only)
- Fields
- Organizations

### Validations and behaviors
- Search filters (name, city, area, organizationId, isAvailable) are sent to backend; backend handles filtering and paging.
- Toggle availability flow:
  - Frontend fetches details (getDetails) -> builds update DTO with toggled `isAvailable` -> calls update.
  - Backend validates field exists and organization ownership if enforced.

### Edge cases
- Large result sets: paging works and server-side paging is used.
- Toggle attempted while offline or backend error: show error and revert UI state.

### Files referenced
- Frontend: `angular/src/app/fields/field-list/field-list.component.ts` + `.html`
- Backend: `src/IDOplay.Application/Fields/FieldAppService.cs`

````
