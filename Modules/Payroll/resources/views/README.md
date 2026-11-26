# Modules/Payroll/resources/views

## Overview
Top-level Payroll Blade views (`index.blade.php` company payroll history, `index_companies.blade.php` admin company selector) and nested view directories for components, freelancers, payslips, and periods.

## Interface
- `index.blade.php` — wraps `<x-layouts.company :company="$companyModel" activeTab="payrolls">`, renders paginated `$payrolls` and link to `companies.index` [index.blade.php:1-125]
- `index_companies.blade.php` — wraps `<x-adminpanel::layouts.master>`, lists `$companies` linking to `payrolls.byCompany` [index_companies.blade.php:1-73]
- components: [./components/README.md](./components/README.md) - Intermediate blueprint grouping Blade UI components for the Payroll module.
- freelancers: [./freelancers/README.md](./freelancers/README.md) - Company-scoped Freelancers listing Blade view (`index.blade.php`) with debounced live search, Alpine state factory, and modal partial integration.
- payslips: [./payslips/README.md](./payslips/README.md) - Standalone HTML/CSS printable payslip template (`pdf.blade.php`) rendered by DomPDF for Chilean Art. 54 CT Liquidaciones de Sueldo.
- periods: [./periods/README.md](./periods/README.md) - Blade views for payroll period management: admin company selector (`index_companies`), company period list with status transitions (`index`), creation form (`create`), and calculation wizard (`wizard`).

## Invariants
- None

## Side Effects
- None

## Verification
- Run: `php artisan test`
