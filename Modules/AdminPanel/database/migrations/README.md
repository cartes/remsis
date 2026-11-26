# Modules/AdminPanel/database/migrations

## Overview
Database schema and data migrations creating AdminPanel catalog tables (afps, isapres, ccafs, banks, legal_parameters, mutuales, taxable_items_catalog, company_taxable_item) and seeding initial legal parameters and mutuales.

## Interface
- 2025_08_05_202013_create_afps_table.php: creates/drops afps (id, unique nombre, timestamps) [2025_08_05_202013_create_afps_table.php:up]
- 2025_08_05_202037_create_isapres_table.php: creates/drops isapres (id, unique nombre, timestamps) [2025_08_05_202037_create_isapres_table.php:up]
- 2025_08_05_202047_create_ccafs_table.php: creates/drops ccafs (id, unique nombre, timestamps) [2025_08_05_202047_create_ccafs_table.php:up]
- 2025_10_20_122118_create_banks_table.php: conditionally creates/drops banks (id, unique name, unique code, enum status active/inactive) [2025_10_20_122118_create_banks_table.php:up]
- 2026_02_07_000000_create_legal_parameters_table.php: creates/drops legal_parameters (unique key, value, label, description) and seeds 11 default Chilean legal parameters [2026_02_07_000000_create_legal_parameters_table.php:up]
- 2026_02_09_193847_create_mutuales_table.php: creates/drops mutuales (id, unique nombre, timestamps) [2026_02_09_193847_create_mutuales_table.php:up]
- 2026_02_09_201000_seed_mutuales_table.php: idempotently inserts ACHS, MUSEG, IST, ISL, Sin Mutual into mutuales (down is no-op) [2026_02_09_201000_seed_mutuales_table.php:up]
- 2026_03_15_230115_add_payroll_fields_to_afps_table.php: adds/drops rate (decimal 5,2 default 10.00) and commission (decimal 5,2 default 0.00) on afps [2026_03_15_230115_add_payroll_fields_to_afps_table.php:up]
- 2026_03_18_205912_create_taxable_items_tables.php: creates/drops taxable_items_catalog (unique code) and company_taxable_item pivot (unique [company_id, taxable_item_id], cascade FKs to companies and taxable_items_catalog) [2026_03_18_205912_create_taxable_items_tables.php:up]

## Invariants
- Unique constraints enforce deduplication on afps.nombre, isapres.nombre, ccafs.nombre, mutuales.nombre, banks.name, banks.code, legal_parameters.key, taxable_items_catalog.code, and company_taxable_item(company_id, taxable_item_id) [2025_08_05_202013_create_afps_table.php:up] [2025_10_20_122118_create_banks_table.php:up] [2026_02_07_000000_create_legal_parameters_table.php:up] [2026_03_18_205912_create_taxable_items_tables.php:up]
- 2026_02_09_201000_seed_mutuales_table.php intentionally leaves down() empty to preserve referential integrity on rollback [2026_02_09_201000_seed_mutuales_table.php:down]
- 2026_03_18_205912_create_taxable_items_tables.php requires the companies table to exist for its company_id foreign key [2026_03_18_205912_create_taxable_items_tables.php:up]

## Side Effects
- Executes DDL schema creation/alteration/drop operations and inserts default rows into legal_parameters and mutuales [2026_02_07_000000_create_legal_parameters_table.php:up] [2026_02_09_201000_seed_mutuales_table.php:up]

## Verification
- Run: `php artisan test`
