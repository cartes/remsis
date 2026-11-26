# app/Models/Concerns

## Overview
Eloquent BelongsToTenant trait enforcing strict multi-tenant global scoping and write-time tenant isolation.

## Interface
- BelongsToTenant::bootBelongsToTenant(): void [BelongsToTenant.php:bootBelongsToTenant]
- BelongsToTenant::scopeForTenant(Builder, int): Builder [BelongsToTenant.php:scopeForTenant]
- BelongsToTenant::getTenantColumn(): string [BelongsToTenant.php:getTenantColumn]
- BelongsToTenant::tenantOrganization(): BelongsTo [BelongsToTenant.php:tenantOrganization]
- BelongsToTenant::tenantCompany(): BelongsTo [BelongsToTenant.php:tenantCompany]

## Invariants
- Defaults tenant column to company_id unless static::TENANT_COLUMN is defined [BelongsToTenant.php:getTenantColumn]
- Fail-closed global scope: injects WHERE 1 = 0 when TenantContext is not bypassed and has no active tenant [BelongsToTenant.php:bootBelongsToTenant]
- Blocks creating or updating records without active tenant (unless bypassed or inferred from employee_id on create) or across tenant/company boundaries by throwing RuntimeException [BelongsToTenant.php:bootBelongsToTenant]

## Side Effects
- Auto-populates tenantColumn, tenant_id, and company_id attributes during Eloquent creating hook [BelongsToTenant.php:bootBelongsToTenant]
- Queries Employee without global scopes and checks Schema::hasColumn during creating/updating hooks [BelongsToTenant.php:bootBelongsToTenant]

## Verification
- Run: `php artisan test`
