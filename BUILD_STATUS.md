# BetUnlock integrated production build — verification status

- Latest BetUnlock frontend merged into the hardened backend build: PASS
- Deposit, betting, settlement and withdrawal API surface retained: PASS
- Virtual Sports UI restored with `/virtual/*` backend router: PASS
- Virtual Sports settlement now delegates to the hardened settlement service: PASS
- Multi-selection virtual bets remain pending until every selection is resolvable: PASS
- Backend Python source compilation: PENDING (run below)
- Frontend Vite production build: PENDING (requires network-enabled npm install if dependencies are not cached)

## Audit scope

The integrated build is intended for the next deposit → bet → virtual settlement → withdrawal audit. The wallet and payment backend remains authoritative; the frontend does not credit deposits or winnings locally.

- Customer dashboard route preserved at `/` after login; admin control center is isolated at `/admin`.
