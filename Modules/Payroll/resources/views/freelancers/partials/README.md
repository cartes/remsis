# Modules/Payroll/resources/views/freelancers/partials

## Overview
Alpine.js modal partial (`details_modal.blade.php`) for creating/editing freelancer profiles and managing their honorario receipt history.

## Interface
- Blade partial `details_modal.blade.php` bound to parent Alpine state (`showDetailsModal`, `isEditing`, `modalLoading`, `activeTab`, `form`, `errors`, `banks`, `showReceiptForm`, `receiptForm`, `receiptErrors`) [details_modal.blade.php:showDetailsModal]
- Forms `#freelancerForm` (`@submit.prevent="saveFreelancer"`) and receipt form (`@submit.prevent="saveReceipt"`), plus RUT live formatter `formatRut()` [details_modal.blade.php:saveFreelancer,saveReceipt,formatRut]

## Invariants
- HTML input rules require `first_name`, `last_name`, `rut`, and `default_retention_rate` (`min="0"`, `max="100"`, `step="0.25"`), and constrain `default_gross_fee` (`min="0"`, `step="1"`) [details_modal.blade.php:freelancerForm,default_gross_fee]
- Bank account type selector is restricted to `vista`, `corriente`, `ahorro`, `rut`; navigation tabs (`personal`/`boletas`) render only when `isEditing` is truthy [details_modal.blade.php:bank_account_type,activeTab]

## Side Effects
- Mutates parent Alpine reactive state and triggers parent persistence handlers `saveFreelancer` and `saveReceipt` [details_modal.blade.php:saveFreelancer,saveReceipt]

## Verification
- Run: `php artisan test`
