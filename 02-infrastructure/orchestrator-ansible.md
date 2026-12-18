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
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is declared to run vs. what it actually runs.
- **Services** — declared service bindings vs. live service state.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. This check runs as part of the system prompt builder, producing a structured status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

The `future_roles` field allows forward-planning — a node can be assigned roles it hasn't yet received, without triggering false drift alerts.

### Raphael Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

The `orin-nano` node carries the densest service load, acting as the sensory hub for voice (STT/TTS), retrieval-augmented generation (RAG), and network-attached storage (NFS). The two GPU nodes split inference duties by latency profile: `maynard` handles fast tactical tasks, while `agx-orin` handles high-context deep reasoning workloads.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** — Update `profile_infra.yaml` with desired role/service state.
2. **Inventory** — `inventory.json` resolves hostnames to live IPs.
3. **Execute** — Run the relevant playbook; Ansible connects to each target node.
4. **Verify** — Drift detection compares defined vs. detected state post-run.

No playbook runs automatically. Every change requires **explicit approval**, preventing unintended infrastructure mutations.

### Port & Service Wiring

Service discovery is handled through the inventory variable system. Playbooks reference `${INVENTORY.<hostname>.ip}` rather than hardcoded addresses, meaning:

- IP changes only require an `inventory.json` update.
- Playbooks remain portable across network reconfigurations.
- No stale references accumulate in role files.

### Drift Detection Integration

The drift check is embedded in the `lab-runner` system prompt builder (`build_system_prompt`). On each invocation, it:

1. Loads the node registry via `reload_registry()`.
2. Iterates all nodes, comparing `roles.defined` vs. `roles.detected` and `services.defined` vs. `services.detected`.
3. Outputs a structured status block appended to the system prompt, giving Raphael real-time awareness of cluster state.

This means drift visibility is always-on — no separate monitoring stack is needed for provisioning state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems via declarative playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share storage over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like ML inference. |
| **ML** | Machine Learning — systems that learn patterns from data to make predictions. |
| **DRIFT** | A status flag indicating that a node's declared configuration differs from its actual running state. |
| **SYNCED** | A status flag indicating that a node's declared and detected states match. |
| **Cluster 3-State Model** | An architecture pattern tracking each node's *defined* roles, *detected* roles, and *future* roles to manage current and planned infrastructure. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration on target hosts. |
| **Inventory** | Ansible's mapping of hostnames to connection details (IPs, credentials, variables). |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running heavy workloads. |
| **Qdrant** | A vector database used for storing and searching embeddings in RAG pipelines. |
| **`llama-server`** | A lightweight server for running large language model inference on bare-metal hardware. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:38 AM EST.*
