# Modules/Requests/app/Http/Controllers

## Overview
Scaffolded CRUD resource controller for the Requests module.

## Interface
- RequestsController extends App\Http\Controllers\Controller [RequestsController.php:RequestsController]
- index(), create(), store(Request), show($id), edit($id), update(Request, $id), destroy($id) [RequestsController.php:index]

## Invariants
- create(), show(), and edit() reference requests::create, requests::show, and requests::edit views which do not exist in resources/views [RequestsController.php:create]
- store(), update(), and destroy() are empty no-op stubs [RequestsController.php:store]

## Side Effects
- None

## Verification
- Run: `php artisan test`
