# Modules/AdminPanel/resources/views/components/layouts

## Overview
Master Blade layout component providing the AdminPanel application shell, responsive sidebar navigation, role-gated settings menu, and authenticated user profile/logout footer.

## Interface
- master.blade.php: Full-page Blade layout yielding @yield('title', 'Panel de Administración'), loading @vite(['resources/css/app.css', 'resources/js/app.js']), exposing csrf-token meta, and linking admin.dashboard, companies.index, users.index, settings.index, settings.legal, settings.bcch, settings.sii_codes, profile.edit, and logout [master.blade.php:html]

## Invariants
- Requires an authenticated Auth::user() instance when rendering the sidebar footer and profile tooltip [master.blade.php:Auth::user]
- Restricts companies and settings navigation links to @role('super-admin')/@hasrole('super-admin') and user management links to @role('super-admin|admin|contador') [master.blade.php:@role] [master.blade.php:@hasrole]

## Side Effects
- Loads external Font Awesome 6.5.0 CSS from cdnjs.cloudflare.com and resolves profile photo URLs via Storage::url() [master.blade.php:link] [master.blade.php:Storage::url]
- Submits CSRF-protected POST forms to route('logout') [master.blade.php:logout]

## Verification
- Run: `php artisan test`
