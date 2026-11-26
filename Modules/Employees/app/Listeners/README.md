# Modules/Employees/app/Listeners

## Overview
Event listener (`NotifyCompanyAdmins`) notifying company administrators and super-admins via application logs when an administrative day is requested.

## Interface
- `NotifyCompanyAdmins::handle(AdministrativeDayRequested $event): void` [NotifyCompanyAdmins.php:handle]

## Invariants
- No-ops if `$event->request->employee` or `$event->request->company` is null [NotifyCompanyAdmins.php:handle]
- Resolves unique recipients (`unique('id')`) combining company users (via `company_id` or `companies` pivot) with roles `['admin', 'recursos-humanos', 'contador']` and all `super-admin` users [NotifyCompanyAdmins.php:handle]

## Side Effects
- Writes one `Log::info(...)` entry per unique admin recipient with admin identity, employee `full_name`, `requested_date` (`d/m/Y`), and request notes [NotifyCompanyAdmins.php:handle]

## Verification
- Run: `php artisan test`
