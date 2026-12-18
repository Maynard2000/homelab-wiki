# Orchestrator Ansible & Provisioning Roles

## Purpose & Architecture

The homelab's provisioning layer is driven by **Ansible**, orchestrated from the control plane node `ai-master` (`~/homelab-iac`). This repository serves as the single source of truth for infrastructure state across all cluster nodes. The architecture follows a **Cluster 3-State model**: every node is evaluated for **defined roles**, **detected roles**, and **future roles**, with drift flagged as `DRIFT` when defined and detected states diverge, or `SYNCED` when they match.

The Ansible controller on `ai-master` is intentionally **stateless** — it hosts the Raphael control plane (`raphael-web`) and the `homelab-iac` playbook repository, but does not itself serve as a target for heavy workloads. All live addresses and hardware specs resolve dynamically from two key files:

- **`inventory.json`** — maps hostnames to IP addresses and connection details.
- **`profile_infra.yaml`** — defines role slots, service assignments, and infrastructure profiles.

This dynamic resolution means no hardcoded IPs or stale references exist in playbooks. The system is designed so that **no automatic halt** ever occurs — changes require explicit Ansible playbook approval before execution.

### Node Role Slots

| Node / Role Slot | Active Hostname | Primary Responsibilities |
|:---|:---|:---|
| Control Plane | `ai-master` | Raphael control plane (`raphael-web`), Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Router (`raphael-router`), STT/TTS, Qdrant, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, RAG mirror, vision/ML offload |

Each node's address is resolved via inventory variables (e.g., `${INVENTORY.ai-master.ip}`), ensuring that IP changes propagate automatically without playbook edits.

---

## Configuration & Components

### Cluster 3-State Drift Detection

The `lab-runner` tooling reads node configuration from the inventory and evaluates each node's role state programmatically. For every host, the system compares:

- **`roles.defined`** — what the inventory says the node *should* be running.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned or upcoming role assignments.

If `defined` does not match `detected` (for either roles or services), the node is flagged `DRIFT`. If they match, it is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift detection feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI awareness of current infrastructure state before executing any tool or command.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Raphael skill definitions and tool registry |

### Raphael Tool Registry

The `lab-runner` maintains a **tool registry** (`REGISTRY`) that maps tool names to metadata and descriptions. The `build_system_prompt()` function assembles available tools into a structured prompt, optionally filtered by an `only_tools` list. This registry is reloaded via `reload_registry()` to pick up changes without restarting the control plane.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. All playbooks reference inventory variables rather than hardcoded addresses, making the setup portable and resilient to network changes.

### Playbook Execution Model

- **No automatic halts**: The system never stops itself. All infrastructure changes require explicit playbook invocation and approval.
- **Dynamic resolution**: Playbooks pull node addresses and specs from `inventory.json` and `profile_infra.yaml` at runtime.
- **Role-based targeting**: Each node is targeted by its role slot, not by hostname alone, allowing role reassignment without playbook rewrites.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

### Integration with Raphael Control Plane

The drift detection output and tool registry are consumed by the Raphael system prompt builder. When Raphael needs to execute infrastructure actions, it references the current cluster state (SYNCED/DRIFT status, role assignments) to make context-aware decisions. The `SKILLS.md` file defines which skills are available and how they map to `profile_infra.yaml` entries.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that manages and provisions servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected/actual state. |
| **SYNCED** | A status flag indicating that a node's defined configuration matches its detected/actual state. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: what it *should* be (defined), what it *is* (detected), and what it will *become* (future). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Inventory** | The Ansible configuration that maps hostnames to IP addresses and connection parameters. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running heavy workloads. |
| **Tool Registry** | A structured catalog of available tools/skills that the Raphael AI can invoke, with metadata and descriptions. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:22 AM EST.*
