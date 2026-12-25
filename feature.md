# Tessaro-Commerce: Feature Specification
### NestJS Microservices Storefront Platform with Mage-OS Minimal as the Admin and Authoring System

Tessaro-Commerce is a NestJS-based microservices platform that runs all storefront functionality and business logic. **Mage-OS Minimal is used only as the admin dashboard**, where merchants configure products, categories, pricing, price rules, store configuration, CMS, tax, shipping and payment settings, and stock. That data is **copied (synced) into the matching microservice**, which serves storefront traffic from its own database. Mage-OS Minimal's own storefront is not used.

Mage-OS-style customizability and extensibility (preferences, plugins, events, hooks, extension attributes, scoped config) is delivered through a shared kernel library, published contracts, and a gateway layer.

See `development-plan.md` for the phased timeline.

---

## 0. Project Identity & Naming

**Project name:** Tessaro-Commerce

**Concept:** Each business capability is a tile (service). Published contracts are the edges that let tiles fit together, and the gateway composes the full picture, like a mosaic.

| Component | Brand name | Package / identifier |
|---|---|---|
| Overall framework | Tessaro-Commerce | `tessaro-commerce` (repo/org name) |
| Shared kernel library | Tessaro Kernel | `@tessaro-commerce/kernel` |
| Contracts package | Tessaro Contracts | `@tessaro-commerce/contracts` |
| API gateway / BFF | Tessaro Gateway | `@tessaro-commerce/gateway` |
| Sync and ingestion service | Tessaro Sync | `@tessaro-commerce/sync` |
| Mage-OS Minimal connector module | Tessaro Connector | `Tessaro_Connector` (PHP module, Composer package `tessaro-commerce/mageos-connector`) |
| Individual services | Tessaro Tiles (Catalog Tile, Pricing Tile, etc.) | `@tessaro-commerce/tile-catalog`, `@tessaro-commerce/tile-pricing`, ... |
| Remote extension points | Tessaro Hooks | `@tessaro-commerce/hooks` |
| CLI | Tessaro CLI | `tessaro-commerce` (for example `tessaro-commerce make:tile`, `tessaro-commerce setup:upgrade`) |

**Naming conventions**
- npm scope: `@tessaro-commerce` (the plain `tessaro` name is not available on npm or GitHub)
- Event names: `<domain>.<entity>.<action>` (for example `catalog.product.updated`)
- Config path prefix: `tessaro-commerce/<service>/<group>/<field>`
- Third-party extensions: `@vendor/tessaro-commerce-<extension-name>` with a `tessaro-commerce-module` keyword in `package.json`

**Availability note:** `tessaro` alone is not available on npm or GitHub, so every public identifier (npm scope, GitHub org/repo, CLI, config prefix) uses the full name `tessaro-commerce`. Before public release, still confirm the `@tessaro-commerce` npm scope, the GitHub org, the domain, and run a trademark search.

---

## 1. Goals & Principles

- **Mage-OS Minimal is the back office, NestJS is the storefront runtime**: merchants author data in the Mage-OS Minimal admin; tiles serve it, run the business logic, and own operational data.
- **Replicate, do not call through**: storefront requests are served from each tile's own database, so the storefront stays up when Mage-OS Minimal is slow or down.
- **One writer per field**: every piece of data has a single authoritative writer; replicas are read-only for storefront traffic.
- **Port logic faithfully, prove it with parity tests**: pricing, promotions, tax, totals, and shipping must match Mage-OS Minimal to the cent, verified automatically against a Mage-OS Minimal oracle.
- **Never modify core**: behavior changes come from configuration, in-service plugins, contract-based service replacement, events, or hooks.
- **Contracts are the extension boundary**: OpenAPI/gRPC protos and versioned event schemas define what third parties may rely on.
- **Events first, synchronous hooks sparingly**: asynchronous domain events are the default extension mechanism across services.
- **Avoid the distributed monolith**: services stay independently deployable and do not share databases.
- **Scoped behavior**: config and features vary by scope (global, website, store, store view) consistently across all tiles.
- **Upgrade-safe**: third-party extensions survive core upgrades if they only use published contracts.

---

## 2. Architecture Overview

