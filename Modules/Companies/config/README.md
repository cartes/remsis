# Modules/Companies/config

## Overview
Module configuration array declaring the Companies module name.

## Interface
- `config.php`: Returns `['name' => 'Companies']`, merged under config key `companies` by `CompaniesServiceProvider` [config.php:name].

## Invariants
- None

## Side Effects
- None

## Verification
- Run: `php artisan test`
