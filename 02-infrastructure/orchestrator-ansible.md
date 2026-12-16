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

### Core Repository Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **Defined roles** — what the infrastructure profile declares the node should run.
- **Detected roles** — what is actually observed running on the node.
- **Future roles** — planned or upcoming role assignments.

When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. When they match, the node is `SYNCED`. This produces a status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state.

### Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the authoritative definition of which services belong to which role slot. The `lab-runner/tools/__init__.py` module loads this registry at import time via `reload_registry()` and exposes it for both drift detection and prompt construction.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The design principle is **no automatic halt** — the system never self-terminates or blocks on unexpected state. Instead, drift is surfaced for human review and remediation via targeted playbook execution.

### Workflow

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Commit** changes to the `homelab-iac` repository.
3. **Execute** the relevant Ansible playbook from `ai-master` to converge nodes toward defined state.
4. **Verify** drift status — the 3-state model reports `SYNCED` or `DRIFT` per node.

### Key Design Constraints

- The Ansible controller (`ai-master`) is stateless for workloads; it only orchestrates.
- No hardcoded IPs — all addresses resolve via `${INVENTORY.<hostname>.ip}` variables.
- Playbook approval is always explicit; no automatic execution or halt triggers.
- The `lab-runner` registry reloads on import, ensuring the AI system prompt always reflects current infrastructure state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state. |
| **NFS** | Network File System — a protocol allowing remote hosts to access shared file storage over the network. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where relevant documents are retrieved and injected into a model's context to improve accuracy. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — no drift present. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **STT** | Speech-to-Text — converting spoken audio into written text (transcription). |
| **Cluster 3-State Model** | An architecture pattern tracking each node's *defined* roles, *detected* roles, and *future* roles to surface configuration drift. |
| **Playbook** | An Ansible file containing ordered tasks that define how to configure or deploy something. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, SSH keys, groups). |
| **Stateless (controller)** | A design where the orchestration node does not run production workloads itself, reducing blast radius. |
| **`llama-server`** | A lightweight server for running large language models locally on GPU hardware. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:44 AM EST.*
