# API and Broadcast Channels Reference

## Introduction

All the following routes are defined in [`routes/api.php`](../routes/api.php), unless stated otherwise. The application responds using the [`ApiResponse`](../app/Support/ApiResponse.php) helper format in most interfaces. The restoration team should confirm the exact response schema and the integration tests after recovering the complete Laravel project, because the current package does not contain a runtime environment capable of executing HTTP tests.

| Interface category | Authentication/context | Use |
|---|---|---|
| Webhooks | A Meta signature or an Evolution secret | Receiving messages from external platforms. |
| Storefront API | `{merchant}` in the path via `ResolveMerchant` | Public customer data for a specific merchant. |
| Merchant session/token | `auth:sanctum` and the `dashboard:access` ability | Administration operations and the mini-CRM. |
| Web pages | A Laravel `auth` session | Displaying the admin dashboard and product media. |

## 1. Webhooks and Authentication

Webhooks go directly into the work queue to reduce the external party's response time. Do not add merchant authentication or `{merchant}` to them; the merchant is determined from the verified data inside the payload, as shown in [`ProcessMetaMessageJob`](../app/Jobs/ProcessMetaMessageJob.php).

| Method and route | Protection | Controller | Result |
|---|---|---|---|
| `GET /api/meta/webhook` | `META_VERIFY_TOKEN` in the query | `WebhookController@verifyWebhook` | A challenge response for Meta verification. |
| `POST /api/meta/webhook` | `X-Hub-Signature-256` and `META_APP_SECRET` | `WebhookController@handleWebhook` | Pushing the payload to a job for Meta processing. |
| `POST /api/webhook/evolution` | A configurable secret header | `WebhookController@handleEvolutionWebhook` | Accepting `messages.upsert`, linking the instance to the merchant, then pushing a job. |
| `POST /api/login` | A rate limiter of `6/minute` | `AuthController@login` | Creating a Sanctum token for the merchant. |
| `POST /api/logout` | `auth:sanctum` | `AuthController@logout` | Revoking the token in use. |

## 2. The Public Storefront API

All the following routes are under the prefix `/api/stores/{merchant}`. `merchant` refers to the `store_slug`, or the id as a fallback, and the isolation middleware is applied before reaching the controller. Do not use a product ID from another store; the scoping and validation mechanisms hide or reject it.

| Method and route | Controller | Purpose | Notable controls |
|---|---|---|---|
| `GET /products` | `ProductController@index` | A list of active products with search/filters as the controller defines | Loads the category, media, and approved reviews only. |
| `GET /products/bestsellers` | `ProductController@bestsellers` | Active products tagged as best-sellers | Requires `is_bestseller=true`. |
| `GET /products/newest` | `ProductController@newest` | The newest active products | An endpoint separate from the general filtering. |
| `GET /categories` | `CategoryController@index` | Active categories | Sorted by name. |
| `GET /settings` | `SettingsController@index` | Currency, the order-receiving number, and the free-shipping threshold | Exposes a public payload only, without tokens. |
| `GET /products/{productId}/reviews` | `ReviewController@index` | The product's public reviews | Shows approved ones only. |
| `POST /products/{productId}/reviews` | `ReviewController@store` | Submitting a new review | Limited to `10/minute` and subject to moderation. |
| `GET /favorites` | `FavoriteController@index` | The storefront visitor's favorites | Limited to `60/minute`. |
| `POST /products/{productId}/favorite` | `FavoriteController@store` | Adding to favorites | Limited to `30/minute`. |
| `DELETE /products/{productId}/favorite` | `FavoriteController@destroy` | Removing from favorites | Limited to `30/minute`. |
| `POST /checkout/build-message` | `CheckoutController@buildMessage` | Verifying the cart and composing the WhatsApp link | Limited to `20/minute`; does not create an Order in the database. |

### The Important Checkout Contract

`POST /checkout/build-message` expects a `customer` object containing the required `name` and `phone`, and the optional `address` and `note`, and an `items` array of `id` and `quantity`. The server verifies that the product is active and belongs to the store, and then verifies the stock quantity if one is set. A successful response includes a `whatsappUrl` link and the `subtotal`; the absence of a valid WhatsApp number produces a functional code `merchant_whatsapp_unavailable`.

| Field | Verified constraint | Note for the frontend |
|---|---|---|
| `customer.name` | Required text up to 255 characters | Do not rely on browser validation alone. |
| `customer.phone` | Required text up to 30 characters | Appears in the WhatsApp message, and this endpoint does not convert it into a customer account. |
| `customer.address` | Optional up to 255 characters | Shown in the message when available. |
| `customer.note` | Optional up to 500 characters | Shown in the message when available. |
| `items[].id` | An existing, active product of the merchant | The frontend does not accept a number outside the loaded data. |
| `items[].quantity` | A positive integer | The limit is rechecked against the product's stock on the server. |

## 3. The Protected Merchant API

