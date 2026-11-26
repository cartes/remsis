# Modules/Employees/app/Http

## Overview
Intermediate blueprint grouping HTTP controllers, tenant-context middleware, and form request validators for the Employees module.

## Subdirectories & Boundaries
- Controllers: [./Controllers/README.md](./Controllers/README.md) - HTTP controllers for administrative employee profile editing (`EmployeesController`) and the authenticated collaborator self-service portal (`EmployeeHomeController`, `EmployeeRequestController`, `EmployeeVacationController`).
- Middleware: [./Middleware/README.md](./Middleware/README.md) - Tenant-context hydration middleware (`UseOwnCompanyContext`) binding employee self-service portal requests to the authenticated collaborator's own company.
- Requests: [./Requests/README.md](./Requests/README.md) - Standalone Laravel `FormRequest` classes defining validation rules and Spanish attribute labels for employee personal, previsional, and labor data updates.
