# Modules/Payroll/app/Services

## Overview
Chilean statutory payroll calculation engine (`PayrollCalculationService`, `MonthlyPayrollEarnings`), Art. 54 CT payslip view-model and DomPDF renderer (`PayslipService`), and DTO facade (`ProcessEmployeePayroll`).

## Interface
- `MonthlyPayrollEarnings` (final, readonly properties `baseSalary`, `contractType`, `workedDays`, `salary`, `overtimeHours`, `overtimeAmount`, `gratification`, `taxable`, `variables`, `taxableItems`, `taxableItemLines`, `uf`, `utm`) [MonthlyPayrollEarnings.php:__construct]
- `PayrollCalculationService` (`MANUAL_DETAIL_CONCEPTS = ['CO01', 'SC01', 'BI01', 'AG01']`, `calculatePeriod(PayrollPeriod): int`, `calculateEmployee(Employee, PayrollPeriod): Payroll`, `lockEditablePeriod(PayrollPeriod): PayrollPeriod`, `afpRate(Employee, MonthlyIndicator): float`) [PayrollCalculationService.php:calculatePeriod,calculateEmployee,lockEditablePeriod,afpRate]
- `PayslipService` (`data(Payroll): array`, `filename(Payroll): string`, `pdf(Payroll): PDF`) [PayslipService.php:data,filename,pdf]
- `ProcessEmployeePayroll::execute(int $employeeId, int $periodId): PayrollResultDTO` [ProcessEmployeePayroll.php:execute]

## Invariants
- `lockEditablePeriod` acquires `FOR UPDATE` row lock and throws `PayrollException::periodLocked` if `!canModify()`; `indicatorFor` throws `PayrollException::missingIndicators` unless `MonthlyIndicator` exists for `(year, month)` with positive `uf_value`, `utm_value`, and `imm_value` [PayrollCalculationService.php:lockEditablePeriod,indicatorFor]
- Headcount eligibility requires `is_in_payroll = true`, `hire_date <= period.end_date`, and either `status = 'active'` or a contract terminated `>= period.start_date`; `MonthlyPayrollEarnings` resolves historical contract via `EmploymentContract::inForceFor`, computes 30-day base paid days deducting unpaid absences/medical leaves, applies Art. 32 CT overtime (`0` for Art. 22 or disallowed), and applies Art. 50 gratification cap [PayrollCalculationService.php:headcount,MonthlyPayrollEarnings.php:__construct,paidDays,overtimeFactor]
- Statutory calculation enforces AFP/AFC taxable caps, 7% minimum health (with `0.6%` CCAF split for Fonasa in CCAF-affiliated companies), Ley 19.728 AFC 11-year employee exemption & `is_afc_exempt`, 50 UF APV cap (only Regime B lowers `tributableBase`), Art. 58 CT 15% voluntary deduction excess tracking (`descuentos_exceso_amount`), idempotent credit installment charging per `(employee, period)`, and preservation of `MANUAL_DETAIL_CONCEPTS` [PayrollCalculationService.php:compute,creditsFor,chargeInstallment]
- `PayslipService` loads related models via `withoutGlobalScopes()` (caller must authorize) and falls back to column-derived sections when `details` are empty [PayslipService.php:data,sections]

## Side Effects
- `PayrollCalculationService` executes transactional DB writes: locks `payroll_periods`, invokes `MedicalLeaveService::employerCoverage`, upserts `payrolls`, deletes/re-inserts non-manual `payroll_details`, increments/decrements `employee_items.current_installment` (deactivating fully paid credits), and sets `payroll_periods.status = 'calculated'` on `calculatePeriod` [PayrollCalculationService.php:calculatePeriod,compute,creditsFor,chargeInstallment]
- `PayslipService::pdf` renders `payroll::payslips.pdf` via DomPDF (`letter` paper, font subsetting enabled); `ProcessEmployeePayroll::execute` triggers `PayrollCalculationService::calculateEmployee` writes [PayslipService.php:pdf,ProcessEmployeePayroll.php:execute]

## Verification
- Run: `php artisan test`
