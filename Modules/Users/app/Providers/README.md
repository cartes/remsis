# Modules/Users/app/Providers

## Overview
Laravel service providers bootstrapping the Users module's config, translations, views, Blade component namespace, migrations, events, and web/api routes.

## Interface
- `UsersServiceProvider`: `boot`, `register`, `registerTranslations`, `registerViews`, `provides` [UsersServiceProvider.php:UsersServiceProvider].
- `EventServiceProvider`: Configures event discovery (`$shouldDiscoverEvents = true`) with empty `$listen` map [EventServiceProvider.php:EventServiceProvider].
- `RouteServiceProvider`: `boot`, `map`, `mapWebRoutes`, `mapApiRoutes` [RouteServiceProvider.php:RouteServiceProvider].

## Invariants
- `UsersServiceProvider::boot()` merges `config/config.php` under key `users`, registers Blade namespace `users`, and loads migrations from `database/migrations` [UsersServiceProvider.php:boot] [UsersServiceProvider.php:registerViews].
- `RouteServiceProvider` mounts `routes/web.php` under `web` middleware and `routes/api.php` under `api` middleware with prefix `api` and route name prefix `api.` [RouteServiceProvider.php:mapWebRoutes] [RouteServiceProvider.php:mapApiRoutes].

## Side Effects
- Registers module configuration into Laravel `config()`, publishable config/view paths, migrations, translations, views, and web/API routes [UsersServiceProvider.php:boot] [RouteServiceProvider.php:map].

## Verification
- Run: `php artisan test`
