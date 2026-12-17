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
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is declared to run vs. what it actually runs.
- **Services** — declared service assignments vs. detected service assignments.

The drift logic is straightforward:

```
drift = "DRIFT" if (defined_roles != detected_roles
                     OR defined_services != detected_services)
else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This output feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state. The registry is reloaded on demand via `reload_registry()`, ensuring the control plane always sees current infrastructure topology.

### Role Slot Details

The `profile_infra.yaml` file assigns each node a **role slot** that determines which services and workloads it handles:

- **Control Plane** (`ai-master`): Stateless orchestration. Hosts `raphael-web` and the Ansible controller. No heavy compute.
- **Sensory & RAG Hub** (`orin-nano`): Fast triage routing (`raphael-router`), speech-to-text and text-to-speech (`raphael-stt`/`raphael-tts`), vector database (`Qdrant`), retrieval-augmented generation (`raphael-rag`), wiki service (`OtterWiki`), and NFS exports.
- **Tier-1 Fast Tactician** (`maynard-Z170N-Gaming-5`): Bare-metal GPU inference via `llama-server` for fast code generation and operational tasks.
- **Tier-2 Deep Strategist** (`agx-orin`): High-context deep reasoning (`llama-server`), Qdrant/RAG mirror for redundancy, and vision/ML offload workloads.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac` on `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops or pauses on its own. Any change to cluster state requires explicit playbook approval and execution by the operator.

### Dynamic Address Resolution

Playbooks never hardcode IP addresses. Instead, they reference inventory variables:

| Variable Pattern | Resolves To |
|:---|:---|
| `${INVENTORY.ai-master.ip}` | Control plane IP |
| `${INVENTORY.orin-nano.ip}` | Sensory hub IP |
| `${INVENTORY.maynard-Z170N-Gaming-5.ip}` | Tier-1 GPU node IP |
| `${INVENTORY.agx-orin.ip}` | Tier-2 strategist IP |

This means if a node's IP changes (DHCP renewal, network reconfiguration), updating `inventory.json` is the only change needed — all playbooks pick up the new address automatically.

### Drift Monitoring Integration

The drift detection output from `lab-runner` feeds directly into the Raphael control plane's system prompt. This creates a feedback loop:

1. **Ansible** defines desired state in `profile_infra.yaml`.
2. **Detected state** is gathered from live nodes.
3. **`lab-runner`** compares defined vs. detected, producing `SYNCED`/`DRIFT` status.
4. **Raphael** ingests this status via `build_system_prompt()` for context-aware responses.

### Service Dependencies by Node

| Node | Key Services | Dependencies |
|:---|:---|:---|
| `ai-master` | `raphael-web`, Ansible | `inventory.json`, `profile_infra.yaml` |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, Qdrant, `raphael-rag`, OtterWiki, NFS | NFS exports, vector DB |
| `maynard-Z170N-Gaming-5` | `llama-server` | GPU drivers, model weights |
| `agx-orin` | `llama-server`, Qdrant mirror, vision/ML | GPU drivers, RAG sync |

### Operational Notes

- The `lab-runner/tools/__init__.py` module handles registry loading and system prompt construction. It iterates over all nodes, evaluates drift, and formats the cluster state for AI consumption.
- The `reload_registry()` function ensures the tool registry stays current without requiring a full restart.
- All role and service definitions live in `profile_infra.yaml` — this is the authoritative source. Any manual changes to nodes that aren't reflected here will show as `DRIFT`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel compute tasks like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's defined configuration does

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:28 AM EST.*
