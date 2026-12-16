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

### Core Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **`inventory.json`** — The dynamic host registry. Each entry maps a hostname to its IP, SSH connection parameters, and group membership. This is the authoritative address source for all playbooks.
- **`profile_infra.yaml`** — The role and service definition file. It declares which roles are **defined** (intended), which are **detected** (currently running), and which are **future** (planned). This file drives the 3-state drift evaluation.
- **`ARCHITECTURE.md`** — Documents the cluster topology, role slot assignments, and address variable conventions.

### Cluster 3-State Drift Detection

The drift detection logic is implemented in the `lab-runner` tooling (`lab-runner/tools/__init__.py`). For each node, the system compares:

1. **Defined roles** — what `profile_infra.yaml` says should be running.
2. **Detected roles** — what is actually observed on the node.
3. **Future roles** — planned additions not yet deployed.

If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it is `SYNCED`. This produces a per-node status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This mechanism ensures the homelab owner always knows when infrastructure has diverged from its declared state.

### Raphael Service Assignments

Each role slot maps to specific Raphael services:

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no automatic halt** policy — meaning infrastructure changes are never triggered by automated monitoring alone. The homelab owner must approve and execute playbooks manually, preventing unintended state changes.

### Address Resolution

Playbooks reference nodes by hostname and resolve IPs at runtime:

```yaml
# Example variable reference pattern
host: "${INVENTORY.orin-nano.ip}"
```

This eliminates stale IP references. When a node's address changes, only `inventory.json` needs updating — all playbooks pick up the change automatically.

### Drift Reporting Integration

The `lab-runner` system prompt builder ingests the 3-state architecture data and surfaces drift status in Raphael's operational awareness. This means the AI assistant can report infrastructure state during conversations without needing direct node access — it reads from the same `profile_infra.yaml` and inventory data that Ansible uses.

### Playbook Workflow

1. **Define intent** — Update `profile_infra.yaml` with desired role/service changes.
2. **Review drift** — Run drift detection to see current divergence.
3. **Execute playbook** — Manually run the relevant Ansible playbook from `~/homelab-iac` on `ai-master`.
4. **Verify sync** — Confirm nodes report `SYNCED` after playbook completion.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a model retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if locally mounted. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **DRIFT** | A status flag indicating that a node's actual running state differs from its declared/intended state. |
| **SYNCED** | A status flag indicating that a node's actual running state matches its declared/intended state. |
| **3-State Model** | The architecture pattern of tracking defined (intended), detected (actual), and future (planned) roles per node. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration or deployment on target hosts. |
| **Inventory** | The Ansible registry of target hosts, their addresses, and connection details. |
| **Control Plane** | The node responsible for orchestration, decision-making, and management — not heavy data workloads. |
| **Qdrant** | A vector database used for storing and searching embeddings in RAG pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:32 PM EST.*
