# Modules/Users/database/migrations

## Overview
Database migrations extending the `users` table with `type`, `metadata`, and nullable `company_id` foreign key.

## Interface
- `2025_07_02_221257_add_user_type_and_metadata_to_users_table.php`: Adds `type` (default `'employee'`) and nullable JSON `metadata` to `users` [2025_07_02_221257_add_user_type_and_metadata_to_users_table.php:up].
- `2025_08_05_213814_add_company_id_to_users_table.php`: Adds nullable `company_id` FK referencing `companies` (`nullOnDelete`) [2025_08_05_213814_add_company_id_to_users_table.php:up].

## Invariants
- `2025_08_05_213814_add_company_id_to_users_table.php::down()` is an empty no-op closure and does not drop `company_id` on rollback [2025_08_05_213814_add_company_id_to_users_table.php:down].

## Side Effects
- Executes `ALTER TABLE users` DDL to add/drop columns and foreign key constraints [2025_07_02_221257_add_user_type_and_metadata_to_users_table.php:up] [2025_08_05_213814_add_company_id_to_users_table.php:up].

## Verification
- Run: `php artisan test`
