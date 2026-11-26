# app/Http/Controllers

## Overview
Base abstract Controller plus root HomeController (landing page) and ProfileController (profile edit, avatar/password update, account deletion).

## Interface
- abstract Controller [Controller.php:Controller]
- HomeController::index(): View [HomeController.php:index]
- ProfileController::edit(Request): View [ProfileController.php:edit]
- ProfileController::update(ProfileUpdateRequest): RedirectResponse [ProfileController.php:update]
- ProfileController::destroy(Request): RedirectResponse [ProfileController.php:destroy]

## Invariants
- Resets email_verified_at to null whenever the user's email attribute is dirty [ProfileController.php:update]
- Requires valid current_password in userDeletion error bag before deleting account [ProfileController.php:destroy]

## Side Effects
- Deletes old profile photo and stores uploaded profile_photo on public Storage disk [ProfileController.php:update]
- Persists user updates and hashes password via Hash::make [ProfileController.php:update]
- Logs out user, deletes User record, invalidates session, and regenerates CSRF token [ProfileController.php:destroy]

## Verification
- Run: `php artisan test`
