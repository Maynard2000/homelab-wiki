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

### Cluster 3-State Drift Detection

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and evaluates each node's role state programmatically. For every host, the system compares:

- **`roles.defined`** — what the profile says the node *should* be running.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned or upcoming role assignments.

If `roles.defined` does not match `roles.detected`, or if `services.defined` diverges from `services.detected`, the node is flagged **`DRIFT`**. When all defined states match detected states, the node is marked **`SYNCED`**. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift detection feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of cluster state before executing any tool or playbook.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection & system prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing infra profiles |

### Stateless Controller Design

The `ai-master` node deliberately avoids heavy workloads. It runs only the Raphael control plane and the Ansible playbook repository. All compute-intensive roles — GPU inference, STT/TTS processing, deep reasoning — are delegated to the other cluster nodes. This separation ensures the Ansible controller remains responsive and available for orchestration tasks without resource contention.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **manual approval gate**: no playbook runs automatically. Changes require explicit invocation, preventing unintended state mutations across the cluster.

### Address Resolution

Playbooks reference nodes by hostname variable rather than hardcoded IPs. The variable pattern `${INVENTORY.<hostname>.ip}` resolves at runtime from `inventory.json`. This means:

1. IP changes are updated in `inventory.json` only.
2. All playbooks automatically pick up the new address.
3. No playbook edits are required for network reconfiguration.

### Drift Detection Wiring

The drift detection logic in `lab-runner/tools/__init__.py` iterates over all nodes defined in the configuration. For each node, it extracts the `roles` and `services` dictionaries, compares `defined` vs. `detected` keys, and outputs a status string. This output is assembled into the cluster architecture section of the Raphael system prompt, ensuring the AI always operates with current infrastructure awareness.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, Qdrant, `raphael-rag`, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **NFS** | Network File System — a protocol allowing a node to access files over the network as if locally attached. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — systems that learn patterns from data to make predictions or decisions. |
| **3-State Model** | The architecture pattern tracking each node's *defined* roles, *detected* roles, and *future* roles to identify drift and plan changes. |
| **Playbook** | An Ansible file containing ordered tasks that automate configuration or deployment on target nodes. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running heavy workloads. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:07 PM EST.*
