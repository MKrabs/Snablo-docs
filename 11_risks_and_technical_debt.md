# 11. Risks and Technical Debt

**Status:** Draft  
**Last reviewed:** 2025-12-28

This section summarizes the key Phase 1 risks we actively monitor, plus conscious postponements.

## 11.1 Key risks (Phase 1)
For the pilot, a risk is only “top tier” if it can realistically **kill adoption or operator willingness** within weeks.

| Risk (top tier)                                    | What could happen (human view)                                                                                                         | Why it matters                                                                           | Lean mitigation (Phase 1)                                                                                                                       | Trigger / signal                                                                  |
|----------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| **Trust collapse (drift / fraud / "no one pays")** | People don’t pay consistently (forgetting or intentional). The system becomes “make-believe accounting” like before.                   | This directly repeats the failure mode that killed the previous snack corner.            | Keep flow low-friction; confirmation + undo; make “log forgot purchase” easy; weekly cash counts; accept pilot drift tolerance and watch trend. | Drift trending worse; >10% rolling 30d; repeated mismatch.                        |
| **Operator burnout (Admin burden)**                | Running the corner becomes work again: mapping, restocking, cash counts, disputes. The operator stops doing it and the shelf dies.     | If the operator stops, the product stops being real.                                     | Keep admin flows minimal and fast; make reconciliation opinionated; avoid “community drama” features; keep one cash box per location.           | Missed cash counts; restock SLA missed; complaints that “it takes too long”.      |
| **Shelf moment failure (NFC/confirm unreliable)**  | At the shelf, the app is slow/broken: tag doesn’t open, confirmation fails, login friction. People stop using it because it’s awkward. | This is where adoption is won or lost. If the shelf moment is bad, nothing else matters. | Stable entry URLs; web fallback; paper QR; keep session assumptions clear; measure NFC→confirm latency and failures.                            | Tag error reports; entry URL failures; confirmation failures; P95 latency spikes. |

## 11.1.1 Watchlist (real but secondary in Phase 1)
These matter, but they are not expected to kill the pilot by themselves:
- **PocketBase <1.0 change risk** (manage by version pinning).
- **Platform parity surface area** (manage by testing core flows on iOS/Android/Web).
- **Permission misconfiguration** (manage by a small pre-pilot permission smoke test).
- **Reconciliation concept confusion** (manage by wording + UI clarity).

## 11.2 Gaps / pending decisions
Escalation ladder if drift exceeds tolerance (Phase 1 default):
- First occurrence (>10%): add a **friendly reminder** near the shelf and in the app.
- Repeated occurrences: review pricing/flows + simplify top-up/refund recording.
- Still trending bad: revisit policy (potentially tighten negative floor or require top-up before buy) — explicitly a product decision.

(We intentionally keep this non-punitive in the pilot.)

## 11.3 Technical debt / conscious postponements (Phase 1)
The following items are intentionally not solved yet because they add complexity beyond the pilot value:
- Provider integrations (digital top-up APIs) — still record-only.
- Offline queue/sync — Phase 1 is fail-fast.
- Automated restocking and external integrations (Teams, etc.).
- Advanced audit exports / accounting exports.
- Multi-node scaling (SQLite/PocketBase single-node for pilot).

## References
- `02_architecture_constraints.md`
- `09_architecture_decisions.md`