```
   Merchants -> Mage-OS Minimal Admin Dashboard  (authoring: products, categories, prices, rules,
                     |                     store config, CMS, tax, shipping config, stock)
                     |
        Tessaro Connector (PHP module): bulk export + signed change events
                     |
                     v
          Tessaro Sync service  (mapping, versioned upserts, reconciliation, replay)
                     |
              Event bus (domain events)
                     |
   +---------+---------+---------+---------+---------+---------+---------+---------+
   | Config  | Catalog | Search  |  CMS    | Pricing | Promo-  |  Tax    |Inventory|
   | & Stores|         |         |         |         | tions   |         |         |
   +---------+---------+---------+---------+---------+---------+---------+---------+
   | Cart/   |Shipping | Payment | Orders  |Customers| Notifi- |  Jobs   |  Auth   |
   | Checkout|         |         |         |         | cations |         |         |
   +---------+---------+---------+---------+---------+---------+---------+---------+
                     |
              Tessaro Gateway / BFF  ->  Storefront, mobile apps, integrations

   Operational data flows back to Mage-OS Minimal for admin visibility and fulfilment:
   Tiles -> Tessaro Sync -> Tessaro Connector -> Mage-OS Minimal
   Fulfilment status (invoice, shipment, tracking, cancel): Mage-OS Minimal -> Orders tile

   Every tile imports the Shared Kernel (@tessaro-commerce/kernel) and has its own database.
```

### 2.1 Tile Catalog
- **Config and Stores**: websites, store groups, store views, system configuration, scope resolver
- **Catalog**: products, categories, attributes, media references, URL rewrites
- **Search**: search index, filters, facets, sorting, suggestions
- **CMS**: pages, blocks, widgets
- **Pricing**: base, special, tier, and group prices; catalog price rule engine; final price calculation
- **Promotions**: cart price rules, coupons, rule engine
- **Tax**: tax classes, rates, rules, tax calculator
- **Inventory**: stock, salable quantity, reservations
- **Cart/Checkout**: quote, totals collector pipeline, checkout orchestration
- **Shipping**: shipping methods, rates, carrier adapters
- **Payment**: payment adapters, authorization and capture, webhooks
- **Orders**: order creation, state machine, refunds, numbering
- **Customers**: accounts, addresses, groups, login
- **Notifications**: transactional emails and webhooks
- **Jobs**: cron schedules, distributed locks, scheduled maintenance
- **Auth**: API keys, JWT, service-to-service tokens

---

## 3. Mage-OS Minimal's Role and Boundaries

- Mage-OS Minimal runs as a **headless admin and back office**. Its storefront is disabled.
- Merchants use the **Mage-OS Minimal admin dashboard** for all authoring. **No custom admin UI is built.**
- Mage-OS Minimal remains the system for order **fulfilment actions** (invoice, shipment, tracking, cancel, credit memo) and merchant-facing order and customer views.
- The platform tolerates Mage-OS Minimal downtime: storefront traffic continues from tile replicas; admin edits and fulfilment sync queue and catch up.
- Mage-OS Minimal modules that only affect the Mage-OS Minimal storefront can be disabled to reduce load.

### 3.1 Mage-OS Minimal Setup

```
composer create-project --repository-url=https://repo.mage-os.org/ mage-os/project-minimal-edition=4.2.0 mageos
cd mageos
composer require mage-os/module-catalog-inventory mage-os/module-offline-shipping \
  mage-os/module-offline-payments mage-os/module-two-factor-auth
bin/magento setup:install   # add your database, search engine, and admin options
```

| Added module | Why it is needed |
|---|---|
| `module-catalog-inventory` | Merchants set stock levels in the admin |
| `module-offline-shipping` | Flat rate, table rate, and free shipping configuration |
| `module-offline-payments` | Cash on delivery configuration |
| `module-two-factor-auth` | Protects the admin login |

- The minimal edition already includes catalog, catalog price rules, cart price rules, tax, CMS, checkout, sales, and web APIs.
- Add `mage-os/module-amqp` only if the connector publishes to RabbitMQ.
- Add `mage-os/inventory-metapackage` only when multi-source inventory is in scope.
- GraphQL modules are not installed; sync uses the connector and web APIs.
- Pin the version (4.2.0 here) and upgrade deliberately.
- Mage-OS describes the minimal edition as experimental, so confirm it meets your needs in phase 0. The fallback is `mage-os/project-community-edition`.

---

## 4. Data Ownership and Sync

