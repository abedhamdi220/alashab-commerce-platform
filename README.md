# Al-Ashab Commerce and Messaging Platform

**Al-Ashab Platform** is a source package for an Arabic multi-store e-commerce system. The system combines a customer-facing React/Vite storefront, a merchant dashboard built with Laravel templates, and an API for catalog, order, and customer services, in addition to a unified inbox that integrates with WhatsApp through Evolution API and with Meta services. The design isolates each merchant's data through `merchant_id` and `store_slug` so that each store operates within its own scope.

> **Status of the uploaded package:** The package was later completed with the files `composer.json`, `package.json`, and `vite.config.js`, the `config/` and `bootstrap/` folders, migrations, seeders, `public/`, and `tests/`. The frontend build and its tests are now available and documented. The `artisan`, `phpunit.xml`, and `composer.lock` files are still unavailable among the attachments, so the backend Laravel tests and the final Composer installation remain pending their recovery or approval from the original source.

| Area | Component | Actual responsibility |
|---|---|---|
| Customer interface | [`src/`](src/) | A React storefront that displays products, categories, reviews, favorites, and the cart, and turns the order into a ready-made WhatsApp message. |
| Backend | [`app/`](app/) | Laravel models, API controllers, order and message services, webhook jobs, and events. |
| Routing | [`routes/`](routes/) | Public storefront interfaces, protected merchant routes, admin dashboard pages, and private broadcast channels. |
| Merchant dashboard | [`resources/views/admin/`](resources/views/admin/) | Managing products, categories, customers, messaging, settings, WhatsApp linking, and reports. |
| WhatsApp runtime | [`evolution/`](evolution/) | The Evolution API service locally with MySQL and Redis through Compose. |

## How the System Works

The customer identifies a specific store through the path `/api/stores/{store_slug}/...`. The [`ResolveMerchant`](app/Http/Middleware/ResolveMerchant.php) middleware sets the merchant, then [`MerchantScope`](app/Models/Scopes/MerchantScope.php) enforces filtering on the isolated models. As a result, products, categories, settings, orders, customers, and messages stay within a single store, and the behavior is fail-closed by default when the merchant context is absent.

```mermaid
flowchart LR
    C[Store customer] --> R[React Storefront]
    R -->|API with store_slug| L[Laravel API]
    L --> T[ResolveMerchant + MerchantScope]
    T --> D[(Laravel database)]
    R -->|Build order message| W[wa.me link]
    A[Registered merchant] --> P[Laravel dashboard]
    P -->|Sanctum + dashboard:access| L
    M[WhatsApp / Messenger] --> H[Protected Webhooks]
    H --> Q[Queue Job]
    Q --> D
    Q --> B["Real-time broadcast to merchant.{id}"]
    P <-->|Inbox| B
    P --> E[Evolution API]
```

| Usage journey | Sequence |
|---|---|
| Browsing and buying | The frontend requests the active categories and products, saves the cart locally, the backend verifies prices and stock, and then builds a `wa.me` link with the order instead of creating a payment or a direct database order. |
| Administration | The merchant signs in through a web session or a Sanctum token, then manages categories, products, media, and settings from the admin dashboard. |
| Messaging | A Webhook arrives from Meta or Evolution, passes through signature/secret verification, then a queue job creates a message/customer isolated to the merchant and broadcasts the event to a private channel. |
| Handling an order from chat | The merchant creates an order from the conversation, adds or removes its items, and updates the order status; the order service handles updating the stock within database transactions. |

## Platform Sections

The public interface, defined in [`src/pages/Storefront.jsx`](src/pages/Storefront.jsx), includes search, filters, categories, best-selling products, the special care section, reviews, the consultation form, and the cart. The frontend uses `React Query` to cache store results, and `useCart` manages quantities, stock, and local storage, while [`CheckoutController`](app/Http/Controllers/Api/CheckoutController.php) builds the WhatsApp message after server-side verification of the available products.

