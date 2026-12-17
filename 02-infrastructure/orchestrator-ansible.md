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
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration programmatically. For every host defined in the inventory, the system compares:

- **`roles.defined`** vs. **`roles.detected`** — what Ansible expects vs. what is actually running.
- **`services.defined`** vs. **`services.detected`** — declared services vs. active services.

If either comparison diverges, the node is flagged `DRIFT`. If all match, it is marked `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state before executing any tool or playbook.

### Dynamic Address Resolution

All playbooks reference nodes through inventory variables rather than literal IPs. The variable pattern is:

```
${INVENTORY.<hostname>.ip}
```

This means `inventory.json` is the **only** place IP addresses are stored. If a node's address changes, a single edit to `inventory.json` propagates across every playbook, role, and variable reference automatically.

### Role Slot Definitions

`profile_infra.yaml` defines the role taxonomy. Each node is assigned a **role slot** (Control Plane, Sensory & RAG Hub, Tier-1 Fast Tactician, Tier-2 Deep Strategist) with associated services. The `lab-runner` tooling reads these definitions and compares them against detected runtime state to produce the drift report.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master`. The playbook repository lives at `~/homelab-iac`. Execution flow:

1. **Inventory load** — Ansible reads `inventory.json` to resolve all target hosts and connection parameters.
2. **Profile resolution** — `profile_infra.yaml` is parsed to determine which roles and services each node should carry.
3. **Playbook execution** — Roles are applied per-node. No automatic halt occurs; all changes require explicit playbook approval.

### Drift Detection Wiring

The `lab-runner/tools/__init__.py` module handles drift detection at runtime:

- `reload_registry()` loads the tool registry and node configuration.
- Node configuration is iterated; for each host, defined vs. detected roles/services are compared.
- Results are formatted into the Cluster 3-State Architecture section of the system prompt.
- `build_system_prompt()` assembles the final prompt including drift status, making cluster state available to Raphael before any action.

### Approval-Gated Changes

A critical design principle: **no automatic halt** is ever triggered by the provisioning system. All infrastructure changes flow through explicit Ansible playbook approval. This prevents accidental service disruption while maintaining full automation capability when changes are intentionally invoked.

### Integration Points

| Component | Integration |
|:---|:---|
| `raphael-web` | Consumes drift status via system prompt |
| `lab-runner` | Executes drift detection, tool registry |
| `inventory.json` | Single source of truth for addresses |
| `profile_infra.yaml` | Role slot and service definitions |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative playbooks written in YAML. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel computations, used here for AI inference. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected runtime state. |
| **SYNCED** | A status flag indicating that a node's defined configuration matches its detected runtime state. |
| **Cluster 3-State Model** | An architecture pattern evaluating each node across three dimensions: defined roles, detected roles, and future roles. |
| **Playbook** | An Ansible file containing ordered tasks and roles to execute against target hosts. |
| **Role Slot** | A predefined category in the infrastructure profile assigning specific responsibilities to a node. |
| **System Prompt** | The initial instruction set given to an AI model, here dynamically built to include live cluster state. |
| **Registry** | A catalog of available tools and their metadata, loaded by `lab-runner` for AI-assisted operations. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:38 PM EST.*
