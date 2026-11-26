# Modules/Payroll/resources/views/payslips

## Overview
Standalone HTML/CSS printable payslip template (`pdf.blade.php`) rendered by DomPDF for Chilean Art. 54 CT Liquidaciones de Sueldo.

## Interface
- `pdf.blade.php` — standalone document with `$clp` currency formatter expecting `$company`, `$employee`, `$payroll`, `$periodLabel`, `$isIssued`, `$contractLabel`, `$afpLabel`, `$healthLabel`, `$netInWords`, `$tributableBase`, `$paymentLabel`, `$paymentDate`, `$uf`, `$utm`, `$sections`, `$totals`, and `$employer` [pdf.blade.php:1-193]

## Invariants
- Renders draft watermark banner whenever `!$isIssued`; shows medical leave suffix only when `(int) $payroll->medical_leave_days > 0`; shows bank deposit row only when `$employee->payment_method === 'transferencia'` with an account number; shows employer contributions block only when `collect($employer)->sum() > 0` [pdf.blade.php:40-42,70,155,167-176]

## Side Effects
- None

## Verification
- Run: `php artisan test`
