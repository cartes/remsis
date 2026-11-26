# Modules/Users/database

## Overview
Intermediate blueprint grouping database migrations and seeders for the Users module.

## Subdirectories & Boundaries
- migrations: [./migrations/README.md](./migrations/README.md) - Database migrations extending the `users` table with `type`, `metadata`, and nullable `company_id` foreign key.
- seeders: [./seeders/README.md](./seeders/README.md) - Database seeders creating base Spatie roles (`super-admin`, `admin`, `contador`, `employee`, `multi-company`) and default demo users.
