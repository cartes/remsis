# Modules/AdminPanel/database/factories

## Overview
Eloquent model factory definitions for AdminPanel models.

## Interface
- BankFactoryFactory::definition(): array returning fake unique company bank name, unique swiftBicNumber code, and status='active' [BankFactoryFactory.php:BankFactoryFactory]

## Invariants
- BankFactoryFactory sets protected $model = \Modules\AdminPanel\Models\BankFactory::class (note: references BankFactory rather than Bank) [BankFactoryFactory.php:$model]

## Side Effects
- None

## Verification
- Run: `php artisan test`
