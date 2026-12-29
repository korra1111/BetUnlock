![alt text](image.png)# BetUnlock Admin Dashboard — Current Integrated Build

This revision adds a working admin control center to the CURRENT integrated build.

## Entry
Open `/admin` on the frontend. The backend validates the access token and requires `is_admin=true`.

## Connected sections
- Dashboard: `/admin/me`, `/admin/dashboard`, `/admin/system-status`
- Users: `/admin/users`, user status and balance adjustment
- Deposits: `/admin/deposits`
- Bets: `/admin/bets`
- Wallet & Ledger: `/admin/wallet-transactions`
- Withdrawals: `/admin/withdrawals`, plus approve/reject/complete actions
- Security & KYC: `/admin/kyc/pending`, verify/reject actions

## Verification
- Python backend: `python3 -m compileall -q backend` — PASS
- Frontend production build: NOT RUN because this environment does not contain `frontend/node_modules` and package installation was not available.

This is not a claim that the full frontend production build has passed.
