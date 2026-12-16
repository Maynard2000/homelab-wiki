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

The `homelab-iac` repository contains the Ansible playbooks, inventory definitions, and infrastructure profiles that govern the entire cluster. Key components include:

- **`inventory.json`** — The authoritative hostname-to-IP mapping. Every playbook references hosts through this file rather than hardcoding addresses. This is the single point of truth for network topology.
- **`profile_infra.yaml`** — Defines the role slots for each node, including which services are assigned, what hardware profiles apply, and what the expected future state is. This file drives the 3-state drift detection logic.
- **`ARCHITECTURE.md`** — Documents the cluster design, role assignments, and the dynamic resolution strategy.

### Drift Detection (Cluster 3-State Model)

The drift detection system evaluates each node across three dimensions:

1. **Defined Roles** — What the node *should* be running according to `profile_infra.yaml`.
2. **Detected Roles** — What the node is *actually* running, discovered at runtime.
3. **Future Roles** — Planned or upcoming role changes that haven't been applied yet.

The comparison logic is implemented in the `lab-runner` tooling. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either pair diverges, the node is flagged as `DRIFT`; otherwise it's marked `SYNCED`. This produces a status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This output feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `orin-nano` node carries the heaviest service load, acting as the sensory hub with speech processing, vector database, wiki, and network file sharing all co-located.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops or pauses on its own. Any configuration change — whether adding a service, reassigning a role, or updating an IP — requires explicit playbook approval and execution. This prevents unintended cluster disruptions.

### Dynamic Address Resolution

Playbooks never contain hardcoded IPs. Instead, they reference inventory variables like `${INVENTORY.orin-nano.ip}`. When a node's IP changes (e.g., after a DHCP renewal or network reconfiguration), updating `inventory.json` is sufficient — all playbooks automatically pick up the new address on the next run.

### Playbook Workflow

1. **Update `profile_infra.yaml`** to reflect the desired state (new roles, changed services, updated profiles).
2. **Update `inventory.json`** if any host addresses have changed.
3. **Run the Ansible playbook** from `ai-master` to apply changes to target nodes.
4. **Verify drift status** — the 3-state model reports `SYNCED` or `DRIFT` for each node post-execution.

### Integration with Raphael

The drift detection output is consumed by the `lab-runner` Python tooling. The `reload_registry()` function loads node configurations, and the system prompt builder incorporates cluster state into Raphael's context. This means the AI assistant always knows whether the cluster is in a clean (`SYNCED`) or drifted (`DRIFT`) state, enabling it to suggest corrective actions when needed.

### Key Design Principles

- **Statelessness of the controller**: `ai-master` runs Raphael and Ansible but doesn't host heavy workloads.
- **Single source of truth**: `inventory.json` + `profile_infra.yaml` together define the entire cluster topology.
- **Explicit changes only**: No automatic halts, no implicit state changes — everything goes through playbook approval.
- **Dynamic resolution**: All addresses and specs resolve at runtime, eliminating stale references.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing server configs through version-controlled files rather than manual setup. |
| **DRIFT** | A status flag meaning a node's actual state doesn't match its defined (expected) state. |
| **SYNCED** | A status flag meaning a node's actual state matches its defined (expected) state. |
| **NFS** | Network File System — a protocol for sharing files across machines over a network. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **GPU** | Graphics Processing Unit — a specialized processor used for accelerating AI inference workloads. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **3-State Model** | The cluster evaluation framework tracking defined roles, detected roles, and future roles per node. |
| **Playbook** | An Ansible file containing a list of tasks to automate on target nodes. |
| **Inventory** | The Ansible

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:59 AM EST.*
