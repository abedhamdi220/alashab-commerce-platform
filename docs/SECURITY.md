# Security Notes and Secrets Management

## 1. Review Summary

The received files were reviewed before being uploaded to this repository. The MySQL credentials for Evolution were embedded in plaintext in [`evolution/docker-compose.yml`](../evolution/docker-compose.yml) and [`evolution/create-evolution-database.sql`](../evolution/create-evolution-database.sql). The usable values were removed from the uploaded version and replaced with mandatory environment variables and non-secret templates. There are no `.env` files in the repository, and [`.gitignore`](../.gitignore) prevents adding them in the future.

| Location | State before hardening | Remediation in this repository |
|---|---|---|
| `evolution/docker-compose.yml` | The MySQL user password and the root password were embedded in plaintext. | Using `EVOLUTION_DB_PASSWORD` and `EVOLUTION_DB_ROOT_PASSWORD` from the local `evolution/.env`. |
| `evolution/create-evolution-database.sql` | The Evolution user password was embedded in plaintext. | Converting the script into a placeholder template that requires local substitution before execution. |
| Evolution configuration | There was no controlled template for environment settings. | Adding [`evolution/.env.example`](../evolution/.env.example) with no real values. |
| Application configuration | There was no environment-variable template in the package. | Adding [`.env.example`](../.env.example) for the configuration contract expected by the code. |

> **Required action if you suspect the old values were used outside a local environment:** Rotate the passwords and keys immediately. If the MySQL password, the Evolution key, or the Meta token was used in an internet-connected service, treat it as exposed and do not settle for deleting it from Git.

## 2. Controls Present in the Code

The code contains several good controls that must be preserved during restoration or rebuilding. These controls do not mean that the resulting configuration is secure automatically; the environment keys, the networks, the workers, and the reverse proxy remain part of the security surface.

| Control | Location | What it protects |
|---|---|---|
| Fail-closed multi-store isolation | [`MerchantScope`](../app/Models/Scopes/MerchantScope.php) | Prevents reading all merchants' data when a store or user context is absent. |
| Meta webhook protection | [`VerifyMetaSignature`](../app/Http/Middleware/VerifyMetaSignature.php) | Verifies the HMAC SHA-256 of the payload before processing. |
| Evolution webhook protection | [`VerifyEvolutionWebhook`](../app/Http/Middleware/VerifyEvolutionWebhook.php) | Requires a configurable secret header before acceptance. |
| Request throttling | [`routes/api.php`](../routes/api.php) | Limits login attempts, sensitive writes, checkout, and reviews. |
| Hiding/encrypting tokens | [`User`](../app/Models/User.php) and [`SettingsController`](../app/Http/Controllers/Api/SettingsController.php) | Hides the access-token fields and uses an `encrypted` cast for sensitive tokens. |
| Access to a private broadcast channel | [`routes/channels.php`](../routes/channels.php) | Restricts the merchant's channel to the owner of the same id. |
| Restricted media download | [`ProcessMetaMessageJob`](../app/Jobs/ProcessMetaMessageJob.php) | Restricts hosts to HTTPS, the MIME type, and a maximum size of 10 MiB. |
| Protecting the admin pages | [`routes/web.php`](../routes/web.php) | The `/admin` pages rely on the server-side `auth` middleware. |

## 3. Proper Secrets Management

The platform needs application secrets, integration variables, and database credentials. Store them in the platform's secrets manager or the hosting provider's secrets mechanism, then inject them into the running process. Do not put them in a public React file; every value that starts with `VITE_` becomes readable in the browser, so it should contain only public addresses and a public Reverb key dedicated to broadcasting, not access tokens or secrets.

| Secret or value | Appropriate storage location | Do not put it in |
|---|---|---|
| `APP_KEY` and the Laravel DB credentials | A secrets manager or a protected server `.env` | Git or the frontend bundle. |
| `META_APP_SECRET` and `META_VERIFY_TOKEN` | A backend secrets manager | JavaScript or client configuration. |
| The merchant's WhatsApp/Messenger token | An encrypted database/a secrets service according to the design | Request logs, an API response, or a Blade page. |
| `EVOLUTION_API_KEY` and the webhook secret | A protected Evolution/Laravel `.env` | A committed compose file, a QR screen, or a log. |
| Evolution MySQL passwords | `evolution/.env` or a secrets service | An SQL template, Compose, or a ticket description. |
| `VITE_API_BASE_URL` and `VITE_BACKEND_ORIGIN` | Public build/runtime config | They are not secrets, but they require the correct environment value. |

## 4. Secure Deployment Procedures

Place Evolution, its database, and Redis on a private network. Binding the port to `127.0.0.1` alone does not make the service secure if a reverse proxy, SSH tunneling, or the network setup exposes it without controls. Use HTTPS at every public endpoint, specify the allowed origins for the frontend, and close the database and Redis ports to the public internet.

| Action | Priority | Reason for doing it |
|---|---|---|
| Generate unique, long secrets for each environment and rotate potentially exposed values | Critical | The received version included plaintext values that must not be reused. |
| Set a public HTTPS webhook URL and fix the secret | Critical | Message arrival is not enough without proper verification of the source. |
| Run queue workers and failed-job monitoring | High | The message path passes through Jobs; the absence of a worker stops a product function. |
| Enforce TLS in Reverb/the proxy in production and review `forceTLS` | High | The current Echo file is configured locally and should not be copied as is to production. |
| Set CORS, Sanctum, and CSRF based on production domains | High | Separates the public frontend from the merchant dashboard and reduces token and session abuse. |
| Restrict access to internal networks and back up the databases | High | MySQL, Redis, and Evolution are sensitive components operationally and in terms of data. |
| Add SAST, secret scanning, and dependency scanning to CI | Medium | Prevents reintroducing keys or weak dependencies with changes. |

## 5. Review Points on Restoration

Protection settings that are not in the package cannot be confirmed, such as the CORS policy, the detailed Sanctum settings, CSRF, the web server configuration, the PHP/Node versions, the cookie policy, and the content of the migrations. They must be reviewed within the restored root before launch. The compatibility of the Evolution API version should also be reviewed; the `latest` image does not guarantee production stability, and it is advisable to pin a tag/sha that has been tried after testing the QR and webhook interfaces.

| Topic needing a decision/check | Why it was not settled here | Required action |
|---|---|---|
| Package versions | The lock files are not attached. | Retrieve them from the successful source and update them through a deliberate process. |
| Migrations and DB constraints | Not present. | Check the uniqueness indexes and foreign keys, especially `merchant_id` and platform identifiers. |
| CORS/Sanctum | The `config/` folder is not present. | Restrict origins and stateful domains, then test the API and Blade. |
| Media storage | The Media Library/disk configuration is not attached. | Specify a private disk, permissions, a CDN, and a deletion and backup policy. |
| Log retention | The model activity config is not attached. | Set the retention period, privacy, and data deletion according to legal policy. |

## 6. Leak Prevention Checklist Before Every Push

Before approving any change, inspect the staged diff for `.env`, API keys, passwords, QR base64, session files, HTTP logs, and database exports. Verify that the Compose change does not reintroduce a usable default value, and that no token appears in responses or exceptions. Do not put real customer data or messages in fixtures or frontend tests.
