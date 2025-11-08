````markdown
## Component: Field Form (Create / Edit)

## Business

### Brief
- Purpose: Allow authorized users to create and edit Field records (name, location, organization, price, availability, description) via a single form.

### Full picture (business perspective)
```
Actors:
  - OrganizationAdmin / GroupManager: creates/edits fields for their organization.
  - SystemAdmin: manage fields across organizations.
  - RegularUser / Customer: views field availability and details (read-only).

Primary flows:
  1. Admin opens Field Form -> fills required details (name, location, price, organization) -> submits.
     - Outcome: field created and appears in the Fields list; customers can book if available.
  2. Admin edits existing Field -> updates values -> saves.
     - Outcome: field updated; notifications sent and dependent lists refresh.
  3. Admin toggles availability via Field List -> availability updated and reflected to users.

Business outcomes:
  - Accurate, up-to-date field information for customers and bookings.
  - Prevent creating fields linked to non-existent organizations (business validation).
```

### Description
- Angular component: `fields/field-form` (TS + HTML)
- Main user-facing responsibilities:
  - Present a form for creating or editing a Field.
  - Provide organization selector populated from backend.
  - Validate required fields and constraints on the client.

### Roles
- SystemAdmin / Admin — can create/edit fields across organizations.
- OrganizationAdmin / Organization Manager — create/edit fields for their organization.
- RegularUser / Coach / Player — typically read-only.

### Acceptance Criteria
1. On create, the form is empty and organization selector is loaded; submit is disabled until required fields are valid.
2. On edit, the form is populated via `FieldService.getDetails`; updating saves via `FieldService.update` and navigates back to the list on success.
3. Successful create/update shows a success notification and triggers a `fields:changed` event to refresh lists elsewhere.
4. Validation errors from the backend are displayed to the user via NotificationService.

### Business Edge Cases
- Organization list fails to load: show error and disable organization selector.
- Backend validation fails (e.g., organization not found): show backend error message.

## Technical

### Full picture & component location
```
Frontend (Angular)
  └─ Module: fields
      └─ Component: FieldFormComponent (Form UI, validation)
          Path: IDOPlay-ForntEnd/angular/src/app/fields/field-form/field-form.component.ts

Backend (ASP.NET / ABP)
  └─ Application Service: IDOplay.Fields.FieldAppService
      └─ Methods: GetOrganizationListAsync, GetDetailsAsync, CreateAsync, UpdateAsync
          Path: src/IDOplay.Application/Fields/FieldAppService.cs

Database
  └─ Tables: Fields, Organizations, FieldSlots (indirect)
```

### Frontend APIs / Services used
- `FieldService.getOrganizationList()` — fetch organizations for selector
- `FieldService.getDetails(id)` — load field details for edit
- `FieldService.create(dto)` — create new field
- `FieldService.update(id, dto)` — update existing field

### Backend implementations (methods)
- `IDOplay.Fields.FieldAppService`
  - `GetOrganizationListAsync()` -> returns organizations (SimpleLookupDto)
  - `GetDetailsAsync(Guid id)` -> returns `FieldDto`
  - `CreateAsync(CreateFieldDto input)` -> create field
  - `UpdateAsync(Guid id, UpdateFieldDto input)` -> update field

### Impacted database tables (reference only)
- Fields
- FieldSlots (indirectly referenced in FieldAppService)
- Organizations

### Validations (frontend + backend)
- name: required; max length 150 (frontend validators)
- pricePerHour: numeric; >= 0
- location/city/area: max length enforced
- organizationId: backend validates existence
- Backend: business validation such as organization existence and owner existence

### Edge cases
- Missing owner identity for create: backend currently uses a fallback ownerId; confirm current behavior.

### Files referenced
- Frontend: `angular/src/app/fields/field-form/field-form.component.ts` + `.html`
- Backend service: `src/IDOplay.Application/Fields/FieldAppService.cs`

````
