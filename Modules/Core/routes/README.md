# Modules/Core/routes

## Overview
Web and API route definitions for Core resource endpoints, economic activity autocomplete search, and SII RUT lookup.

## Interface
- api.php: auth:sanctum v1 apiResource('cores', CoreController::class) named core [api.php:apiResource]
- web.php: auth-protected resource('cores', CoreController::class) named core, GET economic-activities/search (economic-activities.search), and GET sii/consultar-rut/{rut} (sii.consultar-rut) [web.php:Route]

## Invariants
- All Core web routes require auth middleware and API routes require auth:sanctum middleware [web.php:middleware] [api.php:middleware]

## Side Effects
- Registers Core web and API route definitions into the Laravel Router [api.php:Route] [web.php:Route]

## Verification
- Run: `php artisan test`
