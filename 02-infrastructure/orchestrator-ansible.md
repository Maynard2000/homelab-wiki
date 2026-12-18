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
| Playbooks | Role-based provisioning and configuration tasks |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running according to `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running (discovered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. When they match, the node is `SYNCED`. This logic is implemented in the `lab-runner` tooling, which iterates over all nodes, reads their role and service dictionaries, and emits a status line per host.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

### Dynamic Address Resolution

All playbooks reference addresses through inventory variables rather than literals. For example, `${INVENTORY.orin-nano.ip}` resolves at runtime from `inventory.json`. This eliminates stale-IP bugs and allows network reconfiguration without touching playbook logic.

---

## Deployment & Wiring

### Execution Model

Ansible runs exclusively from `ai-master`. The controller pushes configurations to target nodes defined in `inventory.json`. There is no pull-based agent model — all orchestration is controller-initiated.

### Approval-Gated Changes

A critical design principle: **no automatic halt** occurs during provisioning. If a playbook detects a mismatch or error condition, it does not freeze the pipeline. Instead, changes require **explicit Ansible playbook approval** before execution proceeds. This prevents mid-deployment deadlocks while maintaining human-in-the-loop governance.

### Drift Reporting Workflow

The `lab-runner` tooling generates drift reports by:

1. Loading the node registry from `profile_infra.yaml` and `inventory.json`.
2. Iterating each node's `roles` and `services` dictionaries.
3. Comparing `defined` vs. `detected` values.
4. Emitting status lines: `- hostname [DRIFT|SYNCED]: defined_roles=…, detected_roles=…, future_roles=…`.

These reports feed into the Raphael control plane for visibility and alerting.

### Playbook Execution Flow

```
ai-master (Ansible Controller)
  ├── Reads inventory.json → resolves host IPs
  ├── Reads profile_infra.yaml → assigns roles/services
  ├── Pushes playbooks to target nodes
  └── Reports drift status via lab-runner
```

### Key Files Reference

| File | Location | Role |
|:---|:---|:---|
| `inventory.json` | `~/homelab-iac` | Host/IP/connection mapping |
| `profile_infra.yaml` | `~/homelab-iac` | Role slots & service profiles |
| `ARCHITECTURE.md` | `~/homelab-iac` | Canonical architecture doc |
| `__init__.py` | `lab-runner/tools/` | Drift detection logic |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term / Acronym | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and configures servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before generating a response. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating that a node's actual state differs from its intended (defined) state. |
| **SYNCED** | A status flag indicating that a node's actual state matches its intended (defined) state. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: what it's defined to be, what it's detected as, and what it's planned to become. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running user workloads. |
| **`llama-server`** | A service that runs large language model inference on bare-metal hardware. |
| **Qdrant** | A vector database used for storing and searching embeddings in RAG pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:52 PM EST.*
