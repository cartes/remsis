# Modules/Companies/resources/views/employees

## Overview
Main company employee profile view coordinating nine tabbed HR/payroll partials and Alpine.js state for item CRUD, notifications, and payslip modal display.

## Interface
- `edit.blade.php` (`companies::employees.edit`): Renders `<x-layouts.company>` profile shell with breadcrumbs, 9 tab buttons, Alpine state/actions (`saveItem`, `deleteItem`, `filteredCatalog`, `filteredItems`, `formatMoney`, `formatCLP`, `getMonthName`), and includes all nine partials from `companies::employees.partials.*` [edit.blade.php:x-data].
- partials: [./partials/README.md](./partials/README.md) - Nine Blade tab partials rendered inside the company employee profile view covering summary metrics, payroll concepts, contract version history, attendance, digital documents, vacations, medical leaves, payroll history, and audit logs.

## Invariants
- Initial active tab defaults to `session('active_tab', 'resumen')` [edit.blade.php:tab].
- `saveItem()` aborts without network request if `newItem.item_id` or `newItem.amount` is empty [edit.blade.php:saveItem].

## Side Effects
- Sends `POST` (`companies.employees.items.store`) and `DELETE` (`companies.employees.items.destroy`) JSON fetch requests with `X-CSRF-TOKEN` header [edit.blade.php:saveItem] [edit.blade.php:deleteItem].

## Verification
- Run: `php artisan test`
