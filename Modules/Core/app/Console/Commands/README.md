# Modules/Core/app/Console/Commands

## Overview
Artisan CLI commands for synchronizing Chilean daily UF/IPC cycles (10-9 legal cycle) and monthly previsional/tax indicators.

## Interface
- SyncIndicadoresCommand: signature remsis:sync-indicadores {--for-date=} {--cycle-start=}, handle(): int invoking EconomicIndicatorSyncService::sync() [SyncIndicadoresCommand.php:SyncIndicadoresCommand]
- SyncMonthlyIndicatorsCommand: signature remsis:sync-monthly-indicators {--period=}, handle(): int invoking MonthlyIndicatorSyncService::syncPeriod() [SyncMonthlyIndicatorsCommand.php:SyncMonthlyIndicatorsCommand]

## Invariants
- SyncIndicadoresCommand parses --for-date and --cycle-start in timezone America/Santiago normalized to startOfDay [SyncIndicadoresCommand.php:handle]
- Both commands catch Throwable, print error messages to console output, and return Command::FAILURE on error or Command::SUCCESS on completion [SyncIndicadoresCommand.php:handle] [SyncMonthlyIndicatorsCommand.php:handle]

## Side Effects
- Triggers outbound HTTP requests (BCCH or mindicador.cl/CMF) and upserts economic/previsional indicator tables and legacy legal_parameters via EconomicIndicatorSyncService and MonthlyIndicatorSyncService [SyncIndicadoresCommand.php:handle] [SyncMonthlyIndicatorsCommand.php:handle]
- Writes summary and error messages to Artisan stdout/stderr [SyncIndicadoresCommand.php:handle] [SyncMonthlyIndicatorsCommand.php:handle]

## Verification
- Run: `php artisan test`
