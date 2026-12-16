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

The `homelab-iac` repository is the canonical IaC (Infrastructure as Code) source. Its key components include:

- **`inventory.json`** — The dynamic host registry. Each entry maps a hostname to its IP, SSH credentials, and connection parameters. This file is the single lookup table consumed by all playbooks via Jinja2 variable interpolation.
- **`profile_infra.yaml`** — The role-slot definition file. It declares which services and roles belong to each node, including **defined roles** (what Ansible expects), **detected roles** (what is actually running), and **future roles** (planned assignments). This file drives the 3-state drift detection logic.
- **`ARCHITECTURE.md`** — Documents the cluster topology, role assignments, and design principles including the no-automatic-halt policy.

### Drift Detection Logic

The `lab-runner` tooling implements the Cluster 3-State evaluation. For each node in the inventory, the system compares:

1. **Defined roles** vs. **detected roles** — if these diverge, the node is flagged `DRIFT`.
2. **Defined services** vs. **detected services** — additional drift signal.
3. **Future roles** — tracked but not enforced; these represent planned state transitions.

The output is a structured status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This feeds into the Raphael control plane's system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

The `orin-nano` node carries the densest service load, acting as the sensory hub for voice interfaces, vector storage, and network file sharing.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning runs from `ai-master` as the Ansible control node. The workflow follows a strict approval-gated model:

1. **Edit** — Modify `inventory.json`, `profile_infra.yaml`, or role-specific playbooks in `~/homelab-iac`.
2. **Review** — Drift detection runs to compare defined vs. detected state across all nodes.
3. **Approve** — Changes require explicit Ansible playbook approval. The system never auto-halts or auto-applies.
4. **Execute** — Playbooks run against target hosts using SSH connections resolved from `inventory.json`.

### Variable Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables:

- `${INVENTORY.ai-master.ip}` — resolves to `ai-master`'s current address
- `${INVENTORY.orin-nano.ip}` — resolves to `orin-nano`'s current address
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` — resolves to the Tier-1 node
- `${INVENTORY.agx-orin.ip}` — resolves to the Tier-2 node

This pattern ensures that if a node's IP changes (e.g., DHCP renewal), only `inventory.json` needs updating — all playbooks automatically pick up the new address.

### Integration with Raphael Control Plane

The `lab-runner` Python tooling bridges Ansible state and the Raphael AI assistant:

- `reload_registry()` loads the current tool and node registry at startup.
- `build_system_prompt()` constructs the AI's context window, including the Cluster 3-State architecture summary with per-node drift status.
- This means Raphael always knows whether the cluster is `SYNCED` or experiencing `DRIFT` without manual intervention.

### Design Principles

- **Stateless controller**: `ai-master` orchestrates but doesn't run heavy workloads.
- **No automatic halt**: Infrastructure changes never trigger automatic shutdowns; all actions are gated behind explicit playbook approval.
- **Dynamic resolution**: All addresses and specs come from `inventory.json` and `profile_infra.yaml` — no stale hardcoded values.
- **Single source of truth**: The `homelab-iac` repository is the canonical definition of desired infrastructure state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Ansible** | An open-source automation tool that provisions and manages systems using YAML-based playbooks and SSH connections. |
| **DRIFT** | A status flag indicating that a node's defined configuration (what it should be) differs from its detected state (what it actually is). Signals that changes are needed. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — the node is in its desired configuration. |
| **Cluster 3-State Model** | The architecture pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Raphael** | The homelab's AI control plane and assistant system, comprising `raphael-web`, `raphael-router`, and related services. |
| **Qdrant** | An open-source vector database used for RAG (Retrieval-Augmented Generation) embeddings storage. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where retrieved documents are fed to a language model to improve response accuracy. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — voice interface services running on `orin-nano`. |
| **SSH

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:30 PM EST.*
