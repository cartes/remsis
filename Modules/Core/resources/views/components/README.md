# Modules/Core/resources/views/components

## Overview
Reusable Core Blade UI components including an Alpine.js remote searchable select input and the layouts subpackage.

## Interface
- searchable-select.blade.php: Blade component accepting @props(['name', 'label', 'value' => '', 'placeholder' => 'Buscar...', 'endpoint', 'initialLabel' => '']), emitting hidden input name={{ $name }}, listening for custom DOM event set-value ({detail: {id, label}}), and dispatching Alpine input event with selectedId [searchable-select.blade.php:props]
- layouts: [./layouts/README.md](./layouts/README.md) - Default master Blade component layout for Core module views.

## Invariants
- Triggers remote option lookup only when search.length >= 2 (debounced 300ms) and expects JSON array items with {id, code, name} keys [searchable-select.blade.php:fetchOptions] [searchable-select.blade.php:select]

## Side Effects
- Performs browser fetch(`${endpoint}?query=${encodeURIComponent(search)}`) HTTP GET requests and logs errors to console.error [searchable-select.blade.php:fetchOptions]

## Verification
- Run: `php artisan test`
