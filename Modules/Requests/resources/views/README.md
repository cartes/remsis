# Modules/Requests/resources/views

## Overview
Blade view templates and layout components for the Requests module.

## Interface
- requests::index Blade view [index.blade.php:x-requests::layouts.master]
- components: [./components/README.md](./components/README.md) - Intermediate blueprint grouping Requests Blade components (layouts).

## Invariants
- Outputs config('requests.name') unescaped via {!! !!} [index.blade.php:config]

## Side Effects
- None

## Verification
- Run: `php artisan test`
