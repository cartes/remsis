# Modules/Core/database/migrations

## Overview
Database schema and data migrations for BCCH credentials, monthly IPC/daily UF series, economic activities, tenants, monthly previsional indicators and bracket tables, LRE concepts dictionary, operational tenant_id backfills, and Ley 21.735 employer rates.

## Interface
- 2026_03_14_013800_create_bcch_credentials_table.php: creates/drops bcch_credentials (text username, text password) [2026_03_14_013800_create_bcch_credentials_table.php:up]
- 2026_03_14_013900_create_monthly_ipc_values_table.php: creates/drops monthly_ipc_values (unique [year, month], decimal(8,4) value, default series G073.IPC.VAR.2023.M) [2026_03_14_013900_create_monthly_ipc_values_table.php:up]
- 2026_03_14_014000_create_daily_uf_values_table.php: creates/drops daily_uf_values (cascade FK monthly_ipc_value_id, unique date, indexed cycle_start_date/cycle_end_date, decimal(12,2) value) [2026_03_14_014000_create_daily_uf_values_table.php:up]
- 2026_03_14_020500_add_daily_sync_tracking_to_bcch_credentials_table.php: adds/drops last_daily_sync_attempted_for, last_daily_sync_attempted_at, last_daily_sync_succeeded_at, last_daily_sync_error [2026_03_14_020500_add_daily_sync_tracking_to_bcch_credentials_table.php:up]
- 2026_03_14_023100_normalize_bcch_ipc_values.php: data migration rounding existing monthly_ipc_values and legal_parameters.ipc_value to 1 decimal (down is no-op) [2026_03_14_023100_normalize_bcch_ipc_values.php:up]
- 2026_03_17_000100_create_economic_activities_table.php: creates/drops economic_activities (unique indexed code, text name, nullable category, no timestamps) [2026_03_17_000100_create_economic_activities_table.php:up]
- 2026_03_28_000001_create_tenants_table.php: creates/drops tenants (name, nullable unique rut, unique slug, indexed status default active, json settings, timestamps, softDeletes) [2026_03_28_000001_create_tenants_table.php:up]
- 2026_03_28_000003_create_monthly_indicators_table.php: creates/drops monthly_indicators (unique period YYYY-MM), monthly_afp_rates, monthly_iut_brackets, and monthly_family_allowance_brackets with cascade FKs [2026_03_28_000003_create_monthly_indicators_table.php:up]
- 2026_03_28_000004_create_lre_concepts_dictionary_table.php: creates/drops lre_concepts_dictionary (unique code, 6-value classification enum, labor/tax flags) and conditionally adds nullable lre_concept_id FK to items [2026_03_28_000004_create_lre_concepts_dictionary_table.php:up]
- 2026_05_28_000002_add_tenant_id_to_remaining_operational_tables.php: adds/drops nullable indexed tenant_id FK on payrolls, payroll_periods, cost_centers, administrative_day_requests, employee_administrative_day_balances, administrative_day_usages, freelancers, freelancer_receipts and backfills from companies.tenant_id [2026_05_28_000002_add_tenant_id_to_remaining_operational_tables.php:up]
- 2026_11_15_000001_add_employer_contribution_rates_to_monthly_indicators.php: adds/drops employer_afp_rate, employer_protected_return_rate, employer_life_expectancy_rate, afc_indefinite_11y_employer_rate on monthly_indicators [2026_11_15_000001_add_employer_contribution_rates_to_monthly_indicators.php:up]

## Invariants
- Unique constraints enforce deduplication on monthly_ipc_values(year, month), daily_uf_values.date, economic_activities.code, tenants.rut, tenants.slug, monthly_indicators.period, monthly_afp_rates(monthly_indicator_id, afp_code), monthly_iut_brackets(monthly_indicator_id, bracket_number), monthly_family_allowance_brackets(monthly_indicator_id, bracket_letter), and lre_concepts_dictionary.code [2026_03_14_013900_create_monthly_ipc_values_table.php:up] [2026_03_28_000001_create_tenants_table.php:up] [2026_03_28_000003_create_monthly_indicators_table.php:up] [2026_03_28_000004_create_lre_concepts_dictionary_table.php:up]
- 2026_03_14_023100_normalize_bcch_ipc_values.php is an irreversible data migration (down() is empty) [2026_03_14_023100_normalize_bcch_ipc_values.php:down]
- 2026_05_28_000002_add_tenant_id_to_remaining_operational_tables.php backfills tenant_id in chunks of 200 rows from companies.tenant_id where tenant_id is null and company_id is not null [2026_05_28_000002_add_tenant_id_to_remaining_operational_tables.php:backfillTenantId]

## Side Effects
- Executes DDL schema migrations across Core and cross-module operational tables (items, payrolls, payroll_periods, cost_centers, administrative_day_*, freelancers, freelancer_receipts) and updates rows in monthly_ipc_values, legal_parameters, and operational tenant_id columns [2026_03_14_023100_normalize_bcch_ipc_values.php:up] [2026_03_28_000004_create_lre_concepts_dictionary_table.php:up] [2026_05_28_000002_add_tenant_id_to_remaining_operational_tables.php:up]

## Verification
- Run: `php artisan test`
