# Modules/Core/app/Services

## Overview
External API clients and synchronization orchestrators for Banco Central (BCCH Siete), mindicador.cl/CMF, monthly Chilean legal/previsional indicators, and SII company RUT consultation.

## Interface
- BancoCentralApiService::fetchMonthlyIpcVariation(string $username, string $password, CarbonImmutable $referencePeriod): array, fetchUfValue(string $username, string $password, CarbonImmutable $date): array [BancoCentralApiService.php:BancoCentralApiService]
- EconomicIndicatorSyncService::ensureTodayUfIsAvailable(bool $force = false): array, sync(?CarbonImmutable $referenceDate = null, ?CarbonImmutable $cycleStart = null): array [EconomicIndicatorSyncService.php:EconomicIndicatorSyncService]
- MindicadorApiService::getTodayIndicators(): array, getIndicatorForDate(string $indicator, CarbonInterface $date): float, getHistoricalIndicator(string $indicator, int $year): array [MindicadorApiService.php:MindicadorApiService]
- MonthlyIndicatorSyncService::syncPeriod(?string $period = null): MonthlyIndicator, legalValuesFor(?string $periodKey = null): array, legalRatesFor(?string $periodKey = null): array, legalWeeklyHoursFor(string $periodKey): int, static afpKey(?string $codeOrName): string, buildAfpRatesPayload(?string $periodKey = null): array, buildDefaultIutBrackets(): array, buildDefaultFamilyAllowanceBrackets(?string $periodKey = null): array [MonthlyIndicatorSyncService.php:MonthlyIndicatorSyncService]
- SiiService::fetchCompanyDataByRut(string $rut): array [SiiService.php:SiiService]

## Invariants
- BancoCentralApiService queries series G073.IPC.VAR.2023.M and F073.UFF.PRE.Z.D, requires Codigo === 0, parses d-m-Y dates in America/Santiago, rounds published IPC to 1 decimal, rounds UF to 2 decimals, and falls back to a 7-day window if single-day UF request fails [BancoCentralApiService.php:fetchMonthlyIpcVariation] [BancoCentralApiService.php:fetchUfValue] [BancoCentralApiService.php:requestSeries]
- EconomicIndicatorSyncService implements the Chilean 10-to-9 daily UF legal cycle formula (factor = (1 + ipc/100)^(1/days), rounded daily to 2 decimals), requires configured BCCH credentials, skips repeated non-forced daily attempts on the same Santiago day, and falls back to cached legal_parameters.ipc_value when BCCH IPC lookup fails during daily sync [EconomicIndicatorSyncService.php:ensureTodayUfIsAvailable] [EconomicIndicatorSyncService.php:sync] [EconomicIndicatorSyncService.php:calculateDailyUfValues]
- MindicadorApiService falls back to CMF API (services.cmf.key / CMF_API_KEY) for uf/utm/ipc in getIndicatorForDate() and normalizes Chilean number formatting (dot thousands, comma decimals) [MindicadorApiService.php:getIndicatorForDate] [MindicadorApiService.php:fetchFromCmfFallback]
- MonthlyIndicatorSyncService validates YYYY-MM periods, requires non-empty config('core.legal_indicators.periods'), applies Ley 21.561 weekly hours progression (45h -> 44h from 2024-05 -> 42h from 2026-05 -> 40h from 2028-05), falls back to local DB or static defaults (UF 38500, UTM 68034, IPC 0.40) if external APIs fail, and wraps monthly_indicators + child relational tables + legacy legal_parameters writes inside DB::transaction() [MonthlyIndicatorSyncService.php:syncPeriod] [MonthlyIndicatorSyncService.php:resolveEconomicValues] [MonthlyIndicatorSyncService.php:legalWeeklyHoursFor]
- SiiService defaults to config('services.sii.driver', 'mock') and falls back to mock data if external api.sre.cl lookup fails [SiiService.php:fetchCompanyDataByRut] [SiiService.php:fetchFromExternalApi]

## Side Effects
- Performs outbound HTTP GET requests to si3.bcentral.cl, mindicador.cl, api.cmfchile.cl, and api.sre.cl [BancoCentralApiService.php:requestSeries] [MindicadorApiService.php:getTodayIndicators] [MindicadorApiService.php:fetchFromCmfFallback] [SiiService.php:fetchFromExternalApi]
- Upserts and deletes rows in bcch_credentials, monthly_ipc_values, daily_uf_values, monthly_indicators, monthly_afp_rates, monthly_iut_brackets, monthly_family_allowance_brackets, and legal_parameters [EconomicIndicatorSyncService.php:ensureTodayUfIsAvailable] [EconomicIndicatorSyncService.php:sync] [MonthlyIndicatorSyncService.php:syncPeriod] [MonthlyIndicatorSyncService.php:syncRelationalDetails] [MonthlyIndicatorSyncService.php:syncLegacyLegalParameters]
- Writes error log entries via logger()->error() on external SII API exceptions [SiiService.php:fetchFromExternalApi]

## Verification
- Run: `php artisan test`
