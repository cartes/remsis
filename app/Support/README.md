# app/Support

## Overview
Intermediate blueprint grouping shared application support utilities including multi-tenancy context.

## Subdirectories & Boundaries
- Tenancy: [./Tenancy/README.md](./Tenancy/README.md) - Request-scoped singleton TenantContext holding active tenantId, companyId, and super-admin bypass state.
