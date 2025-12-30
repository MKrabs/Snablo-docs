# 12. Glossary

**Status:** Draft  
**Last reviewed:** 2025-12-27

This glossary defines key terms used throughout the arc42 documentation.

| Term                          | Meaning in Snablo                                                                                                                                 |
|-------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| **Balance (Snablo balance)**  | A user’s global internal wallet balance computed from the ledger. In Phase 1, negative balances are allowed down to **-5 EUR**.                   |
| **Community user**            | A non-company user who can log in via local login. Community users cannot self-sign up and must be provisioned by an Admin.                       |
| **User**                      | A buyer using Snablo to purchase snacks, top up balance, and manage their personal balance/history.                                               |
| **Admin**                     | Location operator. Manages restocks, shelf mapping, performs cash counts/drift checks, and issues refunds/corrections as compensating entries.    |
| **Cash box**                  | The physical cash container for a location. Phase 1 assumes **exactly one cash box per location**.                                                |
| **Cash count**                | Weekly physical count of money in the cash box for a location. Used for reconciliation and acts as settlement.                                    |
| **Cash movement**             | Any action that changes the physical cash in a location’s cash box (cash top-ups, logged cash snack payments, cash refunds).                      |
| **Cash top-up**               | User adds money to their Snablo balance by depositing cash into a location cash box. Balance is global; the cash attribution is location-based.   |
| **Compensating entry**        | A corrective ledger entry added to fix an earlier mistake. Used instead of editing/deleting settled entries.                                      |
| **Digital top-up**            | User adds money to their Snablo balance via a digital top-up method. Phase 1 is record-only (no provider integration).                            |
| **Digital refund**            | Money removed from a user’s Snablo balance because a provider refund was issued outside Snablo (record-only).                                     |
| **Digital Shelf**             | The UI representation of a location’s physical snack shelf. In the non-NFC flow, users first select a location and then see this view.            |
| **Drift**                     | Difference between expected values (from ledger + inventory) and observed values (cash counts + stock counts) over a time window.                 |
| **Expected cash**             | The cash amount the system expects for a location cash box, derived from recorded cash movements for that location.                               |
| **Ledger**                    | Append-only transaction log of balance changes and operational records. Source of truth for balances and reconciliation.                          |
| **Location**                  | A physical snack corner / cash box context. Phase 1 has a single location, but the UI can still show a location map/list entry point.             |
| **Logged cash snack payment** | A record that a user paid cash for a snack; it is linked to the user and location (cash box attribution) and helps reconciliation.                |
| **NFC redirector URL**        | Stable HTTPS URL stored on NFC tags that resolves to the correct item/slot route and attempts app deep-link.                                      |
| **Paper fallback**            | Shelf-side printed fallback containing a **QR code + printed website link** to open Snablo if NFC fails.                                          |
| **Price (location-based)**    | Sale price defined by an Admin for a given location and item/slot. Purchases snapshot the effective price at purchase time.                       |
| **Settlement**                | Point in time after which entries are treated as immutable for a location. In Phase 1, settlement happens at the weekly cash count.               |
| **Skeuomorphic shelf view**   | A UI that mirrors the physical shelf layout (slots/positions) rather than a plain list.                                                           |
| **Top-up**                    | Adding money to a user’s Snablo balance (cash or digital).                                                                                        |
| **Undo / Cancel**             | A non-destructive reversal of a mistake. In Phase 1 it is implemented as a **compensating ledger entry** (append-only), not deletion or mutation. |
| **Undo window**               | Short (~10s) window after purchase confirmation allowing a quick revert to fix mis-taps.                                                          |
