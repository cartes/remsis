# Modules/Payroll/app/Providers

## Overview
Laravel service providers bootstrapping Payroll module configuration, translations, views, Blade components, migrations, event discovery, and web/API routes.

## Interface
- `PayrollServiceProvider` (`boot`, `register`, `registerTranslations`, `registerViews`, `provides`) — loads migrations, translations, views, Blade component namespace `'payroll'`, and merges config [PayrollServiceProvider.php:boot,register,registerViews]
- `EventServiceProvider` (`$listen = []`, `$shouldDiscoverEvents = true`, no-op `configureEmailVerification`) [EventServiceProvider.php:$listen,$shouldDiscoverEvents]
- `RouteServiceProvider` (`boot`, `map`) — loads `routes/api.php` (`api`, prefix `api`, name `api.`) and `routes/web.php` (`web`) [RouteServiceProvider.php:mapApiRoutes,mapWebRoutes]

## Invariants
- `PayrollServiceProvider::registerConfig` maps root `config.php` to key `'payroll'` and deduplicates adjacent config segments; `registerTranslations` prefers `resource_path('lang/modules/payroll')` [PayrollServiceProvider.php:registerConfig,registerTranslations]

## Side Effects
- Mutates runtime config via `array_replace_recursive`, registers publishable paths, loads migrations/translations/views/components, and registers HTTP routes into Laravel's container [PayrollServiceProvider.php:boot,merge_config_from,RouteServiceProvider.php:map]

## Verification
- Run: `php artisan test`
