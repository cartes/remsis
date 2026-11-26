# Modules/Attendance/app/Http/Controllers

## Overview
Scaffolded CRUD resource controller for the Attendance module.

## Interface
- AttendanceController extends App\Http\Controllers\Controller [AttendanceController.php:AttendanceController]
- index(), create(), store(Request), show($id), edit($id), update(Request, $id), destroy($id) [AttendanceController.php:index]

## Invariants
- create(), show(), and edit() reference attendance::create, attendance::show, and attendance::edit views which do not exist in resources/views [AttendanceController.php:create]
- store(), update(), and destroy() are empty no-op stubs [AttendanceController.php:store]

## Side Effects
- None

## Verification
- Run: `php artisan test`
