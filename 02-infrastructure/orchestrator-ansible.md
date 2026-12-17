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

The `lab-runner` tooling evaluates each node's state programmatically. For every host in the inventory, the system compares:

- **Defined roles** — what the infrastructure profile declares the node should run.
- **Detected roles** — what is actually observed running on the node.
- **Future roles** — planned or upcoming role assignments.

If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it is `SYNCED`. This produces a status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift detection feeds into the Raphael control plane's system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of infrastructure state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror |

The `profile_infra.yaml` file is the authoritative definition for these assignments. Role slots are referenced by name (e.g., `Control Plane`, `Sensory & RAG Hub`) and resolved at playbook execution time.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning follows an **explicit approval** model:

1. **No automatic halt** — the system never stops itself. Changes to infrastructure state require a deliberate Ansible playbook run.
2. **Dynamic inventory resolution** — playbooks reference `${INVENTORY.<hostname>.ip}` variables rather than hardcoded addresses, so IP changes in `inventory.json` propagate without playbook modification.
3. **Stateless controller** — `ai-master` runs the Ansible controller and `raphael-web` but is not a deployment target for GPU workloads or heavy inference.

### Drift Detection Workflow

The `lab-runner` Python tooling (`tools/__init__.py`) performs drift detection at runtime:

1. `reload_registry()` loads the current tool and node registry.
2. Node configuration is iterated from the inventory.
3. For each host, `roles` and `services` dicts are compared (defined vs. detected).
4. Status lines are generated and appended to the system prompt context.

This means drift awareness is **continuous** — every time the Raphael control plane builds a system prompt, it includes the latest cluster state snapshot.

### Playbook Repository Location

| Item | Detail |
|:---|:---|
| Repository path | `~/homelab-iac` on `ai-master` |
| Controller node | `ai-master` |
| Inventory source | `inventory.json` |
| Profile source | `profile_infra.yaml` |

### Integration with Raphael Control Plane

The drift detection output is consumed by `build_system_prompt()` in `lab-runner`, which assembles the AI assistant's context. This creates a feedback loop: Ansible provisions infrastructure → drift detection evaluates state → Raphael's system prompt reflects current cluster topology → the AI can reason about infrastructure changes intelligently.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, provisioning, and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a vector store before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a node to mount and access files over the network as if they were local. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models that learn patterns from data. |
| **Drift** | A state mismatch between what infrastructure is *defined* to be (desired state) and what it *actually* is (detected state). Flagged as `DRIFT` in the 3-State model. |
| **SYNCED** | The opposite of drift — defined and detected states match, meaning the node is in its expected configuration. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three role states: *defined* (intended), *detected* (actual), and *future* (planned), enabling drift detection. |
| **Control Plane** | The node responsible for orchestration and management — in this homelab, `ai-master` hosts the Ansible controller and Raphael web interface. |
| **`llama-server`** | A service that runs large language model inference on bare-metal hardware, used on both `maynard` (fast tasks) and `agx-orin` (deep reasoning). |
| **Qdrant** | An open-source vector database used for storing and searching embeddings, central to the RAG pipeline. |
| **System Prompt** | The initial context block provided to an AI model at the start of a conversation

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:22 AM EST.*
