# Modules/Attendance/resources/views/components/layouts

## Overview
Anonymous Blade master HTML5 layout component for the Attendance module.

## Interface
- <x-attendance::layouts.master> [master.blade.php:$slot]
- Optional meta props $description, $keywords, $author [master.blade.php:$description]

## Invariants
- Vite module asset loading via module_vite('build-attendance', ...) is commented out [master.blade.php:module_vite]

## Side Effects
- Loads external Figtree stylesheet from https://fonts.bunny.net [master.blade.php:fonts.bunny.net]

## Verification
- Run: `php artisan test`
