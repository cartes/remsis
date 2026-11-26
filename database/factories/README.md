# database/factories

## Overview
Eloquent model factory for generating Modules\Users\Models\User records in tests and seeding.

## Interface
- UserFactory::$model = Modules\Users\Models\User::class [UserFactory.php:$model]
- UserFactory::definition(): array [UserFactory.php:definition]
- UserFactory::unverified(): static [UserFactory.php:unverified]

## Invariants
- Caches hashed default password ('password') in static $password across factory invocations [UserFactory.php:definition]

## Side Effects
- None

## Verification
- Run: `php artisan test`
