# Modules/Payroll/database/seeders

## Overview
Database seeders for generating sample historical payroll periods (`PayrollPeriodSeeder`) and payroll rows (`PayrollSeeder`) plus the root `PayrollDatabaseSeeder` stub.

## Interface
- `PayrollDatabaseSeeder::run(): void` (empty stub) [PayrollDatabaseSeeder.php:run]
- `PayrollPeriodSeeder::run(): void` — seeds 14 periods (`Enero 2024`–`Enero 2025` closed, `Febrero 2025` active) [PayrollPeriodSeeder.php:run]
- `PayrollSeeder::run(): void` — seeds up to 6 historical `Payroll` records per employee using private 7-bracket `calculateImpuestoUnico($grossSalary)` [PayrollSeeder.php:run,calculateImpuestoUnico]

## Invariants
- `PayrollSeeder::run()` exits early if no `Employee` rows or no `closed` `PayrollPeriod` rows exist, using hardcoded demo rates (`afp = 12.73%`, `isapre = 7%`, `cesantia = 0.6%`) and 2024 tax thresholds [PayrollSeeder.php:run,calculateImpuestoUnico]
- `PayrollPeriodSeeder::run()` omits `year` and `month` columns later added as non-nullable by migration `2026_02_12_add_company_and_period_fields_to_payroll_periods_table.php` [PayrollPeriodSeeder.php:run]

## Side Effects
- Inserts rows into `payroll_periods` (`PayrollPeriodSeeder`) and `payrolls` (`PayrollSeeder`) and writes warnings/info to Artisan console output [PayrollPeriodSeeder.php:run,PayrollSeeder.php:run]

## Verification
- Run: `php artisan test`
