# Raphael AST Repo & Web Contract Mapper (`raphael-mapper`)

## Purpose & Role
`raphael-mapper` is a stateless FastAPI microservice deployed on `orin-nano` that parses source repositories on the fly into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map. It enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files.

## Deployment & Service Specs
- **Target Host:** `orin-nano` (`ORIN_NANO_HOST="192.168.1.116"`)
- **Port:** `MAPPER_PORT="8003"`
- **Install Directory:** `/opt/raphael-mapper` (isolated Python `venv`)
- **System User:** `raphael` (unprivileged system account, `nologin`)
- **Systemd Unit:** `raphael-mapper.service`
- **Ansible Playbook:** `~/homelab-iac/deploy_mapper.yml`

## Supported Parsers & Contract Checks
1. **Python (`parsers/py_parser.py` via stdlib `ast`):**
   - Extracts classes, inheritance bases, sync/async function signatures, exact `start_line`–`end_line` spans, and FastAPI `@app`/`@router` HTTP routes.
   - Flags `PYTHON_SYNTAX_ERROR` if any file fails AST compilation.
2. **HTML, CSS & JavaScript (`parsers/web_parser.py` via BeautifulSoup, `tinycss2`, and `tree-sitter-javascript`):**
   - **HTML:** Maps element `id="..."`, `class="..."`, `data-*` attributes, `<script src>`, and `<link href>` references.
   - **CSS:** Maps `--custom-properties` (`:root` variables), `.class`, and `#id` selectors.
   - **JavaScript:** Maps function declarations/arrow functions, `getElementById`, `querySelector(All)`, `fetch()`, and `EventSource` endpoints.
3. **Config & Data (`parsers/config_parser.py`):**
   - Indexes top-level keys and line counts for `.json`, `.yml`, and `.yaml` files.
4. **Cross-File Contract Verification (`contract.py`):**
   - Cross-references JS `#id` DOM queries against HTML `id` definitions (`MISSING_HTML_ID`).
   - Cross-references JS `fetch()` / `EventSource` paths against FastAPI route decorators (`MISSING_API_ROUTE`).

## HTTP API Endpoints
- `GET /health` — Returns service health and in-memory LRU cache count (`MAX_CACHE_ENTRIES = 16`).
- `POST /map` — Accepts a multipart `.tar.gz` archive (`archive`), unpacks in RAM (`io.BytesIO`), caches results by SHA-256 digest, and returns:
  - `contract`: Defined HTML IDs, defined API routes, and contract warnings.
  - `parsed`: Structured per-file AST/DOM/config metadata.
  - `markdown`: High-density symbol and line-range map formatted for LLM context injection.

## Quick Verification
```bash
MAPPER_HOST="192.168.1.116"
MAPPER_PORT="8003"
curl -s "http://\({MAPPER_HOST}:\){MAPPER_PORT}/health"
```
