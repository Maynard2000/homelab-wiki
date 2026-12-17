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
| `inventory.json` | Hostname-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running (probed at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift status is computed by comparing defined vs. detected roles and services. If either set diverges, the node is flagged `DRIFT`; otherwise it is `SYNCED`. This logic is implemented in the `lab-runner` tooling (`tools/__init__.py`), which iterates over all nodes in the inventory, extracts their `roles` and `services` dictionaries, and produces a status line per host:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This output feeds into the Raphael control plane's system prompt builder (`build_system_prompt`), giving the AI agent real-time awareness of cluster state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the authoritative source for these mappings. Role slot definitions reference inventory variables rather than literal addresses, keeping the configuration portable across network changes.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning runs from `ai-master` as the Ansible control node. The workflow follows a strict **approval-before-execution** model:

1. **Plan** — Playbooks are authored or updated in `~/homelab-iac`.
2. **Review** — Changes are inspected; no automatic halt or rollback occurs.
3. **Execute** — Explicit playbook approval triggers the run against target nodes.

This design ensures that no node state changes without human intent.

### Dynamic Address Resolution

Playbooks reference nodes by hostname using inventory variables:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
```

These resolve at runtime from `inventory.json`, eliminating stale IP references. When a node's address changes, only `inventory.json` needs updating — all playbooks and role definitions inherit the new value automatically.

### Drift Monitoring Integration

The `lab-runner` tooling integrates with the Ansible inventory to produce cluster state reports. The `reload_registry()` function loads tool definitions, while `build_system_prompt()` assembles context including the Cluster 3-State architecture summary. This means drift detection is not a separate cron job or monitoring stack — it's woven into the AI agent's operational awareness.

### Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for each node's provisioning
- Role definitions referenced by `profile_infra.yaml`
- The `ARCHITECTURE.md` canonical reference
- Inventory files (`inventory.json`)

All infrastructure changes flow through this repository, making it the single audit trail for the homelab's state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing server configs through version-controlled files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing one machine to share files/directories with others over the network. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — algorithms that learn patterns from data to make predictions or decisions. |
| **DRIFT** | A status flag indicating a node's actual state differs from its defined/intended state. |
| **SYNCED** | A status flag indicating a node's actual state matches its defined/intended state. |
| **Cluster 3-State Model** | The architecture pattern evaluating each node across defined roles, detected roles, and future roles. |
| **Control Plane** | The node responsible for orchestration and management, not heavy workloads. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target nodes. |
| **Inventory** | The mapping of hostnames to connection details (IPs, SSH keys) used by Ansible. |
| **Qdrant** | A vector database used for storing and searching embeddings in RAG pipelines. |
| **llama-server** | A lightweight server for running large language model inference on bare-metal hardware. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:05 PM EST.*
