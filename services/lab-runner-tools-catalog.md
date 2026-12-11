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
- **Safety:** Container names are validated against a strict regex (`^[A-Za-z0-9_.-]+$`) to prevent injection
- **Source:** `lab-runner/tools/inspect_docker.py`

### `code_audit_indexer`

Audits a source file across cluster nodes, building an index for comparison and review.

- **Source:** `lab-runner/tools/code_audit_indexer.py`

### `reset_sandbox`

Performs an immutable overlayroot reset with boot-timestamp verification, ensuring the node returns to a known-good state.

---

## Harness Architecture

### 4-Phase State Machine

Every tool invocation passes through four phases:

1. **PLAN** — The LLM proposes which tool to call and with what arguments
2. **VALIDATE** — Safety checks run against `harness_policy.MUTATING_TOOLS`; the tool safety invariant is enforced
3. **EXECUTE** — The tool runs (SSH command, local operation, etc.)
4. **UPDATE_STATE** — Results are logged, state is updated, and the next cycle begins

### Watchdog & Ticket Engine

- A **180-second background hang-watchdog** monitors task heartbeats and triggers a 2-stage stall abort if a tool hangs
- The **ticket dedup** system prevents duplicate service tickets; max-seq IDs ensure monotonic ordering
- **Secret redaction** strips sensitive data from ticket content before storage

### RAG Sync

- `sync_rag` includes OtterWiki and syncs Qdrant on every commit
- Deleted document paths are sent during incremental sync
- `rag_search` stays inline when verified lessons match

---

## Routing & Context

Smart routing logic directs heavy tasks to `agx-orin` (65K context window) while skipping tool invocations on policy questions. The 4-zone KV-cache architecture manages context windows across different task types.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **LLM** | Large Language Model | The AI agent that invokes Lab-Runner tools |
| **SSH** | Secure Shell | Protocol used to execute commands on remote cluster nodes |
| **RAG** | Retrieval-Augmented Generation | Syncs wiki/docs into Qdrant for agent context retrieval |
| **KV-cache** | Key-Value Cache | 4-zone architecture managing LLM context windows efficiently |
| **IaC** | Infrastructure as Code | `IAC_DIR` referenced in planner for runbook discovery |
| **LAN** | Local Area Network | `discover_nodes` scans the LAN for SSH-accessible hosts |
| **Docker** | Container runtime | `inspect_docker` provides read-only container visibility |
| **API** | Application Programming Interface | Tools expose structured interfaces for the LLM agent |
| **URL** | Uniform Resource Locator | `fetch_url` retrieves web content as plain text |
| **JSON** | JavaScript Object Notation | Inventory and config files use JSON format |
| **YAML** | YAML Ain't Markup Language | `profile_infra.yaml` defines node metadata |
| **CPU** | Central Processing Unit | `cluster_temps` monitors CPU temperatures |
| **GPU** | Graphics Processing Unit | `cluster_temps` monitors GPU temperatures on nodes like `agx-orin` |
| **OOM** | Out of Memory | Watchdog helps prevent hung tasks that could lead to resource exhaustion |
| **TTL** | Time to Live | Watchdog's 180-second timeout acts as a TTL for task heartbeats |

**Key Concepts:**

- **Overlayroot** — An immutable filesystem overlay; `reset_sandbox` restores nodes to a clean baseline by resetting this layer
- **Tool Safety Invariant** — A policy check ensuring mutating tools are only invoked after validation passes
- **Heartbeat** — A periodic signal from a running task; absence triggers the watchdog
- **Ticket Dedup** — Logic preventing duplicate service tickets for the same root cause

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:16 PM EST.*
