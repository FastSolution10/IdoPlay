## Brief / Purpose

Provide the product and engineering teams a clear user story for the Coaches List UI component. This component lets organization admins and group managers search, filter, paginate, and change activation status of coaches available in the system.

## Business

### Full picture (business perspective)

- Actors: Organization Admin, Group Manager
- Primary outcome: find and manage coaches (activate/deactivate) so groups can be staffed with available, verified coaches.
- Success criteria: Admins can discover coaches using filters, view coach details, and toggle active status without losing context (paging/filter state preserved).

### Description

The Coaches list component displays a paginated list of users with the "coach" role. It supports filtering by name, email, username and active status. Admins can activate or deactivate coaches and navigate to create/edit coach screens.

### Roles

- Organization Admin
- Group Manager (read-only or limited write depending on permissions)

### Acceptance criteria

1. The list loads with default paging and sorting.
2. Filters (name, email, username, isActive) narrow results client-side or via API and reset paging to page 1.
3. Pagination works and loading indicators show while fetching data.
4. Activating/deactivating a coach calls the appropriate backend endpoint and shows success/error toast messages.
5. Navigation to coach details / edit or create screen works and preserves list state on return.

### Business edge cases

- Large result sets should still be searchable and paginated.
- Deleting or deactivating a coach who is assigned to future group sessions should either be blocked by server-side validation or recorded with a warning.

## Technical

### Full picture & component location

- Frontend component: `IDOPlay-ForntEnd/angular/src/app/coaches/coaches-list/coaches-list.component.ts`
- Template: `.../coaches-list/coaches-list.component.html`
- Purpose: list & manage coach user accounts for an organization.

### Frontend APIs used

- UserListService.getList(input) or UserManagementService.getUsers — to fetch paged coach users.
- UserService.activate(userId) / UserService.deactivate(userId) — toggle active status.
- Router navigation to create/edit coach components.

### Backend mapping

- Likely application services:
  - `UserManagement` or `Identity` app service (e.g., UserAppService / UserManagementAppService) — methods: GetListAsync, ActivateAsync, DeactivateAsync, GetAsync.
- Server responsibilities: apply authorization, ensure role=coach filter, maintain audit logs, prevent deactivation when constraints exist (if applicable).

### DB tables / entities referenced

- IdentityUsers (users)
- OrganizationMemberships
- UserRoles (linking users to coach role)
- GroupCoaches (if assigned)

### Validations (frontend and server)

- Filters: safe strings up to reasonable lengths.
- Activate/Deactivate: server verifies the user exists and caller has permission; returns an error if user cannot be changed.

### Edge cases & Notes for QA/Dev

- Race: two admins toggling active status concurrently — server should be authoritative; client should refresh row on success.
- Permission denied responses must be surfaced as user-friendly errors.
- If backend supports soft-delete, ensure list indicates deleted/inactive state clearly.

### Files referenced

- `.../coaches/coaches-list/coaches-list.component.ts`
- `.../coaches/create-coach/create-coach.component.ts` (for navigation)
- Backend: `src/IDOplay.Application/Identity/*` or related user management app services
