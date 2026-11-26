# Modules/Companies/database/migrations

## Overview
Thirteen schema migrations defining and evolving `companies`, `cost_centers`, `company_user` contextual membership columns, `users.tenant_id`, and `company_administrative_day_policies`.

## Interface
- `2025_08_05_213720_create_companies_table.php`: Creates `companies` (`id`, `name`, `rut`, `email`, `phone`, timestamps) [2025_08_05_213720_create_companies_table.php:up].
- `2025_08_08_173448_add_essential_fields_to_companies_table.php`: Adds legal, address, payroll payment, banking, and legal representative columns to `companies` [2025_08_08_173448_add_essential_fields_to_companies_table.php:up].
- `2025_08_11_200147_add_catalog_fk_to_companies_table.php` & `2025_08_12_150545_drop_afp_isapre_from_companies_table.php`: Adds `ccaf_id`, `isapre_id`, `afp_id` FKs (`nullOnDelete`), then drops `isapre_id` and `afp_id` [2025_08_11_200147_add_catalog_fk_to_companies_table.php:up] [2025_08_12_150545_drop_afp_isapre_from_companies_table.php:up].
- `2026_02_07_200000_create_cost_centers_table.php`: Creates `cost_centers` with FK to `companies` (`cascadeOnDelete`), `status` enum (`active`, `inactive`), and unique `['company_id', 'code']` [2026_02_07_200000_create_cost_centers_table.php:up].
- `2026_02_09_140000_add_remuneration_fields_to_companies_table.php`: Adds `weekly_hours` and JSON `work_schedule` to `companies` [2026_02_09_140000_add_remuneration_fields_to_companies_table.php:up].
- `2026_02_09_195219_add_mutual_id_to_companies_table.php`: Adds nullable `mutual_id` FK to `mutuales` (`nullOnDelete`) [2026_02_09_195219_add_mutual_id_to_companies_table.php:up].
- `2026_02_11_201000_add_gratification_fields_to_companies_table.php`: Adds `gratification_system` (default `art_50`) and `gratification_months` (default `12`) [2026_02_11_201000_add_gratification_fields_to_companies_table.php:up].
- `2026_03_17_000200_add_economic_activity_id_to_companies_table.php`: Adds nullable `economic_activity_id` FK to `economic_activities` (`set null`) [2026_03_17_000200_add_economic_activity_id_to_companies_table.php:up].
- `2026_03_19_121950_add_payment_frequency_to_companies_table.php`: Adds `payment_frequency` enum (`diario`, `semanal`, `mensual`, default `mensual`) [2026_03_19_121950_add_payment_frequency_to_companies_table.php:up].
- `2026_03_28_000002_add_tenant_id_to_companies_table.php`: Adds unique `companies.tenant_id` and indexed `users.tenant_id` FKs to `tenants` (`nullOnDelete`), and backfills 1:1 tenants for preexisting companies and users [2026_03_28_000002_add_tenant_id_to_companies_table.php:up].
- `2026_03_28_000006_add_membership_fields_to_company_user_table.php`: Adds `role`, JSON `permissions`, `is_external` (default `false`), and `delegated_by` FK to `users` (`nullOnDelete`) on `company_user` [2026_03_28_000006_add_membership_fields_to_company_user_table.php:up].
- `2026_05_27_020000_create_company_administrative_day_policies_table.php`: Creates `company_administrative_day_policies` with unique `company_id` FK (`cascadeOnDelete`), `is_enabled`, `days_per_cycle`, `unit` (`full_day`/`half_day`), and `cycle_type` (`annual`/`semiannual`) [2026_05_27_020000_create_company_administrative_day_policies_table.php:up].

## Invariants
- `companies.tenant_id` has a unique constraint enforcing 1:1 `Company`↔`Tenant` mapping [2026_03_28_000002_add_tenant_id_to_companies_table.php:up].
- `cost_centers` enforces composite uniqueness on `['company_id', 'code']` and cascades deletion with `companies` [2026_02_07_200000_create_cost_centers_table.php:up].
- `company_administrative_day_policies` enforces unique `company_id` (at most one policy per company) and cascades deletion with `companies` [2026_05_27_020000_create_company_administrative_day_policies_table.php:up].

## Side Effects
- Executes DDL (`CREATE TABLE`, `ALTER TABLE`, `DROP TABLE`) on `companies`, `cost_centers`, `users`, `company_user`, and `company_administrative_day_policies` [2025_08_05_213720_create_companies_table.php:up] [2026_05_27_020000_create_company_administrative_day_policies_table.php:up].
- `2026_03_28_000002_add_tenant_id_to_companies_table.php` performs DML backfill: inserts rows into `tenants` and updates `companies.tenant_id`, `companies.rut`, and `users.tenant_id` for preexisting records [2026_03_28_000002_add_tenant_id_to_companies_table.php:up].

## Verification
- Run: `php artisan test`
