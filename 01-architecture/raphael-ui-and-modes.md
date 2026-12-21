# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## 1. Purpose & Architecture

The Raphael Control Plane is the primary web interface for the homelab AI harness. It decouples **compute node selection** (which [LLM](/06-learning/how-rag-works) handles the request) from **operating behavior** (how the harness processes that request). This separation lets the operator switch between autonomous tool execution, conversational ideation, and stateless benchmarking without reconfiguring infrastructure.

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

**Agent (Default):** Runs `evaluate_capability_gate()` against the user query and prior conversation context. If the gate detects a mutating action (`ACTION_AVAILABLE` + `mutating: true`), the harness enforces a staging/approval workflow — the user must reply with a confirmation word (`yes`, `confirm`, `proceed`, `execute`, `approved`, `@force`, etc.) before the tool executes. The full tool catalog (`REGISTRY`) is loaded, four-zone KV prompt prefixes are applied, and conversation history is persisted across turns.

**Brainstorm:** Bypasses the capability gate entirely (`gate = {"intent": "REASONING", "matched_tools": [], "mutating": False}`). All cluster tools are disabled. A lightweight conversational system prompt focuses on architecture, trade-offs, and conceptual clarity without unprompted code dumps. History is still persisted so multi-turn ideation works.

**Raw (Stateless Benchmark):** Clears conversation history (`llm_saved = []`), skips system prompts (`history = []`), and disables KV/RAG preambles. This isolates single-turn latency and `tok/s` benchmarks across nodes — no context bleed, no tool overhead.

### Compute Node Selection

The `target_node` parameter routes requests to specific `llama-server` endpoints, bypassing the `classify_tier()` triage when set to anything other than `auto`.

| Node ID | Label | Role |
|---------|-------|------|
| `auto` | Auto | Tier classifier decides |
| `orin-nano` | Nano (3B) | Fast triage / simple queries |
| `z170n` | 1080 Ti (7B) | Mid-tier general purpose |
| `agx-orin` | AGX Orin (35B) | Heavy reasoning |
| `agx-orin-think` | AGX Think | Strategist / deep analysis |

Custom endpoints can be added via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `get_extra_llm_nodes()` in `config.py`. Each entry supports `id`, `label`, `url`, `model`, `api_key`, and `max_tokens`. The `GET /api/nodes` endpoint returns the merged list for the frontend dropdown.

### Strategist Routing

The `_needs_strategist()` function auto-escalates to the larger model when: the prompt exceeds 600 characters, contains `@32b`, `@35b`, `@strategist`, or `@think` tags, or includes trigger keywords like "architect", "refactor", "root cause", "ansible", "playbook", or "systemd". Explicit `@14b` or `@tactician` tags suppress escalation.

### Visual Themes

Each mode drives a distinct CSS theme via `document.body.dataset.mode`:

- **Agent:** Static gold (`#d4af37`) accent.
- **Brainstorm:** Cyan (`#00f0ff`) + neon purple (`#b829ff`) sinusoidal `@property` conic-gradient border chaser.
- **Raw:** Emerald (`#10b981`) + deep forest green (`#064e3b`) sinusoidal border chaser.

### Wizards & Profiles

The sidebar exposes **Profile**, **Wizards**, **Projects**, and **Digest** buttons. The Wizards modal (`wizard_modal.css`) launches structured provisioning workflows. One implemented wizard is `provision_pi_netboot` — a Universal Node Netboot Wizard that auto-detects plugged-in hardware, AI-fills naming and IP conventions, reserves Pi-hole DHCP leases, stages PXE OS images, and auto-enrolls upon boot. It accepts fields for hostname, architecture (`arm64`/`x86_64`), Ansible inventory group, MAC address, IP address, and Pi serial number.

## 3. Deployment & Wiring

### Ports & Endpoints

The [FastAPI](/06-learning/how-rag-works) app exposes:

- `POST /api/chat` — main chat endpoint accepting `ChatReq` with `message`, `mode`, `target_node`, and `thread_id`.
- `GET /api/nodes` — returns the merged LLM node list (built-in + custom).
- `GET /api/ui/versions` — returns live Git commit metadata (`head` field with short hash and subject).

### Frontend Wiring

The `index.html` loads `raphael.css`, `profiles.css`, and `wizard_modal.css`. The HUD header displays the live commit badge (`#liveCommitBadge`) and core state pill. The sidebar (`#threadSidebar`) lists active memory threads, background daemons, and workspace navigation. On mobile (`≤768px`), the sidebar collapses behind a toggle button with a backdrop overlay.

### State Machine (`harness_fsm.py`)

The `TurnState` dataclass tracks per-turn metadata: `task_id`, `op_mode`, `node_sel`, `gate` evaluation results, `tools_ran`, `ctx_used`, `tps` (tokens per second), and `reply`. The `_phase_plan()` function evaluates the capability gate based on mode — brainstorm and raw modes short-circuit to `REASONING` intent, while agent mode checks for pending actions and confirmation words. The `_commit_turn()` function persists the conversation, appends an action receipt if tools ran, and returns metrics (TPS, context usage percentage, elapsed time).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **API** | Application Programming Interface — how the frontend talks to the backend. |
| **CSS** | Cascading Style Sheets — the styling language controlling visual themes. |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses on the network. |
| **FastAPI** | Python web framework used for the Raphael backend server. |
| **FSM** | Finite State Machine — the turn-processing state machine in `harness_fsm.py`. |
| **HUD** | Heads-Up Display — the header bar showing status, commit, and controls. |
| **KV** | Key-Value — refers to KV cache or KV prompt prefixes for context injection. |
| **LLM** | Large Language Model — the AI models (3B–35B parameters) running on nodes. |
| **PXE** | Preboot Execution Environment — network boot protocol for provisioning nodes. |
| **RAG** | Retrieval-Augmented Generation — injecting external knowledge into prompts. |
| **TLP** | Tokens Per Second — benchmark metric for LLM

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:52 AM EST.*
