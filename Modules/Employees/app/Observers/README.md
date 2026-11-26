# Modules/Employees/app/Observers

## Overview
Eloquent observer (`EmployeeObserver`) syncing active employment contracts and recording structured field-level change audits to `EmployeeLog`.

## Interface
- `EmployeeObserver::created(Employee $employee): void` and `updated(Employee $employee): void` [EmployeeObserver.php:created,updated]

## Invariants
- Excludes `['updated_at', 'created_at', 'remember_token']` from change auditing and skips log insertion when no other fields changed [EmployeeObserver.php:$ignoredFields,updated]
- Classifies log `type` with priority: `$remuneracionFields` -> `TYPE_REMUNERACION`, else `$contratoFields` -> `TYPE_CONTRATO`, else `TYPE_AUDITORIA`, reading pre-save values via `$employee->getOriginal($key)` [EmployeeObserver.php:determineType,updated]

## Side Effects
- Calls `$employee->syncActiveContract()` on both `created` and `updated` and inserts `EmployeeLog` records attributed to `auth()->id()` [EmployeeObserver.php:created,updated]

## Verification
- Run: `php artisan test`
