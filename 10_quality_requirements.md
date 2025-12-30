# 10. Quality Requirements

**Status:** Draft  
**Last reviewed:** 2025-12-28

## Quality tree
Pilot priority (highest first):
1. **Low friction / speed** (NFC → confirm must feel instant).
2. **Auditability & reconciliation support** (expected vs counted must be explainable).
3. **Reliability** for the core loop (tap works, confirm works, ledger records).
4. **Maintainability / low ops overhead** (restock + counts are quick).
5. **Security & least privilege** (role boundaries are enforced).

## Quality scenarios (measurable)
### Shelf moment reliability (adoption-critical)
- **NFC-to-confirm success rate:** ≥ **99%** successful confirmations per week (excluding explicit user cancel/undo).
- **NFC-to-confirm latency:** P50 < **2–5s** and P95 reported.

### Trust / financial integrity (prevent “make-believe accounting”)
- **Computability:** system can compute **Expected Cash** (per location cash box) and **Expected Inventory Value** from the ledger and inventory records at any time.
- **Drift tolerance:** unexplained drift ≤ **10%** (rolling 30-day window) as defined in `01_introduction_and_goals.md`.
  - Drift is the mismatch between expected vs observed **money/cash/inventory** over the window.
- **Cash movement verifiability:** at the next weekly cash count, mismatches in cash are classified relative to **weekly revenue**:
  - **< 5%** → good
  - **5%–10%** → warn
  - **> 10%** → bad

  Notes:
  - Expected cash is derived from recorded cash movements (e.g., cash top-ups, logged cash snack payments, cash refunds).
  - Paying cash without the app is allowed (trust-first); reconciliation catches mismatches via cash + stock counts.

### Operator usability (prevent burnout)
- **Cash count workflow:** weekly cash count entry is supported and stored.
- **Restock workflow:** supports recording restock events tied to a location.
- **Role-enabled operations:** Admins can perform their required location tasks on iOS/Android/Web without manual backend intervention.

### Authorization (trust boundary)
- Admin actions are scoped to assigned location(s).
- Permission rules must be enforced consistently across iOS, Android, and Web clients (no client-specific bypass).

## Notes
- Drift tolerance and activation KPI are pilot-defined in `01_introduction_and_goals.md`.

## References
- `01_introduction_and_goals.md`
- `02_architecture_constraints.md`
- `09_architecture_decisions.md`