**Rule:** every field has exactly one writer.

| Data | Authored in | Runtime owner | Sync direction |
|---|---|---|---|
| Websites, store groups, store views, system config | Mage-OS Minimal admin | Config tile (replica) | Mage-OS Minimal to NestJS |
| Products, categories, attributes, media references, URL rewrites | Mage-OS Minimal admin | Catalog tile (replica) | Mage-OS Minimal to NestJS |
| Base, special, tier, and customer group prices | Mage-OS Minimal admin | Pricing tile (replica) | Mage-OS Minimal to NestJS |
| Catalog price rules | Mage-OS Minimal admin | Pricing tile (replica plus rule engine) | Mage-OS Minimal to NestJS |
| Cart price rules and coupons | Mage-OS Minimal admin | Promotions tile (replica plus rule engine) | Mage-OS Minimal to NestJS (usage counts back) |
| Tax classes, rates, rules | Mage-OS Minimal admin | Tax tile (replica plus calculator) | Mage-OS Minimal to NestJS |
| Shipping and payment method configuration | Mage-OS Minimal admin | Shipping and Payment tiles (replica) | Mage-OS Minimal to NestJS |
| CMS pages, blocks, widgets | Mage-OS Minimal admin | CMS tile (replica) | Mage-OS Minimal to NestJS |
| Customer groups | Mage-OS Minimal admin | Customers tile (replica) | Mage-OS Minimal to NestJS |
| Stock levels set by merchants | Mage-OS Minimal admin | Inventory tile (replica, then operational) | Mage-OS Minimal to NestJS |
| Stock movements, reservations | NestJS | Inventory tile | NestJS to Mage-OS Minimal |
| Customers (registered accounts, addresses) | NestJS | Customers tile | NestJS to Mage-OS Minimal |
| Carts and quotes | NestJS | Cart tile | Not synced (transient) |
| Orders (placement, totals, payment state) | NestJS | Orders tile | NestJS to Mage-OS Minimal |
| Order fulfilment (invoice, shipment, tracking, cancel) | Mage-OS Minimal admin | Orders tile (field-level) | Mage-OS Minimal to NestJS |

### 4.1 Sync Mechanics
- **Initial load:** bulk export in batches with progress tracking and resume.
- **Incremental updates:** signed change events carrying entity version or `updated_at`; idempotent and ordered per entity.
- **Reconciliation:** scheduled checksum comparison to detect drift, with a repair and replay command.
- **Failure handling:** retries, dead-letter queue, drift dashboard, alerts.
- **Dependent recalculation:** a price rule, tax rule, or catalog change triggers repricing or reindex jobs in the affected tiles.
- **Anti-corruption layer:** Mage-OS Minimal models are mapped to tile domain models in the Sync service, so tiles never depend on Mage-OS Minimal schemas.

---

## 5. Tessaro Connector (Mage-OS Minimal Module)

- **Bulk export commands** for every synced entity, batched and resumable.
- **Change event publisher:** observers on admin saves and deletes for products, prices, rules, tax, config, CMS, stock, store views, and customer groups; events are signed (HMAC) and versioned.
- **Inbound endpoints:** receive orders, customers, stock movements, and coupon usage from the Sync service; create or update the matching Mage-OS Minimal records.
- **Fulfilment publisher:** emits invoice, shipment, tracking, and cancel events back to the Orders tile.
- **Delivery guarantees:** retry with backoff, failure log, replay command.
- **Compatibility:** tested against supported Mage-OS Minimal versions; Composer-installable.
- **Admin visibility:** sync status and error log visible in the Mage-OS Minimal admin (read-only view, no custom admin app).

---

## 6. Tessaro Sync Service

- **Entity mappers** (Mage-OS Minimal to tile and tile to Mage-OS Minimal), versioned.
- **Initial import runner** with resume and throttling.
- **Incremental consumer** with ordering, deduplication, and idempotent upserts.
- **Reconciliation jobs** with drift reports and repair.
- **Replay tooling:** re-send events by entity, range, or time window.
- **Observability:** lag, error rate, drift count, dead-letter size per entity type.

---

## 7. Shared Kernel Library (`@tessaro-commerce/kernel`)

A versioned npm package imported by every tile. It provides:

