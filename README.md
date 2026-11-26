# 🧾 Remsis - Sistema de Remuneraciones Modular Blueprint

## System Overview

Remsis es un sistema SaaS Multi-Tenant y Multi-RUT de remuneraciones y recursos humanos desarrollado en **Laravel 12** (PHP 8.2+) con arquitectura modular basada en [nWidart/laravel-modules](https://github.com/nWidart/laravel-modules), Tailwind CSS / UnoCSS, Alpine.js y Vite.

El objetivo del sistema es ofrecer una plataforma escalable para la administración de remuneraciones, contratos, colaboradores, asistencia, solicitudes, documentos y cumplimiento previsional/tributario bajo la legislación laboral chilena (Código del Trabajo, Dirección del Trabajo - LRE, Previred y SII).

### Tecnologías utilizadas

- Laravel 12 & PHP 8.2+
- Laravel Modules (`nWidart/laravel-modules`)
- Blade, Tailwind CSS, UnoCSS & Alpine.js
- Vite & Composer
- MySQL / MariaDB / PostgreSQL

### Módulos Activos (`Modules/`)

- `AdminPanel` – Panel principal de administración, autenticación y catálogos generales
- `Attendance` – Control de asistencia
- `Companies` – Gestión de empresas/razones sociales, costos, ítems de nómina y cuentas bancarias
- `Core` – Multi-tenancy (`Tenant`), indicadores previsionales mensuales (`MonthlyIndicator`), diccionario LRE y sincronización económica
- `Documents` – Gestión documental laboral
- `Employees` – Fichas de colaboradores, contratos, cargas familiares y portal de autoatención
- `Payroll` – Motor de cálculo de liquidaciones de sueldo, períodos, PDFs Art. 54 CT y boletas de honorarios
- `Requests` – Solicitudes laborales y permisos
- `Users` – Administración de usuarios internos, roles y permisos (Spatie Permission)

## Local Interface & Invariants

Direct build, styling, and deployment scripts residing in the repository root:

- `vite.config.js`: Default export `defineConfig(...)` configuring `laravel-vite-plugin` with inputs `resources/css/app.css` and `resources/js/app.js` (`refresh: true`) alongside `UnoCSS()` [`vite.config.js:defineConfig`].
- `vite-module-loader.js`: Default export `collectModuleAssetsPaths(paths, modulesPath)` reading `modules_statuses.json` and dynamically importing `Modules/<Module>/vite.config.js` to aggregate enabled module Vite asset paths [`vite-module-loader.js:collectModuleAssetsPaths`].
- `tailwind.config.js`: Tailwind CSS v3 configuration scanning `./resources/views/**/*.blade.php`, `./Modules/**/*.blade.php`, `./Modules/**/*.php`, `./app/**/*.php`, and `./resources/js/**/*.js`, extending theme tokens (`brand.blue`, `brand.dark`, custom `fontFamily`, `fontSize`, `borderRadius`, `spacing`) and enabling `@tailwindcss/forms` [`tailwind.config.js:export default`].
- `postcss.config.js`: PostCSS plugin registry enabling `tailwindcss` and `autoprefixer` [`postcss.config.js:export default`].
- `uno.config.ts`: UnoCSS `defineConfig(...)` pipeline scanning Blade/PHP/JS/TS templates with `presetWind3`, `presetAttributify`, `presetIcons`, `presetTypography`, `presetWebFonts`, `transformerDirectives`, and `transformerVariantGroup` [`uno.config.ts:defineConfig`].
- `deploy-seeds.sh`: Production deployment shell script executing `php artisan migrate --force`, `Modules\Core\Database\Seeders\EconomicActivitySeeder`, and `Modules\AdminPanel\Database\Seeders\TaxableItemsSeeder` [`deploy-seeds.sh:1-16`].
- **Local Invariants**:
    - `vite-module-loader.js` assumes `modules_statuses.json` exists in the repository root and maps each enabled module name to boolean `true` [`vite-module-loader.js:collectModuleAssetsPaths`].
    - `tailwind.config.js` and `uno.config.ts` content globs must retain `./Modules/**/*.blade.php` and `./Modules/**/*.php` so module utility classes are not purged during production builds [`tailwind.config.js:content`, `uno.config.ts:content`].
- **Local Side Effects**:
    - `deploy-seeds.sh` mutates the target production database schema and seeds SII economic activity and taxable item catalogs using `--force` [`deploy-seeds.sh:7-13`].
    - `vite-module-loader.js` performs asynchronous filesystem reads and dynamic ES module imports across enabled `Modules/*` directories [`vite-module-loader.js:collectModuleAssetsPaths`].

## Subdirectories & System Boundaries

- Modules: [./Modules/README.md](./Modules/README.md) - Domain-driven modular architecture powered by `nWidart/laravel-modules`, grouping all 9 bounded contexts (`AdminPanel`, `Attendance`, `Companies`, `Core`, `Documents`, `Employees`, `Payroll`, `Requests`, `Users`).
- app: [./app/README.md](./app/README.md) - Intermediate blueprint grouping core application HTTP layer, `User` model alias/tenancy concerns, service providers, validation rules, tenancy support, and view components.
- bootstrap: [./bootstrap/README.md](./bootstrap/README.md) - Laravel application bootstrapping configuring routing, middleware stack/priority/aliases, PHP 8.5 deprecation suppression, and service providers.
- config: [./config/README.md](./config/README.md) - Laravel runtime configuration files covering app, auth (`Modules\Users\Models\User` provider), cache, database, filesystems, logging, mail, nwidart modules, Spatie permissions, queues, third-party services, and sessions.
- database: [./database/README.md](./database/README.md) - Intermediate blueprint grouping Eloquent factories, root schema migrations, and database seeders.
- docker: [./docker/README.md](./docker/README.md) - Container startup entrypoint script validating `APP_KEY`, linking public storage, optionally migrating, caching Laravel artifacts, starting scheduler/queue workers, and exec'ing FrankenPHP.
- public: [./public/README.md](./public/README.md) - HTTP front controller bootstrapping Composer autoloader, maintenance mode check, and Laravel request handling.
- resources: [./resources/README.md](./resources/README.md) - Intermediate blueprint grouping frontend JavaScript entry points and Blade view templates.
- routes: [./routes/README.md](./routes/README.md) - Root HTTP web routes, authentication routes delegating to `Modules\AdminPanel` Auth controllers, and Artisan console commands/scheduler.

## Global Invariants

- **Strict Modularity**: Domain models, controllers, services, migrations, routes, and Blade views live under `Modules/<Domain>/` via `nWidart/laravel-modules`; root `app/` contains only cross-cutting Laravel framework glue (tenancy context/middleware, shared validation rules, base layout components, and the `App\Models\User` alias).
- **Multi-Tenant & Multi-RUT Isolation (ADR-001)**: Operational tables enforce strict tenant isolation via `tenant_id` (and `company_id` for legal entity scoping), governed by `TenantContext`, `BelongsToTenant`, and contextual company membership (`company_user`), maintaining a 1:1 `Tenant`–`Company` mapping per normalized Chilean RUT.
- **Global Statutory Catalogs**: `Modules/Core` statutory tables (`monthly_indicators`, `monthly_afp_rates`, `monthly_iut_brackets`, `monthly_family_allowance_brackets`, `lre_concepts_dictionary`, `economic_activities`, `banks`, `afps`, `isapres`, `ccafs`, `mutuales`) are globally shared without `tenant_id`.
- **Zero Hardcoded Legal Parameters**: Chilean payroll calculations (`Modules/Payroll`) must read statutory caps (UF), AFP commissions, SIS, AFC, IUSC brackets, family allowance tranches, and weekly legal hours from `MonthlyIndicator` and active employment contracts rather than hardcoded PHP constants.
- **Mathematical Precision & LRE Compliance**: Intermediate UF/factor math preserves multi-decimal precision while persisted CLP payslip amounts round strictly to `0` decimals; payroll concepts map to `lre_concepts_dictionary` (`lre_concept_id`) for Previred and Dirección del Trabajo LRE compliance.
- **Frontend Stack Boundary**: Interactive UI relies on Blade + Alpine.js + Tailwind CSS / UnoCSS without heavy SPA frameworks.

## Global Side Effects

- **Relational Database Persistence**: Migrations, seeders, and runtime Eloquent operations mutate MySQL/MariaDB/PostgreSQL tables across root and modular schemas (`Modules/*/database/migrations`).
- **External API Synchronization**: `Modules/Core` economic indicator services perform outbound HTTP requests to external Chilean economic data sources (`mindicador.cl` / CMF) to populate `monthly_indicators`.
- **Document & Asset Generation**: `Modules/Payroll` renders and streams Art. 54 CT PDF payslips via DomPDF; Vite/UnoCSS/Tailwind build pipelines write compiled frontend manifests and bundles to `public/build*`.
- **Background Workers & Container Lifecycle**: `docker/entrypoint.sh` executes storage symlinks, optional migrations, route/config/view caching, Laravel scheduler/queue workers, and FrankenPHP serving.

## System Verification

- Run: `php artisan test`

### Requisitos e Instalación

- PHP >= 8.2, Composer, Node.js + npm, MySQL / MariaDB / PostgreSQL

```bash
git clone https://github.com/tuusuario/remsis.git
cd remsis
composer install
npm install && npm run dev
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan serve
```
