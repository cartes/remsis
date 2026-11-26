# docker

## Overview
Container startup entrypoint script validating APP_KEY, linking public storage, optionally migrating, caching Laravel artifacts, starting scheduler/queue workers, and exec'ing FrankenPHP.

## Interface
- entrypoint.sh CLI entrypoint (env flags: APP_KEY required, RUN_MIGRATIONS=false, RUN_SCHEDULER=true, RUN_QUEUE=false, PORT=8080) [entrypoint.sh:APP_KEY]

## Invariants
- Exits immediately with status 1 if APP_KEY is unset or empty [entrypoint.sh:APP_KEY]
- Runs with set -e from /app and serves plain HTTP on :${PORT:-8080} behind TLS-terminating proxy [entrypoint.sh:SERVER_NAME]

## Side Effects
- Creates public/storage symlink via php artisan storage:link --force [entrypoint.sh:storage:link]
- Runs php artisan migrate --force when RUN_MIGRATIONS=true [entrypoint.sh:RUN_MIGRATIONS]
- Writes cached config, routes, and views via artisan config:cache, route:cache, view:cache [entrypoint.sh:config:cache]
- Spawns background php artisan schedule:work (default on) and queue:work (when RUN_QUEUE=true) processes and replaces PID 1 with frankenphp [entrypoint.sh:frankenphp]

## Verification
- Run: `php artisan test`
