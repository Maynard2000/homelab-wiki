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

Runs read-only Docker inspection over SSH on a target cluster node. It resolves the target hostname from `inventory.json`, validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`), and returns structured output.

- **Args:** `hostname` (required), `container` (optional), `tail` (default 50 log lines)
- **Source:** `lab-runner/tools/inspect_docker.py`
- **Inventory path:** `~/lab-runner/inventory.json`

### `code_audit_indexer`

Audits a source file across cluster nodes, building an index of code presence and state. Used for tracking which nodes carry which codebases.

### `reset_sandbox`

Performs an immutable overlayroot reset with boot-timestamp verification, ensuring the node returns to a known-good state. This is a **mutating** tool and is governed by the `harness_policy.MUTATING_TOOLS` safety invariant.

---

## The 4-Phase State Machine

Every tool invocation passes through four phases:

1. **PLAN** — The LLM proposes a tool call with arguments.
2. **VALIDATE** — Safety checks run: mutating tools are gated, arguments are schema-checked, and policy rules (e.g., `MUTATING_TOOLS`) are enforced.
3. **EXECUTE** — The tool runs (SSH commands, local operations, etc.).
4. **UPDATE_STATE** — Results are logged, inventory may be updated, and the conversation state advances.

This ensures no tool fires without a plan and safety check, even in autonomous mode.

---

## Watchdog & Ticket Engine

- **Hang-watchdog:** A 180-second background watchdog monitors task heartbeats. If a task stalls, a 2-stage abort sequence fires (soft warning → hard kill).
- **Ticket engine:** An autonomous root-cause service ticket engine generates tickets for detected failures. Recent hardening added ticket deduplication, max-sequence IDs, and secret redaction to prevent credential leakage in ticket bodies.

---

## RAG & Sync Pipeline

The Lab-Runner maintains a RAG (Retrieval-Augmented Generation) index for knowledge retrieval:

- **`sync_rag`** runs on every commit, including OtterWiki content.
- **Qdrant** vector store is synced alongside the RAG index.
- Deleted document paths are sent during incremental sync to keep the index clean.
- When verified lessons match, `rag_search` runs inline to provide context without a separate retrieval step.

---

## Wiki Planner & Node Routing

The `_wiki_planner.py` module builds a dynamic catalog of wiki subjects by:

- Scanning `docs/` for runbooks and operational guides.
- Reading `profile_infra.yaml` to enumerate cluster nodes.
- Generating per-node wiki slugs with sanitized hostnames.

This feeds the smart routing logic that directs heavy LLM tasks to `agx-orin` (65K context window) while lighter tasks stay on smaller nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **LLM** | Large Language Model | The AI agent that invokes Lab-Runner tools |
| **SSH** | Secure Shell | Transport protocol for all remote node commands |
| **RAG** | Retrieval-Augmented Generation | Lets the agent pull relevant docs before answering |
| **KV-cache** | Key-Value Cache | 4-zone architecture for efficient LLM context management |
| **LAN** | Local Area Network | `discover_nodes` scans the LAN for new SSH-accessible hosts |
| **CPU** | Central Processing Unit | Temperature and load metrics collected by cluster tools |
| **GPU** | Graphics Processing Unit | Temperature monitoring on `agx-orin` and other GPU nodes |
| **IaC** | Infrastructure as Code | `profile_infra.yaml` and docs/ are version-controlled IaC |
| **API** | Application Programming Interface | Tools expose structured interfaces for the LLM to call |
| **YAML** | YAML Ain't Markup Language | Config format for `profile_infra.yaml` and playbooks |
| **JSON** | JavaScript Object Notation | Format of `inventory.json` used for node resolution |
| **Docker** | Container runtime | `inspect_docker` audits containers across nodes |
| **Qdrant** | Vector database | Stores embeddings for RAG retrieval |
| **OTEL** | OpenTelemetry | Observability framework (referenced in watchdog instrumentation) |
| **TTL** | Time To Live | Watchdog uses timeout thresholds (180s) before abort |
| **OOM** | Out of Memory | Critical failure mode the ticket engine detects and files |

**Key Concepts:**

- **Mutating vs. Read-Only Tools:** Mutating tools (like `reset_sandbox`) require extra validation via `harness_policy.MUTATING_TOOLS`. Read-only tools (like `cluster_health`) can fire freely.
- **Overlayroot:** A read-only base filesystem with a writable overlay layer. `reset_sandbox` discards the overlay, returning the node to its base state.
- **Heartbeat:** A periodic signal from a running task proving it's alive. The watchdog kills tasks that miss heartbeats for 180 seconds.
- **Ticket Dedup:** Prevents the engine from filing duplicate tickets for the same root cause, reducing noise during cascading failures.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:08 PM EST.*
