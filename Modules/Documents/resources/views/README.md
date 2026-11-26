# Modules/Documents/resources/views

## Overview
Blade view templates and layout components for the Documents module.

## Interface
- documents::index Blade view [index.blade.php:x-documents::layouts.master]
- components: [./components/README.md](./components/README.md) - Intermediate blueprint grouping Documents Blade components (layouts).

## Invariants
- Outputs config('documents.name') unescaped via {!! !!} [index.blade.php:config]

## Side Effects
- None

## Verification
- Run: `php artisan test`
