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

### Inventory & Profile Files

The two-file resolution model eliminates stale references:

- **`inventory.json`** — the authoritative hostname-to-IP mapping. Every playbook references hosts by variable (e.g., `${INVENTORY.ai-master.ip}`) rather than literal addresses. When a node's IP changes, only this file needs updating.
- **`profile_infra.yaml`** — declares each node's role slot, assigned services, and infrastructure profile. This is the "defined" state in the 3-State model.

### Cluster 3-State Drift Detection

The `lab-runner` tooling reads node configuration and compares **defined roles/services** against **detected roles/services** on each host. The logic is straightforward:

- If `roles.defined ≠ roles.detected` **or** `services.defined ≠ services.detected` → flag as `DRIFT`.
- If both match → flag as `SYNCED`.

Each node's status is reported with its `defined_roles`, `detected_roles`, and `future_roles` in a structured format consumed by the Raphael system prompt builder. This means drift is surfaced automatically during context assembly — no manual audit required.

### Role Assignments by Node

| Hostname | Defined Services | Role Slot |
|:---|:---|:---|
| `ai-master` | `raphael-web` | Control Plane |
| `orin-nano` | `raphael-router`, `raphael-stt`/`tts`, `raphael-rag`, Qdrant, OtterWiki, NFS | Sensory & RAG Hub |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) | Tier-1 Fast Tactician |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML | Tier-2 Deep Strategist |

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. Key operational rules:

1. **No automatic halt** — playbook execution never triggers an automatic stop. All changes require explicit playbook approval before running.
2. **Dynamic address resolution** — playbooks reference `${INVENTORY.<hostname>.ip}` variables, never hardcoded IPs.
3. **Stateless controller** — `ai-master` runs only the Raphael control plane and the IaC repo; it is not a workload target.

### Playbook Execution Flow

```
inventory.json + profile_infra.yaml
        ↓
   Ansible Playbooks (~/homelab-iac)
        ↓
   Target Nodes (role-based execution)
        ↓
   Drift Detection (defined vs detected)
        ↓
   SYNCED / DRIFT status reported
```

### Port & Service Wiring

Service assignments are declared in `profile_infra.yaml` and deployed via Ansible. The `orin-nano` node carries the most service load — acting as the sensory hub with the router, STT/TTS pipeline, Qdrant vector database, and NFS shares. GPU inference is split across two tiers: `maynard-Z170N-Gaming-5` handles fast tactical tasks while `agx-orin` handles deep reasoning workloads, both running `llama-server`.

### Drift Detection Integration

The drift detection logic lives in `lab-runner/tools/__init__.py`. During system prompt construction, it iterates all nodes, reads their `roles` and `services` dictionaries, and compares defined vs. detected state. The output feeds directly into the Raphael context window, ensuring the AI assistant always knows the current cluster health without a separate query.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing server configs through version-controlled files instead of manual setup. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **NFS** | Network File System — a protocol allowing one machine to share files/directories with others over the network. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel math, used here for AI inference. |
| **DRIFT** | A status flag meaning a node's *declared* configuration doesn't match what's *actually running* — something changed unexpectedly. |
| **SYNCED** | A status flag meaning a node's declared and actual configurations match — everything is as expected. |
| **3-State Model** | The pattern of tracking each node's **defined** roles (what should be), **detected** roles (what is), and **future** roles (what's planned). |
| **Control Plane** | The node responsible for orchestration and management — it directs other nodes but doesn't run heavy workloads itself. |
| **`llama-server`** | The inference server that runs large language models locally on a node's GPU hardware. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **Playbook** | An Ansible YAML file containing a list of tasks/roles to execute on target hosts. |
| **`inventory.json`** | The file mapping every homelab hostname to its current IP address and connection parameters. |
| **`profile_infra.yaml`** | The file declaring each node's role slot, services, and infrastructure profile — the "source of truth" for what each node *should* be doing. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:36 AM EST.*
