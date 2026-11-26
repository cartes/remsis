# Modules/Attendance/app/Providers

## Overview
Service, event, and route providers bootstrapping the Attendance module.

## Interface
- AttendanceServiceProvider::boot(), register(), registerTranslations(), registerViews(), provides() [AttendanceServiceProvider.php:AttendanceServiceProvider]
- EventServiceProvider ($listen, $shouldDiscoverEvents) [EventServiceProvider.php:EventServiceProvider]
- RouteServiceProvider::boot(), map() [RouteServiceProvider.php:RouteServiceProvider]

## Invariants
- AttendanceServiceProvider registers EventServiceProvider and RouteServiceProvider in register() [AttendanceServiceProvider.php:register]
- registerConfig() maps config.php to key 'attendance' and merges recursively with module config overriding existing keys [AttendanceServiceProvider.php:merge_config_from]
- registerTranslations() prefers resource_path('lang/modules/attendance') over module lang/ when directory exists [AttendanceServiceProvider.php:registerTranslations]
- RouteServiceProvider applies 'web' middleware to routes/web.php and 'api' middleware, 'api' prefix, and 'api.' name prefix to routes/api.php [RouteServiceProvider.php:mapApiRoutes]

## Side Effects
- Mutates global Laravel config via config([$key => ...]) and registers publishable config/view paths [AttendanceServiceProvider.php:registerConfig]
- Loads module views, Blade component namespace 'attendance', translations, migrations, and routes into the application container [AttendanceServiceProvider.php:boot]

## Verification
- Run: `php artisan test`
