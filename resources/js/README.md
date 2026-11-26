# resources/js

## Overview
Frontend JavaScript entry point initializing Hotwired Turbo, UnoCSS, Alpine.js, and Axios CSRF/XHR defaults.

## Interface
- window.axios (Axios client with X-Requested-With and X-CSRF-TOKEN defaults) [bootstrap.js:axios, app.js:axios]
- window.Alpine (started Alpine.js runtime) [app.js:Alpine]
- Imports @hotwired/turbo and virtual:uno.css [app.js:@hotwired/turbo]

## Invariants
- Expects meta[name="csrf-token"] in document head; logs console error if missing [bootstrap.js:csrf-token]

## Side Effects
- Mutates window.axios, window.Alpine, axios.defaults.headers.common, starts Alpine, and activates Turbo navigation [app.js:Alpine.start, bootstrap.js:axios]

## Verification
- Run: `php artisan test`
