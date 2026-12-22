# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The [Raphael](/glossary#raphael) Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

The backend is a FastAPI application (`web.py`) that receives chat requests containing two orthogonal parameters:

- **`target_node`** — routes to a specific `llama-server` endpoint or lets the tier classifier decide (`auto`).
- **`mode`** — selects the operating behavior (`agent`, `brainstorm`, or `raw`).

The frontend (`static/index.html`, `app.js`, `raphael.css`) renders a persistent control strip with two selector groups (`NODE` and `MODE`), persisted in `localStorage` under keys `raphael_node` and `raphael_mode`. The `<body>` element carries `data-mode`, which drives CSS custom properties for distinct visual themes per mode.

The workspace is organized into exclusive navigation tabs — **Chat**, **Machines**, **Mailbox**, and **Metrics** — toggled via `switchWorkspaceTab()`. Only one tab is visible at a time; the input dock hides when viewing Machines or Mailbox.

## 2. Configuration & Components

### Operating Modes

| Mode | Behavior | Tools | History |
|------|----------|-------|---------|
| `agent` | Full capability gate, staging/approval | Full `REGISTRY` | Persisted |
| `brainstorm` | Lightweight conversational prompt | Disabled | Persisted |
| `raw` | Stateless benchmark, no preamble | Disabled | Cleared |

**Agent (default):** Runs `evaluate_capability_gate()` from `capability_gate.py`, loads the full tool catalog (`REGISTRY` from `tools.py`), applies four-zone KV prompt prefixes via `kv_prompt_bridge.py`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the system checks for words like `yes`, `confirm`, `proceed`, `execute`, `approved`, or `@force` before allowing destructive operations.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools, applying a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Routing

The `/api/nodes` endpoint returns available LLM backends:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint (`ROUTER_URL`, `Z170N_LLM_URL`, or `ORIN_LLM_URL`). The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 600 characters, contain `@32b`/`@35b`/`@strategist`/`@think` tags, or include trigger words like "architect", "refactor", "root cause", "ansible", or "playbook".

### Dynamic Custom Endpoints

`config.py` exposes `get_extra_llm_nodes()` which parses optional `EXTRA_LLM_NODES` JSON definitions from `.env`, supporting custom `id`, `label`, `url`, `model`, `api_key`, and `max_tokens` fields. These appear dynamically in the node selector.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal `@property` conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. Wizards are modal-driven workflows (e.g., `provision_pi_netboot.py`) that accept structured parameters, validate inputs (hostname, MAC address, IP), and execute multi-step provisioning pipelines. Each wizard declares a `WORKFLOW_SPEC` with `id`, `title`, `category`, `description`, and typed `fields`.

## 3. Deployment & Wiring

### Ports & Endpoints

The [FastAPI](/glossary#fastapi) app serves on the lab-runner host. Key [API](/glossary#api) routes:

| Endpoint | Purpose |
|----------|---------|
| `POST /api/chat` | Main chat (accepts `mode`, `target_node`) |
| `GET /api/nodes` | List available LLM backends |
| `GET /api/ui/versions` | Live Git commit hash + subject |

### Turn State Machine

`harness_fsm.py` implements a `TurnState` dataclass that tracks the full lifecycle of a request: `task_id`, `op_mode`, `node_sel`, `gate` evaluation results, `history`, `tools_ran`, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function evaluates the capability gate, checks for pending actions requiring confirmation, and routes to the appropriate LLM node. The `_commit_turn()` function persists history, appends action receipts, and returns telemetry metadata (tokens/sec, context usage percentage, elapsed time).

### Frontend Architecture

The `index.html` shell includes a collapsible thread sidebar (`#threadSidebar`) with "+ New Directive" button, homelab links, workspace tool buttons, background daemon status, and active memory threads. The HUD header displays the Raphael Core orb with state indicator (`STANDBY`, active), live commit badge (`#liveCommitBadge`), and the mode/node control strip. The `Machines` tab uses a pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads on swipe. The `Metrics` tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.

### PWA & Mobile

The app ships as a Progressive Web App with `manifest.json`, `apple-mobile-web-app-capable`, and `apple-mobile-web-app-status-bar-style: black-translucent`. The viewport meta includes `viewport-fit=cover` for notch-safe rendering.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **Raphael** | The homelab AI harness and its web control plane |
| **LLM** | Large Language Model — the AI model that generates responses |
| **KV** | Key-Value — refers to the KV cache in transformer models; also "KV prompt bridge" for structured prompt formatting |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents to ground LLM responses |
| **PWA** | Progressive Web App — a web app installable to a device's home screen |
| **PXE** | Preboot Execution Environment — network booting protocol for provisioning bare-metal nodes |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **TTL** | Time To Live — not used here, but commonly relevant in networking |
| **API** | Application Programming Interface — HTTP endpoints the frontend calls |
| **CSS** | Cascading Style Sheets — the styling

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:17 PM EST.*
