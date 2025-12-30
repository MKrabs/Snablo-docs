# 5. Building Block View

**Status:** Draft  
**Last reviewed:** 2025-12-28

## 5.1 Whitebox overall system

```mermaid
flowchart LR
  %% Whitebox overall system (Phase 1)

  subgraph Clients["Clients"]
    IOS["iOS app (KMP)"]
    AND["Android app (KMP)"]
    WEB["Web app"]
  end

  REDIR["HTTPS redirector\n(/t/{token})"]

  subgraph Backend["Backend"]
    PB["PocketBase\n(API + auth + rules/hooks)"]
    DB[("SQLite\npb_data")]
  end

  IOS -->|REST-ish API| PB
  AND -->|REST-ish API| PB
  WEB -->|REST-ish API| PB

  PB --> DB

  %% NFC entry
  TAG["NFC tag URL"] --> REDIR --> WEB
  WEB -->|deep-link when installed| IOS
  WEB -->|deep-link when installed| AND
```

Minimal components (Phase 1):

1) **Clients (iOS / Android / Web)**
- Native apps for iOS + Android (Kotlin Multiplatform) plus a full-feature web app.
- Provides colleague flows (NFC quick-buy, top-up, history/balance).
- Provides admin flows (digital shelf, restock, cash counts, reconciliation).
- **Platform parity:** all actions available on all clients; gated by permissions.

2) **Backend API**
- Authentication/session.
- Authorization (roles, location scoping).
- Catalog, locations, shelf/slot mapping.
- Ledger operations (purchases, top-ups, refunds, adjustments).
- Reconciliation calculations (expected vs counted, drift).

3) **Database / storage**
- Catalog + location + slot mapping.
- Inventory counts.
- Append-only transaction log (ledger).
- Cash count / reconciliation records.

4) **NFC redirector URL (HTTPS entrypoint)**
- NFC tags encode **stable HTTPS token URLs**.
- Redirector resolves token → current route and enables **deep-link when possible**, with **web fallback**.
- Mitigates “dead tags” if client routes change.


## 5.2 Level 2: Clients (iOS / Android / Web)
All clients expose the same capabilities; differences are only UI/UX.

### 5.2.1 UI Shell & Navigation
**Responsibility:** routing, deep-link handling, session state, and consistent navigation structure.

**Interfaces:**
- Incoming: `https://<domain>/t/<token>` (redirected NFC entry)
- Internal routes: location → shelf, slot → confirm, admin screens.

### 5.2.2 Quick-Buy / Confirmation UI
**Responsibility:** show the item/slot + effective price, require explicit confirmation, show Undo window.

**Interfaces:**
- Calls Backend: record a purchase (spend internal balance), and optionally record an Undo/compensating entry.

### 5.2.3 Wallet & History UI
**Responsibility:** show the user’s global balance and personal transaction history (no public feed).

### 5.2.4 Admin UI
**Responsibility:** admin operations (for users with permissions):
- manage catalog & categories,
- set location-based prices,
- manage shelf layout & slot mapping,
- restock/inventory edits,
- record cash counts / drift checks (settlement),
- handle refunds and corrections (non-destructive; compensating entries).


## 5.3 Level 2: Backend API (PocketBase)
The Backend API is implemented via PocketBase’s REST-ish API plus auth, and optional server-side hooks for invariants.

### 5.3.1 Auth & Session
**Responsibility:**
- Microsoft 365 (Entra ID) SSO (default) and local login (fallback).
- Provide authenticated sessions used by clients.

### 5.3.2 Authorization / Permissions
**Responsibility:** enforce role boundaries:
- User vs Admin.
- Admin permissions are scoped to assigned location(s).
- Platform parity is enforced here (no client-specific bypass).

### 5.3.3 Catalog Service
**Responsibility:**
- manage global catalog items (snacks, drinks, categories).

### 5.3.4 Location & Shelf Mapping Service
**Responsibility:**
- manage locations,
- manage shelf layout (slots),
- map slots to catalog items,
- connect NFC token → location/slot route.

### 5.3.5 Pricing Service
**Responsibility:**
- store and apply **location-based prices**,
- compute the effective price for a slot at purchase time,
- ensure each purchase snapshots the effective price.

### 5.3.6 Ledger Service
**Responsibility:** append-only money log and invariants:
- record purchases (spend internal balance), top-ups (cash/digital), logged cash snack payments, refunds (cash/digital), and admin adjustments.
- snapshot effective price on purchases.
- disallow edits/deletes after settlement (compensating entries only).

### 5.3.7 Reconciliation Service
**Responsibility:**
- compute per-location expected cash (cash-affecting entries only),
- record weekly cash counts (settlement),
- compute drift and classification (good/warn/bad).


## 5.4 Level 2: Database / Storage (PocketBase collections)
PocketBase stores data in SQLite; collections below describe the conceptual data model.

### 5.4.1 Users
**Responsibility:** user identities and roles.
- Roles and role assignment are managed via PocketBase admin UI.

### 5.4.2 Catalog
**Responsibility:** items and categories (global).
- Fields: name, category, image/description (optional).

### 5.4.3 Locations
**Responsibility:** physical snack corners.
- Invariant (Phase 1): one location has exactly **one cash box**.

### 5.4.4 Shelf Slots
**Responsibility:** shelf layout and mapping to catalog.
- Fields: locationId, position/index, catalogItemId, inventoryCount.

### 5.4.5 Location Prices
**Responsibility:** location-based sale prices.
- Fields: locationId, catalogItemId, price.

### 5.4.6 Ledger Entries
**Responsibility:** append-only transaction log.
- Contains purchases, top-ups, refunds, logged cash snack payments, and adjustments.
- Key fields (conceptual): kind, amount, userId, payment method, locationId (required for cash movements; optional for digital analytics), price snapshot (for purchases), createdAt, createdBy.

### 5.4.7 Cash Counts / Settlements
**Responsibility:** weekly cash counts per location.
- Fields: locationId, countedCash, expectedCash, drift, classification, timestamp.


## 5.5 Level 2: NFC Redirector
A stable HTTPS entry point that keeps NFC tags future-proof.

### 5.5.1 Token Resolver
**Responsibility:** resolve token → current destination route.

### 5.5.2 Redirect
**Responsibility:**
- redirect to the web route that attempts deep-link, with web fallback.


## 5.6 Key crosscutting concerns per building block
- Clients: speed, accessible stock states, confirmation + undo, parity across iOS/Android/Web.
- Backend: auditability (append-only), role boundaries, settlement, reconciliation.
- Storage: immutability semantics and queryability for expected cash/inventory.
- Redirector: stability (tags must not die), observability (error rate/latency).

## References
- `04_solution_strategy.md`
- `06_runtime_view.md`
- `07_deployment_view.md`
- `08_crosscutting_concepts.md`
- `09_architecture_decisions.md`
