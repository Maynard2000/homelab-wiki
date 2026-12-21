# Raphael Web Control Plane: Modes (Agent, Brainstorm, Raw) & Wizards

## Purpose & Architecture

The Raphael Control Plane is a FastAPI-backed web harness (`web.py`) that serves as the single browser entry point for all homelab operations. It decouples two orthogonal concerns: **compute node selection** (which LLM endpoint handles inference) and **operating mode** (how the harness behaves). This separation lets you route the same prompt to different GPU nodes or change the agent's behavior without touching infrastructure config.

The frontend (`static/index.html`) is a single-page app with a sidebar for thread management, a HUD header showing live Git commit state, and exclusive workspace tabs (`Chat`, `Machines`, `Mailbox`). Mode and node selections persist in `localStorage` under keys `raphael_mode` and `raphael_node`.

### Operating Modes

| Mode | Behavior |
|------|----------|
| **Agent** (default) | Full capability gate, tool registry, four-zone KV prompt prefixes, staging/approval gates (`STAGED_PATCH`, `STAGED_TOOL`) |
| **Brainstorm** | No capability gate, no cluster tools; lightweight conversational prompt focused on architecture and trade-offs |
| **Raw** | Stateless benchmark; clears history, skips system prompts and KV/RAG preambles for isolated `tok/s` measurement |

In `harness_fsm.py`, the `_phase_plan` function enforces this: when `op_mode` is `"brainstorm"` or `"raw"`, the gate is forced to `{"intent": "REASONING", "matched_tools": [], "mutating": False}`, bypassing all tool evaluation. Only `"agent"` mode runs `evaluate_capability_gate()` and can trigger mutating tool approval flows.

### Compute Node Routing

The `target_node` parameter bypasses the automatic tier classifier (`classify_tier()`) and routes directly to a specific `llama-server` endpoint. Available nodes are exposed via `GET /api/nodes`:

| Node ID | Label |
|---------|-------|
| `auto` | Auto (tier-based routing) |
| `orin-nano` | Nano (3B) |
| `z170n` | 1080 Ti (7B) |
| `agx-orin` | AGX Orin (35B) |
| `agx-orin-think` | AGX Think |

Custom endpoints are supported via `EXTRA_LLM_NODES` JSON in `.env`, parsed by `config.py`'s `get_extra_llm_nodes()`.

## Configuration & Components

### Strategist Escalation

The `_needs_strategist()` function in `web.py` decides whether to route a prompt to a larger model. Triggers include: explicit `@32b`, `@35b`, `@strategist`, or `@think` tags; prompts ≥ 601 characters; or keyword matches (`architect`, `refactor`, `surgery`, `multi-file`, `diagnose`, `root cause`, `strategy`, `design`, `ansible`, `playbook`, `systemd`). The `@14b` and `@tactician` tags explicitly *prevent* escalation.

### Confirmation Gate

In Agent mode, mutating tools require explicit user confirmation before execution. The system checks for confirmation words: `yes`, `confirm`, `confirmed`, `proceed`, `go ahead`, `do it`, `execute`, `approved`, `@force`. Without these, the harness returns a staging prompt listing the matched tools rather than executing them.

### Visual Mode Themes

The frontend binds `document.body.dataset.mode` to CSS custom properties:

| Mode | Theme Colors |
|------|-------------|
| Agent | Static Gold (`#d4af37`) |
| Brainstorm | Cyan (`#00f0ff`) + Neon Purple (`#b829ff`) conic-gradient border chaser |
| Raw | Emerald (`#10b981`) + Deep Forest Green (`#064e3b`) border chaser |

### Wizards

The sidebar exposes a **Wizards** button that opens a modal (`wizard_modal.css`). Wizards are workflow-driven provisioning tools. The `provision_pi_netboot.py` workflow (`"Universal Node Netboot Wizard (Pi & x86)"`) demonstrates the pattern: it accepts structured fields (hostname, MAC, architecture, inventory group, IP, Pi serial), validates them, checks for hostname collisions in `~/homelab-iac/inventory.ini`, reserves DHCP via Pi-hole, stages PXE OS images, and auto-enrolls the node upon boot.

## Deployment & Wiring

### Ports & Endpoints

The FastAPI app serves:
- `GET /api/nodes` — lists available LLM compute nodes
- `GET /api/ui/versions` — returns live Git commit hash and subject for the `#liveCommitBadge`
- Chat endpoint accepts `ChatReq` with `mode`, `target_node`, and message payload

### Frontend Structure

The `index.html` loads three stylesheets (`raphael.css`, `profiles.css`, `wizard_modal.css`) and supports PWA installation via `manifest.json`. The sidebar provides access to Profiles, Wizards, and Projects modals. On mobile (≤ 768px), the sidebar auto-closes when opening modals.

### Workflow Execution

Provisioning workflows like `provision_pi_netboot.py` run via SSH to the PXE host (`PXE_HOST` from `config.py`) using `SSH_KEY_PATH` and `SSH_USER`. The `_netboot_helper.py` module provides shared utilities (`_ssh_pxe`, `suggest_node_fields`). Pending nodes are tracked in `.pending_nodes.json` at the project root.

### Turn State & Telemetry

Each conversation turn creates a `TurnState` dataclass tracking: `task_id`, `op_mode`, `node_sel`, `gate` evaluation results, `tools_ran`, `consecutive_errors`, `ctx_used`/`ctx_limit`, `tps` (tokens per second), and `kv_meta`. The `_commit_turn` function appends history, computes context utilization percentage, and returns metrics in the response payload.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|-----------|
| **PXE** | Preboot Execution Environment — network boot protocol allowing machines to load an OS without local storage |
| **KV** | Key-Value — refers to the KV prompt prefix system (four-zone prefix) that structures context for the LLM |
| **RAG** | Retrieval-Augmented Generation — technique that injects relevant documents into the prompt before inference |
| **PWA** | Progressive Web App — a web app installable to a device's home screen with offline capabilities |
| **HUD** | Heads-Up Display — the persistent header bar showing status, commit info, and navigation |
| **MAC** | Media Access Control — unique hardware address assigned to network interfaces |
| **TFTP** | Trivial File Transfer Protocol — simple protocol used by PXE to transfer boot files |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses to devices on a network |
| **SPI** | Serial Peripheral Interface — (not directly used here, but relevant to Pi hardware) |
| **Capability Gate** | The evaluation function that determines whether a user prompt maps to available tools and whether those tools are mutating (requiring approval) |
| **Staging Gate** | Safety mechanism that pauses mutating tool execution until the user explicitly confirms |
| **Tier Classifier** | Automatic routing logic (`classify_tier()`) that selects the smallest capable LLM node based on prompt complexity |
| **Strategist** | A larger model (32B/35B) escalated to for complex multi-step reasoning tasks |
| **tok/s** | Tokens per second — inference throughput metric used to benchmark node performance |
| **Conic-gradient border chaser** | CSS animation technique using `@property` to create a rotating gradient border, used as a visual mode indicator |

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:07 AM EST.*
