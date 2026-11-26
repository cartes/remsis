# Modules/Payroll/database

## Overview
Intermediate blueprint grouping relational schema migrations and seeders for the Payroll module.

## Subdirectories & Boundaries
- migrations: [./migrations/README.md](./migrations/README.md) - 13 database migrations creating and evolving `payroll_periods`, `payrolls`, `payroll_details`, `freelancers`, `freelancer_receipts`, and extending `items` with calculation/assignment metadata.
- seeders: [./seeders/README.md](./seeders/README.md) - Database seeders for generating sample historical payroll periods (`PayrollPeriodSeeder`) and payroll rows (`PayrollSeeder`) plus the root `PayrollDatabaseSeeder` stub.
