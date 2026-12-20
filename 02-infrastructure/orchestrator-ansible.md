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

The provisioning system evaluates each node against three role dimensions:

| State | Meaning |
|:---|:---|
| `defined` | Roles declared in `profile_infra.yaml` |
| `detected` | Roles actually running on the node |
| `future` | Planned roles not yet deployed |

When `defined` ≠ `detected` for either roles or services, the node is flagged **`DRIFT`**. When they match, the node is **`SYNCED`**. This evaluation is performed programmatically — the `lab-runner` tooling iterates over all nodes in the inventory, compares their role and service dictionaries, and emits a status line per host:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This mechanism feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of infrastructure state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

The `profile_infra.yaml` file is the authoritative definition of what each node *should* be running. It defines role slots (Control Plane, Sensory & RAG Hub, Tier-1 Fast Tactician, Tier-2 Deep Strategist) and maps them to hostnames. Services like `raphael-web`, `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, `llama-server`, and `OtterWiki` are assigned to specific nodes through this profile.

### Service Assignments by Node

| Hostname | Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror, vision/ML |

---

## Deployment & Wiring

### Ansible Controller Setup

The Ansible controller runs on `ai-master` from the `~/homelab-iac` directory. This is the only node that executes playbooks against the cluster. The controller is stateless by design — it does not host inference workloads or heavy services beyond the Raphael web control plane.

### Change Management Policy

All infrastructure changes follow a strict **explicit approval** model:

1. **No automatic halt** — the system never stops itself or blocks operations autonomously.
2. **Explicit playbook approval** — any change to node state requires a deliberate Ansible playbook run. This prevents accidental drift or unintended service disruption.
3. **Drift detection as feedback** — the 3-state model provides visibility but does not auto-remediate. The operator reviews `DRIFT` flags and decides whether to reconcile.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variables rather than hardcoded IPs. The variable pattern `${INVENTORY.<hostname>.ip}` resolves at runtime from `inventory.json`. This means:

- IP changes require only an update to `inventory.json`.
- No playbook edits are needed when network topology shifts.
- Role assignments in `profile_infra.yaml` remain stable regardless of address changes.

### Integration with Raphael Tooling

The `lab-runner` Python tooling reads the inventory and profile data to build context for the Raphael AI assistant. The `build_system_prompt` function assembles the Cluster 3-State architecture summary, which includes per-node drift status. This creates a feedback loop: Ansible defines state → nodes run services → drift detection compares → Raphael sees current state → operator acts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **DRIFT** | A status flag indicating that a node's defined roles/services don't match what's actually detected running on it. |
| **SYNCED** | A status flag indicating that a node's defined and detected states match — no divergence. |
| **NFS** | Network File System — a protocol for sharing files over a network between machines. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions or decisions. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Cluster 3-State Model** | The provisioning pattern where each node is evaluated across three dimensions: defined roles (desired), detected roles (actual), and future roles (planned). |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible configuration file (`inventory.json`) that lists all managed hosts and their connection parameters. |
| **Stateless** | A design principle where a component holds no persistent session data — it can be restarted or replaced without losing context. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:39 PM EST.*
