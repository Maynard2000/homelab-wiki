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

The `lab-runner` tooling evaluates each node's configuration programmatically. For every host in the inventory, the system compares:

- **Defined roles** — what the infrastructure profile declares the node should run.
- **Detected roles** — what is actually observed running on the node.
- **Future roles** — planned or upcoming role assignments.

If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds directly into the Raphael system prompt, giving the AI awareness of infrastructure state before executing any provisioning action.

---

## Configuration & Components

### Core Repository Structure

The `homelab-iac` repository contains the Ansible playbooks, inventory, and infrastructure profiles. Key components include:

| Component | Location | Purpose |
|:---|:---|:---|
| `inventory.json` | `homelab-iac/` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | `homelab-iac/` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | `homelab-iac/` | Canonical architecture documentation |
| Playbooks | `homelab-iac/` | Ansible playbooks for provisioning |

### Infrastructure Profiles (`profile_infra.yaml`)

This file is the declarative heart of the provisioning system. It defines:

- **Role slots** — which logical role each node occupies (Control Plane, Sensory & RAG Hub, Tier-1 Fast Tactician, Tier-2 Deep Strategist).
- **Service assignments** — which services (`raphael-web`, `raphael-router`, `llama-server`, `raphael-stt`/`tts`, `raphael-rag`, Qdrant, NFS, OtterWiki) are bound to each node.
- **Infrastructure profiles** — hardware-aware configuration templates that adapt to each node's capabilities.

### Dynamic Address Resolution

All playbooks reference addresses through inventory variables rather than literals. The variable pattern is:

```
${INVENTORY.<hostname>.ip}
```

This means if a node's IP changes (e.g., DHCP renewal), updating `inventory.json` is the only change required — all playbooks, service configs, and cross-node references resolve automatically.

### Raphael Control Plane Integration

The `lab-runner` tools module (`lab-runner/tools/__init__.py`) loads the node registry and builds structured system prompts. The `build_system_prompt()` function assembles tool descriptions and infrastructure state into a context that Raphael uses to understand the cluster before taking action. The `reload_registry()` function ensures the registry stays current.

---

## Deployment & Wiring

### Execution Model

Ansible runs exclusively from `ai-master`. The workflow follows a strict approval-gated model:

1. **Define** — Update `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. **Review** — Drift detection identifies divergence between defined and detected states.
3. **Approve** — Changes require explicit Ansible playbook approval. No automatic halt or execution occurs without human sign-off.
4. **Execute** — Run the relevant playbook from `ai-master` to reconcile state.

### Playbook Execution

Playbooks are executed from the `~/homelab-iac` directory on `ai-master`. The Ansible controller connects to target nodes using credentials and addresses resolved from `inventory.json`. Each playbook targets specific role slots or individual hosts as needed.

### Service Deployment by Node

| Node | Deployed Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`/`tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

### Drift Monitoring Integration

The drift detection output feeds into the Raphael system prompt via `build_system_prompt()`. This creates a feedback loop: Ansible provisions nodes → drift detection evaluates state → Raphael understands current infrastructure → provisioning decisions are made → Ansible executes. This loop is entirely manual-gated, preventing unintended infrastructure changes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, provisioning, and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to learn patterns from data. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined configuration matches its detected state. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing ordered tasks and configurations to apply to target hosts. |
| **Inventory** | An Ansible concept — a mapping of host

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:48 PM EST.*
