# Modules/Core/app/Http/Controllers

## Overview
Core HTTP controllers providing placeholder module CRUD actions, economic activity autocomplete search, and SII company lookup by RUT.

## Interface
- CoreController::index(), create(), store(Request $request), show($id), edit($id), update(Request $request, $id), destroy($id) [CoreController.php:CoreController]
- EconomicActivityController::search(Request $request) returning up to 20 matching [id, code, name] JSON records; consultRut(string $rut, SiiService $siiService) returning JSON company metadata [EconomicActivityController.php:EconomicActivityController]

## Invariants
- EconomicActivityController::search returns an empty JSON array when strlen(query) < 2 and query parameter all is empty, and caps results at 20 rows [EconomicActivityController.php:search]
- EconomicActivityController::consultRut strips non-[0-9kK] characters and rejects cleaned RUTs shorter than 8 characters with HTTP 422 JSON error [EconomicActivityController.php:consultRut]

## Side Effects
- EconomicActivityController::search executes LIKE queries on economic_activities [EconomicActivityController.php:search]
- EconomicActivityController::consultRut invokes SiiService::fetchCompanyDataByRut() which may issue an external HTTP call to api.sre.cl and query economic_activities [EconomicActivityController.php:consultRut]

## Verification
- Run: `php artisan test`
