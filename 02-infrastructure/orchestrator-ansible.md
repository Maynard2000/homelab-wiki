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

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** versus **detected** state across two dimensions:

- **Roles** — what services a node is *supposed* to run vs. what it is *actually* running.
- **Services** — declared service assignments vs. live service state.

When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it reports `SYNCED`. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

The **future roles** field allows pre-declaring intended roles for a node before they are deployed, enabling roadmap tracking within the same inventory structure.

### Key Configuration Files

| File | Location | Purpose |
|:---|:---|:---|
| `inventory.json` | `~/homelab-iac` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | `~/homelab-iac` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | `~/homelab-iac` | Canonical architecture documentation |
| `__init__.py` | `lab-runner/tools/` | Drift detection logic, system prompt builder |

### Raphael Service Assignments by Node

The `profile_infra.yaml` file assigns specific Raphael services to each role slot:

- **`ai-master`**: `raphael-web` (control plane UI and orchestration).
- **`orin-nano`**: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports.
- **`maynard-Z170N-Gaming-5`**: `llama-server` for fast code and ops inference tasks.
- **`agx-orin`**: `llama-server` for high-context deep reasoning, plus a Qdrant/RAG mirror and vision/ML offload capabilities.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** — Update `inventory.json` or `profile_infra.yaml` to reflect desired state.
2. **Plan** — Run the relevant Ansible playbook in check/dry-run mode.
3. **Approve** — Explicitly approve the playbook execution (no automatic halt or auto-apply).
4. **Execute** — Run the playbook against target nodes using inventory-resolved addresses.

### Drift Monitoring Integration

The drift detection in `lab-runner` is not a standalone cron job — it is integrated into the Raphael system prompt builder. When Raphael constructs its context, it reads the current node registry, evaluates each node's 3-state model, and includes the drift status in its operational awareness. This means drift is surfaced conversationally during normal Raphael interactions rather than requiring a separate monitoring dashboard.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — Ansible playbooks for provisioning and configuring each node role.
- **`inventory.json`** — Dynamic host resolution (no hardcoded IPs).
- **`profile_infra.yaml`** — Infrastructure profile definitions including role slots and service mappings.
- **`ARCHITECTURE.md`** — Living documentation of the cluster architecture and design decisions.

### No Automatic Halt Policy

A critical design principle: the system **never automatically halts**. If a configuration change is detected or a drift condition arises, the system flags it but does not stop services or block operations. All corrective actions require explicit Ansible playbook approval. This prevents cascading failures from automated remediation and ensures the operator retains full control over infrastructure state changes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **DRIFT** | A status flag indicating that a node's defined (intended) configuration does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — no drift. |
| **Cluster 3-State Model** | A framework evaluating each node across three dimensions: defined roles (intended), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Inventory** | An Ansible concept — a mapping of hostnames to connection details (IPs, credentials, variables). |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running heavy workloads. |
| **Stateless** | A design where a node does not persist critical workload state locally, making it easy to replace or rebuild. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:04 PM EST.*