- **Module loader:** discovers and orders internal modules within a tile (manifest, dependencies, sequence).
- **Plugin/interceptor engine:** in-tile before/after/around plugins (see section 11).
- **DI preferences and virtual types:** in-tile interface-to-implementation overrides.
- **Pipeline and collector framework:** ordered, extensible pipelines (used by pricing and totals).
- **Config client:** scope-aware typed reader backed by the Config tile, with local caching and change subscription.
- **Event bus abstraction:** publish/subscribe over Kafka, RabbitMQ, or NATS adapters; typed events; outbox and inbox patterns.
- **Auth guards:** JWT, API key, and service token validation.
- **Persistence helpers:** repository base classes, SearchCriteria builder, declarative schema runner, setup patches, versioned upsert helper for replicas.
- **Observability:** structured logging, metrics, distributed tracing (OpenTelemetry), correlation IDs.
- **Resilience helpers:** retries, timeouts, circuit breakers, idempotency keys.
- **CLI foundation:** nest-commander base with per-tile command registration.

**Governance:** semantic versioning; tiles declare a compatible range; breaking changes need a major version and a migration guide.

---

## 8. Contracts as the Extension Boundary

- **API contracts:** OpenAPI per tile, versioned (`/v1`, `/v2`); internal gRPC or typed REST clients where needed.
- **Event schemas:** versioned in a schema registry; additive changes only within a major version.
- **Sync schemas:** versioned payloads between the Connector, Sync service, and tiles.
- **Tile replacement:** any tile can be replaced by a custom implementation that honors its contract.
- **Contracts package:** a dedicated `@tessaro-commerce/contracts` package holds interfaces, DTOs, protos, and event schemas.

---

## 9. Tile Feature Scope (Ported Storefront Functionality)

Each tile lists what ships in **v1.0** and what is deferred.

### 9.1 Config and Stores
- v1.0: websites, store groups, store views, selected system configuration, scope resolver (default, website, store, store view), currency and locale per scope, change events.
- Later: additional config groups on demand.

### 9.2 Catalog
- v1.0: **simple and configurable products**, categories (tree, ordering, visibility), attributes and attribute sets, option and swatch data, media references, URL rewrites, SearchCriteria, product and category read APIs.
- Later: bundle, grouped, downloadable, virtual specifics, gift card products.

### 9.3 Search
- v1.0: index built from catalog events, full-text search, filters and facets, sorting, pagination, basic suggestions, per store view indexing.
- Later: synonyms management, merchandising, personalization.

### 9.4 CMS
- v1.0: pages and blocks per store view, basic widgets, scheduled visibility.
- Later: page builder content rendering.

### 9.5 Pricing
- v1.0: base price, special price (date ranges), tier price, customer group price, **catalog price rule engine** (conditions, percent/fixed/to-percent/to-fixed actions, date ranges, priority, "discard subsequent rules", website and customer group scoping), final price calculation, materialized price index, repricing jobs.
- Later: bundle and grouped price calculation, advanced price indexing variants.

### 9.6 Promotions
- v1.0: **cart price rules** (conditions on cart, items, and address; percent, fixed amount, fixed per cart, buy X get Y, free shipping), coupons (generated and specific) with usage limits and per-customer limits, rule priority and stop-processing, usage tracking synced back to Mage-OS Minimal.
- Later: advanced action types as needed.

### 9.7 Tax
- v1.0: tax classes (product and customer), rates (country, region, postcode), rules, calculation (inclusive and exclusive, based on shipping or billing address), tax on shipping.
- Region-specific compliance (for example GST or VAT) is scoped up front per supported market.

### 9.8 Inventory
- v1.0: stock items, salable quantity, reservations (reserve, commit, release), backorders (basic), out-of-stock rules, admin stock changes synced from Mage-OS Minimal, stock movements synced back.
- Later: multi-source inventory.

### 9.9 Cart and Checkout
- v1.0: guest and customer carts, cart merge on login, items, coupons, addresses, **extensible totals collector pipeline** (subtotal, discount, shipping, tax, grand total), shipping and payment method selection, checkout orchestration to an order-ready state, cart validation (stock, price, rule changes).
- Later: multi-address checkout, saved carts.

### 9.10 Shipping
- v1.0: flat rate, table rate, free shipping, one carrier adapter, availability rules by country and cart, rates computed from replicated config.
- Later: additional carrier adapters.

