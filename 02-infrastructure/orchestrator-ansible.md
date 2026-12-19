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
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration by comparing **defined** vs. **detected** state across two dimensions:

- **Roles** — what services a node is declared to run vs. what it actually runs.
- **Services** — declared service assignments vs. detected service state.

When either dimension diverges, the node is flagged `DRIFT`. When both match, it is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI awareness of current infrastructure state before executing any tool or playbook.

### Role Slot Details

Each role slot in `profile_infra.yaml` maps to a specific hostname and a set of responsibilities:

- **Control Plane (`ai-master`)** — Stateless. Runs `raphael-web` and serves as the Ansible controller. No heavy workloads.
- **Sensory & RAG Hub (`orin-nano`)** — Fast triage router (`raphael-router`), speech-to-text and text-to-speech (`raphael-stt`/`raphael-tts`), Qdrant vector database with `raphael-rag`, OtterWiki, and NFS exports.
- **Tier-1 Fast Tactician (`maynard-Z170N-Gaming-5`)** — Bare-metal GPU inference via `llama-server` for fast code generation and ops tasks.
- **Tier-2 Deep Strategist (`agx-orin`)** — High-context deep reasoning (`llama-server`), Qdrant/RAG mirror, and vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through the `homelab-iac` repository on `ai-master`. The deployment model enforces a **no-automatic-halt** policy: the system never stops itself. Instead, any change — whether a new service assignment, a role reclassification, or an IP update — requires explicit Ansible playbook approval before execution. This prevents runaway automation from destabilizing the cluster.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than hardcoded IPs. The pattern `${INVENTORY.<hostname>.ip}` resolves at runtime from `inventory.json`. This means:

1. Update `inventory.json` with a new IP.
2. Run the relevant playbook.
3. All downstream tasks automatically target the correct address.

No playbook edits are needed for address changes.

### Drift Detection in Practice

The drift detection logic iterates over all nodes in the inventory, compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`, and outputs a status report. This report is consumed by the Raphael control plane to maintain situational awareness. Operators review drift status before approving playbook runs, ensuring that configuration changes are intentional and reviewed.

### Playbook Repository Structure

The `~/homelab-iac` repository on `ai-master` contains:

- **Playbooks** — Ansible playbooks for provisioning, service deployment, and configuration management.
- **`inventory.json`** — The live node registry.
- **`profile_infra.yaml`** — Role and service profile definitions.
- **`ARCHITECTURE.md`** — Canonical architecture documentation.

All provisioning actions are idempotent and reversible through standard Ansible patterns. The repository is the single source of truth — if it's not in `homelab-iac`, it doesn't exist in the homelab's declared state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, provisioning, and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing a node to mount remote directories as local filesystems. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents from a vector store before generating a response. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's declared configuration (defined state) does not match what is actually running (detected state). |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | The architecture pattern where each node is tracked across three dimensions: defined roles (what it should run), detected roles (what it actually runs), and future roles (planned changes). |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **`llama-server`** | A lightweight server for running large language model inference, typically on GPU hardware. |
| **Idempotent** | An operation that produces the same result whether run once or multiple times — a core Ansible design principle. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:53 PM EST.*
