# Modules/Users/resources/views

## Overview
Admin panel user management Blade view with searchable company filter, role/company summary badges, status toggles, and create/edit Alpine.js editor.

## Interface
- `index.blade.php` (`users::index`): Renders `<x-adminpanel::layouts.master>` user directory controlled by Alpine `useEditor()` with searchable company filter (`admin.users.index?company_id=...`), `edit(user.id)`, and `toggleStatus(user.id)` triggers [index.blade.php:useEditor].

## Invariants
- Status toggle buttons are suppressed for `super-admin` accounts, which always display a static `Siempre Activo` badge [index.blade.php:toggleStatus].

## Side Effects
- Navigates via `window.location.href` to `admin.users.index` with optional `company_id` query parameter and invokes Alpine status/edit actions [index.blade.php:filteredCompanies].

## Verification
- Run: `php artisan test`
