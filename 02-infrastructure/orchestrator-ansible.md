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
| Control Plane | `ai-master` | Raphael control plane, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Router, STT/TTS, Qdrant, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, RAG mirror, vision |

## Configuration & Components

### Inventory & Profile Files

The provisioning system relies on a clean separation between **what exists** (inventory) and **what should exist** (profile). This two-file pattern eliminates ambiguity:

- **`inventory.json`** is the live registry. Each node entry contains its hostname, IP address, SSH connection details, and any runtime metadata. Address variables follow the pattern `${INVENTORY.<hostname>.ip}`, ensuring that a single IP change propagates everywhere without manual edits.
- **`profile_infra.yaml`** declares the desired state. It maps each node to a **role slot** (e.g., Control Plane, Sensory & RAG Hub), assigns services (e.g., `raphael-web`, `raphael-router`, `raphael-stt`/`tts`, `raphael-rag`), and defines infrastructure profiles that Ansible playbooks consume at runtime.

### Cluster 3-State Drift Detection

The `lab-runner` tooling reads both files and produces a per-node status line. For every host, the system compares:

- **`defined_roles`** — what `profile_infra.yaml` declares the node should run.
- **`detected_roles`** — what the node is actually running (gathered at runtime).
- **`future_roles`** — planned or staged roles not yet active.

If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged **`DRIFT`**. Otherwise it is **`SYNCED`**. This produces output like:

```
- ai-master [SYNCED]: defined_roles=control-plane, detected_roles=control-plane, future_roles=
- orin-nano [DRIFT]: defined_roles=sensory-hub, detected_roles=control-plane, future_roles=
```

This drift detection is non-destructive. It surfaces discrepancies for human review but **never triggers an automatic halt or rollback**. All corrective actions require explicit playbook execution.

### Service Assignments by Role

Each role slot carries a defined service bundle. The key service mappings from `profile_infra.yaml` include:

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model is **pull-to-review, push-to-apply**:

1. **Inventory refresh** — `inventory.json` is updated when nodes join or change. No playbook runs against stale addresses.
2. **Profile validation** — `profile_infra.yaml` is reviewed for role-slot alignment before any playbook targets a node.
3. **Playbook approval** — changes are applied only after explicit approval. There is no automatic halt mechanism; the system trusts the operator to gate execution.

### Ports & Connectivity

Nodes communicate over SSH for Ansible orchestration. The `raphael-router` on `orin-nano` acts as the fast triage router, directing inference requests to the appropriate `llama-server` instance on `maynard-Z170N-Gaming-5` (Tier-1) or `agx-orin` (Tier-2). NFS is served from `orin-nano` for shared storage access across the cluster.

### Drift Detection in CI/CD

The `lab-runner` tools (`tools/__init__.py`) load the inventory and profile files at startup via `reload_registry()`. The `build_system_prompt()` function assembles the current cluster state — including drift status — into a structured context that Raphael's control plane can consume for decision-making. This means drift visibility is always current without requiring a separate monitoring stack.

### Key Design Principles

- **Stateless controller**: `ai-master` orchestrates but does not run heavy workloads.
- **Dynamic resolution**: All IPs and specs come from `inventory.json` and `profile_infra.yaml`, never hardcoded.
- **No automatic halt**: Drift is reported, not acted upon. Human approval gates all changes.
- **Role-slot abstraction**: Nodes are identified by their functional role, not just hostname, making hardware swaps straightforward.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions. |
| **CI/CD** | Continuous Integration / Continuous Deployment — automated pipelines for testing and deploying changes. |
| **DRIFT** | A status flag indicating that a node's defined role/service state does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Role Slot** | A functional category assigned to a node (e.g., Control Plane, Tier-1 Fast Tactician) that determines which services it runs. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **`inventory.json`** | The live registry file mapping hostnames to IP addresses and connection details. |
| **`profile_infra.yaml`** | The desired-state file declaring role slots, service assignments, and infrastructure profiles for each node. |
| **`llama-server`** | The inference server process running LLM models on GPU

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:45 PM EST.*
