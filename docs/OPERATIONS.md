# Operations and Restoration Guide

## 1. Purpose and Limits of This Guide

This guide describes **how to properly restore and run the project** from the current package. After the second batch of files, the core Laravel files (`composer.json`, `bootstrap/`, `config/`, migrations, seeders, `public/`, and `tests/`) and the Vite files (`package.json`, `vite.config.js`, and the pnpm lock file) became available within the repository. Some root files are still unavailable, chiefly `artisan`, the PHPUnit file, and `composer.lock`, so running the backend Laravel remains conditional on restoring them or approving replacements from the original source.

| Available in the package | Still unavailable | Operational impact |
|---|---|---|
| Laravel controllers, models, services, routes, Blade, `composer.json`, `bootstrap/`, `config/`, migrations, seeders, and tests | `artisan`, `composer.lock`, and the PHPUnit file | The Composer installation or running Artisan/PHPUnit cannot be settled from this version alone. |
| React source, Vitest tests, `package.json`, `vite.config.js`, and `pnpm-lock.yaml` | No shortfalls needed to build the frontend | `pnpm test` and `pnpm build` passed in the verification environment. |
| The Compose file for the Evolution service and the `.env` template | The Evolution `.env` file and a documented/locked image version | An approved Evolution version must be chosen and configured with secret values outside Git. |

> **Decision rule:** Do not guess the versions of Laravel, PHP, Node, or the Composer/Node packages. Restore the dependency files from the original source or from a successful deployment, then check their compatibility with the existing code before starting in a shared or production environment.

## 2. Suggested Restoration Order

Start by restoring `artisan`, `composer.lock`, and the PHPUnit file from the original Laravel root or from a successful deployment artifact, then install the Composer dependencies according to the approved lock file. The configuration files, migrations, and the frontend are now in the repository. Do not use `composer update` or install random versions to replace the missing lock file; that may produce only apparent compatibility and change the security and operational behavior.

| Stage | Action | Completion criterion |
|---|---|---|
| 1. Restore the root | Restore `artisan`, `composer.lock`, and the PHPUnit file from the original source, reviewing their compatibility with [`composer.json`](../composer.json). | The Composer and Artisan commands and the configuration can get through the bootstrap cycle successfully. |
| 2. Prepare the data | Use the uploaded migrations and seeders and review the Media Library schema and the user/store creation method. | The development database builds cleanly and a merchant with a `store_slug` appears. |
| 3. Configure Laravel | Create `.env` from [`.env.example`](../.env.example), then set the database, queues, broadcasting, and integrations. | `config:clear` and `config:cache` succeed in the target environment. |
| 4. Configure the frontend | Run `pnpm install --frozen-lockfile`, then add the `VITE_*` variables and connect the API origin to a test store. | The frontend tests and the build succeed, and the test store requests succeed. |
| 5. Run the processes | Run HTTP, the queue worker, and Reverb/the broadcasting service according to the restored version. | A test message reaches the inbox and appears in the merchant's private channel. |
| 6. Link Evolution | Create `evolution/.env` from the template, run the services, and link the QR code through the merchant dashboard. | The instance status becomes `open` and a protected webhook reaches Laravel. |

## 3. Dependencies to Install After Restoring the Manifests

[`composer.json`](../composer.json) reveals the PHP dependency constraints, but it is no substitute for the approved `composer.lock`, which is still unavailable. By contrast, the frontend dependencies were restored from the actual imports in the source and locked in [`pnpm-lock.yaml`](../pnpm-lock.yaml) after the tests and the build passed. The final PHP versions should be reviewed when the Composer lock file is restored, not replaced with guesses.

| Area | Dependency inferred from the code | Indicative location |
|---|---|---|
| PHP/Laravel | Laravel framework, Sanctum, Queue, Broadcasting, HTTP Client, Soft Deletes | [`app/`](../app/) and [`routes/api.php`](../routes/api.php) |
| PHP media | `spatie/laravel-medialibrary` | [`Product`](../app/Models/Product.php) and [`Message`](../app/Models/Message.php) |
| Frontend | React, React DOM, TanStack React Query, Axios, Lucide React, Framer Motion, React Router | [`package.json`](../package.json) and [`src/`](../src/) |
| Browser broadcasting | Laravel Echo and Pusher JS, compatible with Reverb | [`src/services/echo.js`](../src/services/echo.js) |
| Tests | Vitest, Testing Library, `jest-dom`, and JSDOM | [`src/test/setup.js`](../src/test/setup.js), [`vite.config.js`](../vite.config.js), and the bundled tests |

## 4. Configuration Files That Must Exist in Laravel

