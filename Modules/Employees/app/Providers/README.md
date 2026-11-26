# Modules/Employees/app/Providers

## Overview
Laravel service providers bootstrapping the Employees module configuration, translations, views, Blade components, migrations, model observers, event listeners, and routes.

## Interface
- `EmployeesServiceProvider` (`boot`, `register`, `registerTranslations`, `registerViews`, `provides`) — loads migrations, views/components/translations under `'employees'`, merges config, attaches `EmployeeObserver` [EmployeesServiceProvider.php:boot,register,registerViews]
- `EventServiceProvider` — maps `AdministrativeDayRequested::class => [NotifyCompanyAdmins::class]` with `$shouldDiscoverEvents = true` [EventServiceProvider.php:$listen]
- `RouteServiceProvider` (`boot`, `map`) — mounts `routes/web.php` (`web`) and `routes/api.php` (`api`, prefix `api`, name prefix `api.`) [RouteServiceProvider.php:mapWebRoutes,mapApiRoutes]

## Invariants
- `EmployeesServiceProvider::registerConfig` maps root `config.php` to key `'employees'` and strips adjacent duplicate segments for nested configs; `registerTranslations` prefers published `resource_path('lang/modules/employees')` [EmployeesServiceProvider.php:registerConfig,registerTranslations]

## Side Effects
- Globally registers `Employee::observe(EmployeeObserver::class)` at boot [EmployeesServiceProvider.php:boot]
- Mutates runtime config via `array_replace_recursive` and loads migrations, views, translations, event bindings, and HTTP routes into Laravel's container [EmployeesServiceProvider.php:boot,merge_config_from,EventServiceProvider.php:$listen,RouteServiceProvider.php:map]

## Verification
- Run: `php artisan test`
