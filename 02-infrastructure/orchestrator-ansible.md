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

The `lab-runner` tooling reads node configuration and evaluates drift programmatically. For each host, the system compares:

- **`roles.defined`** vs. **`roles.detected`** — what the profile says should be running versus what is actually observed.
- **`services.defined`** vs. **`services.detected`** — same check at the service level.

If either comparison diverges, the node is flagged `DRIFT`; otherwise it is `SYNCED`. This produces a structured status line per node:

```
- hostname [DRIFT]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism feeds directly into the Raphael system prompt builder (`build_system_prompt`), giving the AI real-time awareness of cluster state without manual intervention.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Raphael Tool Registry

The `lab-runner/tools/__init__.py` module maintains a **tool registry** (`REGISTRY`) that maps tool names to metadata and descriptions. The `build_system_prompt()` function assembles available tools into a prompt, optionally filtered by an `only_tools` list. The registry is reloaded via `reload_registry()` to pick up changes without restarting the runner.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook invocations from `ai-master`. The design principle is **no automatic halt** — the system never pauses execution waiting for human approval mid-run. Instead, changes are staged in the `homelab-iac` repository and applied via deliberate playbook runs.

### Address Resolution Flow

1. Playbooks reference nodes by hostname variable (e.g., `${INVENTORY.orin-nano.ip}`).
2. At runtime, Ansible resolves these from `inventory.json`.
3. Role and service definitions come from `profile_infra.yaml`.
4. No IP is ever hardcoded in a playbook or role file.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror |

### Drift Monitoring Integration

The drift detection logic in `lab-runner` reads from the same `profile_infra.yaml` and inventory data that Ansible uses, creating a unified view. When drift is detected, it surfaces in the Raphael system prompt context, allowing the AI to flag discrepancies during conversation or automated checks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models from data. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected/actual state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | The architecture pattern evaluating each node across three dimensions: defined roles, detected roles, and future roles. |
| **Playbook** | An Ansible file containing ordered tasks to automate infrastructure configuration. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using three letters (e.g., RAG, NFS). |

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:15 AM EST.*
