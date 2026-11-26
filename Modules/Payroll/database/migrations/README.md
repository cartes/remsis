# Modules/Payroll/database/migrations

## Overview
13 database migrations creating and evolving `payroll_periods`, `payrolls`, `payroll_details`, `freelancers`, `freelancer_receipts`, and extending `items` with calculation/assignment metadata.

## Interface
- Creates 5 tables: `payroll_periods`, `payrolls`, `payroll_details`, `freelancers`, `freelancer_receipts` [2025_10_07_202356_create_payroll_periods_table.php:up,2025_10_07_202357_create_payrolls_table.php:up,2025_10_20_134142_create_payroll_details_table.php:up,2026_03_12_175144_create_freelancers_table.php:up,2026_03_12_175145_create_freelancer_receipts_table.php:up]
- Alters `payrolls`, `payroll_periods`, `payroll_details`, and external `items` with overtime, gratification, variable taxable, non-taxable, calculation engine, Ley 21.735 employer reform, and item metadata columns [2026_02_12_add_company_and_period_fields_to_payroll_periods_table.php:up,2026_03_27_180000_add_fields_to_items_table.php:up,2026_11_15_000000_add_calculation_engine_fields_to_payrolls.php:PAYROLL_COLUMNS,2026_11_15_000002_add_employer_reform_and_limits_to_payrolls.php:COLUMNS]

## Invariants
- Uniqueness constraints: `payrolls(employee_id, period_year, period_month)` (`unique_employee_period`), `payroll_periods(company_id, year, month)` (`unique_company_period`), and `freelancers.rut` [2025_10_07_202357_create_payrolls_table.php:up,2026_02_12_add_company_and_period_fields_to_payroll_periods_table.php:up,2026_03_12_175144_create_freelancers_table.php:up]
- Enum bounds on `payrolls.status`, `payrolls.bank_account_type`, `payroll_details.type`, `freelancer_receipts.issuer|status`, and `items.calculation_type|assignment_type|currency`; `Schema::hasTable`/`Schema::hasColumn` guards on idempotent migrations and `DB::getDriverName() === 'pgsql'` guard on check-constraint drop [2025_10_07_202356_create_payroll_periods_table.php:up,2026_02_13_213000_remove_status_check_constraint_from_payroll_periods.php:up,2026_11_15_000000_add_calculation_engine_fields_to_payrolls.php:up]

## Side Effects
- Executes DDL schema creation, alteration, constraint mutations, and drops across 6 tables, including irreversible PostgreSQL `ALTER TABLE payroll_periods DROP CONSTRAINT IF EXISTS payroll_periods_status_check` [2025_10_07_202356_create_payroll_periods_table.php:up,2026_02_13_213000_remove_status_check_constraint_from_payroll_periods.php:up]

## Verification
- Run: `php artisan test`
