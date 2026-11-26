# app/Rules

## Overview
Custom Laravel validation rule and normalizer for Chilean RUT identifiers using modulus-11 verification.

## Interface
- Rut::normalize(?string): ?string [Rut.php:normalize]
- Rut::validate(string, mixed, Closure): void [Rut.php:validate]
- Rut::isValidRut(?string): bool [Rut.php:isValidRut]

## Invariants
- Canonical normalized format strips dots/separators, trims leading zeros, uppercases K, and formats as {numero}-{dv} [Rut.php:normalize]
- isValidRut treats empty/null values as valid (presence must be enforced separately with required) [Rut.php:isValidRut]
- Computes verifier digit via Chilean modulus-11 algorithm (11->0, 10->K) [Rut.php:isValidRut]

## Side Effects
- None

## Verification
- Run: `php artisan test`
