# Snablo — Architecture Documentation

![Status](https://img.shields.io/badge/status-draft-yellow)
![Template](https://img.shields.io/badge/template-arc42-green)
![Built with MkDocs](https://img.shields.io/badge/built%20with-MkDocs-blue)

Comprehensive arc42 architecture documentation for the Snablo platform.

## 📁 Project Structure

```
docs/
├── pages/           # Markdown source files (arc42 sections)
├── site/            # Generated static site (do not edit)
├── mkdocs.yml       # MkDocs configuration
└── requirements.txt # Python dependencies
```

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- pip

### Local Setup

```bash
# Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Serve Locally

```bash
mkdocs serve
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser.

### Build Static Site

```bash
mkdocs build --strict
```

Output is generated in the `site/` directory.

## 📊 Mermaid Diagrams

The documentation supports Mermaid diagrams using fenced code blocks:

````text
```mermaid
flowchart LR
  A --> B
```
````

Diagrams are rendered via `pymdownx.superfences` and the Material theme's Mermaid support.

## 🤝 Contributing

1. Edit files in `pages/`
2. Preview changes with `mkdocs serve`
3. Submit a pull request

---

*Built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)*
