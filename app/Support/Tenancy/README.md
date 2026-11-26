# app/Support/Tenancy

## Overview
Request-scoped singleton TenantContext holding active tenantId, companyId, and super-admin bypass state.

## Interface
- TenantContext::setTenantId(?int): void [TenantContext.php:setTenantId]
- TenantContext::tenantId(): ?int [TenantContext.php:tenantId]
- TenantContext::setCompanyId(?int): void [TenantContext.php:setCompanyId]
- TenantContext::companyId(): ?int [TenantContext.php:companyId]
- TenantContext::hasTenant(?string): bool [TenantContext.php:hasTenant]
- TenantContext::resolveIdForColumn(string): ?int [TenantContext.php:resolveIdForColumn]
- TenantContext::bypass(bool): void [TenantContext.php:bypass]
- TenantContext::isBypassed(): bool [TenantContext.php:isBypassed]
- TenantContext::initializeForUser(?User): void [TenantContext.php:initializeForUser]
- TenantContext::clear(): void [TenantContext.php:clear]

## Invariants
- initializeForUser clears previous state first and enables bypass for super-admin [TenantContext.php:initializeForUser]
- Never accepts an unauthorized selected_company_id from session; forgets invalid session keys instead [TenantContext.php:initializeForUser]
- Resolving tenant_id or company_id bidirectionally syncs via Company table when companies.tenant_id exists [TenantContext.php:setCompanyId]

## Side Effects
- Queries Company without global scopes and checks Schema::hasTable/hasColumn [TenantContext.php:setTenantId]
- Mutates Laravel session by forgetting selected_company_id and selected_tenant_id when unauthorized [TenantContext.php:initializeForUser]

## Verification
- Run: `php artisan test`
