# resources/views/profile/partials

## Overview
Blade partial forms for updating user profile/avatar, changing password, and deleting user account.

## Interface
- profile.partials.update-profile-information-form (PATCH route('profile.update'), POST route('verification.send')) [update-profile-information-form.blade.php:profile.update]
- profile.partials.update-password-form (PUT route('password.update')) [update-password-form.blade.php:password.update]
- profile.partials.delete-user-form (DELETE route('profile.destroy') inside x-modal confirm-user-deletion) [delete-user-form.blade.php:profile.destroy]

## Invariants
- Requires $user in view context and multipart/form-data encoding for profile_photo upload [update-profile-information-form.blade.php:$user]
- Opens confirm-user-deletion modal automatically when $errors->userDeletion is non-empty [delete-user-form.blade.php:confirm-user-deletion]

## Side Effects
- Dispatches Alpine open-modal and close window events [delete-user-form.blade.php:$dispatch]
- Submits state-mutating profile, password, verification, and account deletion forms [update-profile-information-form.blade.php:profile.update]

## Verification
- Run: `php artisan test`
