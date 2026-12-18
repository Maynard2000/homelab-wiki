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

- **`roles.defined`** — what the profile *says* the node should be running.
- **`roles.detected`** — what the node is *actually* running.
- **`roles.future`** — planned or upcoming role assignments.
- **`services.defined`** vs **`services.detected`** — same logic applied to service-level assignments.

If either `defined` or `detected` diverges between roles or services, the node is flagged `DRIFT`. If all match, it's `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This drift report is injected into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of infrastructure state without manual intervention.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection logic, registry, prompt builder |
| `lab-runner/SKILLS.md` | Skill definitions referencing `profile_infra.yaml` |

### Stateless Controller Design

The `ai-master` node deliberately avoids running inference or storage workloads. Its role is purely orchestration:

1. **Ansible execution** — all playbooks run from `~/homelab-iac`.
2. **Raphael control plane** — `raphael-web` serves the AI interface.
3. **Drift reporting** — `lab-runner` tools evaluate cluster state and feed results back into the AI's context.

This separation ensures that a misconfigured inference node never takes down the control plane, and that Ansible always has a clean, predictable execution environment.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **no-automatic-halt** policy:

- Playbooks are **never** triggered automatically by drift detection.
- Changes require **explicit Ansible playbook approval** — a human reviews the drift report and decides whether to run a corrective playbook.
- This prevents runaway automation from destabilizing the cluster.

### Address Resolution

Nodes are referenced in playbooks exclusively through inventory variables:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
```

These resolve at runtime from `inventory.json`, meaning IP changes (DHCP renewals, re-addressing) require only a single file update rather than playbook edits across the repository.

### Drift Detection Pipeline

The deployment wiring for drift detection follows this flow:

1. **`profile_infra.yaml`** defines expected roles and services per node.
2. **`lab-runner/tools/__init__.py`** reads node configs, compares defined vs. detected states.
3. **`build_system_prompt()`** assembles the drift report into Raphael's system prompt.
4. **Raphael** surfaces drift status conversationally, prompting the operator to approve corrective playbooks if needed.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like ML inference. |
| **ML** | Machine Learning — systems that learn patterns from data to make predictions or decisions. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles, detected roles, and future roles. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Control Plane** | The orchestration layer responsible for managing and coordinating other nodes, as opposed to running workloads directly. |
| **Stateless** | A design principle where a component retains no session or workload state, making it easier to restart or replace. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | An Ansible concept — a mapping of hostnames to connection details (IPs, credentials) used when targeting nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:18 PM EST.*
