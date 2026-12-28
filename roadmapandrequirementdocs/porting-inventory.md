# Tessaro-Commerce: Porting Inventory

A checklist of every Mage-OS Minimal storefront capability and business rule Tessaro must implement, integrate, or explicitly exclude. Each item is tagged `v1.0`, `later`, or `never`, and has a markdown checkbox for tracking sign-off or completion.

**Related docs:** [development-plan.md](./development-plan.md) (Phase 0), [feature.md](./feature.md) (tile scope summary).

**How to use checkboxes**

- Check an item when it is **agreed in scope** and (**for** `v1.0`) implemented with parity/data coverage as required by the phase exit criteria.
- Unchecked items are still open for review, implementation, or sign-off.
- Items tagged `later` or `never` can be checked when the tag is **confirmed** (no implementation expected in the current milestone unless retagged).

**Tag meanings**

| Tag | Meaning |
|-----|---------|
| `v1.0` | Required for v1.0; parity suite applies where logic is ported |
| `later` | Deferred; out of current phases per development plan |
| `never` | Not Tessaro's responsibility or explicitly rejected |

---

## Cross-cutting (platform)

- [ ] **X-01** — Mage-OS admin as sole back office (integrate, do not rebuild admin UI) — `v1.0`
- [ ] **X-02** — Mage-OS storefront disabled / not used — `never`
- [ ] **X-03** — One writer per field; replicas read-only for storefront traffic — `v1.0`
- [ ] **X-04** — Bulk initial sync with progress and resume — `v1.0`
- [ ] **X-05** — Incremental signed change events (version or `updated_at`) — `v1.0`
- [ ] **X-06** — Reconciliation, replay, drift reporting — `v1.0`
- [ ] **X-07** — Orders and customers created in NestJS; copied to Mage-OS for admin visibility — `v1.0`
- [ ] **X-08** — Fulfilment fields (invoice, shipment, tracking, cancel) authored in Mage-OS; synced to Orders tile — `v1.0`
- [ ] **X-09** — Carts and quotes not synced (transient in Cart tile) — `v1.0`
- [ ] **X-10** — Parity harness: price, rules, tax, shipping, grand total to the cent vs Mage-OS oracle — `v1.0`
- [ ] **X-11** — Data parity: replica counts and field hashes vs Mage-OS — `v1.0`
- [ ] **X-12** — In-tile plugins, preferences, pipelines — `v1.0`
- [ ] **X-13** — Domain events as default cross-tile extension — `v1.0`
- [ ] **X-14** — Remote hooks (timeout, fail-open / fail-closed, circuit breaker) — `v1.0`
- [ ] **X-15** — Outbound webhooks (HMAC, retries, delivery log) — `v1.0`
- [ ] **X-16** — Tessaro Gateway / BFF (REST first) — `v1.0`
- [ ] **X-17** — GraphQL federation at gateway — `later`
- [ ] **X-18** — Scoped config: `default`, `website`, `store`, `store_view` — `v1.0`
- [ ] **X-19** — Consumer API keys, customer JWT, service-to-service tokens — `v1.0`
- [ ] **X-20** — Mage-OS admin ACL and merchant roles (stay in Mage-OS) — `never`
- [ ] **X-21** — Sync via Tessaro Connector and web APIs (not Mage-OS GraphQL for sync) — `never`

---

## Config and stores

- [ ] **CFG-01** — Websites, store groups, store views replication — `v1.0`
- [ ] **CFG-02** — Currency per scope — `v1.0`
- [ ] **CFG-03** — Locale and timezone per scope — `v1.0`
- [ ] **CFG-04** — Selected system configuration groups for catalog, checkout, tax, shipping, payment, email — `v1.0`
- [ ] **CFG-05** — Remaining Mage-OS config paths on demand — `later`
- [ ] **CFG-06** — Config change events and tile cache invalidation — `v1.0`

### CFG-04 sub-checklist (enumerate exact config paths in Phase 0)

