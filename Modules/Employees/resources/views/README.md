# Modules/Employees/resources/views

## Overview
Top-level Employees Blade views (`edit.blade.php` admin ficha, `index.blade.php` scaffold) and nested layout/profile view directories.

## Interface
- `edit.blade.php` — wraps `<x-layouts.company :company="$employee->company" activeTab="employees">`, renders breadcrumbs (`companies.index`, `companies.dashboard`, `companies.employees`), Alpine tabs (`resumen`, `previsional`, `laboral`, `historial`), searchable nationality picker, and flash/error banners [edit.blade.php:1-200]
- `index.blade.php` — wraps `<x-employees::layouts.master>` and prints `config('employees.name')` [index.blade.php:1-5]
- components: [./components/README.md](./components/README.md) - Intermediate blueprint grouping Blade UI components for the Employees module.
- profile: [./profile/README.md](./profile/README.md) - Collaborator self-service portal Blade views (`show.blade.php`) and reusable tab partials (`_items_tab`, `_locked_tab`, `_vacations_tab`) with Alpine.js navigation.

## Invariants
- URL hash tab initialization in `edit.blade.php` is restricted to `['resumen', 'previsional', 'laboral', 'historial']` [edit.blade.php:121]
- Completion progress bar thresholds: `>= 80` emerald, `>= 50` amber, `< 50` rose [edit.blade.php:76]

## Side Effects
- Mutates `window.location.hash` on tab switches and schedules a 4000ms `setTimeout` to dismiss flash alerts [edit.blade.php:125,153]

## Verification
- Run: `php artisan test`
