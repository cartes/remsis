# app/Models

## Overview
Root Eloquent User model alias delegating to Modules\Users\Models\User and shared model concerns.

## Interface
- App\Models\User extends Modules\Users\Models\User [User.php:User]
- Concerns: [./Concerns/README.md](./Concerns/README.md) - Eloquent BelongsToTenant trait enforcing strict multi-tenant global scoping and write-time tenant isolation.

## Invariants
- App\Models\User must remain an empty subclass/alias of Modules\Users\Models\User for compatibility with Laravel defaults [User.php:User]

## Side Effects
- None

## Verification
- Run: `php artisan test`
