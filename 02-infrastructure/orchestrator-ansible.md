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
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| Playbooks | Role-specific Ansible playbooks for each node |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running according to `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running (discovered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. The logic (implemented in `lab-runner/tools/__init__.py`) iterates over all nodes and flags each as:

- **`SYNCED`** — defined roles match detected roles, and defined services match detected services.
- **`DRIFT`** — any mismatch between defined and detected state.

This produces a status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift report feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state before executing any actions.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror |

The `orin-nano` node carries the heaviest service load, acting as the sensory hub for voice (STT/TTS), retrieval-augmented generation (RAG via Qdrant), wiki serving (OtterWiki), and network-attached storage (NFS).

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy — meaning infrastructure changes are never triggered implicitly by monitoring or alerting. A human or the Raphael agent must explicitly invoke the relevant playbook.

**Workflow:**

1. **Edit** `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. **Run** the appropriate Ansible playbook targeting affected nodes.
3. **Verify** drift status — nodes should report `SYNCED` after successful provisioning.

### Inventory Variable Resolution

Host addresses are never hardcoded. Instead, playbooks reference inventory variables:

- `${INVENTORY.ai-master.ip}`
- `${INVENTORY.orin-nano.ip}`
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}`
- `${INVENTORY.agx-orin.ip}`

These resolve at runtime from `inventory.json`, making the system resilient to IP changes (e.g., DHCP renewals or network reconfiguration).

### Integration with Raphael

The drift detection output is consumed by the Raphael agent's tool system. The `reload_registry()` function in `lab-runner/tools/__init__.py` loads node state, and `build_system_prompt()` injects the Cluster 3-State summary into the AI's context. This means Raphael always knows whether the cluster is in sync before deciding whether to recommend or execute provisioning actions.

### Key Paths

| Path | Location |
|:---|:---|
| IaC Repository | `ai-master:~/homelab-iac` |
| Inventory File | `homelab-iac/inventory.json` |
| Infra Profile | `homelab-iac/profile_infra.yaml` |
| Drift Detection Code | `lab-runner/tools/__init__.py` |
| Architecture Docs | `homelab-iac/ARCHITECTURE.md` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing server configs through version-controlled files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing one machine to access files stored on another over the network. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **OtterWiki** | A wiki application running on the sensory hub node for knowledge management. |
| **DRIFT** | A status flag indicating that a node's actual running state differs from its defined (desired) state. |
| **SYNCED** | A status flag indicating that a node's actual state matches its defined (desired) state. |
| **Cluster 3-State Model** | The architecture pattern of tracking each node's defined roles, detected roles, and future roles to detect configuration drift. |
| **GPU** | Graphics Processing Unit — a specialized processor used for accelerating AI inference workloads. |
| **ML** | Machine Learning — the field of training models to make predictions or decisions from data. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible configuration file that maps hostnames to IP addresses and connection parameters. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:28 AM EST.*