- [ ] **CFG-04a** — Catalog / product listing defaults — `v1.0`
- [ ] **CFG-04b** — Sales / checkout / cart — `v1.0`
- [ ] **CFG-04c** — Tax — `v1.0`
- [ ] **CFG-04d** — Shipping origins and carriers config — `v1.0`
- [ ] **CFG-04e** — Payment method enablement — `v1.0`
- [ ] **CFG-04f** — Email / transactional sender identity — `v1.0`

---

## Catalog

- [ ] **CAT-01** — Simple products — `v1.0`
- [ ] **CAT-02** — Configurable products (super attributes, child SKUs) — `v1.0`
- [ ] **CAT-03** — Bundle products — `later`
- [ ] **CAT-04** — Grouped products — `later`
- [ ] **CAT-05** — Downloadable product specifics — `later`
- [ ] **CAT-06** — Virtual product specifics — `later`
- [ ] **CAT-07** — Gift card products — `later`
- [ ] **CAT-08** — Category tree, position, visibility — `v1.0`
- [ ] **CAT-09** — Product–category assignments — `v1.0`
- [ ] **CAT-10** — Attribute sets, attributes, options — `v1.0`
- [ ] **CAT-11** — Visual swatches for configurable options — `v1.0`
- [ ] **CAT-12** — Custom options on simple products — `later` *(confirm for v1.0 if needed)*
- [ ] **CAT-13** — Media gallery references — `v1.0`
- [ ] **CAT-14** — URL rewrites (product and category) — `v1.0`
- [ ] **CAT-15** — SearchCriteria-style list, filter, sort APIs — `v1.0`
- [ ] **CAT-16** — Related, upsell, cross-sell — `later`
- [ ] **CAT-17** — Product reviews and ratings — `later`
- [ ] **CAT-18** — Multi-source inventory (MSI) — `later`

---

## Search

- [ ] **SRCH-01** — Search index built from catalog change events — `v1.0`
- [ ] **SRCH-02** — Full-text search, filters, facets, sort, pagination — `v1.0`
- [ ] **SRCH-03** — Basic suggestions / autocomplete — `v1.0`
- [ ] **SRCH-04** — Per store view indexing — `v1.0`
- [ ] **SRCH-05** — Layered navigation via search facets — `v1.0`
- [ ] **SRCH-06** — Synonyms, merchandising, personalization — `later`

---

## CMS

- [ ] **CMS-01** — CMS pages per store view — `v1.0`
- [ ] **CMS-02** — Static blocks per store view — `v1.0`
- [ ] **CMS-03** — Basic widgets — `v1.0`
- [ ] **CMS-04** — Scheduled publish / visibility — `v1.0`
- [ ] **CMS-05** — Page Builder content rendering — `later`

---

## Pricing and catalog price rules

- [ ] **PRC-01** — Base price — `v1.0`
- [ ] **PRC-02** — Special price with date range — `v1.0`
- [ ] **PRC-03** — Tier price (quantity breaks) — `v1.0`
- [ ] **PRC-04** — Customer group price — `v1.0`
- [ ] **PRC-05** — Final price calculation and materialized price index — `v1.0`
- [ ] **PRC-06** — Catalog price rules: in-scope condition families (product, category, attribute set, customer group, website) — `v1.0`
- [ ] **PRC-07** — Catalog rule actions: by percent, by fixed, to percent, to fixed — `v1.0`
- [ ] **PRC-08** — Rule priority, date range, discard subsequent rules, website and customer group scope — `v1.0`
- [ ] **PRC-09** — Repricing jobs on catalog or rule change — `v1.0`
- [ ] **PRC-10** — Bundle and grouped price calculation — `later`

### Catalog rule condition matrix (expand during Phase 4 parity design)

- [ ] **PRC-06a** — Conditions on product attributes (in-scope subset) — `v1.0`
- [ ] **PRC-06b** — Conditions on categories — `v1.0`
- [ ] **PRC-06c** — Conditions on customer group — `v1.0`
- [ ] **PRC-06d** — All Magento catalog rule condition types — `later`

---

## Promotions (cart price rules and coupons)

