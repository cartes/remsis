# Modules/Payroll/routes

## Overview
Registers Sanctum v1 API resource routes for payrolls and web-authenticated, binding-scoped routes for company payroll views, freelancers, and freelancer receipts.

## Interface
- API (`auth:sanctum`, prefix `v1`): `apiResource('payrolls', PayrollController::class)->names('payroll')` [api.php:payrolls]
- Web (`auth`, `scopeBindings()`): `resource('payroll', PayrollController::class)->names('payroll')`, `GET /payrolls/company/{company?}` (`payrolls.byCompany`), and `companies/{company}/honorarios` CRUD/search routes (`companies.freelancers.*` and `companies.freelancers.receipts.*`) [web.php:payroll,payrolls.byCompany,companies.freelancers.index,companies.freelancers.receipts.store]

## Invariants
- API routes require `auth:sanctum`; web routes require `auth` and enforce scoped implicit model bindings via `scopeBindings()` so `{freelancer}` belongs to `{company}` and `{receipt}` belongs to `{freelancer}` [api.php:middleware,web.php:scopeBindings]

## Side Effects
- Registers HTTP routes into Laravel's router [api.php:Route,web.php:Route]

## Verification
- Run: `php artisan test`
