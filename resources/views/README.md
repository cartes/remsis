# resources/views

## Overview
Top-level Blade views for authenticated fallback dashboard, public REMSYS marketing landing page with Alpine auth modals, and Laravel welcome template.

## Interface
- dashboard view (uses x-app-layout) [dashboard.blade.php:x-app-layout]
- landing view (public landing page with openLoginModal/openRegisterModal helpers, AJAX login fetch to route('login'), and POST form to route('register')) [landing.blade.php:openLoginModal]
- welcome view (default Laravel starter template) [welcome.blade.php:Route::has]
- components: [./components/README.md](./components/README.md) - Reusable anonymous Blade UI components for forms, buttons, navigation, modals, breadcrumbs, dropdowns, and sticky action bars.
- layouts: [./layouts/README.md](./layouts/README.md) - Core Blade layout shells for standard app, company workspace, guest authentication, and top navigation bar.
- profile: [./profile/README.md](./profile/README.md) - Authenticated user profile page layout composing basic info, password security, and danger-zone deletion partials.

## Invariants
- landing login modal expects JSON response containing data.redirect on HTTP 2xx or data.errors/data.message on failure [landing.blade.php:login]
- landing register modal auto-opens on validation errors for name, email, or password [landing.blade.php:open-register-modal]

## Side Effects
- Defines global window functions openLoginModal/openRegisterModal and dispatches custom window events [landing.blade.php:openLoginModal]
- Performs JSON POST fetch to route('login') and navigates via window.location.href on success [landing.blade.php:login]

## Verification
- Run: `php artisan test`
