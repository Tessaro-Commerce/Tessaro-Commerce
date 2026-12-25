# Tessaro-Commerce: Actionable Development Plan

## Mage-OS Minimal as the Admin and Authoring System, NestJS Microservices as the Storefront Platform

Mage-OS Minimal is used only as the **admin dashboard** where merchants configure products, categories, pricing, price rules, store configuration, CMS, and more. That data is **copied (synced) into the matching NestJS microservice**, and all storefront functionality and business logic is **ported into the NestJS microservices**. Mage-OS Minimal's own storefront is not used.

## Assumptions (adjust to your situation)

- **Team:** 1 developer, about 15 to 20 focused hours per week. This is a large porting effort, so the plan is long. See the last section for team-based timelines.
- **Start date:** Monday, 14 Dec 2026.
- **Targets:** v0.1 alpha on 13 Jun 2027, v0.5 beta on 9 Jan 2028, v1.0 on 16 Apr 2028 (about 70 weeks).
- **Back office:** Mage-OS Minimal 4.2.0 (pinned), using its admin dashboard only. See the setup section below.
- **Admin UI:** no custom admin is built. The Mage-OS Minimal admin is the only back office.
- **Decisions to confirm in phase 0 (my working assumptions):**
  1. Orders and customers are **created in NestJS** and copied to Mage-OS Minimal so the admin can see and fulfil them; fulfilment changes (invoice, shipment, tracking, cancel) made in Mage-OS Minimal flow back to NestJS.
  2. v1.0 supports **simple and configurable products**; bundle, grouped, downloadable, gift cards, store credit, reward points, and B2B are deferred.
  3. v1.0 supports a defined set of **shipping methods** (flat rate, table rate, free shipping, one carrier adapter) and **payment methods** (one or two payment gateways plus cash on delivery).
  4. Cutover happens **per store or by traffic percentage**, not as one big switch.

---

## Mage-OS Minimal Setup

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

## Architecture in One Page

```
   Merchants -> Mage-OS Minimal Admin Dashboard  (authoring: products, categories, prices, rules,
                     |                     store config, CMS, tax, shipping config, stock)
                     |
        Tessaro_Connector (PHP module): bulk export + signed change events
                     |
                     v
          Sync / Ingestion service  (mapping, versioned upserts, reconciliation, replay)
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
              API Gateway / BFF  ->  Storefront, mobile, integrations

   Operational data (orders, customers, stock movements, coupon usage) flows back:
   NestJS tiles -> Sync service -> Tessaro_Connector -> Mage-OS Minimal (admin visibility, fulfilment)
   Fulfilment status (invoice, shipment, tracking, cancel) flows: Mage-OS Minimal -> NestJS Orders tile
```

Every tile has its own database and imports the shared `@tessaro-commerce/kernel`.

---

## Data Ownership and Sync Direction

**Rule:** every field has exactly one writer. Replicated data in NestJS is read-only for storefront traffic.

| Data | Authored in | Runtime owner | Sync direction |
|---|---|---|---|
| Websites, store groups, store views, system config | Mage-OS Minimal admin | Config tile (replica) | Mage-OS Minimal to NestJS |
| Products, categories, attributes, media references, URL rewrites | Mage-OS Minimal admin | Catalog tile (replica) | Mage-OS Minimal to NestJS |
| Base, special, and tier prices; customer group prices | Mage-OS Minimal admin | Pricing tile (replica) | Mage-OS Minimal to NestJS |
| Catalog price rules | Mage-OS Minimal admin | Pricing tile (replica plus rule engine) | Mage-OS Minimal to NestJS |
| Cart price rules and coupons | Mage-OS Minimal admin | Promotions tile (replica plus rule engine) | Mage-OS Minimal to NestJS (coupon usage counts back) |
| Tax classes, rates, rules | Mage-OS Minimal admin | Tax tile (replica plus calculator) | Mage-OS Minimal to NestJS |
| Shipping and payment method configuration | Mage-OS Minimal admin | Shipping and Payment tiles (replica) | Mage-OS Minimal to NestJS |
| CMS pages, blocks, widgets | Mage-OS Minimal admin | CMS tile (replica) | Mage-OS Minimal to NestJS |
| Customer groups | Mage-OS Minimal admin | Customers tile (replica) | Mage-OS Minimal to NestJS |
| Stock levels set by merchants | Mage-OS Minimal admin | Inventory tile (replica, then operational) | Mage-OS Minimal to NestJS (initial and admin adjustments) |
| Stock movements, reservations | NestJS | Inventory tile | NestJS to Mage-OS Minimal |
| Customers (registered accounts, addresses) | NestJS | Customers tile | NestJS to Mage-OS Minimal |
| Carts and quotes | NestJS | Cart tile | Not synced (transient) |
| Orders (placement, totals, payment state) | NestJS | Orders tile | NestJS to Mage-OS Minimal |
| Order fulfilment (invoice, shipment, tracking, cancel) | Mage-OS Minimal admin | Orders tile (field-level) | Mage-OS Minimal to NestJS |

