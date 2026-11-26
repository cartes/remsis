# resources/views/layouts

## Overview
Core Blade layout shells for standard app, company workspace, guest authentication, and top navigation bar.

## Interface
- layouts.app (slots $header, $slot; defines Alpine toast store and window.toast) [app.blade.php:window.toast]
- layouts.company (expects $company, optional $activeTab, $dailyUf, $breadcrumbs, $slot, @stack('scripts'); defines window.toast and window.formatRut) [company.blade.php:window.formatRut]
- layouts.guest (slot $slot) [guest.blade.php:$slot]
- layouts.navigation (top nav + responsive menu with profile/logout) [navigation.blade.php:logout]

## Invariants
- layouts.company requires authenticated Auth::user() and $company model; conditionally shows users.manage and multi-company navigation links [company.blade.php:$company]
- layouts.company disables Turbo previews via turbo-cache-control=no-preview and sets data-turbo=false on logout forms [company.blade.php:turbo-cache-control]
- layouts.company keeps padding inside <main> inner wrapper so <x-sticky-actions> attaches to the viewport bottom [company.blade.php:main]

## Side Effects
- Reads and writes localStorage key sidebarCollapsed and mutates document.documentElement classes [company.blade.php:sidebarCollapsed]
- Executes Eloquent query $company->periods()->whereIn('status', ['draft', 'open', 'calculated']) during layout render [company.blade.php:$activePeriod]
- Registers global Alpine.store('toast'), window.toast, and window.formatRut, flashing Laravel session messages on DOMContentLoaded or turbo:load [app.blade.php:registerStore, company.blade.php:registerStore]

## Verification
- Run: `php artisan test`
