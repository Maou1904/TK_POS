# Tingkum architecture

The December 4, 2026 refactor extends the existing transfer/electricity layers
across the shop. Features retain their HTTP endpoints, permissions, database
transactions, money units and screen layouts. This refactor is committed locally;
it has not been pushed or deployed. The December 2 voice release remains the
production baseline documented in `RENDER-NEON.md`.

## Backend

```text
index.js                 process startup, initialization and listening
  app.js                 explicit dependency composition and route registration
    controller           HTTP input/output and permission middleware
      service            workflows, validation, audit and transaction coordination
        domain           pure rules, calculations and record projection
        repository       SQL and persistence
          PostgreSQL
```

`createApp({ pool })` constructs an application without opening a port or issuing
database queries. It returns `{ app, initialize }`; the entry point initializes
the existing schema and starts the server. Repositories receive the pool
explicitly. Services receive repositories and the shared operations they use.

Feature directories under `tk_backend/modules/`:

| Module | Responsibility |
| --- | --- |
| `auth` | Login, sessions, passwords, accounts, roles and staff records. |
| `sessions` | Daily shop sessions, opening, closing and reopening. |
| `inventory` | Products, registration approvals, stock adjustments, movements and audit. |
| `pos` | Carts, barcode scans, voice cart batches, checkout and receipt requests. |
| `sales` | Sale history, cancellation and receipt status. |
| `lottery` | Tickets, carts, checkout, owner cash approval and draw reset. |
| `gas` | Brand-specific full/empty stock, deliveries, returns, fees and cancellation. |
| `topups` | Mobile top-up orders and payment/completion tracking. |
| `transfers` | Transfer/electricity principal, fees, rounding, retries and cancellation. |
| `closing` | Closing summaries and owner checks. |
| `analytics` | Daily/monthly/yearly sales queries and aggregations. |
| `settings` | Shared store defaults. |
| `purchasing` | Purchase orders, partial receipts, stock intake and retries. |
| `warehouse` | Warehouse stock and movements. |
| `stockDocuments` | Waste and stock-count documents. |
| `reports` | Monthly reconciliation reports and review records. |
| `voice` | Interpretation schemas, local model and signed worker relay. |
| `shared` | Rules reused by store operations. |

`core/` holds application results, the HTTP result adapter, constants, logging
and validation. `database/` owns pool configuration, existing bootstrap SQL,
transactions, health queries and validated patch columns. Schema extraction adds
no new migration.

Controllers translate application results into the existing 200/201/202 and
error responses through `core/http.js`. Services accept plain input objects,
rather than Express request/response objects. Repositories own SQL; dynamic
updates use validated column descriptors instead of SQL strings in services.

Financial writes, stock changes, closing invalidation and audit entries retain
their original transaction boundaries. Pass the current transaction client to
shared operations so related writes commit or roll back together. Transfers and
electricity still use integer satang; other existing amount contracts are
preserved. Do not reinterpret a stored amount during maintenance.

`store-operations.js`, `lottery-stock-reset.js`, `modules/pos/pos-voice-cart.js`
and the root voice modules remain compatibility/composition entry points.
Worker scripts and existing callers retain their paths. Put new behavior in the
owning module instead of expanding these adapters.

## Frontend

```text
App.tsx                  shell and global panels
  app/ShopPage.tsx        page selection and feature composition
  app/useShopApplication.ts
                         explicit state/action/effect wiring between features
    features/<feature>/  state, actions, synchronization, views and rules
      *.api.ts           HTTP transport
      *.domain.ts        pure rules and projections
    shared/              common contracts and reusable utilities
```

`App.tsx` contains layout rather than shop workflows. The application hook still
has substantial explicit wiring because features share authentication, daily
sessions, staff, inventory, receipts and closing state. It performs no HTTP
requests and renders no JSX. `useShopState` composes feature-owned state hooks.
This extraction improves ownership rather than claiming fewer total source lines.

