# Modules/Core/app/Traits

## Overview
Modular multi-tenancy trait re-exporting App\Models\Concerns\BelongsToTenant for Core and module Eloquent models.

## Interface
- BelongsToTenant: trait composing App\Models\Concerns\BelongsToTenant [BelongsToTenant.php:BelongsToTenant]

## Invariants
- Delegates all tenant scoping and assignment invariants directly to App\Models\Concerns\BelongsToTenant [BelongsToTenant.php:BelongsToTenant]

## Side Effects
- Inherits Eloquent global scopes and model boot hooks from App\Models\Concerns\BelongsToTenant [BelongsToTenant.php:BelongsToTenant]

## Verification
- Run: `php artisan test`
