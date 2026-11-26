# Modules/Companies

## Overview
Nwidart Laravel module encapsulating multi-tenant company management (1:1 Company-Tenant), company configuration, cost centers, LRE item catalogs, company user delegation, and company-side HR/employee operations, together with its Vite asset build configuration.

## Interface
- `vite.config.js`: Exports Vite config using `laravel-vite-plugin` compiling `resources/assets/sass/app.scss` and `resources/assets/js/app.js` into `../../public/build-companies` with `manifest: true` and `refresh: true` [vite.config.js:defineConfig].
- app: [./app/README.md](./app/README.md) - Intermediate blueprint grouping application code for the Companies module across HTTP controllers, Eloquent models, authorization policies, service providers, and services.
- config: [./config/README.md](./config/README.md) - Module configuration array declaring the Companies module name.
- database: [./database/README.md](./database/README.md) - Intermediate blueprint grouping database schema migrations and seeders for the Companies module.
- resources: [./resources/README.md](./resources/README.md) - Intermediate blueprint grouping frontend assets and Blade views for the Companies module.
- routes: [./routes/README.md](./routes/README.md) - Web and API route definitions for the Companies module, including company CRUD, selector, employees, HR workflows, documents, LRE items catalog, cost centers, company users, and nested payroll periods.

## Invariants
- Vite build outputs into `../../public/build-companies` with `emptyOutDir: true` and `manifest: true` [vite.config.js:build].

## Side Effects
- Running Vite build cleans and writes compiled frontend bundles and manifest files into `public/build-companies` [vite.config.js:outDir].

## Verification
- Run: `php artisan test`