### 9.11 Payment
- v1.0: payment adapter interface, one or two payment gateway adapters, cash on delivery, authorize and capture, payment webhooks, idempotency, hosted payment page or tokenization (no card data stored).
- Later: more gateways, stored payment methods.

### 9.12 Orders
- v1.0: order creation from checkout, per-store order numbering, state machine (pending, processing, complete, canceled), payment capture, cancel and basic refund, checkout and order sagas with compensation, stock reservation commit, order history APIs, fulfilment status synced from Mage-OS Minimal.
- Later: partial refunds, returns (RMA), reorder.

### 9.13 Customers
- v1.0: registration, login, password reset, profile, addresses, customer groups (replica), guest-to-account conversion.
- Later: social login, newsletter preferences.

### 9.14 Notifications
- v1.0: order and account emails, templates per store view, webhook notifications.
- Later: SMS and push channels.

### 9.15 Jobs
- v1.0: scheduled jobs (reindex, repricing, reconciliation, abandoned carts, cache warmup) with distributed locks and run history.

### 9.16 Auth
- v1.0: API keys for consumers, JWT for customers, service-to-service tokens, rate limits.

### 9.17 Explicitly Deferred or Out of Scope
- Custom admin UI (Mage-OS Minimal admin is used)
- Frontend storefront UI (headless; any frontend consumes the APIs)
- Store credit, reward points, gift registry, B2B features, wishlists and compare lists (candidates for later phases)

---

## 10. Business Logic Porting and Parity Testing

- **Porting inventory:** a maintained list of every Mage-OS Minimal storefront capability and rule, tagged `v1.0`, `later`, or `never`.
- **Oracle-based parity:** a Mage-OS Minimal dev instance serves as the reference. A scenario generator combines product, quantity, customer group, store view, coupon, address, and shipping method.
- **Same scenario, both systems:** results compared to the cent for final price, applied rules, discounts, tax, shipping, and grand total.
- **CI integration:** a fast subset on every change; the full matrix nightly; a published parity report.
- **Data parity:** counts and field hashes for replicated entities against Mage-OS Minimal.
- **Definition of done:** a ported feature is complete only when its parity suite passes.

---

## 11. In-Tile Extensibility

### 11.1 Plugins (Before / After / Around)
- Decorators: `@Plugin(Target)`, `@Before('method')`, `@After('method')`, `@Around('method')`.
- Applies to public methods of DI-managed classes inside the tile.
- Ordering via `sortOrder`; plugins can be disabled by config.
- Runtime Proxy-based interception with a cached map; optional build-time compile for production.
- Debug CLI lists the plugin chain per class and method.

### 11.2 DI Preferences and Virtual Types
- Interface-to-implementation overrides inside the tile.
- Virtual types: named variations of a class with different constructor arguments.
- Collection arguments (validators, price modifiers, totals collectors) merge across internal modules with `sortOrder`.

### 11.3 Internal Modules
- Each tile can host multiple internal modules with a manifest, dependencies, and enable/disable flags.
- Third parties can ship an internal module for a tile as an npm package, loaded at tile boot.

### 11.4 Extension Attributes
- A tile accepts typed extra fields on its entities from extension modules, stored in an extension table keyed by entity ID.

### 11.5 Pipelines and Collectors
- Price calculation, rule evaluation, totals, and shipping rate resolution are built as ordered pipelines, so extensions add, replace, or reorder steps without touching core.

---

## 12. Cross-Tile Extensibility

### 12.1 Domain Events (Primary Mechanism)
- Tiles publish events after state changes (outbox pattern).
- Other tiles and third-party services subscribe (observer equivalent).
- Consumer groups, retries, dead-letter queues, idempotent consumers.
- Event catalog generated from schemas.

### 12.2 Remote Hook Points (Synchronous Extension)
For cases that must wait for a result (price display adjustment, shipping rate filtering, tax override, checkout validation, payment method filtering):

- Hook points declared in the tile's contract with named phases.
- Hooks are remote endpoints with timeout, retry policy, ordering, failure mode (`fail-open` or `fail-closed`), and circuit breaker.
- Versioned, validated request and response shapes.
- Per-hook metrics; runtime disable.
- Guideline: prefer events; use hooks only when the caller must wait.

### 12.3 Webhooks
- Outbound webhooks on selected events with HMAC signing, retries, and a delivery log.

