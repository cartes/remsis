# Modules/Companies/resources/views/partials

## Overview
Reusable Blade partials embedded in company configuration and employee listing views: cost centers CRUD tab, 5-step employee creation wizard, employee payroll edit modal, and vacation/administrative-day requests inbox tab.

## Interface
- `cost_centers_tab.blade.php`: Renders cost centers table and modal with Alpine methods `openCreateModal`, `openEditModal`, `saveCostCenter`, and `deleteCostCenter` [cost_centers_tab.blade.php:saveCostCenter].
- `create_employee_wizard.blade.php`: Defines global `window.createEmployeeWizard()` Alpine component listening for `open-create-wizard.window`, validating RUT (`isValidRut`, `onRutInput`) and per-step fields (`validateStep`), and posting via Axios to `companies.employees.store` [create_employee_wizard.blade.php:createEmployeeWizard].
- `payroll_modal.blade.php`: Renders 6-tab (`personal`, `laboral`, `prevision`, `remuneracion`, `banco`, `emergencia`) employee payroll modal bound to parent Alpine state `showPayrollModal`, `selectedEmployee`, `errors`, and `handleProfilePhotoChange` [payroll_modal.blade.php:showPayrollModal].
- `requests_tab.blade.php`: Renders pending `VacationRequest` approvals (`companies.employees.vacations.approve`), pending `AdministrativeDayRequest` approve/reject controls (`companies.requests.approve`, `rejectingRequest`), and historical requests table [requests_tab.blade.php:pendingRequests].
- wizard: [./wizard/README.md](./wizard/README.md) - Five Blade step partials rendered sequentially inside the employee creation wizard modal, binding inputs to parent Alpine.js `form` and `errors` state.

## Invariants
- `createEmployeeWizard.validateStep()` requires `first_name`, `last_name`, valid `email`, `password` (>= 6 chars), and valid Chilean RUT check digit when provided in Step 1, plus `bank_id`, `bank_account_type`, and `bank_account_number` in Step 5 when `payment_method === 'transferencia'` [create_employee_wizard.blade.php:validateStep].
- `createEmployeeWizard.close()` refuses to close while `loading` is true, and HTTP 422 errors jump to the first failing step via `goToErrorStep()` [create_employee_wizard.blade.php:close] [create_employee_wizard.blade.php:submit].

## Side Effects
- Issues Axios `POST`/`PUT`/`DELETE` requests to `companies.cost-centers.*` and `companies.employees.store`, then reloads `window.location` on success [cost_centers_tab.blade.php:saveCostCenter] [create_employee_wizard.blade.php:submit].
- Submits `POST` forms to `companies.employees.vacations.approve` and `companies.requests.approve` [requests_tab.blade.php:route].

## Verification
- Run: `php artisan test`
