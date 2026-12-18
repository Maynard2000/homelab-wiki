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

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is declared to run vs. what it actually runs.
- **Services** — declared service bindings vs. live service state.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. This evaluation produces a structured status line per host:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state before executing any provisioning action.

### Role Slot Definitions

Role slots are declared in `profile_infra.yaml` and consumed by Ansible playbooks. Each slot maps a logical function (e.g., "Sensory & RAG Hub") to a physical hostname. The `orin-nano` node, for example, carries multiple service bindings: `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant vector store, OtterWiki, and NFS exports — all declared in its profile entry.

### Stateless Controller Principle

`ai-master` runs no GPU workloads and hosts no inference engines. Its role is strictly orchestration: Ansible playbooks execute against remote targets, and `raphael-web` provides the Raphael control plane UI. This separation ensures that control plane availability is never impacted by heavy compute tasks on worker nodes.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no automatic halt** policy — meaning infrastructure changes are never triggered by automated drift detection alone. Drift is *reported*, but remediation requires human-initiated playbook execution.

### Playbook Flow

1. **Inventory Load** — Ansible reads `inventory.json` to resolve target hosts and connection parameters.
2. **Profile Resolution** — `profile_infra.yaml` is parsed to determine which roles and services each node should carry.
3. **State Comparison** — Defined state is compared against detected state (via fact gathering or registered variables).
4. **Conditional Execution** — Tasks run only when drift is confirmed and the playbook explicitly targets the affected node.

### Variable Resolution

All host addresses use the pattern `${INVENTORY.<hostname>.ip}`, which resolves at runtime from `inventory.json`. This eliminates stale IP references when hardware is replaced or readdressed.

### Integration with Raphael

The `lab-runner` Python tooling (`tools/__init__.py`) loads the node registry via `reload_registry()` and builds system prompts that include the Cluster 3-State architecture summary. This gives Raphael contextual awareness of cluster health before proposing or executing infrastructure changes.

### Key Design Decisions

- **Single source of truth**: `homelab-iac` repo on `ai-master` is the only place infrastructure state is declared.
- **Dynamic addressing**: No hardcoded IPs anywhere in playbooks or documentation.
- **Explicit approval**: Drift detection is passive; remediation is always a deliberate playbook run.
- **Stateless control plane**: `ai-master` never runs inference or heavy workloads, keeping orchestration responsive.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share file storage over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel compute tasks like AI inference. |
| **ML** | Machine Learning — the field of training models to make predictions or decisions from data. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's declared configuration does not match its actual running state. |
| **SYNCED** | A status flag indicating that a node's declared configuration matches its actual running state. |
| **Cluster 3-State Model** | The architecture pattern where each node is tracked across three dimensions: defined roles (what it should be), detected roles (what it is), and future roles (what it will become). |
| **Playbook** | An Ansible file containing ordered tasks and instructions for configuring target systems. |
| **Inventory** | The Ansible configuration file (`inventory.json`) that lists all managed hosts and their connection details. |
| **Control Plane** | The orchestration layer responsible for managing and coordinating other nodes, as opposed to running workloads directly. |
| **Stateless** | A design principle where a component holds no persistent session data between operations, making it easier to restart or replace. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:06 PM EST.*
