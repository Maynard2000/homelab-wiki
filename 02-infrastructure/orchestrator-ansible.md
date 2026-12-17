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

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains the Ansible playbooks, inventory, and infrastructure profiles. Key components include:

- **`inventory.json`** — The dynamic host registry. Each entry maps a hostname to its IP address, SSH connection details, and role metadata. This file is the authoritative source for all node addressing.
- **`profile_infra.yaml`** — Defines the role slot assignments, service mappings, and infrastructure profiles for each node. This is where you declare what a node *should* be running.
- **`ARCHITECTURE.md`** — Documents the cluster topology, design decisions, and the 3-state drift detection model.

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

| State | Description |
|:---|:---|
| **Defined** | Roles and services declared in `profile_infra.yaml` |
| **Detected** | Roles and services actually running on the node |
| **Future** | Planned roles not yet assigned |

When `defined` roles or services diverge from `detected` ones, the node is flagged as `DRIFT`. When they match, it's `SYNCED`. This evaluation is performed programmatically — the `lab-runner` tooling iterates over all nodes, compares the `roles.defined` vs `roles.detected` and `services.defined` vs `services.detected` fields, and outputs a status line per host.

### Raphael Control Plane Services

The control plane on `ai-master` runs `raphael-web`, which is the primary interface for the Raphael AI system. The `orin-nano` node hosts several critical services:

- **`raphael-router`** — Fast triage routing for incoming requests
- **`raphael-stt` / `raphael-tts`** — Speech-to-text and text-to-speech processing
- **`raphael-rag`** — RAG (Retrieval-Augmented Generation) pipeline with Qdrant vector database
- **OtterWiki** — Knowledge base service
- **NFS** — Network file system for shared storage

Both `maynard-Z170N-Gaming-5` and `agx-orin` run `llama-server` for GPU-accelerated inference, but at different tiers — `maynard` handles fast code and ops tasks, while `agx-orin` handles high-context deep reasoning and vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Declare intent** — Update `profile_infra.yaml` with desired role/service assignments.
2. **Update inventory** — Ensure `inventory.json` reflects current host addresses and connection parameters.
3. **Run playbook** — Execute the relevant Ansible playbook to reconcile defined state with detected state.
4. **Verify sync** — The 3-state evaluator confirms whether nodes are `SYNCED` or still showing `DRIFT`.

No playbook runs automatically. Every change requires **explicit Ansible playbook approval** — the system never triggers an automatic halt or rollback. This design ensures that a human always reviews infrastructure changes before they take effect.

### Dynamic Address Resolution

Playbooks reference nodes by hostname using inventory variables rather than hardcoded IPs. For example:

- `${INVENTORY.ai-master.ip}` resolves to `ai-master`'s current address
- `${INVENTORY.orin-nano.ip}` resolves to `orin-nano`'s current address
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` resolves to `maynard`'s current address
- `${INVENTORY.agx-orin.ip}` resolves to `agx-orin`'s current address

This means if a node's IP changes (e.g., DHCP renewal), you only update `inventory.json` — all playbooks and role references automatically pick up the new address.

### Drift Detection in Practice

The `lab-runner` tooling provides programmatic drift assessment. For each node, it outputs a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

or

```
- orin-nano [DRIFT]: defined_roles=[sensory-hub], detected_roles=[sensory-hub, nfs-server], future_roles=[]
```

This allows rapid identification of configuration drift across the cluster without manual inspection of each node.

### Integration with Raphael Control Plane

The Ansible provisioning layer feeds into the Raphael system's awareness. The `lab-runner` tools build system prompts that include the Cluster 3-State Architecture summary, giving Raphael real-time visibility into which nodes are synced and which have drifted. This closes the loop between infrastructure state and AI-assisted operations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, provisioning, and managing infrastructure using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to access files over a network as if they were locally attached. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a knowledge base before generating a response, improving accuracy. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference workloads. |
| **ML** | Machine Learning — a subset of AI focused on training models that learn patterns from data. |
| **DRIFT** | A status flag indicating that a node's defined configuration (what it *should* be) does not

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:53 PM EST.*
