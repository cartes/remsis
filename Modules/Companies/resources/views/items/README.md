# Modules/Companies/resources/views/items

## Overview
Interactive Alpine.js view for managing a company's payroll concepts catalog mapped to Chilean LRE DT concepts.

## Interface
- `index.blade.php` (`companies::items.index`): Renders `<x-layouts.company>` item catalog table and create/edit modal with Alpine methods `filteredItems`, `openCreate`, `openEdit`, `onSelectLreConcept`, `seedLreTemplate`, and `save` [index.blade.php:x-data].

## Invariants
- `onSelectLreConcept()` auto-maps `lreCatalog` classifications (`haber_imponible`, `haber_no_imponible`, `descuento_legal`, `descuento_judicial`, `descuento_voluntario`) and syncs `is_taxable`, `is_gratification_base`, and `is_overtime_base` flags [index.blade.php:onSelectLreConcept].
- `save()` sends `default_amount` as `null` whenever `assignment_type !== 'igual_para_todos'` [index.blade.php:save].

## Side Effects
- Sends `POST` (`companies.items.seed_lre`, `companies.items.store`) and `PATCH` (`companies.items.update`) JSON fetch requests with CSRF token [index.blade.php:seedLreTemplate] [index.blade.php:save].

## Verification
- Run: `php artisan test`
