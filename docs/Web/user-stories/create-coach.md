## Brief / Purpose

Describe the Create / Edit Coach component user story: capturing inputs, validations and server interactions required to create or update a coach account in the system.

## Business

### Full picture (business perspective)

- Actors: Organization Admin
- Primary outcome: create or update coach profiles so coaches can be assigned to groups and scheduled sessions.
- Success criteria: Admins can add coaches with validated contact details and assign organizational context (if applicable). New accounts should be ready for assignment immediately.

### Description

The component provides a form to create or edit coach user accounts. It collects basic identity and contact details (username, name, surname, email, phone) and active flag. On submit, it calls the backend to create or update the user and navigates back to the list.

### Roles

- Organization Admin

### Acceptance criteria

1. The form enforces required fields (username, email, name/surname depending on product rules).
2. Email is validated for format; username cannot contain invalid characters.
3. On submit, the UI shows a progress state and displays success/failure toasts.
4. On success, the created/updated coach is viewable from the coaches list.

### Business edge cases

- Attempt to create a user with an existing username/email should surface an informative error from server.
- Attempts to create a user for an organization the admin doesn't belong to should be rejected.

## Technical

### Full picture & component location

- Component: `IDOPlay-ForntEnd/angular/src/app/coaches/create-coach/create-coach.component.ts`
- Template: `.../create-coach.component.html`

### Frontend APIs used

- UserManagementService.create(input) — create user DTO
- UserManagementService.update(id, input) — update user DTO
- Possibly calls to lookups: roles list or organization list if form allows assigning org membership.

### Backend mapping

- Application services:
  - `UserManagementAppService` / `Identity` app service — CreateAsync(UserCreateDto) and UpdateAsync(Guid, UserUpdateDto).
- Server responsibilities: validate unique constraints, apply password policy (if auto password created), send activation emails (if configured), and add user to coach role.

### DB tables / entities referenced

- IdentityUsers
- UserRoles
- OrganizationMemberships (if the coach is tied to an organization)

### Validations

- Frontend: required fields, email format, phone pattern (if present), reasonable max lengths.
- Backend: uniqueness for username/email, permissions to create user in organization, role assignment to "coach".

### Edge cases & Notes

- If backend creates passwords automatically, ensure the flow communicates credentials or next steps to the admin.
- If email uniqueness collisions occur, capture and display server error details clearly.

### Files referenced

- `.../coaches/create-coach/create-coach.component.ts`
- Backend: `src/IDOplay.Application/Identity/UserManagementAppService.cs` (or equivalent)
