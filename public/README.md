# public

## Overview
HTTP front controller bootstrapping Composer autoloader, maintenance mode check, and Laravel request handling.

## Interface
- LARAVEL_START constant and HTTP entry point [index.php:LARAVEL_START]

## Invariants
- Short-circuits via storage/framework/maintenance.php if maintenance file exists before loading Laravel [index.php:maintenance]

## Side Effects
- Defines global LARAVEL_START, loads vendor/autoload.php and bootstrap/app.php, and handles incoming HTTP request [index.php:handleRequest]

## Verification
- Run: `php artisan test`
