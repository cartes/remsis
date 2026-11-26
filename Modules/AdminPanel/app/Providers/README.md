# Modules/AdminPanel/app/Providers

## Overview
Laravel service providers bootstrapping AdminPanel config, views, Blade component namespace, translations, migrations, events, and web/API routes.

## Interface
- AdminPanelServiceProvider::boot(): void, register(): void, registerTranslations(): void, registerViews(): void, provides(): array [AdminPanelServiceProvider.php:AdminPanelServiceProvider]
- EventServiceProvider: $listen = [], $shouldDiscoverEvents = true [EventServiceProvider.php:EventServiceProvider]
- RouteServiceProvider::boot(): void, map(): void [RouteServiceProvider.php:RouteServiceProvider]

## Invariants
- AdminPanelServiceProvider merges module config recursively under namespace key adminpanel (deduplicating adjacent key segments) and loads views/translations/Blade components under namespace adminpanel [AdminPanelServiceProvider.php:registerConfig] [AdminPanelServiceProvider.php:registerViews] [AdminPanelServiceProvider.php:registerTranslations]
- RouteServiceProvider mounts routes/web.php under middleware web and routes/api.php under middleware api with prefix api and route name prefix api. [RouteServiceProvider.php:mapWebRoutes] [RouteServiceProvider.php:mapApiRoutes]

## Side Effects
- Mutates Laravel runtime config repository via config([$key => ...]), registers publishable config/view paths, loads module migrations, registers Blade component namespace, and binds web/API route groups [AdminPanelServiceProvider.php:boot] [AdminPanelServiceProvider.php:register] [RouteServiceProvider.php:map]

## Verification
- Run: `php artisan test`
