# Modules/Users/app

## Overview
Intermediate blueprint grouping application code for the Users module across HTTP controllers, the `User` model, and service providers.

## Subdirectories & Boundaries
- Http: [./Http/README.md](./Http/README.md) - Intermediate blueprint grouping HTTP controllers for the Users module.
- Models: [./Models/README.md](./Models/README.md) - Authenticatable `User` Eloquent model providing Spatie roles, multi-company contextual memberships (`company_user`), personal portal access detection, and per-company/per-tenant RBAC permission resolution.
- Providers: [./Providers/README.md](./Providers/README.md) - Laravel service providers bootstrapping the Users module's config, translations, views, Blade component namespace, migrations, events, and web/api routes.
