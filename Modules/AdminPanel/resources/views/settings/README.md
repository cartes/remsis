# Modules/AdminPanel/resources/views/settings

## Overview
AdminPanel Blade views for managing base catalogs (AFPs, Isapres, CCAFs, Mutuales, Banks), legal parameters, Banco Central credentials/UF/IPC sync status, and SII second-category codes.

## Interface
- index.blade.php: Tabbed Alpine.js (settingsManager) CRUD UI for afps, isapres, ccafs, mutuales, and bancos using named store/update/destroy routes and URL query param ?tab= [index.blade.php:entidades]
- legal.blade.php: PUT route('legal_parameters.update') form editing monthly_minimum_wage, utm_value, weekly_work_hours, legal_gratification_percent, and pension/insurance rates alongside read-only BCCH IPC/UF cards linking to route('settings.bcch') [legal.blade.php:form]
- bcch.blade.php: PUT route('settings.bcch.credentials.update') credential form, conditional POST route('settings.bcch.sync_today') manual sync trigger, active UF cycle status, and IPC history table [bcch.blade.php:form]
- sii_codes.blade.php: Read-only dashboard and table of CodigoSii records showing codigo, glosa, utms_min, and activo status [sii_codes.blade.php:codigosSii]

## Invariants
- All views extend <x-adminpanel::layouts.master> and populate title and content sections [index.blade.php:master] [legal.blade.php:master] [bcch.blade.php:master] [sii_codes.blade.php:master]
- bcch.blade.php requires password input only when $credential is null and displays the manual sync form only when !$todayUf and $showManualSyncTodayButton is true [bcch.blade.php:showManualSyncTodayButton]
- index.blade.php expects $afps, $isapres, $ccafs, $mutuales, and $bancos collections whose items expose id and nombre properties [index.blade.php:entidades]

## Side Effects
- index.blade.php mutates browser URL query string via window.history.replaceState when switching tabs and submits create/edit/delete requests to catalog routes [index.blade.php:init]
- legal.blade.php and bcch.blade.php submit CSRF-protected PUT/POST forms updating legal_parameters, bcch_credentials, or triggering today's UF sync [legal.blade.php:form] [bcch.blade.php:form]

## Verification
- Run: `php artisan test`
