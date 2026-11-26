# Modules/AdminPanel/resources/views/components

## Overview
Reusable AdminPanel Blade components including the Alpine.js user profile dropdown tooltip and the layouts subpackage.

## Interface
- profile-tooltip.blade.php: Alpine.js dropdown displaying authenticated user initials, name, primary Spatie role, email, route('profile.edit') link, and CSRF-protected POST route('logout') button [profile-tooltip.blade.php:div]
- layouts: [./layouts/README.md](./layouts/README.md) - Master Blade layout component providing the AdminPanel application shell, responsive sidebar navigation, role-gated settings menu, and authenticated user profile/logout footer.

## Invariants
- Assumes auth()->user() is non-null when computing user initials, role, and email [profile-tooltip.blade.php:auth()->user()]

## Side Effects
- Renders a POST logout form targeting route('logout') with @csrf [profile-tooltip.blade.php:logout]

## Verification
- Run: `php artisan test`
