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
┌───────────────────────────────────────────────────────────────────┐
│ FastAPI app  (app = FastAPI(title="Raphael"))                     │
│  ├─ GET  /            → static/index.html                        │
│  ├─ GET  /sw.js       → static/sw.js                             │
│  ├─ GET  /static/*    → StaticFiles mount                        │
│  ├─ GET  /api/profiles → profile YAML + drift counts             │
│  ├─ <profile_router>  → profile_routes (routes not in excerpt)   │
│  ├─ GET/POST/PATCH/DELETE /api/threads[/{id}]                    │
│  ├─ GET  /api/diagram → render_svg()                             │
│  ├─ POST /api/approve-tool                                       │
│  └─ POST /api/approve-patch                                      │
└───────────────────────────────────────────────────────────────────┘
        │
        ▼
  Thread resolution  ──►  chat_threads.json  (THREADS_LOCK)
  (_read_store / _resolve_thread / load_history / save_history)
        │
        ▼
┌───────────────────────────────────────────────────────────────────┐
│ TIER-0 TRIAGE   router_triage.classify_tier(prompt)               │
│  1. @mention overrides  (@router/@3b → CHAT,                      │
│     @14b/@tactician → CODE,                                       │
│     @32b/@35b/@strategist/@think → STRATEGY)                     │
│  2. length override    (len(prompt) >= 601 → STRATEGY)            │
│  3. strategy keyword table → STRATEGY                             │
│  4. tool keyword table   → CODE                                   │
│  5. qwen2.5-3b-instruct HTTP classifier @ ROUTER_URL

---
*Auto-curated by Raphael (`agx-orin`) from Git on 2026-12-06 08:05 UTC.*
