# Lab-Runner Tool Catalog

## Overview

The **Lab-Runner** is the AI-assisted orchestration layer for this homelab. It provides a suite of tools that an LLM agent can invoke to inspect, audit, and manage cluster nodes over SSH. The system supports dynamic LLM node routing, mode-aware auto-routing, a 4-zone KV-cache architecture, and hardened tool-parsing with retry caps.

Recent development has added an **autonomous root-cause service ticket engine**, a **180-second background hang-watchdog** wired into task heartbeats, and a verified **`reset_sandbox`** tool for immutable overlayroot resets. Smart routing logic sends heavy tasks to `agx-orin` with 65K context while skipping tools on policy questions.

The harness itself runs a **4-phase state machine** — PLAN → VALIDATE → EXECUTE → UPDATE_STATE — ensuring every tool invocation is planned, safety-checked, executed, and logged before the next cycle begins.

---

## Installed Tools

The following tools are registered and available to the agent harness:

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only baseline & disk audit on a target node |
| `inspect_docker` | Read-only Docker inspection over SSH |
| `cluster_health` | Fast read-only health check across all nodes |
| `cluster_temps` | CPU & GPU temperatures (°C) across all nodes |
| `cluster_uptime` | Uptime and 1-min load average across all nodes |
| `create_tool` | Scaffold a new tool (only on explicit user request) |
| `discover_nodes` | LAN scan for SSH-accessible nodes; updates inventory |
| `fetch_url` | Fetch and extract readable plain text from a URL |
| `read_inventory` | Read and return the current cluster inventory state |
| `reset_sandbox` | Immutable overlayroot reset with boot-timestamp verification |
| `code_audit_indexer` | Audit a source file across cluster nodes |

---

## Tool Details

### `inspect_docker`

Runs read-only Docker inspection over SSH on a target cluster node. It resolves the target hostname against `~/lab-runner/inventory.json`, then executes Docker commands remotely.

- **Args:** `hostname` (required), `container` (optional — omit unless a specific container is named), `tail` (int, default 50 recent log lines)
- **Safety:** Container names are validated against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection.
- **Source:** `lab-runner/tools/inspect_docker.py`

### `code_audit_indexer`

Audits a source file across cluster nodes, building an index for cross-node code review.

- **Source:** `lab-runner/tools/code_audit_indexer.py`

### `reset_sandbox`

Performs an immutable overlayroot reset with boot-timestamp verification, ensuring the node returns to a known-good state.

### `discover_nodes`

Scans the LAN for SSH-accessible nodes and updates the cluster inventory automatically.

---

## Harness Architecture

### 4-Phase State Machine

Every tool invocation passes through four phases:

1. **PLAN** — The LLM proposes a tool call with arguments.
2. **VALIDATE** — Arguments are checked against schemas, safety invariants, and policy rules. The `TOOL SAFETY INVARIANT` is synced with `harness_policy.MUTATING_TOOLS` to ensure mutating tools are gated.
3. **EXECUTE** — The validated tool runs (SSH, local, or API call).
4. **UPDATE_STATE** — Results are logged, inventory may update, and the next cycle begins.

### Watchdog & Ticket Engine

- A **180-second background hang-watchdog** monitors task heartbeats. If a task stalls, a 2-stage abort fires.
- The **ticket engine** generates root-cause service tickets with deduplication, max-seq IDs, and secret redaction to prevent credential leakage.

### RAG Sync Pipeline

- `sync_rag` includes OtterWiki and sends deleted document paths during incremental syncs.
- Qdrant is synced on every commit to keep the vector store current.
- `rag_search` stays inline when verified lessons match, avoiding unnecessary round-trips.

### Wiki Planner

The `_wiki_planner.py` module reads IaC docs from `docs/` and service subjects, then parses `profile_infra.yaml` to enumerate nodes. Each node's hostname is sanitized for safe file references.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **LLM** | Large Language Model | The AI agent that drives tool selection and orchestration |
| **SSH** | Secure Shell | Protocol used by tools to remotely inspect and manage cluster nodes |
| **LAN** | Local Area Network | The network `discover_nodes` scans to find accessible machines |
| **KV-cache** | Key-Value Cache | 4-zone architecture that stores LLM attention state for faster inference across turns |
| **RAG** | Retrieval-Augmented Generation | Pipeline that syncs docs into Qdrant so the agent can ground answers in real lab data |
| **IaC** | Infrastructure as Code | The `profile_infra.yaml` and docs directory that define cluster topology declaratively |
| **Docker** | Container runtime | `inspect_docker` queries Docker state on nodes to audit running services |
| **API** | Application Programming Interface | How tools and external services communicate programmatically |
| **URL** | Uniform Resource Locator | Target address for the `fetch_url` tool to retrieve web content |
| **LAN scan** | Network discovery sweep | Automated process to detect new nodes without manual configuration |
| **Overlayroot** | Immutable filesystem overlay | `reset_sandbox` restores nodes to a clean base layer, discarding runtime changes |
| **Heartbeat** | Periodic liveness signal | The watchdog monitors these to detect stalled tasks within 180 seconds |
| **Dedup** | Deduplication | Ticket engine avoids creating duplicate service tickets for the same root cause |
| **Secret redaction** | Credential stripping | Ensures passwords/tokens never leak into generated tickets or logs |
| **State machine** | Finite-state execution model | The 4-phase cycle (PLAN→VALIDATE→EXECUTE→UPDATE_STATE) guarantees safety gates before any action |
| **MUTATING_TOOLS** | Policy-gated tool set | Tools that change state are flagged and require stricter validation before execution |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:30 PM EST.*
