# 8. Crosscutting Concepts

**Status:** Draft  
**Last reviewed:** 2025-12-28

## 8.1 Identity & authentication
- Phase 1 assumes an authenticated session so an NFC tap can go straight to confirmation.
- Default login (Phase 1): **Microsoft 365 (Entra ID) SSO**.
- Additionally supported (Phase 1): **local (non-SSO) login**.

Community users (non-company users):
- A **Community user** may authenticate via local login.
- Community users **cannot self-sign up**; they must be **provisioned by an Admin**.

## 8.2 Authorization (roles & boundaries)
### Roles
- **User:** buys items, tops up balance, views personal balance/history, leaves feedback.
- **Admin:** runs location(s): stock, shelf mapping, cash counts/drift checks, reconciliation, refunds/corrections.

### Permission rules (core)
- **Platform parity:** all actions exist on all clients (iOS/Android/Web). Visibility and execution are controlled **only** through permissions.
- **Enforcement point (Phase 1):** rules are defined in PocketBase; core invariants are initially enforced in the clients (KMP/Web) and evolve towards server-side enforcement as needed.
- Admin is scoped to assigned location(s).
- User provisioning is performed via PocketBase admin tooling.

## 8.3 Domain concepts: catalog, locations, slots
- Items exist in a global catalog (name, optional description/image).
- Each location maps catalog items into slots (digital shelf layout / physical positions).
- Prices are **location-based** (an Admin sets location prices for catalog items/slots).
- The system tracks exact counts for reconciliation/operations.
- The colleague-facing UI can use simplified stock states: **EMPTY / ONE / MANY**.
  - Thresholds (Phase 1): **EMPTY = 0**, **ONE = 1**, **MANY = ≥2**.

## 8.4 Ledger invariants (auditability)
Snablo’s accounting model is built around an append-only log.

Rules:
- No silent edits: adjustments are always new entries.
- Historical price integrity: purchases snapshot the effective (location-based) price at purchase time.
- Global balance: each user has a single global balance derived from the ledger.
- Location-scoped cash movements: whenever physical cash moves, it is linked to a location cash box.

Cash-vs-digital tagging (Phase 1):
- Cash movements are always location-scoped (cash box attribution).
  - Examples: cash top-ups, logged cash snack payments, cash refunds from balance.
- Digital movements may carry an optional location tag (analytics only) but never affect expected cash.
  - Examples: digital top-ups, digital refunds.

Immutability semantics (Phase 1):
- The weekly cash count is the **settlement point** for a location.
- After settlement, ledger entries are **immutable** (no edit/delete).
- Corrections are made via **compensating entries**.

## 8.5 Reconciliation concepts
- Each location has exactly **one cash box**.
- Each location has an **expected cash** amount computed from **cash-affecting** ledger events since the last cash count.
- Cash counts record **counted cash** and compute **drift** (expected − counted).
- Reconciliation happens at weekly cash counts and restock events.

Phase 1 specifics:
- Drift tolerance: defined in `01_introduction_and_goals.md`.
- Settlement: happens at a recorded cash count/drift check for a location.

## 8.6 UX & accessibility principles (crosscutting)
- **Confirmation-first:** every purchase goes through confirmation.
- **Undo safety net:** short Undo window to recover from mis-taps.
- **Low social friction:** keep the buying flow fast and predictable.
- **No public shaming:** no activity feeds or "debtors lists" in Phase 1.
- **Private self-accountability:** users always see their own balance/history; gentle private nudges are allowed.
- **Accessible stock signals:** EMPTY / ONE / MANY should not rely on color alone (use patterns/density/opacity).

## 8.7 Security & auditing (hard facts)
- All Phase 1 usage is **authenticated** (M365 SSO by default; optional local login).
- All actions are authorized via **roles + location scoping** and must be enforced server-side.
- Ledger-relevant actions must be **auditable**: each ledger entry includes at minimum timestamp + actor (who created it).

(We intentionally do not specify concrete logging/monitoring tools here; those are deployment-specific.)

## References
- `02_architecture_constraints.md`
- `03_context_and_scope.md`
- `04_solution_strategy.md`
- `09_architecture_decisions.md`
