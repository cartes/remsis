# Modules/AdminPanel/database

## Overview
Intermediate database directory grouping AdminPanel factories, schema migrations, and catalog seeders.

## Subdirectories & Boundaries
- factories: [./factories/README.md](./factories/README.md) - Eloquent model factory definitions for AdminPanel models.
- migrations: [./migrations/README.md](./migrations/README.md) - Database schema and data migrations creating AdminPanel catalog tables (afps, isapres, ccafs, banks, legal_parameters, mutuales, taxable_items_catalog, company_taxable_item) and seeding initial legal parameters and mutuales.
- seeders: [./seeders/README.md](./seeders/README.md) - Idempotent database seeders populating Chilean previsional entities (AFPs, Isapres, CCAFs, Mutuales), banks/fintechs, and the taxable items catalog.
