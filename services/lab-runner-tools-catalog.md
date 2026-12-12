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

Runs read-only Docker inspection over SSH on a target cluster node. It accepts a `hostname` (required, resolved from `inventory.json`), an optional `container` name (omit unless the user names a specific container), and a `tail` parameter (default 50 recent log lines). Container names are validated against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection. Node resolution reads from `~/lab-runner/inventory.json` and raises a `ValueError` if the hostname is not found.

### `code_audit_indexer`

Audits a source file across cluster nodes, building an index of code artifacts. This tool enables cross-node code review and consistency checks without manual SSH sessions.

### `reset_sandbox`

Performs an immutable overlayroot reset with boot-timestamp verification. This is a mutating tool — it is gated behind the harness's safety invariant and requires explicit confirmation before execution.

---

## Harness Architecture

### 4-Phase State Machine

Every tool invocation passes through four phases:

1. **PLAN** — The LLM proposes a tool call with arguments.
2. **VALIDATE** — The harness checks the proposal against safety policies (e.g., `harness_policy.MUTATING_TOOLS`), argument schemas, and retry caps.
3. **EXECUTE** — The validated tool runs, typically over SSH via the `_exec.run_ssh` helper.
4. **UPDATE_STATE** — Results are logged, inventory may be updated, and the conversation state advances.

### Watchdog & Ticket Engine

A **180-second background hang-watchdog** monitors task heartbeats. If a task stalls, a 2-stage abort sequence fires. The **ticket dedup** system prevents duplicate service tickets from being filed for the same root cause, using max-sequence IDs for ordering. Secret redaction ensures no credentials leak into ticket bodies.

### RAG Sync Pipeline

The `sync_rag` process keeps the vector store current:

- **OtterWiki** is included in `sync_rag` and synced to **Qdrant** on every commit.
- Deleted document paths are sent during incremental sync to remove stale vectors.
- `rag_search` runs inline when verified lessons match, providing fast retrieval without a full round-trip.

### Wiki Planner

The `_wiki_planner.py` module builds a structured knowledge map by scanning:

- All Markdown files under `docs/` (runbooks, roadmap, operations guides)
- Service subject definitions via `_service_subjects()`
- Node metadata from `profile_infra.yaml`, generating per-node wiki entries keyed by sanitized hostname

---

## Safety Invariants

The tool safety system enforces a hard boundary between **read-only** and **mutating** tools:

- **Read-only tools** (`audit_node`, `inspect_docker`, `cluster_health`, `cluster_temps`, `cluster_uptime`, `read_inventory`, `fetch_url`, `discover_nodes`) can be invoked freely.
- **Mutating tools** (`reset_sandbox`, `create_tool`) are listed in `harness_policy.MUTATING_TOOLS` and require explicit user intent before execution.
- The VALIDATE phase blocks any mutating tool call that lacks a corresponding user request in the conversation context.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The AI agent that drives Lab-Runner tool selection and execution |
| **SSH** | Secure Shell | Transport protocol used by all remote tools to reach cluster nodes |
| **RAG** | Retrieval-Augmented Generation | Pipeline that keeps the vector DB synced so the agent can ground answers in live docs |
| **KV-cache** | Key-Value Cache | 4-zone architecture that stores attention state across conversation turns, enabling long-context reasoning |
| **LAN** | Local Area Network | The network `discover_nodes` scans to find SSH-accessible machines |
| **Docker** | — (container runtime) | `inspect_docker` queries Docker containers on each node for health and logs |
| **YAML** | YAML Ain't Markup Language | Config format for `profile_infra.yaml` which defines node metadata |
| **API** | Application Programming Interface | The tool interface contract (name, description, args) exposed to the LLM |
| **IaC** | Infrastructure as Code | The `IAC_DIR` path where runbooks and infra configs live, version-controlled in Git |
| **CPU** | Central Processing Unit | Temperature and load metrics collected by `cluster_temps` and `cluster_uptime` |
| **GPU** | Graphics Processing Unit | Temperature monitored on `agx-orin` and other GPU-equipped nodes |
| **TTL** | Time-To-Live | Relevant to overlayroot resets — sandbox state expires on reboot |

**Key Concepts:**

- **Overlayroot** — A read-only root filesystem with a writable overlay layer; `reset_sandbox` wipes the overlay to return the node to a known-good state.
- **Tool Safety Invariant** — The rule that mutating tools cannot fire without explicit user intent, enforced in the VALIDATE phase.
- **Heartbeat Watchdog** — A background timer (180s) that detects hung tasks and triggers a staged abort to prevent resource leaks.
- **Ticket Dedup** — Logic that prevents the same root-cause ticket from being filed twice, using sequence IDs and content hashing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:14 PM EST.*
