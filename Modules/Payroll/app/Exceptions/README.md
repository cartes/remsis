# Modules/Payroll/app/Exceptions

## Overview
Domain exception class (`PayrollException`) for user-facing payroll calculation guard failures.

## Interface
- `PayrollException` (extends `DomainException`) with static factories `periodLocked(PayrollPeriod $period)` and `missingIndicators(PayrollPeriod $period)` [PayrollException.php:periodLocked,missingIndicators]

## Invariants
- None

## Side Effects
- None

## Verification
- Run: `php artisan test`
