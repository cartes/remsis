# Modules/Companies/resources/views/users

## Overview
Company-scoped users and access management Blade view listing company administrators, accountants, and HR operators with create/edit modal and delete controls.

## Interface
- `index.blade.php` (`companies::users.index`): Renders `<x-layouts.company>` user access table and create/edit modal controlled by Alpine `usersManager()` (`openCreateModal`, `openEditModal`, `formAction`, `isEditing`, `form`) [index.blade.php:usersManager].

## Invariants
- Delete form button is hidden for the currently authenticated user (`Auth::id() !== $user->id`) [index.blade.php:Auth::id].
- Password input is required only when creating (`:required="!isEditing"`) with `minlength="6"`, and edits spoof HTTP `PUT` via `_method` [index.blade.php:isEditing].

## Side Effects
- Submits `POST`, `PUT`, and `DELETE` HTTP forms to company user endpoints including `companies.users.destroy` [index.blade.php:route].

## Verification
- Run: `php artisan test`
