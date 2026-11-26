# Modules/Employees/resources/views/profile

## Overview
Collaborator self-service portal Blade views (`show.blade.php`) and reusable tab partials (`_items_tab`, `_locked_tab`, `_vacations_tab`) with Alpine.js navigation.

## Interface
- `show.blade.php` — wraps `<x-adminpanel::layouts.master>`, expects `$employee` and `$user`, renders breadcrumbs (`companies.index`, `companies.dashboard`, `companies.employees`), completion meter, and Alpine tabs (`resumen`, `perfil`, `haberes`/`descuentos`/`creditos`, `liquidaciones`, etc.) [show.blade.php:1-200]
- `_items_tab.blade.php` — expects `$tab`, `$title`, `$rows`, `$emptyTitle`, `$emptyText`; formats amounts by `unit` (`UF`, `UTM`, `PERCENTAGE`, CLP) [_items_tab.blade.php:2-35]
- `_locked_tab.blade.php` — expects `$icon`, `$title`, `$desc` for placeholder tabs [_locked_tab.blade.php:8-23]
- `_vacations_tab.blade.php` — expects `$vacationBalance`, `$vacations`, `$errors` (`vacation` bag), invokes `VacationService::formatDays`, and binds POST forms to `employee.vacations.store` and `employee.vacations.cancel` [_vacations_tab.blade.php:1-108]

## Invariants
- Vacation balance, request form, and history render only when `$vacationBalance && $vacationBalance['has_hire_date']` [_vacations_tab.blade.php:28-33]
- Vacation request form enforces required `start_date`/`end_date` with `min="{{ now()->toDateString() }}"`, `notes` `maxlength="500"`, and `@csrf`; cancel button renders only when `$vacation->status === 'pending'` [_vacations_tab.blade.php:55-100]
- Completion progress bar thresholds: `>= 80` emerald, `>= 50` amber, `< 50` red [show.blade.php:101-105]

## Side Effects
- Submits HTTP POST forms to `route('employee.vacations.store')` and `route('employee.vacations.cancel', $vacation->id)` [_vacations_tab.blade.php:55,96]
- Reads `Storage::url($user->profile_photo)` and session flash state (`portal_tab`, `success`, `old()`) [show.blade.php:33,54]

## Verification
- Run: `php artisan test`
