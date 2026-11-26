# Modules/Core/app/Models

## Overview
Core Eloquent models for multi-tenancy (Tenant), BCCH credentials and daily UF/monthly IPC series, economic activities, LRE concepts dictionary, and monthly previsional/tax indicators with calculation helpers.

## Interface
- BcchCredential: encrypted casts for username/password, hidden password, immutable date/datetime daily sync tracking fields [BcchCredential.php:BcchCredential]
- DailyUfValue: fillable [monthly_ipc_value_id, date, cycle_start_date, cycle_end_date, value], belongsTo monthlyIpcValue() [DailyUfValue.php:DailyUfValue]
- EconomicActivity: fillable [code, name, category], $timestamps = false [EconomicActivity.php:EconomicActivity]
- LreConcept: table lre_concepts_dictionary, 6 CLASSIFICATION_* constants, boolean labor/tax flags, scopes active(), taxable(), nonTaxable(), legalDeductions() [LreConcept.php:LreConcept]
- MonthlyAfpRate: fillable [monthly_indicator_id, afp_code, afp_name, mandatory_rate, commission_rate, total_rate, independent_rate], belongsTo monthlyIndicator() [MonthlyAfpRate.php:MonthlyAfpRate]
- MonthlyFamilyAllowanceBracket: fillable [monthly_indicator_id, bracket_letter, income_from, income_to, amount_per_dependent], belongsTo monthlyIndicator() [MonthlyFamilyAllowanceBracket.php:MonthlyFamilyAllowanceBracket]
- MonthlyIndicator: relationships afpRateRecords(), iutBracketRecords(), familyAllowanceBracketRecords(); helpers getAfpRate(string), calculateIut(float), getFamilyAllowancePerDependent(float), getFamilyAllowanceForBracket(string), getAfpCapClp(), getAfcCapClp(), getGratificationCapClp() [MonthlyIndicator.php:MonthlyIndicator]
- MonthlyIpcValue: fillable [year, month, reference_period, published_at, value, source_series], hasMany dailyUfValues() [MonthlyIpcValue.php:MonthlyIpcValue]
- MonthlyIutBracket: fillable [monthly_indicator_id, bracket_number, from_utm, to_utm, factor, deduction_utm, max_effective_rate], belongsTo monthlyIndicator() [MonthlyIutBracket.php:MonthlyIutBracket]
- Tenant: SoftDeletes, STATUS_ACTIVE/STATUS_SUSPENDED/STATUS_TRIAL, generateUniqueSlug(string, ?int), company(): HasOne, companies(): HasMany, users(): HasMany, isActive(): bool [Tenant.php:Tenant]

## Invariants
- BcchCredential encrypts username and password at rest via Laravel encrypted casts and hides password from serialization [BcchCredential.php:casts] [BcchCredential.php:$hidden]
- Tenant::booted() normalizes rut via App\Rules\Rut::normalize() on create/dirty update and generates unique slugs checking withTrashed() records (ADR-001: 1 Chilean RUT = 1 Company = 1 Tenant) [Tenant.php:booted] [Tenant.php:generateUniqueSlug]
- MonthlyIndicator is a global national catalog without tenant_id; calculateIut() converts CLP to UTM rounded to 6 decimals and returns non-negative CLP rounded to 0 decimals; getAfpRate() defaults to 10.0 if no AFP match is found; cap helpers use uf_value > 0 ? uf_value : uf_previous_month and round CLP to 0 decimals; getGratificationCapClp() uses (imm_value * 4.75) / 12 [MonthlyIndicator.php:calculateIut] [MonthlyIndicator.php:getAfpRate] [MonthlyIndicator.php:ufForCaps] [MonthlyIndicator.php:getGratificationCapClp]

## Side Effects
- Tenant::generateUniqueSlug() queries tenants (including soft-deleted rows) to ensure uniqueness during creating/updating hooks [Tenant.php:generateUniqueSlug]
- MonthlyIndicator helper methods fall back to relational database queries (afpRateRecords, iutBracketRecords, familyAllowanceBracketRecords) when JSON cache columns are empty or lack a match [MonthlyIndicator.php:getAfpRate] [MonthlyIndicator.php:calculateIut] [MonthlyIndicator.php:getFamilyAllowancePerDependent] [MonthlyIndicator.php:getFamilyAllowanceForBracket]

## Verification
- Run: `php artisan test`
