# app/Http/Middleware

## Overview
HTTP middleware enforcing employee separation from admin routes and resolving/clearing per-request TenantContext.

## Interface
- BlockEmployeeOnAdmin::handle(Request, Closure): Response [BlockEmployeeOnAdmin.php:handle]
- ResolveTenantContext::handle(Request, Closure): Response [ResolveTenantContext.php:handle]

## Invariants
- Redirects employee-only users (without ADMIN_ROLES or super-admin) accessing admin/* to employee.profile.show [BlockEmployeeOnAdmin.php:handle]
- Bypasses tenant scoping for super-admin users [ResolveTenantContext.php:handle]
- Aborts with 401 for unauthenticated or 403 for unauthorized access to route {company} [ResolveTenantContext.php:handle]
- Always clears TenantContext in a finally block after request handling [ResolveTenantContext.php:handle]

## Side Effects
- Queries Company without global scopes to resolve {company} by slug or numeric id [ResolveTenantContext.php:handle]
- Mutates singleton TenantContext state (bypass, setCompanyId, initializeForUser, clear) [ResolveTenantContext.php:handle]

## Verification
- Run: `php artisan test`