### 12.4 Sagas
- Checkout, order placement, and refund flows run as sagas with compensation.
- Steps and listeners are extensible by third parties.

---

## 13. Tessaro Gateway / BFF

- Single entry point: routing, authentication, rate limiting, CORS, response caching.
- **REST aggregation** (and GraphQL federation later): each tile contributes its schema; the gateway composes a unified API.
- **Cross-tile extension attributes:** other tiles attach fields to an entity in the composed API.
- **Remote hook orchestration** for request and response transformation.
- Versioning and deprecation policy for public APIs.
- Per-client BFFs can sit in front of the standard gateway.

---

## 14. Configuration

- **Merchant configuration is authored in the Mage-OS Minimal admin** and replicated to the Config tile; tiles read it through the kernel config client.
- **Precedence for platform settings:** environment variables > Config tile (replicated Mage-OS Minimal config) > tile defaults > kernel defaults.
- **Scopes:** `default`, `website`, `store`, `store_view`, with inheritance and a shared scope resolver.
- **Typed reader:** `config.get('catalog/price/scope', { scope: 'store', code: 'en' })`.
- **Change propagation:** config change events refresh tile caches without restarts.
- **Platform-only settings** (hook registrations, API keys, feature flags, broker and cache settings) are managed through config files, environment, and the CLI; no custom admin UI.
- **Secrets:** encrypted values with keys from KMS or Vault.
- **Config import/export CLI** for promoting platform settings across environments.

---

## 15. Security & Access Control

- **Merchant and admin access control stays in Mage-OS Minimal** (admin users, roles, ACL).
- **Consumers:** API keys and JWT validated at the gateway; per-consumer rate limits and scopes.
- **Customers:** JWT sessions issued by the Auth and Customers tiles.
- **Service-to-service:** mTLS or signed service tokens; least-privilege scopes.
- **Sync and connector security:** HMAC-signed events and requests, key rotation, replay protection.
- **Payments:** hosted payment pages or tokenization; no card data stored; PCI scope kept minimal.
- **Privacy:** PII minimized in logs; data retention rules for carts and customers.
- **Audit log** of sync operations, hook changes, and consumer key usage.

---

## 16. Data Layer (Per Tile)

- **Database per tile** (PostgreSQL recommended); no cross-tile joins.
- **ORM:** TypeORM or MikroORM behind a repository abstraction in the kernel.
- **Replica tables** use versioned upserts and soft deletes keyed by Mage-OS Minimal IDs and versions.
- **Declarative schema** per tile with diff-based migrations (`setup:upgrade`) and setup patches tracked per tile.
- **Outbox and inbox tables** for reliable publishing and idempotent consumption.
- **Read models and CQRS** where needed (search index, price index, aggregated views).
- **SearchCriteria** builder for filter, sort, and pagination.

---

## 17. Background Processing

- **Jobs tile** owns schedules; each tile registers jobs declaratively with groups and distributed locks.
- **Queues:** BullMQ/Redis, RabbitMQ, or Kafka consumers per tile with retries, dead-letter queues, and concurrency control.
- **Indexers:** event-driven incremental reindex (search, price) plus full reindex commands, dependency-aware.
- **Scheduled maintenance:** reconciliation, repricing, abandoned cart handling, cache warmup.

---

## 18. Caching

- Per-tile cache with tag-based invalidation.
- Distributed cache (Redis) for shared data; event-driven invalidation across tiles.
- Gateway response caching and CDN/edge purge hooks.
- Config and price index caches invalidated by sync and rule-change events.

---

## 19. Multi-Store and Scopes

- Website, store group, and store view hierarchy replicated from Mage-OS Minimal.
- All tiles use the shared scope resolver from the kernel.
- Scope-aware pricing, content, config, tax, shipping, and notifications.
- Currency and locale per scope; i18n dictionaries merged per tile.

---

## 20. Quality, Testing & Observability

- **Parity suites** (section 10) as a first-class test type.
- **Contract tests** between tiles and against third-party replacement tiles.
- **Event and sync schema compatibility checks** in CI.
- **Tile test harness:** boots one tile with selected internal modules and mocked dependencies.
- **End-to-end purchase test:** browse, cart, checkout, order, fulfilment round trip.
- **Distributed tracing** across the gateway, tiles, hooks, sync, and event consumers.
- **Metrics and dashboards:** latency, error rates, hook failures, consumer lag, sync drift, DLQ size.
- **Health checks and boot diagnostics:** loaded modules, preferences, plugin chains, registered hooks.
- **Resilience testing:** broker outage, tile failure, Mage-OS Minimal unavailable, hook timeouts.

