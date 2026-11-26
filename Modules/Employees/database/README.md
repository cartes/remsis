# Modules/Employees/database

## Overview
Intermediate blueprint grouping relational schema migrations and seeders for the Employees module.

## Subdirectories & Boundaries
- migrations: [./migrations/README.md](./migrations/README.md) - 20 database migrations defining and evolving the Employees relational schema (`employees`, `employee_documents`, `employee_logs`, `employment_contracts`, `attendance_records`, administrative day tables, `vacation_requests`, `medical_leaves`), cross-module tenant/LRE/HR columns, and data backfills.
- seeders: [./seeders/README.md](./seeders/README.md) - Empty root Laravel database seeder stub (`EmployeesDatabaseSeeder`) for the Employees module.
