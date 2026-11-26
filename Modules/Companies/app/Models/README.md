# Modules/Companies/app/Models

## Overview
Eloquent domain models for the Companies module: `Company`, `CompanyAdministrativeDayPolicy`, and `CostCenter`.

## Interface
- `Company`: Constants `GRATIFICATION_SYSTEM_NONE`, `GRATIFICATION_SYSTEM_ART_47`, `GRATIFICATION_SYSTEM_ART_50`, `GRATIFICATION_SYSTEM_CONVENTIONAL`; route key `slug` (`getRouteKeyName`); methods `hasAdmin()`, `adminCount()`; relationships `tenant`, `users`, `administrators`, `bank`, `ccaf`, `mutual`, `employees`, `payrolls`, `costCenters`, `payrollPeriods`, `periods`, `economicActivity`, `administrativeDayPolicy`, `dayRequests`, `vacationRequests`, `taxableItems` [Company.php:Company].
- `CompanyAdministrativeDayPolicy`: Uses `BelongsToTenant`, casts `is_enabled` (boolean) and `days_per_cycle` (decimal:2), relation `company()` [CompanyAdministrativeDayPolicy.php:CompanyAdministrativeDayPolicy].
- `CostCenter`: Uses `BelongsToTenant`, relation `company()`, query scope `scopeActive` (`status = 'active'`) [CostCenter.php:CostCenter].

## Invariants
- `Company::booted()` enforces 1:1 `Company`↔`Tenant` ownership (`1 RUT, 1 empresa, 1 tenant`): throws `RuntimeException` if a `tenant_id` is already assigned to another company or if company `rut` conflicts with the assigned tenant's `rut` [Company.php:booted].
- `Company` automatically normalizes `rut` and `representante_rut` via `Rut::normalize`, defaults `name` from `razon_social`, and generates `slug` via `Str::slug` on create/update [Company.php:booted].
- `Company` uses `slug` as its Laravel route model binding key [Company.php:getRouteKeyName].
- `CompanyAdministrativeDayPolicy` and `CostCenter` are tenant-scoped via `BelongsToTenant` [CompanyAdministrativeDayPolicy.php:BelongsToTenant] [CostCenter.php:BelongsToTenant].

## Side Effects
- `Company::booted()` creates or reuses an orphan `Tenant` record during `creating`, updates `tenant.rut` if empty, and synchronizes `Tenant` `name`/`rut` during `updated` whenever `name`, `razon_social`, or `rut` changes [Company.php:booted].

## Verification
- Run: `php artisan test`