The routes in this section are inside the `auth:sanctum` group with the `dashboard:access` ability, except `logout`. The API client needs a valid token and an ability issued to the appropriate user. Do not mix this mechanism with the Blade pages' session until the Sanctum and CSRF configuration has been tested in the restored project.

| Method and route | Controller | Purpose | Request limit |
|---|---|---|---|
| `GET /api/categories` | `CategoryController@merchantIndex` | All the merchant's categories, including inactive ones, with the product count. | — |
| `POST /api/categories` | `CategoryController@store` | Create a category. | `30/minute` |
| `PATCH /api/categories/{category}` | `CategoryController@update` | Edit a category. | `30/minute` |
| `DELETE /api/categories/{category}` | `CategoryController@destroy` | Delete a category. | `30/minute` |
| `GET /api/products` | `ProductController@merchantIndex` | All the merchant's products, administratively. | — |
| `POST /api/products` | `ProductController@store` | Create a product and gallery media. | `30/minute` |
| `PATCH /api/products/{product}` | `ProductController@update` | Edit the product or replace gallery media. | `30/minute` |
| `DELETE /api/products/{product}` | `ProductController@destroy` | Soft-delete the product. | `30/minute` |
| `GET /api/messages` | `MessageController@index` | The unified inbox. | — |
| `POST /api/messages/{customer}/reply` | `MessageController@reply` | Send a reply from the appropriate platform. | — |
| `GET /api/customers` | `CustomerController@index` | Mini-CRM lists. | — |
| `GET /api/customers/{customer}` | `CustomerController@show` | Customer details and related data. | — |
| `PATCH /api/customers/{customer}` | `CustomerController@update` | Update customer data. | `30/minute` |
| `POST /api/orders/from-chat` | `OrderController@storeFromChat` | Create an order from a conversation. | `60/minute` |
| `GET /api/orders/{order}` | `OrderController@show` | Order details. | — |
| `PATCH /api/orders/{order}/tag` | `OrderController@updateTag` | Edit the order's tag/classification. | — |
| `POST /api/orders/{order}/items` | `OrderItemController@store` | Add an item with a stock check and a transaction. | `30/minute` |
| `DELETE /api/order-items/{orderItem}` | `OrderItemController@destroy` | Delete an order item. | `30/minute` |
| `GET /api/reports/sales` | `ReportController@index` | The number of today's orders and shipped orders. | — |

## 4. Engagement, Settings, and WhatsApp Linking

The engagement interfaces handle reviews and favorites, while the settings interfaces store public values in `settings` and sensitive integration values on the user. The merchant dashboard has a QR page that is independent of the WhatsApp number used by checkout; the former is the Evolution session for messages, and the latter is the number that receives cart orders.

| Method and route | Controller | Result |
|---|---|---|
| `GET /api/admin/reviews` | `ReviewController@adminIndex` | A list of reviews by status. |
| `GET /api/admin/reviews/pending` | `ReviewController@pendingReviews` | Pending reviews. |
| `PATCH /api/admin/reviews/{review}/approve` | `ReviewController@approve` | Approve a review. |
| `PATCH /api/admin/reviews/{review}/reject` | `ReviewController@reject` | Reject a review with a reason if one is sent. |
| `DELETE /api/admin/reviews/{review}` | `ReviewController@destroy` | Delete a review. |
| `GET /api/admin/favorites` | `FavoriteController@adminIndex` | Viewing favorites administratively. |
| `GET /api/settings/internal` | `SettingsController@internal` | Merchant and linking settings without exposing tokens. |
| `PUT /api/settings` | `SettingsController@update` | Update the currency, WhatsApp numbers, shipping, and Meta identifiers/tokens. |
| `POST /api/whatsapp/connect` | `WhatsAppConnectionController@connect` | Create/restore the instance, set up the webhook, and return the QR code/status. |
| `GET /api/whatsapp/status` | `WhatsAppConnectionController@status` | The current Evolution session status. |

## 5. Pages and Broadcast Channels

[`routes/web.php`](../routes/web.php) defines the Blade interface routes. `GET /media/{media}` displays public product media, while the `/admin/*` pages remain behind the `auth` session. `/login` can be used to sign in and `POST /logout` to sign out, and there is a short `/dashboard` route compatible with the post-login redirect.

| Channel | Access definition | Expected event |
|---|---|---|
| `private-merchant.{merchantId}` | The current user must own the same id | `MessageReceived` after an incoming message is processed. |

The frontend needs proper authentication on the broadcast endpoint and a consistent Reverb/Pusher configuration. The channel is not public, and do not open it under the pretext of making production testing easier.

## 6. Integration Notes

This reference should be considered a source map, not a release specification. Before building a different client or a mobile application, run integration tests against the restored version, document the actual HTTP status codes and schemas, and test the error paths especially: a store that does not exist, a product outside the merchant's scope, insufficient stock, an unconfigured WhatsApp number, and a mismatched webhook key.
