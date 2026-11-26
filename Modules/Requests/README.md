# Modules/Requests

## Overview
Scaffolded nwidart Laravel module package for Requests, providing Vite build config, providers, routes, config, seeders, and views.

## Interface
- Vite build configuration exporting defineConfig(...) [vite.config.js:defineConfig]
- Module manifest (name 'Requests', alias 'requests', provider RequestsServiceProvider) [module.json:providers]
- PSR-4 autoloading for Modules\Requests\* [composer.json:autoload]
- app: [./app/README.md](./app/README.md) - Intermediate blueprint grouping Requests PHP application code (Http, Providers).
- config: [./config/README.md](./config/README.md) - Module configuration array for Requests.
- database: [./database/README.md](./database/README.md) - Intermediate blueprint grouping Requests database components (seeders).
- resources: [./resources/README.md](./resources/README.md) - Intermediate blueprint grouping Requests frontend resources (assets, views).
- routes: [./routes/README.md](./routes/README.md) - Web and versioned API resource route definitions for Requests.

## Invariants
- Builds assets to '../../public/build-requests' with manifest generation enabled [vite.config.js:outDir]
- vite.config.js references __dirname while package.json sets type='module' [vite.config.js:input]

## Side Effects
- Vite build clears and overwrites '../../public/build-requests' (emptyOutDir: true) [vite.config.js:emptyOutDir]

## Verification
- Run: `php artisan test`
