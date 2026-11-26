# database/migrations

## Overview
Root Laravel database migrations creating auth/session/cache/queue/permission tables, SII/bank/notification catalogs, company_user pivot, items/employee_items, and incremental column/index alterations.

## Interface
- users, password_reset_tokens, sessions tables [0001_01_01_000000_create_users_table.php:up]
- cache, cache_locks tables [0001_01_01_000001_create_cache_table.php:up]
- jobs, job_batches, failed_jobs tables [0001_01_01_000002_create_jobs_table.php:up]
- Spatie permission tables (permissions, roles, model_has_permissions, model_has_roles, role_has_permissions) [2025_07_02_221002_create_permission_tables.php:up]
- users.status & users.profile_photo [2025_08_05_165113_add_status_to_users_table.php:up, 2026_02_09_132310_add_avatar_to_users_table.php:up]
- companies indexes, bank_id FK, notes, allows_overtime, unique slug [2026_02_06_130836_add_indexes_to_companies_table.php:up, 2026_02_07_235948_add_bank_id_to_companies_table.php:up, 2026_02_08_151138_add_notes_to_companies_table.php:up, 2026_02_14_012951_add_allows_overtime_to_companies_table.php:up, 2026_03_15_023637_add_slug_to_companies_table.php:up]
- legal_parameters employer_pension_contribution_rate row [2026_02_07_032955_add_employer_pension_contribution_to_legal_parameters_table.php:up]
- codigos_sii, notifications, bancos tables [2026_02_07_132309_create_codigos_sii_table.php:up, 2026_02_07_132947_create_notifications_table.php:up, 2026_02_07_163059_create_bancos_table.php:up]
- payrolls.overtime_amount & gratification_amount [2026_02_14_013144_add_overtime_and_gratification_amounts_to_payrolls_table.php:up]
- employees.is_in_payroll & payment_method [2026_03_12_172143_add_is_in_payroll_to_employees_table.php:up, 2026_03_25_162224_add_payment_method_to_employees_table.php:up]
- company_user pivot table [2026_03_15_022930_create_company_user_table.php:up]
- items & employee_items tables with allowance data migration [2026_03_25_193154_create_items_table.php:up, 2026_03_25_193155_create_employee_items_table.php:up]

## Invariants
- create_permission_tables requires config/permission.php table_names to be loaded or throws Exception [2025_07_02_221002_create_permission_tables.php:up]
- company_user enforces unique (user_id, company_id) with cascade deletes [2026_03_15_022930_create_company_user_table.php:up]
- items enforces unique (company_id, code) and enum type values [2026_03_25_193154_create_items_table.php:up]
- add_status_to_users_table::down is a no-op and add_slug_to_companies_table (023532) is an empty no-op migration [2025_08_05_165113_add_status_to_users_table.php:down, 2026_03_15_023532_add_slug_to_companies_table.php:up]

## Side Effects
- Executes DDL schema creation/alteration across core and module tables [0001_01_01_000000_create_users_table.php:up]
- Flushes Spatie permission cache key on migration [2025_07_02_221002_create_permission_tables.php:up]
- Performs DML inserts/updates: seeds employer_pension_contribution_rate, backfills unique company slugs, and migrates employees.meal_allowance/mobility_allowance into items/employee_items before dropping those columns [2026_02_07_032955_add_employer_pension_contribution_to_legal_parameters_table.php:up, 2026_03_15_023637_add_slug_to_companies_table.php:up, 2026_03_25_193155_create_employee_items_table.php:migrateAllowancesToItems]

## Verification
- Run: `php artisan test`
