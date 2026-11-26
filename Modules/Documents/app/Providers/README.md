# Modules/Documents/app/Providers

## Overview
Service, event, and route providers bootstrapping the Documents module.

## Interface
- DocumentsServiceProvider::boot(), register(), registerTranslations(), registerViews(), provides() [DocumentsServiceProvider.php:DocumentsServiceProvider]
- EventServiceProvider ($listen, $shouldDiscoverEvents) [EventServiceProvider.php:EventServiceProvider]
- RouteServiceProvider::boot(), map() [RouteServiceProvider.php:RouteServiceProvider]

## Invariants
- DocumentsServiceProvider registers EventServiceProvider and RouteServiceProvider in register() [DocumentsServiceProvider.php:register]
- registerConfig() maps config.php to key 'documents' and merges recursively with module config overriding existing keys [DocumentsServiceProvider.php:merge_config_from]
- registerTranslations() prefers resource_path('lang/modules/documents') over module lang/ when directory exists [DocumentsServiceProvider.php:registerTranslations]
- RouteServiceProvider applies 'web' middleware to routes/web.php and 'api' middleware, 'api' prefix, and 'api.' name prefix to routes/api.php [RouteServiceProvider.php:mapApiRoutes]

## Side Effects
- Mutates global Laravel config via config([$key => ...]) and registers publishable config/view paths [DocumentsServiceProvider.php:registerConfig]
- Loads module views, Blade component namespace 'documents', translations, migrations, and routes into the application container [DocumentsServiceProvider.php:boot]

## Verification
- Run: `php artisan test`
