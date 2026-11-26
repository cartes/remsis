# Modules/Companies/resources/views/partials/wizard

## Overview
Five Blade step partials rendered sequentially inside the employee creation wizard modal, binding inputs to parent Alpine.js `form` and `errors` state.

## Interface
- `step1.blade.php`: Step 1 (`currentStep === 1`) personal data inputs (`first_name`, `last_name`, `rut` via `onRutInput`, `email`, `password`, `birth_date`, searchable `nationality` dropdown, `gender`, `phone`, `address`) [step1.blade.php:currentStep].
- `step2.blade.php`: Step 2 (`currentStep === 2`) employment fields (`position`, `cost_center_id`, `hire_date`, `contract_type`, `work_schedule_type` toggle `full_time`/`part_time`) [step2.blade.php:currentStep].
- `step3.blade.php`: Step 3 (`currentStep === 3`) social security fields (`afp_id`, `ccaf_id`, `health_system` `fonasa`/`isapre`, conditional `isapre_id`/`health_contribution`/`health_contribution_unit`, `apv_amount`, `apv_regime` `A`/`B`) [step3.blade.php:currentStep].
- `step4.blade.php`: Step 4 (`currentStep === 4`) remuneration fields (`salary`, `salary_type`, `gratificacion` options `art_47`/`art_50`/`sin_gratificacion`, `num_dependents`, `family_allowance_bracket` `A`–`D`) [step4.blade.php:currentStep].
- `step5.blade.php`: Step 5 (`currentStep === 5`) payment method selector (`transferencia`, `cheque`, `efectivo`) and conditional bank details (`bank_id`, `bank_account_number`, `bank_account_type` `corriente`/`vista`/`ahorro`) [step5.blade.php:currentStep].

## Invariants
- Selecting `fonasa` in `step3.blade.php` clears `form.isapre_id` and `form.health_contribution` [step3.blade.php:health_system].
- Bank account inputs in `step5.blade.php` are displayed only when `form.payment_method === 'transferencia'` [step5.blade.php:payment_method].
- All steps depend on parent Alpine state (`currentStep`, `form`, `errors`, `costCenters`, `afps`, `ccafs`, `isapres`, `bancos`, `filteredNationalities`) [step1.blade.php:form] [step5.blade.php:bancos].

## Side Effects
- None

## Verification
- Run: `php artisan test`
