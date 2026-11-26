# Modules/AdminPanel/resources/views

## Overview
AdminPanel Blade views including the main Bento-grid dashboard (index.blade.php) and subdirectories for auth, components, layout, and settings views.

## Interface
- index.blade.php: Main admin dashboard view extending <x-adminpanel::layouts.master> with static/mockup Bento cards for welcome banner, actionable alerts, quick actions, people analytics, and recent movements [index.blade.php:master]
- auth: [./auth/README.md](./auth/README.md) - Guest-layout Blade templates for login, user registration, password confirmation, forgot-password request, password reset form, and email verification prompt.
- components: [./components/README.md](./components/README.md) - Reusable AdminPanel Blade components including the Alpine.js user profile dropdown tooltip and the layouts subpackage.
- layout: [./layout/README.md](./layout/README.md) - Legacy simplified AdminPanel Blade layout template yielding title and content sections.
- settings: [./settings/README.md](./settings/README.md) - AdminPanel Blade views for managing base catalogs (AFPs, Isapres, CCAFs, Mutuales, Banks), legal parameters, Banco Central credentials/UF/IPC sync status, and SII second-category codes.

## Invariants
- index.blade.php extends <x-adminpanel::layouts.master> and defines title and content sections [index.blade.php:master]

## Side Effects
- None

## Verification
- Run: `php artisan test`
