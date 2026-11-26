# resources/views/profile

## Overview
Authenticated user profile page layout composing basic info, password security, and danger-zone deletion partials.

## Interface
- profile.edit (uses x-adminpanel::layouts.master, includes profile.partials.*) [edit.blade.php:x-adminpanel::layouts.master]
- partials: [./partials/README.md](./partials/README.md) - Blade partial forms for updating user profile/avatar, changing password, and deleting user account.

## Invariants
- Requires authenticated Auth::user() for rendering avatar, name, and email header [edit.blade.php:Auth::user]

## Side Effects
- Reads public storage URL via Storage::url when profile_photo is present [edit.blade.php:Storage::url]

## Verification
- Run: `php artisan test`
