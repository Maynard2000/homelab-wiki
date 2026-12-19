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

Each node's address is resolved via inventory variables (e.g., `${INVENTORY.ai-master.ip}`), ensuring that IP changes propagate through the entire stack without manual edits.

---

## Configuration & Components

### Core Repository: `homelab-iac`

The `homelab-iac` repository lives at `~/homelab-iac` on `ai-master` and contains all Ansible playbooks, role definitions, and inventory files. It is the authoritative source for:

- **Playbooks** — task-driven scripts that configure, deploy, or audit nodes.
- **Roles** — reusable Ansible role directories (tasks, templates, handlers, defaults) assigned per node.
- **Inventory** — the `inventory.json` file mapping every hostname to its IP, SSH credentials, and group membership.
- **Infrastructure Profile** — `profile_infra.yaml` declares which roles and services each node should carry, forming the "defined" state in the 3-State model.

### Cluster 3-State Drift Detection

The `lab-runner` tooling reads node configuration and compares **defined** vs. **detected** roles and services. The drift logic works as follows:

1. For each host in the inventory, the system reads `roles` and `services` dictionaries.
2. If `roles.defined ≠ roles.detected` **or** `services.defined ≠ services.detected`, the node is flagged `DRIFT`.
3. If both match, the node is flagged `SYNCED`.
4. A `future_roles` field tracks planned role assignments not yet applied.

This produces a status line per node like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

The drift report is consumed by the Raphael control plane to surface infrastructure health without requiring manual SSH audits.

### Key Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Deployment & Wiring

### Ports & Network Resolution

All inter-node communication uses addresses resolved from `inventory.json` via variable interpolation. No playbook contains a hardcoded IP. The `raphael-router` on `orin-nano` acts as the fast triage layer, directing requests to the appropriate inference tier (`maynard` for fast tasks, `agx-orin` for deep reasoning).

### Playbook Execution Model

- **Manual approval gate**: No Ansible playbook executes automatically. Every run requires explicit approval, preventing unintended infrastructure changes.
- **No automatic halt**: The system is designed to never enter an unrecoverable state. If a playbook fails mid-run, the node remains in its last-known-good configuration rather than halting the cluster.
- **Stateless controller**: `ai-master` runs playbooks but is not itself a heavy workload target, keeping the control plane responsive.

### Integration with `lab-runner`

The `lab-runner` Python tooling (`tools/__init__.py`) provides:

- **`reload_registry()`** — loads the tool/skill registry at startup.
- **`build_system_prompt()`** — constructs the Raphael system prompt from registered tools and skills, including the Cluster 3-State architecture summary.
- **Drift reporting** — iterates over all inventory nodes, evaluates defined vs. detected state, and appends a structured status section to the system prompt.

This means Raphael itself is aware of infrastructure drift in real time, enabling it to flag misconfigurations or suggest remediation playbooks.

### File Reference Summary

| File | Location | Purpose |
|:---|:---|:---|
| `inventory.json` | `~/homelab-iac` | Hostname → IP mapping |
| `profile_infra.yaml` | `~/homelab-iac` | Role slots & service defs |
| `ARCHITECTURE.md` | `~/homelab-iac` | Architecture documentation |
| `tools/__init__.py` | `lab-runner/` | Drift detection & prompt builder |
| `SKILLS.md` | `lab-runner/` | Skill definitions & references |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages systems using declarative YAML playbooks. No agent required on target nodes — it uses SSH. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to mount and access files over the network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector store before generating a response, improving accuracy. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to written text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference workloads. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions or decisions from data. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and managing remote systems. |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format commonly used for configuration files. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration (what it should be) does not match its *detected* configuration (what it actually is). Signals misconfiguration. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — the node is configured as intended. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: **defined roles

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:36 AM EST.*
