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
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| Playbooks | Targeted Ansible playbooks for each node role |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running (gathered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. If either diverges, the node is flagged `DRIFT`; if they match, it's `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over all nodes and produces a status line per host:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This status output feeds into the Raphael control plane's system prompt builder, giving the AI real-time awareness of cluster state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

### Stateless Controller Principle

The `ai-master` node is deliberately kept free of heavy workloads. It runs only the Raphael web interface and the Ansible controller. All compute-intensive tasks — inference, RAG indexing, speech processing — are delegated to the other three nodes. This separation ensures the control plane remains responsive even under heavy cluster load.

---

## Deployment & Wiring

### Execution Model

Ansible playbooks are executed **manually** from `ai-master`. There is no automatic halt or auto-remediation — every infrastructure change requires explicit playbook approval. This design choice prevents unintended cascading failures across the cluster.

### Dynamic Address Resolution

All playbooks reference nodes by hostname variable rather than hardcoded IPs. The pattern used throughout:

```yaml
${INVENTORY.<hostname>.ip}
```

This resolves at runtime from `inventory.json`, meaning a node's IP can change (DHCP lease, network reconfiguration) without requiring any playbook modification.

### Profile Infrastructure

Role assignments and service mappings live in `profile_infra.yaml`. This file defines which services belong to which role slot, enabling the drift detection system to compare desired state against detected state. When a new service is added to a node's profile, the next Ansible run will either deploy it (if the playbook supports it) or flag the node as `DRIFT` until alignment is achieved.

### Integration with Raphael Control Plane

The `lab-runner` tooling reads cluster state and builds system prompts for Raphael. The `build_system_prompt()` function assembles tool descriptions and cluster status into a structured prompt, ensuring the AI assistant always has current knowledge of:

- Which nodes are `SYNCED` vs. `DRIFT`
- What roles are defined, detected, and planned
- Available tools and their descriptions

This tight integration between Ansible state and the AI control plane means Raphael can reason about infrastructure health and suggest remediation actions — but will never execute them without explicit approval.

### No Automatic Halt

A critical design constraint: the system **never** automatically halts or rolls back. If a playbook fails mid-execution, the cluster remains in its current state. Recovery requires manual intervention — re-running the corrected playbook or adjusting `profile_infra.yaml` to match reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like ML inference. |
| **ML** | Machine Learning — systems that learn patterns from data to make predictions or decisions. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected running state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | The evaluation framework tracking defined roles, detected roles, and future roles per node. |
| **Control Plane** | The node responsible for orchestration, coordination, and decision-making — here, `ai-master`. |
| **Playbook** | An Ansible file containing ordered tasks to automate configuration on target nodes. |
| **Stateless Controller** | A design principle where the orchestrating node holds no persistent workload state, ensuring reliability. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:41 PM EST.*
