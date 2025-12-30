# Snablo docs (MkDocs)

This repo contains the architecture docs under `docs/`.

## Local setup

Create/activate a virtualenv (recommended), then install deps:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Serve locally

```bash
mkdocs serve
```

Then open the URL printed by MkDocs (typically `http://127.0.0.1:8000/`).

## Build static site

```bash
mkdocs build --strict
```

Output goes to `site/`.

## Mermaid diagrams

Docs use fenced code blocks like:

```text
```mermaid
flowchart LR
  A --> B
```
```

MkDocs renders these via `pymdownx.superfences` (configured in `mkdocs.yml`) and the Material theme’s Mermaid support.
