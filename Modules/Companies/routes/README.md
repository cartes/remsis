# Modules/Companies/routes

## Overview
Web and API route definitions for the Companies module, including company CRUD, selector, employees, HR workflows, documents, LRE items catalog, cost centers, company users, and nested payroll periods.

## Interface
- `api.php`: Registers `apiResource('companies', CompaniesController::class)` under `auth:sanctum` and prefix `v1` (named `api.companies.*` via `RouteServiceProvider`) [api.php:apiResource].
- `web.php`: Registers authenticated, scoped-binding web routes (`select-company`, `companies.*`, `companies.essentials.*`, `companies.employees.*`, `companies.employees.payrolls.pdf`, `companies.employees.attendance.*`, `companies.requests.*`, `companies.employees.contracts.amend`, `companies.employees.vacations.*`, `companies.employees.medical-leaves.*`, `companies.employees.documents.*`, `companies.employees.items.*`, `companies.items.*`, `companies.cost-centers.*`, `companies.dashboard`, `companies.transactions`, `companies.users.*`, and nested `companies.payroll-periods.*` handled by `PayrollPeriodController`) [web.php:scopeBindings].

## Invariants
- All `web.php` routes run inside `Route::middleware(['auth'])->scopeBindings()` so nested route parameters (`{employee}`, `{attendance}`, `{dayRequest}`, `{vacationRequest}`, `{medicalLeave}`, `{document}`, `{employeeItem}`, `{item}`, `{costCenter}`, `{period}`) are scoped to their parent `{company}`/`{employee}` [web.php:scopeBindings].
- All `api.php` routes require `auth:sanctum` authentication under `/api/v1` [api.php:auth:sanctum].

## Side Effects
- Registers HTTP route definitions into Laravel's router during `RouteServiceProvider::map()` [api.php:Route] [web.php:Route].

## Verification
- Run: `php artisan test`
