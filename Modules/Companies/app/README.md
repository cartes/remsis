# Modules/Companies/app

## Overview
Intermediate blueprint grouping application code for the Companies module across HTTP controllers, Eloquent models, authorization policies, service providers, and services.

## Subdirectories & Boundaries
- Http: [./Http/README.md](./Http/README.md) - Intermediate blueprint grouping HTTP transport components for the Companies module.
- Models: [./Models/README.md](./Models/README.md) - Eloquent domain models for the Companies module: `Company`, `CompanyAdministrativeDayPolicy`, and `CostCenter`.
- Policies: [./Policies/README.md](./Policies/README.md) - Authorization policy defining tenant- and permission-scoped abilities for `Company` resources.
- Providers: [./Providers/README.md](./Providers/README.md) - Laravel service providers bootstrapping the Companies module's policy, config, translations, views, Blade component namespace, migrations, events, and web/api routes.
- Services: [./Services/README.md](./Services/README.md) - Application service encapsulating transactional creation and updates of `Employee` and linked `User` records for a company.
