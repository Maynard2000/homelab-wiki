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

Provisioning resolves all node addresses through variable interpolation rather than static IPs. Each node in `inventory.json` carries an address variable (e.g., `${INVENTORY.ai-master.ip}`) that playbooks reference at runtime. The `profile_infra.yaml` file assigns **role slots** — logical groupings that determine which services and capabilities a node should carry.

### Cluster 3-State Drift Detection

The `lab-runner` tooling evaluates each node's state programmatically. For every host, the system compares:

- **`roles.defined`** — what `profile_infra.yaml` declares the node should run.
- **`roles.detected`** — what is actually observed on the node at runtime.
- **`roles.future`** — planned or upcoming role assignments.

When `defined` does not match `detected` (for either roles or services), the node is flagged `DRIFT`. When they match, it is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift detection feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of cluster state.

### Service Assignments

Services are assigned per role slot in `profile_infra.yaml`. Key service mappings include:

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web` |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast tier) |
| `agx-orin` | `llama-server` (deep tier), Qdrant/RAG mirror |

### Raphael Control Plane Integration

The `lab-runner` Python package maintains a **tool registry** (`REGISTRY`) that maps tool names to metadata. The `build_system_prompt()` function assembles context from this registry and the cluster state, producing the system prompt that powers Raphael's awareness of infrastructure. The `reload_registry()` function ensures the registry stays current without requiring a full restart.

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through the `homelab-iac` repository on `ai-master`. The execution model enforces a strict approval gate:

1. **No automatic halt** — the system never stops itself. Changes are never applied without explicit human approval via an Ansible playbook run.
2. **Playbook-driven** — all provisioning, reconfiguration, and drift remediation is executed through Ansible playbooks, not ad-hoc commands.
3. **Dynamic resolution** — playbooks reference `${INVENTORY.<hostname>.ip}` variables, ensuring that IP changes only require an update to `inventory.json`, not edits across multiple playbooks.

### Directory Structure

The `homelab-iac` repository lives at `~/homelab-iac` on `ai-master`. Key files:

| Path | Purpose |
|:---|:---|
| `~/homelab-iac/inventory.json` | Host-to-IP mapping, connection details |
| `~/homelab-iac/profile_infra.yaml` | Role slots, service assignments |
| `~/homelab-iac/ARCHITECTURE.md` | Canonical architecture documentation |

### Drift Remediation Workflow

When drift is detected:

1. The `lab-runner` tooling identifies the mismatch between defined and detected roles/services.
2. The status is surfaced in the Raphael system prompt for operator awareness.
3. The operator reviews the drift and, if remediation is needed, runs the appropriate Ansible playbook from `ai-master` to reconcile the node's state with `profile_infra.yaml`.

This workflow ensures that the cluster remains declaratively managed — the desired state lives in Git, and Ansible is the mechanism that enforces it.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for provisioning, configuration management, and application deployment. Uses YAML-based playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel computation, commonly for AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to learn patterns from data. |
| **DRIFT** | A status flag indicating that a node's defined state (what it should be) does not match its detected state (what it actually is). |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **3-State Model** | The architecture pattern where each node is tracked across three dimensions: defined roles, detected roles, and future roles. |
| **Registry** | In `lab-runner`, a Python dictionary (`REGISTRY`) mapping tool names to their metadata and descriptions, used to build the AI system prompt. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Control Plane** | The node responsible for orchestration and management — in this homelab, `ai-master`. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:45 PM EST.*
