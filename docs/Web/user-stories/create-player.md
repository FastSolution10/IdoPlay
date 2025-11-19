## Brief / Purpose

Describe the Create / Edit Player component user story: form fields, validations and backend interactions to add or update a player account.

## Business

### Full picture (business perspective)

- Actors: Organization Admin, Registration Staff
- Primary outcome: create player accounts with correct contact details and organization membership so players can be assigned to groups and book slots.

### Description

Form-based component to create or edit player user accounts. Fields typically include username, email, first/last name, phone number and player-specific options (e.g., category, age group if present). After creation the user is available to be added to groups.

### Roles

- Organization Admin

### Acceptance criteria

1. Required fields must be validated (username, email, name) before submission.
2. Email format validation and server-side uniqueness check.
3. On successful create/update, user is navigated to users list and listed as active if applicable.

### Business edge cases

- Creating a player with the same email/username must surface an explanatory error.

## Technical

### Full picture & component location

- Component: `IDOPlay-ForntEnd/angular/src/app/users/create-player/create-player.component.ts`
- Template: `.../create-player.component.html`

### Frontend APIs used

- UserManagementService.create(input) — send create DTO
- UserManagementService.update(id, input)

### Backend mapping

- Application service: Identity / UserManagement app service — CreateAsync, UpdateAsync.

### DB tables / entities referenced

- IdentityUsers
- OrganizationMemberships
- UserRoles

### Validations

- Frontend: required, email format, phone pattern, max lengths.
- Backend: uniqueness, permission to create in the organization, role assignment to "player".

### Edge cases & Notes

- If account creation should trigger welcome emails or onboarding flows, confirm and record requirements.

### Files referenced

- `.../users/create-player/create-player.component.ts`
- Backend: `src/IDOplay.Application/Identity/*` (UserManagement)
