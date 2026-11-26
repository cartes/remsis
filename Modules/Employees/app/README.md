# Modules/Employees/app

## Overview
Intermediate blueprint grouping the PHP application layers (events, HTTP, listeners, models, observers, providers, services) of the Employees module.

## Subdirectories & Boundaries
- Events: [./Events/README.md](./Events/README.md) - Domain event payload dispatched when an employee submits an administrative day request.
- Http: [./Http/README.md](./Http/README.md) - Intermediate blueprint grouping HTTP controllers, tenant-context middleware, and form request validators for the Employees module.
- Listeners: [./Listeners/README.md](./Listeners/README.md) - Event listener (`NotifyCompanyAdmins`) notifying company administrators and super-admins via application logs when an administrative day is requested.
- Models: [./Models/README.md](./Models/README.md) - Tenant-scoped Eloquent domain models for employees, versioned employment contracts, daily attendance, administrative day balances/requests/usages, vacation requests, medical leaves, employee documents, and audit logs.
- Observers: [./Observers/README.md](./Observers/README.md) - Eloquent observer (`EmployeeObserver`) syncing active employment contracts and recording structured field-level change audits to `EmployeeLog`.
- Providers: [./Providers/README.md](./Providers/README.md) - Laravel service providers bootstrapping the Employees module configuration, translations, views, Blade components, migrations, model observers, event listeners, and routes.
- Services: [./Services/README.md](./Services/README.md) - Core HR domain services implementing administrative day cycles/balances/attendance, versioned contract amendments, Chilean working-day calendar and vacation accrual/requests, and medical leave chains/subsidies (DFL 44)/employer coverage.
