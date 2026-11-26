# Modules/Companies/app/Providers

## Overview
Laravel service providers bootstrapping the Companies module's policy, config, translations, views, Blade component namespace, migrations, events, and web/api routes.

## Interface
- `CompaniesServiceProvider`: `boot`, `register`, `registerTranslations`, `registerViews`, `provides` [CompaniesServiceProvider.php:CompaniesServiceProvider].
- `EventServiceProvider`: Configures event discovery (`$shouldDiscoverEvents = true`) with empty `$listen` map [EventServiceProvider.php:EventServiceProvider].
- `RouteServiceProvider`: `boot`, `map`, `mapWebRoutes`, `mapApiRoutes` [RouteServiceProvider.php:RouteServiceProvider].

## Invariants
- `CompaniesServiceProvider::boot()` binds `CompanyPolicy` to `Company::class` via `Gate::policy`, merges `config/config.php` under key `companies`, registers Blade namespace `companies`, and loads migrations from `database/migrations` [CompaniesServiceProvider.php:boot] [CompaniesServiceProvider.php:registerViews].
- `RouteServiceProvider` mounts `routes/web.php` under `web` middleware and `routes/api.php` under `api` middleware with prefix `api` and route name prefix `api.` [RouteServiceProvider.php:mapWebRoutes] [RouteServiceProvider.php:mapApiRoutes].

## Side Effects
- Registers module configuration into Laravel `config()`, registers publishable config/view paths, loads migrations/translations/views, registers `CompanyPolicy` in `Gate`, and registers web/API routes [CompaniesServiceProvider.php:boot] [RouteServiceProvider.php:map].

## Verification
- Run: `php artisan test`
