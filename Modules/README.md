# Modules

## Overview
Domain-driven modular architecture powered by `nWidart/laravel-modules`. Each subdirectory below encapsulates an isolated bounded context (controllers, Eloquent models, services, migrations, seeders, routes, views, and module Vite config) for the Remsis Chilean payroll and HR SaaS platform.

## Subdirectories & Boundaries
- AdminPanel: [./AdminPanel/README.md](./AdminPanel/README.md) - AdminPanel nWidart Laravel module encapsulating administrative dashboards, authentication controllers/views, base previsional/bank catalogs, legal parameters, BCCH settings UI, and module Vite asset build configuration.
- Attendance: [./Attendance/README.md](./Attendance/README.md) - Scaffolded nwidart Laravel module package for Attendance, providing Vite build config, providers, routes, config, seeders, and views.
- Companies: [./Companies/README.md](./Companies/README.md) - Nwidart Laravel module encapsulating multi-tenant company management (1:1 Company-Tenant), company configuration, cost centers, LRE item catalogs, company user delegation, and company-side HR/employee operations, together with its Vite asset build configuration.
- Core: [./Core/README.md](./Core/README.md) - Core nWidart Laravel module providing multi-tenancy primitives, Chilean economic/previsional indicator models and sync services (BCCH, mindicador.cl/CMF), LRE concept dictionary, SII economic activity/RUT lookup, holiday and legal rate configs, and Vite build config.
- Documents: [./Documents/README.md](./Documents/README.md) - Scaffolded nwidart Laravel module package for Documents, providing Vite build config, providers, routes, config, seeders, and views.
- Employees: [./Employees/README.md](./Employees/README.md) - Employees nwidart Laravel module managing employee records, versioned employment contracts, attendance, administrative days, vacations, medical leaves, collaborator self-service portal, and Vite asset bundling (`vite.config.js`).
- Payroll: [./Payroll/README.md](./Payroll/README.md) - Payroll nwidart Laravel module implementing Chilean statutory payroll calculation, period lifecycle management, DomPDF Art. 54 CT payslips, freelancer/receipt tracking, and Vite asset bundling (`vite.config.js`).
- Requests: [./Requests/README.md](./Requests/README.md) - Scaffolded nwidart Laravel module package for Requests, providing Vite build config, providers, routes, config, seeders, and views.
- Users: [./Users/README.md](./Users/README.md) - Nwidart Laravel module encapsulating global user identity, Spatie RBAC role/permission resolution across companies and tenants, admin user management endpoints/views, and its Vite asset build configuration.
