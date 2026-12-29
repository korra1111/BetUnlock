# BetUnlock integrated build — handoff audit

## Integrated

- Latest `Dashboard.jsx` from the current BetUnlock frontend, including Virtuals, wallet, betting, withdrawals, account/security and support flows.
- Existing production App/Login/Register shell retained.
- Hardened backend retained for authentication, wallet, deposits, bets, settlement, withdrawals, KYC, responsible gambling and payment-provider integration.
- Virtual Sports router restored because the current frontend requires `/virtual/*`.
- Virtual Sports settlement now delegates to the same server-side settlement service as the hardened sportsbook flow.

## Static checks completed

- Python compilation: PASS.
- Retired `/betting/test-settle/{bet_id}` route/source check: PASS.
- Required financial endpoint source checks: PASS.
- Virtual router mounted: PASS.
- Virtual settlement uses authoritative settlement service: PASS.
- Latest frontend VirtualSports/AvaTrip imports resolve to packaged source files: PASS.

## Runtime checks not executed here

The execution environment does not have the project's Python dependencies installed and cannot reach the package registry. Therefore the FastAPI application could not be imported/run here. The frontend dependencies are also not installed, so `npm run build` was not executed.

A real deposit → bet → settlement → withdrawal audit additionally requires a running PostgreSQL database, valid test-mode payment-provider credentials/webhooks, a test user, and the frontend/backend running together.

## Recommended audit sequence

1. Register/login a test user.
2. Initialize a test deposit and complete provider verification/webhook flow.
3. Confirm wallet balance and transaction ledger increased exactly once.
4. Place a virtual bet and confirm stake is deducted exactly once.
5. Let the selected virtual fixture finish; confirm the bet settles server-side.
6. For a winning bet, confirm payout and corresponding wallet transaction are credited exactly once.
7. Request withdrawal to a verified bank account.
8. Confirm funds are reserved while pending, then complete the provider transfer/webhook.
9. Confirm successful withdrawal does not double-credit/refund and failed/reversed transfer refunds exactly once.
10. Repeat the critical webhook/settlement requests to verify idempotent financial outcomes.
