# Tingkum architecture

The transfer and electricity payment feature has explicit layers. Both service
types use the same module and retain their existing HTTP endpoints, request and
response shapes, integer-satang money values and user interface. Other features
still use their existing structure and can be moved incrementally.

This extraction was initially committed locally for the incremental architecture
migration, with deployment deferred at the owner's request. On December 2, 2026,
the owner authorized deployment of retail voice orders; the queued transfer and
electricity refactors were retested and deployed in the same release. See
`RENDER-NEON.md` for the deployed commits and verification.

## Backend

```mermaid
flowchart LR
  HTTP[Express routes and controllers] --> Service[Transfer service]
  Service --> Domain[Pure payment rules]
  Service --> Repository[Transfer repository]
  Repository --> DB[(PostgreSQL)]
```

Files under `tk_backend/modules/transfers/`:

| File | Responsibility |
| --- | --- |
| `transfer.controller.js` | Register owner-protected routes, translate HTTP input/output and errors. |
| `transfer.service.js` | Coordinate list, create, cancellation and legacy fee-setting use cases; enforce idempotency and audit/closing work. No Express or SQL. |
| `transfer.domain.js` | Pure validation, rounding constraints, retry matching and public record projection. No network or database imports. |
| `transfer.repository.js` | SQL, row mapping, existing schema initialization and transaction boundaries. Adapt shared open-session and audit functions within the same database transaction. |

`tk_backend/store-operations.js` composes the feature's dependencies and retains
compatibility exports for the closing/dashboard callers in `index.js`. Its
monthly report reads transfer records through the repository. Shared store
settings (including gas and topup) remain in `store-operations.js`; the legacy
`PUT /api/transfer-settings` endpoint belongs to the transfer module.

Create and cancellation each keep their record, closing-check invalidation and
audit entry in one transaction. Database constraints, historical records,
permissions, cancellation behavior and safe retry IDs are unchanged. The
extraction adds no schema migration.

## Frontend

```mermaid
flowchart LR
  View[TransferPage] --> Hook[useTransferPage]
  Hook --> Amounts[Pure amount rules]
  Hook --> API[Transfer API client]
  API --> Backend[Express API]
```

| Location | Responsibility |
| --- | --- |
| `tk_frontend/src/components/TransferPage.tsx` | Render the existing transfer/electricity UI and connect controls to the hook. No HTTP calls. |
| `tk_frontend/src/features/transfers/useTransferPage.ts` | Manage draft/review state, keypad interaction, loading, submission, retry ID and completion feedback. |
| `tk_frontend/src/features/transfers/transfer.amounts.ts` | Pure integer-satang amount calculation and payment payload preparation. No React or HTTP imports. |
| `tk_frontend/src/features/transfers/transfer.api.ts` | Build endpoint URLs and perform list/create/cancel HTTP calls. |
| `tk_frontend/src/features/transfers/transfer.types.ts` | Shared frontend feature contracts. |
| `tk_frontend/src/shared/money.ts` | Money formatting and parsing, shared with existing screens. |

`src/storeOperations.ts` re-exports the moved money helpers and transfer types so
existing consumers continue to work. It remains a compatibility entry point,
not the place to add new transfer use cases or amount rules.

For future changes: put money rules in the domain/amounts files, workflows in
the service/hook, transport changes in the controller/API client, and SQL in the
repository. Preserve transaction boundaries when adding financial side effects.

## Verification

From `tk_backend`:

```powershell
node scripts/test-electricity-payments.cjs
node scripts/test-dashboard-transfers.cjs
```

These tests create and remove their own random local PostgreSQL databases. They
refuse non-local database hosts.

From `tk_frontend`:

```powershell
npm.cmd run build
npm.cmd run lint
node --experimental-strip-types --test src/features/transfers/transfer.amounts.test.mjs src/analytics.test.mjs src/gasVoice.test.mjs src/lotteryStock.test.mjs
```

Run the existing mocked `scripts/test-lottery-browser.mjs` and
`scripts/test-dashboard-ipad.mjs` against a local preview to verify the existing
UI, collection, rounding, retries, settings, completion sound and change. Set
`LOTTERY_TEST_URL` to the preview URL and `PLAYWRIGHT_MODULE` when Playwright is
provided by the host runtime. These tests intercept shop APIs rather than writing
live sales. Stop the preview after verification; keep the shop's gas AI worker.
