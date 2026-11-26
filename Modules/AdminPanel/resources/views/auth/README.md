# Modules/AdminPanel/resources/views/auth

## Overview
Guest-layout Blade templates for login, user registration, password confirmation, forgot-password request, password reset form, and email verification prompt.

## Interface
- login.blade.php: POST route('login') form with email, password, remember fields and optional route('password.request') link [login.blade.php:form]
- register.blade.php: POST route('register') form with name, email, password, password_confirmation and route('login') link [register.blade.php:form]
- confirm-password.blade.php: POST route('password.confirm') password confirmation form [confirm-password.blade.php:form]
- forgot-password.blade.php: POST route('password.email') email submission form and route('login') link [forgot-password.blade.php:form]
- reset-password.blade.php: POST route('password.store') form with hidden route('token'), email, password, password_confirmation [reset-password.blade.php:form]
- verify-email.blade.php: POST route('verification.send') resend form and POST route('admin.logout') logout form [verify-email.blade.php:form]

## Invariants
- All templates wrap content inside <x-guest-layout> and include @csrf tokens on every POST form [login.blade.php:x-guest-layout] [register.blade.php:x-guest-layout] [confirm-password.blade.php:x-guest-layout] [forgot-password.blade.php:x-guest-layout] [reset-password.blade.php:x-guest-layout] [verify-email.blade.php:x-guest-layout]
- reset-password.blade.php requires $request->route('token') and $request->email to populate form fields [reset-password.blade.php:token]

## Side Effects
- Submits browser POST requests to authentication endpoints (login, register, password.confirm, password.email, password.store, verification.send, admin.logout) [login.blade.php:form] [verify-email.blade.php:form]

## Verification
- Run: `php artisan test`
