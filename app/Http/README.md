# app/Http

## Overview
Intermediate blueprint grouping root HTTP controllers, tenant/role middleware, and form requests.

## Subdirectories & Boundaries
- Controllers: [./Controllers/README.md](./Controllers/README.md) - Base abstract Controller plus root HomeController (landing page) and ProfileController (profile edit, avatar/password update, account deletion).
- Middleware: [./Middleware/README.md](./Middleware/README.md) - HTTP middleware enforcing employee separation from admin routes and resolving/clearing per-request TenantContext.
- Requests: [./Requests/README.md](./Requests/README.md) - FormRequest validation classes for user profile updates and authentication sub-requests.
