# config

## Overview
Laravel runtime configuration files covering app, auth (Modules\Users\Models\User provider), cache, database, filesystems, logging, mail, nwidart modules, Spatie permissions, queues, third-party services, and sessions.

## Interface
- config('app.*') (AES-256-CBC cipher, UTC timezone, maintenance driver) [app.php:cipher]
- config('auth.*') (web session guard, eloquent provider bound to Modules\Users\Models\User::class) [auth.php:providers]
- config('cache.*') (default store database, stores array/database/file/memcached/redis/dynamodb/octane) [cache.php:default]
- config('database.*') (default sqlite; mysql/mariadb/pgsql/sqlsrv/redis connections; PDO SSL options disabled for PHP 8.5) [database.php:connections]
- config('filesystems.*') (local private root, public disk linked to public/storage, s3) [filesystems.php:disks]
- config('logging.*') (defaults to stderr in production else stack) [logging.php:default]
- config('mail.*') (default log mailer, smtp/ses/postmark/resend/sendmail/failover/roundrobin) [mail.php:default]
- config('modules.*') (Modules namespace, auto-discover migrations=true, FileActivator using modules_statuses.json) [modules.php:activators]
- config('permission.*') (Spatie Role/Permission models, teams=false, 24h cache key spatie.permission.cache) [permission.php:cache]
- config('queue.*') (default database queue, job_batches, database-uuids failed_jobs) [queue.php:default]
- config('services.*') (postmark, resend, ses, slack credentials) [services.php:postmark]
- config('session.*') (default database driver, 120m lifetime, http_only=true, same_site=lax) [session.php:driver]

## Invariants
- Auth user provider must point to Modules\Users\Models\User::class [auth.php:providers]
- Module activation status is read from base_path('modules_statuses.json') via FileActivator [modules.php:activators]
- MySQL/MariaDB PDO SSL options remain empty array to avoid PHP 8.5 deprecation warnings [database.php:connections]

## Side Effects
- Reads environment variables via env() across all config files [app.php:env]

## Verification
- Run: `php artisan test`
