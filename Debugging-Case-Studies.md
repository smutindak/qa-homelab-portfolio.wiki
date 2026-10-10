# Debugging Case Studies

These are root-cause investigations from financial trading software I designed and built independently. They're included here because they demonstrate the same rigor I bring to professional QA work: don't trust the first plausible explanation, verify against the real system, and fix the actual cause rather than the symptom.

## Case 1: Equity Miscalculation on First Live Trade

**Symptom:** The very first live trade showed an account equity drop of roughly 5.4% that looked like a real loss.

**Investigation:** Traced the equity calculation (`balance + unrealized P&L`) and found it was double-counting the position's stake. The broker had already deducted the stake from the account balance when the position opened, and the unrealized P&L field only reflected the position's change in value from that point — not its full value. Adding the two together double-subtracted the stake.

**Fix:** Introduced a dedicated `current_value` field sourced directly from the broker's live bid price, and verified the corrected figure against the real account mid-position.

**Why it mattered:** this figure fed both the system's circuit breaker and its position-sizing logic, so an inaccurate equity value was a safety issue, not a cosmetic one. After confirming the root cause, I proactively checked a second, independently-built sister project and found — and fixed — the same latent bug there before it could cause a real incident.

## Case 2: Live Re-Entry Into a Losing Level

**Symptom:** Two real losing trades within 8 minutes of each other during the first hour of live trading.

**Investigation:** Root-caused to a timing gap between a broker-side stop-out firing mid-bar and the strategy's closed-bar signal, which hadn't yet updated — so the system re-opened a position into a price level the market had just proven it could hit.

**Fix:** Added an explicit re-entry guard at the execution engine layer rather than inside the strategy logic itself, so the protection applies regardless of which strategy is running — tracking the expected trade direction and blocking contradictory re-entries.

**Why it mattered:** a deliberate architectural choice — fixing at the layer that gives the broadest protection — rather than patching only the one strategy that happened to trigger it. The same fix was proactively ported to a sister project before it could recur there.

## Case 3: Shared-Account Position Ownership Bug

**Symptom:** Found proactively during a routine status check, not from an incident report.

**Investigation:** Two independently-built trading engines shared a single trading account. Each engine assumed any open position in the symbol it traded was its own — a safe assumption until a second engine entered the picture. One engine came close to closing a position that belonged to the other.

**Fix:** Added explicit position-ownership tracking per engine, and removed the invalid assumption that only one position could ever exist for a given symbol.

**Why it mattered:** caught before it caused real financial impact, purely through a habit of auditing system state rather than waiting for something to break.

## Case 4: A Suspiciously Good Backtest Result

**Symptom:** A strategy validation run reported an implausible return figure in the millions of percent.

**Investigation:** Root-caused to the backtesting engine closing a position when a stop or target level was hit, while the strategy's own signal state didn't reset — causing the next bar to interpret the stale signal as a new entry and re-open a position that should have stayed closed. The effect compounded across the full backtest.

**Fix:** Mirrored the backtester's own same-bar exit check inside the strategy logic so signal state and execution state can't drift apart.

**Why it mattered:** treated an unbelievably good number as a bug report, not a result to celebrate — the same instinct that catches real defects in production QA work.
