# Modules/Attendance/routes

## Overview
Web and versioned API resource route definitions for Attendance.

## Interface
- Web resource 'attendances' -> AttendanceController named 'attendance.*' under ['auth', 'verified'] [web.php:resource]
- API resource 'v1/attendances' -> AttendanceController named 'attendance.*' under ['auth:sanctum'] [api.php:apiResource]

## Invariants
- All web routes require ['auth', 'verified'] middleware [web.php:middleware]
- All API routes require ['auth:sanctum'] middleware and are prefixed with 'v1' (combined with 'api/' and 'api.' from RouteServiceProvider) [api.php:middleware]
- URI segment is plural 'attendances' while route name prefix is singular 'attendance' [web.php:names]

## Side Effects
- Registers HTTP routes on Laravel's Route facade [web.php:Route]

## Verification
- Run: `php artisan test`
