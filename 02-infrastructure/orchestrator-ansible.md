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
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| Playbooks | Role-based provisioning and configuration tasks |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the infrastructure profile declares a node *should* be running.
2. **Detected Roles** — what is *actually* detected on the node at runtime.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift logic is implemented in the `lab-runner` tooling. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either pair diverges, the node is flagged `DRIFT`; otherwise it is marked `SYNCED`. This produces a status line per node:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This drift report feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI assistant real-time awareness of cluster state.

### Service Assignments by Node

| Hostname | Key Services |
|:---|:---|
| `ai-master` | `raphael-web`, Ansible controller |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast code & ops tasks) |
| `agx-orin` | `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload |

The `profile_infra.yaml` file is the authoritative source for these assignments. It defines which services belong to which role slot, and the Ansible playbooks consume this profile to configure each node accordingly.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** — Update `profile_infra.yaml` or `inventory.json` to reflect desired state.
2. **Plan** — Review playbook changes; no automatic execution occurs.
3. **Execute** — Run the relevant Ansible playbook against target nodes.
4. **Verify** — Drift detection confirms `SYNCED` state post-deployment.

### Key Design Principles

- **No automatic halt**: The system never stops itself. Changes require explicit playbook approval — this prevents accidental service disruption.
- **Stateless controller**: `ai-master` runs the control plane but is not a workload target. Heavy inference and storage live on dedicated nodes.
- **Dynamic resolution**: All IPs and specs come from `inventory.json` and `profile_infra.yaml`. No hardcoded addresses in playbooks.

### Integration with Raphael

The `lab-runner` tools package (`lab-runner/tools/__init__.py`) loads the node registry via `reload_registry()` and builds the system prompt dynamically. The drift detection output is embedded directly into the Raphael AI context, ensuring the assistant always knows the current cluster topology and any divergence from desired state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and provisioning servers using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response, improving accuracy. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Drift** | A state where what a node *should* be running (defined) differs from what it *is* running (detected). |
| **SYNCED** | A status indicating defined and detected states match — no drift present. |
| **Cluster 3-State Model** | The provisioning pattern evaluating each node across defined roles, detected roles, and future roles. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The mapping of hostnames to IP addresses and connection parameters used by Ansible to reach nodes. |
| **Control Plane** | The node responsible for orchestration and management rather than heavy workload execution. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:34 PM EST.*
