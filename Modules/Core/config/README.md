# Modules/Core/config

## Overview
Core module configuration files defining module metadata, Chilean legal holiday calendars by year (Art. 69 CT), and effective-dated Chilean previsional legal indicator schedules.

## Interface
- config.php: returns ['name' => 'Core'] under config key core [config.php:return]
- holidays.php: returns year-keyed Chilean legal holidays map ('2026' and '2027' with Y-m-d => holiday name) under config key core.holidays [holidays.php:return]
- legal_indicators.php: returns effective-dated ['periods' => ['2026-11' => [...]]] containing IMM values, UF caps, Ley 21.735 employer rates, AFC rates, mutual/SANNA rates, AFP commissions, and family allowance brackets under config key core.legal_indicators [legal_indicators.php:return]

## Invariants
- Historical entries in legal_indicators.php must remain immutable once used to calculate payrolls; updates must be appended as new YYYY-MM period entries [legal_indicators.php:periods]
- Rates in legal_indicators.php are stored as percentages (e.g., 1.79 for 1.79%) and periods prior to the earliest key fall back to that earliest entry [legal_indicators.php:periods]
- Years omitted from holidays.php are treated as having no holiday calendar (only Saturdays and Sundays excluded per Art. 69 CT) [holidays.php:return]

## Side Effects
- None

## Verification
- Run: `php artisan test`
