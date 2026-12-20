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

- **Playbooks** — top-level Ansible playbooks targeting specific role groups or individual hosts.
- **Roles** — reusable Ansible role directories (tasks, templates, handlers, defaults) for each service.
- **`inventory.json`** — the dynamic host registry mapping hostnames to IPs and SSH connection parameters.
- **`profile_infra.yaml`** — the infrastructure profile defining which roles and services are assigned to each node slot.

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what `profile_infra.yaml` declares the node *should* be running.
2. **Detected Roles** — what the node is *actually* running (gathered via Ansible facts or runtime probes).
3. **Future Roles** — planned or staged role assignments not yet active.

When defined and detected roles or services diverge, the node is flagged `DRIFT`. When they match, it is `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over the node registry and compares `roles.defined` vs `roles.detected` and `services.defined` vs `services.detected` for each host.

### Raphael Service Assignments

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

The `profile_infra.yaml` file is the authoritative source for these assignments. Any service addition, removal, or reassignment is made here first, then propagated to cluster nodes via playbook execution.

---

## Deployment & Wiring

### Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy — meaning infrastructure changes are never silently blocked or auto-rolled-back. Instead, drift is surfaced for human review, and remediation requires deliberate playbook invocation.

### Workflow

1. **Edit `profile_infra.yaml`** to declare desired state changes (new roles, service reassignments).
2. **Update `inventory.json`** if host addresses or connection details have changed.
3. **Run the relevant Ansible playbook** from `~/homelab-iac` on `ai-master`, targeting the affected hosts or role groups.
4. **Verify drift status** — the Cluster 3-State model reports `SYNCED` or `DRIFT` per node, confirming whether the cluster matches declared intent.

### Key Paths

| Item | Path / Location |
|:---|:---|
| IaC repository | `~/homelab-iac` on `ai-master` |
| Inventory file | `inventory.json` in repo root |
| Infra profile | `profile_infra.yaml` in repo root |
| Drift detection logic | `lab-runner/tools/__init__.py` |

### Design Principles

- **Stateless controller**: `ai-master` runs the control plane and Ansible but is not a workload target.
- **Dynamic resolution**: All IPs and specs come from `inventory.json` and `profile_infra.yaml` — no hardcoded addresses in playbooks.
- **Explicit approval**: No automatic halts; all changes require human-initiated playbook execution.
- **Drift visibility**: The 3-state model provides continuous awareness of cluster alignment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and provisioning servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions or decisions from data. |
| **DRIFT** | A status flag indicating that a node's actual state diverges from its declared/intended state. |
| **SYNCED** | A status flag indicating that a node's actual state matches its declared/intended state. |
| **Cluster 3-State Model** | The provisioning pattern evaluating each node across defined, detected, and future role states. |
| **Playbook** | An Ansible file containing ordered tasks and configurations to apply to target hosts. |
| **Role** | In Ansible, a reusable package of tasks, templates, and defaults for a specific service or configuration. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **LLM** | Large Language Model — a deep learning model trained on vast text data for language understanding and generation. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:19 PM EST.*