Features cover application/navigation, auth, staff, POS, inventory, gas, lottery,
top-ups, sales, analytics, closing, transfers/electricity, purchasing, warehouse,
stock documents, settings, reports and voice input.

| File kind | Responsibility |
| --- | --- |
| `*Page.tsx`, other views | Render controls and invoke supplied callbacks. |
| `view.types.ts` | Feature-owned view inputs, independent of the composition hook's inferred return type. |
| `use*State.ts` | Feature state and refs. |
| `*.actions.ts`, feature hooks | Workflows, submission, notices and coordination. |
| `*.effects.ts` | Named synchronization/lifecycle hooks, cleanup and explicit dependencies. |
| `*.selectors.ts` | Derived display state and filtered collections. |
| `*.domain.ts` | Pure calculations, normalization and validation. |
| `*.api.ts` | Endpoints, HTTP calls and transport configuration. |

Existing component paths remain for transfers, purchasing, warehouse, stock
documents, settings and reports; their hooks, APIs and types live under the owning
features. Monthly review has its own component and hook. Eleven unreachable
legacy components were removed after checking imports from the application entry
point and test scripts.

`src/storeOperations.ts` re-exports moved contracts/utilities for existing
consumers. Common money, dates, errors, downloads, operation IDs and read loading
state live under `shared/`. All HTTP calls, including generic operation reads,
go through API modules. Refresh actions and synchronization hooks reuse fetch
functions instead of defining the same request twice.

## Maintenance and verification

The December 12 idle-cost changes add an authenticated, in-process SSE
invalidation hub in `modules/sync` and shared visibility/activity-aware refresh
in `src/shared/shopPolling.ts`. Routine `/health` probes no longer query the
database. Session reads retain row locks inside financial transactions while
avoiding timestamp-only writes. See [NEON-COSTS.md](NEON-COSTS.md) for behavior,
fallbacks and local verification; these changes are not deployed.

Place a change in the owning feature and layer. Keep domain rules independent
of React, HTTP and database I/O. Put persistence in repositories and transport in
API clients/controllers. For financial workflows verify successful writes,
rejected writes, retries and rollback, including related audit/stock/closing work.

From `tk_backend`:

```powershell
npm.cmd run lint
npm.cmd test
npm.cmd run test:integration
node scripts/test-gas-voice-worker-local.cjs
```

Unit/architecture tests guard layer boundaries, application construction without
I/O and the 71 original core routes/methods/owner checks. Integration tests cover
password/session rules, gas stock/delivery/return/cancellation, lottery approval
and draw resets, transfer/electricity rounding and rollback, analytics time
boundaries, POS voice batch atomicity, purchases/receipts, warehouse limits,
stock counts, registration approvals, reports and POS checkout/cancellation.

Database suites refuse remote hosts and create/drop disposable local PostgreSQL
databases. The worker suite requires the local model and uses an ephemeral local
relay and keys without sending production requests.

From `tk_frontend`:

```powershell
npm.cmd run format:check
npm.cmd run lint
npm.cmd test
npm.cmd run build
```

Architecture tests reject HTTP outside API modules, feature imports of the
application composition hook and React/UI imports in domain calculations.
Prettier standardizes TypeScript/TSX formatting.

For browser checks start a built preview in a separate terminal:

```powershell
npm.cmd run preview -- --host 127.0.0.1 --port 5187 --strictPort
```

Then run `npm.cmd run test:browser`. Set `BROWSER_TEST_URL` for another preview URL
and `PLAYWRIGHT_MODULE` to the host runtime's Playwright `index.mjs` if Playwright
is not locally installed. Chrome must be available. The runner covers retail/gas
voice, the iPad dashboard, lottery and camera scanning. Shop APIs and speech/camera
input are mocked; these checks do not write live sales or establish real device
accuracy. Stop only the test preview afterward; keep the shop's AI worker running.

The build still reports the existing large-bundle warning. Bundle optimization
and production/device validation are separate from this architecture extraction.
