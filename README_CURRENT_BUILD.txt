BetUnlock current build

Folders:
- BetUnlockbackend = FastAPI/backend
- BetUnlockfrontend = React/Vite frontend

Customer dashboard: /
Admin dashboard: /admin

The customer dashboard keeps the promotional banner first, then the premium gray wallet card, then live matches. Dashboard transaction history has been removed from the home page.

Low-balance login alert: when the wallet is below NGN 100, the frontend attempts to play the existing low-balance sound once per login/session and shows a warning notification. Browser autoplay policies may prevent sound until the user interacts with the page.
