# Modules/Core/app/Listeners

## Overview
Event listener ensuring today's daily UF value is synced locally when a user authenticates.

## Interface
- EnsureDailyUfIsSynced::handle(Login $event): void delegating to EconomicIndicatorSyncService::ensureTodayUfIsAvailable() [EnsureDailyUfIsSynced.php:EnsureDailyUfIsSynced]

## Invariants
- Executes synchronously on Illuminate\Auth\Events\Login events and calls ensureTodayUfIsAvailable() with force=false so at most one automatic attempt runs per day [EnsureDailyUfIsSynced.php:handle]

## Side Effects
- May perform outbound BCCH API requests and mutate bcch_credentials, daily_uf_values, monthly_ipc_values, and legal_parameters during user login [EnsureDailyUfIsSynced.php:handle]

## Verification
- Run: `php artisan test`
