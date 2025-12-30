# 2. Architecture Constraints

**Status:** Draft  
**Last reviewed:** 2025-12-27

This section lists constraints that significantly influence the architecture.
If something is not final yet, we mark it explicitly as **[TBD]** and track it in `09_architecture_decisions.md`.

## 2.1 Technical constraints
- **Clients:** native apps for **iOS + Android** (Kotlin Multiplatform) plus a **full-feature web app**.
- **Platform parity:** **all actions must be possible on all clients** (iOS/Android/Web); access is controlled **only** via roles/permissions.
- **NFC tags are the primary entry point**: tags encode a **stable HTTPS URL** that resolves to the correct item/slot and attempts an **app deep-link** when available, with **web fallback**.
- **Confirmation is mandatory**: 100% of purchases go through a confirmation page (safety net).
- **Undo window**: immediate Undo is part of the concept (~10 seconds).
- **Ledger-backed design**: balances and expected cash/inventory values must be computable from an append-only transaction log.
- **Historical price integrity**: purchases snapshot the **effective** price at purchase time (location override if present).

**Instrumentation constraint (pilot):** we must be able to measure NFC-to-confirmation latency (P50 and P95).

### Phase 1 tech stack (chosen)
- **Frontend:** Kotlin Multiplatform (native iOS + Android). Web app provides full parity for all roles.
- **Backend + database:** **PocketBase** (Go) with embedded **SQLite**.
- **Hosting:** private **Docker** deployment.
  - `pb_data` must be persisted via a Docker volume.
  - `pb_migrations` are versioned and deployed alongside the service.

PocketBase-specific constraints:
- PocketBase is < 1.0; we must **pin versions** and expect occasional manual migration steps.
- SQLite implies a **single-node** write model for the pilot (horizontal scaling is out of scope).

## 2.2 Organizational / pilot constraints
- **Pilot scope:** single office, **assume ~10–30 colleagues invited**.
- **Pilot duration:** ~8 weeks (flexible end date).
- **Cadence:**
    - **Cash count** is performed weekly.
    - **Reconciliation events** happen at weekly cash counts and at restock events.
- **Restock SLA:** refill any empty slot within **≤ 7 days**.

## 2.3 Product & policy constraints
- **No hard enforcement** in the pilot (no blocking/punishment); trust + reconciliation is the model.
- **Negative balance floor (Phase 1): -5 EUR** (fixed global rule; not configurable).
- **Balance model (Phase 1):** users have a **single global internal balance**; cash movements are location-scoped for reconciliation.

### Settlement / immutability policy (Phase 1)
- **Settlement event:** the **weekly cash count**.
- **Who can settle:** an **Admin** performs the cash count and thereby settles ledger entries for that location up to that timestamp.
- **Immutability rule:** after settlement, ledger entries are **not edited or deleted**.
  - Corrections happen via **compensating entries** (explicit adjustments).
- **Refund authority after settlement:** after settlement, **Admins** may issue refunds/adjustments only as **compensating entries** (never edits/deletes).

## 2.4 Conventions
- Use **[TBD]** for unclear items and keep them aligned with `09_architecture_decisions.md`.
- Prefer “**append + correct**” over edits/deletes for ledger data.

## References
- `01_introduction_and_goals.md`
- `03_context_and_scope.md`
- `04_solution_strategy.md`
- `08_crosscutting_concepts.md`
- `09_architecture_decisions.md`
