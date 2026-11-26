# database/seeders

## Overview
Database seeders orchestrating base roles, catalogs, demo tenant/company/users, SII codes, notifications, and Andina demo attendance.

## Interface
- DatabaseSeeder::run(): void [DatabaseSeeder.php:run]
- CodigoSiiSeeder::run(): void [CodigoSiiSeeder.php:run]
- CompanyUserSeeder::run(): void [CompanyUserSeeder.php:run]
- AndinaDemoAttendanceSeeder::run(): void [AndinaDemoAttendanceSeeder.php:run]
- NotificationSeeder::run(): void [NotificationSeeder.php:run]
- ItemsTableSeeder::run(): void (empty no-op) [ItemsTableSeeder.php:run]

## Invariants
- DatabaseSeeder enables TenantContext::bypass() during seeding and disables it before returning [DatabaseSeeder.php:run]
- AndinaDemoAttendanceSeeder requires company RUT 76543210-9, restores previous TenantContext companyId in finally, and skips attendance insertion if Nov 2026 payroll period is closed/paid or record already exists [AndinaDemoAttendanceSeeder.php:run]
- CompanyUserSeeder creates 3 admin-role users and 5-10 employees with status='active' per existing company [CompanyUserSeeder.php:run]

## Side Effects
- Inserts/updates roles, module catalogs, Tenant, Company, CostCenter, PayrollItem, User, Employee, AttendanceRecord, CodigoSii, and Notification records [DatabaseSeeder.php:run, AndinaDemoAttendanceSeeder.php:run, CodigoSiiSeeder.php:run, CompanyUserSeeder.php:run, NotificationSeeder.php:run]
- Invokes Employee::syncActiveContract() inside a DB transaction when updating demo employees [AndinaDemoAttendanceSeeder.php:run]

## Verification
- Run: `php artisan test`
