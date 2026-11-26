# Modules/Employees/app/Http/Middleware

## Overview
Tenant-context hydration middleware (`UseOwnCompanyContext`) binding employee self-service portal requests to the authenticated collaborator's own company.

## Interface
- `UseOwnCompanyContext::__construct(TenantContext $tenantContext)` and `handle(Request $request, Closure $next): Response` [UseOwnCompanyContext.php:handle]

## Invariants
- Hydrates company context only when `$request->user()` is present, `!$this->tenantContext->hasTenant()`, and `!$this->tenantContext->isBypassed()`, querying `Employee::withoutGlobalScopes()->where('user_id', $user->id)->value('company_id')` [UseOwnCompanyContext.php:handle]

## Side Effects
- Mutates `TenantContext` via `$this->tenantContext->setCompanyId((int) $companyId)` when a company ID is found [UseOwnCompanyContext.php:handle]

## Verification
- Run: `php artisan test`
