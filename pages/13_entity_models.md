# 13. Entity Models (Phase 1)

**Status:** Draft  
**Last reviewed:** 2025-12-30

This section captures the **agreed Phase 1 entity/data model** in a way that is directly implementable in PocketBase
collections.

Scope:

- This is the **current-state** model for Phase 1.
- We intentionally accept **data loss** on some updates/deletes, because history/audit extensions are planned but not
  implemented yet.

## 13.1 High-level decisions (locked)

### Multi-location

- The model supports **multiple locations**.
- Production for the pilot will initially create **one** location.

### Roles

- Roles are managed via **PocketBase auth groups**.
- Groups (Phase 1): `user`, `admin`.
- We do not model roles as separate domain entities for now.

### Selling structure

- A **Location** has multiple **Corners**.
- A **Corner** has multiple **Shelves** (sellable “slots”).
- We do **not** model coordinates / layout / containers yet.

### Shelf behavior

- A Shelf sells exactly one **CatalogItem**.
- `catalogItemId` is **immutable after creation**.
- `priceCents` is **required** and stored as integer cents (e.g., `100` = 1.00€). It is **editable** in Phase 1 (history
  will be added later).
- `stockCount` is stored as an integer. The UI derives the simplified states `EMPTY / ONE / MANY`.
- Shelves may be **deleted** in Phase 1 (accept data loss).

### NFC tags

- NFC tags are modeled as their own entity.
- Each NFC tag has a unique `uuid`.
- A tag may be unassigned (no shelf).
- Multiple tags may point to the same shelf (unusual, but allowed).
- When a shelf is deleted, tags pointing to it must be **unassigned**.
- No NFC assignment history in Phase 1.

## 13.2 Entities as tables (Phase 1)

Notes:

- Types below are conceptual. In PocketBase, these map to `text`, `number`, `date`, `relation`, etc.
- PocketBase also provides standard record fields like `id`, `created`, `updated`.

### Table: `locations`

| Column    | Type     | Required | Constraints | Notes                        |
|-----------|----------|---------:|-------------|------------------------------|
| `id`      | string   |      yes | PK          | PocketBase record id         |
| `name`    | string   |      yes |             | Human-readable location name |
| `created` | datetime |      yes |             | PocketBase `created`         |
| `updated` | datetime |      yes |             | PocketBase `updated`         |

### Table: `corners`

| Column       | Type     | Required | Constraints         | Notes                                        |
|--------------|----------|---------:|---------------------|----------------------------------------------|
| `id`         | string   |      yes | PK                  | PocketBase record id                         |
| `locationId` | string   |      yes | FK → `locations.id` | Location owning this corner                  |
| `name`       | string   |      yes |                     | e.g., “Kitchen window”, “Meeting room”       |
| `order`      | int      |       no |                     | Display order; duplicates allowed in Phase 1 |
| `created`    | datetime |      yes |                     | PocketBase `created`                         |
| `updated`    | datetime |      yes |                     | PocketBase `updated`                         |

### Table: `catalog_items`

| Column        | Type     | Required | Constraints                  | Notes                                               |
|---------------|----------|---------:|------------------------------|-----------------------------------------------------|
| `id`          | string   |      yes | PK                           | PocketBase record id                                |
| `name`        | string   |      yes |                              | Display name                                        |
| `categoryId`  | string   |       no | FK → `catalog_categories.id` | Optional; you may also model category as plain text |
| `description` | string   |       no |                              | Optional                                            |
| `image`       | file/ref |       no |                              | Optional                                            |
| `created`     | datetime |      yes |                              | PocketBase `created`                                |
| `updated`     | datetime |      yes |                              | PocketBase `updated`                                |

### Table: `shelves`

| Column            | Type     | Required | Constraints             | Notes                                                        |
|-------------------|----------|---------:|-------------------------|--------------------------------------------------------------|
| `id`              | string   |      yes | PK                      | PocketBase record id                                         |
| `cornerId`        | string   |      yes | FK → `corners.id`       | Corner owning this shelf                                     |
| `catalogItemId`   | string   |      yes | FK → `catalog_items.id` | **Immutable after create** (Phase 1 rule)                    |
| `order`           | int      |       no |                         | Display order within a corner; duplicates allowed in Phase 1 |
| `stockCount`      | int      |      yes | `>= 0`                  | Exact count; UI derives EMPTY/ONE/MANY                       |
| `priceCents`      | int      |      yes | `>= 0`                  | Stored as cents; **editable** in Phase 1                     |
| `lastRestockedAt` | datetime |       no |                         | Optional; set by admin restock flow                          |
| `created`         | datetime |      yes |                         | PocketBase `created`                                         |
| `updated`         | datetime |      yes |                         | PocketBase `updated`                                         |

Business rules (Phase 1):

- `catalogItemId` must not be changed after the shelf is created.
- `priceCents` may be changed (data loss accepted until history is implemented).
- Shelves may be deleted (data loss accepted until history is implemented).

