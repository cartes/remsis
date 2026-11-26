# Modules/Employees/app/Events

## Overview
Domain event payload dispatched when an employee submits an administrative day request.

## Interface
- `AdministrativeDayRequested` (uses `Dispatchable`, `SerializesModels`) with public property `AdministrativeDayRequest $request` and `__construct(AdministrativeDayRequest $request)` [AdministrativeDayRequested.php:AdministrativeDayRequested]

## Invariants
- Enforces `declare(strict_types=1)` requiring a `Modules\Employees\Models\AdministrativeDayRequest` instance [AdministrativeDayRequested.php:__construct]

## Side Effects
- None

## Verification
- Run: `php artisan test`
