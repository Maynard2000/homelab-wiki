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

| File | Role |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is declared to run vs. what it actually runs.
- **Services** — declared service bindings vs. live service state.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. This evaluation produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster health and role alignment.

### Dynamic Address Resolution

All playbooks and tooling reference nodes by hostname variable rather than literal IP. The pattern `${INVENTORY.<hostname>.ip}` resolves at runtime from `inventory.json`. This eliminates stale-reference bugs when hardware is swapped or IPs change via DHCP.

### Stateless Controller Design

`ai-master` runs no GPU workloads, no inference servers, and no heavy data-plane services. It exists solely to:

1. Host `raphael-web` (the Raphael control plane UI/API).
2. Serve as the Ansible execution node for all provisioning playbooks.
3. Maintain the `homelab-iac` repository as the canonical IaC source.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy — meaning a failed or interrupted playbook will not freeze the cluster or block other nodes. Each playbook run is a deliberate, human-approved action.

### Provisioning Flow

1. **Define** desired state in `profile_infra.yaml` (role slots, service bindings).
2. **Map** hostnames to addresses in `inventory.json`.
3. **Execute** Ansible playbooks from `ai-master` targeting specific nodes.
4. **Verify** drift status via the Cluster 3-State evaluation (defined vs. detected).
5. **Reconcile** any `DRIFT` nodes with a follow-up playbook run.

### Service Assignments by Node

| Hostname | Key Services Deployed |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

### Integration with Raphael Tooling

The `lab-runner` Python package reads node configuration from the same `profile_infra.yaml` and `inventory.json` files. Its `reload_registry()` function and `build_system_prompt()` function consume the Cluster 3-State data to produce context-aware system prompts for the Raphael AI, ensuring the AI always knows which nodes are healthy, drifted, or pending role changes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing server configs through version-controlled code rather than manual setup. |
| **Cluster 3-State Model** | A drift-detection pattern where each node has three evaluated states: *defined* (what it should be), *detected* (what it is), and *future* (planned changes). |
| **DRIFT** | A status flag indicating a node's defined configuration does not match its detected live state. |
| **SYNCED** | A status flag indicating a node's defined and detected states are in agreement. |
| **IaC Repository** | The `homelab-iac` Git repo — the single source of truth for all infrastructure definitions. |
| **`inventory.json`** | The file mapping every homelab hostname to its IP address and SSH connection details. |
| **`profile_infra.yaml`** | The file defining which role slots and services each node should run. |
| **`raphael-web`** | The Raphael control plane web interface, hosted on `ai-master`. |
| **`raphael-router`** | The fast-triage routing service on `orin-nano` that directs requests to the appropriate inference tier. |
| **`raphael-stt` / `raphael-tts`** | Speech-to-text and text-to-speech services running on `orin-nano`. |
| **`raphael-rag`** | The Retrieval-Augmented Generation service on `orin-nano`, paired with Qdrant. |
| **`llama-server`** | The local LLM inference server (llama.cpp-based) running on GPU nodes for text generation. |
| **Qdrant** | A vector database used for storing and querying embeddings in the RAG pipeline. |
| **NFS** | Network File System — a protocol for sharing files across networked machines. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **Stateless Controller** | A design principle where the Ansible control node (`ai-master`) holds no persistent workload state, making it easy to rebuild or replace. |
| **No-Automatic-Halt** | A policy ensuring that playbook failures never freeze the cluster; all recovery is manual and deliberate. |
| **`lab-runner`** | A Python package that reads cluster state

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:24 AM EST.*
