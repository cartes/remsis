# Modules/Payroll/resources/views/periods

## Overview
Blade views for payroll period management: admin company selector (`index_companies`), company period list with status transitions (`index`), creation form (`create`), and calculation wizard (`wizard`).

## Interface
- `create.blade.php` — period creation form posting to `companies.payroll-periods.store` with Alpine `periodForm()` date auto-updater [create.blade.php:4,27,188-200]
- `index.blade.php` — paginated period table with year filter and Alpine `periodManager()` (`filterByYear`, `updateStatus`) [index.blade.php:4,165-200]
- `index_companies.blade.php` — admin company list linking to `payroll-periods.byCompany` [index_companies.blade.php:23-42]
- `wizard.blade.php` — calculation wizard with `companies.payroll-periods.calculate` POST trigger, cost-center GET filter, and Alpine modal state for manual detail concepts (`CO01`, `SC01`, `BI01`, `AG01`) [wizard.blade.php:30-55,99-110]

## Invariants
- `create.blade.php` constrains `year` (`2020..2050`), `month` (`1..12`), required `start_date`/`end_date`, `notes` (`maxlength="1000"`), and `@csrf` [create.blade.php:29,38-146]
- `index.blade.php` limits wizard links to `draft|open|calculated`, restricts UI transitions (`draft -> open`, `open|calculated -> closed`, `closed -> paid`), and requires `confirm(...)` before dispatching [index.blade.php:103-129,176]
- `wizard.blade.php` shows header recalculate form only for `draft|open|calculated` and empty-state calculate form only for `draft|open`, both `@csrf` protected [wizard.blade.php:29-33,84-89]

## Side Effects
- Submits `POST` to `companies.payroll-periods.store` and `companies.payroll-periods.calculate`, auto-submits `GET` cost-center filter, redirects via `window.location.href` on year change, and sends `PATCH /companies/{id}/payroll-periods/{periodId}/status` followed by page reload on success [create.blade.php:27,index.blade.php:169-199,wizard.blade.php:30-55]

## Verification
- Run: `php artisan test`
