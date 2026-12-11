# Lab-Runner Tool Catalog

## Overview

The **Lab-Runner** is the AI-assisted orchestration layer for this homelab. It provides a suite of tools that an LLM agent can invoke to inspect, audit, and manage cluster nodes over SSH. The system supports dynamic LLM node routing, mode-aware auto-routing, a 4-zone KV cache architecture, and hardened tool-parsing with retry caps.

Recent development has added an **autonomous root-cause service ticket engine**, a **180-second background hang-watchdog** wired into task heartbeats, and a verified **`reset_sandbox`** tool for immutable overlayroot resets. Smart routing logic sends heavy tasks to `agx-orin` with 65K context while skipping tools on policy questions.

The harness itself runs a **4-phase state machine** — PLAN → VALIDATE → EXECUTE → UPDATE_STATE — ensuring every tool invocation is planned, safety-checked, executed, and logged before the next cycle begins.

---

## Installed Tools

The following tools are registered and available to the agent harness:

| Tool | Purpose |
|------|---------|
| `audit_node` | Read-only baseline & disk audit on a target node |
| `inspect_docker` | Read-only Docker inspection over SSH on a target node |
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

Runs read-only Docker inspection over SSH on a target cluster node. It accepts:

- **`hostname`** (required) — target node from `inventory.json`
- **`container`** (optional) — omit unless the user names a specific container
- **`tail`** (optional, default 50) — recent log lines if a container is specified

The tool resolves the node from `~/lab-runner/inventory.json`, validates container names against a strict regex (`^[A-Za-z0-9_.-]+$`), and executes read-only Docker commands via SSH. It uses the shared `_exec` module (`run_ssh`, `spool_text`) for all remote execution.

### `code_audit_indexer`

Audits a source file across cluster nodes, building a cross-node audit index. This tool enables the agent to compare code state and configuration across the fleet.

### `reset_sandbox`

Performs an immutable overlayroot reset with boot-timestamp verification. This is a **mutating tool** — it is governed by the `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`, meaning it requires explicit safety checks before execution.

---

## Harness Architecture

### 4-Phase State Machine

Every tool invocation flows through four distinct phases:

1. **PLAN** — The LLM proposes a tool call with arguments.
2. **VALIDATE** — The harness checks the proposal against safety policies (e.g., mutating-tool gates, argument validation).
3. **EXECUTE** — The tool runs (SSH command, local operation, etc.).
4. **UPDATE_STATE** — Results are logged, inventory may be updated, and the next cycle begins.

This architecture ensures no tool runs without passing through safety validation first.

### Tool Safety Invariant

Recent commit `f29edaa` synced the `TOOL SAFETY INVARIANT` prompt with `harness_policy.MUTATING_TOOLS`. This means the LLM's system prompt explicitly lists which tools are mutating (like `reset_sandbox`) and enforces that these tools cannot be called without passing the VALIDATE phase's mutation checks.

### Watchdog & Ticket Engine

- **180-second hang-watchdog** — A background process monitors task heartbeats. If a task stalls for 180 seconds, a 2-stage stall abort is triggered (recent hardening commit `dac8ccd`).
- **Ticket dedup** — The autonomous root-cause service ticket engine now deduplicates tickets and uses max-seq IDs to prevent collisions.
- **Secret redaction** — Ticket content is automatically scrubbed of secrets before storage.

### RAG Sync Pipeline

The Lab-Runner maintains a RAG (Retrieval-Augmented Generation) index for knowledge retrieval:

- **`sync_rag`** runs on every commit, including OtterWiki content.
- **Incremental sync** sends deleted document paths to keep the index clean.
- **Qdrant** is synced on every commit to maintain vector search consistency.
- **`rag_search`** stays inline when verified lessons match, avoiding unnecessary round-trips.

### Wiki Planner

The `_wiki_planner.py` module builds a structured knowledge map by:

- Scanning `docs/` for runbooks and operational documentation
- Reading `profile_infra.yaml` to enumerate cluster nodes
- Generating per-node wiki slugs with sanitized hostnames
- Including service subjects for targeted documentation

---

## Deployment & Wiring

The Lab-Runner lives at `~/lab-runner/` on the orchestration node. Key paths:

- **`~/lab-runner/inventory.json`** — Cluster node registry (hostnames, IPs, roles)
- **`~/lab-runner/tools/`** — Python tool modules, each exposing `TOOL_NAME`, `TOOL_DESC`, and an execution function
- **`_exec.py`** — Shared SSH execution layer (`run_ssh`, `spool_text`)
- **`harness_policy.py`** — Defines `MUTATING_TOOLS` list for safety gating

Tools are discovered and registered by the harness at startup. The LLM agent receives tool descriptions in its context and proposes calls through the 4-phase pipeline. SSH connections to cluster nodes use credentials from the inventory, and all mutating operations require explicit policy clearance.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The AI agent that proposes and orchestrates tool calls |
| **SSH** | Secure Shell | Protocol used by all remote tools to reach cluster nodes |
| **RAG** | Retrieval-Augmented Generation | Lets the agent query indexed docs before answering |
| **KV-cache** | Key-Value Cache | 4-zone architecture for caching LLM attention state across sessions |
| **IaC** | Infrastructure as Code | The `profile_infra.yaml` and docs/ structure that defines the lab |
| **LAN** | Local Area Network | `discover_nodes` scans the LAN to find new SSH-accessible machines |
| **API** | Application Programming Interface | Qdrant exposes a vector search API for RAG queries |
| **Docker** | — | Container runtime inspected via `inspect_docker` across nodes |
| **CPU** | Central Processing Unit | Temperature and load monitored by cluster tools |
| **GPU** | Graphics Processing Unit | Temperature monitored on `agx-orin` and other GPU nodes |
| **TTL** | Time To Live | Relevant to cache expiry in the KV-cache zones |
| **OOM** | Out Of Memory | A failure mode the watchdog and health checks help detect |
| **MoE** | Mixture of Experts | Routing model architecture relevant to LLM node selection |
| **STT/TTS** | Speech-to-Text / Text-to-Speech | OtterWiki integration implies voice transcription pipelines |
| **AST** | Abstract Syntax Tree | `code_audit_indexer` parses source files structurally |
| **PXE** | Preboot Execution Environment | Network boot relevant to overlayroot reset workflows |
| **State Machine** | — | The PLAN→VALIDATE→EXECUTE→UPDATE_STATE loop enforcing safety |
| **Overlayroot** | — | Immutable filesystem overlay

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:41 AM EST.*
