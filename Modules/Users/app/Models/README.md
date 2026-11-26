# Modules/Users/app/Models

## Overview
Authenticatable `User` Eloquent model providing Spatie roles, multi-company contextual memberships (`company_user`), personal portal access detection, and per-company/per-tenant RBAC permission resolution.

## Interface
- `User`: Constants `ADMIN_ROLES` (`admin`, `contador`, `recursos-humanos`, `multi-company`) and `DEFAULT_ROLE_PERMISSIONS`; relationships `tenant`, `company`, `employee`, `companies`; accessor `getProfilePhotoUrlAttribute`; authorization/membership methods `hasPersonalPortalAccess`, `belongsToCompany`, `hasAdministrativeMembership`, `getAllCompanies`, `canAccessCompany`, `roleInCompany`, `permissionsInCompany`, `hasCompanyPermission`, `canAccessTenant` [User.php:User].

## Invariants
- Uses `guard_name = 'web'`, hides `password`/`remember_token`, casts `password` as `hashed` and `metadata` as `array`, appends `profile_photo_url`, and eager-loads `['employee.company', 'roles']` on every query [User.php:$with] [User.php:$casts].
- `canAccessCompany()` and `canAccessTenant()` always return `true` for `super-admin` and strictly deny pure `employee` accounts (without `ADMIN_ROLES` or administrative `company_user` membership) from administrative company/tenant access [User.php:canAccessCompany] [User.php:canAccessTenant].
- `permissionsInCompany()` prioritizes explicit `company_user.permissions` pivot JSON over `DEFAULT_ROLE_PERMISSIONS` fallback [User.php:permissionsInCompany].
- `hasPersonalPortalAccess()` returns `true` for users with an `Employee` link or `employee` role, excluding external outsourcing operators without an `Employee` record [User.php:hasPersonalPortalAccess].

## Side Effects
- `User::booted()` `saving` hook queries `Company` (without global scopes) whenever `company_id` is set and dirty or `tenant_id` is empty, synchronizing `user.tenant_id` to match the company's `tenant_id` [User.php:booted].

## Verification
- Run: `php artisan test`
