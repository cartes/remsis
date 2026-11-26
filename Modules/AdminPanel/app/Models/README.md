# Modules/AdminPanel/app/Models

## Overview
Eloquent models for national base catalogs, legal parameters, SII second-category codes, notifications, and taxable item catalogs.

## Interface
- Afp: fillable [nombre, code, rate, commission], hasMany employees() -> Employee [Afp.php:Afp]
- Bank: fillable [name, code, status], hasMany employees() -> Employee [Bank.php:Bank]
- Ccaf: fillable [nombre, code], hasMany companies() -> Company [Ccaf.php:Ccaf]
- CodigoSii: table codigos_sii, fillable [codigo, glosa, utms_min, categoria, activo], casts utms_min:decimal:2, activo:boolean [CodigoSii.php:CodigoSii]
- Isapre: fillable [nombre, code], hasMany employees() -> Employee [Isapre.php:Isapre]
- LegalParameter: fillable [key, value, label, description] [LegalParameter.php:LegalParameter]
- Mutual: table mutuales, fillable [nombre] [Mutual.php:Mutual]
- Notification: fillable [title, message, type, due_date, is_read, is_active], casts due_date:date, is_read/is_active:boolean, static unread(), static upcoming(), isUrgent() [Notification.php:Notification]
- TaxableItem: table taxable_items_catalog, fillable [code, name, description, is_active], belongsToMany companies() via company_taxable_item with pivot is_enabled and timestamps [TaxableItem.php:TaxableItem]

## Invariants
- Notification::unread() filters strictly to is_read=false and is_active=true ordered ascending by due_date; upcoming() further restricts due_date to [today, today+7 days]; isUrgent() checks diffInDays(today) <= 3 [Notification.php:unread] [Notification.php:upcoming] [Notification.php:isUrgent]
- Explicit table names bind CodigoSii to codigos_sii, Mutual to mutuales, and TaxableItem to taxable_items_catalog [CodigoSii.php:$table] [Mutual.php:$table] [TaxableItem.php:$table]

## Side Effects
- Notification::unread() and Notification::upcoming() execute database SELECT queries against the notifications table [Notification.php:unread] [Notification.php:upcoming]

## Verification
- Run: `php artisan test`
