# EGM Drift Report — Bootstrapped Contracts (`2026-11-26`)

Scope: All 209 EGM-bootstrapped `README.md` contracts generated across `.`, `Modules/`, `app/`, `bootstrap/`, `config/`, `database/`, `docker/`, `public/`, `resources/`, and `routes/`.

## README.md

- **Architectural Divergence (Unwired Local Asset Loader)**: `README.md` documents `vite-module-loader.js` as aggregating enabled module Vite configs (`Modules/<Module>/vite.config.js`), and the file exists at repository root, but neither `vite.config.js` nor `package.json` imports or invokes `collectModuleAssetsPaths`. Module-level Vite configs are currently decoupled from the root Vite build.
- **Architectural Divergence (Tenancy Trait Scope Exception)**: Under `Global Invariants`, `README.md` states operational tables enforce tenant isolation via `tenant_id` and `BelongsToTenant`. In code, `Modules/Payroll/app/Models/PayrollDetail.php` does not use `BelongsToTenant` and has no `tenant_id` column (relying solely on `payroll_id` -> `Payroll`), and `Modules/Companies/app/Models/Company.php` stores `tenant_id` without attaching the `BelongsToTenant` global scope trait.
- **Logic Shortcuts (Hardcoded Statutory Constants vs. Zero Hardcoding Invariant)**: Under `Global Invariants`, `README.md` states Chilean payroll calculations read statutory parameters from `MonthlyIndicator` and active contracts rather than hardcoded PHP constants. While caps (AFP/AFC UF), AFC rates, IUSC brackets, family allowance tranches, and AFP commissions are read dynamically from `MonthlyIndicator`, the following statutory rates/factors remain hardcoded in PHP:
  - `Modules/Payroll/app/Services/PayrollCalculationService.php`: `HEALTH_RATE = 0.07` (L34), `CCAF_SHARE_OF_HEALTH = 0.006` (L40), `VOLUNTARY_DEDUCTIONS_LIMIT = 0.15` (L43), and `10.0` mandatory AFP fallback (L405, L418, L422).
  - `Modules/Payroll/app/Services/MonthlyPayrollEarnings.php`: Art. 50 CT gratification rate `0.25` (L107) and Art. 32 CT overtime surcharge multiplier `1.5` (L137).
  - `Modules/Core/app/Models/MonthlyIndicator.php`: `10.0` mandatory AFP fallback (L113, L123) and Art. 50 CT gratification cap multiplier `4.75` (L235).

## Modules/Employees/database/migrations/README.md

- **Missing File Coverage**: The contract summarizes schema changes at group level rather than referencing 10 existing migration files by filename:
  - `2025_10_20_122119_alter_employees_table_additional_fields.php`
  - `2025_10_20_124307_remove_name_from_employees_table.php`
  - `2026_02_08_add_payroll_fields_to_employees.php`
  - `2026_03_12_124909_add_work_schedule_details_to_employees_table.php`
  - `2026_03_15_230115_add_allowances_to_employees_table.php`
  - `2026_03_24_220000_add_gender_and_health_system_to_employees_table.php`
  - `2026_03_26_200000_create_employee_documents_table.php`
  - `2026_03_27_161018_create_employee_logs_table.php`
  - `2026_03_30_000000_create_attendance_records_table.php`
  - `2026_05_27_000000_add_justification_fields_to_attendance_records_table.php`

## Modules/Payroll/database/migrations/README.md

- **Missing File Coverage**: The contract omits explicit filename references for 3 existing migration files:
  - `2026_03_11_232900_add_line_fields_to_payrolls_table.php`
  - `2026_03_19_130116_add_variable_taxable_items_to_payrolls_table.php`
  - `2026_03_19_165929_add_non_taxable_fields_to_payrolls_table.php`

## All Remaining 206 Bootstrapped Contracts (`Modules/**/README.md`, `app/**/README.md`, `bootstrap/README.md`, `config/README.md`, `database/**/README.md`, `docker/README.md`, `public/README.md`, `resources/**/README.md`, `routes/README.md`)

No drift detected.