**Sync mechanics**

- **Initial load:** bulk export from the connector in batches, with progress and resume.
- **Incremental updates:** signed change events with entity version or `updated_at`; idempotent, ordered per entity.
- **Reconciliation:** scheduled checksum comparison to detect drift, plus a repair and replay command.
- **Failure handling:** retries, dead-letter queue, and a drift dashboard.
- **Rule or price changes:** an admin edit to a price rule triggers repricing jobs in the Pricing tile.

---

## Parity Testing (Core Practice)

Because business logic is being ported, the Mage-OS Minimal dev instance acts as an **oracle**.

- A scenario generator builds combinations: product, quantity, customer group, store view, coupon, address, shipping method.
- The same scenario runs in Mage-OS Minimal and in the NestJS tiles; results are compared to the cent: final price, applied rules, discounts, tax, shipping, grand total.
- Runs in CI (a fast subset) and nightly (the full set); a parity report is published.
- Built starting in phase 2 and extended in every phase that ports logic. A phase is not done until its parity suite passes.

---

## Timeline at a Glance

| Phase | Dates | Weeks | Milestone |
|---|---|---|---|
| 0. Decisions, scope, and setup | 14 Dec 2026 to 27 Dec 2026 | 2 | Port scope, ownership matrix, and sync design agreed |
| 1. Foundation and sync | 28 Dec 2026 to 21 Feb 2027 | 8 | Kernel, event bus, connector v0.1, ingestion service, gateway skeleton |
| 2. Config, Catalog, CMS, Search | 22 Feb 2027 to 18 Apr 2027 | 8 | Browsable, searchable catalog served from NestJS replicas |
| 3. Extensibility | 19 Apr 2027 to 13 Jun 2027 | 8 | **v0.1 alpha:** plugins, preferences, hooks, webhooks, extension attributes |
| 4. Pricing, promotions, tax | 14 Jun 2027 to 22 Aug 2027 | 10 | Prices, catalog rules, cart rules, and tax match Mage-OS Minimal |
| 5. Inventory, cart, shipping, payment, checkout | 23 Aug 2027 to 14 Nov 2027 | 12 | Checkout reaches an order-ready state with correct totals |
| 6. Customers, orders, notifications, back-sync | 15 Nov 2027 to 9 Jan 2028 | 8 | **v0.5 beta:** full purchase flow with orders visible in Mage-OS Minimal admin |
| 7. Jobs, parity, performance, security | 10 Jan 2028 to 5 Mar 2028 | 8 | Hardened, benchmarked, secure |
| 8. Pilot, cutover, launch | 6 Mar 2028 to 16 Apr 2028 | 6 | **v1.0** on a real store |

---

## Phase 0: Decisions, Scope, and Setup (14 Dec to 27 Dec 2026, 2 weeks)

**Week 1 (14 Dec to 20 Dec)**

- [x] Claim identifiers: `@tessaro-commerce` npm scope, GitHub org, domain, trademark search.
- [x] Build the **porting inventory**: [porting-inventory.md](./porting-inventory.md) — every Mage-OS Minimal storefront capability and business rule, tagged `v1.0`, `later`, or `never`, with checkboxes for tracking.
- [ ] Confirm the four working assumptions above and record them.
- [ ] Write ADRs: event broker, sync transport (signed webhooks versus message queue), database per tile (PostgreSQL recommended), search engine, repo layout (monorepo), API style (REST with OpenAPI first).

**Week 2 (21 Dec to 27 Dec)**

- [ ] Monorepo: `packages/kernel`, `packages/contracts`, `apps/gateway`, `apps/tile-*`, `apps/sync`, `mageos/Tessaro_Connector`.
- [ ] CI pipeline and `docker-compose` (broker, Postgres, Redis, search engine).
- [ ] Mage-OS Minimal dev instance with the added modules, sample data (the oracle), and an integration token.
- [ ] Check that the minimal edition covers every `v1.0` item in the porting inventory; add modules or switch to the community edition if not.
- [ ] Service template generator (`tessaro-commerce make:tile`).

