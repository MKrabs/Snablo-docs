# 3. Context and Scope

**Status:** Draft  
**Last reviewed:** 2025-12-27

This section defines the **system boundary**: who interacts with Snablo (business context) and which technical systems it interfaces with (technical context).

## 3.0 Scope (what Snablo is responsible for)
**Snablo (Phase 1 pilot)** is a trust-based snack management system for an office environment.
It provides:
- A fast colleague purchase flow (tap NFC → open app/web → confirm).
- A non-NFC entry path: select a location → view the **Digital Shelf**.
- A ledger-backed record of purchases, top-ups, and corrections.
- Inventory tracking with an admin-oriented “digital shelf”.
- A reconciliation workflow (weekly cash count + restock events).

**Out of scope (Phase 1):** external integrations (e.g., Teams) and automated restocking.


## 3.1 Business context

### 3.1.1 External actors
- **User (buyer):** buys snacks, tops up balance, views own balance/history, leaves feedback.
- **Admin (operator):** manages their location(s): restocking, shelf mapping, drift checks/cash counts, reconciliation, refunds and corrections.

### 3.1.2 Business flows (high level)

```mermaid
flowchart LR
  %% Business context: people + Snablo + high-level flows

  subgraph People["People"]
    U["User (buyer)"]
    A["Admin (operator)"]
    O["Office sponsor / Owner"]
  end

  S["Snablo (system)"]

  U -->|Buy: NFC → confirm| S
  U -->|Top-up balance: cash/digital| S
  U -->|Optional: log cash snack payment| S
  U -->|View balance & history| S
  U -->|Feedback: free text| S

  A -->|Restock & inventory updates| S
  A -->|Shelf mapping / NFC token assignment| S
  A -->|Cash count: settlement & reconciliation| S
  A -->|Refunds & corrections: compensating entries| S

  O -->|Sets pilot rules / owns domain & ops decisions| S
```

Notes:
- The system is **trust-first** during day-to-day use.
- Correctness is validated via **reconciliation** (cash counts + stock counts), not policing.

### 3.1.2.1 Baseline (“as-is”) before Snablo (pilot reality)
Before this project, the physical snack corner (“Snablo”) was run by a single colleague (Pablo) in a fully manual way:
- **Payment reality:** mixed cash + a private digital account, with no reliable per-person tracking.
- **Recording:** a coarse, manual Excel summary (e.g., “spent 30€ on restock”, “cash box had 45€”, “missing snacks worth X€”), calculated tediously.
- **Prices:** simple flat price (**1€ per snack**), rarely/never changed.
- **Operations:** one person did buying, restocking, and cash checks; if they were absent or forgot, the shelf stayed empty.
- **Failure mode:** over time, **forgetfulness and shrinkage** (theft/unauthorized taking) became frequent enough that the operator gave up.

Design intent for Phase 1:
- Reduce friction so colleagues actually pay.
- Keep trust-first vibes, but make outcomes **auditable** enough that the operator doesn’t burn out.


### 3.1.3 Payments & settlement boundary
**Balance model (Phase 1):**
- Each user has a **single global Snablo balance**.
- Digital purchases are paid by **spending the Snablo balance**.

**Ways to add money (top-ups) in Phase 1:**
- **Cash top-up** (cash is deposited into a specific location’s cash box; the user’s balance increases globally)
- **Digital top-up** (record-only; no provider integration)

**Cash snack payments:**
- Users may pay cash without the app (trust-first).
- Users may also **log a cash snack payment in-app** to improve reconciliation.
  - Logged cash snack payments are **location-scoped** because the cash ends up in a specific cash box.

Payment integration depth (Phase 1): **record-only**
- Snablo does **not** integrate with payment provider APIs in Phase 1.
- Snablo records user-reported digital top-ups and admin digital refunds for reconciliation and reporting.

Cash vs digital boundary (Phase 1):
- **Cash** is tied to a **location cash box**.
  - Examples: cash top-ups, logged cash snack payments, cash refunds.
- **Digital** movements are global and do not affect expected cash.

### 3.1.4 Inventory boundary (counts vs UI)
- Snablo tracks **exact inventory counts** (for reconciliation and operations).
- The colleague-facing UI uses a simplified stock signal: **EMPTY / ONE / MANY**.
  - This is a **presentation layer choice**, not the underlying data model.


## 3.2 Technical context

### 3.2.1 External technical systems
- **Identity provider:** internal **Microsoft 365 (Entra ID)** accounts (Phase 1, default via SSO).
  - Optional fallback: local (non-SSO) login.
  - Future intent: support broader SSO / LDAP-style providers.
- **Notification/integration platforms:** none in Phase 1; Teams notifications are a possible later extension.

Note on payments (Phase 1):
- Digital top-ups are treated as **recorded payment methods**, not technical integrations.

### 3.2.2 Client entry points (NFC)
**Primary entry mechanism:** NFC tags on shelf.

Confirmed Phase 1 behavior ("HTTPS + deep-link"):
- NFC tags encode a **stable HTTPS URL** (redirector token URL).
- Opening that URL redirects to the current item/slot route.
- The resulting page attempts to **deep-link into the iOS/Android app** when available; otherwise it continues in the **web app** as a fallback.
- The web app is **first-class** (full feature parity); role-based capabilities apply equally.

### 3.2.3 Hosting boundary
- **Publicly reachable service, restricted identities.**
  - Usable only with company-managed accounts (and provisioned community users).
- Architectural intent: internal vs external hosting “should not matter” long term (i.e., avoid design choices that prevent future external hosting).

### 3.2.4 Snablo’s technical responsibilities (inside boundary)
At minimum, Snablo consists of:
- **Clients:** native **iOS + Android** apps (Kotlin Multiplatform) plus a **web app** (full parity).
- **Backend API:** authentication/session, catalog, inventory, ledger, reconciliation.
- **Database/storage:** inventory state + immutable-ish transaction log.

Phase 1 stack (chosen): Kotlin Multiplatform clients + PocketBase (SQLite) backend, hosted privately via Docker.

### 3.2.5 Technical context diagram

```mermaid
flowchart LR
  %% Technical context: systems + trust boundaries

  subgraph Devices["User devices"]
    IOS["iOS app (KMP)"]
    AND["Android app (KMP)"]
    WEB["Web app"]
  end

  subgraph IdP["Identity provider"]
    ENTRA["Microsoft Entra ID"]
    LOCAL["Local login (fallback / community users)"]
  end

  subgraph Snablo["Snablo backend"]
    PB["PocketBase (API + auth + rules)"]
    DB[("SQLite / pb_data")]
  end

  TAG["NFC tag\nhttps://<domain>/t/<token>"] --> R["HTTPS redirector endpoint"]
  R -->|redirect to current route| WEB
  WEB -->|attempt deep-link| IOS
  WEB -->|attempt deep-link| AND

  IOS -->|API calls| PB
  AND -->|API calls| PB
  WEB -->|API calls| PB

  PB --> DB

  IOS -->|SSO| ENTRA
  AND -->|SSO| ENTRA
  WEB -->|SSO| ENTRA

  IOS -->|fallback auth| LOCAL
  AND -->|fallback auth| LOCAL
  WEB -->|fallback auth| LOCAL
```

## Open questions for this section
All open questions are tracked centrally in `09_architecture_decisions.md`.

## References
- `01_introduction_and_goals.md`
- `02_architecture_constraints.md`
- `09_architecture_decisions.md`
