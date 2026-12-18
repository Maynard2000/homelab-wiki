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

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** vs. **`roles.detected`** — what the profile says should be running versus what is actually observed.
- **`services.defined`** vs. **`services.detected`** — expected services versus live services.

If either comparison diverges, the node is flagged `DRIFT`. If all match, the node is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael system prompt builder (`build_system_prompt`), ensuring the AI assistant always has an accurate, real-time picture of cluster state before responding to operational queries.

### Role Slot Definitions

Role slots are declared in `profile_infra.yaml` and reference inventory variables rather than literal addresses. The four slots — Control Plane, Sensory & RAG Hub, Tier-1 Fast Tactician, and Tier-2 Deep Strategist — form a fixed topology. Each slot maps to exactly one active hostname, and that hostname's IP is resolved at runtime from `inventory.json`.

### Raphael Service Assignments

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. Instead, any change — whether a role reassignment, service toggle, or IP update — requires explicit playbook approval before execution. This prevents unintended outages from automated drift correction.

### Playbook Workflow

1. **Inventory resolution** — Ansible reads `inventory.json` to resolve all host addresses dynamically.
2. **Profile loading** — `profile_infra.yaml` is parsed to determine which roles and services each node should carry.
3. **State comparison** — The 3-State model evaluates defined vs. detected roles/services per node.
4. **Drift reporting** — Nodes are tagged `DRIFT` or `SYNCED` and reported in structured output.
5. **Approval gate** — Any corrective action requires manual playbook invocation; no auto-remediation.

### Integration with Raphael

The `lab-runner` tooling (`tools/__init__.py`) loads the node registry via `reload_registry()` and feeds cluster state into `build_system_prompt()`. This function assembles the system prompt from the tool registry and the 3-State architecture summary, giving Raphael full visibility into which nodes are healthy, drifted, or pending role changes. The prompt is built on-demand and scoped to available tools via the `only_tools` parameter.

### Key Design Principles

- **Stateless controller**: `ai-master` runs orchestration, not workloads.
- **Dynamic addressing**: Zero hardcoded IPs; all resolved from inventory.
- **Explicit approval**: No automatic halts or auto-remediation.
- **Drift visibility**: Every node's state is continuously evaluated and reported.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions. |
| **IP** | Internet Protocol address — a unique numerical label assigned to each device on a network. |
| **DRIFT** | A state flag indicating that a node's defined configuration does not match its detected/actual configuration. |
| **SYNCED** | A state flag indicating that a node's defined and detected configurations are in agreement. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles (intended), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing a list of tasks and instructions to automate infrastructure provisioning or configuration. |
| **Inventory** | The Ansible concept of a structured list of managed hosts and their connection variables. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running user workloads. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:21 PM EST.*
