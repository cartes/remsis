# Modules/Payroll/app/DTOs

## Overview
Data transfer object (`PayrollResultDTO`) encapsulating an employee's calculated payroll summary, legal deductions, and earnings/deductions detail lines with CLP currency formatting.

## Interface
- `PayrollResultDTO` (`__construct` with 17 public properties and `toArray(): array` returning `employee_id`, `period_id`, `summary`, `details`, `legal_deductions`, and integer `raw` totals) [PayrollResultDTO.php:__construct,toArray]

## Invariants
- `toArray()` expects each item in `$earnings_details` and `$deductions_details` to have a numeric `'amount'` key; `formatCurrency()` rounds floats to integer CLP formatted as `$1.234` [PayrollResultDTO.php:toArray,formatCurrency]

## Side Effects
- None

## Verification
- Run: `php artisan test`
