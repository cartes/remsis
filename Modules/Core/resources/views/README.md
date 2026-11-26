# Modules/Core/resources/views

## Overview
Core Blade views containing the scaffold index page and reusable Core UI/layout components.

## Interface
- index.blade.php: Default Core view wrapping content in <x-core::layouts.master> and rendering config('core.name') [index.blade.php:master]
- components: [./components/README.md](./components/README.md) - Reusable Core Blade UI components including an Alpine.js remote searchable select input and the layouts subpackage.

## Invariants
- None

## Side Effects
- None

## Verification
- Run: `php artisan test`
