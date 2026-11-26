# Modules/Employees/database/migrations

## Overview
20 database migrations defining and evolving the Employees relational schema (`employees`, `employee_documents`, `employee_logs`, `employment_contracts`, `attendance_records`, administrative day tables, `vacation_requests`, `medical_leaves`), cross-module tenant/LRE/HR columns, and data backfills.

## Interface
- Creates 10 tables: `employees`, `employee_documents`, `employee_logs`, `employment_contracts`, `attendance_records`, `employee_administrative_day_balances`, `administrative_day_usages`, `administrative_day_requests`, `vacation_requests`, `medical_leaves` [2025_08_20_203843_employees_migrqation.php:up,2026_11_16_000003_create_medical_leaves_table.php:up]
- Alters cross-module tables: `items` (`tenant_id`, LRE flags), `employee_items` (`tenant_id`, `company_id`), `companies` (`vacation_days_per_year`), and `payrolls` (`medical_leave_days`) [2026_03_28_000005_create_employment_contracts_and_lre_links.php:up,2026_05_28_000001_add_tenant_and_company_to_subordinate_tables.php:up,2026_11_16_000002_create_vacation_requests_table.php:up,2026_11_16_000003_create_medical_leaves_table.php:up]

## Invariants
- Uniqueness constraints: `employees.user_id`, `employees.rut`, `attendance_records(employee_id, date)` (`employee_date_unique`), `employee_administrative_day_balances(company_id, employee_id, cycle_key)` (`emp_policy_cycle_unique`), `administrative_day_usages.attendance_record_id`, and `administrative_day_requests(employee_id, requested_date)` (`emp_req_date_unique`) [2025_08_20_203843_employees_migrqation.php:up,2026_05_27_010000_normalize_attendance_records_table.php:up,2026_05_27_030000_create_administrative_day_balances_and_usages_tables.php:up,2026_05_27_040000_create_administrative_day_requests_table.php:up]
- Deleting an `employees` row cascades across all 9 subordinate employee tables; newer migrations use `Schema::hasTable`/`Schema::hasColumn` idempotency guards [2026_03_28_000005_create_employment_contracts_and_lre_links.php:up,2026_05_28_000001_add_tenant_and_company_to_subordinate_tables.php:up]

## Side Effects
- Executes DDL schema creation/alteration/drops across 14 tables [2025_08_20_203843_employees_migrqation.php:up]
- Executes data backfills/mutations during `up()`: default contract & tenant backfill, irreversible duplicate deletion and justification normalization on `attendance_records`, 200-row chunked subordinate tenant/company backfill, `health_contribution_unit = 'CLP'` backfill for values `>= 100`, and `employment_contracts.valid_from = start_date` backfill [2026_03_28_000005_create_employment_contracts_and_lre_links.php:up,2026_05_27_010000_normalize_attendance_records_table.php:up,2026_05_28_000001_add_tenant_and_company_to_subordinate_tables.php:backfillSubordinateTables,2026_11_15_000003_add_health_unit_apv_regime_and_family_bracket_to_employees.php:up,2026_11_16_000001_add_validity_to_employment_contracts.php:up]

## Verification
- Run: `php artisan test`
