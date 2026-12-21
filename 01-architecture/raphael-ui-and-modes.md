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

**Agent (Default):** Runs `evaluate_capability_gate()` from `harness_fsm.py`, loads the full tool catalog (`REGISTRY`), applies four-zone KV prompt prefixes via `kv_prompt_bridge`, and enforces staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`). Mutating tool calls require explicit confirmation — the operator must include a confirmation word (`yes`, `confirm`, `proceed`, `@force`, etc.) before the harness executes.

**Brainstorm:** Disables `evaluate_capability_gate()` and all cluster tools. Applies a lightweight conversational system prompt focused on architecture, trade-offs, and conceptual clarity without unprompted code dumps. The gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles so single-turn latency and `tok/s` benchmarks across nodes are isolated.

### Compute Node Selection

The `target_node` parameter bypasses the automatic tier classifier (`classify_tier()`) when set to a specific node. Available nodes are served by `GET /api/nodes`:

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier reasoning |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Extended chain-of-thought |

Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supports `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`.

### Strategist Routing

The function `_needs_strategist(prompt)` escalates to the larger model when:
- Prompt length ≥ 601 characters
- Contains trigger keywords: `architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`
- Explicitly tagged with `@32b`, `@35b`, `@strategist`, or `@think`

Tags `@14b` and `@tactician` force the smaller model regardless.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

| Mode | Primary Color | Accent | Border Effect |
|------|---------------|--------|---------------|
| Agent | Gold `#d4af37` | — | Static |
| Brainstorm | Cyan `#00f0ff` | Purple `#b829ff` | Conic-gradient chaser |
| Raw | Emerald `#10b981` | Forest `#064e3b` | Conic-gradient chaser |

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizards modal (`wizard_modal.css`) launches guided workflows such as `provision_pi_netboot` — a Universal Node Netboot Wizard that auto-detects hardware, AI-fills naming/IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot.

## 3. Deployment & Wiring

### Turn Lifecycle (harness_fsm.py)

Each chat request creates a `TurnState` dataclass tracking: `task_id`, `q` (query), `thread_id`, `op_mode`, `node_sel`, `gate` evaluation, `history`, `tools_ran`, `ctx_used`, `tps`, and `reply`. The FSM phases through:

1. **`_phase_plan`** — Evaluates the capability gate (or forces REASONING for brainstorm/raw), checks for pending actions awaiting confirmation.
2. **Tool execution** — Runs matched tools from `REGISTRY`, appends action receipts.
3. **`_commit_turn`** — Persists history via `append_history()`, sets pending actions, computes telemetry metadata (tokens/sec, context usage percentage, elapsed time), and optionally pushes notifications.

### Key Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/nodes` | GET | List available LLM nodes |
| `/api/ui/versions` | GET | Live git commit hash + subject |
| `/api/chat` | POST | Main chat completion (mode + node) |

### Frontend Wiring

- `localStorage` keys `raphael_node` and `raphael_mode` persist operator selections across sessions.
- `switchWorkspaceTab()` toggles exclusive tab visibility and hides `.dock-wrap` on Machines/Mailbox tabs.
- The `Machines` tab uses a pull-down refresh banner (`#machinesPullHint`) with `overscroll-behavior-y: contain` to prevent browser reloads on swipe.
- The `Metrics` tab initializes node channels and 1 Hz telemetry immediately upon opening via `toggleScopePanel()`.
- A live commit badge (`#liveCommitBadge`) in the HUD header displays the current git hash and subject line.

### Thread Sidebar

The sidebar (`#threadSidebar`) manages multi-thread conversations under "ACTIVE MEMORY THREADS", with a `+ New Directive` button. It also hosts homelab links (`#homelabLinksBox`) and workspace tool buttons. On mobile (≤768px), the sidebar auto-closes when opening modals.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FSM** | Finite State Machine — a computational model that moves through discrete states based on inputs; here it governs the turn lifecycle. |
| **KV** | Key-Value — refers to the KV cache in transformer inference (stored attention keys/values) or the four-zone KV prompt prefix system. |
| **PXE** | Preboot Execution Environment — a protocol for booting machines over the network without a local OS. |
| **RAG** | Retrieval-Augmented Generation — augmenting LLM prompts with retrieved context from a knowledge base. |
| **TTL** | Time-To-Live — not directly used here, but relevant to DHCP lease reservations in the netboot

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:54 AM EST.*
