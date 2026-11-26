# Modules/Documents

## Overview
Scaffolded nwidart Laravel module package for Documents, providing Vite build config, providers, routes, config, seeders, and views.

## Interface
- Vite build configuration exporting defineConfig(...) [vite.config.js:defineConfig]
- Module manifest (name 'Documents', alias 'documents', provider DocumentsServiceProvider) [module.json:providers]
- PSR-4 autoloading for Modules\Documents\* [composer.json:autoload]
- app: [./app/README.md](./app/README.md) - Intermediate blueprint grouping Documents PHP application code (Http, Providers).
- config: [./config/README.md](./config/README.md) - Module configuration array for Documents.
- database: [./database/README.md](./database/README.md) - Intermediate blueprint grouping Documents database components (seeders).
- resources: [./resources/README.md](./resources/README.md) - Intermediate blueprint grouping Documents frontend resources (assets, views).
- routes: [./routes/README.md](./routes/README.md) - Web and versioned API resource route definitions for Documents.

## Invariants
- Builds assets to '../../public/build-documents' with manifest generation enabled [vite.config.js:outDir]
- vite.config.js references __dirname while package.json sets type='module' [vite.config.js:input]

## Side Effects
- Vite build clears and overwrites '../../public/build-documents' (emptyOutDir: true) [vite.config.js:emptyOutDir]

## Verification
- Run: `php artisan test`
