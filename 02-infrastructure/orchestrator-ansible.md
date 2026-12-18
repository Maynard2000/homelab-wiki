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

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains the Ansible playbooks, role definitions, and inventory files that govern all provisioning. Key components include:

- **`inventory.json`** — The dynamic host registry. Each entry maps a hostname to its IP address, SSH connection parameters, and group memberships. This file is the authoritative source for all network addressing across the cluster.
- **`profile_infra.yaml`** — The infrastructure profile definition. This file declares role slots (Control Plane, Sensory & RAG Hub, Tier-1 Fast Tactician, Tier-2 Deep Strategist), assigns services to each slot, and defines the expected state for each node.
- **`ARCHITECTURE.md`** — Documents the architectural decisions, including the stateless controller design and the dynamic resolution model.

### Cluster 3-State Drift Detection

The provisioning system evaluates each node against three states:

1. **Defined Roles** — What `profile_infra.yaml` declares the node *should* be running.
2. **Detected Roles** — What the node is *actually* running (discovered at runtime).
3. **Future Roles** — Planned or upcoming role assignments not yet active.

The `lab-runner` tooling reads node configurations and compares defined vs. detected roles and services. When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged as `DRIFT`. When they match, the node is `SYNCED`. This comparison is performed programmatically:

```python
drift = "DRIFT" if (r.get("defined") != r.get("detected")
    or s.get("defined") != s.get("detected")) else "SYNCED"
```

This mechanism ensures that configuration drift is surfaced immediately rather than silently accumulating.

### Service Assignments by Role

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook execution from `ai-master`. The system enforces a **no automatic halt** policy — meaning the infrastructure will never freeze or stop due to a failed state check. Instead, drift is reported and requires manual playbook approval to reconcile.

### Dynamic Address Resolution

Playbooks reference nodes by hostname using inventory variables rather than hardcoded IPs. The pattern `${INVENTORY.<hostname>.ip}` resolves at runtime from `inventory.json`. This means:

- IP changes require only an update to `inventory.json`.
- Playbooks and role definitions remain stable across network reconfigurations.
- No stale IP references can accumulate in automation code.

### Playbook Approval Workflow

1. **Detect** — The system identifies drift between defined and detected states.
2. **Report** — Drift status (`DRIFT` or `SYNCED`) is surfaced per node.
3. **Approve** — The operator explicitly triggers the relevant Ansible playbook to reconcile.
4. **Execute** — Ansible applies changes to target nodes using the resolved inventory addresses.
5. **Verify** — Post-execution, the 3-state model re-evaluates to confirm `SYNCED` status.

### Repository Location

| Component | Location |
|:---|:---|
| Ansible repo | `ai-master:~/homelab-iac` |
| Inventory file | `homelab-iac/inventory.json` |
| Infra profile | `homelab-iac/profile_infra.yaml` |
| Architecture docs | `homelab-iac/ARCHITECTURE.md` |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages systems using declarative YAML playbooks. It communicates over SSH and requires no agent software on target nodes. |
| **IaC (Infrastructure as Code)** | The practice of managing and provisioning infrastructure through machine-readable definition files (like Ansible playbooks) rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) does not match its *detected* configuration (what it actually is). Signals that reconciliation is needed. |
| **SYNCED** | A status flag indicating that a node's defined and detected configurations match — the node is in its expected state. |
| **Cluster 3-State Model** | The provisioning pattern where each node is tracked across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **NFS (Network File System)** | A protocol allowing a node to mount and access files over the network as if they were local. Used here for shared storage from `orin-nano`. |
| **RAG (Retrieval-Augmented Generation)** | An AI technique where a language model retrieves relevant documents from a vector store before generating a response, improving factual accuracy. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **STT / TTS** | Speech-to-Text (converting audio to written text) and Text-to-Speech (converting written text to audio), respectively. Both run on `orin-nano`. |
| **GPU (Graphics Processing Unit)** | A specialized processor optimized for parallel computation, used here for accelerating AI model inference on `maynard` and `agx-orin`. |
| **Playbook** | An Ansible file (written in YAML) that defines a set of tasks to execute on target nodes — the

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:07 PM EST.*
