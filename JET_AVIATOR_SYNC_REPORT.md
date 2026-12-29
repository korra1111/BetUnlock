# Jet Aviator synchronization changes

## Verified causes

- `SynchronizedFlight.sample()` clamped rendering to the last WebSocket timestamp and rounded multiplier. Each packet advanced the ceiling, then the display stalled until the next packet. Smoothing could catch up too abruptly after a delayed packet.
- Each displayed cent called `setLocalMultiplier`, re-rendering the game, simulated-player lists, controls and audio effects. React also owned the same SVG attributes being written by the animation loop.
- The live payload builder issued two database reads per connected user. An idle 100-player snapshot measured 204 queries before the changes.
- WebSocket state/chat payloads included Python datetime objects. Unlike FastAPI HTTP responses, Starlette WebSocket `send_json` does not convert these automatically; active bets/history could therefore cause failed sends and reconnects.
- Broadcasts sent to clients sequentially. One slow connection delayed later clients. State was broadcast at up to 10 Hz, including unchanged history and public-bet lists.

## Changes

The existing FastAPI server still hosts both games. Pocket Rocket gameplay, wallet/deposit/withdrawal code and settlement formulas were not changed.

Jet Aviator now supplies a short animation ceiling computed on the server and capped at the actual crash point. The frontend uses the synchronized server clock and requestAnimationFrame between packets. It cannot extrapolate beyond the granted ceiling; on a prolonged outage it holds there until authoritative updates resume. Only a completed server round declares the crash. Hidden seeds remain hidden until completion. The animation ceiling permits bounded visual prediction, so its value is intentionally not a cash-out quote; cash-outs still settle using server time.

The renderer preserves increasing values within a round, rejects older/regressive snapshots and preserves the exact authoritative final crash value. Clock corrections and background-tab resumes have bounded visual catch-up. The multiplier, plane and path use the same sampled value. Ancillary React state updates are limited to 4 Hz, with layout synchronization preventing React commits from rewinding imperative SVG updates. Balance callbacks do not restart the socket subscription, and overlapping fallback HTTP refreshes are suppressed.

The backend batches users and bets, broadcasts at a target 4 Hz, omits unchanged common lists, encodes WebSocket dates, moves connection authentication queries off the event loop and sends to sockets concurrently with bounded waits. Jet's state and timers remain separate from Pocket Rocket's.

Additional requested UI changes: deterministic account-based colors for masked chat names, clickable reply mentions with input focus, and a compact rain icon/"Rain drop" notice that dismisses after 4.5 seconds. Its View conditions button opens eligibility details separately. Plane artwork, layout, game colors, controls and audio assets remain unchanged.

## Validation

- 28 existing/isolation backend tests passed.
- 5 additional backend tests passed: animation ceiling/crash boundaries, batched queries with 100 users, timestamp serialization, stale request monotonicity and slow-client isolation.
- 10 frontend tests passed: timestamp rendering, 60 Hz sampling from 4 Hz packets, stale/duplicate packets, network loss, fast/backward clocks, tab resume, crash finality, new-round reset and chat-tag behavior.
- Production frontend build passed (existing large-chunk advisory remains).

The load probe uses real concurrent WebSocket connections to the existing Jet router, with 100 active bets and a disposable SQLite database. It binds a temporary loopback test port and shuts down afterward. It never uses production wallets or the production database. Each measurement window is four seconds after connections authenticate.

| Concurrent players | Active broadcast queries | p95 payload build | p95 message gap | p95 event-loop lag | Combined probe CPU, one core |
| --- | --- | --- | --- | --- | --- |
| 4 | 8 | 245.95 ms | 447.64 ms | 27.97 ms | 16.7% |
| 20 | 8 | 284.58 ms | 418.77 ms | 67.55 ms | 23.7% |
| 100 | 8 | 444.29 ms | 530.39 ms | 112.8 ms | 49.8% |

All probe clients received identical authoritative round state for each server timestamp; seeds/crash results stayed hidden. Steady payloads were about 637 bytes. These are local smoke-test measurements on a shared Windows machine, including both simulated clients and server in one process. They are not sustained production capacity or physical-mobile FPS measurements. Some measured server update gaps exceeded the 250 ms target; the frontend animation is intentionally independent of that cadence and uses a bounded 750 ms server-granted window. A longer outage safely pauses visual growth rather than guessing a result.

## Updated files

Backend: `api/lucky_jet.py`, `tests/test_jet_sync.py`, `tests/jet_load_probe.py`, `tests/jet_load_results.json` under `BetUnlockbackend/app/`.

Frontend: `LuckyJet.jsx`, `synchronizedFlight.js`, `playerTags.js`, `flightPerformance.test.js`, `JetFeedback.css` under `BetUnlockfrontend/src/games/LuckyJet/`.

Run backend regression tests from `BetUnlockbackend/app/` using its venv Python and `-m unittest tests.test_game_isolation tests.test_pocketrocket tests.test_lucky_jet_chat tests.test_aviator_slots tests.test_avatrip_freebet tests.test_jet_sync`. Run the load probe using `tests/jet_load_probe.py`.

Run frontend tests with `node --test BetUnlockfrontend/src/games/LuckyJet/synchronizedFlight.test.js BetUnlockfrontend/src/games/LuckyJet/flightPerformance.test.js`, and build using `npm --prefix BetUnlockfrontend run build`.
