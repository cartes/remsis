# app/Http/Requests/Auth

## Overview
Login FormRequest validating credentials, enforcing 5-attempt rate limiting, and authenticating sessions.

## Interface
- LoginRequest::authorize(): bool [LoginRequest.php:authorize]
- LoginRequest::rules(): array [LoginRequest.php:rules]
- LoginRequest::authenticate(): void [LoginRequest.php:authenticate]
- LoginRequest::ensureIsNotRateLimited(): void [LoginRequest.php:ensureIsNotRateLimited]
- LoginRequest::throttleKey(): string [LoginRequest.php:throttleKey]

## Invariants
- Blocks login after 5 failed attempts per transliterated lowercase email|ip key [LoginRequest.php:ensureIsNotRateLimited]
- Throws ValidationException on email field for failed credentials or throttling [LoginRequest.php:authenticate]

## Side Effects
- Mutates session auth state via Auth::attempt [LoginRequest.php:authenticate]
- Increments or clears cache-backed RateLimiter counters [LoginRequest.php:authenticate]
- Dispatches Illuminate\Auth\Events\Lockout event when rate limited [LoginRequest.php:ensureIsNotRateLimited]

## Verification
- Run: `php artisan test`
