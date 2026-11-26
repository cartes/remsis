# bootstrap

## Overview
Laravel application bootstrapping configuring routing, middleware stack/priority/aliases, PHP 8.5 deprecation suppression, and service providers.

## Interface
- Application configuration returning configured Illuminate\Foundation\Application [app.php:Application::configure]
- Routes: web=routes/web.php, commands=routes/console.php, health=/up [app.php:withRouting]
- Middleware aliases: role, permission, role_or_permission, blockEmployeeOnAdmin [app.php:alias]
- Registered providers list: [AppServiceProvider::class] [providers.php:AppServiceProvider]

## Invariants
- ResolveTenantContext is appended to the web middleware group and prioritized after Authenticate and strictly before SubstituteBindings [app.php:priority]
- Suppresses E_DEPRECATED and E_USER_DEPRECATED warnings globally at bootstrap for PHP 8.5 vendor compatibility [app.php:error_reporting]

## Side Effects
- Mutates global PHP error_reporting level on every request/CLI boot [app.php:error_reporting]

## Verification
- Run: `php artisan test`
