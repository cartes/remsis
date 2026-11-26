# Modules/Users/config

## Overview
Module configuration array declaring the Users module name.

## Interface
- `config.php`: Returns `['name' => 'Users']`, merged under config key `users` by `UsersServiceProvider` [config.php:name].

## Invariants
- None

## Side Effects
- None

## Verification
- Run: `php artisan test`
