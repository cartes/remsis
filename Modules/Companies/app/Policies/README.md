# Modules/Companies/app/Policies

## Overview
Authorization policy defining tenant- and permission-scoped abilities for `Company` resources.

## Interface
- `CompanyPolicy`: `before`, `viewAny`, `view`, `update`, `delete`, `manageUsers`, `manageEmployees`, `viewPayroll`, `calculatePayroll`, `approvePayroll`, `manageRequests`, `manageDocuments` [CompanyPolicy.php:CompanyPolicy].

## Invariants
- `before()` grants universal bypass to users with the `super-admin` role [CompanyPolicy.php:before].
- `delete()` always returns `false` for non-super-admins so only `super-admin` can delete a company/tenant [CompanyPolicy.php:delete].
- All operational abilities require both `$user->canAccessCompany($company)` and the corresponding company permission (`company.manage`, `users.manage`, `employees.manage`, `payroll.view`, `payroll.calculate`, `payroll.approve`, `requests.manage`, `documents.manage`) [CompanyPolicy.php:update] [CompanyPolicy.php:manageDocuments].

## Side Effects
- None

## Verification
- Run: `php artisan test`
