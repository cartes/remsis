# resources/views/components

## Overview
Reusable anonymous Blade UI components for forms, buttons, navigation, modals, breadcrumbs, dropdowns, and sticky action bars.

## Interface
- application-logo [application-logo.blade.php:svg]
- auth-session-status (@props status) [auth-session-status.blade.php:@props]
- breadcrumb (@props items) [breadcrumb.blade.php:@props]
- danger-button [danger-button.blade.php:button]
- dropdown (@props align, width, contentClasses; slots trigger, content) [dropdown.blade.php:@props]
- dropdown-link [dropdown-link.blade.php:a]
- input-error (@props messages) [input-error.blade.php:@props]
- input-label (@props value) [input-label.blade.php:@props]
- modal (@props name, show, maxWidth; focusable attr) [modal.blade.php:@props]
- nav-link (@props active) [nav-link.blade.php:@props]
- primary-button [primary-button.blade.php:button]
- responsive-nav-link (@props active) [responsive-nav-link.blade.php:@props]
- secondary-button [secondary-button.blade.php:button]
- sticky-actions [sticky-actions.blade.php:div]
- text-input (@props disabled) [text-input.blade.php:@props]

## Invariants
- modal maxWidth must be one of sm, md, lg, xl, 2xl [modal.blade.php:$maxWidth]
- sticky-actions requires no ancestor between it and the scrolling container to have overflow-hidden (use overflow-clip) [sticky-actions.blade.php:sticky]

## Side Effects
- modal toggles overflow-y-hidden on document.body, traps Tab/Shift+Tab focus, and listens for open-modal/close-modal/escape window events [modal.blade.php:x-init]

## Verification
- Run: `php artisan test`