**Exit criteria:** scope list and ownership matrix signed off; a placeholder tile builds in CI and runs locally with Mage-OS Minimal reachable.

---

## Phase 1: Foundation and Sync (28 Dec 2026 to 21 Feb 2027, 8 weeks)

| Weeks | Work | Deliverable |
|---|---|---|
| 1 to 2 (28 Dec to 10 Jan) | Kernel: logging, correlation IDs, health checks, error model, config client, resilience helpers | `@tessaro-commerce/kernel` v0.1 |
| 3 to 4 (11 Jan to 24 Jan) | Event bus abstraction with outbox and inbox; contracts package (OpenAPI conventions, event schemas, versioning rules); ingestion framework (entity mappers, versioned upserts) | Events flow reliably between test services |
| 5 to 6 (25 Jan to 7 Feb) | **Tessaro_Connector v0.1** (PHP): bulk export commands and signed change events; **Sync service**: initial import runner and incremental consumer | First entity (store views) replicated end to end |
| 7 (8 Feb to 14 Feb) | Reconciliation skeleton and drift report; Auth service (API keys, JWT for customers, service tokens) | Drift detected and repaired for the first entity |
| 8 (15 Feb to 21 Feb) | Gateway skeleton with routing, tracing, rate limiting; buffer | Request traced from gateway to a tile |

**Exit criteria:** edit a store view in Mage-OS Minimal admin and see the replica update; kill the sync service mid-import and resume without duplicates.

---

## Phase 2: Config, Catalog, CMS, Search (22 Feb to 18 Apr 2027, 8 weeks)

| Weeks | Work | Deliverable |
|---|---|---|
| 1 (22 Feb to 28 Feb) | **Config and Stores tile:** websites, store views, selected system config, shared scope resolver (default, website, store, store view) | Scope-aware config API |
| 2 to 4 (1 Mar to 21 Mar) | **Catalog tile:** simple and configurable products, categories, attributes, media references, URL rewrites, SearchCriteria, change events | Catalog APIs with OpenAPI docs |
| 5 (22 Mar to 28 Mar) | **CMS tile:** pages, blocks, basic widgets, per store view content | CMS APIs |
| 6 to 7 (29 Mar to 11 Apr) | **Search tile:** index built from catalog events, filters and facets, sorting, basic suggestions | Search endpoint |
| 8 (12 Apr to 18 Apr) | Data parity tests (counts and field hashes against Mage-OS Minimal), gateway composition; buffer | Parity report for catalog data |

**Exit criteria:** edit a product, category, or CMS page in Mage-OS Minimal admin and see it on the NestJS APIs within seconds; catalog parity at 100 percent of in-scope fields.

---

## Phase 3: Extensibility (19 Apr to 13 Jun 2027, 8 weeks)  [v0.1 alpha]

Built after Config and Catalog exist so it is tested on real tiles, and before Pricing so the price and totals pipelines are extensible from the start.

| Weeks | Work | Deliverable |
|---|---|---|
| 1 to 2 (19 Apr to 2 May) | DI preferences, virtual types, internal module loader (manifest, ordering, enable/disable); define pipeline and collector interfaces to be used by Pricing and Cart | Replace a Catalog service implementation without editing core |
| 3 to 5 (3 May to 23 May) | **Plugin engine:** before, after, around; ordering; disable flag; debug CLI | Plugin demo on Catalog |
| 6 (24 May to 30 May) | **Remote hook framework:** declared hook points, timeouts, retries, fail-open or fail-closed, circuit breaker, metrics | Hook demo with an external service |
| 7 (31 May to 6 Jun) | Outbound webhooks (HMAC, retries, delivery log); extension attributes composed at the gateway | Third party adds a field to the product API |
| 8 (7 Jun to 13 Jun) | Contract test kit for replacement tiles; docs and an example extension; buffer | v0.1 alpha tag |

**Decision gate (13 Jun):** is the plugin engine's cost and debuggability acceptable? If not, plan a build-time compile step for phase 7.

---

## Phase 4: Pricing, Promotions, Tax (14 Jun to 22 Aug 2027, 10 weeks)

