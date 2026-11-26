# Modules/Companies/resources/views/components/layouts

## Overview
Standalone Blade master layout wrapper for the Companies module providing HTML metadata, CSRF token meta tag, Bunny Fonts Figtree typography, and main content slot.

## Interface
- `master.blade.php` (`companies::components.layouts.master`): Renders HTML document shell accepting `$slot` and optional `$description`, `$keywords`, and `$author` props [master.blade.php:$slot].

## Invariants
- HTML `lang` attribute derives from `app()->getLocale()` with underscores replaced by hyphens and embeds `csrf_token()` in the `csrf-token` meta tag [master.blade.php:csrf_token].

## Side Effects
- Loads external Figtree webfont stylesheet from `https://fonts.bunny.net` [master.blade.php:fonts.bunny.net].

## Verification
- Run: `php artisan test`
