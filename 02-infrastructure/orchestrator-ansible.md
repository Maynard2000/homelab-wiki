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
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host defined in the inventory, the system compares:

- **`roles.defined`** vs. **`roles.detected`** — what roles *should* be running versus what *is* running.
- **`services.defined`** vs. **`services.detected`** — expected services versus observed services.

If either comparison diverges, the node is flagged `DRIFT`. If both match, it is flagged `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster state before executing any tool or playbook.

### Role Slot Details

Each role slot in `profile_infra.yaml` maps to a specific hostname and a set of services:

- **Control Plane (`ai-master`)** — hosts `raphael-web` and the Ansible controller directory (`~/homelab-iac`). Stateless by design; no heavy workloads.
- **Sensory & RAG Hub (`orin-nano`)** — runs the fast triage router (`raphael-router`), speech-to-text and text-to-speech (`raphael-stt`/`raphael-tts`), Qdrant vector database with `raphael-rag`, OtterWiki, and NFS shares.
- **Tier-1 Fast Tactician (`maynard-Z170N-Gaming-5`)** — dedicated bare-metal GPU inference via `llama-server` for fast code generation and ops tasks.
- **Tier-2 Deep Strategist (`agx-orin`)** — high-context deep reasoning via `llama-server`, Qdrant/RAG mirror, and vision/ML offload workloads.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops itself. Instead, any change — whether a new service deployment, role reassignment, or configuration update — requires explicit Ansible playbook approval before execution. This prevents runaway automation from destabilizing the cluster.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variables rather than hardcoded IPs. The variable pattern `${INVENTORY.<hostname>.ip}` resolves at runtime from `inventory.json`. This means:

1. IP changes are updated in `inventory.json` only.
2. All playbooks automatically pick up the new address on next run.
3. No playbook edits are needed for network reconfiguration.

### Drift Detection Integration

The drift detection logic lives in `lab-runner/tools/__init__.py`. On each invocation of `reload_registry()`, the system:

1. Reads all nodes from the inventory.
2. Compares defined vs. detected roles and services.
3. Generates a `Cluster 3-State Architecture` status block.
4. Injects this block into the Raphael system prompt via `build_system_prompt()`.

This ensures the AI assistant always has current cluster state context before proposing or executing infrastructure actions.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` contains:

- **Playbooks** — Ansible YAML files for provisioning, service deployment, and configuration management.
- **`ARCHITECTURE.md`** — canonical reference for the cluster topology and role assignments.
- **Integration with `profile_infra.yaml`** — role slot definitions consumed by both Ansible and the `lab-runner` drift detection system.

### Operational Workflow

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Write** or update Ansible playbooks in `~/homelab-iac`.
3. **Review** and explicitly approve the playbook execution.
4. **Execute** via Ansible from `ai-master`.
5. **Verify** drift status — nodes should report `SYNCED` after successful runs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages systems using YAML-based playbooks and SSH connections. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) does not match its *detected* configuration (what it actually is). Signals that changes are needed. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — the node is in its desired state. |
| **Cluster 3-State Model** | An architecture pattern where each node tracks three states: *defined roles* (intended), *detected roles* (actual), and *future roles* (planned). |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents from a knowledge base before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to written text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference workloads. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **SSH** | Secure Shell — a protocol for securely accessing and controlling remote

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:30 PM EST.*
