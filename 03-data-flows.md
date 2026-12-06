# Under-the-Hood Processes & Data Flows

## Scope and Source Grounding

This page traces the runtime pipeline of the Raphael service **using only the source supplied in the current Git context**. That context consists of:

| File | State in supplied context |
|---|---|
| `router_triage.py` | Complete |
| `web.py` | Truncated mid-function inside `approve_patch()` |

Because of that truncation, the pipeline can be traced end-to-end only through the **tool/patch approval gate**. The later stages named in the documentation goal — Git commit/push, incremental SHA-256 RAG sync, and OtterWiki curation — **do not appear anywhere in the supplied source** and are therefore *not* documented here. See [Stage 8](#stage-8-git-commitpush--rag-sync--otterwiki-curation-not-in-supplied-context) for exactly what is missing and what would need to be supplied.

Nothing on this page is inferred from filenames, hostnames, or convention. Where the code imports a symbol whose implementation lives outside the excerpt, that is stated explicitly.

---

## Pipeline Map (as far as the supplied source allows)

```
Browser / PWA client
        │
        ▼
┌───────────────────────────────────────────────────────────────┐
│ FastAPI app  (app = FastAPI(title="Raphael"))                 │
│  ├─ GET  /            → static/index.html                     │
│  ├─ GET  /sw.js       → static/sw.js                          │
│  ├─ GET  /static/*    → StaticFiles mount                     │
│  ├─ GET/POST/PATCH/DELETE /api/threads[/{id}]                 │
│  ├─ GET  /api/profilees → profile YAML + drift counts         │
│  ├─ GET  /api/diagram   → render_svg()                        │
│  ├─ POST /api/approve-tool                                     │
│  └─ POST /api/approve-patch                                   │
└───────────────────────────────────────────────────────────────┘
        │
        ▼
  Thread resolution  ──►  chat_threads.json  (THREADS_LOCK)
  (_read_store / _resolve_thread / load_history / save_history)
        │
        ▼
┌───────────────────────────────────────────────────────────────┐
│ TIER-0 TRIAGE   router_triage.classify_tier(prompt)           │
│  1. explicit @mention overrides                               │
│  2. length override (>= 601 chars)                            │
│  3. strategy keyword table                                    │
│  4. tool keyword table                                        │
│  5. qwen2.5-3b-instruct HTTP classifier @ ROUTER_URL          │
│  6. fail-safe default                                         │
└───────────────────────────────────────────────────────────────┘
        │  returns one of: CHAT | CODE | STRATEGY
        ▼
  Tier execution  ──►  OpenAI client @ API_URL   [binding not in excerpt]
        │
        ▼
  Tool loop  ──►  tools.REGISTRY / build_system_prompt()
        │
        ▼
  Approval gate  ──►  .pending_tools/  ──►  tools/  + reload_registry()
        │
        ▼
  Patch apply  ──►  repo_map{lab-runner, homelab-iac}  ──► [TRUNCATED]
        │
        ✗  Git commit/push, SHA-256 RAG sync, OtterWiki curation
           are NOT present in the supplied source.
```

---

## Stage 1 — Ingress

### Application object and static surface

`web.py` builds a single FastAPI application at import time:

```python
app = FastAPI(title="Raphael")
app.mount("/static", StaticFiles(directory=STATIC_DIR), name="static")
```

`STATIC_DIR` is `BASE_DIR / "static"`, where `BASE_DIR = Path(__file__).resolve().parent`. The directory is created eagerly with `STATIC_DIR.mkdir(exist_ok=True)` at module import, so a missing static folder is self-healing on first boot.

Two routes serve the client shell directly rather than through the mount:

- `GET /` returns `FileResponse(STATIC_DIR / "index.html")`.
- `GET /sw.js` returns `FileResponse(STATIC_DIR / "sw.js", media_type="application/javascript", headers={"Service-Worker-Allowed": "/"})`.

The `Service-Worker-Allowed: /` header is what permits a service worker registered at the site root to be served from `/sw.js`. This is the PWA/offline entry point.

### Request contracts

Pydantic models define the ingress payloads visible in the excerpt:

| Model | Fields | Purpose |
|---|---|---|
| `ChatReq` | `prompt: str`, `thread_id: Optional[str] = None` | Chat turn submission |
| `ThreadCreateReq` | `title: Optional[str] = None` | New thread creation |
| `ThreadUpdateReq` | `title: str` | Thread rename |
| `ApproveReq` | `tool_name: str` | Activate a staged tool |
| `ApprovePatchReq` | `patch_id: str`, `action: str = "apply"` | Apply or discard a staged patch |
| `TTSReq` | `text: str` | Text-to-speech request |

`File`, `Form`, and `UploadFile` are imported from FastAPI, and `re` is imported from the stdlib, but the endpoints that consume them fall past the truncation point.

### The model client

A single module-level OpenAI SDK client is constructed at import:

```python
client = OpenAI(
    base_url=API_URL,
    api_key="none",
    default_headers={"Accept-Encoding": "identity"},
    timeout=300.0,
)
```

Three details matter operationally:

1. **`api_key="none"`** — the client is pointed at a local, unauthenticated OpenAI-compatible endpoint. The key exists only to satisfy the SDK's constructor.
2. **`Accept-Encoding: identity`** — responses are requested uncompressed. For a streaming token feed this avoids chunked-encoding interaction with the proxy path.
3. **`timeout=300.0`** — a five-minute ceiling, appropriate for large-context generation on local hardware.

`API_URL`, `MODEL`, `ORIN_HOST`, `ORIN_LLM_URL`, and `ROUTER_URL` are all imported from `config`. **Their literal values are not in the supplied context**, so no host, port, or model binding is asserted on this page.

### Context budget

```python
CTX_LIMIT = int(os.getenv("CTX_LIMIT", "24576"))
```

The context window ceiling is environment-configurable with a default of **24576 tokens**. The excerpt does not show where `CTX_LIMIT` is consumed (history trimming or prompt assembly), so only its declaration and default are documented.

---

## Stage 2 — Thread Resolution and the History Window

Conversation state is a JSON document, not a database.

### Storage paths

| Constant | Value | Notes |
|---|---|---|
| `HISTORY_JSON` | `BASE_DIR / "chat_history.json"` | Legacy single-thread store |
| `THREADS_JSON` | `Path(os.getenv("THREADS_STORE_PATH", str(BASE_DIR / "chat_threads.json")))` | Current multi-thread store |
| `MAX_HISTORY` | `16` | Messages retained per thread |
| `THREADS_LOCK` | `threading.Lock()` | Serializes all store reads/writes |

### Read path — `_read_store()`

Acquires `THREADS_LOCK`, then:

1. If `THREADS_JSON` exists and parses to a `dict` with a truthy `"threads"` key, return it.
2. Otherwise, attempt a **legacy migration**: read `HISTORY_JSON`, take the last `MAX_HISTORY` entries, and wrap them into a fresh thread titled `"General Operations"`.
3. Persist the newly built store to disk and return it.

Any parse exception at either step is swallowed, so a corrupt store degrades to a fresh default thread rather than a 500.

### Thread object shape — `_new_thread_obj()`

```python
{
  "id": uuid.uuid4().hex[:10],
  "title": title.strip() or "New Directive",
  "created_at": now,
  "updated_at": now,
  "messages": list(messages or []),
}
```

IDs are 10 hex characters from a UUID4. Timestamps are `time.time()` floats.

### Resolution — `_resolve_thread()`

The fallback ladder is: explicit `thread_id` → `store["active_id"]` → first thread in insertion order (and `active_id` is rewritten to it) → create a brand-new `"General Operations"` thread. This guarantees the function always returns a usable thread dict.

### Write path — `save_history()`

```python
t["messages"] = list(msgs)[-MAX_HISTORY:]
t["updated_at"] = time.time()
```

The message list is **hard-truncated to the last 16 entries on every write**. There is no archival path in the excerpt — messages beyond the window are simply dropped.

Auto-titling fires only when the current title is still one of the two placeholders `"New Directive"` or `"General Operations"`, and only when `auto_title_from` is non-empty and does not start with `/` (so slash-commands never become titles). The title is whitespace-collapsed and cut to 42 characters with a trailing `...` if truncated.

Finally `store["active_id"] = t["id"]` and `_write_store(store)` rewrites the **entire** JSON file.

### Thread CRUD endpoints

| Endpoint | Behaviour |
|---|---|
| `GET /api/threads` | Returns `active_id` plus summaries sorted by `updated_at` descending; each summary carries `id`, `title`, `updated_at`, `message_count` |
| `POST /api/

---
*Auto-curated by Raphael (`agx-orin`) from Git on 2026-12-06 07:41 UTC.*
