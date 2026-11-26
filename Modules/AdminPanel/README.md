# Modules/AdminPanel

## Overview
AdminPanel nWidart Laravel module encapsulating administrative dashboards, authentication controllers/views, base previsional/bank catalogs, legal parameters, BCCH settings UI, and module Vite asset build configuration.

## Interface
- vite.config.js: Vite build configuration outputting to ../../public/build-adminpanel with manifest=true and laravel-vite-plugin inputs resources/assets/sass/app.scss and resources/assets/js/app.js [vite.config.js:defineConfig]
- app: [./app/README.md](./app/README.md) - Intermediate application layer directory grouping AdminPanel HTTP controllers, Eloquent models, and Laravel service providers.
- config: [./config/README.md](./config/README.md) - Module configuration array declaring the AdminPanel module name.
- database: [./database/README.md](./database/README.md) - Intermediate database directory grouping AdminPanel factories, schema migrations, and catalog seeders.
- resources: [./resources/README.md](./resources/README.md) - Intermediate resources directory grouping AdminPanel front-end assets and Blade view templates.
- routes: [./routes/README.md](./routes/README.md) - Web and API route definitions for AdminPanel dashboard, logout, super-admin settings/catalogs/BCCH/SII endpoints, company search, and JSON catalog lookups.

## Invariants
- Vite build clears and writes its manifest and compiled assets into ../../public/build-adminpanel (emptyOutDir: true, manifest: true) [vite.config.js:build]

## Side Effects
- Running Vite build empties and writes compiled asset bundles and manifest files to ../../public/build-adminpanel [vite.config.js:build]

## Verification
- Run: `php artisan test`