The code calls the keys `merchant_integrations.*` and `model-activity.*`, and the corresponding configuration files have been restored inside [`config/`](../config/). Do not treat [`.env.example`](../.env.example) as a substitute for the Laravel config files; it is only a source of environment values. Review the values and their compatibility when `artisan` and the Composer lock file are restored, before any deployment.

| Expected file/section | Keys the code uses | Consumption |
|---|---|---|
| `config/merchant_integrations.php` | `default_country_code`, `meta.verify_token`, `meta.app_secret`, `meta.whatsapp_access_token`, `messenger.access_token` | Webhooks, WhatsApp Cloud API, Messenger, and building the checkout link. |
| The `evolution` section in the same file | `base_url`, `api_key`, `webhook_url`, `webhook_secret`, `webhook_header` | Generating the instance, the QR code, setting up the webhook, and outbound replies. |
| `config/model-activity.php` | `enabled`, `level`, `days`, `include_ip`, `excluded_attributes` | A trait that logs model changes. |
| Broadcasting configuration | A Reverb/Pusher connection and a private channel definition | [`MessageReceived`](../app/Events/MessageReceived.php) and the Echo interface. |
| Queue configuration | The queue connection and failed jobs | [`ProcessMetaMessageJob`](../app/Jobs/ProcessMetaMessageJob.php) and [`SendDeliveryNotification`](../app/Listeners/SendDeliveryNotification.php). |

## 5. Backend and Database Setup

After restoring the manifests and migrations, create a local `.env` file from the template, then generate `APP_KEY` within the Laravel environment. Use a Laravel database that is separate from the Evolution database. The migrations should register the tables of the models in use, including users, products, categories, customers, messages, orders and their items, settings, visitors, favorites, and reviews, the Spatie Media Library tables, and any tables required for queues, broadcasting, and sessions according to the chosen drivers.

| Check | Expected result | On failure |
|---|---|---|
| Test merchant | A user with a unique `store_slug` and the appropriate API/WhatsApp data | Review the migration/seed or the user field; do not pass a nonexistent store to the public routes. |
| Store settings | The keys `currency`, `whatsapp_number`, and `free_shipping_threshold` tied to `merchant_id` | Use the settings dashboard or a Seeder; the WhatsApp number must be in an international format that can be normalized. |
| Product media | The `product_gallery` collection on the `public` disk | Check the Media Library configuration, permissions, and the storage destination. |
| Work queues | The message Job runs without affecting the webhook response | Always run a worker, and set up failed jobs and monitoring before production. |

Do not put a WhatsApp or Messenger access token in a general settings table. The code stores merchant tokens in user fields with an `encrypted` cast, while the settings interface shows a token-presence indicator instead of the value. Maintain this separation when restoring the schema and the admin interfaces.

## 6. Configuring and Building the React Frontend

The frontend supports build-time configuration and runtime configuration variables through `window.__APP_CONFIG__` or `window.CONFIG`. The API value needs a specific store, such as `http://127.0.0.1:8000/api/stores/demo-store`. Make sure the value of `VITE_STORE_SLUG` matches the actual `store_slug` when the slug is not embedded in the base address.

| Variable | A safe development example | Notes |
|---|---|---|
| `VITE_API_BASE_URL` | `http://127.0.0.1:8000/api/stores/demo-store` | It must end with the store's API root, not merely the general `/api` root. |
| `VITE_STORE_SLUG` | `demo-store` | Used to complete the address when needed. |
| `VITE_BACKEND_ORIGIN` | `http://127.0.0.1:8000` | Used to build relative media addresses. |
| `VITE_MEDIA_BASE_URL` | `http://127.0.0.1:8000` | Can be pointed to a CDN when available. |
| `VITE_REVERB_*` | A local or production Reverb environment | Set TLS, host, and port to match the deployment. |

[`src/services/echo.js`](../src/services/echo.js) explicitly creates a local broadcast authentication endpoint. Before production, review the origin, TLS, and `authEndpoint` to ensure it does not remain tied to `localhost:8000` in an uploaded build, and review the CORS policy and the authentication routes according to how the frontend and the backend are deployed.

## 7. Running Evolution API

The Evolution service lives in a separate folder. Copy [`evolution/.env.example`](../evolution/.env.example) to `evolution/.env`, and enter long, different passwords and a unique API key. The current Compose file forces the entry of the two database passwords instead of passing default values. The Evolution port is bound to `127.0.0.1:8080`, so an external deployment needs a secure reverse proxy or a suitable internal network; do not open the admin interface directly to the public without access control.

