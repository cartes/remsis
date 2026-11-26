# app/Providers

## Overview
Core Laravel AppServiceProvider registering TenantContext singleton and global Eloquent, URL, and Blade settings.

## Interface
- AppServiceProvider::register(): void [AppServiceProvider.php:register]
- AppServiceProvider::boot(): void [AppServiceProvider.php:boot]

## Invariants
- TenantContext is bound as an application singleton [AppServiceProvider.php:register]
- Eloquent lazy loading is prevented in all non-production environments [AppServiceProvider.php:boot]
- HTTPS URL scheme is forced in production [AppServiceProvider.php:boot]

## Side Effects
- Mutates global Eloquent Model::preventLazyLoading, URL::forceScheme('https'), and registers Blade component alias layouts.company [AppServiceProvider.php:boot]

## Verification
- Run: `php artisan test`
