# Modules/AdminPanel/database/seeders

## Overview
Idempotent database seeders populating Chilean previsional entities (AFPs, Isapres, CCAFs, Mutuales), banks/fintechs, and the taxable items catalog.

## Interface
- AdminPanelDatabaseSeeder::run(): void calling AfpSeeder, IsapreSeeder, CcafSeeder, MutualSeeder, and TaxableItemsSeeder (note: does not invoke BankSeeder) [AdminPanelDatabaseSeeder.php:run]
- AfpSeeder::run() seeding 6 Chilean AFPs via firstOrCreate [AfpSeeder.php:run]
- BankSeeder::run() seeding 26 Chilean banks/wallets/payment providers via firstOrCreate [BankSeeder.php:run]
- CcafSeeder::run() seeding 5 CCAFs via firstOrCreate [CcafSeeder.php:run]
- IsapreSeeder::run() seeding 7 health entities (6 Isapres + Fonasa) via firstOrCreate [IsapreSeeder.php:run]
- MutualSeeder::run(): void seeding 5 mutuales via firstOrCreate [MutualSeeder.php:run]
- TaxableItemsSeeder::run(): void seeding 5 taxable item codes (HE01, CO01, SC01, BI01, AG01) via firstOrCreate [TaxableItemsSeeder.php:run]

## Invariants
- All leaf seeders use firstOrCreate to remain idempotent across repeated runs [AfpSeeder.php:run] [BankSeeder.php:run] [CcafSeeder.php:run] [IsapreSeeder.php:run] [MutualSeeder.php:run] [TaxableItemsSeeder.php:run]

## Side Effects
- Inserts missing catalog rows into afps, banks, ccafs, isapres, mutuales, and taxable_items_catalog [AdminPanelDatabaseSeeder.php:run] [BankSeeder.php:run]

## Verification
- Run: `php artisan test`
