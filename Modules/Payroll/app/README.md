# Modules/Payroll/app

## Overview
Intermediate blueprint grouping the PHP application layers (DTOs, exceptions, HTTP, models, providers, services) of the Payroll module.

## Subdirectories & Boundaries
- DTOs: [./DTOs/README.md](./DTOs/README.md) - Data transfer object (`PayrollResultDTO`) encapsulating an employee's calculated payroll summary, legal deductions, and earnings/deductions detail lines with CLP currency formatting.
- Exceptions: [./Exceptions/README.md](./Exceptions/README.md) - Domain exception class (`PayrollException`) for user-facing payroll calculation guard failures.
- Http: [./Http/README.md](./Http/README.md) - Intermediate blueprint grouping HTTP controllers for the Payroll module.
- Models: [./Models/README.md](./Models/README.md) - Eloquent domain models for payroll periods (`PayrollPeriod`), calculated payrolls (`Payroll`) and line breakdowns (`PayrollDetail`), payroll items (`Item`, `PayrollItem`, `EmployeeItem`), and freelancers (`Freelancer`, `FreelancerReceipt`).
- Providers: [./Providers/README.md](./Providers/README.md) - Laravel service providers bootstrapping Payroll module configuration, translations, views, Blade components, migrations, event discovery, and web/API routes.
- Services: [./Services/README.md](./Services/README.md) - Chilean statutory payroll calculation engine (`PayrollCalculationService`, `MonthlyPayrollEarnings`), Art. 54 CT payslip view-model and DomPDF renderer (`PayslipService`), and DTO facade (`ProcessEmployeePayroll`).
