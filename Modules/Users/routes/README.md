# Modules/Users/routes

## Overview
Web and API route definitions for global user administration, status toggling, company attachment, and role listing.

## Interface
- `api.php`: Registers `apiResource('users', UserController::class)` under `auth:sanctum` and prefix `v1` (named `api.users.*` via `RouteServiceProvider`) [api.php:apiResource].
- `web.php`: Registers `users.*` and `roles.index` under `['web', 'auth', 'role:super-admin|admin']` with prefix `users` (including `users.json`, `users.toggleStatus`, `users.attach-company`), plus `admin.users.index` (`GET /admin/users`) under `['web', 'auth', 'role:super-admin|admin|contador']` [web.php:users.index] [web.php:admin.users.index].

## Invariants
- All `/users/*` web endpoints require `auth` and Spatie role `super-admin|admin`; `/admin/users` additionally permits `contador` [web.php:role:super-admin|admin] [web.php:role:super-admin|admin|contador].
- API user resource routes require `auth:sanctum` under `/api/v1` [api.php:auth:sanctum].

## Side Effects
- Registers HTTP route definitions into Laravel's router during `RouteServiceProvider::map()` [api.php:Route] [web.php:Route].

## Verification
- Run: `php artisan test`
