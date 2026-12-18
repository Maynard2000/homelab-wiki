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
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the infrastructure profile declares a node *should* be running.
2. **Detected Roles** — what is actually observed on the node at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. The logic (implemented in `lab-runner/tools/__init__.py`) iterates over all nodes in the registry:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This feeds directly into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

### Stateless Controller Design

The `ai-master` node is deliberately kept free of heavy workloads. It runs only the Raphael control plane and the Ansible tooling. This ensures the orchestration layer remains responsive and is never starved by inference or storage tasks running on worker nodes.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no-automatic-halt** policy:

- Playbooks are **never** triggered automatically by drift detection alone.
- A human operator must explicitly invoke the relevant playbook after reviewing drift reports.
- This prevents runaway automation from destabilizing the cluster.

### Address Resolution Flow

1. `inventory.json` is loaded — provides hostname → IP mapping.
2. `profile_infra.yaml` is loaded — provides role and service definitions.
3. Playbooks reference variables like `${INVENTORY.<hostname>.ip}` rather than hardcoded addresses.
4. At runtime, the `lab-runner` tool registry resolves these variables dynamically.

### Drift Reporting Pipeline

The drift detection output is consumed by the Raphael AI system:

1. `reload_registry()` loads node configurations from the infrastructure files.
2. `build_system_prompt()` assembles the current cluster state into the AI's context.
3. Raphael can then reason about infrastructure state, suggest remediations, or flag anomalies.

### Key Design Constraints

- **No hardcoded IPs** — all addresses resolve from `inventory.json`.
- **No automatic halts** — changes require explicit playbook approval.
- **Single source of truth** — `homelab-iac` is the canonical repo; no shadow configurations.
- **Dynamic role resolution** — role slots in `profile_infra.yaml` map to hostnames, not the reverse.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a model retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **SSH** | Secure Shell — a protocol for securely accessing and controlling remote machines. |
| **YAML** | Yet Another Markup Language — a human-readable data format commonly used for configuration files. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected runtime state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | The architecture pattern evaluating each node across defined roles, detected roles, and future roles. |
| **Playbook** | An Ansible file containing ordered tasks and instructions for automating system configuration. |
| **Registry** | The in-memory collection of tool and node metadata used by the Raphael AI system prompt builder. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:36 PM EST.*
