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
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** vs. **`roles.detected`** — what Ansible expects vs. what's actually running.
- **`services.defined`** vs. **`services.detected`** — expected services vs. live services.

If either comparison diverges, the node is flagged `DRIFT`. If all match, it's `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state before executing any tool or playbook.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the authoritative definition of which services belong to which role slot. Changes to service assignments are made here first, then propagated via Ansible runs.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** — Update `profile_infra.yaml` or `inventory.json` with desired state.
2. **Plan** — Run the relevant playbook in check/dry-run mode.
3. **Approve** — Explicit human approval required before execution.
4. **Execute** — Run the playbook against target nodes.
5. **Verify** — Drift detection confirms `SYNCED` state post-run.

### Key Design Principles

- **No automatic halt**: The system never stops itself. If a playbook fails, it reports the failure but does not freeze the cluster. Recovery requires manual intervention or a corrective playbook.
- **Stateless controller**: `ai-master` runs the Ansible controller and Raphael web interface but is not a workload target. This isolates provisioning from production services.
- **Dynamic resolution**: All IP addresses and hardware specs come from `inventory.json` and `profile_infra.yaml` at runtime. No playbooks contain hardcoded IPs.

### Integration with Raphael

The `lab-runner` tools module loads the node registry at startup (`reload_registry()`) and builds a system prompt that includes the Cluster 3-State architecture summary. This means Raphael always has current drift status available when deciding whether to recommend or execute provisioning actions.

### Addressing Convention

Nodes are referenced by hostname throughout all playbooks and configuration. The variable pattern `${INVENTORY.<hostname>.ip}` resolves at runtime from `inventory.json`. This convention ensures:

- Playbooks remain portable across network changes.
- Adding a new node requires only an `inventory.json` entry and a `profile_infra.yaml` role assignment.
- No playbook edits are needed when IPs change.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing remote hosts to access files over a network as if locally mounted. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents from a vector store. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **DRIFT** | A status flag indicating that a node's defined (expected) state differs from its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined state matches its detected state — no action needed. |
| **Cluster 3-State Model** | The architecture pattern evaluating each node across three dimensions: defined roles, detected roles, and future roles. |
| **Playbook** | An Ansible file containing ordered tasks to execute on target hosts. |
| **Dry-run** | Executing a playbook in check mode to preview changes without applying them. |
| **Registry** | The in-memory collection of available tools and their metadata, loaded at runtime by `lab-runner`. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:42 PM EST.*