| Weeks | Work | Deliverable |
|---|---|---|
| 1 to 2 (14 Jun to 27 Jun) | **Pricing tile:** base price, special price (date ranges), tier price, customer group price, final price calculation, materialized price index | Final price API |
| 3 to 5 (28 Jun to 18 Jul) | **Catalog price rule engine:** conditions, actions (percent, fixed, to-percent, to-fixed), date ranges, priority, "discard subsequent rules", website and customer group scoping; repricing jobs on rule or catalog change | Catalog rules match Mage-OS Minimal |
| 6 to 8 (19 Jul to 8 Aug) | **Promotions tile (cart price rules):** conditions on cart, items, and address; actions (percent, fixed amount, fixed per cart, buy X get Y, free shipping); coupons with usage limits and per-customer limits; rule priority and stop-processing | Cart rule evaluation API |
| 9 to 10 (9 Aug to 22 Aug) | **Tax tile:** tax classes, rates (country, region, postcode), rules, tax calculation (inclusive and exclusive, based on shipping or billing address); extend the parity harness to price, promotions, and tax | Price, discount, and tax parity suite |

**Exit criteria:** the parity suite shows zero-cent differences for the in-scope scenario matrix (product types, customer groups, store views, rule combinations, coupons, addresses).

---

## Phase 5: Inventory, Cart, Shipping, Payment, Checkout (23 Aug to 14 Nov 2027, 12 weeks)

| Weeks | Work | Deliverable |
|---|---|---|
| 1 to 2 (23 Aug to 5 Sep) | **Inventory tile:** stock items, salable quantity, reservations, backorder rules, stock sync from Mage-OS Minimal admin | Reservation API |
| 3 to 6 (6 Sep to 3 Oct) | **Cart tile:** quote, items, coupons, addresses, **totals collector pipeline** (subtotal, discount, shipping, tax, grand total; extensible via preferences and plugins), guest and customer cart merge | Cart API with correct totals |
| 7 to 8 (4 Oct to 17 Oct) | **Shipping tile:** flat rate, table rate, free shipping, one carrier adapter, availability rules, replicated config | Shipping rates API |
| 9 to 10 (18 Oct to 31 Oct) | **Payment tile:** payment adapter interface, one or two gateway adapters, cash on delivery, webhooks, idempotency | Payment authorize and capture flow |
| 11 to 12 (1 Nov to 14 Nov) | **Checkout orchestration** up to an order-ready state; end-to-end tests; parity for totals and shipping; buffer | Checkout totals match Mage-OS Minimal |

---

## Phase 6: Customers, Orders, Notifications, Back-Sync (15 Nov 2027 to 9 Jan 2028, 8 weeks)  [v0.5 beta]

| Weeks | Work | Deliverable |
|---|---|---|
| 1 to 2 (15 Nov to 28 Nov) | **Customers tile:** accounts, login, addresses, customer groups (replica); customer login and sessions | Customer APIs |
| 3 to 5 (29 Nov to 19 Dec) | **Orders tile:** create order from checkout, per-store order numbering, state machine, payment capture, cancel and basic refund, saga with compensation, commit stock reservations | Place order end to end |
| 6 (20 Dec to 26 Dec) | **Notifications tile:** order and account emails, templates per store view | Transactional emails |
| 7 (27 Dec to 2 Jan) | **Back-sync:** orders, customers, stock movements, coupon usage to Mage-OS Minimal; inbound fulfilment sync (invoice, shipment, tracking, cancel) from Mage-OS Minimal to Orders | Order placed in NestJS appears in Mage-OS Minimal admin; shipping it there updates NestJS |
| 8 (3 Jan to 9 Jan) | End-to-end purchase test suite; **v0.5 beta**; buffer | Automated browse, cart, checkout, order, fulfilment test |

---

## Phase 7: Jobs, Parity, Performance, Security (10 Jan to 5 Mar 2028, 8 weeks)

| Weeks | Work | Deliverable |
|---|---|---|
| 1 (10 Jan to 16 Jan) | **Jobs tile:** schedules, distributed locks; jobs for reindex, repricing, reconciliation, abandoned carts, cache warmup | Scheduled jobs running |
| 2 to 3 (17 Jan to 30 Jan) | Parity and drift hardening: full nightly parity run, sync replay tooling, drift alerts | Parity report in CI |
| 4 to 5 (31 Jan to 13 Feb) | Performance: load tests, caching (tag-based invalidation, gateway cache), query tuning, optional build-time DI compile | Published benchmarks |
| 6 to 7 (14 Feb to 27 Feb) | Security review (service-to-service auth, secrets, payment data handling, webhook and hook signing, dependency audit); resilience tests (broker outage, tile failure, Mage-OS Minimal admin unavailable) | Security checklist passed |
| 8 (28 Feb to 5 Mar) | Buffer | |

**Note:** the storefront keeps working when Mage-OS Minimal is down, because tiles serve from their own replicas. Only admin edits and fulfilment sync pause and then catch up.

