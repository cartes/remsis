# Modules/Attendance/resources/views

## Overview
Blade view templates and layout components for the Attendance module.

## Interface
- attendance::index Blade view [index.blade.php:x-attendance::layouts.master]
- components: [./components/README.md](./components/README.md) - Intermediate blueprint grouping Attendance Blade components (layouts).

## Invariants
- Outputs config('attendance.name') unescaped via {!! !!} [index.blade.php:config]

## Side Effects
- None

## Verification
- Run: `php artisan test`
