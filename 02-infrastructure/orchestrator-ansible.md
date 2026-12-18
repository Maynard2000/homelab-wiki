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

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration at runtime. For every host, it compares:

- **`roles.defined`** vs. **`roles.detected`** — what Ansible *intends* vs. what is *actually running*.
- **`services.defined`** vs. **`services.detected`** — declared services vs. live service state.

If either comparison diverges, the node is flagged `DRIFT`. When all match, it reports `SYNCED`. This feeds directly into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of infrastructure health.

---

## Configuration & Components

### Core Repository: `homelab-iac`

| File / Directory | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| Playbooks (various) | Role-specific provisioning and configuration |

### Inventory Resolution

The `inventory.json` file is the authoritative address registry. Each node entry contains connection parameters that Ansible uses at runtime. The `profile_infra.yaml` file layers on top, defining which **role slots** a node occupies and which **services** should be active. Together they eliminate the need for any hardcoded addresses in playbooks.

### Raphael Control Plane Integration

The `lab-runner/tools/__init__.py` module loads the node registry and builds the Raphael system prompt. It iterates over all nodes, evaluates drift status, and produces a structured summary of the cluster's 3-state architecture. This means the AI assistant always has current visibility into which nodes are in sync and which have drifted from their defined configuration.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

---

## Deployment & Wiring

### Execution Model

All infrastructure changes flow through **explicit Ansible playbook execution** from `ai-master`. There is no automatic halt or auto-remediation — the system is designed for human-in-the-loop approval. This means:

1. **Drift is detected** by the `lab-runner` tooling and surfaced in the Raphael prompt.
2. **A human reviews** the drift status and decides whether to run a corrective playbook.
3. **Ansible executes** the playbook against the target nodes using credentials and addresses from `inventory.json`.

### Playbook Workflow

- **Source of truth**: `~/homelab-iac` on `ai-master`.
- **Target resolution**: All targets resolved via `${INVENTORY.<hostname>.ip}` variables — no static IPs in playbooks.
- **Approval gate**: Manual invocation required; no cron-triggered or event-triggered auto-remediation.

### Network & Connectivity

Nodes communicate over the local network. The `orin-nano` node serves as the **NFS** provider and **router** (`raphael-router`), making it a critical network dependency. The `agx-orin` node mirrors Qdrant/RAG data for redundancy. GPU inference is split across two tiers: `maynard-Z170N-Gaming-5` handles fast tactical tasks, while `agx-orin` handles deep strategic reasoning workloads.

### Statelessness Principle

The `ai-master` control plane is deliberately kept stateless for workloads. It runs only `raphael-web` and the Ansible controller. Heavy compute, storage, and inference tasks are delegated to the other three nodes. This separation ensures that infrastructure provisioning never competes with production workloads for resources on the control node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative playbooks written in YAML. |
| **NFS** | Network File System — a protocol allowing nodes to share storage over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **Qdrant** | A vector database used to store and search embeddings for RAG pipelines. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert audio to text and text to audio, respectively. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models that learn patterns from data. |
| **SSH** | Secure Shell — a protocol for encrypted remote access to machines, used by Ansible for execution. |
| **YAML** | Yet Another Markup Language — a human-readable data format used for Ansible playbooks and config files. |
| **Drift** | A state mismatch between what infrastructure is *defined* to be and what it is *detected* to actually be. |
| **SYNCED** | The opposite of drift — all defined and detected states match perfectly. |
| **3-State Model** | The architecture pattern tracking each node's *defined roles*, *detected roles*, and *future roles*. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Control Plane** | The node responsible for orchestration and management, not heavy workloads. |
| **Stateless** | A design principle where a node holds no persistent workload state, making it easy to replace or restart. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:08 AM EST.*
