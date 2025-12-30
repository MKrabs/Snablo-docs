# 6. Runtime View

**Status:** Draft  
**Last reviewed:** 2025-12-27

This section describes the most important runtime scenarios (Phase 1).

## 6.1 Scenario: User buys via NFC (Quick-Buy)
1. User taps NFC tag on shelf.
2. Client opens the deep link to the item/slot confirmation page.
3. Client shows item/slot and effective price, plus the user’s current Snablo balance.
4. User confirms purchase.
5. Backend records the purchase (spend internal balance; price snapshotted).
6. Client shows success state with **Undo** option for ~10 seconds.

Edge cases:
- Insufficient balance → user tops up (cash or digital) and then retries purchase.
- Mis-tap → Undo.
- Link broken → use the **paper fallback** (QR + printed website link) to open Snablo and find the item (non-NFC location → shelf flow).
- Poor connectivity → **fail fast** with a clear error + retry (no offline queue/sync in Phase 1).

## 6.2 Scenario: User opens Snablo without NFC (location → Digital Shelf)
1. User opens Snablo via the website link / QR (paper fallback) or manually.
2. Client shows a **map/list of locations**.
3. User selects their location.
4. Client shows the location’s **Digital Shelf** (skeuomorphic shelf view).
5. User selects an item/slot and proceeds to confirmation (same confirm/undo behavior as NFC flow).

Note:
- A separate menu provides **classic browse/search** (including older snacks) — this is not the default entry view.

## 6.3 Scenario: User tops up balance
### 6.3.1 Cash top-up (location-scoped cash box)
1. User selects “Top-up” → “Cash”.
2. Selects the **location** (or uses the currently selected location).
3. Enters amount.
4. Backend records the top-up:
   - the user’s global balance increases
   - the location’s expected cash increases

### 6.3.2 Digital top-up (record-only)
1. User selects “Top-up” → “Digital”.
2. Enters amount.
3. Backend records the top-up (record-only):
   - the user’s global balance increases

Notes:
- Expected cash for a location includes only **cash movements** (cash top-ups, logged cash snack payments, cash refunds).
- Digital top-ups affect the user’s balance but do not affect a location cash box.

## 6.4 Scenario: User pays cash (trust-first)
### 6.4.1 Cash payment without the app
1. User takes an item and pays cash into the location’s cash box.

### 6.4.2 Cash payment logged in-app (recommended)
1. User selects the item/slot in the app (NFC or Digital Shelf).
2. Chooses “Pay cash”.
3. Confirms.
4. Backend records a cash snack payment linked to:
   - the user
   - the location (cash box attribution)
   - the effective price snapshot

## 6.5 Scenario: User logs a manual/deferred purchase ("I forgot")
1. User selects “Log a purchase I forgot”.
2. Selects item and quantity.
3. Backend records the purchase and reduces the user’s balance.

Policy (Phase 1):
- **Append-only:** nothing is deleted or edited in the ledger.
- If a user made a mistake (wrong item/amount), they reverse it by creating a **compensating entry** (either via the immediate Undo window or later via a dedicated “undo/correction” flow).
- Settlement happens at the cash count / drift check for that location.

## 6.6 Scenario: Refunds (money only)
Snablo refunds are refunds of **money from the user’s balance** (not “refund an item”).

### 6.6.1 Cash refund (local)
1. User talks to an Admin of the relevant location.
2. Admin refunds cash in person.
3. Backend records the refund:
   - reduces the user’s global balance
   - is linked to the location (cash box attribution)
   - reduces that location’s expected cash

### 6.6.2 Digital refund (record-only)
1. User talks to an Admin.
2. Admin issues the provider refund outside Snablo.
3. Backend records the refund (record-only) so the user’s balance matches reality.

## 6.7 Scenario: Admin restocks a location
1. Admin opens the Digital Shelf for their location.
2. Updates slot quantities (e.g., “+N” or a box-based indicator).
3. System records restock/inventory adjustment.

Cost-of-goods tracking (Phase 1):
- Track **quantities only**.
- Purchase cost tracking is out of scope for Phase 1.

## 6.8 Scenario: Cash count & drift check (settlement)
1. Admin counts physical cash in the single cash box for their location.
2. Admin enters/records counted cash.
3. System computes expected cash from recorded cash movements since the last check.
4. System records drift and flags if out of tolerance.
   - Cash top-up verifiability is classified by weekly revenue:
     - **< 5%** → good
     - **5%–10%** → warn
     - **> 10%** → bad
5. The cash count acts as **settlement** for this location up to that timestamp.
6. If mismatch: create explicit **compensating correction entry** (no edit/delete of settled entries).

Note:
- Drift checks can be performed at any time; weekly checks are the recommended operational cadence.

## 6.9 Scenario: Admin changes a location price
1. Admin opens the location’s admin view.
2. Selects an item (or slot) and sets/updates the location-based price.
3. Backend stores/updates the price.
4. Subsequent purchases use the new effective price.

Important invariant:
- Each purchase snapshots the **effective price at the time of purchase**.
  - Changing prices later must not alter past purchases.

## 6.10 Scenario: Admin remaps shelf slots / NFC tag mapping
Motivation: physical shelves change; NFC tags must not “die” when the app routes or shelf layout changes.

1. Admin opens the location’s shelf-mapping admin view.
2. Selects a physical slot and assigns it to a different catalog item (or updates its layout position).
3. Admin assigns (or re-assigns) the NFC tag token to the slot.
4. Backend updates the token → destination mapping.

Result:
- The NFC tag’s stored `https://<domain>/t/<token>` URL stays the same.
- The redirector resolves the token to the *current* destination route, so existing tags remain valid.

Edge cases:
- Token points to an unassigned slot → show a clear “Tag not configured” screen and let Admin fix it.
- Token deleted/invalid → show a clear error and fall back to paper QR.
