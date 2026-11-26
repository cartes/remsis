# Modules/Employees/app/Http/Requests

## Overview
Standalone Laravel `FormRequest` classes defining validation rules and Spanish attribute labels for employee personal, previsional, and labor data updates.

## Interface
- `UpdatePersonalDataRequest` (`authorize`, `rules`, `attributes`) — validates `first_name`, `last_name`, `rut`, `email`, `nationality`, `birth_date`, `gender` [UpdatePersonalDataRequest.php:rules,attributes]
- `UpdatePrevisionalDataRequest` (`authorize`, `rules`, `attributes`) — validates `health_system`, `isapre_id`, `health_contribution`, `afp_id`, `contract_type`, `apv_amount`, `health_contribution_unit`, `apv_regime` [UpdatePrevisionalDataRequest.php:rules,attributes]
- `UpdateLaboralDataRequest` (`authorize`, `rules`, `attributes`) — validates `position`, `cost_center_id`, `hire_date`, `salary`, `salary_type`, `is_in_payroll` [UpdateLaboralDataRequest.php:rules,attributes]

## Invariants
- All three `authorize()` methods unconditionally return `true` [UpdatePersonalDataRequest.php:authorize,UpdatePrevisionalDataRequest.php:authorize,UpdateLaboralDataRequest.php:authorize]
- `UpdatePersonalDataRequest::rules` enforces `rut` uniqueness on `employees.rut` ignoring route parameter `employee`, `birth_date` before `today`, and `gender` in `male,female,other` [UpdatePersonalDataRequest.php:rules]
- `UpdatePrevisionalDataRequest::rules` constrains `health_system` (`fonasa,isapre`), `contract_type` (`indefinido,plazo_fijo,obra_faena,honorarios`), `health_contribution_unit` (`UF,CLP,PERCENTAGE`), `apv_regime` (`A,B`), `exists:isapres,id`, `exists:afps,id`, and numeric bounds `0..9999999` [UpdatePrevisionalDataRequest.php:rules]
- `UpdateLaboralDataRequest::rules` constrains `cost_center_id` (`exists:cost_centers,id`), `salary` (`0..99999999`), `salary_type` (`mensual,quincenal,semanal`), and `is_in_payroll` (`boolean`) [UpdateLaboralDataRequest.php:rules]

## Side Effects
- None

## Verification
- Run: `php artisan test`