---

## 21. Developer Tooling & CLI

- Unified CLI via the kernel (each tile exposes commands):
  - `module:enable|disable|status`
  - `setup:upgrade`, `setup:di:compile`
  - `config:set|show|export|import`
  - `cache:clean|flush`
  - `indexer:reindex|status`
  - `sync:import|status|reconcile|replay`
  - `parity:run|report`
  - `cron:run`, `queue:consumers:start`
  - `dev:di:info <class>`, `dev:events:list`, `dev:hooks:list`
- **Scaffolding generators:** `make:tile`, `make:module`, `make:plugin`, `make:event`, `make:hook`, `make:entity`, `make:patch`, `make:mapper`.
- **Monorepo tooling** (Nx or Turborepo) for tile templates, shared packages, and affected-only builds.
- **Local development:** docker-compose or Tilt/Skaffold running tiles, broker, search engine, and a Mage-OS Minimal dev instance.
- Dev mode vs production mode (compiled DI, stricter validation).

---

## 22. Deployment, Operations & Cutover

- Containers per tile on Kubernetes (or ECS/Nomad); independent CI/CD per tile with contract, schema, and parity gates.
- Service discovery and registry for contract-based replacement and routing.
- Independent versioning for tiles, contracts, events, the kernel, and the connector.
- Progressive delivery: canary and blue/green; feature flags for risky changes.
- **Cutover from the Mage-OS Minimal storefront:** shadow traffic pilot, per-store or percentage-based traffic shift, data migration of customers and orders, SEO URL redirects, rehearsed rollback.
- Disaster recovery: per-tile backups, event replay, idempotent consumers.

---

## 23. Mapping: Mage-OS Minimal Mechanisms to This Architecture

| Mage-OS Minimal mechanism | Equivalent here |
|---|---|
| Admin dashboard | Mage-OS Minimal admin (unchanged); data replicated to tiles |
| Module enable/disable | Deploy or not deploy a tile; internal module flags; feature flags |
| Preferences (di.xml) | In-tile preferences; contract-based tile replacement |
| Plugins (before/after/around) | In-tile plugins; remote hooks across tiles |
| Events/observers | Async domain events on the event bus |
| Service contracts | OpenAPI/gRPC contracts and event schemas |
| Extension attributes | Tile-local extension tables; gateway-level composition |
| system.xml / scoped config | Mage-OS Minimal admin config replicated to the Config tile; kernel config client |
| Price rules, cart rules | Rule engines in the Pricing and Promotions tiles |
| Totals collectors | Totals pipeline in the Cart tile |
| Tax calculation | Tax tile calculator |
| Cron, queues, indexers | Jobs tile, per-tile consumers, event-driven indexers |
| Areas | Gateway route groups plus per-tile config |
| Admin ACL | Stays in Mage-OS Minimal; consumer auth handled by the gateway and Auth tile |

---

## 24. Roadmap (Summary)

Full detail and weekly tasks are in `development-plan.md`.

| Phase | Dates | Milestone |
|---|---|---|
| 0. Decisions, scope, setup | 14 Dec 2026 to 27 Dec 2026 | Port scope and ownership agreed |
| 1. Foundation and sync | 28 Dec 2026 to 21 Feb 2027 | Kernel, event bus, connector, Sync service, gateway skeleton |
| 2. Config, Catalog, CMS, Search | 22 Feb 2027 to 18 Apr 2027 | Catalog served from replicas |
| 3. Extensibility | 19 Apr 2027 to 13 Jun 2027 | **v0.1 alpha** |
| 4. Pricing, promotions, tax | 14 Jun 2027 to 22 Aug 2027 | Matches Mage-OS Minimal to the cent |
| 5. Inventory, cart, shipping, payment, checkout | 23 Aug 2027 to 14 Nov 2027 | Correct checkout totals |
| 6. Customers, orders, notifications, back-sync | 15 Nov 2027 to 9 Jan 2028 | **v0.5 beta** |
| 7. Jobs, parity, performance, security | 10 Jan 2028 to 5 Mar 2028 | Hardened |
| 8. Pilot, cutover, launch | 6 Mar 2028 to 16 Apr 2028 | **v1.0** |

