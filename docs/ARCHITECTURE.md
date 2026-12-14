# Al-Ashab Platform Architecture

## 1. Overview

The platform works as a **multi-store** commerce and messaging solution. The backend is Laravel, alongside an independent storefront written in React/Vite and a merchant dashboard built with Blade and Alpine templates. The public interface does not depend on a signed-in user; instead, the store context comes from the `store_slug` in the URL. The merchant dashboard uses a web session, and the admin APIs use a Sanctum token carrying the `dashboard:access` ability.

| Layer | Location | Role |
|---|---|---|
| Customer storefront | [`src/`](../src/) | Browsing products, search, favorites, reviews, the cart, and the order message through WhatsApp. |
| Admin interface | [`resources/views/admin/`](../resources/views/admin/) | Managing products, categories, customers, messages, settings, WhatsApp linking, and reports. |
| HTTP interface | [`routes/api.php`](../routes/api.php) and [`routes/web.php`](../routes/web.php) | Separating the public API, the merchant API, the web pages, and webhooks. |
| Business scope | [`ResolveMerchant`](../app/Http/Middleware/ResolveMerchant.php) and [`MerchantScope`](../app/Models/Scopes/MerchantScope.php) | Identifying the store and automatically enforcing the `merchant_id` filter. |
| Business logic | [`app/Services/`](../app/Services/) | The order lifecycle, stock deduction, outbound replies, and shaping the inbox. |
| Background work and broadcasting | [`app/Jobs/`](../app/Jobs/) and [`app/Events/`](../app/Events/) | Processing webhooks outside the response path and broadcasting messages in real time. |
| WhatsApp integration | [`evolution/`](../evolution/) | Evolution API with MySQL and Redis for the WhatsApp accounts linked to the merchant. |

## 2. Multi-Store Isolation

The platform's organizing key is `merchant_id`. Models that use the [`BelongsToMerchant`](../app/Traits/BelongsToMerchant.php) trait receive a Global Scope. In public customer requests, [`ResolveMerchant`](../app/Http/Middleware/ResolveMerchant.php) reads the store name from `{merchant}` and places the identifier in the container under `current_merchant_id`. In protected merchant requests, the scope relies on the authenticated user. When both contexts are absent, the scope adds the condition `1 = 0`, meaning the system shows no data by default.

| Request type | Merchant source | Result of data isolation |
|---|---|---|
| Public store | `/api/stores/{store_slug}/...` | `ResolveMerchant` identifies the merchant from the slug, or the id as a fallback, then the scope filters every isolated model. |
| Merchant dashboard/API | A Laravel session or `auth:sanctum` | The scope infers the merchant from `Auth::id()` and prevents resources belonging to another merchant. |
| External webhook | A Meta identifier or an Evolution instance name | The processing job determines the merchant explicitly before creating the customer or the message. |
| Unknown context | None | The query fails closed, so it returns no shared or public data. |

> **Maintenance rule:** Any new model that holds data belonging to a store must have a `merchant_id` and use `BelongsToMerchant` or a documented equivalent. Any Job or CLI command that runs outside an HTTP session must pass the identifier explicitly or use `forMerchant()` carefully.

## 3. The Customer Journey and the Catalog

[`src/services/api.js`](../src/services/api.js) builds the API address from `VITE_API_BASE_URL` and `VITE_STORE_SLUG` or from the runtime configuration at load time. The [`Storefront`](../src/pages/Storefront.jsx) page loads the categories, products, and settings through React Query. The interface content relies on active products only, and displays the newest and best-selling products through dedicated endpoints.

| Stage | Implementation | Main control |
|---|---|---|
| Displaying the catalog | `GET /api/stores/{merchant}/products` and `categories` | Merchant filtering and `is_active=true` on the server side. |
| Detail view | [`ProductDetailsModal`](../src/components/ProductDetailsModal.jsx) | Limits the quantity in the interface according to the product's stock, if specified. |
| Cart | [`useCart`](../src/hooks/useCart.js) | Relatively safe local storage, data normalization, and stock limits in the interface. |
| Order confirmation | [`CartDrawer`](../src/components/CartDrawer.jsx) | Collecting the name, phone, and area, and the privacy consent. |
| Building the message | [`CheckoutController`](../app/Http/Controllers/Api/CheckoutController.php) | Re-verifying the identity and stock of the products and the merchant's WhatsApp number before composing the `wa.me` link. |

