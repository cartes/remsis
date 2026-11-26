# Modules/Core/database

## Overview
Intermediate database directory grouping Core schema migrations and normative catalog seeders.

## Subdirectories & Boundaries
- migrations: [./migrations/README.md](./migrations/README.md) - Database schema and data migrations for BCCH credentials, monthly IPC/daily UF series, economic activities, tenants, monthly previsional indicators and bracket tables, LRE concepts dictionary, operational tenant_id backfills, and Ley 21.735 employer rates.
- seeders: [./seeders/README.md](./seeders/README.md) - Idempotent Core database seeders loading SII economic activities from packaged JSON, official DT LRE concepts dictionary, and offline baseline monthly indicators.
