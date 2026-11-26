# app

## Overview
Intermediate blueprint grouping core application HTTP layer, User model alias/tenancy concerns, service providers, validation rules, tenancy support, and view components.

## Subdirectories & Boundaries
- Http: [./Http/README.md](./Http/README.md) - Intermediate blueprint grouping root HTTP controllers, tenant/role middleware, and form requests.
- Models: [./Models/README.md](./Models/README.md) - Root Eloquent User model alias delegating to Modules\Users\Models\User and shared model concerns.
- Providers: [./Providers/README.md](./Providers/README.md) - Core Laravel AppServiceProvider registering TenantContext singleton and global Eloquent, URL, and Blade settings.
- Rules: [./Rules/README.md](./Rules/README.md) - Custom Laravel validation rule and normalizer for Chilean RUT identifiers using modulus-11 verification.
- Support: [./Support/README.md](./Support/README.md) - Intermediate blueprint grouping shared application support utilities including multi-tenancy context.
- View: [./View/README.md](./View/README.md) - Intermediate blueprint grouping class-based Blade view components.
