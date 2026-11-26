# database

## Overview
Intermediate blueprint grouping Eloquent factories, root schema migrations, and database seeders.

## Subdirectories & Boundaries
- factories: [./factories/README.md](./factories/README.md) - Eloquent model factory for generating Modules\Users\Models\User records in tests and seeding.
- migrations: [./migrations/README.md](./migrations/README.md) - Root Laravel database migrations creating auth/session/cache/queue/permission tables, SII/bank/notification catalogs, company_user pivot, items/employee_items, and incremental column/index alterations.
- seeders: [./seeders/README.md](./seeders/README.md) - Database seeders orchestrating base roles, catalogs, demo tenant/company/users, SII codes, notifications, and Andina demo attendance.
