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

## Configuration & Components

### Inventory & Profile Files

The provisioning system relies on a clean separation between **what exists** (inventory) and **what should exist** (profile).

**`inventory.json`** is the live registry. Each host entry contains:

- IP address (referenced in playbooks as `${INVENTORY.<hostname>.ip}`)
- Connection details (SSH user, port)
- Role definitions split into three sub-keys: `defined`, `detected`, and `future`
- Service mappings under a `services` key, also split into `defined` vs `detected`

**`profile_infra.yaml`** declares the desired state — which role slots are assigned to which hostnames, what services run on each node, and infrastructure-level profiles (e.g., NFS exports, GPU assignments). This file is the authoritative "plan" that Ansible reconciles against the detected reality.

### Drift Detection

Drift is computed programmatically in the `lab-runner` tooling. For each node, the system compares:

- `roles.defined` vs `roles.detected`
- `services.defined` vs `services.detected`

If either pair diverges, the node is flagged `DRIFT`. If both match, it is `SYNCED`. This status is surfaced in the Cluster 3-State Architecture report, giving a quick-glance health check across the entire fleet.

### Role Slot Assignments

Each node occupies a specific role slot with clearly bounded responsibilities:

| Hostname | Role Slot | Key Services |
|:---|:---|:---|
| `ai-master` | Control Plane | `raphael-web`, Ansible |
| `orin-nano` | Sensory & RAG Hub | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | Tier-1 Fast Tactician | `llama-server` (fast code & ops) |
| `agx-orin` | Tier-2 Deep Strategist | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `orin-nano` node carries the densest service load — it acts as the sensory gateway handling speech-to-text, text-to-speech, the fast triage router, vector database (Qdrant), the RAG pipeline, and NFS file sharing for the cluster.

## Deployment & Wiring

### Ansible Execution Model

All provisioning runs from `ai-master` against the inventory defined in `inventory.json`. The workflow is:

1. **Define intent** in `profile_infra.yaml` (role slots, service assignments).
2. **Run playbook** from `~/homelab-iac` on `ai-master`.
3. **Ansible reconciles** desired state against detected state on each target node.
4. **Drift report** is generated — nodes are marked `SYNCED` or `DRIFT`.

No playbook execution is automatic. Every change requires explicit approval and invocation, preventing unintended configuration cascades.

### Address Resolution

Playbooks never hardcode IPs. Instead, they reference address variables like `${INVENTORY.ai-master.ip}` or `${INVENTORY.orin-nano.ip}`. These resolve at runtime from `inventory.json`, meaning IP changes only require a single-file update rather than edits across multiple playbooks.

### Service Wiring by Tier

- **Tier-1 (`maynard-Z170N-Gaming-5`)** runs `llama-server` for fast, latency-sensitive inference tasks — code generation, ops queries.
- **Tier-2 (`agx-orin`)** runs `llama-server` for high-context deep reasoning, plus a Qdrant/RAG mirror and vision/ML offload workloads.
- **Sensory Hub (`orin-nano`)** routes requests via `raphael-router`, handles audio I/O (`raphael-stt`/`raphael-tts`), and serves as the primary RAG and NFS node.
- **Control Plane (`ai-master`)** stays lightweight — only `raphael-web` and the Ansible controller.

### Integration with Lab-Runner

The `lab-runner` Python tooling reads the inventory and profile files to build system prompts and architecture reports. It calls `reload_registry()` to pick up changes and generates the Cluster 3-State Architecture section dynamically, ensuring the Raphael control plane always has an accurate, up-to-date view of cluster topology.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and provisioning servers using declarative YAML playbooks. |
| **DRIFT** | A status flag indicating that a node's defined (intended) configuration does not match its detected (actual) configuration. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — no action needed. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **ML** | Machine Learning — algorithms that learn patterns from data to make predictions or decisions. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **`llama-server`** | The inference server binary that hosts and serves LLM models for API-based query handling. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three role states: defined (intended), detected (actual), and future (planned). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Inventory** | The Ansible registry (`inventory.json`) mapping hostnames to connection details and role metadata. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:05 PM EST.*
