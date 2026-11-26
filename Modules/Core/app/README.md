# Modules/Core/app

## Overview
Intermediate application layer directory grouping Core console commands, HTTP controllers, event listeners, models, service providers, external/domain services, and tenancy traits.

## Subdirectories & Boundaries
- Console: [./Console/README.md](./Console/README.md) - Intermediate Console directory grouping Core Artisan commands.
- Http: [./Http/README.md](./Http/README.md) - Intermediate HTTP directory grouping Core controllers.
- Listeners: [./Listeners/README.md](./Listeners/README.md) - Event listener ensuring today's daily UF value is synced locally when a user authenticates.
- Models: [./Models/README.md](./Models/README.md) - Core Eloquent models for multi-tenancy (Tenant), BCCH credentials and daily UF/monthly IPC series, economic activities, LRE concepts dictionary, and monthly previsional/tax indicators with calculation helpers.
- Providers: [./Providers/README.md](./Providers/README.md) - Laravel service providers bootstrapping Core commands, monthly indicator cron schedules, config/views/translations/migrations, layouts.company UF view composer, Login event listener, and web/API routes.
- Services: [./Services/README.md](./Services/README.md) - External API clients and synchronization orchestrators for Banco Central (BCCH Siete), mindicador.cl/CMF, monthly Chilean legal/previsional indicators, and SII company RUT consultation.
- Traits: [./Traits/README.md](./Traits/README.md) - Modular multi-tenancy trait re-exporting App\Models\Concerns\BelongsToTenant for Core and module Eloquent models.