The public cart flow does not create an order in the database; it builds a WhatsApp message link containing the order details. This is an important functional choice: the actual follow-up of the order takes place inside WhatsApp or from the messages dashboard, not a payment gateway or a traditional web order flow.

## 4. Orders and Stock

[`OrderService`](../app/Services/OrderService.php) handles creating orders from the chat dashboard and changing their status. The service documents status transitions and uses database transactions when stock changes. [`OrderItemController`](../app/Http/Controllers/Api/OrderItemController.php) allows adding or deleting order items, and its routes are included in the protected merchant group.

| Entity | Relationship | Operational purpose |
|---|---|---|
| `Order` | Belongs to `Customer` and `User`, and has items | Representing the order that originates from the conversation. |
| `OrderItem` | Belongs to `Order` and `Product` | A snapshot of the order item, its quantity, and its price. |
| `Product` | Belongs to a category and a merchant | Contains the optional `stock_quantity` and the active, special-care, and best-seller attributes. |
| `Customer` | Belongs to a merchant and has messages and orders | Represents the contact on WhatsApp or Messenger. |

When the order status changes to a state that requires fulfillment or cancellation, any stock adjustment must remain confined to `OrderService`; avoid modifying it directly from a controller or the interface, because that could bypass quantity restoration or the atomic transaction.

## 5. Messaging and External Connections

The platform receives webhooks from Meta at `/api/meta/webhook` and from Evolution at `/api/webhook/evolution`. [`VerifyMetaSignature`](../app/Http/Middleware/VerifyMetaSignature.php) verifies `X-Hub-Signature-256` with the Meta app key, and [`VerifyEvolutionWebhook`](../app/Http/Middleware/VerifyEvolutionWebhook.php) verifies a configurable secret header. The endpoint responds quickly and then pushes the processing to [`ProcessMetaMessageJob`](../app/Jobs/ProcessMetaMessageJob.php).

| Source | Linking the message to the merchant | Effect of processing |
|---|---|---|
| WhatsApp Cloud API | `meta_phone_id` on the merchant user | Creating/updating the customer and the message, and downloading permitted media when the token is available. |
| Messenger | `meta_page_id` on the merchant user | Creating/updating the customer and the message in a unified inbox. |
| Evolution API | An instance name in the form `merchant_{id}` | Reads the merchant ID from the name and processes the `messages.upsert` event. |
| Outbound reply | The customer's registered platform | [`MessageService`](../app/Services/MessageService.php) sends to Evolution or the Graph API and then saves the outbound message. |

The Job processes WhatsApp media through an allowed-hosts list, an HTTPS connection, a 10 MiB size limit, and specific MIME types. The [`MessageReceived`](../app/Events/MessageReceived.php) event broadcasts immediately on the private channel `merchant.{merchantId}`, and the channel definition in [`routes/channels.php`](../routes/channels.php) restricts listening to the account owner only.

## 6. The Merchant Dashboard

[`AdminWebController`](../app/Http/Controllers/AdminWebController.php) covers the admin pages, protected by the `auth` group in [`routes/web.php`](../routes/web.php). The Blade pages call the admin APIs. The separation between pages and the API remains clear: page protection is session-based on the server, while API protection is merchant-based through Sanctum and the dashboard ability.

| Page | Route | Task |
|---|---|---|
| Monitoring dashboard | `/admin/dashboard` | An operational summary for the merchant. |
| Unified inbox | `/admin/inbox` | Viewing conversations, replying, creating an order from a chat, and editing items/tags. |
| Customers | `/admin/customers` | Viewing and managing the mini-CRM linked to the chat platforms. |
| Categories and products | `/admin/categories` and `/admin/products` | Managing the catalog, item status, and product media. |
| Engagement | `/admin/engagement` | Following preferences, reviews, and pending reviews. |
| Settings | `/admin/settings` | Currency, the order-receiving number, shipping, and Meta and delivery information. |
| WhatsApp | `/admin/whatsapp` | Requesting a QR code and checking the status of the merchant's Evolution session. |

## 7. Architectural Restoration Notes

The package contains no migrations, no Laravel bootstrap definitions, and no PHP/Node dependency files. Therefore, the database schema, the package versions, or the final Evolution configuration format cannot be reliably inferred from the code alone. The details of the missing assets and the ordered steps to restore them are documented in [`OPERATIONS.md`](OPERATIONS.md) and [`REPOSITORY-AUDIT.md`](REPOSITORY-AUDIT.md).
