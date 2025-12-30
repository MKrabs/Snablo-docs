# 9. Architecture Decisions

**Status:** Draft  
**Last reviewed:** 2025-12-28

This document records architecture-significant decisions and the project’s open questions.

## Open questions (single authoritative list)
### Pilot reality
- Location count in Phase 1: **single location** (confirmed).

Phase 1 sizing assumption (for UX + operations, not a success metric):
- Invited colleagues: ~**10–30**.
- Expected weekly active users: ~**5–15**.
- We will replace these assumptions with measured values after Week 2.

Historical baseline note:
- The pre-project snack corner did not have reliable user tracking; historical counts are **unknown**.

Current “as-is” process (baseline before this project):
- One colleague (“Pablo”) operated the snack corner end-to-end (buying, restocking, cash checks).
- Mixed payments: **cash + a private PayPal** (pre-project).
- Tracking was not per-person; only coarse **manual Excel summaries** (spent on restock, cash box amount, estimated missing snacks) done tediously.
- Price model: flat **1€ per snack**, rarely/never changed.
- Main failure mode: **forgetfulness + shrinkage** and operator burden (eventually the operator gave up).

Baseline volume / cadence (pre-project, approximate):
- Number of colleagues using the corner: **unknown**.
- Weekly snack volume / revenue: **unknown**.
- Restock cadence: **irregular**, triggered by manual "check if stock is low".
- Cash counting cadence: performed **whenever restocking** (not weekly);
  - at that point Pablo also did manual calculations of buying cost (from emails/receipts).
- Typical mismatch observed at restock-time counts: roughly **10–30 EUR** (from recollection).
- Long-term outcome: roughly **near-neutral / slightly positive** overall (about **+50 EUR over ~1 year**).

### KPIs
- Activation KPI (Phase 1): **≥ 3 unique colleagues** (non-dev) complete **≥ 1 transaction each** within **14 days** (confirmed).

### Confirmed pilot rules (summary)
The detailed, presentation-grade decisions are recorded below as ADRs.

- Payment methods (Phase 1): **Cash, PayPal, Wero**.
- Payment integration depth: **record-only**.
- Negative balance floor: **-5 EUR**.
- Settlement event: **weekly cash count** (per location).

## Decision topics (not yet decided)
(Empty for now — this section is intentionally kept only for real open items.)

## Decisions (ADR-style)

### ADR-001: Client platforms and platform parity
- **Status:** Accepted (Phase 1)
- **Context:** NFC deep-link is the primary entry. We still need a reliable fallback that supports the full workflow.
- **Decision:** Snablo has three first-class clients: **iOS app**, **Android app** (Kotlin Multiplatform), and a **web app**. **All actions exist on all clients**; access is controlled only by roles/permissions and must be enforced server-side.
- **Consequences:** Feature testing must cover all three clients; we must not implement “web-only shortcuts”.

### ADR-002: Phase 1 tech stack
- **Status:** Accepted (Phase 1)
- **Context:** We need a low-ops, self-hostable stack with fast iteration.
- **Decision:** **Kotlin Multiplatform** clients; backend + storage via **PocketBase (Go + SQLite)**; deployment via **private Docker** with persisted `pb_data` volume and versioned `pb_migrations`.
- **Consequences:** PocketBase version must be pinned (<1.0); SQLite implies single-node write model for pilot.

### ADR-003: Ledger, settlement, and correction model
- **Status:** Accepted (Phase 1)
- **Context:** Trust-first day-to-day usage still requires auditability and reconciliation.
- **Decision:** Use an append-only ledger. **Settlement** happens at the **weekly cash count** per location. After settlement, entries are not edited/deleted; corrections are **compensating entries**.
- **Consequences:** All money-affecting state is derived from the ledger; UI must support explicit correction flows.

### ADR-004: Cash box per location and expected cash
- **Status:** Accepted (Phase 1)
- **Context:** Physical cash exists in a real container; reconciliation needs a clear boundary.
- **Decision:** Exactly **one cash box per location**. Expected cash for a location is computed from **cash-affecting ledger entries only**.
- **Consequences:** Cash movements require LocationID; digital movements never affect expected cash.

### ADR-005: Top-ups, cash snack payments, and refunds model
- **Status:** Accepted (Phase 1)
- **Context:** We support cash and digital payment methods, but do not integrate provider APIs.
- **Decision:**
  - **Global balance:** each user has one global Snablo balance. Digital purchases spend this balance.
  - **Cash top-ups:** user deposits cash into a specific location’s cash box; the user’s global balance increases. Location attribution is required for reconciliation.
  - **Digital top-ups (PayPal/Wero):** recorded in Snablo (record-only); user’s global balance increases; optional location tag allowed for analytics.
  - **Cash snack payments:** users may pay cash without the app (trust-first). Optionally, users can log cash snack payments in-app (recommended); these are location-scoped to support expected-cash reconciliation.
  - Refunds (money only): users cannot “refund an item”; refunds always remove money from the user’s balance.
    - Cash refunds: performed in person by an Admin for the relevant location; must be location-scoped (cash box attribution). Recorded as a new ledger entry (compensating entry).
    - Digital refunds: performed by an Admin outside Snablo and recorded (record-only) so balance matches reality.
- **Consequences:** Reconciliation uses location-scoped cash movements + stock counts to compute drift; provider integrations remain out of scope.

### ADR-006: Pricing model
- **Status:** Accepted (Phase 1)
- **Context:** Prices may differ per location.
- **Decision:** Pricing is **location-based**. Admins set location prices for catalog items/slots. Each purchase snapshots the effective price at purchase time.
- **Consequences:** Reporting and UI must show effective price; price changes must not affect historical buys.

### ADR-007: NFC entry and fallback
- **Status:** Accepted (Phase 1)
- **Context:** NFC tags must stay valid even if app routes or shelf mapping changes.
- **Decision:** NFC tags encode stable HTTPS token URLs (`/t/<token>`). Token resolves to current destination; page attempts app deep-link, otherwise uses web fallback. Paper fallback exists (QR + printed website link).
- **Consequences:** Requires a stable redirector domain; redirector failures are a primary monitoring signal.

## References
- `02_architecture_constraints.md`
- `03_context_and_scope.md`
- `04_solution_strategy.md`
- `08_crosscutting_concepts.md`
