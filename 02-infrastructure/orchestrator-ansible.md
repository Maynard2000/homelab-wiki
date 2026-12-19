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

| Component | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| Playbooks | Role-based provisioning and configuration |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the infrastructure profile declares a node should run.
2. **Detected Roles** — what is actually observed running on the node.
3. **Future Roles** — planned or upcoming role assignments.

Drift is computed programmatically. The `lab-runner` tooling compares `defined` vs. `detected` for both roles and services:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

When `DRIFT` is flagged, the system surfaces the divergence but **never halts automatically**. All corrective actions require explicit playbook approval, preventing runaway automation from destabilizing the cluster.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

The `profile_infra.yaml` file is the authoritative source for these assignments. Role slots are defined there, and the Ansible playbooks reference them by variable rather than by literal hostname or IP.

---

## Deployment & Wiring

### Execution Model

All provisioning flows through the Ansible controller on `ai-master`. The workflow is:

1. **Inventory resolution** — `inventory.json` provides hostname-to-IP mappings. Playbooks reference addresses via `${INVENTORY.<hostname>.ip}` variables.
2. **Profile loading** — `profile_infra.yaml` is parsed to determine which roles and services each node should carry.
3. **Drift assessment** — The 3-state model compares defined vs. detected state. Divergence is reported as `DRIFT`.
4. **Playbook execution** — Changes are applied only after explicit approval. No automatic halt or rollback occurs.

### Key Design Principles

- **Stateless controller**: `ai-master` runs the control plane and Ansible but is not a workload target. This keeps the orchestration layer lightweight and isolated.
- **Dynamic addressing**: No hardcoded IPs anywhere in playbooks. All addresses resolve from `inventory.json` at runtime.
- **Explicit approval gate**: The system is designed to never automatically halt. If drift is detected, it is surfaced for human review — the operator decides whether to run corrective playbooks.
- **Single source of truth**: `homelab-iac` is the canonical repository. Any infrastructure change begins with a commit here.

### Integration with Raphael Tooling

The `lab-runner` Python tooling integrates with the provisioning state. It reads node configurations (roles, services, drift status) and incorporates them into the Raphael system prompt via `build_system_prompt()`. This means Raphael is always aware of the current cluster topology and drift state when reasoning about infrastructure tasks.

The registry reload mechanism (`reload_registry()`) ensures that tool definitions and node state are refreshed, keeping the control plane's situational awareness current without requiring restarts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and provisioning servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model retrieves relevant documents before generating a response. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — services that convert spoken audio to text and text to spoken audio, respectively. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — the field of training models to recognize patterns and make predictions from data. |
| **Drift** | A state where what is *defined* (expected) diverges from what is *detected* (actual) on a node. |
| **SYNCED** | The opposite of drift — defined and detected states match perfectly. |
| **Cluster 3-State Model** | The provisioning pattern of tracking defined roles, detected roles, and future roles per node. |
| **Playbook** | An Ansible file containing ordered tasks that configure or provision target nodes. |
| **Inventory** | The mapping of hostnames to IP addresses and connection parameters used by Ansible. |
| **Control Plane** | The orchestration layer that manages and coordinates other nodes without running heavy workloads itself. |
| **Stateless** | A design where a component holds no persistent session data between operations, making it easy to restart or replace. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:08 AM EST.*
