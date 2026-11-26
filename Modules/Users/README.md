# Modules/Users

## Overview
Nwidart Laravel module encapsulating global user identity, Spatie RBAC role/permission resolution across companies and tenants, admin user management endpoints/views, and its Vite asset build configuration.

## Interface
- `vite.config.js`: Exports Vite config using `laravel-vite-plugin` compiling `resources/assets/sass/app.scss` and `resources/assets/js/app.js` into `../../public/build-users` with `manifest: true` and `refresh: true` [vite.config.js:defineConfig].
- app: [./app/README.md](./app/README.md) - Intermediate blueprint grouping application code for the Users module across HTTP controllers, the `User` model, and service providers.
- config: [./config/README.md](./config/README.md) - Module configuration array declaring the Users module name.
- database: [./database/README.md](./database/README.md) - Intermediate blueprint grouping database migrations and seeders for the Users module.
- resources: [./resources/README.md](./resources/README.md) - Intermediate blueprint grouping frontend assets and Blade views for the Users module.
- routes: [./routes/README.md](./routes/README.md) - Web and API route definitions for global user administration, status toggling, company attachment, and role listing.

## Invariants
- Vite build outputs into `../../public/build-users` with `emptyOutDir: true` and `manifest: true` [vite.config.js:build].

## Side Effects
- Running Vite build cleans and writes compiled frontend bundles and manifest files into `public/build-users` [vite.config.js:outDir].

## Verification
- Run: `php artisan test`
