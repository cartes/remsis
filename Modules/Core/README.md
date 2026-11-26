# Modules/Core

## Overview
Core nWidart Laravel module providing multi-tenancy primitives, Chilean economic/previsional indicator models and sync services (BCCH, mindicador.cl/CMF), LRE concept dictionary, SII economic activity/RUT lookup, holiday and legal rate configs, and Vite build config.

## Interface
- vite.config.js: Vite build configuration outputting to ../../public/build-core with manifest=true and laravel-vite-plugin inputs resources/assets/sass/app.scss and resources/assets/js/app.js [vite.config.js:defineConfig]
- app: [./app/README.md](./app/README.md) - Intermediate application layer directory grouping Core console commands, HTTP controllers, event listeners, models, service providers, external/domain services, and tenancy traits.
- config: [./config/README.md](./config/README.md) - Core module configuration files defining module metadata, Chilean legal holiday calendars by year (Art. 69 CT), and effective-dated Chilean previsional legal indicator schedules.
- database: [./database/README.md](./database/README.md) - Intermediate database directory grouping Core schema migrations and normative catalog seeders.
- resources: [./resources/README.md](./resources/README.md) - Intermediate resources directory grouping Core front-end assets and Blade templates/components.
- routes: [./routes/README.md](./routes/README.md) - Web and API route definitions for Core resource endpoints, economic activity autocomplete search, and SII RUT lookup.

## Invariants
- Vite build clears and writes its manifest and compiled assets into ../../public/build-core (emptyOutDir: true, manifest: true) [vite.config.js:build]

## Side Effects
- Running Vite build empties and writes compiled asset bundles and manifest files to ../../public/build-core [vite.config.js:build]

## Verification
- Run: `php artisan test`
