# Modules/AdminPanel/app/Http/Controllers

## Overview
Primary HTTP controllers for the AdminPanel dashboard, base catalog CRUD/JSON endpoints, legal parameter updates, Banco Central credential/sync management, and company search API, plus the Auth controller subpackage.

## Interface
- Controller: Base module controller using AuthorizesRequests, DispatchesJobs, and ValidatesRequests [Controller.php:Controller]
- AdminPanelController::index(), create(), store(Request $request), show($id), edit($id), update(Request $request, $id), destroy($id), logout(Request $request) [AdminPanelController.php:AdminPanelController]
- BancoCentralSettingsController::index(), updateCredentials(Request $request): RedirectResponse, syncToday(EconomicIndicatorSyncService $syncService): RedirectResponse [BancoCentralSettingsController.php:BancoCentralSettingsController]
- CompaniesApiController::index(Request $request), create(), store(Request $request), show($id), edit($id), update(Request $request, $id), destroy($id) [CompaniesApiController.php:CompaniesApiController]
- SettingsController::index(), legal(), siiCodes(), storeAfp/Isapre/Ccaf/Mutual/Banco, updateAfp/Isapre/Ccaf/Mutual/Banco, destroyAfp/Isapre/Ccaf/Mutual/Banco, afpJson/isapreJson/ccafJson/mutualJson/bancoJson, updateLegalParameters(Request $request) [SettingsController.php:SettingsController]
- Auth: [./Auth/README.md](./Auth/README.md) - HTTP controllers handling AdminPanel session authentication, role-based post-login routing, user registration, password confirmation/update/reset, and email verification.

## Invariants
- Non-super-admin users in AdminPanelController::index and CompaniesApiController::index are scoped strictly to companies passing $user->canAccessCompany($c) [AdminPanelController.php:index] [CompaniesApiController.php:index]
- SettingsController::updateLegalParameters ignores locked keys uf_value and ipc_value so UF and IPC remain managed exclusively by Banco Central synchronization [SettingsController.php:updateLegalParameters]
- Base catalog store/update actions enforce uniqueness on nombre (afps, isapres, ccafs, mutuales) and name (banks) [SettingsController.php:storeAfp] [SettingsController.php:storeBanco] [SettingsController.php:updateAfp] [SettingsController.php:updateBanco]
- BancoCentralSettingsController::updateCredentials requires password when no BcchCredential exists yet and allows nullable password to preserve the stored secret on updates [BancoCentralSettingsController.php:updateCredentials]
- BancoCentralSettingsController::index enables showManualSyncTodayButton only for super-admin users when today's UF is missing and non-empty BCCH credentials exist [BancoCentralSettingsController.php:index]
- SettingsController::legal guards queries against monthly_indicators and lre_concepts_dictionary with Schema::hasTable checks [SettingsController.php:legal]

## Side Effects
- Logs out authenticated user, invalidates session, and regenerates CSRF token on AdminPanelController::logout [AdminPanelController.php:logout]
- Creates, updates, and deletes records in afps, isapres, ccafs, mutuales, banks, legal_parameters, and bcch_credentials [SettingsController.php:storeAfp] [SettingsController.php:updateLegalParameters] [BancoCentralSettingsController.php:updateCredentials]
- Invokes EconomicIndicatorSyncService::ensureTodayUfIsAvailable(force: true) which may perform outbound BCCH HTTP requests and update daily_uf_values, monthly_ipc_values, and legal_parameters [BancoCentralSettingsController.php:syncToday]

## Verification
- Run: `php artisan test`
