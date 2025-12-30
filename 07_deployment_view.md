# 7. Deployment View

**Status:** Draft  
**Last reviewed:** 2025-12-28

This section describes the deployment-level view for Phase 1.

## 7.1 Environments
- **Phase 1:** single pilot environment.
- Hosting meaning (Phase 1): **Publicly reachable service, restricted identities.**
  - Access control is enforced via authentication (see `08_crosscutting_concepts.md`).

## 7.2 External entry points (domains / URLs)
- NFC tags store a URL.
- **Dead-link risk:** if the encoded URL changes, printed tags become unusable.

Phase 1 strategy (chosen):
- NFC tags encode a **stable HTTPS redirector URL**.
  - Example shape: `https://<domain>/t/<token>`
  - Redirect resolves token → current app route.
  - The resulting page attempts to **deep-link into the app** when available; otherwise it continues in the **web app**.
- Offline/operational fallback (chosen):
  - Provide a **paper fallback** next to the shelf with:
    - a **QR code** pointing to the website, and
    - the **printed website link** (same URL).

Domain strategy (Phase 1):
- Use a **public domain** managed by the project owner.

## 7.3 Runtime deployment (hard facts)
Phase 1 is deployed privately using **Docker**:
- **Backend:** a PocketBase service (Go + embedded SQLite).
- **Persistent data:** PocketBase `pb_data` must be persisted via a Docker volume (contains DB and uploaded files).
- **Schema migrations:** PocketBase `pb_migrations` are versioned and deployed alongside the service.

(We intentionally keep this minimal: ports, reverse proxy, TLS termination, and exact container layout are environment-specific and handled by the hosting environment.)

## 7.3.1 Deployment diagram (Phase 1, semi-detailed)

**Detail level choice:** *semi-detailed* (best for docs). We show the important nodes and trust boundaries (TLS, redirector, PocketBase, storage), but we intentionally do not pin a specific hosting provider.

```mermaid
flowchart TB
  %% Deployment (Phase 1): public HTTPS entry, restrict by identity.

  User["User device\niOS/Android/Web"] -->|HTTPS| DNS["Public DNS\nsnablo domain"]

  DNS -->|HTTPS| RP["Reverse proxy / TLS termination\n(e.g., Caddy/Nginx/managed LB)"]

  RP -->|/t/<token>| REDIR["Redirector endpoint\n(thin HTTP redirect)"]
  RP -->|/api + auth| PB["PocketBase container\n(API + auth + rules)"]
  RP -->|/ web app| WEB["Web client hosting\n(static or same origin)"]

  PB --> DATA[("Docker volume\npb_data / SQLite")]

  subgraph Ops["Ops responsibility"]
    DEVOPS["DevOps + devs\n(hosting/TLS/backups)"]
    ADMINS["Admins\n(money disputes/refunds)"]
  end

  DEVOPS -.owns.-> RP
  DEVOPS -.owns.-> PB
  DEVOPS -.owns.-> DATA

  ADMINS -.operates.-> PB

  DATA -->|scheduled backups| BACKUP["Backup storage\n(provider-managed or filesystem snapshots)"]
```

Notes:
- This diagram matches the Phase 1 stance: **publicly reachable**, but **restricted identities** (SSO/local auth enforced by PocketBase).
- Redirector can be implemented as a tiny route inside PocketBase or as a separate minimal service; the deployment view treats it as a distinct endpoint because it is adoption-critical.

## 7.4 Data storage, backup, monitoring
Backup (Phase 1 default):
- Back up the **database** (ledger + inventory state) using the hosting platform’s managed backup.
- Target **RPO: 24h** (max data loss) and **RTO: 24h** (max time to restore) for the pilot.

Monitoring (Phase 1 default):
- Focus on the two moments that hurt trust the most:
  1) **NFC → confirmation** not working
  2) **Reconciliation drift** trending bad
- Minimum signals/alerts:
  - NFC redirector errors (4xx/5xx rate)
  - Confirmation page load failures and P95 latency
  - Weekly cash-count drift classification crossing **warn** (5–10%) or **bad** (>10%)

(We intentionally keep monitoring lightweight in Phase 1; the exact tooling is implementation-dependent.)

## References
- `02_architecture_constraints.md`
- `05_building_block_view.md`
- `09_architecture_decisions.md`
