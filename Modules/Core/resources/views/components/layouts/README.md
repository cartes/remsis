# Modules/Core/resources/views/components/layouts

## Overview
Default master Blade component layout for Core module views.

## Interface
- master.blade.php: Blade layout component rendering {{ $slot }} with app locale, CSRF meta token, title 'Core Module - {{ config(\'app.name\', \'Laravel\') }}', and optional $description, $keywords, and $author metadata [master.blade.php:slot]

## Invariants
- None

## Side Effects
- Loads external Figtree font stylesheets from fonts.bunny.net [master.blade.php:link]

## Verification
- Run: `php artisan test`
