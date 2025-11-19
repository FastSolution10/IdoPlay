## Brief / Purpose

Document the Users List component (general users) which supports searching, filtering, paging, and quick actions for user accounts (including players/coaches/admins depending on filters/permissions).

## Business

### Full picture (business perspective)

- Actors: Organization Admin, Support Staff
- Primary outcome: find and manage user accounts (players, coaches, staff) to maintain accurate contact and membership information.

### Description

Generic users list with filtering on name, username, email, and active state. Supports pagination and quick actions such as activate/deactivate, and navigate to edit/create user forms.

### Roles

- Organization Admin
- Support Staff (read or limited write)

### Acceptance criteria

1. Filters and paging function and present correct counts.
2. Activate/deactivate actions call backend and surface success/failure.
3. Navigation to create/edit preserves list state on return.

### Business edge cases

- Users belonging to multiple organizations should surface membership contexts.

## Technical

### Full picture & component location

- Component: `IDOPlay-ForntEnd/angular/src/app/users/users-list/users-list.component.ts`
- Template: `.../users-list.component.html`

### Frontend APIs used

- UserListService.getList(input) or a shared UserManagement service.
- UserService.activate(userId) / deactivate(userId)

### Backend mapping

- App service(s): Identity / UserManagement app service with GetListAsync, ActivateAsync, DeactivateAsync.

### DB tables / entities referenced

- IdentityUsers
- OrganizationMemberships
- UserRoles

### Validations

- Filters: sanitized and length-limited before sending to server.
- Activate/deactivate: server checks permissions and data integrity.

### Edge cases & Notes

- Large result sets: prefer server-side filtering and paging.
- If soft-delete is used, clarify if list shows deleted users or not.

### Files referenced

- `.../users/users-list/users-list.component.ts`
- `.../users/create-player/create-player.component.ts`
- Backend: `src/IDOplay.Application/Identity/*`