### Table: `nfc_tags`

| Column           | Type     | Required | Constraints                  | Notes                                                         |
|------------------|----------|---------:|------------------------------|---------------------------------------------------------------|
| `id`             | string   |      yes | PK                           | PocketBase record id                                          |
| `uuid`           | string   |      yes | UNIQUE                       | NFC tag UUID (physical tag identifier)                        |
| `currentShelfId` | string   |       no | FK → `shelves.id` (nullable) | Current assignment; multiple tags may point to the same shelf |
| `created`        | datetime |      yes |                              | PocketBase `created`                                          |
| `updated`        | datetime |      yes |                              | PocketBase `updated`                                          |

Delete behavior (Phase 1):

- When a shelf is deleted, any tags referencing it must be unassigned (`currentShelfId = null`).

## 13.3 Relationship diagram (conceptual)

```mermaid
erDiagram
    LOCATION ||--o{ CORNER: has
    CORNER ||--o{ SHELF: has
    CATALOG_ITEM ||--o{ SHELF: "is sold by"
    SHELF ||--o{ NFC_TAG: "is referenced by"
```

Notes:

- Cardinalities intentionally allow multiple `NFC_TAG` per `SHELF`.
- `currentShelfId` is nullable.

## 13.4 PocketBase collections (recommended)

### `locations`

**Purpose:** physical snack corners.

Fields:

- `name` (text, required)

### `corners`

**Purpose:** selling corner within a location.

Fields:

- `locationId` (relation → `locations`, required)
- `name` (text, required)
- `order` (number/int, optional)

### `catalog_items`

**Purpose:** global catalog of sellable items.

Fields:

- `name` (text, required)
- `categoryId` (relation → `catalog_categories`, optional) OR `category` (text)
- `description` (text, optional)
- `image` (file, optional)

### `shelves`

**Purpose:** sellable slot in a corner.

Fields:

- `cornerId` (relation → `corners`, required)
- `catalogItemId` (relation → `catalog_items`, required) **immutable after create**
- `order` (number/int, optional; duplicates allowed in Phase 1)
- `stockCount` (number/int, required; min 0)
- `priceCents` (number/int, required; min 0)
- `lastRestockedAt` (date, optional)

Rules (Phase 1):

- Disallow updates to `catalogItemId` after creation.
- Allow updates to `priceCents` (data loss accepted; history later).
- Allow deletes (data loss accepted).

### `nfc_tags`

**Purpose:** physical NFC tags and their current assignment.

Fields:

- `uuid` (text, required, unique)
- `currentShelfId` (relation → `shelves`, optional)

Rules (Phase 1):

- On shelf delete: set `currentShelfId = null` on any referencing tags.

## 13.5 Invariants checklist (Phase 1)

- [ ] `shelves.catalogItemId` is immutable after creation.
- [ ] `shelves.priceCents` is required and stored in cents.
- [ ] `shelves.stockCount >= 0`.
- [ ] `nfc_tags.uuid` is unique.
- [ ] `nfc_tags.currentShelfId` is nullable.
- [ ] Multiple NFC tags may reference the same shelf.
- [ ] Deleting a shelf unassigns NFC tags.

## 13.6 Planned extensions (not implemented yet)

- History/audit tables:
    - price history per shelf
    - NFC assignment history
    - shelf lifecycle changes (create/archive/replace)
- Layout/coordinates / richer UI mapping.
- Inventory “backroom” model per location.

## 13.7 Money & reconciliation (Phase 1)

We model all money-affecting events as rows in a single append-only table.

Key concepts from the architecture docs:
- **Global balance**: per user, derived from ledger entries.
- **Expected cash**: per location cash box, derived from **cash-affecting** ledger entries only.
- **Settlement**: a recorded cash count acts as the settlement boundary for a location.

### Identity references (Phase 1)
We do **not** introduce a separate domain `users` table in Phase 1.

- `ledger_entries.userId` refers directly to the **PocketBase auth record id** of the affected user.
- `ledger_entries.createdBy` and `cash_counts.countedBy` refer to the **PocketBase auth record id** of the actor who performed the action.

(If we need profile fields later, we can add a `user_profiles` collection without changing ledger semantics.)

### Undo / corrections (Phase 1)
Undo is modeled as a **new compensating `ledger_entries` record**.

- The compensating entry links back to the original entry via `reversesLedgerEntryId`.
- No separate `undo_requests` table exists in Phase 1.

Rule of thumb:
- If `entryA` is reversed by `entryB`, then `entryB.amountCents = -entryA.amountCents`.
- For reconciliation, `cashAffectsExpectedCash` and `locationId` must be consistent with the underlying real-world cash movement.

### Table: `ledger_entries`

Append-only event log.

