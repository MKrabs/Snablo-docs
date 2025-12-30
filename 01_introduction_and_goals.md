# 1. Introduction and Goals

**Status:** Draft  
**Last reviewed:** 2025-12-27

## 1.1 Requirements overview

### What is Snablo?
Snablo is an **office-driven snack corner** backed by **trust** and elevated by **low-friction** buying.
It connects a physical snack shelf (or fridge) to a **digital ledger** so colleagues can buy quickly and operators can reconcile later.

Key clarification (Phase 1):
- Snablo maintains a **global internal user balance** ("Snablo balance").
- Users **top up** this balance (cash or digital), and **pay digitally by spending the balance**.
- Cash payments for snacks can still happen; optionally they can be **logged in-app** for better reconciliation.

Why it exists (problem framing):
- Paying at an office snack shelf is often awkward (cash/no change / friction).
- People forget to pay.
- Inventory + cash tracking turns into spreadsheet work.

Snablo’s bet: **remove friction** and lean on **social trust**, while still being **auditable enough** to reconcile and learn.

### Pilot scope (current phase)
- **Environment:** one office pilot, **single location**, **assume ~10–30 colleagues invited**.
- **Primary user journey:** colleague taps an **NFC tag** with their phone (BYOD) → app opens → tap **Confirm**.
- **Login:** **Microsoft 365 (Entra ID) SSO** by default, with an optional **local login** fallback.
- **Operating model:** trust-first day-to-day usage; discrepancies are handled via **reconciliation**, not strict policing.

### Core product principles (pilot)
- **Trust by default:** users can record top-ups and purchases without prior approval.
- **Speed:** Quick-Buy is the default path.
- **Safety net:** every purchase goes through a **confirmation page**, plus a short **Undo** window.
- **Reconciliation over policing:** correctness comes from periodic cash counts / restock sessions.
- **Accessible visuals:** colleague-facing stock states are **EMPTY / ONE / MANY** and should not rely on red/green.
- **Low social pressure:** no public activity feeds or "who bought what" views in Phase 1.
- **Private self-accountability:** users always see their own balance/history; the app may show gentle private nudges if they go negative.

### Success metrics (pilot)
These definitions are intentionally explicit to prevent “moving goalposts” during the pilot.

#### Adoption & usage
- **Activation (pilot):** **≥ 3 unique colleagues** (who are not the developer) successfully complete **≥ 1 transaction each** within the **first 14 days**.
- **Discovered:** a colleague counts as “discovered” when they **create an account and complete their first transaction**.
- **Measurement cadence:** evaluated **weekly** (not strict), over an approximately **8 week** pilot duration (flexible end date).

#### Financial integrity (trust model)
- **Drift tolerance (pilot):** unexplained drift **≤ 10%**, measured over a **rolling 30-day window**.
  - **Operational definition (Phase 1):**
    - **Expected state** = expected money/cash/inventory derived from the ledger + inventory records.
    - **Observed state** = what we count/measure in reality (cash counts + stock counts).
    - **Drift** = mismatch between expected and observed over the window.

### Key functional capabilities (pilot)
- Fast purchase flow (NFC → open → confirm).
- A **global internal balance** per user.
- Top-ups to balance: **Cash** and **digital top-up methods** (record-only; no provider integration).
- Balance spending for digital purchases.
- Optional in-app logging for cash snack payments (still trust-first; not mandatory).
- Ledger-backed recording so reconciliation is possible.
- Admin operations: restocking events, cash counts, reconciliation reporting.

### Non-goals (pilot)
- Not framed as a community-driven “do good” initiative.
- No multi-location support (explicit future scope).
- No community-driven restocking model.
- No external integrations for now (Slack/Teams/accounting/etc.).
- No hard enforcement (no blocking/punishment); the system relies on trust + reconciliation.
- Suggestions/feedback are allowed, but kept lightweight (not a full community system).

## 1.2 Quality goals
Priority order for the pilot (can change later, but must be explicit if it does).

1. **Low friction / speed**: minimize steps and awkwardness at the shelf.
2. **Understandability**: minimal onboarding; clear UI and terminology.
3. **Auditability & reconciliation support**: immutable-ish logs + explicit corrections; clear expected vs actual.
4. **Reliability for the core loop**: NFC-open and confirm purchase must work consistently.
5. **Maintainability / low operational overhead**: operating the snack corner should not become a second job.

## 1.3 Stakeholders

| Role                  | Goal / Boundary                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| User (buyer)          | Wants quick, low-effort purchases and clarity about balance and history.        |
| Admin (operator)      | Runs a location: restocking, reconciliation, refunds, and day-to-day operations |
| Owner (pilot sponsor) | Owns the pilot rules and the domain/hosting decision-making.                    |
| DevOps + devs         | Operate the service (hosting/TLS/backups) and keep the shelf moment reliable.   |

## References
- `03_context_and_scope.md`
- `09_architecture_decisions.md`
