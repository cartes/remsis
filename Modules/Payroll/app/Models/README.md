# Modules/Payroll/app/Models

## Overview
Eloquent domain models for payroll periods (`PayrollPeriod`), calculated payrolls (`Payroll`) and line breakdowns (`PayrollDetail`), payroll items (`Item`, `PayrollItem`, `EmployeeItem`), and freelancers (`Freelancer`, `FreelancerReceipt`).

## Interface
- `PayrollPeriod` (`BelongsToTenant`, `SoftDeletes`) — `STATUS_DRAFT|OPEN|CALCULATED|CLOSED|PAID`, `MONTH_NAMES`, scopes (`current`, `open`, `byCompany`, `byYear`, `byStatus`), `canModify()`, `canClose()`, `canReopen()`, `getDisplayName()`, `getStatusBadgeClass()`, `getStatusLabel()` [PayrollPeriod.php:PayrollPeriod,canModify,canClose,canReopen]
- `Payroll` (`BelongsToTenant`) — `ISSUED_PERIOD_STATUSES`, `scopeIssued`, relations (`employee`, `user`, `company`, `bank`, `afp`, `isapre`, `ccaf`, `period`, `details`, `processedBy`), `type` accessor (`'normal'`) [Payroll.php:Payroll,scopeIssued]
- `PayrollDetail` (no `BelongsToTenant`) — `payroll()` relation and line breakdown attributes (`concept`, `amount`, `type`, `description`, `employee_item_id`, `installment_number`) [PayrollDetail.php:PayrollDetail]
- `Item` (`BelongsToTenant`, `SoftDeletes`) & `PayrollItem` (alias extending `Item`) — `TYPE_*`, `CALC_*`, `ASSIGN_*` constants/labels, `lreConcept()`, `employeeItems()`, `scopeForCompany` [Item.php:Item,PayrollItem.php:PayrollItem]
- `EmployeeItem` (`BelongsToTenant`) — `resolvedAmountCLP(object $uf, object $utm, int $base = 0, int $workedDays = 30)`, `isFullyPaid()`, `scopeActive`, `scopeFixed` [EmployeeItem.php:EmployeeItem,resolvedAmountCLP,isFullyPaid]
- `Freelancer` (`BelongsToTenant`, `SoftDeletes`, `full_name`, `receipts()`) and `FreelancerReceipt` (`BelongsToTenant`, `SoftDeletes`, `freelancer()`, `company()`) [Freelancer.php:Freelancer,FreelancerReceipt.php:FreelancerReceipt]

## Invariants
- All models except `PayrollDetail` enforce tenant isolation via `BelongsToTenant` [Payroll.php:Payroll,PayrollDetail.php:PayrollDetail,PayrollPeriod.php:PayrollPeriod]
- `Item::booted()` forcibly overwrites `is_taxable`, `is_tributable`, `is_taxable_afc`, and `is_severance_base` from the linked `LreConcept` on `saving` whenever `lre_concept_id` is set [Item.php:booted]
- `Payroll::scopeIssued` considers a payslip issued only when its `PayrollPeriod` status is `closed` or `paid`; `PayrollPeriod::canModify()` allows only `draft|open|calculated`; `canClose()` requires `open`; `canReopen()` requires `super-admin` and `closed|paid` [Payroll.php:scopeIssued,PayrollPeriod.php:canModify,canClose,canReopen]
- `EmployeeItem::isFullyPaid()` returns `true` only for `Item::TYPE_CREDITO` with non-null `total_installments` where `current_installment >= total_installments` [EmployeeItem.php:isFullyPaid]

## Side Effects
- `Item::booted()` queries `companies` (without global scopes) to backfill `tenant_id` and queries `lre_concepts_dictionary` + schema metadata to sync regulatory flags before save [Item.php:booted]
- `PayrollPeriod::boot()` auto-populates `name` via `getDisplayName()` and defaults `status` to `STATUS_DRAFT` on `creating` [PayrollPeriod.php:boot]

## Verification
- Run: `php artisan test`
