# BetUnlock Admin Dashboard — Professional Control Center Update

## Included
- Professional dark enterprise admin styling with expanded navigation, refined cards, typography, spacing and responsive layout.
- Header notification bell with live alert badge and notification panel.
- Three distinct local alert sounds:
  1. `security-threat-alarm.wav` — system/API/database integrity problem.
  2. `withdrawal-pressure-tone.wav` — non-rejected withdrawal commitments exceed successful deposits.
  3. `profit-daily-chime.wav` — daily profit report and winning-volume pressure alert.
- Alert sound ON/OFF control in the notification panel.
- Current platform profit card.
- Daily profit notification (once per local browser day when the admin dashboard loads).
- Financial strip for deposits, withdrawals, winning payouts and losing stakes.
- Winning-volume alert when winning payouts exceed losing stakes.
- Existing admin controls and backend-backed tables retained.

## Profit calculation
Current platform profit shown by this dashboard is calculated from the loaded settled bets as:

`losing stakes - winning payouts`

This is an operational dashboard metric, not an accounting statement.

## Sound note
Browsers may block automatic audio until the admin has interacted with the page. The notification panel includes an Alert Sounds ON/OFF control so the admin can enable sounds explicitly.
