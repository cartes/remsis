# Modules/Employees/routes

## Overview
Registers Sanctum v1 API resource routes, web-authenticated administrative resource routes, and `UseOwnCompanyContext`-wrapped collaborator self-service portal routes.

## Interface
- API (`auth:sanctum`, prefix `v1`): `apiResource('employees', EmployeesController::class)->names('employees')` -> `/api/v1/employees` [api.php:employees]
- Web (`auth`): `resource('employees', EmployeesController::class)->names('employees')` [web.php:employees]
- Portal (`web`, `auth`, `UseOwnCompanyContext`, prefix `employee`): `GET /profile` (`employee.profile.show`), `GET /payslips/{payroll}/pdf` (`employee.payslips.pdf`), `GET /documents/{document}/download` (`employee.documents.download`), `POST /vacations` (`employee.vacations.store`), `POST /vacations/{vacationRequest}/cancel` (`employee.vacations.cancel`), `POST /requests` (`employee.requests.store`), `POST /requests/{dayRequest}/cancel` (`employee.requests.cancel`) [web.php:employee.profile.show,employee.payslips.pdf,employee.documents.download,employee.vacations.store,employee.vacations.cancel,employee.requests.store,employee.requests.cancel]

## Invariants
- Enforces `auth:sanctum` on API routes, `auth` on admin web routes, and `web` + `auth` + `UseOwnCompanyContext` on self-service portal routes [api.php:auth:sanctum,web.php:auth,UseOwnCompanyContext]
- Enforces `whereNumber` numeric constraints on `{payroll}`, `{document}`, `{vacationRequest}`, and `{dayRequest}` [web.php:employee.payslips.pdf,employee.documents.download,employee.vacations.cancel,employee.requests.cancel]

## Side Effects
- Registers HTTP routes into Laravel's router [api.php:employees,web.php:employees,employee.profile.show]

## Verification
- Run: `php artisan test`