- [ ] **PRO-01** — Cart rules: cart-level conditions (subtotal, item count, coupons) — `v1.0`
- [ ] **PRO-02** — Cart rules: line-item conditions — `v1.0`
- [ ] **PRO-03** — Cart rules: address / shipping conditions — `v1.0`
- [ ] **PRO-04** — Action: percent discount — `v1.0`
- [ ] **PRO-05** — Action: fixed amount discount — `v1.0`
- [ ] **PRO-06** — Action: fixed discount for whole cart — `v1.0`
- [ ] **PRO-07** — Action: buy X get Y — `v1.0`
- [ ] **PRO-08** — Action: free shipping via cart rule — `v1.0`
- [ ] **PRO-09** — Coupons (auto-generated and specific codes) — `v1.0`
- [ ] **PRO-10** — Coupon usage limits and per-customer limits — `v1.0`
- [ ] **PRO-11** — Coupon usage counts synced back to Mage-OS — `v1.0`
- [ ] **PRO-12** — Rule priority and stop processing — `v1.0`
- [ ] **PRO-13** — Additional Magento cart rule action types — `later`

---

## Tax

- [ ] **TAX-01** — Product and customer tax classes — `v1.0`
- [ ] **TAX-02** — Tax rates: country, region, postcode — `v1.0`
- [ ] **TAX-03** — Tax rules and calculation — `v1.0`
- [ ] **TAX-04** — Tax inclusive vs exclusive display and calculation — `v1.0`
- [ ] **TAX-05** — Tax based on shipping vs billing address — `v1.0`
- [ ] **TAX-06** — Tax on shipping — `v1.0`
- [ ] **TAX-07** — Supported countries and regions for v1.0 launch — `v1.0` *(decision pending)*
- [ ] **TAX-08** — Fixed product tax, cross-border reporting, VAT schemes beyond launch regions — `later`

---

## Inventory

- [ ] **INV-01** — Stock items, quantity, in-stock flag — `v1.0`
- [ ] **INV-02** — Salable quantity — `v1.0`
- [ ] **INV-03** — Reservations: reserve, commit, release — `v1.0`
- [ ] **INV-04** — Backorders (basic) — `v1.0`
- [ ] **INV-05** — Out-of-stock and min-qty / max-qty rules (in-scope subset) — `v1.0`
- [ ] **INV-06** — Admin stock edits in Mage-OS synced to Inventory tile — `v1.0`
- [ ] **INV-07** — Stock movements from NestJS synced to Mage-OS — `v1.0`
- [ ] **INV-08** — Multi-source inventory (sources, transfers) — `later`

---

## Cart, checkout, totals

- [ ] **CART-01** — Guest cart — `v1.0`
- [ ] **CART-02** — Customer cart and merge on login — `v1.0`
- [ ] **CART-03** — Add, update, remove line items (including configurable options) — `v1.0`
- [ ] **CART-04** — Apply and remove coupon — `v1.0`
- [ ] **CART-05** — Billing and shipping addresses on quote — `v1.0`
- [ ] **CART-06** — Totals collector pipeline: subtotal, discount, shipping, tax, grand total — `v1.0`
- [ ] **CART-07** — Extensible totals pipeline (plugins and collectors) — `v1.0`
- [ ] **CART-08** — Cart validation (stock, price, rule changes) — `v1.0`
- [ ] **CART-09** — Shipping and payment method selection on quote — `v1.0`
- [ ] **CART-10** — Checkout orchestration to order-ready state — `v1.0`
- [ ] **CART-11** — Multi-address checkout — `later`
- [ ] **CART-12** — Saved carts — `later`

---

## Shipping

- [ ] **SHP-01** — Flat rate — `v1.0`
- [ ] **SHP-02** — Table rate — `v1.0`
- [ ] **SHP-03** — Free shipping method — `v1.0`
- [ ] **SHP-04** — One carrier adapter (vendor TBD) — `v1.0`
- [ ] **SHP-05** — Availability rules by country and cart — `v1.0`
- [ ] **SHP-06** — Rates from replicated admin config — `v1.0`
- [ ] **SHP-07** — Additional carrier adapters — `later`

---

## Payment

