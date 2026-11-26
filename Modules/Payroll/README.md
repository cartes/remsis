# Modules/Payroll

## Overview
Payroll nwidart Laravel module implementing Chilean statutory payroll calculation, period lifecycle management, DomPDF Art. 54 CT payslips, freelancer/receipt tracking, and Vite asset bundling (`vite.config.js`).

## Interface
- Vite config default export `defineConfig(...)` targeting `../../public/build-payroll` with `emptyOutDir: true`, `manifest: true`, and `laravel-vite-plugin` inputs `resources/assets/sass/app.scss` and `resources/assets/js/app.js` [vite.config.js:defineConfig]
- app: [./app/README.md](./app/README.md) - Intermediate blueprint grouping the PHP application layers (DTOs, exceptions, HTTP, models, providers, services) of the Payroll module.
- config: [./config/README.md](./config/README.md) - Base module configuration file merged under the `payroll` config namespace.
- database: [./database/README.md](./database/README.md) - Intermediate blueprint grouping relational schema migrations and seeders for the Payroll module.
- resources: [./resources/README.md](./resources/README.md) - Intermediate blueprint grouping frontend assets and Blade view templates for the Payroll module.
- routes: [./routes/README.md](./routes/README.md) - Registers Sanctum v1 API resource routes for payrolls and web-authenticated, binding-scoped routes for company payroll views, freelancers, and freelancer receipts.

## Invariants
- Expects Vite runtime `__dirname` resolution and entry files `resources/assets/sass/app.scss` and `resources/assets/js/app.js` [vite.config.js:defineConfig]

## Side Effects
- During Vite builds, empties and writes compiled assets and `manifest.json` into `../../public/build-payroll` [vite.config.js:defineConfig]

## Verification
- Run: `php artisan test`
