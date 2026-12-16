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

- **`roles.defined`** vs. **`roles.detected`** — what the node *should* run vs. what it *actually* runs.
- **`services.defined`** vs. **`services.detected`** — expected services vs. observed services.

If either comparison diverges, the node is flagged `DRIFT`. When all defined and detected states match, the node is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of cluster state. The registry is reloaded on demand via `reload_registry()`, ensuring the control plane always sees current infrastructure topology.

### Role Slot Design Philosophy

Each node occupies exactly one **role slot** in the architecture. This prevents role ambiguity and ensures that:

1. **Control Plane** (`ai-master`) remains lightweight — no GPU workloads, no inference.
2. **Sensory & RAG Hub** (`orin-nano`) handles all I/O-bound tasks: speech-to-text, text-to-speech, vector search (Qdrant), and network file sharing (NFS).
3. **Tier-1 Fast Tactician** (`maynard-Z170N-Gaming-5`) is dedicated to low-latency GPU inference for code generation and operational tasks.
4. **Tier-2 Deep Strategist** (`agx-orin`) handles high-context reasoning, serves as a RAG mirror, and offloads vision/ML workloads.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook execution. The system enforces a **no automatic halt** policy — meaning the cluster never enters an undefined or frozen state due to a failed automation step. Instead, changes queue for manual approval before the playbook runs.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than literal IP:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
```

This means:
- IP changes require only an `inventory.json` update.
- No playbook rewrites are needed when network topology shifts.
- The `profile_infra.yaml` file defines *what* each node does; `inventory.json` defines *where* it lives.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — role-specific Ansible playbooks for each node type.
- **Inventory** — `inventory.json` for host resolution.
- **Profiles** — `profile_infra.yaml` for role and service definitions.
- **Documentation** — `ARCHITECTURE.md` as the canonical reference.

### Drift Detection Integration

The `lab-runner` Python tooling integrates with the Ansible layer by reading node configuration from the same `profile_infra.yaml` and inventory sources. This ensures the Raphael control plane's awareness of cluster state is always consistent with what Ansible defines — a single source of truth consumed by both automation and AI-assisted operations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuration management, application deployment, and orchestration. Uses YAML-based playbooks. |
| **NFS** | Network File System — a protocol allowing a node to share directories over the network for remote access. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector store before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions or decisions from data. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) differs from its *detected* state (what it actually is). |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — no divergence. |
| **Cluster 3-State Model** | The architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Role Slot** | A designated architectural position for a node, ensuring each machine has exactly one primary responsibility in the cluster. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible concept (here `inventory.json`) that maps hostnames to connection details like IP addresses and SSH credentials. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:39 AM EST.*
