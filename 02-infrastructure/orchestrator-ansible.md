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

| Component | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection variables |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| Playbooks | Role-based task definitions per node |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the infrastructure profile declares a node *should* run.
2. **Detected Roles** — what is *actually* running on the node.
3. **Future Roles** — planned or upcoming role assignments.

Drift logic is implemented in the `lab-runner` tooling. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either pair diverges, the node is flagged `DRIFT`; otherwise it is marked `SYNCED`. This produces a status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of cluster state.

### Dynamic Address Resolution

All playbooks reference nodes through inventory variables rather than literal IPs. The variable pattern is:

```
${INVENTORY.<hostname>.ip}
```

This means `inventory.json` is the single place to update when a node's address changes. The `profile_infra.yaml` file complements this by defining which services and roles belong to each slot, decoupling *what runs where* from *where the machine lives on the network*.

### Stateless Controller Design

`ai-master` is deliberately kept lightweight. It runs `raphael-web` (the Raphael control plane) and serves as the Ansible execution point, but does not host GPU inference, RAG databases, or media services. This separation ensures the control plane remains responsive even under heavy workload conditions on other nodes.

---

## Deployment & Wiring

### Execution Model

Ansible playbooks are executed manually from `ai-master`. The design philosophy is explicit: **no automatic halt** occurs during provisioning. All changes to cluster state require deliberate playbook invocation — there is no auto-remediation or cron-driven drift correction. This gives the operator full control over when infrastructure changes take effect.

### Workflow

1. **Update `inventory.json`** if node addresses have changed.
2. **Update `profile_infra.yaml`** if role assignments or service mappings have changed.
3. **Run the relevant Ansible playbook** from `~/homelab-iac` on `ai-master`.
4. **Verify drift status** — the 3-state model will report `SYNCED` or `DRIFT` for each node post-execution.

### Drift Reporting Integration

The drift detection output is consumed by the `lab-runner` tooling and injected into the Raphael system prompt. This means the AI assistant always has current visibility into which nodes are in sync and which have diverged, enabling it to provide accurate operational guidance.

### Key Files Reference

| File | Location | Role |
|:---|:---|:---|
| `inventory.json` | `~/homelab-iac` | Host/IP/connection mapping |
| `profile_infra.yaml` | `~/homelab-iac` | Role slots & service defs |
| `ARCHITECTURE.md` | `homelab-iac` repo | Architecture documentation |
| `__init__.py` | `lab-runner/tools/` | Drift detection logic |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote machines using declarative YAML playbooks. No agent software is needed on target nodes. |
| **IaC (Infrastructure as Code)** | The practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAG (Retrieval-Augmented Generation)** | An AI pattern where a language model retrieves relevant documents from a vector database before generating a response, improving factual accuracy. |
| **NFS (Network File System)** | A protocol allowing a machine to access files over a network as if they were locally attached. |
| **STT (Speech-to-Text)** | Converting spoken audio into written text. |
| **TTS (Text-to-Speech)** | Converting written text into spoken audio output. |
| **GPU (Graphics Processing Unit)** | A specialized processor optimized for parallel computation, commonly used for AI inference workloads. |
| **Drift** | A state where what a system *should* be configured as (defined) differs from what it *actually* is (detected). |
| **SYNCED** | Status indicating defined and detected states match — no drift present. |
| **Cluster 3-State Model** | The provisioning pattern of tracking each node's defined roles, detected roles, and future roles to identify configuration drift. |
| **Control Plane** | The node responsible for orchestration, management, and coordination — not heavy data processing. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible configuration file (here `inventory.json`) that lists all managed hosts and their connection details. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **`llama-server`** | A lightweight server for running large language models locally, used here for GPU inference on Tier-1 and Tier-2 nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:13 AM EST.*
