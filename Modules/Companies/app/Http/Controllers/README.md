# Modules/Companies/app/Http/Controllers

## Overview
HTTP controllers for the Companies module managing company CRUD, tenant selection, dashboards, cost centers, LRE item catalogs, company users, employee payroll/attendance/documents, administrative day requests, and HR workflows (contract amendments, vacations, medical leaves).

## Interface
- `CompaniesController`: `index`, `create`, `store`, `show`, `edit`, `employees`, `update`, `editEssentials`, `updateEssentials`, `destroy`, `dashboard`, `transactions` [CompaniesController.php:CompaniesController].
- `CompanyEmployeeController`: `store`, `destroy`, `getPayroll`, `updatePayroll`, `search`, `edit`, `update`, `downloadPayroll`, `storeItem`, `updateItem`, `destroyItem`, `storeAttendance`, `destroyAttendance` [CompanyEmployeeController.php:CompanyEmployeeController].
- `CompanyItemsController`: `index`, `store`, `update`, `seedLreTemplate`, `destroy` [CompanyItemsController.php:CompanyItemsController].
- `CompanyRequestController`: `approve`, `reject` for `AdministrativeDayRequest` [CompanyRequestController.php:CompanyRequestController].
- `CompanySelectorController`: `index`, `select` for multi-company context switching [CompanySelectorController.php:CompanySelectorController].
- `CompanyUserController`: `index`, `store`, `update`, `destroy` for company-scoped admin/HR/accounting users and external delegation [CompanyUserController.php:CompanyUserController].
- `CostCenterController`: `index`, `store`, `update`, `destroy` for company cost centers [CostCenterController.php:CostCenterController].
- `EmployeeDocumentController`: `store`, `download`, `destroy` for employee PDF digital folder [EmployeeDocumentController.php:EmployeeDocumentController].
- `EmployeeHrController`: `storeAmendment`, `storeVacation`, `approveVacation`, `rejectVacation`, `cancelVacation`, `updateVacationSettings`, `storeMedicalLeave`, `resolveMedicalLeave`, `refreshMedicalLeaveSubsidy`, `cancelMedicalLeave` [EmployeeHrController.php:EmployeeHrController].

## Invariants
- All company-scoped mutations enforce `Gate::authorize` against `CompanyPolicy` abilities (`view`, `update`, `delete`, `manageUsers`, `manageEmployees`, `viewPayroll`, `calculatePayroll`, `manageRequests`, `manageDocuments`); creating companies (`create`/`store`) requires the `super-admin` role [CompaniesController.php:store] [CompanyEmployeeController.php:authorizeCompanyAccess].
- `CompaniesController::update` rejects changes to `days_per_cycle`, `unit`, or `cycle_type` on `administrativeDayPolicy` once any `AdministrativeDayUsage` exists in the current cycle [CompaniesController.php:update].
- `CompaniesController::index` redirects non-super-admins with zero accessible companies and personal portal access to `employee.profile.show`, and auto-redirects single-company users directly to `companies.dashboard` [CompaniesController.php:index].
- `CompanyEmployeeController::storeAttendance` and `destroyAttendance` forbid mutations when a `PayrollPeriod` with status `STATUS_CLOSED` or `STATUS_PAID` covers the target date [CompanyEmployeeController.php:storeAttendance] [CompanyEmployeeController.php:destroyAttendance].
- `CompanyEmployeeController::downloadPayroll` aborts with 404 unless `$payroll->employee_id`, `$employee->company_id`, and `$payroll->company_id` all match [CompanyEmployeeController.php:downloadPayroll].
- `CompanyItemsController::destroy` returns HTTP 422 if the `Item` has active `employeeItems`, and `update`/`destroy` abort with 403 on cross-company item access [CompanyItemsController.php:destroy].
- `CompanyUserController` blocks assigning/modifying/deleting `super-admin` accounts, restricts roles to `admin`, `contador`, `recursos-humanos`, creates an `Employee` record only when `is_in_payroll` is true, and deletes the global `User` on `destroy` only if no other companies remain [CompanyUserController.php:store] [CompanyUserController.php:destroy].
- `CostCenterController` enforces per-company uniqueness of `code` (HTTP 422 on collision) [CostCenterController.php:store] [CostCenterController.php:update].
- `EmployeeDocumentController` restricts uploads to PDF files up to 10 MB (`mimes:pdf|max:10240`) and aborts with 403 if `$document->employee_id !== $employee->id` [EmployeeDocumentController.php:store] [EmployeeDocumentController.php:download].
- `EmployeeHrController::storeAmendment` verifies `cost_center_id` belongs to `$company` (HTTP 422), and `refreshMedicalLeaveSubsidy` aborts with 422 if status is `STATUS_CANCELLED` [EmployeeHrController.php:storeAmendment] [EmployeeHrController.php:refreshMedicalLeaveSubsidy].

## Side Effects
- Mutates `companies`, `company_administrative_day_policies`, `company_taxable_item`, `cost_centers`, `items`, `lre_concepts_dictionary`, `users`, `company_user`, `employees`, `employee_items`, `employee_documents`, `attendance_records`, `administrative_day_requests`, `employment_contracts`, `vacation_requests`, and `medical_leaves` tables [CompaniesController.php:update] [CompanyItemsController.php:seedLreTemplate] [EmployeeHrController.php:storeVacation].
- Writes `selected_company_id` and `selected_tenant_id` into session and updates `TenantContext::setCompanyId` [CompaniesController.php:dashboard] [CompanySelectorController.php:select].
- Stores and deletes employee profile photos on the `public` storage disk (`companies/{id}/profile-photos`) and employee PDF documents on the `local` storage disk (`employee_documents/{employee_id}`) [CompanyEmployeeController.php:updatePayroll] [EmployeeDocumentController.php:store] [EmployeeDocumentController.php:destroy].
- Invokes `AdministrativeDayProvisioner::provisionCompany`, `EmploymentContractService::applyVersionInForce`, `AdministrativeDayBalanceService::getOrCreateBalance`, `LreConceptsSeeder::run`, and `PayslipService::pdf` [CompaniesController.php:update] [CompanyEmployeeController.php:edit] [CompanyItemsController.php:index].

## Verification
- Run: `php artisan test`
