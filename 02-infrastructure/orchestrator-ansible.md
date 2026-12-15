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

### Drift Detection Logic

The `lab-runner` tooling reads node configuration from the inventory and performs a **3-state comparison** for each host:

1. **Defined roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected roles** — what the node *is actually* running.
3. **Future roles** — planned or upcoming role assignments.

The drift check is straightforward: if `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. Otherwise it's `SYNCED`. This output feeds into the Raphael system prompt builder, giving the AI real-time awareness of cluster state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & system prompt builder |

### Dynamic Address Resolution

Addresses are never hardcoded. Playbooks reference variables like `${INVENTORY.ai-master.ip}`, which resolve at runtime from `inventory.json`. This means IP changes, node replacements, or network reconfigurations only require a single update to the inventory file — all downstream playbooks and role assignments follow automatically.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy — meaning the cluster never enters an undefined or paused state due to a failed check. Instead, drift is reported and requires human-initiated playbook approval to reconcile.

### Playbook Repository

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — orchestration scripts for provisioning, configuration, and service deployment.
- **Roles** — Ansible roles mapping to each node's responsibilities (router, inference, RAG, etc.).
- **Inventory & profiles** — the `inventory.json` and `profile_infra.yaml` files that drive all dynamic resolution.

### Drift Reporting Pipeline

The `lab-runner` tools module (`lab-runner/tools/__init__.py`) provides the drift detection pipeline:

1. `reload_registry()` loads available tools and their metadata.
2. Node configuration is iterated from inventory data.
3. For each host, defined vs. detected roles/services are compared.
4. Output is formatted as a **Cluster 3-State Architecture** report with per-node drift status.
5. This report is injected into the Raphael system prompt via `build_system_prompt()`, giving the AI contextual awareness of current cluster health.

### Deployment Flow

```
ai-master (Ansible Controller)
  ├── Reads inventory.json → resolves IPs
  ├── Reads profile_infra.yaml → assigns roles
  ├── Executes playbooks → configures target nodes
  └── lab-runner → detects drift → reports to Raphael
```

Changes propagate from the control plane outward. Target nodes (`orin-nano`, `maynard-Z170N-Gaming-5`, `agx-orin`) receive their configuration via Ansible and run their assigned services. The `lab-runner` then validates that detected state matches defined state, closing the loop.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **DRIFT** | A status flag indicating that a node's actual configuration differs from its defined/intended configuration. |
| **SYNCED** | A status flag indicating that a node's actual configuration matches its defined/intended configuration. |
| **3-State Model** | The architecture pattern of tracking each node's *defined* roles, *detected* (actual) roles, and *future* (planned) roles. |
| **Playbook** | An Ansible script (YAML) that defines automation tasks to run on target nodes. |
| **Role** | In Ansible, a reusable unit of configuration containing tasks, templates, and variables for a specific service or function. |
| **Control Plane** | The node responsible for orchestrating and managing other nodes — in this case, `ai-master`. |
| **Qdrant** | A vector database used for storing and searching embeddings, commonly paired with RAG systems. |
| **llama-server** | A lightweight server for running large language models locally for inference tasks. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:06 PM EST.*
