# Modules/Employees

## Overview
Employees nwidart Laravel module managing employee records, versioned employment contracts, attendance, administrative days, vacations, medical leaves, collaborator self-service portal, and Vite asset bundling (`vite.config.js`).

## Interface
- Vite config default export `defineConfig(...)` targeting `../../public/build-employees` with `emptyOutDir: true`, `manifest: true`, and `laravel-vite-plugin` inputs `resources/assets/sass/app.scss` and `resources/assets/js/app.js` [vite.config.js:defineConfig]
- app: [./app/README.md](./app/README.md) - Intermediate blueprint grouping the PHP application layers (events, HTTP, listeners, models, observers, providers, services) of the Employees module.
- config: [./config/README.md](./config/README.md) - Base module configuration file merged under the `employees` config namespace.
- database: [./database/README.md](./database/README.md) - Intermediate blueprint grouping relational schema migrations and seeders for the Employees module.
- resources: [./resources/README.md](./resources/README.md) - Intermediate blueprint grouping frontend assets and Blade view templates for the Employees module.
- routes: [./routes/README.md](./routes/README.md) - Registers Sanctum v1 API resource routes, web-authenticated administrative resource routes, and `UseOwnCompanyContext`-wrapped collaborator self-service portal routes.

## Invariants
- None

## Side Effects
- During Vite builds, empties and writes compiled assets and manifest into `../../public/build-employees` [vite.config.js:defineConfig]

## Verification
- Run: `php artisan test`
