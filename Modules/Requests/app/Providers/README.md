# Modules/Requests/app/Providers

## Overview
Service, event, and route providers bootstrapping the Requests module.

## Interface
- RequestsServiceProvider::boot(), register(), registerTranslations(), registerViews(), provides() [RequestsServiceProvider.php:RequestsServiceProvider]
- EventServiceProvider ($listen, $shouldDiscoverEvents) [EventServiceProvider.php:EventServiceProvider]
- RouteServiceProvider::boot(), map() [RouteServiceProvider.php:RouteServiceProvider]

## Invariants
- RequestsServiceProvider registers EventServiceProvider and RouteServiceProvider in register() [RequestsServiceProvider.php:register]
- registerConfig() maps config.php to key 'requests' and merges recursively with module config overriding existing keys [RequestsServiceProvider.php:merge_config_from]
- registerTranslations() prefers resource_path('lang/modules/requests') over module lang/ when directory exists [RequestsServiceProvider.php:registerTranslations]
- RouteServiceProvider applies 'web' middleware to routes/web.php and 'api' middleware, 'api' prefix, and 'api.' name prefix to routes/api.php [RouteServiceProvider.php:mapApiRoutes]

## Side Effects
- Mutates global Laravel config via config([$key => ...]) and registers publishable config/view paths [RequestsServiceProvider.php:registerConfig]
- Loads module views, Blade component namespace 'requests', translations, migrations, and routes into the application container [RequestsServiceProvider.php:boot]

## Verification
- Run: `php artisan test`