- [ ] **PAY-01** — Payment method configuration replicated from Mage-OS admin — `v1.0`
- [ ] **PAY-02** — Cash on delivery — `v1.0`
- [ ] **PAY-03** — Payment adapter interface — `v1.0`
- [ ] **PAY-04** — First payment gateway adapter (vendor TBD) — `v1.0`
- [ ] **PAY-05** — Second payment gateway adapter (optional, vendor TBD) — `v1.0`
- [ ] **PAY-06** — Authorize and capture — `v1.0`
- [ ] **PAY-07** — Payment webhooks and idempotency — `v1.0`
- [ ] **PAY-08** — Hosted payment page or tokenization; no primary account number storage — `v1.0`
- [ ] **PAY-09** — Stored payment methods and additional gateways — `later`

---

## Customers

- [ ] **CUS-01** — Registration, login, password reset — `v1.0`
- [ ] **CUS-02** — Profile and address book — `v1.0`
- [ ] **CUS-03** — Customer groups (replica from Mage-OS) — `v1.0`
- [ ] **CUS-04** — Customer accounts created in NestJS synced to Mage-OS — `v1.0`
- [ ] **CUS-05** — Guest checkout without account — `v1.0`
- [ ] **CUS-06** — Guest-to-account conversion — `v1.0`
- [ ] **CUS-07** — Social login — `later`
- [ ] **CUS-08** — Newsletter and communication preferences — `later`

---

## Orders and fulfilment

- [ ] **ORD-01** — Place order from checkout (NestJS authoritative) — `v1.0`
- [ ] **ORD-02** — Per-store order increment IDs — `v1.0`
- [ ] **ORD-03** — Order state machine: pending, processing, complete, canceled — `v1.0`
- [ ] **ORD-04** — Payment capture on order — `v1.0`
- [ ] **ORD-05** — Cancel order — `v1.0`
- [ ] **ORD-06** — Basic refund (scope vs full credit memo parity TBD) — `v1.0`
- [ ] **ORD-07** — Checkout and order sagas with compensation — `v1.0`
- [ ] **ORD-08** — Commit stock reservations on place order — `v1.0`
- [ ] **ORD-09** — Order synced to Mage-OS after placement — `v1.0`
- [ ] **ORD-10** — Invoice, shipment, tracking from Mage-OS synced to Orders tile — `v1.0`
- [ ] **ORD-11** — Order history APIs — `v1.0`
- [ ] **ORD-12** — Partial refunds, RMA, reorder — `later`
- [ ] **ORD-13** — Full Mage-OS credit memo parity — `later`

---

## Notifications

- [ ] **NTF-01** — Order confirmation and status emails — `v1.0`
- [ ] **NTF-02** — Account emails (welcome, password reset) — `v1.0`
- [ ] **NTF-03** — Email templates per store view — `v1.0`
- [ ] **NTF-04** — Webhook notifications for integrators — `v1.0`
- [ ] **NTF-05** — SMS and push channels — `later`

---

## Jobs and background processing

- [ ] **JOB-01** — Scheduled reindex (search) — `v1.0`
- [ ] **JOB-02** — Scheduled repricing — `v1.0`
- [ ] **JOB-03** — Scheduled sync reconciliation — `v1.0`
- [ ] **JOB-04** — Abandoned cart handling — `v1.0`
- [ ] **JOB-05** — Cache warmup — `v1.0`
- [ ] **JOB-06** — Distributed locks and job run history — `v1.0`

---

## Auth (storefront and integrators)

- [ ] **AUT-01** — API keys for API consumers — `v1.0`
- [ ] **AUT-02** — JWT sessions for customers — `v1.0`
- [ ] **AUT-03** — Service-to-service tokens — `v1.0`
- [ ] **AUT-04** — Rate limiting at gateway — `v1.0`

---

## Tessaro Connector and Sync (integration capabilities)

