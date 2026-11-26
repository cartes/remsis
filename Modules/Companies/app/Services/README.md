# Modules/Companies/app/Services

## Overview
Application service encapsulating transactional creation and updates of `Employee` and linked `User` records for a company.

## Interface
- `EmployeeService::createEmployee(array $data, Company $company): Employee`: Creates an active `User` with role `employee` and a linked `Employee` record inside a database transaction [EmployeeService.php:createEmployee].
- `EmployeeService::updateEmployee(Employee $employee, array $validatedData, ?string $newProfilePhotoPath): void`: Updates `Employee` fields and synchronizes `User` name, email, and `profile_photo` inside a database transaction [EmployeeService.php:updateEmployee].

## Invariants
- Both `createEmployee` and `updateEmployee` execute atomically inside `DB::transaction()` [EmployeeService.php:createEmployee] [EmployeeService.php:updateEmployee].
- Newly created employees default to `work_schedule_type = 'full_time'`, `health_system = 'fonasa'`, `health_contribution_unit = 'UF'`, `apv_regime = 'A'`, `salary_type = 'mensual'`, `payment_method = 'efectivo'`, `is_in_payroll = true`, and `status = 'active'` [EmployeeService.php:createEmployee].
- `updateEmployee` JSON-decodes `part_time_schedule` when passed as a string, strips `profile_photo` from the `Employee` payload, and only saves `User` when `name`, `email`, or `profile_photo` actually changed [EmployeeService.php:updateEmployee].

## Side Effects
- Inserts into `users`, Spatie `model_has_roles` (`assignRole('employee')`), and `employees`, and updates `employees` and `users` rows in the database [EmployeeService.php:createEmployee] [EmployeeService.php:updateEmployee].

## Verification
- Run: `php artisan test`
