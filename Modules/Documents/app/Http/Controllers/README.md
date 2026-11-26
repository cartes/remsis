# Modules/Documents/app/Http/Controllers

## Overview
Scaffolded CRUD resource controller for the Documents module.

## Interface
- DocumentsController extends App\Http\Controllers\Controller [DocumentsController.php:DocumentsController]
- index(), create(), store(Request), show($id), edit($id), update(Request, $id), destroy($id) [DocumentsController.php:index]

## Invariants
- create(), show(), and edit() reference documents::create, documents::show, and documents::edit views which do not exist in resources/views [DocumentsController.php:create]
- store(), update(), and destroy() are empty no-op stubs [DocumentsController.php:store]

## Side Effects
- None

## Verification
- Run: `php artisan test`