- [ ] **SYN-01** — Bulk export commands per synced entity type, batched and resumable — `v1.0`
- [ ] **SYN-02** — Change event publisher on admin save and delete — `v1.0`
- [ ] **SYN-03** — HMAC-signed, versioned outbound events — `v1.0`
- [ ] **SYN-04** — Inbound: orders, customers, stock movements, coupon usage — `v1.0`
- [ ] **SYN-05** — Fulfilment events publisher (invoice, shipment, tracking, cancel) — `v1.0`
- [ ] **SYN-06** — Sync service entity mappers and versioned upserts — `v1.0`
- [ ] **SYN-07** — Sync status and error log in Mage-OS admin (read-only) — `v1.0`

---

## Explicitly out of scope or deferred features

- [ ] **NEV-01** — Custom Tessaro merchant admin UI — `never`
- [ ] **NEV-02** — Bundled Tessaro storefront theme or SPA — `later`
- [ ] **NEV-03** — Store credit — `later`
- [ ] **NEV-04** — Reward points — `later`
- [ ] **NEV-05** — B2B (company accounts, shared catalogs, negotiable quotes) — `later`
- [ ] **NEV-06** — Wishlist — `later`
- [ ] **NEV-07** — Product compare list — `later`
- [ ] **NEV-08** — Gift registry — `later`

---

## Mage-OS Minimal 4.2.0 coverage (Phase 0 verification)

Use these when validating minimal edition + Composer add-ons against every `v1.0` item above.

- [ ] **MSI-01** — Core minimal edition includes catalog, sales, tax, CMS, checkout APIs, catalog and cart price rules — `v1.0`
- [ ] **MSI-02** — `mage-os/module-catalog-inventory` installed for merchant stock admin — `v1.0`
- [ ] **MSI-03** — `mage-os/module-offline-shipping` installed for flat, table, free shipping config — `v1.0`
- [ ] **MSI-04** — `mage-os/module-offline-payments` installed for cash on delivery config — `v1.0`
- [ ] **MSI-05** — `mage-os/module-two-factor-auth` installed for admin login — `v1.0`
- [ ] **MSI-06** — Experimental minimal edition risk accepted, or fallback to `mage-os/project-community-edition` documented — `v1.0`
- [ ] **MSI-07** — `mage-os/module-amqp` only if connector publishes via Mage-OS to RabbitMQ — `later`
- [ ] **MSI-08** — `mage-os/inventory-metapackage` only when MSI is in scope — `later`

---

## Working assumptions (confirm in Phase 0)

- [ ] **ASM-01** — Orders and customers: created in NestJS, copied to Mage-OS; fulfilment owned by Mage-OS — `v1.0`
- [ ] **ASM-02** — Product types for v1.0: simple and configurable only — `v1.0`
- [ ] **ASM-03** — Shipping: flat, table, free, one carrier; payment: one or two gateways plus COD — `v1.0`
- [ ] **ASM-04** — Cutover: per store or by traffic percentage, not big-bang only — `v1.0`

---

## Open decisions (resolve before locking parity matrix)

| ID | Decision | Blocks |
|----|----------|--------|
| DEC-01 | Custom options on simple products: `v1.0` vs `later` | Catalog + cart parity |
| DEC-02 | Launch tax jurisdictions (TAX-07) | Tax parity scenarios |
| DEC-03 | Payment gateway vendor(s) (PAY-04, PAY-05) | Payment + checkout tests |
| DEC-04 | Carrier adapter vendor (SHP-04) | Shipping parity |
| DEC-05 | Depth of refund / credit memo parity (ORD-06 vs ORD-13) | Orders + admin workflow |

- [ ] **DEC-01** — Resolved and inventory tags updated
- [ ] **DEC-02** — Resolved and inventory tags updated
- [ ] **DEC-03** — Resolved and inventory tags updated
- [ ] **DEC-04** — Resolved and inventory tags updated
- [ ] **DEC-05** — Resolved and inventory tags updated

---

## Sign-off (Phase 0 exit)

- [ ] **SIGN-01** — Porting inventory reviewed; all `v1.0` items realistic for timeline
- [ ] **SIGN-02** — Ownership matrix in development plan aligned with this list
- [ ] **SIGN-03** — Every `v1.0` item verified against Mage-OS Minimal 4.2.0 + listed modules (or CE fallback recorded)