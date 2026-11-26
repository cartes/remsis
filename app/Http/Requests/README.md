# app/Http/Requests

## Overview
FormRequest validation classes for user profile updates and authentication sub-requests.

## Interface
- ProfileUpdateRequest::rules(): array [ProfileUpdateRequest.php:rules]
- Auth: [./Auth/README.md](./Auth/README.md) - Login FormRequest validating credentials, enforcing 5-attempt rate limiting, and authenticating sessions.

## Invariants
- Requires unique lowercase email across Modules\Users\Models\User ignoring current user id [ProfileUpdateRequest.php:rules]
- Restricts profile_photo to nullable image up to 2048 KB and optional confirmed default-strength password [ProfileUpdateRequest.php:rules]

## Side Effects
- None

## Verification
- Run: `php artisan test`
