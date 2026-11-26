# Modules/Employees/app/Http/Controllers

## Overview
HTTP controllers for administrative employee profile editing (`EmployeesController`) and the authenticated collaborator self-service portal (`EmployeeHomeController`, `EmployeeRequestController`, `EmployeeVacationController`).

## Interface
- `EmployeeHomeController` (`index`, `create`, `store`, `show`, `payslip`, `document`, `edit`, `update`, `destroy`) — loads collaborator profile, balances, issued payslips, active items (`haberes`/`descuentos`/`creditos`), vacations, and documents; streams/downloads own payslip PDF and local documents [EmployeeHomeController.php:show,payslip,document]
- `EmployeeRequestController` (`store`, `cancel`) — creates and cancels pending `AdministrativeDayRequest` records for the logged-in employee [EmployeeRequestController.php:store,cancel]
- `EmployeeVacationController` (`store`, `cancel`) — submits employee-origin `VacationRequest` via `VacationService::request` and cancels pending requests [EmployeeVacationController.php:store,cancel]
- `EmployeesController` (`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`) — redirects `show` to `employees.edit`; renders admin ficha (`edit`) and dispatches sectioned updates (`personales`, `previsional`, `laboral`) [EmployeesController.php:show,edit,update]

## Invariants
- `EmployeeHomeController::show` and `EmployeeRequestController::store` abort 403 unless `auth()->user()?->hasPersonalPortalAccess()` is true [EmployeeHomeController.php:show,EmployeeRequestController.php:store]
- Portal controllers resolve the caller's own `Employee` via `withoutGlobalScopes()` and abort 403 when missing; payslips are restricted to `Payroll::issued()` (`closed`/`paid`) and documents must exist on the `local` disk (404 otherwise) [EmployeeHomeController.php:currentEmployee,ownPayslips,document]
- `EmployeeRequestController::store` requires `requested_date` (`required|date|after_or_equal:today`), rejects duplicate `(employee_id, requested_date)` in any status, existing `AttendanceRecord`, `closed`/`paid` `PayrollPeriod` covering the date, inactive company policy, or `($balance->available_units - $pendingCount) < 1`; `cancel` requires `pending` status and open payroll period [EmployeeRequestController.php:store,cancel]
- `EmployeeVacationController::store` validates `start_date >= today`, `end_date >= start_date`, `notes <= 500` in error bag `'vacation'`; `cancel` requires ownership and `STATUS_PENDING` [EmployeeVacationController.php:store,cancel]
- `EmployeesController` enforces `Gate::authorize('view', $employee->company)` on `edit` and `Gate::authorize('manageEmployees', $employee->company)` on `update` when company is set, validates sections inline (`rut` unique ignoring self, `birth_date < today`, enums for `gender`/`health_system`/`contract_type`/`health_contribution_unit`/`apv_regime`/`salary_type`), and clears `isapre_id`/`health_contribution` when `health_system === 'fonasa'` [EmployeesController.php:edit,update,updatePersonal,updatePrevisional,updateLaboral]

## Side Effects
- Lazy-creates `EmployeeAdministrativeDayBalance` via `AdministrativeDayBalanceService::getOrCreateBalance` in `EmployeeHomeController::show` and `EmployeeRequestController::store` [EmployeeHomeController.php:show,EmployeeRequestController.php:store]
- Generates/streams payslip PDF via `PayslipService::pdf` and downloads local files via `Storage::disk('local')->download` [EmployeeHomeController.php:payslip,document]
- Inserts/cancels `AdministrativeDayRequest` and dispatches `AdministrativeDayRequested` event [EmployeeRequestController.php:store,cancel]
- Creates/cancels `VacationRequest` rows and updates `Employee` records (triggering `EmployeeObserver`) plus writes session flash keys (`success`, `error`, `active_tab`, `portal_tab`) [EmployeeVacationController.php:store,cancel,EmployeesController.php:update]

## Verification
- Run: `php artisan test`
