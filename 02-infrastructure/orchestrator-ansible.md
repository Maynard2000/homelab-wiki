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
| `inventory.json` | Host-to-IP mapping, connection vars |
| `profile_infra.yaml` | Role slots, service assignments |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is declared to run vs. what it actually runs.
- **Services** — declared service bindings vs. live service state.

When either dimension mismatches, the node is flagged `DRIFT`. When both match, it's `SYNCED`. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status report:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This means drift detection is **read-only and non-blocking** — it informs the Raphael control plane and operator but never halts execution automatically.

### Role Slot Details

Each role slot in `profile_infra.yaml` maps to specific services:

- **Control Plane (`ai-master`)**: Hosts `raphael-web` (the Raphael control plane interface) and serves as the Ansible controller node. Stateless by design — no heavy workloads.
- **Sensory & RAG Hub (`orin-nano`)**: Runs `raphael-router` (fast triage routing), `raphael-stt`/`raphael-tts` (speech services), `raphael-rag` with Qdrant vector database, OtterWiki, and NFS shares.
- **Tier-1 Fast Tactician (`maynard-Z170N-Gaming-5`)**: Dedicated bare-metal GPU inference via `llama-server` for fast code generation and operational tasks.
- **Tier-2 Deep Strategist (`agx-orin`)**: High-context deep reasoning via `llama-server`, plus a Qdrant/RAG mirror and vision/ML offload capabilities.

---

## Deployment & Wiring

### Ansible Execution Model

The Ansible controller lives at `~/homelab-iac` on `ai-master`. All playbooks reference nodes by hostname through inventory variables rather than hardcoded IPs. The execution flow is:

1. **Inventory resolution** — `inventory.json` provides hostname-to-IP mappings; `profile_infra.yaml` assigns roles and services.
2. **Playbook approval** — changes are applied only after explicit Ansible playbook approval. No automatic halt or rollback occurs without human-in-the-loop confirmation.
3. **Drift check** — post-deployment, the `lab-runner` tools compare defined vs. detected state and report `SYNCED` or `DRIFT` status.

### Key Design Principles

- **Stateless controller**: `ai-master` runs orchestration, not workloads. This keeps the control plane lightweight and reliable.
- **Dynamic addressing**: All IPs resolve from `inventory.json` variables. If a node's IP changes, update the inventory file — playbooks adapt automatically.
- **No automatic halt**: The system never self-halts on failure. Drift is reported, not acted upon autonomously. This prevents cascading failures from automated remediation.
- **Single source of truth**: `homelab-iac` is the canonical repository. All infrastructure state flows from it.

### Integration with Raphael Control Plane

The drift detection output feeds into the Raphael system prompt builder (`lab-runner/tools/__init__.py`), which constructs a `build_system_prompt()` function. This means the AI control plane is always aware of current cluster state — it can reason about which nodes are drifted, what roles are assigned, and what future roles are planned, all without direct infrastructure access.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **DRIFT** | A status flag indicating that a node's defined configuration (roles/services) does not match its detected live state. Signals a configuration mismatch. |
| **SYNCED** | A status flag indicating that a node's defined configuration matches its detected live state. The node is consistent. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles (what it should be), detected roles (what it is), and future roles (what it will become). |
| **NFS** | Network File System — a protocol allowing a node to share directories over the network so other nodes can mount and access them remotely. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where a language model retrieves relevant documents from a vector database before generating a response, improving accuracy. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **STT / TTS** | Speech-to-Text (converting audio to written text) and Text-to-Speech (converting written text to audio), respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference workloads. |
| **ML** | Machine Learning — a subset of AI focused on training models that learn patterns from data rather than following explicit rules. |
| **Playbook** | An Ansible file (YAML) that defines a set of tasks to automate on target nodes. |
| **Inventory** | An Ansible configuration file (here `inventory.json`) that lists target hosts, their addresses, and connection parameters. |
| **Stateless** | A design principle where a system component does not retain session or workload data between operations — here, `ai-master` orchestrates but doesn't run heavy services. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:33 AM EST.*
