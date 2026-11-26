# Modules/Employees/app/Services

## Overview
Core HR domain services implementing administrative day cycles/balances/attendance, versioned contract amendments, Chilean working-day calendar and vacation accrual/requests, and medical leave chains/subsidies (DFL 44)/employer coverage.

## Interface
- `AdministrativeDayCycleResolver::resolve($date, string $cycleType): array` — resolves annual (`YYYY`) or semiannual (`YYYY-S1`/`YYYY-S2`) cycle bounds [AdministrativeDayCycleResolver.php:resolve]
- `AdministrativeDayBalanceService` (`getOrCreateBalance`, `getBalanceForCycle`) and `AdministrativeDayProvisioner` (`provisionCompany`, `provisionEmployee`) [AdministrativeDayBalanceService.php:getOrCreateBalance,AdministrativeDayProvisioner.php:provisionCompany]
- `AdministrativeDayAttendanceService` (`storeOrUpdateAttendance`, `deleteAttendance`, `approveRequest`, `rejectRequest`) [AdministrativeDayAttendanceService.php:storeOrUpdateAttendance,approveRequest]
- `EmploymentContractService` (`registerAmendment`, `applyVersionInForce`) [EmploymentContractService.php:registerAmendment,applyVersionInForce]
- `WorkingDayCalendar` (`isWorkingDay`, `isHoliday`, `hasCalendarFor`, `workingDaysBetween`) [WorkingDayCalendar.php:isWorkingDay,workingDaysBetween]
- `VacationService` (`DEFAULT_DAYS_PER_YEAR = 15.0`, `balance`, `workingDays`, `request`, `approve`, `reject`, `cancel`, `formatDays`) [VacationService.php:balance,request,approve,cancel]
- `MedicalLeaveSubsidyCalculator::base(Employee, CarbonImmutable, ?int)` and `MedicalLeaveService` (`register`, `resolve`, `cancel`, `refreshSubsidy`, `employerCoverage`, `yearSummary`) [MedicalLeaveSubsidyCalculator.php:base,MedicalLeaveService.php:register,resolve,cancel,employerCoverage]

## Invariants
- Administrative day consumption/approval uses `lockForUpdate()` on `Employee`/`AttendanceRecord`/`EmployeeAdministrativeDayBalance`, requires active `CompanyAdministrativeDayPolicy`, open payroll periods, and `available_units >= 1`, and clamps refunds to `[0, assigned_units]` [AdministrativeDayAttendanceService.php:storeOrUpdateAttendance,approveRequest,deleteAttendance]
- `EmploymentContractService::registerAmendment` restricts edits to `TERMS`, requires strictly advancing `valid_from` with no future/overlapping non-deleted version and at least one changed term; `applyVersionInForce` only syncs `STATUS_ACTIVE` `VERSION_AMENDMENT` rows [EmploymentContractService.php:TERMS,registerAmendment,applyVersionInForce]
- `WorkingDayCalendar` excludes weekends and `config('core.holidays.'.$year)`; `VacationService` caps `previous_employment_months` at 120, accrues progressive days at `max(0, intdiv(totalYears - 10, 3))`, enforces open payroll periods and non-overlap under row lock, and enforces `days <= (available - pending)` for `ORIGIN_EMPLOYEE` [WorkingDayCalendar.php:isWorkingDay,VacationService.php:balance,request,approve]
- `MedicalLeaveService` enforces `start_date >= hire_date`, open payroll periods, unique non-cancelled `folio` per company, non-overlapping dates under row lock, strict continuation adjacency (`end_date + 1 day`, same `type`), `1 <= authorized_days < days` on `reduced`, and 3 waiting days only for common/pregnancy-pathology chains with total `effective_days <= 10` [MedicalLeaveService.php:register,resolve,recalculateChain]
- `MedicalLeaveSubsidyCalculator::base` averages up to 3 prior months of net pay + accrued subsidies (falling back to contract net) with a daily floor of `round(imm_value * 0.5 / 30, 2)` from `MonthlyIndicator` [MedicalLeaveSubsidyCalculator.php:base,indicatorAt]

## Side Effects
- Transactional DB mutations across `employee_administrative_day_balances`, `administrative_day_usages`, `administrative_day_requests`, `attendance_records`, `employment_contracts`, `employees`, `vacation_requests`, `medical_leaves`, and `employee_logs` [AdministrativeDayAttendanceService.php:storeOrUpdateAttendance,EmploymentContractService.php:registerAmendment,VacationService.php:approve,MedicalLeaveService.php:register,resolve,cancel]

## Verification
- Run: `php artisan test`