| Column                    | Type     | Required | Constraints              | Notes                                                                                         |
|---------------------------|----------|---------:|--------------------------|-----------------------------------------------------------------------------------------------|
| `id`                      | string   |      yes | PK                       | PocketBase record id                                                                          |
| `entryType`               | string   |      yes | enum                     | Broad type, e.g. `BALANCE_ENTRY` vs `CASH_MOVEMENT` (see below)                               |
| `kind`                    | string   |      yes | enum                     | Specific event kind (purchase/topup/refund/adjustment/...)                                    |
| `userId`                  | string   |       no |                          | Who’s balance is affected (if applicable). Nullable for purely operational/correction entries |
| `locationId`              | string   |       no |                          | **Required for cash-affecting events**; optional for digital-only analytics                   |
| `shelfId`                 | string   |       no | FK → `shelves.id`        | For purchases/logged payments (and future reporting). Nullable otherwise                      |
| `catalogItemIdSnapshot`   | string   |       no | FK → `catalog_items.id`  | Snapshot of what was sold (recommended even if shelf later deleted)                           |
| `quantity`                | int      |       no | `>= 1`                   | For purchase/logged payment; omit/null for pure money moves like top-ups                      |
| `unitPriceCentsSnapshot`  | int      |       no | `>= 0`                   | Snapshot for purchase/logged payment                                                          |
| `amountCents`             | int      |      yes |                          | Signed amount: positive increases user balance; negative decreases user balance               |
| `cashAffectsExpectedCash` | bool     |      yes |                          | True only for physical cash movements (see rule below)                                        |
| `paymentMethod`           | string   |      yes | enum                     | `CASH`, `PAYPAL`, `WERO` (Phase 1)                                                            |
| `note`                    | string   |       no |                          | Free text comment (admin)                                                                     |
| `reversesLedgerEntryId`   | string   |       no | FK → `ledger_entries.id` | Optional link for explicit undo/correction                                                    |
| `occurredAt`              | datetime |      yes |                          | Business timestamp (when it happened)                                                         |
| `createdBy`               | string   |       no |                          | Actor id (PocketBase auth model id)                                                           |
| `createdAt`               | datetime |      yes |                          | PocketBase `created`                                                                          |
| `updatedAt`               | datetime |      yes |                          | PocketBase `updated` (should be unused if truly append-only)                                  |

Phase 1 enums (draft):

- `entryType`:
    - `BALANCE_ENTRY` (affects global balance)
    - `CASH_MOVEMENT` (affects expected cash for a location)
    - (optional) `INFO_ONLY` (for record-only events that don’t change balance; avoid if possible)

- `kind` (examples; final set should match API actions):
    - Purchases:
        - `PURCHASE_DIGITAL`
        - `PURCHASE_CASH_LOGGED`
    - Top-ups:
        - `TOPUP_CASH`
        - `TOPUP_DIGITAL`
    - Refunds:
        - `REFUND_CASH`
        - `REFUND_DIGITAL`
    - Adjustments:
        - `ADJUSTMENT_BALANCE`
        - `ADJUSTMENT_CASH`

Rules (Phase 1):

- **Append-only:** ledger entries must not be edited after creation.
- `cashAffectsExpectedCash = true` implies `locationId` is required.
- Digital-only entries must have `cashAffectsExpectedCash = false`.
- For purchase/logged-payment kinds, store `shelfId`, `quantity`, and snapshot fields.

### Table: `cash_counts`

One row per drift check / weekly cash count per location.

| Column              | Type     | Required | Constraints         | Notes                                                  |
|---------------------|----------|---------:|---------------------|--------------------------------------------------------|
| `id`                | string   |      yes | PK                  | PocketBase record id                                   |
| `locationId`        | string   |      yes | FK → `locations.id` | Location cash box being counted                        |
| `countedCashCents`  | int      |      yes | `>= 0`              | Physical cash counted in the box                       |
| `expectedCashCents` | int      |      yes | `>= 0`              | Computed from ledger entries (cash-affecting only)     |
| `driftCents`        | int      |      yes |                     | `countedCashCents - expectedCashCents` (signed)        |
| `classification`    | string   |      yes | enum                | `GOOD` / `WARN` / `BAD` (thresholds defined elsewhere) |
| `note`              | string   |       no |                     | Optional comment                                       |
| `countedAt`         | datetime |      yes |                     | Timestamp of the count (settlement boundary)           |
| `countedBy`         | string   |       no |                     | Actor id (PocketBase auth model id)                    |
| `createdAt`         | datetime |      yes |                     | PocketBase `created`                                   |
| `updatedAt`         | datetime |      yes |                     | PocketBase `updated`                                   |

Computation rule (Phase 1):

- `expectedCashCents` is computed as the sum of ledger entries where:
    - `cashAffectsExpectedCash = true`
    - `locationId = cash_counts.locationId`
    - `occurredAt` is in the open/closed interval: (`previousCashCount.countedAt`, `countedAt`]
