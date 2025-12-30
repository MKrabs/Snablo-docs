# 4. Solution Strategy

**Status:** Draft  
**Last reviewed:** 2025-12-26

This section summarizes the key approaches used to satisfy the main drivers: **low friction**, **trust-first operation**, and **auditability/reconciliation**.

## 4.1 Trust-first, but auditable
Snablo optimizes for a friendly, low-social-friction snack corner:
- Day-to-day interactions assume honest behavior.
- Correctness is validated via **periodic reconciliation** instead of strict enforcement.

## 4.2 Reconciled ledger + global balance as the backbone
Instead of storing just counters, Snablo uses a reconciled ledger consisting of:
1) An **append-only transaction log** (purchases, top-ups, refunds, admin adjustments).
2) A **global user balance** computed from the log (one wallet per user across locations).
3) A **per-location expected-cash tracker** to reconcile the physical cash box (**1 cash box per location**).

Key invariants:
- Purchases must **snapshot the effective price** at the time of purchase.
  - Effective price = the **location-defined price** for the selected slot/item at that moment.
- **Digital purchases spend the internal balance** (users do not pay a provider per purchase).
- **Cash movements are location-scoped** (because cash exists in a specific physical cash box).
- Cash snack payments may be **logged in-app** (optional) to improve reconciliation quality.
- Settlement happens at the weekly cash count; after settlement we correct via **compensating entries** (no silent edits).

## 4.3 Safety nets for mis-taps and mistakes
- **Mandatory confirmation** step before committing a purchase.
- **Immediate Undo window** (~10 seconds) after confirmation.
- Later corrections happen explicitly via new ledger entries (never silent changes).

## 4.4 NFC deep-link as the default entry point
- NFC tags on the shelf open the relevant item/slot confirmation directly.
- If the app isn’t available, a web fallback can be used.

## 4.5 Reconciliation as an explicit workflow
Reconciliation occurs at:
- **Weekly cash counts** (this is also the **settlement** point), and
- **Restock events**.

At each cash count we record:
- timestamp,
- counted cash,
- expected cash (computed from cash-affecting ledger entries at that location),
- drift and whether it is within tolerance.

Note:
- Drift tolerance is defined in `01_introduction_and_goals.md`.