---

## Phase 8: Pilot, Cutover, Launch (6 Mar to 16 Apr 2028, 6 weeks)  [v1.0]

| Weeks | Work | Deliverable |
|---|---|---|
| 1 to 2 (6 Mar to 19 Mar) | Pilot on staging with shadow traffic against the Mage-OS Minimal storefront; compare results | Pilot findings fixed |
| 3 (20 Mar to 26 Mar) | Cutover plan and rehearsal: data migration of customers and orders, rollback plan, URL and SEO redirects | Rehearsed cutover runbook |
| 4 to 5 (27 Mar to 9 Apr) | Documentation: getting started, connector install, sync operations guide, extension guides, API reference, example storefront | Docs site |
| 6 (10 Apr to 16 Apr) | Gradual traffic cutover (percentage or per store), release, announcement | **v1.0** |

---

## Cross-Cutting Practices

- **Weekly rhythm:** Monday plan 3 to 5 tasks; Friday demo and changelog.
- **Definition of done:** tests, parity suite passing for ported logic, contract and event schema checks in CI, docs, observability.
- **Buffer weeks:** the last week of each phase is slack; catch up instead of adding scope.
- **Scope rule:** items marked `later` in the porting inventory stay out of the current phase.
- **Dogfooding:** run a real or demo store on the tiles from phase 4 onward.

---

## Key Risks and Checkpoints

| Date | Checkpoint | Question |
|---|---|---|
| 27 Dec 2026 | End of phase 0 | Is the port scope realistic and agreed? |
| 21 Feb 2027 | End of phase 1 | Is sync reliable (resume, replay, drift detection)? |
| 13 Jun 2027 | End of phase 3 (alpha) | Is the extensibility layer worth continuing as designed? |
| 22 Aug 2027 | End of phase 4 | Do price, promotion, and tax results match Mage-OS Minimal to the cent? |
| 14 Nov 2027 | End of phase 5 | Are checkout totals and shipping correct and stable? |
| 9 Jan 2028 | Beta | Do orders round-trip with Mage-OS Minimal admin without conflicts? |

| Risk | Response |
|---|---|
| Business logic drift from Mage-OS Minimal (pricing, rules, tax) | Parity harness with Mage-OS Minimal as oracle; zero-cent tolerance; run nightly |
| Sync drift or lost events | Versioned upserts, reconciliation, replay, drift dashboard |
| Order and fulfilment write conflicts | Field-level ownership; Mage-OS Minimal owns fulfilment fields, NestJS owns placement and payment fields |
| Scope explosion (every Mage-OS Minimal feature) | Porting inventory with `v1.0` / `later` / `never`; defer product types and modules not needed |
| Tax and legal compliance by region (for example GST or VAT) | Define supported regions up front; verify with an accountant or compliance advisor before launch |
| Payment security and compliance | Use hosted payment pages or tokenization; never store card data; security review in phase 7 |
| Rule engine complexity (conditions, priorities, combinations) | Port the in-scope rule types first; grow the scenario matrix gradually |
| Minimal edition is experimental or lacks a needed module | Verify in phase 0; pin the version; add modules via Composer; fall back to the community edition |
| Solo, part-time slippage | Cut optional items (extra carriers or gateways, advanced search, CMS widgets) before moving dates |

---

## If You Have a Team (Compressed Plan)

| Team | Approach | Approximate total |
|---|---|---|
| 2 developers | One on kernel, sync, extensibility; one on tiles; Mage-OS Minimal connector shared | 11 to 13 months |
| 3 to 4 developers | Split: platform and sync, catalog and search, pricing and promotions, cart and orders; DevOps and QA shared | 7 to 8 months |
| 5 or more developers | Add dedicated QA for the parity harness and a payments specialist | 5 to 6 months |

---

## First 10 Actions (Start Here)

1. Register `@tessaro-commerce` on npm and the GitHub org.
2. Build the porting inventory and tag each capability `v1.0`, `later`, or `never`.
3. Confirm the four working assumptions (order ownership, product types, shipping and payment scope, cutover style).
4. Stand up a Mage-OS Minimal dev instance with sample data and an integration token.
5. Write the ADRs (broker, sync transport, database, search engine, repo layout).
6. Create the monorepo, CI, and `docker-compose` stack.
7. Build kernel logging, health checks, and correlation IDs.
8. Implement the event bus with outbox and inbox.
9. Build Tessaro_Connector v0.1 with a bulk export for store views.
10. Build the ingestion service and replicate store views end to end.
