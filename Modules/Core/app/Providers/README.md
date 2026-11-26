# Modules/Core/app/Providers

## Overview
Laravel service providers bootstrapping Core commands, monthly indicator cron schedules, config/views/translations/migrations, layouts.company UF view composer, Login event listener, and web/API routes.

## Interface
- CoreServiceProvider::boot(): void, register(): void, registerTranslations(): void, registerViews(): void, provides(): array [CoreServiceProvider.php:CoreServiceProvider]
- EventServiceProvider: maps Login::class => [EnsureDailyUfIsSynced::class], $shouldDiscoverEvents = false [EventServiceProvider.php:EventServiceProvider]
- RouteServiceProvider::boot(): void, map(): void [RouteServiceProvider.php:RouteServiceProvider]

## Invariants
- CoreServiceProvider schedules remsis:sync-indicadores monthly on days 8 and 9 at 06:15 and remsis:sync-monthly-indicators monthly on days 1 and 10 at 06:30, all with withoutOverlapping() [CoreServiceProvider.php:registerCommandSchedules]
- EventServiceProvider explicitly binds Login::class to EnsureDailyUfIsSynced with event auto-discovery disabled ($shouldDiscoverEvents = false) [EventServiceProvider.php:$listen] [EventServiceProvider.php:$shouldDiscoverEvents]
- CoreServiceProvider merges config files under core.* namespace (config.php -> core, holidays.php -> core.holidays, legal_indicators.php -> core.legal_indicators) [CoreServiceProvider.php:registerConfig]

## Side Effects
- Registers Artisan commands, Laravel Schedule cron entries, publishable config/views, module migrations, Blade component namespace core, and web/api route groups [CoreServiceProvider.php:boot] [RouteServiceProvider.php:map]
- Registers a View::composer on layouts.company that executes a DailyUfValue::query()->latest('date')->first() database query on every render of layouts.company [CoreServiceProvider.php:registerViewComposers]

## Verification
- Run: `php artisan test`
