# Modules/Employees/resources/views/components/layouts

## Overview
Provides the base HTML Blade layout component (`master.blade.php`) for standalone views in the Employees module.

## Interface
- Blade layout `master.blade.php` rendering `{{ $slot }}` with optional `$description`, `$keywords`, and `$author` meta props [master.blade.php:$slot]
- Exposes locale via `app()->getLocale()`, CSRF meta tag via `csrf_token()`, and title prefix `Employees Module - {{ config('app.name', 'Laravel') }}` [master.blade.php:csrf_token]

## Invariants
- None

## Side Effects
- Loads external Figtree stylesheet from `https://fonts.bunny.net` on browser render [master.blade.php:fonts.bunny.net]

## Verification
- Run: `php artisan test`
