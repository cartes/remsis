# Modules/Users/database/seeders

## Overview
Database seeders creating base Spatie roles (`super-admin`, `admin`, `contador`, `employee`, `multi-company`) and default demo users.

## Interface
- `UsersDatabaseSeeder::run()`: Delegates to `UsersTableSeeder` [UsersDatabaseSeeder.php:run].
- `UsersTableSeeder::run()`: Idempotently creates Spatie roles (`super-admin`, `admin`, `contador`, `employee`, `multi-company` on guard `web`) and creates three seeded users (`admin@remsis.local`, `claudia@empresa.cl`, `carlos@empresa.cl`) [UsersTableSeeder.php:run].

## Invariants
- All seeded Spatie roles use `guard_name = 'web'` via `Role::firstOrCreate`, whereas `User::create` calls are non-idempotent if rerun against existing emails [UsersTableSeeder.php:run].

## Side Effects
- Inserts records into Spatie `roles`, `model_has_roles`, and `users` tables [UsersTableSeeder.php:run].

## Verification
- Run: `php artisan test`
