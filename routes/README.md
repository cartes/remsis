# routes

## Overview
Root HTTP web routes, authentication routes delegating to Modules\AdminPanel Auth controllers, and Artisan console commands/scheduler.

## Interface
- GET / (home -> HomeController::index), GET /dashboard (role-based redirector), GET/PATCH/DELETE /profile (ProfileController) [web.php:dashboard]
- Guest auth routes: register, login, forgot-password, reset-password [auth.php:guest]
- Authenticated auth routes: verify-email, email/verification-notification, confirm-password, PUT password, POST logout [auth.php:auth]
- Artisan commands: inspire, remsis:apply-contract-versions (scheduled dailyAt 00:30) [console.php:remsis:apply-contract-versions]

## Invariants
- GET /dashboard routes super-admin to admin.dashboard, multi-company and admin/contador/recursos-humanos to companies.select/companies.dashboard/companies.index, and employee to employee.profile.show [web.php:dashboard]
- Email verification routes enforce signed and throttle:6,1 middleware [auth.php:verification.verify]
- remsis:apply-contract-versions runs with TenantContext::bypass() and resets bypass(false) in a finally block [console.php:remsis:apply-contract-versions]

## Side Effects
- GET /dashboard writes selected_company_id to session for single-company multi-company users [web.php:dashboard]
- remsis:apply-contract-versions chunks active amendment employees (200 per chunk) and mutates employee records via EmploymentContractService::applyVersionInForce [console.php:remsis:apply-contract-versions]

## Verification
- Run: `php artisan test`