| Section | Entry point | Operational details |
|---|---|---|
| Catalog | [`ProductController`](app/Http/Controllers/Api/ProductController.php) and [`CategoryController`](app/Http/Controllers/Api/CategoryController.php) | Displaying the store's active products, and displaying the merchant's full catalog administratively, with images/video through Spatie Media Library. |
| Customers and engagement | [`CustomerController`](app/Http/Controllers/Api/CustomerController.php), [`FavoriteController`](app/Http/Controllers/Api/FavoriteController.php), [`ReviewController`](app/Http/Controllers/Api/ReviewController.php) | A mini-CRM, favorites tied to the storefront visitor, and reviews subject to approval or rejection. |
| Orders | [`OrderService`](app/Services/OrderService.php) and [`OrderItemController`](app/Http/Controllers/Api/OrderItemController.php) | Creating orders from chat, changing the status, deducting/restoring stock, and managing order items. |
| Messages | [`MessageService`](app/Services/MessageService.php) and [`ProcessMetaMessageJob`](app/Jobs/ProcessMetaMessageJob.php) | A unified inbox, WhatsApp/Messenger replies, and storing accepted message media within a size limit. |
| External connectivity | [`WebhookController`](app/Http/Controllers/WebhookController.php) and [`WhatsAppConnectionController`](app/Http/Controllers/Api/WhatsAppConnectionController.php) | Verifying webhooks, running an Evolution session for each merchant named `merchant_{id}`, and managing the QR code and connection status. |

## Getting Started the Right Way

Start with the [`docs/OPERATIONS.md`](docs/OPERATIONS.md) guide because it describes the restoration required before attempting to run. [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) explains the flows and the multi-store isolation, [`docs/API.md`](docs/API.md) presents a map of the HTTP interfaces, and [`docs/SECURITY.md`](docs/SECURITY.md) explains secrets handling and the current controls. The audit log and the limits of the available verification are in [`docs/REPOSITORY-AUDIT.md`](docs/REPOSITORY-AUDIT.md).

| Document | Use |
|---|---|
| [`docs/OPERATIONS.md`](docs/OPERATIONS.md) | Environment setup, restoration order, running the workers, broadcasting, and Evolution, and a pre-production checklist. |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | The application layers, the isolation model, the entities, and the work sequences. |
| [`docs/API.md`](docs/API.md) | Public and protected routes, webhooks, and broadcast channels. |
| [`docs/SECURITY.md`](docs/SECURITY.md) | Handling keys, the secrets that were removed from the source, and a review of the controls. |
| [`docs/REPOSITORY-AUDIT.md`](docs/REPOSITORY-AUDIT.md) | What was received, what is missing to restore operation, and what was verified. |

## Protection and Secrets Management

The explicit passwords that were present in the Evolution files were removed from the uploaded version and converted into mandatory variables in [`evolution/docker-compose.yml`](evolution/docker-compose.yml). Use [`.env.example`](.env.example) and [`evolution/.env.example`](evolution/.env.example) as templates only, and do not commit `.env` files, Meta keys, access tokens, or production data to Git. The details of safe operation are documented in [`docs/SECURITY.md`](docs/SECURITY.md).

## Tests and Verification

The frontend dependencies compatible with the bundled imports were restored, and the [`pnpm-lock.yaml`](pnpm-lock.yaml) lock file and the Vitest configuration in [`vite.config.js`](vite.config.js) were added. **10 tests in 4 files** passed, covering the cart, settings, media, and product cards, and the production Vite build also succeeded. The cart test wrapper was fixed to simulate the React Query and notification providers used in the actual application.

| Verification scope | Status | Remaining limit |
|---|---|---|
| React/Vite | Passed: `pnpm test` and `pnpm build` | Requires a compatible Node and pnpm environment. |
| Laravel/PHP | Deferred | The attachments still lack `artisan` and a PHPUnit file, and a PHP/Composer interpreter was not available in the verification environment. |
| Database | Migrations and seeders uploaded | The local SQLite snapshot was not uploaded because it is a generated runtime state; migrations are used instead. |

For details and the updated audit log, see [`docs/REPOSITORY-AUDIT.md`](docs/REPOSITORY-AUDIT.md).

## License and Ownership

The original attachments did not include a license file. The project owner must specify the license and the ownership policy before any sharing outside their team. Until a license is added, all rights are reserved by the project owner by default.
