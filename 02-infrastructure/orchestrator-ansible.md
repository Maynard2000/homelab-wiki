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

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **`roles.defined`** — what the playbook declares the node should be.
- **`roles.detected`** — what the node is actually running.
- **`services.defined`** vs **`services.detected`** — same comparison at the service level.

If either roles or services diverge between defined and detected, the node is flagged `DRIFT`. When both match, it's `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state before it takes any action.

### Role Slot Definitions

Role slots are defined in `profile_infra.yaml` and referenced by Ansible playbooks. Each slot maps to exactly one active hostname at a time. The slot system decouples logical role assignment from physical hardware — if `orin-nano` is replaced, you update the slot mapping in `profile_infra.yaml` and the inventory, not every playbook.

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from `~/homelab-iac`. The controller is stateless — it does not host workloads beyond `raphael-web` and the playbook repository itself. All target nodes are addressed via inventory variables, never hardcoded IPs.

### Playbook Execution Model

Changes to infrastructure are applied through explicit Ansible playbook runs. The system enforces a **no automatic halt** policy — meaning the provisioning pipeline never stops itself unexpectedly. Any state change requires deliberate playbook approval and execution. This prevents runaway automation from destabilizing the cluster.

### Drift Monitoring Integration

The `lab-runner` tools module (`lab-runner/tools/__init__.py`) loads the node registry via `reload_registry()` and generates cluster state summaries. These summaries are injected into the Raphael system prompt, ensuring the AI assistant always has current drift status before responding to operational queries or initiating changes.

### Wiring Summary

| Component | Location | Function |
|:---|:---|:---|
| Ansible controller | `ai-master` (`~/homelab-iac`) | Orchestrates all provisioning |
| Inventory | `inventory.json` | Hostname/IP resolution |
| Role profiles | `profile_infra.yaml` | Role slot definitions |
| Drift detection | `lab-runner/tools` | 3-state comparison |
| Raphael web | `ai-master` | Control plane UI/API |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages remote systems using declarative YAML playbooks. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **DRIFT** | A status flag indicating that a node's actual configuration differs from what the playbook declares it should be. |
| **SYNCED** | A status flag indicating that a node's actual configuration matches its declared (defined) state. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three states: what it's defined to be, what it's detected as, and what it's planned to become (future roles). |
| **Role Slot** | A logical position in the cluster (e.g., "Control Plane") that maps to exactly one physical node at a time, decoupling role assignment from hardware identity. |
| **Stateless Controller** | A design principle where the Ansible control node holds no persistent workload state — it only orchestrates, never serves production traffic. |
| **Playbook** | A YAML file in Ansible that defines a sequence of tasks to automate on target nodes. |
| **Inventory** | The Ansible configuration file (here `inventory.json`) listing all managed hosts and their connection parameters. |
| **`llama-server`** | A lightweight HTTP server for running large language models locally, used on GPU-equipped nodes for inference. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:38 PM EST.*