| Evolution step | Required implementation | Success check |
|---|---|---|
| Create the secrets | Set `EVOLUTION_DB_PASSWORD`, `EVOLUTION_DB_ROOT_PASSWORD`, and `AUTHENTICATION_API_KEY` in `evolution/.env` | No secret value exists in Git or the command history. |
| Run the containers | Run Compose from the `evolution/` folder after installing Docker Compose | MySQL and Redis become healthy and then Evolution API starts. |
| Configure Laravel | Set `EVOLUTION_BASE_URL`, `EVOLUTION_API_KEY`, a public webhook URL, and a matching secret | The status interface returns a readable status instead of 503. |
| Link the merchant | Open `/admin/whatsapp` as a merchant, create/restore the instance, and scan the QR code | The status returns `open` and the instance name in the form `merchant_{id}`. |
| Test a message | Send a message to the linked number | `messages.upsert` arrives with the secret header, and then the message appears in that merchant's inbox only. |

The file [`create-evolution-database.sql`](../evolution/create-evolution-database.sql) has become a manual template. Do not run it before replacing the placeholder locally with the value that matches the `evolution/.env` file, and do not save the substituted copy. When using Compose as is, you usually do not need this script because MySQL creates the database and the user from environment variables; keep it only for manual setup cases.

## 8. Webhooks and Meta

Meta needs a public HTTPS endpoint. The system receives the verification request at `GET /api/meta/webhook` using `META_VERIFY_TOKEN`, and verifies `POST` requests via HMAC SHA-256 and the app key. `ProcessMetaMessageJob` records messages after finding a merchant that matches `meta_phone_id` or `meta_page_id`. Therefore, do not redirect webhooks to an environment before setting these identifiers on the correct merchant account.

| Endpoint | Protection | Operating condition |
|---|---|---|
| `GET /api/meta/webhook` | `META_VERIFY_TOKEN` | Available only for Meta verification. |
| `POST /api/meta/webhook` | `X-Hub-Signature-256` and `META_APP_SECRET` | An active queue worker and the Meta identifiers saved for the merchant. |
| `POST /api/webhook/evolution` | The `EVOLUTION_WEBHOOK_HEADER` header and a matching secret value | An Evolution instance configured to a public HTTPS URL. |
| `/api/broadcasting/auth` | Merchant authentication | Reverb and the private channel protocol configured. |

## 9. Pre-Production Checks

The production environment needs a persistent HTTP server, a persistent queue worker, and a persistent broadcasting service or a supported alternative. Use supervisor, systemd, a container platform, or a managed service according to the hosting architecture. Running a worker process in a transient terminal session is not enough.

| Area | Mandatory check before launch |
|---|---|
| Secrets | No `.env` files, tokens, or passwords in Git, and all production keys freshly generated. |
| Protection | HTTPS enabled, CORS restricted to the frontend origins, rate limits working, and webhook verification enabled. |
| Isolation | Test two different stores and confirm that a resource belonging to one returns 404/an empty result for the other. |
| Orders | Test limited stock, creating an order from chat, cancelling/changing the status, and restoring quantity when needed. |
| Messages | Test the arrival of WhatsApp and Messenger if enabled, an outbound reply, and a live broadcast to the correct merchant only. |
| Backups | Periodic backups of the Laravel database, the Media Library media, and the Evolution data, and an actual restore test. |
| Monitoring | Central logs, failed-jobs alerting, and monitoring of HTTP/queue/Redis/MySQL and service restarts. |

## 10. Daily Operation and Incident Response

Monitor job failures before the message inbox goes silent. If messages fail to arrive, start by checking the webhook signature or the Evolution header, then the worker, then the match of `meta_phone_id` or the instance name. If customer messages remain in an external state only, do not resend them automatically without diagnosing idempotency; the job uses `platform_message_id` to prevent duplication.

| Symptom | First diagnostic points | Safe action |
|---|---|---|
| The storefront page does not load products | The `VITE_API_BASE_URL` address, the slug, CORS, and the `/products` response | Use a test store and verify that the product is active. |
| Checkout does not give a WhatsApp link | The `whatsapp_number` setting, the number format, and the items' stock | Set the number from the merchant dashboard and do not put it in the frontend code. |
| The WhatsApp dashboard returns 503 or 502 | Evolution health, `EVOLUTION_*`, and the webhook URL | Do not disable secret verification to get around the problem; fix the configuration or the network. |
| Incoming messages do not appear | Signature/secret, worker, user mapping, Reverb broadcasting | Check the application and queue logs before re-linking the QR code. |
| Stock deduction fails | Permission to create an order item, the `OrderService` transitions, and the transaction | Do not edit `stock_quantity` manually except within a documented corrective procedure. |

For the package review framework and the limits of the current verification, see [`REPOSITORY-AUDIT.md`](REPOSITORY-AUDIT.md). For the route details, see [`API.md`](API.md).