---

## 25. Key Technical Decisions to Make

1. **Order and customer ownership model:** confirm created in NestJS and copied to Mage-OS Minimal, with fulfilment fields owned by Mage-OS Minimal.
2. **Sync transport:** signed webhooks versus Mage-OS Minimal message queue to the broker.
3. **Event broker:** Kafka (throughput, replay) vs RabbitMQ (simplicity) vs NATS (lightweight).
4. **Search engine:** OpenSearch vs Typesense vs others.
5. **Sync protocol between tiles:** REST vs gRPC (or both).
6. **ORM:** TypeORM vs MikroORM vs Prisma.
7. **Plugin engine approach:** runtime Proxy vs build-time generation.
8. **Hook mechanism:** HTTP vs gRPC; failure-mode defaults; where registrations live.
9. **Tile granularity:** how fine-grained to start (begin with cohesive tiles; split further when needed).
10. **Payment gateways and shipping carriers** for v1.0, and supported tax regions.
11. **Repo strategy:** monorepo vs polyrepo.
12. **Cutover style:** per store vs traffic percentage.

---

## 26. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Business logic drift from Mage-OS Minimal (pricing, rules, tax) | Parity harness with Mage-OS Minimal as oracle; zero-cent tolerance; nightly runs |
| Sync drift or lost events | Versioned upserts, reconciliation, replay, drift dashboard |
| Order and fulfilment write conflicts | Field-level ownership; Mage-OS Minimal owns fulfilment fields, NestJS owns placement and payment fields |
| Scope explosion (every Mage-OS Minimal feature) | Porting inventory with `v1.0` / `later` / `never` tags |
| Regional tax and legal compliance | Define supported regions up front; review with a compliance advisor before launch |
| Payment security and compliance | Hosted payment pages or tokenization; no card data stored; security review |
| Rule engine complexity | Port in-scope rule types first; grow the scenario matrix gradually |
| Distributed monolith via excessive hooks and shared schemas | Events by default; strict contract versioning; hooks limited to key points |
| Operational complexity (many tiles, broker, observability) | Start with cohesive tiles; strong local tooling; platform automation |
| Kernel becoming a coupling point | Semantic versioning, minimal API surface, N-1 compatibility |
| Minimal edition is experimental or lacks a needed module | Verify in phase 0; pin the version; add modules via Composer; fall back to the community edition |
| Over-engineering extensibility early | Add plugins and hooks only for proven customization needs |

---

## 27. Acceptance Criteria

**Sync and ownership**
- [ ] Editing a product, price, rule, tax setting, CMS page, or store config in the Mage-OS Minimal admin updates the matching tile within seconds.
- [ ] An interrupted initial import resumes without duplicates; drift is detected and repaired by reconciliation.
- [ ] An order placed in NestJS appears in the Mage-OS Minimal admin; shipping it there updates the Orders tile.
- [ ] The storefront continues to serve and accept orders while Mage-OS Minimal is unavailable, and syncs when it returns.

**Business logic parity**
- [ ] Final price, catalog rule results, cart rule discounts, tax, shipping, and grand total match Mage-OS Minimal to the cent across the in-scope scenario matrix.
- [ ] The parity suite runs in CI and nightly, and a ported feature is not complete until it passes.

**Extensibility**
- [ ] A third-party tile can replace a core tile by honoring its published contract, with no core edits.
- [ ] A third-party module can change behavior inside a tile using plugins and preferences.
- [ ] A third party can add steps to the price or totals pipeline without editing core.
- [ ] A third-party service can react to any domain event without modifying the publisher.
- [ ] A remote hook can alter a response (for example price display or shipping options) with an enforced timeout and a defined failure mode.
- [ ] Another tile can add fields to an entity in the composed API without changing the owning tile's schema.

**Operations**
- [ ] Config values resolve consistently across tiles through scope inheritance.
- [ ] Not deploying a tile does not break unrelated tiles (graceful degradation).
- [ ] Event, sync, and API contract changes are checked for compatibility in CI.
- [ ] `setup:upgrade` applies schema and data patches idempotently per tile.
- [ ] Tracing shows a full request path across the gateway, tiles, hooks, sync, and event consumers.
