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

- **Args:** `hostname` (required), `container` (optional — omit unless user names a specific container), `tail` (default 50 log lines)
- **Safety:** Container names are validated against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection.
- **Data flow:** Reads inventory → resolves node IP/credentials → SSHs to node → runs `docker inspect` / `docker logs`.

### `code_audit_indexer`

Audits a source file across cluster nodes, building an index of code presence and versions. Useful for verifying that IaC playbooks or service code are deployed consistently.

### `reset_sandbox`

Performs an immutable overlayroot reset with boot-timestamp verification. This is a **mutating** tool — it changes node state — and is governed by the `harness_policy.MUTATING_TOOLS` safety invariant. The tool verifies the boot timestamp post-reset to confirm the overlay was cleanly applied.

---

## Harness Architecture

### 4-Phase State Machine

Every tool invocation passes through four phases:

1. **PLAN** — The LLM proposes a tool call with arguments.
2. **VALIDATE** — The harness checks the call against safety policies (e.g., mutating-tool gates, argument schema validation).
3. **EXECUTE** — The tool runs (SSH command, local operation, etc.).
4. **UPDATE_STATE** — Results are logged, inventory may be updated, and the conversation state advances.

This ensures no tool fires without a safety check, and every action is auditable.

### Watchdog & Ticket Engine

- A **180-second background hang-watchdog** monitors task heartbeats. If a tool stalls beyond the threshold, a 2-stage stall abort fires (warning → kill).
- The **ticket engine** autonomously generates root-cause service tickets with deduplication, max-sequence IDs, and secret redaction to prevent credential leakage in ticket bodies.

### RAG Sync Pipeline

Recent commits added incremental `sync_rag` that sends deleted document paths, includes OtterWiki in sync, and syncs Qdrant on every commit. The `rag_search` tool stays inline when verified lessons match, reducing unnecessary round-trips.

---

## Safety Invariants

The `TOOL SAFETY INVARIANT` is synced with `harness_policy.MUTATING_TOOLS`. Any tool classified as mutating (like `reset_sandbox`) requires explicit validation before execution. Read-only tools (`audit_node`, `cluster_health`, `inspect_docker`, etc.) bypass this gate but still pass through VALIDATE for argument schema checks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The AI agent that decides which tools to invoke and in what order. |
| **SSH** | Secure Shell | Protocol used to remotely execute commands on cluster nodes. |
| **KV-cache** | Key-Value Cache | GPU memory cache for transformer attention; the 4-zone architecture manages context windows across nodes. |
| **IaC** | Infrastructure as Code | Declarative configs (YAML, Ansible) that define desired node state; Lab-Runner audits against these. |
| **RAG** | Retrieval-Augmented Generation | Pattern where the LLM retrieves relevant documents before answering; `sync_rag` keeps the vector store fresh. |
| **LAN** | Local Area Network | The homelab's private network that `discover_nodes` scans for SSH-accessible machines. |
| **Docker** | — (container platform) | `inspect_docker` queries running containers on nodes to verify service health. |
| **Qdrant** | — (vector DB) | Stores embeddings for RAG retrieval; synced on every commit to stay current. |
| **CPU** | Central Processing Unit | Temperature and load metrics collected by `cluster_temps` and `cluster_uptime`. |
| **GPU** | Graphics Processing Unit | Temperature monitored on `agx-orin` and other GPU-equipped nodes. |
| **overlayroot** | — (Linux mechanism) | Immutable root filesystem overlay; `reset_sandbox` restores nodes to a known-good state via this mechanism. |
| **YAML** | YAML Ain't Markup Language | Config format used for `profile_infra.yaml` and IaC definitions. |
| **regex** | Regular Expression | Pattern-matching used to validate container names and prevent command injection. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:54 AM EST.*
