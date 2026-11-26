# Modules/Users/app/Http/Controllers

## Overview
HTTP controllers for global/admin user management, status toggling, multi-company attachment, and role listing in the Users module.

## Interface
- `RoleController`: `index` (lists all Spatie `Role` records to `users::roles.index`), `create`, `store`, `show`, `edit`, `update`, `destroy` (stubbed mutators) [RoleController.php:RoleController].
- `UserController`: `index`, `create`, `store`, `show`, `edit`, `update`, `destroy`, `showJson`, `toggleStatus`, `attachCompany`, plus protected helpers `authorizeManagedUser` and `authorizeCompanyAssignment` [UserController.php:UserController].

## Invariants
- `UserController::index` scopes visible users and companies to `$auth`'s accessible companies for non-super-admins and aborts with 403 if an unauthorized `company_id` filter is passed [UserController.php:index].
- Non-super-admins cannot assign the `super-admin` role, cannot manage `super-admin` targets, and must hold `users.manage` permission on an overlapping company (`authorizeManagedUser`, `authorizeCompanyAssignment`) [UserController.php:store] [UserController.php:authorizeManagedUser] [UserController.php:authorizeCompanyAssignment].
- `UserController::attachCompany` returns HTTP 403 unless target has one of `admin`, `employee`, `contador`, `recursos-humanos`, or `multi-company`, and creates/updates an `Employee` record only when `!$isExternal` and the user has no conflicting employment in another company [UserController.php:attachCompany].
- On `update`, `super-admin` runs `$user->companies()->sync(...)` while non-super-admins use `syncWithoutDetaching(...)` to avoid revoking unrelated company memberships [UserController.php:update].

## Side Effects
- Creates, updates, toggles `status`, and deletes `User` records, syncs Spatie roles, updates `company_user` pivot memberships (`role`, `permissions`, `is_external`, `delegated_by`), and creates/updates/deletes `Employee` records [UserController.php:store] [UserController.php:update] [UserController.php:destroy] [UserController.php:attachCompany].

## Verification
- Run: `php artisan test`
