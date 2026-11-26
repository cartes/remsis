# Modules/Companies/resources/views

## Overview
Top-level Blade views for company listing, selection, two-step creation, dashboard, multi-section configuration, employee roster, cost centers, essentials edit, and financial transactions.

## Interface
- `index.blade.php` (`companies::index`): Lists accessible companies with links to `companies.create`, `companies.dashboard`, `companies.edit`, and `companies.employees` [index.blade.php:companies].
- `select.blade.php` (`companies::select`): Multi-company selector posting to `companies.selected` [select.blade.php:companies.selected].
- `create.blade.php` (`companies::create`): Two-step Alpine `companyCreate()` form for essential RUT/razón social (with SII lookup) followed by tabbed details (`ident`, `dir`, `remu`, `banco`, `rep`, `meta`) [create.blade.php:companyCreate].
- `dashboard.blade.php` (`companies::dashboard`): Company KPIs, active `PayrollPeriod` wizard shortcut, quick links, and blocking `Admin Required` modal posting to `companies.users.store` when `!$hasAdmin` [dashboard.blade.php:showAdminModal].
- `edit.blade.php` (`companies::edit`): Multi-section (`company-data`, `remunerations`) Alpine `companyForm` configuration view with schedule hour discrepancy calculation (`calculateScheduleHours`, `hoursDiscrepancy`), SII lookup (`consultSii`), and essentials modal (`updateEssentials`) [edit.blade.php:companyForm].
- `employees.blade.php` (`companies::employees`): Employee roster with debounced search (`fetchEmployeesSearch`), `open-create-wizard` trigger, `adminCount === 0` alert, and `removeEmployee` action [employees.blade.php:employeeComponent].
- `cost_centers.blade.php` (`companies::cost_centers`): Standalone cost centers CRUD view with Alpine modal (`saveCostCenter`, `deleteCostCenter`) [cost_centers.blade.php:saveCostCenter].
- `essentials_edit.blade.php` (`companies::essentials_edit`): Dedicated form submitting `PUT` to `companies.essentials.update` [essentials_edit.blade.php:companies.essentials.update].
- `transactions.blade.php` (`companies::transactions`): Financial movements placeholder view [transactions.blade.php:activeTab].
- components: [./components/README.md](./components/README.md) - Intermediate blueprint grouping Blade component views for the Companies module.
- employees: [./employees/README.md](./employees/README.md) - Main company employee profile view coordinating nine tabbed HR/payroll partials and Alpine.js state for item CRUD, notifications, and payslip modal display.
- items: [./items/README.md](./items/README.md) - Interactive Alpine.js view for managing a company's payroll concepts catalog mapped to Chilean LRE DT concepts.
- partials: [./partials/README.md](./partials/README.md) - Reusable Blade partials embedded in company configuration and employee listing views: cost centers CRUD tab, 5-step employee creation wizard, employee payroll edit modal, and vacation/administrative-day requests inbox tab.
- users: [./users/README.md](./users/README.md) - Company-scoped users and access management Blade view listing company administrators, accountants, and HR operators with create/edit modal and delete controls.

## Invariants
- In `dashboard.blade.php`, the `Admin Required` modal renders automatically when `!$hasAdmin` and exposes a dismiss button only to `super-admin` users [dashboard.blade.php:showAdminModal].
- In `edit.blade.php`, `activeTab` is constrained to `companyDataTabs` (`ident`, `dir`) or `remunerationTabs` (`remu`, `requests`, `cost-centers`, `banco`, `rep`, `meta`) and synced to URL query parameters via `window.history.replaceState` [edit.blade.php:init].
- In `create.blade.php`, detail tabs remain hidden until `companyId` is populated after saving essential data [create.blade.php:companyId].

## Side Effects
- Issues Axios `GET` (`sii.consultar-rut`), `POST`/`PUT`/`DELETE` (`companies.cost-centers.*`, `companies.essentials.update`) calls and reloads `window.location` on mutations [edit.blade.php:consultSii] [edit.blade.php:updateEssentials] [cost_centers.blade.php:saveCostCenter].
- Submits `POST`/`PUT` forms to `companies.selected`, `companies.users.store`, and `companies.essentials.update` [select.blade.php:route] [dashboard.blade.php:route] [essentials_edit.blade.php:route].
- Queries `$company->periods()` inline in `dashboard.blade.php` to locate the latest active `PayrollPeriod` [dashboard.blade.php:activePeriod].

## Verification
- Run: `php artisan test`
