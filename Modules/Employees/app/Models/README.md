# Modules/Employees/app/Models

## Overview
Tenant-scoped Eloquent domain models for employees, versioned employment contracts, daily attendance, administrative day balances/requests/usages, vacation requests, medical leaves, employee documents, and audit logs.

## Interface
- `Employee` (uses `BelongsToTenant`, `HasFactory`) — constants `HEALTH_UNITS`, `APV_REGIMES`, `FAMILY_ALLOWANCE_BRACKETS`; relations (`user`, `company`, `ccaf`, `afp`, `isapre`, `bank`, `costCenter`, `employeeItems`, `payrolls`, `documents`, `logs`, `attendances`, `contracts`, `activeContract`, `vacationRequests`, `medicalLeaves`); `syncActiveContract()`, `full_name`, `completion_percentage` [Employee.php:Employee,syncActiveContract,activeContract]
- `EmploymentContract` (uses `BelongsToTenant`, `HasFactory`, `SoftDeletes`) — type/status/version/schedule constants, `scopeInForceOn`, `inForceFor(int $employeeId, $date)`, `isIndefinite()`, `isFixedTerm()`, `isActive()`, `overtimeHourlyFactor()`, `calculateOvertimeHourValueClp()` [EmploymentContract.php:EmploymentContract,inForceFor,overtimeHourlyFactor]
- `AttendanceRecord` (uses `BelongsToTenant`, `HasFactory`) — `$statusLabels`, `$justificationTypes`, `getFormattedOvertimeAttribute()` [AttendanceRecord.php:AttendanceRecord,$statusLabels,$justificationTypes]
- `AdministrativeDayRequest`, `AdministrativeDayUsage`, `EmployeeAdministrativeDayBalance` (all use `BelongsToTenant`) — administrative day request/usage/cycle balance models and relations [AdministrativeDayRequest.php:AdministrativeDayRequest,AdministrativeDayUsage.php:AdministrativeDayUsage,EmployeeAdministrativeDayBalance.php:EmployeeAdministrativeDayBalance]
- `VacationRequest` (uses `BelongsToTenant`) — `STATUS_*` and `ORIGIN_*` constants, `resolver()`, `status_label` [VacationRequest.php:VacationRequest]
- `MedicalLeave` (uses `BelongsToTenant`) — `TYPE_*`, `WORK_RELATED_TYPES`, `STATUS_*`, `RESOLUTION_STATUSES`, `PAYER_LABELS`, `previous()`, `effective_days`, `effectiveEndDate()`, `waiting_days` [MedicalLeave.php:MedicalLeave,getEffectiveDaysAttribute,effectiveEndDate]
- `EmployeeDocument` (`TYPE_LABELS`, `SIGNATURE_LABELS`, `download_url`) and `EmployeeLog` (`TYPE_*`, `$fieldLabels`, `$typeLabels`) (both use `BelongsToTenant`) [EmployeeDocument.php:EmployeeDocument,EmployeeLog.php:EmployeeLog]

## Invariants
- All 10 models enforce multi-tenant scoping via `BelongsToTenant` [Employee.php:BelongsToTenant,EmploymentContract.php:BelongsToTenant,MedicalLeave.php:BelongsToTenant,VacationRequest.php:BelongsToTenant]
- `Employee::syncActiveContract` returns null if `company_id` is empty or `employment_contracts` table is missing, clamps `weekly_hours <= 0` to `42`, rounds `base_salary` to 0 decimals, and preserves `valid_from` on `VERSION_AMENDMENT` rows [Employee.php:syncActiveContract]
- `EmploymentContract::inForceFor` bypasses global scopes, excludes soft-deleted rows, matches `valid_from <= date <= valid_until`, and picks latest by `valid_from DESC, id DESC`; `overtimeHourlyFactor` returns `0.0` for `SCHEDULE_ART_22` or `weekly_hours <= 0` [EmploymentContract.php:inForceFor,overtimeHourlyFactor]
- `MedicalLeave::getEffectiveDaysAttribute` returns `0` for `rejected`/`cancelled`, `min(authorized_days, days)` for `reduced`, else `days`; `waiting_days` is clamped `>= 0` [MedicalLeave.php:getEffectiveDaysAttribute,getWaitingDaysAttribute]

## Side Effects
- `Employee::syncActiveContract` writes to `employment_contracts` bypassing global scopes (`withoutGlobalScopes()`), updating the current contract or inserting a new `VERSION_CONTRACT` [Employee.php:syncActiveContract]
- `EmployeeDocument::getDownloadUrlAttribute` resolves storage URLs via `Storage::url($this->file_path)` [EmployeeDocument.php:getDownloadUrlAttribute]

## Verification
- Run: `php artisan test`
