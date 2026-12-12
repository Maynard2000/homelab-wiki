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

Runs read-only Docker inspection over SSH on a target cluster node. It resolves the target hostname against `inventory.json`, then executes safe Docker commands remotely.

- **Args:** `hostname` (required), `container` (optional — omit unless user names a specific container), `tail` (default 50 log lines)
- **Safety:** Container names are validated against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection
- **Node resolution:** Looks up the hostname in `~/lab-runner/inventory.json` and retrieves SSH connection details

### `code_audit_indexer`

Audits a source file across cluster nodes, building an index of code presence and versions. Useful for tracking which services are deployed where.

### `reset_sandbox`

Performs an immutable overlayroot reset with boot-timestamp verification. This is a **mutating** tool — it changes node state and is gated behind the harness safety policy.

---

## Harness Architecture

### 4-Phase State Machine

Every tool invocation flows through four phases:

1. **PLAN** — The LLM proposes a tool call with arguments
2. **VALIDATE** — Safety checks run against `harness_policy.MUTATING_TOOLS`; read-only tools pass freely, mutating tools require explicit confirmation
3. **EXECUTE** — The tool runs (SSH command, local operation, etc.)
4. **UPDATE_STATE** — Results are logged, inventory updated, and the next cycle begins

### Watchdog & Ticket Engine

- A **180-second background hang-watchdog** monitors task heartbeats. If a task stalls, a 2-stage abort sequence fires.
- The **ticket engine** generates root-cause service tickets with deduplication, max-sequence IDs, and secret redaction to prevent credential leakage in logs.

### Tool Safety Invariant

The harness maintains a `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`. Any tool not in the read-only allowlist is treated as potentially destructive and requires additional validation before execution.

---

## RAG & Knowledge Sync

The Lab-Runner integrates with a RAG pipeline for contextual knowledge retrieval:

- **`sync_rag`** runs on every commit, syncing documentation and wiki content into the vector store
- **Qdrant** is the vector database backend, updated in lockstep with document changes
- **Deleted document paths** are sent during incremental sync to keep the index clean
- **OtterWiki** is included in the sync pipeline, ensuring wiki content stays current

The `_wiki_planner.py` module reads from `profile_infra.yaml` to build per-node knowledge subjects, scanning `docs/` for runbooks and operational documentation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **LLM** | Large Language Model | The AI agent that drives tool selection and orchestration |
| **SSH** | Secure Shell | Protocol used to remotely execute commands on cluster nodes |
| **RAG** | Retrieval-Augmented Generation | Lets the agent pull relevant docs before answering, reducing hallucination |
| **KV-cache** | Key-Value Cache | GPU memory storing attention keys/values; the 4-zone architecture optimizes context routing |
| **LAN** | Local Area Network | The network `discover_nodes` scans to find SSH-accessible machines |
| **Docker** | Container runtime | `inspect_docker` queries container state across nodes |
| **API** | Application Programming Interface | How tools expose functionality to the LLM harness |
| **YAML** | YAML Ain't Markup Language | Config format for `profile_infra.yaml` node definitions |
| **IaC** | Infrastructure as Code | The `IAC_DIR` path holds declarative infra configs the planner reads |

**Key Concepts:**

- **Overlayroot** — A read-only root filesystem with a writable overlay layer. `reset_sandbox` wipes the overlay, returning the node to a known-good state without touching the base image.
- **Heartbeat** — A periodic signal from a running task proving it's alive. The watchdog uses missed heartbeats to detect hangs.
- **Tool Safety Invariant** — A policy boundary ensuring mutating tools can't fire without validation, preventing accidental cluster damage.
- **Incremental Sync** — Only changed/deleted documents are pushed to the vector store, keeping RAG updates fast and efficient.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:44 AM EST.*
