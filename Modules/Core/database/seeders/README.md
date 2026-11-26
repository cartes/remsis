# Modules/Core/database/seeders

## Overview
Idempotent Core database seeders loading SII economic activities from packaged JSON, official DT LRE concepts dictionary, and offline baseline monthly indicators.

## Interface
- CoreDatabaseSeeder::run(): void invoking EconomicActivitySeeder, LreConceptsSeeder, and MonthlyIndicatorSeeder [CoreDatabaseSeeder.php:run]
- EconomicActivitySeeder::run(): void reading __DIR__.'/data/sii_codes.json' and upserting EconomicActivity records with uppercase UTF-8 names [EconomicActivitySeeder.php:run]
- LreConceptsSeeder::run(): void upserting 24 official DT LRE concepts across taxable/non-taxable earnings, legal/voluntary/judicial deductions, and employer contributions [LreConceptsSeeder.php:run]
- MonthlyIndicatorSeeder::run(): void seeding current Santiago month MonthlyIndicator and relational AFP/IUT/family-allowance records offline using MonthlyIndicatorSyncService helpers [MonthlyIndicatorSeeder.php:run]

## Invariants
- All leaf seeders use updateOrCreate for idempotent execution [EconomicActivitySeeder.php:run] [LreConceptsSeeder.php:run] [MonthlyIndicatorSeeder.php:run]
- EconomicActivitySeeder requires __DIR__.'/data/sii_codes.json' to exist and contain a non-empty JSON array, returning early with console error otherwise [EconomicActivitySeeder.php:run]
- MonthlyIndicatorSeeder operates without external network calls using baseline values (UF 38500.00, UF prev 38400.00, UTM 68034.00, UTA 816408.00, IPC 0.40, source='seeder') [MonthlyIndicatorSeeder.php:run]

## Side Effects
- Reads __DIR__.'/data/sii_codes.json' from disk and writes progress/status messages to Artisan console output [EconomicActivitySeeder.php:run]
- Upserts rows in economic_activities, lre_concepts_dictionary, monthly_indicators, monthly_afp_rates, monthly_iut_brackets, and monthly_family_allowance_brackets [EconomicActivitySeeder.php:run] [LreConceptsSeeder.php:run] [MonthlyIndicatorSeeder.php:run]

## Verification
- Run: `php artisan test`
