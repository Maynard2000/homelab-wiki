# Raphael AST Repo & Web Contract Mapper (`raphael-mapper`)

## What Is Installed & Where

`raphael-mapper` is a **stateless FastAPI microservice** that parses source repositories on the fly into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map. It lives on a single node and serves as a token-efficient code-inspection layer for Raphael's **Scout & Surgeon** code-editing pipeline—enabling multi-file project analysis using ~1.5k–3k tokens instead of reading entire files.

| Node | Install Path | Port |
|---|---|---|
| `orin-nano` (`192.168.1.116`) | `/opt/raphael-mapper` | `8003` |

The service runs under an **unprivileged system user** (`raphael`, `nologin` shell) inside an isolated Python `venv` at `/opt/raphael-mapper`. It is managed by a dedicated systemd unit.

## What Each Component Does (Plain English)

### Core Application (`main.py`)

The FastAPI app accepts a **tarball upload** of a source repository, extracts it in memory, and runs each file through the appropriate parser. It maintains a small in-process cache (up to **16 entries**) keyed by content hash to avoid re-parsing identical repos. Directories like `.git`, `__pycache__`, `venv`, `node_modules`, and `.pytest_cache` are ignored during traversal.

### Parsers

The mapper ships three parser modules, each targeting a different file family:

- **`parsers/py_parser.py`** — Uses Python's stdlib `ast` module to extract classes, functions, imports, and decorators from `.py` files. Produces structured per-file AST metadata.
- **`parsers/web_parser.py`** — Handles `.html`, `.css`, and `.js` files. Extracts HTML IDs, defined API routes, CSS selectors, and contract warnings from web assets.
- **`parsers/config_parser.py`** — Parses configuration files (YAML, TOML, INI, etc.) into a **Config Key Map**, surfacing key paths and values.

### Contract & Markdown Renderer (`contract.py`)

After parsing, the contract module assembles a **contract report** and renders it into two output formats:

- **`parsed`** — Structured JSON with per-file AST/DOM/config metadata for programmatic consumption.
- **`markdown`** — A high-density symbol and line-range map formatted specifically for **LLM context injection**, making it ideal for feeding into Raphael's code-editing prompts.

## How It Is Deployed & Wired Together

### Deployment Pipeline

The service is deployed via a single Ansible playbook:

```
~/homelab-iac/deploy_mapper.yml
```

This playbook follows the standard **Service Bringup SOP**: it prepares the `/opt/raphael-mapper` directory on `orin-nano`, sets up the isolated Python `venv`, installs dependencies, and configures the systemd unit.

### Systemd Unit

| Unit Name | User | Port |
|---|---|---|
| `raphael-mapper.service` | `raphael` (nologin) | `8003` |

The unit ensures the service starts on boot and restarts on failure. Because the user is unprivileged with no login shell, the attack surface is minimal.

### Data Flow

1. **Client** (Raphael's Scout/Surgeon pipeline) sends a `POST` request with a `.tar.gz` repo archive to `http://192.168.1.116:8003`.
2. **`main.py`** extracts the tarball in memory, checks the cache, and dispatches each file to the correct parser.
3. **Parsers** produce structured metadata per file.
4. **`contract.py`** aggregates results into a contract report and renders both JSON and Markdown outputs.
5. **Response** is returned to the caller with the `parsed` and `markdown` payloads.

### Health Check

A simple liveness endpoint is available for verification:

```bash
curl -s "http://192.168.1.116:8003/health"
```

### Key Design Decisions

- **Stateless by design** — No database or persistent storage. The in-memory cache (max 16 entries) is the only state, and it's ephemeral.
- **Token efficiency** — The Markdown output is specifically tuned for LLM context windows, reducing token consumption from full-file reads to ~1.5k–3k tokens per repo inspection.
- **Isolation** — Running as an unprivileged `nologin` user in a dedicated `venv` keeps the service sandboxed from the rest of the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:10 AM EST.*
