# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The [Raphael](/glossary#raphael) Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

The backend is a FastAPI application (`web.py`) that receives chat requests containing two orthogonal parameters:

- **`target_node`** — routes to a specific `llama-server` endpoint or lets the tier classifier decide.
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

**Agent (Default):** Runs `evaluate_capability_gate()` to classify intent (`REASONING`, `ACTION_AVAILABLE`). Loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `apply_four_zone_prefix()`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tools require explicit confirmation words (`yes`, `confirm`, `proceed`, `@force`, etc.) before execution.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Selection

The `/api/nodes` endpoint returns available LLM targets:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Selecting a specific node bypasses `classify_tier()` and routes directly to the target `llama-server` endpoint. The `_needs_strategist()` function auto-escalates to the 35B model when prompts exceed 601 characters, contain trigger keywords (`architect`, `refactor`, `diagnose`, `root cause`, `ansible`, `playbook`, `systemd`), or include explicit `@32b`, `@35b`, `@strategist`, or `@think` directives.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static Gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) sinusoidal conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) sinusoidal border chaser.

### Wizards & Sidebar Tools

The sidebar exposes four workspace tools: **Profile**, **Wizards**, **Projects**, and **Digest** (ingest modal). The Wizards modal (`wizard_modal.css`) launches guided provisioning workflows such as `provision_pi_netboot`, which auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls nodes upon boot.

### Finite State Machine (`harness_fsm.py`)

The `TurnState` dataclass tracks per-turn metadata: `task_id`, `op_mode`, `node_sel`, `gate` classification, `tools_ran`, `ctx_used`, `tps`, and `reply`. The `_phase_plan()` function enforces mode-specific behavior — brainstorm/raw modes skip tool evaluation entirely, while agent mode checks for pending actions and confirmation state before proceeding.

## 3. Deployment & Wiring

### Ports & Endpoints

The FastAPI app exposes:

- `POST /api/chat` — main chat endpoint accepting `message`, `mode`, `target_node`, `thread_id`.
- `GET /api/nodes` — returns the dynamic node list including custom `EXTRA_LLM_NODES` from `.env`.
- `GET /api/ui/versions` — returns live Git commit metadata (`head` field with short hash + subject).

### Frontend Static Assets

Served from `static/`: `index.html`, `app.js`, `raphael.css`, `profiles.css`, `wizard_modal.css`, `ingest_modal.js`, `mailbox.js`, `ui_version.js`. The manifest (`manifest.json`) and icons enable PWA installation on mobile.

### Dynamic Custom Endpoints

`config.py` provides `get_extra_llm_nodes()` which parses optional `EXTRA_LLM_NODES` JSON from `.env`, supporting custom `id`, `label`, `url`, `model`, `api_key`, and `max_tokens` fields. These appear dynamically in the node selector without code changes.

### Thread Persistence

Conversation threads are managed via `append_history()` with auto-title generation from the first user message. The sidebar (`#threadList`) renders active memory threads; `createNewThread()` starts a fresh directive. The `liveCommitBadge` in the HUD header displays the current Git commit hash and subject line.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **PWA** | Progressive Web App — a website installable to a device's home screen with offline capabilities |
| **PXE** | Preboot Execution Environment — network boot protocol for provisioning machines without local storage |
| **KV** | Key-Value — refers to the KV cache in transformer models; `kv_prompt_bridge` manages prompt structure |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM prompts with relevant documents from a knowledge base |
| **TTL** | Time-To-Live — not used here, but commonly a cache expiry duration |
| **HUD** | Heads-Up Display — the persistent header bar showing status, commit info, and controls |
| **FSM** | Finite State Machine — a computational model with defined states and transitions (here, `harness_fsm.py`) |
| **MAC** | Media Access Control — unique hardware address for network interfaces |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically on a network |
| **API** | Application Programming Interface — HTTP endpoints the frontend calls to interact with the backend |
| **CSS** | Cascading Style Sheets — styling language controlling visual appearance |
| **JSON** | JavaScript Object Notation — lightweight data format for structured information exchange |
| **PXE_HOST** | The machine running the PXE/TFTP/DHCP services for netboot provisioning |
| **REGISTRY** | The Python dictionary of all available tools the agent can invoke |
| **tok/s** | Tokens per second — throughput metric for LLM inference speed |
|

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:50 AM EST.*
