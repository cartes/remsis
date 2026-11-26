# Modules/Payroll/app/Http/Controllers

## Overview
HTTP controllers for company freelancer/receipt CRUD, payroll listings, and payroll period creation, calculation, status transitions, and wizard line updates.

## Interface
- `FreelancerController` (`index`, `store`, `search`, `show`, `update`, `destroy`) — company-scoped freelancer listing, live search (max 10 items), and JSON CRUD [FreelancerController.php:index,store,search,show,update,destroy]
- `FreelancerReceiptController` (`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`) — JSON CRUD for freelancer receipts plus scaffold view stubs [FreelancerReceiptController.php:store,update,destroy]
- `PayrollController` (`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`) — company payroll history listing (`payroll::index` / `payroll::index_companies`) and scaffold stubs [PayrollController.php:index]
- `PayrollPeriodController` (`index`, `create`, `store`, `wizard`, `calculate`, `updateStatus`, `updateLine`) — manages period lifecycle, triggers `PayrollCalculationService::calculatePeriod`, transitions period status, and updates/recalculates manual wizard lines [PayrollPeriodController.php:index,create,store,wizard,calculate,updateStatus,updateLine]

## Invariants
- Authorization gates: `viewPayroll` on `FreelancerController::index|search|show` and `PayrollPeriodController::index|wizard`; `calculatePayroll` on `FreelancerController::store|update|destroy`, `FreelancerReceiptController::store|update|destroy`, and `PayrollPeriodController::create|store|calculate|updateLine`; `approvePayroll` on `PayrollPeriodController::updateStatus` [FreelancerController.php:index,store,FreelancerReceiptController.php:store,PayrollPeriodController.php:index,calculate,updateStatus]
- Cross-company/parent ownership guards abort 403 when `$freelancer->company_id !== $company->id` or `$receipt->freelancer_id !== $freelancer->id`; `FreelancerController::search` returns `[]` when `strlen($query) < 3` [FreelancerController.php:show,search,FreelancerReceiptController.php:update]
- `PayrollPeriodController::store` enforces `year` in `2020..2050`, `month` in `1..12`, `end_date >= start_date`, and unique `(company_id, year, month)` [PayrollPeriodController.php:store]
- `PayrollPeriodController::updateStatus` enforces allowed transitions under `lockForUpdate()` (`draft -> [open, calculated]`, `open -> [closed, calculated]`, `calculated -> [closed, open]`, `closed -> [paid]`) unless caller is `super-admin` (HTTP 422 otherwise) [PayrollPeriodController.php:updateStatus]
- `PayrollPeriodController::updateLine` locks and validates editability via `lockEditablePeriod($period)` and persists only detail types in `PayrollCalculationService::MANUAL_DETAIL_CONCEPTS` (`CO01`, `SC01`, `BI01`, `AG01`); `PayrollController::index` restricts non-`super-admin` users to `$user->company_id` [PayrollPeriodController.php:updateLine,PayrollController.php:index]

## Side Effects
- Inserts, updates, and soft-deletes `freelancers`, `freelancer_receipts`, and `payroll_periods` rows [FreelancerController.php:store,update,destroy,FreelancerReceiptController.php:store,update,destroy,PayrollPeriodController.php:store]
- Locks `payroll_periods` rows (`lockForUpdate()`) to transition status or update manual `Payroll` + `PayrollDetail` rows and invokes `PayrollCalculationService::calculatePeriod` / `calculateEmployee` [PayrollPeriodController.php:calculate,updateStatus,updateLine]

## Verification
- Run: `php artisan test`
