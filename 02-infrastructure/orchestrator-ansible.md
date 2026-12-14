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

The two-file architecture is the backbone of dynamic resolution:

**`inventory.json`** provides the network identity layer. Each host entry maps a hostname to its IP address and SSH connection parameters. Playbooks reference hosts by hostname and resolve IPs at runtime via `${INVENTORY.<hostname>.ip}` variable syntax, eliminating stale-address bugs.

**`profile_infra.yaml`** provides the role and service layer. Each node entry contains:

- **`roles`** — a dictionary with three keys: `defined` (what the node *should* be doing), `detected` (what it *is* doing), and `future` (planned role transitions).
- **`services`** — a parallel dictionary tracking defined vs. detected service states.

The drift detection logic is implemented in the `lab-runner` tooling. For each node, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either comparison fails, the node is flagged `DRIFT`; otherwise it is `SYNCED`. This produces a structured status line per node:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

### Raphael Service Assignments

Each node slot carries specific Raphael services:

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

The `orin-nano` node is the most service-dense, acting as the sensory hub handling speech-to-text, text-to-speech, vector storage via Qdrant, and network file sharing via NFS.

### Drift Detection & System Prompt Integration

The `lab-runner/tools/__init__.py` module integrates drift detection into the Raphael system prompt builder. The `build_system_prompt()` function assembles tool metadata from the `REGISTRY`, while the cluster-state section iterates over all nodes defined in the profile, evaluates drift, and appends a **Cluster 3-State Architecture** summary. This means Raphael itself is aware of infrastructure drift in real time and can factor it into decision-making.

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. Instead, any proposed change — whether a role reassignment, service toggle, or configuration update — requires explicit playbook approval before execution. This prevents runaway automation from destabilizing the cluster.

### Directory Structure

The `homelab-iac` repository is referenced by directory identifier `DIR-006` (for inventory/profile resolution) and `DIR-008` (for the architecture documentation). The repository root at `~/homelab-iac` on `ai-master` contains the playbooks, inventory files, and role definitions that govern the entire cluster.

### Variable Resolution Flow

1. Ansible reads `inventory.json` to resolve hostname → IP mappings.
2. Playbooks reference `${INVENTORY.<hostname>.ip}` for dynamic addressing.
3. `profile_infra.yaml` supplies role slots and service definitions.
4. Drift detection compares defined vs. detected states at evaluation time.
5. Results feed into the Raphael system prompt for contextual awareness.

### Adding a New Node

To onboard a new node:

1. Add the hostname and IP to `inventory.json`.
2. Define the node's role slot and services in `profile_infra.yaml`.
3. Set `roles.defined` and `services.defined` to the desired state.
4. Run the Ansible playbook to provision the node.
5. Verify the node transitions from `DRIFT` to `SYNCED` after provisioning.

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
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | The architecture pattern where each node tracks three states: `defined` (desired), `detected` (actual), and `future` (planned). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **Control Plane** | The node responsible for orchestration, coordination, and management of the cluster. |
| **DIR-006 / DIR-008** | Internal directory identifiers used in the homelab's architecture documentation to reference specific paths. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:00 AM EST.*
