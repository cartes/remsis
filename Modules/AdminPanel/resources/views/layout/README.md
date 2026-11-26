# Modules/AdminPanel/resources/views/layout

## Overview
Legacy simplified AdminPanel Blade layout template yielding title and content sections.

## Interface
- admin.blade.php: Standalone HTML layout loading @vite(['resources/css/app.css', 'resources/js/app.js']), linking route('admin.users.index') and route('roles.index'), and yielding @yield('title') and @yield('content') [admin.blade.php:html]

## Invariants
- Requires named routes admin.users.index and roles.index to be registered when rendered [admin.blade.php:route]

## Side Effects
- None

## Verification
- Run: `php artisan test`
