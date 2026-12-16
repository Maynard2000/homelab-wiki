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
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's configuration state programmatically. For every host in the inventory, the system compares:

- **Defined roles** — what the configuration declares the node should run.
- **Detected roles** — what is actually observed running on the node.
- **Future roles** — planned or upcoming role assignments.

If `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged **`DRIFT`**. Otherwise it is marked **`SYNCED`**. This check runs as part of the system prompt builder in `lab-runner/tools/__init__.py`, producing a structured status report:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift detection feeds directly into the Raphael control plane's awareness of cluster health, enabling the AI assistant to surface infrastructure inconsistencies during conversations.

### Role Slot Details

Each role slot in `profile_infra.yaml` maps to specific services:

- **Control Plane (`ai-master`)**: Hosts `raphael-web` (the Raphael control plane) and serves as the Ansible controller. Stateless by design — no heavy workloads.
- **Sensory & RAG Hub (`orin-nano`)**: Runs the fast triage router (`raphael-router`), speech-to-text and text-to-speech (`raphael-stt`/`raphael-tts`), Qdrant vector database with `raphael-rag`, OtterWiki, and NFS services.
- **Tier-1 Fast Tactician (`maynard-Z170N-Gaming-5`)**: Dedicated bare-metal GPU inference via `llama-server` for fast code generation and operational tasks.
- **Tier-2 Deep Strategist (`agx-orin`)**: High-context deep reasoning via `llama-server`, Qdrant/RAG mirror, and vision/ML offload workloads.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow follows a strict approval gate:

1. **Define** — Update `profile_infra.yaml` or `inventory.json` with desired state changes.
2. **Plan** — Run the relevant Ansible playbook in check/dry-run mode.
3. **Approve** — Explicitly approve the playbook execution (no automatic halt or auto-apply).
4. **Apply** — Execute the playbook to reconcile actual state with defined state.
5. **Verify** — Drift detection confirms `SYNCED` status across all nodes.

### Inventory Variable Resolution

Playbooks reference nodes using inventory variables rather than hardcoded addresses:

```yaml
${INVENTORY.ai-master.ip}
${INVENTORY.orin-nano.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
${INVENTORY.agx-orin.ip}
```

This pattern ensures that if a node's IP changes (e.g., DHCP renewal), only `inventory.json` needs updating — all playbooks and role assignments automatically resolve the new address.

### Drift Detection Integration

The drift detection system in `lab-runner` reads the cluster state and produces a structured report that is injected into the Raphael system prompt via `build_system_prompt()`. This means the AI assistant always has current visibility into cluster health without requiring manual status checks.

### Key Design Principles

- **No automatic halt**: The system never stops itself. All changes require explicit playbook approval.
- **Stateless controller**: `ai-master` runs control plane services but is not a workload target.
- **Dynamic resolution**: All addresses and specs come from `inventory.json` and `profile_infra.yaml` — zero hardcoded references in playbooks.
- **Single source of truth**: `~/homelab-iac` on `ai-master` is the canonical repository for all infrastructure state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, deploying, and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to learn patterns from data. |
| **IP** | Internet Protocol address — a unique numerical label assigned to each device on a network. |
| **YAML** | "YAML Ain't Markup Language" — a human-readable data format commonly used for configuration files. |
| **DRIFT** | A status flag indicating that a node's actual state differs from its defined/intended state. |
| **SYNCED** | A status flag indicating that a node's actual state matches its defined/intended state. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles (intended), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Control Plane** | The management layer of a cluster responsible for orchestration, configuration, and coordination — not running heavy workloads itself. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **`llama-server`** | A server application that hosts large language

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:13 AM EST.*
