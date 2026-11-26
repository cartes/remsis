# Modules/AdminPanel/routes

## Overview
Web and API route definitions for AdminPanel dashboard, logout, super-admin settings/catalogs/BCCH/SII endpoints, company search, and JSON catalog lookups.

## Interface
- api.php: auth:sanctum v1 apiResource('adminpanels', AdminPanelController::class) named adminpanel [api.php:apiResource]
- web.php: POST admin/logout (admin.logout); GET admin/dashboard (admin.dashboard); /settings/* super-admin CRUD for afps, isapres, ccafs, mutuales, bancos, legal-parameters, banco-central (+credentials/sync-today), codigos-sii; GET settings/admin/companies (admin.companies.index); GET api/settings/{ccafs,mutuales,isapres,afps,bancos} JSON endpoints [web.php:Route]

## Invariants
- All /settings/* web routes enforce middleware ['web', 'auth', 'blockEmployeeOnAdmin', 'role:super-admin'] [web.php:settings]
- Dashboard (admin/dashboard), settings/admin/companies, and api/settings/* JSON routes require authenticated users with role:super-admin|admin [web.php:admin.dashboard] [web.php:admin.companies.index] [web.php:api/settings]
- api.php requires auth:sanctum middleware on /v1/adminpanels [api.php:middleware]
- web.php declares GET edit routes afps.edit, bancos.edit, isapres.edit, ccafs.edit targeting editAfp/editBanco/editIsapre/editCcaf on SettingsController [web.php:afps.edit]

## Side Effects
- Registers Laravel HTTP web and API route definitions into the global Router [api.php:Route] [web.php:Route]

## Verification
- Run: `php artisan test`
