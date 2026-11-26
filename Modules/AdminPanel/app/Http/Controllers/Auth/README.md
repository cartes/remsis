# Modules/AdminPanel/app/Http/Controllers/Auth

## Overview
HTTP controllers handling AdminPanel session authentication, role-based post-login routing, user registration, password confirmation/update/reset, and email verification.

## Interface
- AuthenticatedSessionController::create(): View, store(LoginRequest $request), destroy(Request $request): RedirectResponse [AuthenticatedSessionController.php:AuthenticatedSessionController]
- ConfirmablePasswordController::show(): View, store(Request $request): RedirectResponse [ConfirmablePasswordController.php:ConfirmablePasswordController]
- EmailVerificationNotificationController::store(Request $request): RedirectResponse [EmailVerificationNotificationController.php:EmailVerificationNotificationController]
- EmailVerificationPromptController::__invoke(Request $request): RedirectResponse|View [EmailVerificationPromptController.php:EmailVerificationPromptController]
- NewPasswordController::create(Request $request): View, store(Request $request): RedirectResponse [NewPasswordController.php:NewPasswordController]
- PasswordController::update(Request $request): RedirectResponse [PasswordController.php:PasswordController]
- PasswordResetLinkController::create(): View, store(Request $request): RedirectResponse [PasswordResetLinkController.php:PasswordResetLinkController]
- RegisteredUserController::create(): View, store(Request $request): RedirectResponse [RegisteredUserController.php:RegisteredUserController]
- VerifyEmailController::__invoke(EmailVerificationRequest $request): RedirectResponse [VerifyEmailController.php:VerifyEmailController]

## Invariants
- Authenticated login requires one of the Spatie roles super-admin, multi-company, admin, contador, recursos-humanos, or employee; users without a matching role are logged out, their session is invalidated, and they receive HTTP 403 JSON or a redirect to login with an email validation error [AuthenticatedSessionController.php:store]
- Any session url.intended containing login or register is cleared before computing the final post-login redirect [AuthenticatedSessionController.php:store]
- Password confirmation validates the authenticated user's email and password against the web guard and throws ValidationException on failure [ConfirmablePasswordController.php:store]
- Registration validates name, unique lowercase email on Modules\Users\Models\User, and confirmed Rules\Password::defaults() [RegisteredUserController.php:store]
- Password updates validate current_password and confirmed Password::defaults() inside the updatePassword error bag [PasswordController.php:update]
- Password resets require token, email, and confirmed Rules\Password::defaults() [NewPasswordController.php:store]

## Side Effects
- Mutates session and auth state (session regenerate/invalidate/regenerateToken, selected_company_id, url.intended removal, auth.password_confirmed_at, Auth::login, Auth::guard('web')->logout) [AuthenticatedSessionController.php:store] [AuthenticatedSessionController.php:destroy] [ConfirmablePasswordController.php:store] [RegisteredUserController.php:store]
- Persists new User records, hashed passwords, remember_token values, and email verification timestamps in the database [RegisteredUserController.php:store] [PasswordController.php:update] [NewPasswordController.php:store] [VerifyEmailController.php:__invoke]
- Dispatches Laravel auth events (Registered, PasswordReset, Verified) and sends outbound verification/reset emails [RegisteredUserController.php:store] [NewPasswordController.php:store] [VerifyEmailController.php:__invoke] [EmailVerificationNotificationController.php:store] [PasswordResetLinkController.php:store]

## Verification
- Run: `php artisan test`
