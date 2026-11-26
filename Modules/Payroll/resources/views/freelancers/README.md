# Modules/Payroll/resources/views/freelancers

## Overview
Company-scoped Freelancers listing Blade view (`index.blade.php`) with debounced live search, Alpine state factory, and modal partial integration.

## Interface
- `index.blade.php` — wraps `<x-layouts.company :company="$company" activeTab="honorarios">`, expects `$company`, `$freelancers`, `$banks`, includes `@include('payroll::freelancers.partials.details_modal')`, and defines `window.freelancersComponent()` [index.blade.php:1-199]
- partials: [./partials/README.md](./partials/README.md) - Alpine.js modal partial (`details_modal.blade.php`) for creating/editing freelancer profiles and managing their honorario receipt history.

## Invariants
- Live search only queries `companies.freelancers.search` when `searchTerm.length >= 3` (debounced 300ms); client defaults set `default_retention_rate = 13.75`, `is_active = true`, `receiptForm.issuer = 'freelancer'`, `receiptForm.status = 'pending'` [index.blade.php:16,162-178,189-194]

## Side Effects
- Sends HTTP `GET` request via `axios.get` to `route('companies.freelancers.search', $company)` [index.blade.php:196]

## Verification
- Run: `php artisan test`
